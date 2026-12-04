# Claude Sessions

A desktop app, built as a Claude artifact, that shows every Claude Code session on this computer
around the super-boss robot, like the Dashboard in TermHost.

App (for members of the author's organization): https://claude.ai/artifact/CDk8dV3KydzJ62tX2BG64A

About page (public, runs nothing): https://claude.ai/artifact/F9RtSp44bj2MGNhGr3d66E. Its source is `about.html`; publish it as `index.html` with the `shots/` folder.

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

## Use it outside the organization

Claude lets an app have full access only when it was made in your own organization, unless
Anthropic has approved the app's author. This app's author is not approved, so it cannot be
shared publicly and people outside the organization cannot allow its full access. So instead of installing the
original, publish your own copy. It is then yours, and full access works.

1. Install the [Claude desktop app](https://claude.ai/download) for Mac or Windows, and
   [Claude Code](https://code.claude.com).
2. Get the files: `git clone https://github.com/mintoantony/claude-sessions-app`, or **Code > Download ZIP**
   on GitHub and unzip it.
3. Start Claude Code in that folder (`cd claude-sessions-app`, then `claude`) and ask:

   > Publish index.html and the shots folder as a new artifact titled "Claude Sessions", then
   > declare the desktop capability on it.

   Claude Code needs to be signed in to claude.ai so it can publish artifacts. It replies with
   your artifact's link.
4. Open that link in the Claude desktop app, click **Install as app**, then open the app and click
   **Allow access**.

To update your copy later, pull or download the new files and ask Claude Code to publish them to
your artifact again. Your app updates, and it asks for full access once more for the new version.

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
