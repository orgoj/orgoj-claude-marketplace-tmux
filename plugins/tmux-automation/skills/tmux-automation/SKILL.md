---
name: tmux-automation
description: Use when automating interactive CLI commands, testing TUI applications, or running terminal agents - provides tmux session management, command automation (send-keys), output capture (capture-pane), and verification patterns. Use for: (1) TUI application testing, (2) Interactive CLI workflows, (3) Long-running process automation, (4) Terminal agent control
---

# Tmux for Interactive CLI

## Overview

Use tmux to interact with terminal programs programmatically - sending commands, capturing output, and verifying results. This skill provides the basics for working with tmux sessions.

**Announce at start**: "I'm using the tmux-automation skill for this CLI workflow."

## When to Use

- **TUI applications**: Interact with htop, vim, textual TUIs
- **Interactive CLI**: Handle prompts from npm, apt-get, installers
- **Long-running processes**: Monitor builds, agents, background jobs

**Do NOT use for**:
- Simple non-interactive commands (use Bash tool directly)
- GUI applications
- Network/API automation (use MCP servers)

## Session Naming Convention

**CRITICAL**: Use memorable names, NO timestamps

```bash
# WRONG
SESSION="test_1735591222"

# RIGHT
SESSION="npm_install_test"
```

**Pattern**: `{project}_{purpose}_{context}`

## Core Commands

| Operation | Command |
|-----------|---------|
| Create session | `tmux new-session -d -s name` |
| Send command | `tmux send-keys -t name 'cmd' Enter` |
| Capture output | `tmux capture-pane -t name -p` |
| Check exists | `tmux has-session -t name` |
| Kill session | `tmux kill-session -t name` |
| List sessions | `tmux list-sessions` |

## Basic Workflow

```bash
SESSION="my_workflow"

# 1. Cleanup trap (always first!)
trap "tmux kill-session -t '$SESSION' 2>/dev/null" EXIT

# 2. Kill existing if present
tmux has-session -t "$SESSION" 2>/dev/null && \
  tmux kill-session -t "$SESSION"

# 3. Create new session
tmux new-session -d -s "$SESSION"

# 4. Send commands
tmux send-keys -t "$SESSION" "your command" Enter
sleep 2  # Wait for completion

# 5. Capture and check output
OUTPUT=$(tmux capture-pane -t "$SESSION" -p)
echo "$OUTPUT" | grep -q "expected" && echo "Success"
```

## Capture Options

```bash
# Current screen only
tmux capture-pane -t "$SESSION" -p

# Full scrollback history
tmux capture-pane -t "$SESSION" -p -S -

# With ANSI colors (for debugging)
tmux capture-pane -t "$SESSION" -p -e
```

## Quick Example

```bash
SESSION="htop_test"
trap "tmux kill-session -t '$SESSION' 2>/dev/null" EXIT

tmux new-session -d -s "$SESSION"
tmux send-keys -t "$SESSION" "htop" Enter
sleep 2

tmux capture-pane -t "$SESSION" -p | grep -q "CPU" && echo "htop running"
```

## Debugging

**Attach to session** for live debugging:

```bash
tmux attach -t "$SESSION"
# Detach: Ctrl+b, then d
```

## Key Principles

1. **Always use trap for cleanup** - Prevent orphaned sessions
2. **Verify session exists** before using
3. **Use `-S -`** for full scrollback history
4. **Test interactively first** - Attach to debug

## References

For advanced patterns and detailed workflows:

- **`references/tui-testing.md`** - TUI testing (keyboard navigation, screen assertions)
- **`references/cli-automation.md`** - Automation workflows (polling, timeouts, process monitoring)
- **`references/patterns.md`** - 25+ reusable recipes (multi-session, verification)
- **`references/troubleshooting.md`** - Common issues and solutions
