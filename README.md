# standup-summary

Automated daily standup summary generator for developers using [Claude Code](https://claude.com/claude-code).

It pulls context from your local git history (all branches, including unpushed work), your GitHub PRs, and your Claude Code session files, then asks Claude to write a short, informal paragraph summarizing what you did since the last standup. A macOS notification fires when the summary is ready.

## What it does

On Monday it covers Thursday and Friday, on Wednesday it covers Monday and Tuesday, on Friday it covers Wednesday and Thursday. The summary skips PR numbers and ticket IDs so you can paste it straight into your team chat.

## Requirements

- macOS (uses `launchd` and optionally `terminal-notifier`)
- [Claude Code CLI](https://claude.com/claude-code) installed and logged in
- [GitHub CLI](https://cli.github.com) (`gh`) authenticated
- [terminal-notifier](https://github.com/julienXX/terminal-notifier) for desktop notifications (optional): `brew install terminal-notifier`

## Install

```bash
git clone https://github.com/ihcene/standup-summary.git
cd standup-summary
chmod +x standup-summary
cp standup-summary ~/bin/standup-summary   # or anywhere in your PATH
```

## Configure

The script is configured through environment variables:

| Variable | Description | Default |
|---|---|---|
| `STANDUP_PROJECT_DIR` | Absolute path to the git repo to analyze | **required** |
| `STANDUP_GIT_AUTHOR` | Git author name to filter commits | `git config user.name` |
| `STANDUP_OUTPUT_DIR` | Directory where the summary Markdown and HTML files are written | `/tmp` |

## Run it once to test

```bash
STANDUP_PROJECT_DIR=/absolute/path/to/your/repo ~/bin/standup-summary
```

The summary will be written to `$STANDUP_OUTPUT_DIR/standup-summary-YYYY-MM-DD.md`, rendered as an HTML page next to it (`.html`) with the main topics in bold, and opened in your browser. A notification will pop up when it's ready.

## Schedule it with launchd

Cron on macOS cannot access your Keychain, so Claude Code authentication fails from cron. Use `launchd` instead:

1. Copy `com.example.standup.plist` to `~/Library/LaunchAgents/com.yourname.standup.plist`
2. Edit the `Label` to match the file name and update the `ProgramArguments` with your absolute paths and project dir
3. Load it:

```bash
launchctl load ~/Library/LaunchAgents/com.yourname.standup.plist
```

The default schedule fires at 10:25 on Mondays, Wednesdays, and Fridays. Adjust the `StartCalendarInterval` entries to taste.

To trigger it manually for testing:

```bash
launchctl start com.yourname.standup
```

## How it works

The script sends a prompt to Claude Code asking it to inspect:

- `git log --all --author=<you>` across all local branches, including unpushed ones
- `gh pr list --author=@me --state=all` for PRs you opened, merged, or reviewed
- `git branch -a` for any work-in-progress branches
- Claude Code session files in `~/.claude/projects/<encoded-project-path>/` for the relevant days, scanning all user messages in each session (not just the first one) so resumed sessions used for different tasks are captured

Claude then writes a short paragraph per day and saves it to the output file, bolding the main topic of each item.

## License

MIT
