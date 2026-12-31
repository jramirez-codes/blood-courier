# blood-courier

A Blood library for servers that sends push notifications to phones: Apple's APNs and Firebase Cloud Messaging (FCM, HTTP v1 API).
Not for web browsers: `tedin7/blood-webpush` does that.

## Layout
- `courier/`: the pure part. Messages, payloads, tokens to sign, reading the services' answers. `caps: []`, no FFI. It must stay that way.
- Whatever needs the network goes in a package of its own, as another workspace member: Blood asks for the capabilities of every
  layer in a fetched package, used or not.
- `dev/`: scripts. CI runs them on x86_64 and ARM Linux and macOS 15, so they must work with bash 3.2 and BSD tools.

## Read from the signatures of Blood 0.0.28, not tried
- HTTP/2 client: `http.H2Socket.connect`, `.request`, `.next`, for many requests on one connection.
- APNs wants ES256 tokens. `jwt` signs only HS256/384/512 and EdDSA. `tls.ecdsa_p256_sign(d, digest) -> Vec<u8>` exists; check
  whether it returns DER, as a token needs the raw 64 bytes `r || s`. `tls.ServerKey.from_pem` reads keys.
- FCM wants an RS256 token to log in (RSASSA-PKCS1-v1_5 with SHA-256). `tls` signs RSA-PSS only. It has `tls.rsa_modpow` and
  `tls.rsa_pkcs1_verify`. Whether `rsa_modpow` is constant-time is not known: find out before using it with a private key.
When you have measured or tried one of these, replace it here with what you found.

## Rules for the code
- Written in Blood. The exceptions are `dev/` and the YAML of CI.
- Pre-alpha language that you weren't trained on: before writing any, read `dev/blood --sh 'cat /opt/blood/share/skill/SKILL.md'`, then
  `references/language.md` and `references/traps.md` beside it, and the topics of `dev/blood guide` you need (packages, testing, effects). Look up
  signatures in `std.sig` and `pkg.sig` there. Never guess an API. `~/Documents/blood-projects/blood-bag` is working code to learn from: read only.
- Blood and Clang aren't installed on this machine and must not be. `dev/blood` runs them in Docker, pinned to 0.0.28.
- Use std and Blood's own packages before writing helpers. No community packages.
- Private keys, signed tokens and device tokens never appear in errors, logs, `Show` output or test output.
- Answers from the services are untrusted: never trap on them, and bound what is read.
- Reach the network and the clock through services, so that tests can replace them. Tests need no network beyond localhost and no
  accounts. Keys in tests are generated for the tests and say so.
- Before a commit, `dev/blood check`, `dev/blood lint` and `dev/blood test` pass. This machine is shared: at most two Docker runs at a time per agent.
- Say in the docs what was only tested against a fake server. Never claim that it was tried with Apple or Google.

## Never
- Send anything to Apple's or Google's servers, or use real credentials.
- Tag a release, submit the package anywhere, or post anywhere but in this repository.
- Write into other repositories.
