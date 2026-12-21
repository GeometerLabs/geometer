# Revamp Migration Notice — `geometer-releases`

## 1. Status

**Superseded / Consolidated under Geometer 2.0 Revamp (21 Dec 2026)** — Ready for archival after parity & recovery verification.

Existing release notes, product subfolders (`agents/`, `commerce/`, `markets/`, `memory/`, `quantum/`, `trust/`), and policies (`SECURITY.md`, `TERMS.md`) are intentionally retained intact until the archival wave completes after the full Geometer 2.0 release cycle. Future releases and downloads are served directly from GitHub Releases on `geometer` and the unified download table on `public-web` / `geometer-docs`.

## 2. Source Baseline

| Field | Value |
| :--- | :--- |
| **Repository** | `geometer-releases` (`https://github.com/GeometerLabs/geometer.git`) |
| **Baseline `main` Commit SHA** | `8d8f2d4e28fb6e3b8792726a078fd96c40a9643e` |
| **Salvage Backup Branch** | `backup/main-pre-revamp-2026-12-21` |
| **Salvage Git Bundle** | `.revamp-salvage/2026-12-21/bundles/geometer-releases.bundle` |

## 3. Where Everything Moved (Destination Map)

| Legacy Path / Capability | Successor Repository | Destination & Notes |
| :--- | :--- | :--- |
| Binary release artifacts, checksums, release tags & issue tracking (`agents/`, `commerce/`, `markets/`, `memory/`, `trust/`) | **`geometer`** | Replaced by native **GitHub Releases** on Geometer Core (`geometer`) (with standalone `quantum` publishing its own releases). |
| Public download index, install snippets & release matrix (`README.md`, product release tables) | **`public-web`** & **`geometer-docs`** | Replaced by the unified download table and installation guides in `public-web` and `geometer-docs`. |

## 4. Pre-Archival Recovery Checklist

Complete and sign off every check before archiving or retiring `geometer-releases`:

- [ ] **Git bundle restore verification:** Clone `.revamp-salvage/2026-12-21/bundles/geometer-releases.bundle` into a clean temp directory and verify `git rev-parse main` equals `8d8f2d4e28fb6e3b8792726a078fd96c40a9643e`.
- [ ] **Consumer cutover check:** Confirm all install scripts, Homebrew/npm/PyPI links, `public-web` download tables, and `geometer-docs` install pages point to GitHub Releases on `geometer` (and standalone `quantum` where applicable), with no broken historical download URLs.
- [ ] **Issue & policy transfer check:** Verify open issues, `SECURITY.md`, and `TERMS.md` references are transferred or mirrored in `geometer` and `public-web`.
- [ ] **Owner sign-off:** Release owner verifies historical tags/checksums remain accessible and approves archival/retirement.
