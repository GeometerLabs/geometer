# Geometer

This is where you find Geometer's **downloads, release notes and issue tracker**. Each product has its own folder here, with a README and its release notes. The files that you download are attached to each [GitHub release](https://github.com/GeometerLabs/geometer/releases), not stored in the folders.

## Products

| Product | Folder | Newest release | What is in it |
| --- | --- | --- | --- |
| Geometer Agents | [`agents/`](agents/) | [`v0.3.0`](https://github.com/GeometerLabs/geometer/releases/tag/v0.3.0) | The `geo` command with Geometer Studio, `geo-guard` and `geo-verify`. |
| Geometer Memory | [`memory/`](memory/) | [`memory-v0.1.0`](https://github.com/GeometerLabs/geometer/releases/tag/memory-v0.1.0) | The `geometer-memory` program and the offline `memory-verify` checker. |
| Geometer Trust | [`trust/`](trust/) | [`trust-v0.1.0`](https://github.com/GeometerLabs/geometer/releases/tag/trust-v0.1.0) | The Trust package and the `trust-verify` checker. |
| Geometer Commerce | [`commerce/`](commerce/) | [`commerce-v0.1.0`](https://github.com/GeometerLabs/geometer/releases/tag/commerce-v0.1.0) | The `geometer-commerce` program and the offline `commerce-verify` and `commerce-lint` checkers. |
| Geometer Markets | [`markets/`](markets/) | [`markets-v0.1.0`](https://github.com/GeometerLabs/geometer/releases/tag/markets-v0.1.0) | The `geometer-markets` program, the Python package and `markets-verify`. |
| Geometer Quantum | [`quantum/`](quantum/) | [`quantum-v0.1.0`](https://github.com/GeometerLabs/geometer/releases/tag/quantum-v0.1.0) | The `geometer-quantum` program, `quantum-scan` and `quantum-verify`. |

The source of the open parts is in other repositories: the `geo` command, Guard and the checker in [`geometer-core`](https://github.com/GeometerLabs/geometer-core), the packages for developers in [`geometer-sdk`](https://github.com/GeometerLabs/geometer-sdk), GeometerDB in [`geometer-memory`](https://github.com/GeometerLabs/geometer-memory), and the agent templates in [`geometer-packs`](https://github.com/GeometerLabs/geometer-packs). They are under Apache-2.0.

Found something that went wrong? Please [tell us](#feedback).

## Feedback

Please [open an issue](https://github.com/GeometerLabs/geometer/issues/new/choose): a bug, an install problem, a project where a Geometer product missed something, or a question. Choose the product in the form, and say which version, platform and project you used. Don't paste secrets, customer data or private code you can't share; describe it instead.

Security problems: please report them privately through [GitHub's private vulnerability reporting](https://github.com/GeometerLabs/geometer/security/advisories/new). See also [SECURITY.md](SECURITY.md).

## Terms

`geo`, `geo-guard` and `geo-verify` are open source under the Apache License, Version 2.0, from release 0.2.2, and so are their container images from 0.2.3. The other programs and the earlier releases are used under the [Geometer terms, Version 1.0](TERMS.md). Each download includes the licences and notices of the open-source parts in it.
