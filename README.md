# fledge-dashboard

A fledge plugin that serves an interactive project dashboard in your browser.

## Install

```bash
fledge plugins install corvid-agent/fledge-dashboard
```

## Usage

```bash
fledge dashboard
```

Opens a local dashboard at `http://localhost:8111` showing:

- **Project info** — name, version, language, fledge.toml status
- **Health checks** — git repo, fledge CLI, config presence
- **Git overview** — current branch, latest tag, uncommitted changes
- **Recent commits** — last 10 commits
- **Tasks** — all tasks defined in fledge.toml

## Configuration

Set `FLEDGE_DASHBOARD_PORT` to change the default port (8111).
