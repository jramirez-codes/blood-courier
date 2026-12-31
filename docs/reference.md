# Reference

The details behind the [README](../README.md).

- [The packages](#the-packages)
- [Many devices](#many-devices)
- [The login to Google](#the-login-to-google)
- [What each result means](#what-each-result-means)
- [When it sends again by itself](#when-it-sends-again-by-itself)
- [How it behaves](#how-it-behaves)
- [What it checks before sending](#what-it-checks-before-sending)
- [What is missing, or not tried](#what-is-missing-or-not-tried)
- [The repository](#the-repository)

## The packages

| Package | What for | When you need it |
|---|---|---|
| `courier` | Messages, payloads, the texts to sign, the services' answers. No capabilities, no network. | Always. |
| `courier_apns` | Signs for Apple, and sends. | For iPhones. |
| `courier_fcm` | Logs in to Google, and sends. | For Android. |
| `courier_awslc` | Signs Google's login with AWS-LC. | For Android with a service-account file. |
| `courier_wire` | The HTTP/2 connection. | `courier_apns` and `courier_fcm` bring it. It needs a `Grant`, no `Dep`. |

`courier` needs no capabilities. `courier_apns` and `courier_fcm` need many, mostly because Blood's `http` asks for them.

## Many devices

### Many iPhones

```blood
namespace app

struct Device {
    token: str
    /// When the app last registered this token with your server, in milliseconds since 1970.
    registered_ms: u64
}

/// True if the token should be deleted from your database.
fn is_dead(device: Device, outcome: courier.apns.Outcome) -> bool {
    match outcome {
        .Sent => false,
        // The app is gone. Keep the token if the device registered it again after Apple saw that it was gone.
        .DeviceGone { since_ms } => if since_ms is .Some(ms) { device.registered_ms <= ms } else { true },
        // This can never be a device token.
        .NotAToken => true,
        // Send it again later. After a 5xx it is not certain that the first one was not delivered.
        .TryLater { .. } => false,
        // Fix the cause. Don't delete on `BadDeviceToken` without checking the endpoint: see below.
        .Refused { .. } => false,
        // It may have arrived: sending it again can show it twice.
        .Unconfirmed { .. } => false,
    }
}

pub fn main() -> u8 fails { std.sys.IoError, tls.Error, courier_apns.SetupError, courier.apns.Invalid } {
    provide { std.sys.Host, http.DnsLookup, tls.Unaudited } {
        // From your database. Here: the program's arguments.
        let devices: Vec<Device> = [Device { token: t.clone(), registered_ms: 0 } for t in std.os.args()]
        let tokens: Vec<str> = [d.token.clone() for d in devices]

        let p8 = std.sys.Fs.read("AuthKey_ABCDE12345.p8")?
        let config = courier_apns.Config { endpoint: .Production, key_id: "ABCDE12345", team_id: "FGHIJ67890" }
        let client = courier_apns.Client.open(move config, p8, tls.TrustStore.system()?)?
        defer courier_apns.Client.close(move client)

        let note = courier.apns.Notification { topic: "com.example.app", title: "Hello", body: "From Blood" }
        let deliveries = client.send_many(note, tokens)?

        // One delivery for each token, in the same order.
        for i in 0..deliveries.len() {
            let outcome = deliveries[i].outcome.clone()
            if is_dead(devices[i], outcome) {
                // Delete devices[i] here. Don't write its token to a log.
                std.sys.Stdio.eprintln("device $i: delete it")
            } else if outcome != .Sent {
                std.sys.Stdio.eprintln("device $i: $outcome")
            }
        }
        0
    }
}
```

### Many Android devices

```blood
namespace app

/// True if the token should be deleted from your database.
fn is_dead(outcome: courier.fcm.Outcome) -> bool {
    match outcome {
        // The app is gone, or this can never be a device token.
        .DeviceGone | .NotAToken => true,
        // `Refused` doesn't prove that a token is dead: a bad message is refused too. `NotLoggedIn` says nothing about the token.
        .Sent | .TryLater { .. } | .Refused { .. } | .NotLoggedIn { .. } | .Unconfirmed { .. } => false,
    }
}

pub fn main() -> u8 fails { std.sys.IoError, tls.Error, courier_fcm.SetupError, courier.fcm.Invalid } {
    provide { std.sys.Host, http.DnsLookup, tls.Unaudited, courier_awslc.Sys, courier_awslc.Live } {
        // From your database. Here: the program's arguments.
        let tokens: Vec<str> = [t.clone() for t in std.os.args()]

        let account = std.sys.Fs.read("service-account.json")?
        let client = courier_fcm.Client.open(courier_fcm.Config {}, account, tls.TrustStore.system()?)?
        defer courier_fcm.Client.close(move client)

        let message = courier.fcm.Message { title: "Hello", body: "From Blood" }
        let deliveries = client.send_many(message, tokens)?

        // One delivery for each token, in the same order.
        for i in 0..deliveries.len() {
            let outcome = deliveries[i].outcome.clone()
            if is_dead(outcome) {
                // Delete the token at place i here. Don't write it to a log.
                std.sys.Stdio.eprintln("device $i: delete it")
            } else if outcome != .Sent {
                std.sys.Stdio.eprintln("device $i: $outcome")
            }
        }
        0
    }
}
```

## The login to Google

### How the login is signed

Google's login is a token signed with RS256, and Blood 0.0.28 has no RS256. `courier_awslc` signs it with **AWS-LC**, the native
library that Blood's own packages also use. It is linked statically through FFI, from an archive pinned by hash, and **its code runs
outside of Blood's checks**. There are archives for x86_64 and ARM Linux, and for Apple silicon macOS. Each signature is checked with
Blood's `tls.rsa_pkcs1_verify` before it is used.

The signer is a layer of the service `courier.fcm.Rs256`. Write your own to keep the key in a key store. To go without native code,
bring your own access token.

### With your own access token

For example one from the metadata server of Google Cloud. It needs the scope `courier.fcm.SCOPE`. You don't need a key file or
`courier_awslc`. The client never renews the token: give it a new one with `set_token`.

```blood
namespace app

pub fn main() -> u8 fails { tls.Error, courier_fcm.SetupError, courier.fcm.Invalid } {
    provide { std.sys.Host, http.DnsLookup, tls.Unaudited, courier.fcm.Rs256.None } {
        let token = std.sys.Env.var("FCM_ACCESS_TOKEN") ?? ""
        let roots = tls.TrustStore.system()?
        let client = courier_fcm.Client.with_token(courier_fcm.Config {}, "my-project", token, move roots)?
        defer courier_fcm.Client.close(move client)

        let message = courier.fcm.Message { title: "Hello", body: "From Blood" }
        let delivery = client.send(message, std.sys.Env.var("FCM_DEVICE") ?? "")?
        if delivery.outcome == .Sent { 0 } else { 1 }
    }
}
```

## What each result means

### APNs

| `Outcome` | Meaning | What to do |
|---|---|---|
| `.Sent` | Apple accepted it. That doesn't say that the device got it. | Nothing. |
| `.DeviceGone { since_ms }` | The app is gone from the device, or the token was replaced. | Delete the token, unless the device registered it again after `since_ms`: compare the two times. |
| `.TryLater { why, after_s }` | Trying later can work: Apple answered 429, 5xx or `IdleTimeout`, there was no connection, or the time was up before it was sent. It was not delivered, but **after a 5xx that is not certain**. | Send it again later, after `after_s` seconds if Apple said so. After a 5xx without `after_s`, wait 15 minutes, and longer each time, as Apple advises. Sending again after a 5xx could show it twice. |
| `.Refused { status, reason }` | Apple refused it, and will refuse it again. | Fix what `reason` names. |
| `.NotAToken` | Never sent: the text can't be a device token. | Delete it, and check where it came from. |
| `.Unconfirmed { why }` | It was sent, and no answer came that can be understood. **It may have been delivered.** | Decide for yourself: sending again can show it twice. The library never does it by itself. |

`BadDeviceToken` is a `.Refused`, not a `.DeviceGone`: Apple also answers it when a sandbox token goes to production, or the other
way round. Check which endpoint the token belongs to before you delete it.

### FCM

`.Sent`, `.NotAToken` and `.Unconfirmed` mean what they mean for APNs, with Google in place of Apple. The others differ:

| `Outcome` | Meaning | What to do |
|---|---|---|
| `.DeviceGone` | The app is gone from the device, or the token was replaced or expired. There is no time with it. | Delete the token. |
| `.TryLater { why, after_s }` | Trying later can work: Google answered 429 or 5xx, there was no connection, or it was not sent in time. It was not delivered, but **after a 5xx that is not certain**. | Send it again after `after_s` seconds if Google said so. Else, after a 429 wait at least 1 minute, after a 5xx at least 10 seconds, and longer each time. |
| `.Refused { status, code }` | FCM refused it, and will refuse it again. | Fix what `code` names. |
| `.NotLoggedIn { why }` | Not delivered, because the login to Google failed. **It says nothing about the device token.** | `why.text()` says what to do. |

`INVALID_ARGUMENT` is a `.Refused` (`.InvalidArgument`), not a `.DeviceGone`: a bad message gives it too.

## When it sends again by itself

Only what the server certainly did not take:

- the server refused the stream (`REFUSED_STREAM`),
- the server said with `GOAWAY` that it was not processed, or
- the server refused the login:
  - Apple answered `ExpiredProviderToken` and the token could be renewed (once for each device). The `apns-id` stays the same.
  - FCM answered 401. The client logs in once more in that call, and sends the refused messages again. It can't do that without a
    service account: then you have to give it a new token.

After 3 tries that the server did not process, the outcome is `.TryLater`. FCM has no key against doubles (no idempotency key), so
nothing else is ever sent twice to it.

## How it behaves

- One HTTP/2 connection to the service, opened when it is needed and kept. One request for each device.
- It keeps to the server's limit of streams, the requests in flight at once. On a new connection the limit is not known yet, so the
  first request goes alone, and the others wait for its answer or its timeout.
- The times are fields of `courier_apns.Config` and `courier_fcm.Config`, in milliseconds:

  | Field | Default | |
  |---|---|---|
  | `connect_timeout_ms` | 10 000 | to connect |
  | `answer_timeout_ms` | 30 000 | to wait for the answer to one notification, or to the login |
  | `total_timeout_ms` | 300 000 | for one call of `send` or `send_many`, with the login |
  | `max_idle_ms` | 300 000 | an unused connection is then replaced before the next notification |

- **The timeouts don't cover the DNS lookup.** With a DNS server that doesn't answer, `send` and `send_many` can take longer than
  `connect_timeout_ms` and `total_timeout_ms`, each time they connect: as long as the system's resolver tries. Blood 0.0.28 has no
  way to interrupt it. You can provide an `http.HostLookup` of your own in place of `http.DnsLookup`.
- A client is for one task at a time: it is `linear`, and sending needs it `mut`. For several tasks, give each its own, or put one
  behind a `Mutex`.
- **APNs:** `port` is 443. Use 2197 if a firewall blocks that. The provider token that logs in to Apple is renewed after 40 minutes.
  Each client makes its own, and Apple limits how often a new one may be made for a key.
- **FCM:** it logs in at `https://oauth2.googleapis.com/token`, for the scope `firebase.messaging` only, and sends to
  `https://fcm.googleapis.com`. Those addresses are fixed: a service-account file with another `token_uri` is refused. The access
  token is kept, and renewed 5 minutes before it ends (Google gives an hour). If that login fails, the old token is used until it
  ends.

## What it checks before sending

`send` and `send_many` fail with `courier.apns.Invalid` or `courier.fcm.Invalid`, and send nothing.

For APNs, if:

- the topic is empty, has other characters than letters, digits, `.`, `-` and `_`, or doesn't fit the push type (`.Voip` topics
  end in `.voip`, others don't),
- an alert has no title, subtitle, body, badge or sound, or `mutable_content` has no title, subtitle or body,
- a background push shows something, lacks `content_available`, or has another priority than `.Considerate`,
- `custom` is not a JSON object, or has a field `aps`,
- the collapse id is longer than 64 bytes or has other characters than visible ASCII,
- the id is not a UUID, or one id is given for several devices,
- the payload is larger than 4096 bytes (5120 for VoIP).

For FCM, if:

- the message has no title, body or data,
- an image, channel, sound or click action comes without a title or body,
- the image is not an http or https URL of visible ASCII characters,
- a name in `data` is empty, used twice, or one of Google's: `from`, `message_type`, `gcm`, or one that starts with `google` or
  `gcm.`,
- the time to live is longer than 28 days,
- the analytics label is longer than 50 characters, or has others than letters, digits, `-`, `_`, `.`, `~` and `%`,
- the title, body, image and the names and values of `data` are together larger than 4096 bytes.

A text that can't be a device token is not sent: its outcome is `.NotAToken`. For APNs, a token is 64 to 200 hexadecimal digits, an
even number of them. For FCM, it is 32 to 4096 visible ASCII characters without `"` and `\`: Google doesn't say more about it.

## What is missing, or not tried

- **Nothing was tried with Apple's or Google's real servers.** Tests use only fake servers on localhost, with keys made for them.
- APNs:
  - Only the alert, background and voip push types: no Live Activities, location, complications, file provider, MDM, push to talk,
    widgets or controls.
  - No critical sounds, localised alerts, interruption level or relevance score.
  - No login with a certificate, and no broadcast channels.
- FCM:
  - No topics, conditions or sending to device groups, and no `validate_only`.
  - No web push, and no APNs options through FCM.
  - No localised texts, icon, colour, tag, visibility or other Android fields.
- No limits on the sending rate, and no proxies.
- No deadline for the DNS lookup: see [How it behaves](#how-it-behaves).
- Windows is not tested.

## The repository

- `courier/`: messages, payloads, tokens to sign and the services' answers. No capabilities, no network.
- `wire/`: the package `courier_wire`, the HTTP/2 connection.
- `apns/`, `fcm/`: the packages `courier_apns` and `courier_fcm`.
- `awslc/`: the package `courier_awslc`, which signs with AWS-LC.
- `examples/send_one/`, `examples/send_one_android/`: the example commands.
- `dev/`: scripts. You need Docker: `dev/blood check`, `dev/blood lint` and `dev/blood test` use the pinned compiler,
  `dev/check-token` and `dev/check-rs256` check the signatures with `openssl`, and `dev/readme` compiles the programs in the README and in this file.

[SECURITY.md](../SECURITY.md) says how to report a problem, and what the library does and doesn't protect.
