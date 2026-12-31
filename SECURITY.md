# Security

## Report a problem

Please report it privately. Open the repository's **Security** tab and choose **Report a vulnerability**. If that isn't there, open
an issue that only asks for a private way to report, without any details of the problem.

Say which commit you used, what an attacker could do, and how to reproduce it. Leave out keys, provider tokens and device tokens.

For problems in the Blood compiler or its standard library, go to [Blood's own repository](https://github.com/anomalyco/blood).

## How it is built

The design assumes that the answers from the network may be hostile, and that the text of a notification may come from anywhere.

- **Secrets stay out of messages.** Private keys, provider tokens and device tokens never appear in errors or logs.
- **The key is wiped** when the client is closed.
- **Answers from Apple are untrusted.** What is read of them is bounded.
- **Headers are checked,** so that nothing can be injected through the topic, the collapse id or the id.
- **HTTPS only to Apple.** The endpoint `.Loopback` is for tests: it can reach only 127.0.0.1, with TLS or without.
- **Few powers.** `courier` declares `caps: []`. `courier_apns` needs more, because Blood's `http` package does.

## What it doesn't do

- **It has no audited cryptography.** TLS and the ECDSA signature come from Blood's `tls`, which is unaudited. We did not check
  whether its signing takes constant time.
- **It doesn't protect your `.p8` file.** Keeping it and its copies safe is up to you. So is keeping device tokens safe.
- **Custom data is not secret from Apple.** It goes through Apple's servers readable: put no secrets into it.
- **A payload is not end-to-end encrypted.** TLS protects it on the way to Apple, and that is all this library adds.
- **It was never tried with Apple's real servers.**
