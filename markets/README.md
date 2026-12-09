# Geometer Markets

This folder is the Geometer Markets part of the [Geometer releases repository](../README.md). Release notes are in [`releases/`](releases/), one file per version.

Geometer Markets gives you trading tools with a risk guard in front of every order, and a record you can check afterwards. The core is free forever. Live trading and the paid modules need a monthly plan.

## Latest release

[Geometer Markets 0.1.0](releases/0.1.0.md) for macOS (Apple silicon and Intel), Linux (x86_64 and arm64) and Windows (x86_64).

Install:

```sh
curl -fsSL https://markets.geometer.dev/install.sh | sh
```

Install the Python package (macOS Apple silicon shown, other platforms in the release notes):

```sh
pip install https://github.com/GeometerLabs/geometer/releases/download/markets-v0.1.0/geometer_markets-0.1.0-py3-none-macosx_11_0_arm64.whl
```

Every release carries `SHA256SUMS`; the release notes show how to check it. The Version 1.0 terms are inside every download (`LICENSE-TERMS.txt`). Licences come from hello@geometer.dev. Documentation is at https://docs.geometer.dev/markets/.
