---
name: tmux-automation
description: Use when automating interactive CLI commands, testing TUI applications, or running terminal agents - provides tmux session management, command automation (send-keys), output capture (capture-pane), and verification patterns. Use for: (1) TUI application testing, (2) Interactive CLI workflows, (3) Long-running process automation, (4) Terminal agent control
---

# Tmux Automation

## Overview

Automate interactive CLI commands, test TUI applications, and manage terminal agents using tmux. Use this skill when you need to interact with terminal programs programmatically - sending commands, capturing output, and verifying results.

**Announce at start**: "I'm using the tmux-automation skill to automate this CLI workflow."

## When to Use

- **TUI testing**: Test terminal applications (htop, vim, textual TUIs)
- **Interactive CLI**: Automate prompts (npm, apt-get, installers)
- **Long-running processes**: Monitor builds, agents, background jobs
- **Terminal agents**: Control interactive CLI tools and AI agents

**Do NOT use for**:
- Simple non-interactive commands (use Bash tool directly)
- GUI applications
- Network/API automation (use MCP servers)

## Session Naming Convention

**CRITICAL**: Use memorable names, NO timestamps

❌ **WRONG**:
```bash
SESSION="lazyclaude_20251230_143022_test"
SESSION="test_1735591222"
```

✅ **RIGHT**:
```bash
SESSION="lazyclaude_marketplace_nav"
SESSION="agent_deploy_prod"
SESSION="tui_build_monitor"
SESSION="npm_install_test"
```

**Pattern**: `{project}_{purpose}_{context}`

**Benefits**:
- Easy to remember and identify
- Simple to attach manually for debugging
- No timestamp precision issues
- Human-friendly

## Core Concepts

### Basic Commands

| Operation | Command |
|-----------|---------|
| Create session | `tmux new-session -d -s name` |
| Send command | `tmux send-keys -t name 'cmd' Enter` |
| Capture output | `tmux capture-pane -t name -p > out.txt` |
| Check exists | `tmux has-session -t name` |
| Kill session | `tmux kill-session -t name` |
| List sessions | `tmux list-sessions` |

### Session Lifecycle

```bash
# 1. Create
tmux new-session -d -s "my_session"

# 2. Use
tmux send-keys -t "my_session" "command" Enter

# 3. Capture
tmux capture-pane -t "my_session" -p > output.txt

# 4. Cleanup
tmux kill-session -t "my_session"
```

**ALWAYS use trap for cleanup**:
```bash
trap "tmux kill-session -t 'my_session' 2>/dev/null" EXIT INT TERM
```

## Workflow

### Phase 1: Setup

```bash
SESSION="my_workflow_test"

# Kill existing if present
tmux has-session -t "$SESSION" 2>/dev/null && \
  tmux kill-session -t "$SESSION"

# Create new session
tmux new-session -d -s "$SESSION"

# Verify creation
if ! tmux has-session -t "$SESSION" 2>/dev/null; then
  echo "Failed to create session"
  exit 1
fi
```

### Phase 2: Command Automation

```bash
# Send command
tmux send-keys -t "$SESSION" "your command here" Enter

# Wait for completion (choose method)

# Method A: Sleep (simple)
sleep 5

# Method B: Poll for pattern (reliable)
timeout=30
elapsed=0
while ! tmux capture-pane -t "$SESSION" -p | grep -q "expected_text"; do
  if [ $elapsed -ge $timeout ]; then
    echo "Timeout"
    exit 1
  fi
  sleep 1
  elapsed=$((elapsed + 1))
done

# Method C: Process monitoring (precise)
tmux send-keys -t "$SESSION" "long_command & echo $! > /tmp/cmd.pid" Enter
while [ -f /tmp/cmd.pid ] && kill -0 $(cat /tmp/cmd.pid) 2>/dev/null; do
  sleep 1
done
```

### Phase 3: Output Capture

```bash
# Capture full history
tmux capture-pane -t "$SESSION" -p -S - > output.txt

# Capture with colors (for debugging)
tmux capture-pane -e -t "$SESSION" -p > colored.txt

# Capture to buffer
tmux capture-pane -t "$SESSION" -p | tmux load-buffer -w -
```

### Phase 4: Verification

```bash
# Check for expected output
if grep -q "expected_text" output.txt; then
  echo "Success"
else
  echo "Failed - expected text not found"
  exit 1
fi

# Check for errors
if grep -iE "error|failed|exception" output.txt; then
  echo "Errors detected"
  exit 1
fi

# Parse structured output
STATUS=$(grep "Status:" output.txt | awk '{print $2}')
COUNT=$(grep -c "Success" output.txt)
```

### Phase 5: Cleanup

```bash
# Kill session
tmux kill-session -t "$SESSION"

# Verify cleanup
! tmux has-session -t "$SESSION" 2>/dev/null && echo "Cleaned up"

# Best practice: use trap
trap "tmux kill-session -t '$SESSION' 2>/dev/null; exit" EXIT INT TERM
```

## Error Handling

### Common Issues

**Issue**: Session already exists
```bash
tmux has-session -t "$SESSION" 2>/dev/null && \
  tmux kill-session -t "$SESSION"
```

**Issue**: Command timing
```bash
tmux send-keys -t "$SESSION" "cmd1" Enter
sleep 1  # Add delay
tmux send-keys -t "$SESSION" "cmd2" Enter
```

**Issue**: Output incomplete
```bash
# Poll for stability (no changes between captures)
prev_md5=""
while true; do
  tmux capture-pane -t "$SESSION" -p > output.txt
  curr_md5=$(md5sum output.txt | awk '{print $1}')
  [ "$prev_md5" = "$curr_md5" ] && break
  prev_md5="$curr_md5"
  sleep 1
done
```

### Best Practices

1. **Always use trap for cleanup**:
   ```bash
   trap "tmux kill-session -t '$SESSION' 2>/dev/null; exit" EXIT INT TERM
   ```

2. **Set reasonable timeouts**:
   ```bash
   TIMEOUT=60
   elapsed=0
   while [ $elapsed -lt $TIMEOUT ]; do
     # check condition
     sleep 1
     elapsed=$((elapsed + 1))
   done
   ```

3. **Log all operations**:
   ```bash
   set -x
   exec > >(tee -a automation.log) 2>&1
   ```

## Multi-Session Management

**Create multiple sessions**:
```bash
for i in {1..3}; do
  tmux new-session -d -s "worker_$i"
  tmux send-keys -t "worker_$i" "task_$i" Enter
done
```

**List active sessions**:
```bash
tmux list-sessions -F "#{session_name}"
```

**Kill multiple sessions by pattern**:
```bash
tmux list-sessions -F "#{session_name}" | grep "test_" | \
  xargs -I {} tmux kill-session -t {}
```

## Specialized Patterns

For detailed workflows and examples, see:

- **`references/tui-testing.md`** - TUI application testing (keyboard navigation, screen assertions, modal testing)
- **`references/cli-automation.md`** - Interactive CLI workflows (prompts, long-running processes, agent control)
- **`references/patterns.md`** - 25+ reusable automation recipes (session management, verification, multi-session)
- **`references/troubleshooting.md`** - Common issues and solutions (debugging, timing, cleanup problems)

## Quick Examples

### Test a TUI Application

```bash
SESSION="htop_test"
trap "tmux kill-session -t '$SESSION' 2>/dev/null" EXIT

tmux new-session -d -s "$SESSION"
tmux send-keys -t "$SESSION" "htop" Enter
sleep 2

# Capture and verify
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

# Verify package.json created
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

## Key Principles

1. **Session naming matters** - Use memorable names, not timestamps
2. **Always clean up** - Use trap to prevent orphaned sessions
3. **Verify assumptions** - Check session exists before using
4. **Handle timeouts** - Don't wait forever
5. **Match timing to task** - Sleep vs poll vs process monitoring
6. **Capture everything** - Use `-S -` for full history
7. **Test interactively first** - Attach to session for debugging: `tmux attach -t name`

## Resources

- [tmux Manual](https://man7.org/linux/man-pages/man1/tmux.1.html)
- [tmux Advanced Use](https://github.com/tmux/tmux/wiki/Advanced-Use)
- [Scripting tmux](https://tao-of-tmux.readthedocs.io/en/latest/manuscript/10-scripting.html)
