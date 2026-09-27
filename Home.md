# GitSeer

Self-hosted CI/CD and pull-request operations console for [Gitea](https://gitea.com) and [GitHub](https://github.com) (dual-forge). Aggregates repositories, open PRs, Actions/workflow runs, and attention items into one ACL-aware UI. Each forge stays the system of record; GitSeer syncs via API and webhooks.

Login: bootstrap password and/or Gitea OAuth and GitHub OAuth (Authorization Code + PKCE). GitHub inventory sync still uses a service PAT. GitLab and Bitbucket are Coming Soon. No forge fork, no per-repo agents, no SaaS dependency.

| | |
|--|--|
| **Source** | [github.com/ncdlabs/gitseer](https://github.com/ncdlabs/gitseer) |
| **License** | Apache-2.0 |
| **Maintainer** | [ncdLabs](https://ncdlabs.com) |
| **In-repo README** | [README.md](https://github.com/ncdlabs/gitseer/blob/main/README.md) |
| **In-repo docs** | [docs/](https://github.com/ncdlabs/gitseer/tree/main/docs) |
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

## Features

- **Dashboard** — summary + progressive stats (Now / 1 / 7 / 30 / 90 day windows)
- **Inbox** — authored / review / failing CI / blocked-on-me queue with saved filters
- **Attention** — severities `critical` / `warning` / `waiting`; mutes/snoozes; optional log tail
- **Repositories** — health rollup + failure clusters; deep-link detail
- **Pull requests** — CI + review badges across accessible repos
- **Pipelines** — runs grouped by action; rerun/cancel; Active Actions flyout / pop-out
- **Notifications** — self-hosted SMTP + Slack/Discord/generic HTTPS (no ncdLabs relay)
- **Setup wizard** — Prepare (encryption) → forge picker → Connect → Validate → Finish
- **Settings** — Preferences / Integration / Access / Notifications / Status
- **Ops** — SSE live updates, Prometheus metrics, retention purge, backup/restore CLI
- Optional Gitea custom-template UI links (`install-ui` / Download Gitea UI Snippets)

## Out of scope

- Writing workflow YAML, owning runners, or replacing forge Actions
- GitLab / Bitbucket forge clients (Coming Soon — ask before implementing)
- Redis / WebSockets
- ncdLabs-hosted notification relay

## Specs (in-repo)

- [PRD / technical spec](https://github.com/ncdlabs/gitseer/blob/main/docs/prd-spec.md)
- [Implementation plan](https://github.com/ncdlabs/gitseer/blob/main/docs/implementation-plan.md)
