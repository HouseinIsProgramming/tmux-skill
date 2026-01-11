---
description: Run a command in a new tmux window
argument-hint: <window-name> <command>
allowed-tools: Bash
---

# Run Command in tmux Window

Start a command in a new named tmux window.

## Usage

- `/tmux-run server npm run dev` - Run dev server in window named "server"
- `/tmux-run tests npm test --watch` - Run tests in window named "tests"
- `/tmux-run logs tail -f app.log` - Tail logs in window named "logs"

## Instructions

First, check if we're in tmux:
```bash
[ -n "$TMUX" ] && echo "tmux:yes" || echo "tmux:no"
```

If not in tmux, inform the user and run the command normally instead.

Parse the arguments - first word is window name, rest is the command:
```bash
WINDOW_NAME=$(echo "$ARGUMENTS" | awk '{print $1}')
COMMAND=$(echo "$ARGUMENTS" | cut -d' ' -f2-)

if [ -z "$WINDOW_NAME" ] || [ -z "$COMMAND" ]; then
    echo "Usage: /tmux-run <window-name> <command>"
    echo "Example: /tmux-run server npm run dev"
    exit 1
fi

# Check if window already exists
if tmux list-windows -F '#{window_name}' | grep -q "^${WINDOW_NAME}$"; then
    echo "Window '$WINDOW_NAME' already exists."
    echo "Kill it first with: tmux kill-window -t $WINDOW_NAME"
    echo "Or use a different name."
    exit 1
fi

# Create new window with command
tmux new-window -n "$WINDOW_NAME" "$COMMAND"

echo "✓ Started in tmux window: $WINDOW_NAME"
echo "  Command: $COMMAND"
echo ""
echo "To view output: /tmux-output $WINDOW_NAME"
echo "To kill window: tmux kill-window -t $WINDOW_NAME"
```

## Arguments

$ARGUMENTS
