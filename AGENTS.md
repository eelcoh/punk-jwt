# For agents working on this package

This is a [punk-lang](https://github.com/eelcoh/punk) library. Read the
language reference at `~/.punk/current/share/punk/llms.txt` (or
`src/punk/llms.txt` in the punk repository). See **Style → Design a package
API** for module exports, effects and tests.

`main.roc` exposes `Jwt`. Keep the module independent of platform
capabilities and validate the protected header and claims after MAC
verification. Keep the pinned JSON dependency in `vendor/json/`.

`test/PackageTest.punk` imports the public API through the manifest.

```
punk fmt Jwt.punk Base64Url.punk test/*.punk
punk check --json test/PackageTest.punk
punk test test/PackageTest.punk
```

The skill `punk-check-loop` explains the error codes.
