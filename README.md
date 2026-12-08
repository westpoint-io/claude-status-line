# claude-status-line

A Catppuccin Mocha Blue status line for [Claude Code](https://claude.com/claude-code).

![theme: catppuccin-mocha](https://img.shields.io/badge/theme-catppuccin--mocha-89b4fa)

Responsive single-line / two-line status line that shows:

- 🤖 **Model** — current model display name
- **Context bar** — 8-block usage bar (`█░`) that shifts green → yellow → peach → red as the context fills, with `used/total` (e.g. `120k/400k`); the bar fills toward the auto-compact point (100% = compaction)
- 🌿 **Branch + PR** — current git branch and open PR number (via `gh`)
- 📁 **Directory** — working directory name
- **Git diff stats** — `N files +insertions -deletions` (staged + unstaged)
- **Rate limits** — `5h` and `7d` usage percentages with reset countdowns

It measures the visible width of all segments (stripping ANSI, correcting for emoji double-width) and collapses to two lines when the terminal is too narrow to fit one.

## Install

### Option A — let Claude Code do it

Paste this to Claude Code:

> Clone https://github.com/westpoint-io/claude-status-line, copy `statusline.sh` to `~/.claude/statusline.sh`, make it executable, and add a `statusLine` block to `~/.claude/settings.json` pointing at it.

Then restart Claude Code (or run `/config` and reload).

### Option B — manual

```bash
# 1. Grab the script
curl -fsSL https://raw.githubusercontent.com/westpoint-io/claude-status-line/main/statusline.sh \
  -o ~/.claude/statusline.sh
chmod +x ~/.claude/statusline.sh
```

Then add this to `~/.claude/settings.json`:

```json
{
  "statusLine": {
    "type": "command",
    "command": "bash ~/.claude/statusline.sh"
  }
}
```

Restart Claude Code to pick it up.

## Requirements

- `bash`, `jq`, `git`, `sed`, `tput` (standard on macOS / most Linux)
- `gh` (optional) — used to show the open PR number
- A terminal with **truecolor (24-bit)** support for the Catppuccin palette

## Customizing

Colors are defined as truecolor escapes at the top of `statusline.sh` (`c_blue`, `c_green`, etc.). Swap the RGB values to retheme. Icons (`icon_model`, `icon_branch`, `icon_folder`) are plain variables near the top too.
