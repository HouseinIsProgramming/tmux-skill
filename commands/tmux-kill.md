---
description: Kill a tmux window by name
argument-hint: <window-name>
allowed-tools: Bash
---

# Kill tmux Window

Stop and close a tmux window.

## Usage

- `/tmux-kill server` - Kill the window named "server"
- `/tmux-kill tests` - Kill the window named "tests"

## Instructions

```bash
WINDOW_NAME="$ARGUMENTS"

if [ -z "$WINDOW_NAME" ]; then
    echo "Usage: /tmux-kill <window-name>"
    echo ""
    echo "Available windows:"
    tmux list-windows -F '  #{window_index}: #{window_name} (#{pane_current_command})'
    exit 1
fi

# Check if window exists
if tmux list-windows -F '#{window_name}' | grep -q "^${WINDOW_NAME}$"; then
    tmux kill-window -t "$WINDOW_NAME"
    echo "✓ Killed window: $WINDOW_NAME"
else
    echo "Window '$WINDOW_NAME' not found."
    echo ""
    echo "Available windows:"
    tmux list-windows -F '  #{window_index}: #{window_name} (#{pane_current_command})'
fi
```

## Arguments

$ARGUMENTS
