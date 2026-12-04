# Claude Sessions

A desktop app, built as a Claude artifact, that shows every Claude Code session on this computer
around the super-boss robot, like the Dashboard in TermHost.

Artifact: https://claude.ai/artifact/CDk8dV3KydzJ62tX2BG64A

![Dashboard](shots/1-dashboard.webp)

## What it does

- Shows each live Claude Code session wired to the robot in the middle. Cyan is running, amber is
  waiting for you, violet is idle. Drag a session to move it.
- Shows plan usage (5-hour and 7-day limits, with reset countdowns) and session counts.
- Click a session to open it in a terminal window inside the app (`claude --resume <id>`).
  Open several and arrange them as free windows, tabs, a vertical stack or a single row.
- Past sessions: a pop-up list from `~/.claude/history.jsonl`. Open one inside the app, or in
  TermHost when it is installed, otherwise PowerShell (Windows) or Terminal (Mac).
- Click the robot to open a Super Boss session that sums up the other sessions.

| Floating windows | Side by side | Past sessions |
|---|---|---|
| ![Floating windows](shots/2-float.webp) | ![Row layout](shots/3-row.webp) | ![Past sessions](shots/4-past.webp) |

Screenshots use sample sessions.

## Install

1. Open the artifact link in the Claude desktop app for Mac or Windows.
2. Click **Install as app**.
3. Open the app and click **Allow access**. It needs full access to read `~/.claude` and run terminals.

Full access is only allowed for people in the artifact owner's organization.

## What it reads

| Source | For |
|---|---|
| `~/.claude/sessions/*.json` | Live sessions (checked against running process ids) |
| `~/.claude/super-boss/data/tasks/<id>.json` | Each session's super-boss name and task |
| `<temp>/claude/statusline-usage-cache.json` | Plan usage, when a status line writes it |
| `~/.claude/history.jsonl` | Past sessions |

## Changing it

The whole app is `index.html`. Publish `index.html` and `shots/` to the artifact after a change; every
installed copy updates, and each person allows full access again for the new version.
