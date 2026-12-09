# Geometer Memory

This folder is the Geometer Memory part of the [Geometer releases repository](../README.md). Release notes are in [`releases/`](releases/), one file per version.

Geometer Memory is a private memory for your AI agents that remembers what happened, who may see it, and can prove it later with a receipt anyone can check offline. The download has two programs.

- **`geometer-memory`**, the command-line program with the private console and MCP.
- **`memory-verify`**, a small open-source program (Apache-2.0) that checks a receipt offline.

## Latest release

[Geometer Memory 0.1.0](releases/0.1.0.md) for macOS (Apple silicon and Intel) and Linux (x86_64 and arm64).

Without a licence it is a free local trial (one machine, one workspace); a licence signed by Geometer is needed for real use. `memory-verify` is always free.

```sh
curl -fsSL https://memory.geometer.dev/install.sh | sh
```

Every release carries `SHA256SUMS`; the release notes show how to check it. The Version 1.0 terms are inside every download (`TERMS.txt`). Documentation is at https://docs.geometer.dev/memory/.
