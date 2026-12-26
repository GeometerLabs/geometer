# Geometer Agents

This folder has the release notes of Geometer Agents, one file per version, in [`releases/`](releases/). The files to download are on the [releases page](https://github.com/GeometerLabs/geometer/releases/latest).

**Set limits for AI that acts in your business.** You write what the AI may do on its own, what needs a person's approval, and what is blocked. Then you test your AI agent against these rules before it goes live: with a lost reply, a request that is cut short, or a service that crashes. When a rule breaks, Geometer replays the problem, checks your fix, and keeps the check for CI.

## Install

```sh
curl -fsSL https://geometer.dev/install.sh | sh
```

This installs `geo`, `geo-guard` and `geo-verify` on a Mac with Apple silicon, or on Linux. With Node.js you can use npm: `npm install -g @geometer/cli`. That way also works on a Mac with an Intel processor.

What your computer needs, how to check a download, and how to upgrade, go back or uninstall are on one page: [Install Geometer](https://docs.geometer.dev/agents/install/).

## First steps

```sh
geo demo              # see how the rules work, on a simulated system
geo studio            # draw your own system and its rules, in your browser
geo practice --check  # see a full check of a practice agent (this needs Docker)
```

`geo --help` lists every command.

## What it does on your computer

- It runs your agent in **Docker containers on your computer**. Payment, email and other outside services are simulated, so nothing real is charged or sent.
- It changes your project's files only when you ask it to **keep a check**. It then writes that check under `.geometer/regressions/`, so your CI can run it.
- Its records are in `~/.geometer-host`. Set `GEO_HOME` to move them.
- It sends nothing about you or your project anywhere. **There is no telemetry and no account.** The network is used to pull container images, and to call a model only if you choose one.

## Feedback

Please [open an issue](https://github.com/GeometerLabs/geometer/issues/new/choose) and choose the product Agents: a bug, an install problem, a project where Geometer missed something, or a question. Say which version, platform and project you used. Do not paste secrets, customer data or private code. Describe them instead.

Security problems: please report them privately through [GitHub's private vulnerability reporting](https://github.com/GeometerLabs/geometer/security/advisories/new).

## Terms

`geo`, `geo-guard` and `geo-verify` are open source under the Apache License, Version 2.0, from release 0.2.2. The source is at [GeometerLabs/geometer-core](https://github.com/GeometerLabs/geometer-core). Their container images are under the same licence from 0.2.3. Earlier releases and images are used under the [Geometer terms, Version 1.0](../TERMS.md).
