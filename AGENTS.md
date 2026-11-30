# For agents working on this package

This is a [punk-lang](https://github.com/eelcoh/punk) library. Read the
language reference at `~/.punk/current/share/punk/llms.txt` (or
`src/punk/llms.txt` in the punk repository). See **Style → Design a package
API** for module exports, effects and tests.

`src/main.roc` exposes `Jwt`. Keep the module independent of platform
capabilities and validate the protected header and claims after MAC
verification. Keep the standalone Base64url package and the pinned JSON
dependency under `src/` so the manifest can use relative paths.

The test apps in `test/` import each public API through its manifest.

```
punk fmt src/*.punk src/base64url/*.punk test/*.punk
punk check --json test/Base64UrlTest.punk
punk test test/Base64UrlTest.punk
punk check --json test/PackageTest.punk
punk test test/PackageTest.punk
```

The skill `punk-check-loop` explains the error codes.
