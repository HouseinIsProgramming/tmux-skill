---
description: Get output from a tmux window or list all windows
argument-hint: [window-name] [lines]
allowed-tools: Bash
---

# Get tmux Window Output

Capture and display the output from a tmux window.

## Usage

- `/tmux-output` - List all available windows
- `/tmux-output <window-name>` - Get last 100 lines from the specified window
- `/tmux-output <window-name> 500` - Get last 500 lines

## Instructions

First, check if we're in tmux:
```bash
[ -n "$TMUX" ] && echo "tmux:yes" || echo "tmux:no"
```

If not in tmux, inform the user that this command only works inside a tmux session.

If no arguments provided (`$ARGUMENTS` is empty), list all windows:
```bash
echo "Available tmux windows:"
tmux list-windows -F '  #{window_index}: #{window_name} (#{pane_current_command})'
```

If a window name is provided, capture its output:
```bash
# The first word is the window name, second (optional) is line count
WINDOW_NAME=$(echo "$ARGUMENTS" | awk '{print $1}')
LINES=$(echo "$ARGUMENTS" | awk '{print $2}')
LINES=${LINES:-100}

# Check if window exists
if tmux list-windows -F '#{window_name}' | grep -q "^${WINDOW_NAME}$"; then
    echo "=== Output from window: $WINDOW_NAME (last $LINES lines) ==="
    tmux capture-pane -t "$WINDOW_NAME" -p -S -"$LINES"
else
    echo "Window '$WINDOW_NAME' not found."
    echo ""
    echo "Available windows:"
    tmux list-windows -F '  #{window_index}: #{window_name} (#{pane_current_command})'
fi
```

## Arguments

$ARGUMENTS
