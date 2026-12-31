# blood-courier

A Blood library for servers that sends push notifications to phones: Apple's APNs and Firebase Cloud Messaging (FCM, HTTP v1 API).
Not for web browsers: `tedin7/blood-webpush` does that.

## Layout
- `courier/`: the pure part. Messages, payloads, tokens to sign, reading the services' answers. `caps: []`, no FFI. It must stay that way.
  One folder and namespace for each service: `courier/apns/` is `courier.apns`, `courier/fcm/` is `courier.fcm`.
- `wire/`: package `courier_wire`, which keeps one HTTP/2 connection and runs the requests of a call over it: streams, GOAWAY, deadlines.
  Both services use it through its trait `Job`. Traits in Blood are pure, so a job gets the time as a value.
- `apns/`: package `courier_apns`, which signs and talks to Apple. `fcm/`: package `courier_fcm`, which logs in and talks to Google.
  A fetched package can only declare namespaces that start with its own name.
- `awslc/`: package `courier_awslc`, `caps: []`, which signs RS256 with AWS-LC through FFI. It is a layer of the service
  `courier.fcm.Rs256`. It is a package of its own, so that who brings an access token links no native code.
- Whatever needs the network goes in a package of its own, as another workspace member: Blood asks for the capabilities of every
  layer in a fetched package, used or not.
- `examples/send_one/` and `examples/send_one_android/`: programs that send one notification.
- `dev/`: scripts. CI runs them on x86_64 and ARM Linux and macOS 15, so they must work with bash 3.2 and BSD tools.
  `dev/es256/` is a program for `dev/check-token`, and `dev/rs256/` one for `dev/check-rs256`. `dev/fake/` is the fake server of the tests,
  and `dev/fcm_tests/` holds the tests of `courier_fcm` that sign for real.

## Measured on Blood 0.0.28 (x86_64 Linux)
- `tls` asks for `.Fs`, so a package with `caps: []` can't depend on it: `blood pkg lock` refuses. That is why `courier` makes the text
  to sign, and `courier_apns` signs it.
- `tls.ecdsa_p256_sign` returns strict DER, not `r || s`. Its nonce is RFC 6979: the same key and digest give the same signature.
  `openssl dgst -verify` accepts it. `tls.ServerKey.from_pem` reads a PKCS#8 .p8 key, and `Show` of a `ServerKey` prints `<REDACTED>`.
- `http.H2Socket` in `.Streaming` mode (read with `blood show`, and tried on localhost):
  - It knows the server's stream limit only once SETTINGS arrived, and opens more streams than allowed before that. `poll_stream`
    answers `.Progress` for SETTINGS, but also for a part of a frame, and nothing says that SETTINGS arrived. The first `.Event`
    proves it, because SETTINGS is the server's first frame: until then, have one stream open at a time.
  - At the limit, `open_stream` fails with `RefusedStream` on stream 0 and the connection stays good.
  - GOAWAY gives an event with `last`. Streams above `last` are dropped without an event of their own. Apple never took them.
  - `poll_stream` answers `.Timeout` when nothing came, and the connection stays good. A write that times out ends the connection.
  - `H2Error` with a stream other than 0 ends that stream only. An EOF with open streams is an `H2Error` on stream 0.
  - `poll_stream` with a deadline of now reads nothing: give it at least 1 ms. It also flushes with that deadline, and a flush that
    fails ends the connection: call `flush` with a longer deadline first.
  - `send_data` queues what the flow-control windows don't take, up to `max_buffered` (8 MiB) for a connection.
- `tls.open_server` refused an identity with the name `127.0.0.1`. Without names it works.
- `H2Socket.connect` refuses private addresses unless `H2Policy.allow_private_ips`, and `http://` unless `allow_http`.
- TLS needs a layer for `tls.Tls`: `tls.Unaudited` (pure Blood, not audited) or `tls.awslc.Live` (FFI).
- `http.parse_retry_after_ns` reads both forms of Retry-After: seconds and a date.
- RS256 (RSASSA-PKCS1-v1_5 with SHA-256), which Google's login needs, is not in Blood: `tls` signs RSA-PSS only and `jwt` has no RS256. What works:
  - The AWS-LC archives that `crypto.awslc` and `tls.awslc` pin (5.19.0-1, for linux-x64, linux-arm64 and macos-arm64) can be named in
    `ffi.archives` of any package. The functions have the prefix `anomaly_awslc_`. `BIO_new_mem_buf`, `PEM_read_bio_RSAPrivateKey` and `RSA_sign`
    have plain signatures, so an `extern service` calls them without C code and without `std.Unsafe`.
  - The signature is the same as the one of `openssl dgst -sha256 -sign`, and `tls.rsa_pkcs1_verify` accepts it.
  - `PEM_read_bio_RSAPrivateKey` could ask for a password on the terminal, so keys with one are refused before the call.
  - It was tried on x86_64 Linux, ARM Linux and macOS 15, in CI. So `openssl` as a child process was not needed, and not tried.
- `tls.ServerKey.expose_secret` of an RSA key gives the length of n in 2 bytes, n, e in 8 bytes, then the private parts.
- A package fetched from Git that depends on another member needs a `Grant` for that member's capabilities from whoever installs it. An FFI package
  as a direct dependency needs only `allow_ffi: true`.
- An FFI package in `test_deps` doesn't work: the test is refused because its package doesn't declare `.Ffi`. In `deps` it works, but only
  the body of a test or of `main` can provide its layers: a helper has to ask for them with `needs`. That is why the tests of `courier_fcm` that
  sign for real are in a package of their own, `dev/fcm_tests/`. `test_deps` don't reach who fetches a package.

## Read from the documentation of Blood 0.0.28, not tried
- `H2Socket.connect` looks up the name before it uses its deadline. `http.DnsLookup` is a blocking `getaddrinfo`, and tasks can't
  outlive their scope, so the lookup can't be bounded.
- `tls.rsa_modpow` is variable-time in its base and meant for public keys only: don't use it with a private key.
When you have measured or tried something here, replace it with what you found.

## Rules for the code
- Written in Blood. The exceptions are `dev/` and the YAML of CI. Never write RSA arithmetic with a private key.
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
