# statusline

My [Claude Code](https://claude.com/claude-code) status line:

```
~/C/C/pj | O5.5 | ctx: ▓▓▓▓░░░░░░ 42% | 5h: ▓▓▓▓▓▓░░░░ 63% | 7d: ▓░░░░░░░░░ 12%
```

- Shortened path, short model name, bars for context, 5-hour and 7-day usage
- Bars turn yellow at 50% and red at 80%; collapses to plain percentages on narrow terminals
- Also writes the plain text to `~/.claude/statusline-output.txt`

Needs `jq`.

## Install

```sh
git clone https://github.com/achinhchin/statusline ~/.claude/statusline
```

Then in `~/.claude/settings.json`:

```json
"statusLine": { "type": "command", "command": "sh ~/.claude/statusline/statusline.sh" }
```
