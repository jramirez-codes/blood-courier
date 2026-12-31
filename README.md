# blood-courier

Send push notifications to phones from a [Blood](https://blood-lang.org) server: iPhones through Apple's APNs, Android through
Firebase Cloud Messaging.

> [!WARNING]
> **A first version, for Apple only.** Android (FCM) comes next. It has **never been tried with Apple's real servers**. Blood is
> pre-alpha, and its TLS and cryptography are unaudited.

## Install

You need [Blood](https://blood-lang.org) 0.0.28. There is no release yet, so pin a commit: put its full 40-character hash in place
of `COMMIT`. In the `package.blood` of your program:

```blood
Package {
    name: "app"
    entry: "app.main"
    deps: [
        Dep { name: "courier", source: .Git { url: "https://github.com/jramirez-codes/blood-courier.git", rev: "COMMIT", path: "courier" } }
        Dep {
            name: "courier_apns"
            source: .Git { url: "https://github.com/jramirez-codes/blood-courier.git", rev: "COMMIT", path: "apns" }
            caps: [.Clock, .Fs, .Net, .Process, .Random, .Scheduler]
        }
        Dep { name: "http", source: .Blood, caps: [.Clock, .Fs, .Net, .Process, .Random, .Scheduler] }
        Dep { name: "tls", source: .Blood, caps: [.Fs] }
    ]
    grants: [
        Grant { via: ["http", "schedule"], source: .Blood, caps: [.Clock] }
        Grant { via: ["http", "tls.io"], source: .Blood, caps: [.Fs, .Net] }
    ]
}
```

In a workspace, the `grants` go in `workspace.blood` instead. Then run `blood pkg lock`.

`courier` is the pure part and needs no capabilities. `courier_apns` needs the ones above, mostly because Blood's `http` asks for them.

## Start

You need a key for APNs (a `.p8` file) with its key id, your team id, the app's bundle id, and the device token that the app got
from iOS.

One notification to one device. `.Sandbox` is for an app that Xcode installed, `.Production` for TestFlight and the App Store:

```blood
namespace app

pub fn main() -> u8 fails { std.sys.IoError, tls.Error, courier_apns.SetupError, courier.apns.Invalid } {
    provide { std.sys.Host, http.DnsLookup, tls.Unaudited } {
        let p8 = std.sys.Fs.read("AuthKey_ABCDE12345.p8")?
        let config = courier_apns.Config { endpoint: .Sandbox, key_id: "ABCDE12345", team_id: "FGHIJ67890" }
        let client = courier_apns.Client.open(move config, p8, tls.TrustStore.system()?)?
        defer courier_apns.Client.close(move client)

        let note = courier.apns.Notification { topic: "com.example.app", title: "Hello", body: "From Blood" }
        let device = std.sys.Env.var("APNS_DEVICE") ?? ""
        let delivery = client.send(note, device)?
        if delivery.outcome == .Sent {
            0
        } else {
            std.sys.Stdio.eprintln("no success: ${delivery.outcome}")
            1
        }
    }
}
```

Many devices at once, and what to do with each answer:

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

[examples/send_one](examples/send_one/main.blood) is a command that takes its settings from the environment.

## What each result means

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

## When it sends again by itself

Only when Apple certainly did not take the notification:

- the server refused the stream (`REFUSED_STREAM`),
- the server said with `GOAWAY` that it was not processed, or
- Apple answered `ExpiredProviderToken` and the token could be renewed (once for each device).

After 3 tries that the server did not process, the outcome is `.TryLater`. The `apns-id` stays the same when it is sent again.

## How it behaves

- One connection, opened when it is needed and kept.
- It keeps to the server's limit of streams, the requests in flight at once. On a new connection the limit is not known yet, so the
  first request goes alone, and the others wait for its answer or its timeout.
- The times are fields of `courier_apns.Config`, in milliseconds:

  | Field | Default | |
  |---|---|---|
  | `connect_timeout_ms` | 10 000 | to connect |
  | `answer_timeout_ms` | 30 000 | to wait for the answer to one notification |
  | `total_timeout_ms` | 300 000 | for one call of `send` or `send_many` |
  | `max_idle_ms` | 300 000 | an unused connection is then replaced before the next notification |

- **The timeouts don't cover the DNS lookup.** With a DNS server that doesn't answer, `send` and `send_many` can take longer than
  `connect_timeout_ms` and `total_timeout_ms`, each time they connect: as long as the system's resolver tries. Blood 0.0.28 has no
  way to interrupt it. You can provide an `http.HostLookup` of your own in place of `http.DnsLookup`.
- `port` is 443. Use 2197 if a firewall blocks that.
- The provider token that logs in to Apple is renewed after 40 minutes.
- A `Client` is for one task at a time: it is `linear`, and sending needs it `mut`. For several tasks, give each its own, or put one
  behind a `Mutex`. Each client makes its own provider token, and Apple limits how often a new one may be made for a key.

## What it checks before sending

`send` and `send_many` fail with `courier.apns.Invalid`, and send nothing, if:

- the topic is empty, has other characters than letters, digits, `.`, `-` and `_`, or doesn't fit the push type (`.Voip` topics
  end in `.voip`, others don't),
- an alert has no title, subtitle, body, badge or sound, or `mutable_content` has no title, subtitle or body,
- a background push shows something, lacks `content_available`, or has another priority than `.Considerate`,
- `custom` is not a JSON object, or has a field `aps`,
- the collapse id is longer than 64 bytes or has other characters than visible ASCII,
- the id is not a UUID, or one id is given for several devices,
- the payload is larger than 4096 bytes (5120 for VoIP).

A device token that is not 64 to 200 hexadecimal digits, an even number of them, is not sent: its outcome is `.NotAToken`.

## What is missing, or not tried

- **Nothing was tried with Apple's real servers.** Tests use only a fake server on localhost.
- Only the alert, background and voip push types: no Live Activities, location, complications, file provider, MDM, push to talk,
  widgets or controls.
- No critical sounds, localised alerts, interruption level or relevance score.
- No login with a certificate, and no broadcast channels.
- No deadline for the DNS lookup: see [How it behaves](#how-it-behaves).
- No FCM yet.
- Windows is not tested.

## The repository

- `courier/`: messages, payloads, tokens and Apple's answers. No capabilities, no network.
- `apns/`: the package `courier_apns`, which signs and sends.
- `examples/send_one/`: the example command.
- `dev/`: scripts. You need Docker: `dev/blood check`, `dev/blood lint` and `dev/blood test` use the pinned compiler,
  `dev/check-token` checks a provider token with `openssl`, and `dev/readme` compiles the programs in this file.

[SECURITY.md](SECURITY.md) says how to report a problem, and what the library does and doesn't protect.

An independent community project, not part of Blood. Written in Blood, much of it by AI agents. MIT licence.
