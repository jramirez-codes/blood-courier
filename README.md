<p align="center">
  <img src="docs/assets/hero.svg" width="100%" alt="blood-courier. Push notifications from your Blood server, to iPhone and Android, with a clear answer for each device.">
</p>

<p align="center">
  <a href="https://github.com/jramirez-codes/blood-courier/actions/workflows/ci.yml"><img src="https://github.com/jramirez-codes/blood-courier/actions/workflows/ci.yml/badge.svg?branch=main" alt="CI status"></a>
  <a href="https://blood-lang.org"><img src="https://img.shields.io/badge/written_in-Blood_0.0.28-dc1f3a?style=flat-square&labelColor=0a0a0a" alt="Written in Blood 0.0.28"></a>
  <a href="#start-iphones"><img src="https://img.shields.io/badge/iPhone-APNs-dc1f3a?style=flat-square&labelColor=0a0a0a" alt="iPhone through APNs"></a>
  <a href="#start-android"><img src="https://img.shields.io/badge/Android-FCM_v1-dc1f3a?style=flat-square&labelColor=0a0a0a" alt="Android through FCM HTTP v1"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-dc1f3a?style=flat-square&labelColor=0a0a0a" alt="MIT license"></a>
</p>

**blood-courier** sends push notifications from your [Blood](https://blood-lang.org) server: to iPhones through Apple's APNs, and to
Android through Firebase Cloud Messaging (FCM). For every device it tells you what
happened: sent, delete this token, try again later, or what to fix.

> [!WARNING]
> **Early development.** It has **never been tried with Apple's or Google's real servers**, only with fake ones on localhost. Blood
> is pre-alpha, and its TLS and cryptography are unaudited.

## How it works

<p align="center">
  <img src="docs/assets/steps.svg" width="100%" alt="Five steps: write the message, check it, log in, send it over one connection, get one answer for each device.">
</p>

1. **Write.** A title, a body, a sound, your own data.
2. **Check.** A message that is too large or that the service would refuse fails before anything is sent.
3. **Log in.** It signs the login for Apple or Google, keeps the token, and renews it in time.
4. **Send.** To one device or to many at once, over one HTTP/2 connection.
5. **Answer.** One typed result for each device, in the order you gave them.

<img src="docs/assets/pulse.svg" width="100%" alt="">

An independent community project, not part of Blood. Written in Blood, much of it by AI agents.

## What you get

| Feature | What it does |
|---|---|
| **iPhone and Android** | two clients that work the same way; take one or both |
| **Many devices at once** | keeps to the server's limit of requests in flight |
| **Dead tokens named** | tells you which device tokens to delete, and never guesses |
| **No silent repeats** | sends again only what the server certainly did not take; if it isn't certain, it tells you |
| **Reconnects** | after a lost connection or when the server says goodbye |
| **Deadlines** | for connecting, for each answer and for the whole call, but [not for DNS](docs/reference.md#how-it-behaves) |
| **Secrets stay secret** | keys and tokens never appear in errors or logs |
| **A pure core** | `courier` declares `caps: []`: it has no network |

## Install

You need [Blood](https://blood-lang.org) 0.0.28. There is no release yet, so pin a commit: put its full 40-character hash in place
of `COMMIT`. In the `package.blood` of your program, leaving out what is only for the service you don't use:

```blood
Package {
    name: "app"
    entry: "app.main"
    deps: [
        Dep { name: "courier", source: .Git { url: "https://github.com/jramirez-codes/blood-courier.git", rev: "COMMIT", path: "courier" } }
        // For iPhones:
        Dep {
            name: "courier_apns"
            source: .Git { url: "https://github.com/jramirez-codes/blood-courier.git", rev: "COMMIT", path: "apns" }
            caps: [.Clock, .Fs, .Net, .Process, .Random, .Scheduler]
        }
        // For Android:
        Dep {
            name: "courier_fcm"
            source: .Git { url: "https://github.com/jramirez-codes/blood-courier.git", rev: "COMMIT", path: "fcm" }
            caps: [.Clock, .Fs, .Net, .Process, .Random, .Scheduler]
        }
        // For Android with a service-account file:
        Dep {
            name: "courier_awslc"
            source: .Git { url: "https://github.com/jramirez-codes/blood-courier.git", rev: "COMMIT", path: "awslc" }
            allow_ffi: true
        }
        Dep { name: "http", source: .Blood, caps: [.Clock, .Fs, .Net, .Process, .Random, .Scheduler] }
        Dep { name: "tls", source: .Blood, caps: [.Fs] }
    ]
    grants: [
        // `via` starts with the package you use: courier_apns or courier_fcm. One Grant is enough for both.
        Grant {
            via: ["courier_fcm", "courier_wire"]
            source: .Git { url: "https://github.com/jramirez-codes/blood-courier.git", path: "wire" }
            caps: [.Clock, .Fs, .Net, .Process, .Random, .Scheduler]
        }
        Grant { via: ["http", "schedule"], source: .Blood, caps: [.Clock] }
        Grant { via: ["http", "tls.io"], source: .Blood, caps: [.Fs, .Net] }
    ]
}
```

In a workspace, the `grants` go in `workspace.blood` instead. Then run `blood pkg lock`. The
[reference](docs/reference.md#the-packages) says what each package is for.

## Start: iPhones

You need a key for APNs (a `.p8` file) with its key id, your team id, the app's bundle id, and the device token that the app got
from iOS. `.Sandbox` is for an app that Xcode installed, `.Production` for TestFlight and the App Store:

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

## Start: Android

You need the JSON file of a service account, and the device token that the app got from Firebase. To get the file: Firebase console,
**Project settings**, **Service accounts**, **Generate new private key**. **The file is a secret: don't commit it.**

```blood
namespace app

pub fn main() -> u8 fails { std.sys.IoError, tls.Error, courier_fcm.SetupError, courier.fcm.Invalid } {
    provide { std.sys.Host, http.DnsLookup, tls.Unaudited, courier_awslc.Sys, courier_awslc.Live } {
        let account = std.sys.Fs.read("service-account.json")?
        let client = courier_fcm.Client.open(courier_fcm.Config {}, account, tls.TrustStore.system()?)?
        defer courier_fcm.Client.close(move client)

        let message = courier.fcm.Message { title: "Hello", body: "From Blood" }
        let device = std.sys.Env.var("FCM_DEVICE") ?? ""
        let delivery = client.send(message, device)?
        if delivery.outcome == .Sent {
            0
        } else {
            std.sys.Stdio.eprintln("no success: ${delivery.outcome}")
            1
        }
    }
}
```

With a title or a body, Android shows a notification. With only `data`, the app gets it and shows nothing by itself.

> [!NOTE]
> Google's login needs a signature that Blood 0.0.28 can't make. `courier_awslc` makes it with **AWS-LC, which is native code**. To go
> without it, [bring your own access token](docs/reference.md#with-your-own-access-token).

## Many devices

Give `send_many` a list of tokens. The answers come back in the same order:

```blood
let deliveries = client.send_many(message, tokens)?
```

Whole programs that also pick out the tokens to delete: [for iPhones](docs/reference.md#many-iphones) and
[for Android](docs/reference.md#many-android-devices).

## What each answer means

| `Outcome` | Meaning | What to do |
|---|---|---|
| `.Sent` | Apple or Google accepted it. That doesn't say that the device got it. | Nothing. |
| `.DeviceGone` | The app is gone, or the token was replaced. | Delete the token. For APNs, first [compare the times](docs/reference.md#apns). |
| `.NotAToken` | Never sent: the text can't be a device token. | Delete it. |
| `.TryLater` | The service is busy or can't be reached, or time ran out. | Send it again later. After a 5xx that could show it twice. |
| `.Refused` | The service won't take it. | Fix the reason it names. It doesn't prove that the token is dead. |
| `.NotLoggedIn` | Android only: the login to Google failed. | `why.text()` says what to do. Keep the token. |
| `.Unconfirmed` | It was sent, and no usable answer came. **It may have arrived.** | Decide yourself: sending again can show it twice. |

## Try it from the command line

[examples/send_one](examples/send_one/main.blood) and [examples/send_one_android](examples/send_one_android/main.blood) send one
real notification. `dev/blood` needs Docker, and builds for Linux:

```sh
git clone https://github.com/jramirez-codes/blood-courier
cd blood-courier
dev/blood build send_one_android.main --release -o build/send_one_android
FCM_ACCOUNT_FILE=service-account.json FCM_DEVICE=... build/send_one_android "Hello" "From Blood"
```

The top of each file lists its settings.

## What is missing

- **iPhone:** Live Activities and other special push types, critical sounds, localised alerts, login with a certificate.
- **Android:** topics, conditions, device groups, localised texts, icon and colour.
- **Both:** limits on the sending rate, proxies, a deadline for the DNS lookup. Windows is not tested.
- **Web browsers:** not planned. [blood-webpush](https://github.com/tedin7/blood-webpush) does that.

The [reference](docs/reference.md) has the full list, and every check, timeout and rule for sending again.
[SECURITY.md](SECURITY.md) says how to report a problem, and what the library does and doesn't protect.

## Develop

You need Docker. `dev/blood check`, `dev/blood lint` and `dev/blood test` use the pinned compiler. `dev/check-token` and
`dev/check-rs256` check the signatures with `openssl`, and `dev/readme` compiles the programs in this file and in the reference.

## License

[MIT](LICENSE)

<sub>The artwork is original. Its lettering uses Anton and IBM Plex Mono (SIL Open Font License).</sub>
