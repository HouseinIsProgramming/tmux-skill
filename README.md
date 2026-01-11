# tmux-windows Plugin for Claude Code

Run long-running commands in tmux windows instead of blocking the terminal. Claude automatically uses tmux for dev servers, test suites, and other background processes.

## Features

- **Automatic detection**: Claude uses the skill to run appropriate commands in tmux windows
- **Easy monitoring**: Check output from any window with `/tmux-output`
- **Simple management**: Start, monitor, and kill processes with slash commands
- **Non-blocking**: Continue working while processes run in the background

## Installation

### From GitHub (recommended)

```bash
claude plugin install https://github.com/yourusername/tmux-windows-plugin
```

### Manual Installation

```bash
# Clone the repo
git clone https://github.com/yourusername/tmux-windows-plugin.git

# Install locally
claude plugin install ./tmux-windows-plugin
```

## Requirements

- Claude Code
- tmux installed on your system
- Must be running Claude Code inside a tmux session

## Commands

| Command | Description |
|---------|-------------|
| `/tmux-output` | List all tmux windows |
| `/tmux-output <name>` | Get last 100 lines from a window |
| `/tmux-output <name> 500` | Get last 500 lines from a window |
| `/tmux-run <name> <cmd>` | Run a command in a new window |
| `/tmux-kill <name>` | Kill a window |

## Examples

### Start a dev server
```
/tmux-run server npm run dev
```

### Check server output
```
/tmux-output server
```

### Run tests in background
```
/tmux-run tests npm test --watch
```

### Kill a window
```
/tmux-kill server
```

## How the Skill Works

The `tmux-windows` skill teaches Claude to automatically use tmux windows when running:

- **Dev servers**: `npm run dev`, `python manage.py runserver`, etc.
- **Test suites**: `npm test`, `pytest`, `cargo test`
- **Build watchers**: `npm run build --watch`, `tsc --watch`
- **Log tailers**: `tail -f`, `docker logs -f`
- **Any long-running or high-output command**

Claude will:
1. Create a named tmux window for the process
2. Run the command in that window
3. Continue working in the main window
4. Check output periodically if needed

## Directory Structure

```
tmux-windows-plugin/
├── .claude-plugin/
│   └── plugin.json          # Plugin manifest
├── commands/
│   ├── tmux-output.md       # /tmux-output command
│   ├── tmux-run.md          # /tmux-run command
│   └── tmux-kill.md         # /tmux-kill command
├── skills/
│   └── tmux-windows/
│       └── SKILL.md         # Auto-detection skill
└── README.md
```

## License

MIT
