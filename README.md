> **Status: Superseded / Consolidated (Geometer 2.0 Revamp — 21 Dec 2026)**
> This repository is retained intact pending post-release archival verification; historical release notes and folders have not been deleted.
> **Replaced by:** GitHub Releases on [`geometer`](https://github.com/GeometerLabs/geometer) and the unified download table in [`public-web`](https://github.com/GeometerLabs/public-web) / [`geometer-docs`](https://github.com/GeometerLabs/geometer-docs).
> See **[REVAMP_MIGRATION.md](REVAMP_MIGRATION.md)** for the full destination map, salvage baseline, and pre-archival recovery checklist.

# Geometer

Geometer's **downloads, release notes and issue tracker**. Each Geometer product has its own folder here, with its own README and release notes. The product's source is not public; the verifiers and the record formats are open source under Apache-2.0 in [geometer-verify](https://github.com/GeometerLabs/geometer-verify), so anyone can check what a Geometer product produced without trusting us.

## Products

| Product | Folder | What is in it |
| --- | --- | --- |
| Geometer Agents | [`agents/`](agents/) | The Mac app, the `geo` terminal command and the Docker image for CI. [What it does, first steps](agents/README.md), and [release notes](agents/releases/). |
| Geometer Memory | [`memory/`](memory/) | The `geometer-memory` binary, desktop launchers and the offline `memory-verify` checker. Nothing is published yet. |
| Geometer Trust | [`trust/`](trust/) | The npm package `@geometer/trust` and the `trust-verify` binaries. Nothing is published yet. |
| Geometer Commerce | [`commerce/`](commerce/) | The `geometer-commerce` binary and the offline `commerce-verify` and `commerce-lint` checkers. Nothing is published yet. |
| Geometer Markets | [`markets/`](markets/) | The `geometer-markets` Order Guard binary, offline Python platform wheels (`geometer_markets-*.whl`) and `markets-verify`. Nothing is published yet. |
| Geometer Quantum | [`quantum/`](quantum/) | The `geometer-quantum` binary, `quantum-scan`, `quantum-verify` and air-gapped bundles. Nothing is published yet. |

Adding a product means adding a folder here and a row to this table (and to the matching table in geometer-verify).

Files you download are attached to each [GitHub release](https://github.com/GeometerLabs/geometer/releases), not stored in these folders. Release tags of Geometer Agents look like `v0.1.0`. The current release is 0.1.0. Earlier alpha releases stay on the [releases page](https://github.com/GeometerLabs/geometer/releases) for reference.

Found something that went wrong? Please [tell us](#feedback).

## Feedback

Please [open an issue](https://github.com/GeometerLabs/geometer/issues/new/choose): a bug, an install problem, a project where a Geometer product missed something, or a question. Choose the product in the form, and say which version, platform and project you used. Don't paste secrets, customer data or private code you can't share; describe it instead.

Security problems: please report them privately through [GitHub's private vulnerability reporting](https://github.com/GeometerLabs/geometer/security/advisories/new). See also [SECURITY.md](SECURITY.md).

## Terms

Geometer's programs are used under the [Geometer terms, Version 1.0](TERMS.md). Each download includes the licences and notices of the open-source components it contains.
