# Security

## Report a problem

Please report it privately. Open the repository's **Security** tab and choose **Report a vulnerability**. If that isn't there, open
an issue that only asks for a private way to report, without any details of the problem.

Say which commit you used, what an attacker could do, and how to reproduce it. Leave out keys, provider tokens, access tokens and
device tokens.

For problems in the Blood compiler or its standard library, go to [Blood's own repository](https://github.com/anomalyco/blood).

## How it is built

The design assumes that the answers from the network may be hostile, and that the text of a notification may come from anywhere.

- **Secrets stay out of messages.** Private keys (the `.p8` key and the service-account key), provider tokens, signed logins, access
  tokens and device tokens never appear in errors or logs.
- **The key is kept in memory,** and wiped when the client is closed.
- **Answers from Apple and Google are untrusted.** What is read of them is bounded.
- **What goes into a request is checked,** so that nothing can be injected: for APNs the topic, the collapse id and the id, for FCM
  the project id, the access token and the device token.
- **HTTPS only to Apple and Google.** The addresses are fixed: a service-account file with another `token_uri` is refused. The
  endpoint `.Loopback` is for tests: it can reach only 127.0.0.1, with TLS or without.
- **Few powers.** `courier` declares `caps: []`. `courier_apns`, `courier_fcm` and `courier_wire` need more, because of the network
  and of Blood's `http` package. The login to Google asks for the scope `firebase.messaging` only.

## The login to Google

Blood 0.0.28 has no RS256. `courier_awslc` signs with AWS-LC.

- **It is native code,** linked statically through FFI, and it runs outside of Blood's checks. It has `caps: []`, but that does not
  sandbox native code.
- **The archives are pinned by hash:** the ones for x86_64 and ARM Linux and for Apple silicon macOS that Blood's own packages also
  use.
- **Each signature is checked** with Blood's `tls.rsa_pkcs1_verify` before it is used.
- **You can go without it:** bring your own access token, or write a layer of `courier.fcm.Rs256` of your own.

## What it doesn't do

- **It has no audited cryptography.** TLS, the ECDSA signature for Apple and the check of the RSA signature come from Blood's `tls`,
  which is unaudited. We did not check whether its ECDSA signing takes constant time. We did not audit how AWS-LC is called.
- **It doesn't protect your `.p8` file or your service-account file.** Keeping them and their copies safe is up to you. So is keeping
  device tokens safe.
- **Not every copy of a secret is wiped.** While the service-account file is read, copies of the key are made as text: they are not
  wiped. The access token can't be wiped. It ends after an hour.
- **Custom data is not secret from Apple, and the data in a message is not secret from Google.** It goes through their servers
  readable: put no secrets into it.
- **A payload is not end-to-end encrypted.** TLS protects it on the way to Apple or Google, and that is all this library adds.
- **It was never tried with Apple's or Google's real servers.** Tests use only fake servers on localhost.
