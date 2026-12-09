# Geometer Trust

This folder is the Geometer Trust part of the [Geometer releases repository](../README.md). Release notes are in [`releases/`](releases/), one file per version.

Geometer Trust gives your app private storage and private AI, and gives your customers a receipt they can check without trusting you or us. The download has two parts.

- **The SDK** (`@geometer/trust`), with the `trust-init` setup wizard.
- **The verifier** (`trust-verify`), a small open-source program (Apache-2.0) that checks a receipt offline.

## Latest release

[Geometer Trust 0.1.0](releases/0.1.0.md) for macOS (Apple silicon and Intel) and Linux (x86_64 and arm64).

Install the verifier:

```sh
curl -fsSL https://trust.geometer.dev/install.sh | sh
```

Install the SDK:

```sh
npm install https://github.com/GeometerLabs/geometer/releases/download/trust-v0.1.0/geometer-trust-0.1.0.tgz
```

Every release carries `SHA256SUMS`; the release notes show how to check it. The Version 1.0 terms are inside every download (`TERMS.txt`, and `LICENSE` in the SDK package). Documentation is at https://docs.geometer.dev/trust/.

The open checker and the gateway code are in the [`trust/` folder of geometer-verify](https://github.com/GeometerLabs/geometer-verify/tree/main/trust).
