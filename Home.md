# GitSeer

GitSeer is a self-hosted **CI/CD and pull-request operations console** for [Gitea](https://gitea.com) and [GitHub](https://github.com) (dual-forge). It aggregates repositories, open PRs, Actions/workflow runs, and attention items into one ACL-aware UI so operators can answer:

> **What requires my attention right now?**

Each forge remains the system of record. GitSeer discovers and syncs via the forge API, stays current with webhooks, and authenticates users through bootstrap password and/or Gitea OAuth and GitHub OAuth (Authorization Code + PKCE). GitLab and Bitbucket are Coming Soon.

**Native experience. External architecture.** — no forge fork, no per-repo agents, no SaaS dependency.

| | |
|--|--|
| **Source** | [github.com/ncdlabs/gitseer](https://github.com/ncdlabs/gitseer) |
| **License** | Apache-2.0 |
| **Maintainer** | [ncdLabs](https://ncdlabs.com) |
| **In-repo README** | [README.md](https://github.com/ncdlabs/gitseer/blob/main/README.md) |
| **In-repo docs** | [docs/](https://github.com/ncdlabs/gitseer/tree/main/docs) (same guides, versioned with the code) |
| **Live** | [gitseer.ncdlabs.com](https://gitseer.ncdlabs.com) |

## Guides

- [Getting Started](Getting-Started)
- [Install](Install)
- [Architecture](Architecture)
- [Features](Features)
- [Configuration](Configuration)
- [Authentication and ACL](Authentication-and-ACL)
- [Setup Wizard](Setup-Wizard)
- [Attention Engine](Attention-Engine)
- [API Reference](API-Reference)
- [Webhooks and Sync](Webhooks-and-Sync)
- [Deployment](Deployment)
- [Operations](Operations)
- [Development](Development)
- [Troubleshooting](Troubleshooting)

## What ships

- **Dashboard** — summary + progressive stats (Now / 1 / 7 / 30 / 90 day windows)
- **Inbox** — personal authored / review / failing CI / blocked-on-me queue with saved filters
- **Attention** — severities `critical` / `warning` / `waiting`, mutes/snoozes, optional log tail
- **Repositories** — health rollup + failure clusters; deep-link detail
- **Pull requests** — CI + review badges across accessible repos
- **Pipelines** — runs grouped by action; rerun/cancel; Active Actions flyout / pop-out
- **Notifications** — self-hosted SMTP + Slack/Discord/generic HTTPS (no ncdLabs relay)
- **Setup wizard** — Prepare (encryption) → forge picker → Connect → Validate → Finish
- **Settings** — Preferences / Integration / Access / Notifications / Status
- **SSE** live updates, Prometheus metrics, retention purge, backup/restore CLI
- Optional Gitea custom-template UI links (`install-ui` / Download Gitea UI Snippets)

## Explicitly out of scope (current slice)

- Writing workflow YAML, owning runners, or replacing forge Actions
- GitLab / Bitbucket forge clients (Coming Soon — ask before implementing)
- Redis / WebSockets
- ncdLabs-hosted notification relay

## Specs (in-repo)

- [PRD / technical spec](https://github.com/ncdlabs/gitseer/blob/main/docs/prd-spec.md)
- [Implementation plan](https://github.com/ncdlabs/gitseer/blob/main/docs/implementation-plan.md)
