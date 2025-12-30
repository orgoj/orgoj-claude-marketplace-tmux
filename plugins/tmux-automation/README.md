# Tmux Automation Plugin

Tmux automation for testing TUI applications, automating interactive CLI commands, and managing terminal agents.

## Installation

### Add Marketplace

```bash
/plugin marketplace add github.com/orgoj/orgoj-claude-marketplace-tmux
```

### Install Plugin

```bash
/plugin install tmux-automation@tmux
```

### Restart Claude Code

Required for plugin activation.

## Usage

### Quick Start with Command

```bash
/tmux
```

The `/tmux` command directly invokes the tmux-automation skill for quick access to tmux patterns and workflows.

### Use Agent

Ask for tmux automation tasks and the tmux-automation agent will handle them with automated workflow execution.

## Components

- **Skill**: `tmux-automation` - Core tmux patterns and workflows (~400 lines)
  - Session naming conventions (memorable, NO timestamps)
  - Basic session lifecycle
  - Command automation (send-keys, capture-pane)
  - Output verification patterns
  - Error handling and cleanup

- **Command**: `/tmux` - Quick skill invocation
  - Direct access to tmux-automation skill
  - Use when you need quick tmux knowledge

- **Agent**: `tmux-automation` - Automated workflow execution
  - Session management with cleanup traps
  - Command timing and synchronization
  - Output verification and error detection
  - Multi-session support

## Quick Examples

### Test a TUI Application

```bash
SESSION="htop_test"
trap "tmux kill-session -t '$SESSION' 2>/dev/null" EXIT

tmux new-session -d -s "$SESSION"
tmux send-keys -t "$SESSION" "htop" Enter
sleep 2

tmux capture-pane -t "$SESSION" -p | grep -q "CPU"
echo "htop running"
```

### Automate Interactive Installation

```bash
SESSION="npm_install"
trap "tmux kill-session -t '$SESSION' 2>/dev/null" EXIT

tmux new-session -d -s "$SESSION"
tmux send-keys -t "$SESSION" "npm init -y" Enter
sleep 3

tmux capture-pane -t "$SESSION" -p | grep -q "package.json"
```

### Monitor Long-Running Process

```bash
SESSION="build_monitor"
trap "tmux kill-session -t '$SESSION' 2>/dev/null" EXIT

tmux new-session -d -s "$SESSION"
tmux send-keys -t "$SESSION" "npm run build" Enter

# Wait for completion
timeout=300
elapsed=0
while true; do
  OUTPUT=$(tmux capture-pane -t "$SESSION" -p)
  if echo "$OUTPUT" | grep -q "Build complete"; then
    echo "Build succeeded"
    break
  fi
  if [ $elapsed -ge $timeout ]; then
    echo "Build timed out"
    exit 1
  fi
  sleep 5
  elapsed=$((elapsed + 5))
done
```

## Session Naming

**CRITICAL**: Use memorable names, NO timestamps

❌ **WRONG**:
```bash
SESSION="lazyclaude_20251230_143022_test"
```

✅ **RIGHT**:
```bash
SESSION="lazyclaude_marketplace_nav"
SESSION="agent_deploy_prod"
SESSION="tui_build_monitor"
```

**Pattern**: `{project}_{purpose}_{context}`

## Key Features

- **Session Lifecycle**: Create, use, kill with proper cleanup
- **Command Timing**: Sleep, poll for patterns, process monitoring
- **Output Capture**: Full history, with/without colors, periodic
- **Verification**: Content checks, error detection, counting
- **Multi-Session**: Parallel execution, broadcasting
- **Error Handling**: Traps, timeouts, retry logic

## Reference Documentation

The skill includes comprehensive reference documentation:

- **`references/tui-testing.md`** - TUI application testing (keyboard navigation, screen assertions, modal testing)
- **`references/cli-automation.md`** - Interactive CLI workflows (prompts, long-running processes, agent control)
- **`references/patterns.md`** - 25+ reusable automation recipes (session management, verification, multi-session)
- **`references/troubleshooting.md`** - Common issues and solutions (debugging, timing, cleanup problems)

## Best Practices

1. **Always use trap for cleanup** - `trap "tmux kill-session -t '$SESSION'" EXIT`
2. **Set reasonable timeouts** - Don't wait forever
3. **Verify assumptions** - Check session exists before use
4. **Capture full history** - Use `-S -` flag
5. **Test interactively first** - Attach to session for debugging
6. **Use memorable session names** - Easy to identify and debug
7. **Handle errors gracefully** - Check for failure patterns
8. **Log everything** - Save output for debugging

## Author

Michael Heca <michael.heca@gmail.com> (@orgoj)

## License

MIT

## Links

- [Marketplace README](../../README.md)
- [CHANGELOG](../../CHANGELOG.md)
- [Repository](https://github.com/orgoj/orgoj-claude-marketplace-tmux)
