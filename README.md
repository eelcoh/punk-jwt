# JWT signing and verification for punk-lang

A pure JWT package with an HS256 profile for the Notes API. The caller
supplies verification for one trusted issuer and a Unix timestamp in
seconds. On success, the package returns the verified issuer and subject.

An app uses a release by its URL, which the release notes give. The file
name is the BLAKE3 hash of the bundle, so the URL pins exactly that code:

```
app [main!] { Platform: platform "server", Tokens: "https://github.com/eelcoh/punk-jwt/releases/download/v0.1.0/<hash>.tar.zst" }

import Tokens.Jwt
```

An app beside a local checkout can also reference the package by path.

```
app [main!] { Platform: platform "cli", Tokens: "punk-jwt/src/main.roc" }

import Tokens.Jwt
```

On punk's server platform (punk v0.1.5 or later), read the key with
`Config.signingKey "JWT_KEY"` (a `Secret` of at least 32 bytes) and check
the MAC with `Secret.verifyHmacSha256!`; the host computes it and the key
never reaches app code:

```
verifyToken! : Settings -> Int -> Str => Result Jwt.Identity Jwt.Error
verifyToken! = fn settings, now, token ->
    unchecked = try Jwt.prepare token
    { signingInput, mac } = Jwt.macInput unchecked
    verified = Secret.verifyHmacSha256! signingInput mac settings.jwtKey
    Jwt.finish settings.policy now verified unchecked
```

Set `Jwt.Policy` from trusted configuration. It contains the issuer,
audience and protected `typ` value expected by the app. Bind the verifier
to that issuer's key. Use a cryptographic library's HMAC-SHA256 verifier
and a high-entropy key of at least 32 bytes.

- Call `Jwt.verify verifyMac policy now token` when verification is pure.
- For a hosted verifier, call `Jwt.prepare token` and get its
  `Jwt.macInput`. Pass `signingInput` and `mac` to the host, then pass the
  verdict and the same unchecked token to `Jwt.finish policy now verified unchecked`.
  The application holds the key and clock at this boundary.

## Signing

An app that issues its own tokens signs them with the same policy:

```
grant = { subject = account.id, issuedAt = now, expiresAt = now + 3600 }
token = Jwt.sign signMac settings.policy grant
```

A `Jwt.Grant` always has `expiresAt`, so a token without `exp` does not
compile. The token has the header `{"alg":"HS256","typ":<tokenType>}` and
the claims `iss`, `aud`, `sub`, `iat` and `exp`. `Jwt.sign` refuses an
empty subject, issuer, audience or `typ`, and an `expiresAt` that is not
after `issuedAt`.

On punk's server platform the key stays in the host:
`Secret.signHmacSha256!` computes the MAC, as `Secret.verifyHmacSha256!`
checks it:

```
signToken! : Settings -> Jwt.Grant => Result Str Jwt.Error
signToken! = fn settings, grant ->
    unsigned = try Jwt.unsigned settings.policy grant
    mac = Secret.signHmacSha256! (Jwt.toSign unsigned) settings.jwtKey
    Jwt.signed unsigned mac
```

`Jwt.signed` refuses a MAC that is not 32 bytes, such as the empty list
the host gives for a key shorter than 32 bytes.

## Verification

The package reads the claims only after a successful MAC check and header
validation. It accepts compact JWTs up to 8 KiB with an `HS256` header and
the configured `typ`. It requires `iss`, `aud`, `sub` and `exp`, and also
checks `nbf` when present. It accepts either audience representation,
uses whole-second timestamps without clock leeway, and rejects duplicate
header or claim names. The app uses the verified issuer and subject to
identify its local account.

See [JWT](https://www.rfc-editor.org/rfc/rfc7519.html),
[HS256](https://www.rfc-editor.org/rfc/rfc7518.html#section-3.2) and
[JWT Best Current Practices](https://www.rfc-editor.org/rfc/rfc8725.html).

## Package layout

Roc's `src/main.roc` manifest lists the public `Jwt` module and its
dependencies. The package's local dependencies live below that manifest,
so their relative paths stay within the package.

```text
src/
  main.roc
  Jwt.punk
  base64url/
    main.roc
    Base64Url.punk
test/
  Base64UrlTest.punk
  PackageTest.punk
  Vectors.punk
```

Base64url has its own manifest and can be imported independently via
`punk-jwt/src/base64url/main.roc`. `Base64Url.decode maxBytes text` checks
the encoded byte limit before decoding. It rejects padding, characters
outside the URL-safe alphabet and nonzero unused bits in the final digit.
See [RFC 4648](https://www.rfc-editor.org/rfc/rfc4648.html#section-3.5) and
[JWS compact serialization](https://www.rfc-editor.org/rfc/rfc7515.html#section-3.1).

## Publish

Push a tag (`git tag v1.0.0 && git push origin v1.0.0`):
`.github/workflows/release.yml` checks and tests the package with punk
v0.1.12, bundles `src/main.roc` with `punk bundle` and attaches the bundle to a GitHub
release whose notes give the URL.

## Check the package

```
punk fmt --check src/Jwt.punk src/base64url/Base64Url.punk test/Base64UrlTest.punk test/PackageTest.punk test/Vectors.punk
punk check --json test/Base64UrlTest.punk
punk test test/Base64UrlTest.punk
punk check --json test/PackageTest.punk
punk test test/PackageTest.punk
```

`.github/workflows/check.yml` runs these on every pull request, with punk
v0.1.12.

The test apps import each package through its manifest. The JWT fixtures
use HMAC-SHA256 MACs computed independently with Python's `hmac`.

The JSON dependency is pinned by release URL and BLAKE3 hash to
[`eelcoh/punk-json` v1.0.0](https://github.com/eelcoh/punk-json/releases/tag/v1.0.0)
in `src/main.roc`.
