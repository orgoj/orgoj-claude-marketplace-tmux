# Tmux Automation Troubleshooting

## Overview

Common issues encountered when automating with tmux and their solutions.

## Session Management Issues

### Issue: Session Already Exists

**Symptom:**
```bash
tmux new-session -d -s "test"
# duplicate session: test
```

**Solutions:**

```bash
# Solution 1: Kill existing first
tmux has-session -t "test" 2>/dev/null && tmux kill-session -t "test"
tmux new-session -d -s "test"

# Solution 2: Use unique names
SESSION="test_build_$(whoami)"
tmux new-session -d -s "$SESSION"
```

### Issue: Session Not Found

**Symptom:**
```bash
tmux send-keys -t "nosuch" "ls" Enter
# session not found: nosuch
```

**Solution:**

```bash
# Check session exists first
if tmux has-session -t "$SESSION" 2>/dev/null; then
  tmux send-keys -t "$SESSION" "ls" Enter
else
  echo "Session $SESSION does not exist" >&2
  exit 1
fi
```

### Issue: Orphaned Sessions

**Symptom:** Automation script fails, leaving sessions running

**Solution:**

```bash
# Always use trap
trap "tmux kill-session -t '$SESSION' 2>/dev/null; exit" EXIT INT TERM

# Or cleanup on next run
cleanup_orphans() {
  tmux list-sessions -F "#{session_name}" | \
    grep "test_pattern" | \
    xargs -I {} tmux kill-session -t {}
}
```

## Command Execution Issues

### Issue: Commands Not Executing

**Symptom:** Commands sent but nothing happens

**Causes:**
- Not sending Enter after command
- Session not ready
- Incorrect quoting

**Solutions:**

```bash
# Always include Enter
tmux send-keys -t "$SESSION" "ls" Enter  # Correct
tmux send-keys -t "$SESSION" "ls"         # Wrong - sits in buffer

# Wait for session to be ready
tmux new-session -d -s "$SESSION"
sleep 1  # Give shell time to initialize
tmux send-keys -t "$SESSION" "ls" Enter

# Quote complex commands properly
tmux send-keys -t "$SESSION" "echo 'hello world'" Enter
```

### Issue: Special Characters in Commands

**Symptom:** Commands with quotes, pipes, redirection fail

**Solution:**

```bash
# Single quotes for command, double quotes for strings
tmux send-keys -t "$SESSION" 'echo "hello world"' Enter

# Use heredocs for multi-line
tmux send-keys -t "$SESSION" "cat <<'EOF'" Enter
tmux send-keys -t "$SESSION" "line 1" Enter
tmux send-keys -t "$SESSION" "line 2" Enter
tmux send-keys -t "$SESSION" "EOF" Enter

# For complex commands, use script
cat > /tmp/script.sh <<'SCRIPT'
complex command with $() and ``
SCRIPT
tmux send-keys -t "$SESSION" "bash /tmp/script.sh" Enter
```

### Issue: Command Timing Issues

**Symptom:** Commands execute out of order or too fast

**Solution:**

```bash
# Add explicit delays
tmux send-keys -t "$SESSION" "cmd1" Enter
sleep 2
tmux send-keys -t "$SESSION" "cmd2" Enter
sleep 2

# Or wait for prompt
tmux send-keys -t "$SESSION" "cmd" Enter
until tmux capture-pane -t "$SESSION" -p | grep -q "\$"; do
  sleep 0.5
done
```

## Output Capture Issues

### Issue: Empty Capture

**Symptom:** capture-pane returns nothing

**Causes:**
- Session doesn't exist
- Capturing too early (before output)
- Wrong pane index

**Solutions:**

```bash
# Verify session exists
tmux has-session -t "$SESSION" || exit 1

# Wait for output
sleep 3
tmux capture-pane -t "$SESSION" -p

# Capture full history
tmux capture-pane -t "$SESSION" -p -S -

# Check correct pane
tmux capture-pane -t "$SESSION:0.0" -p  # session:window.pane
```

### Issue: Incomplete Capture

**Symptom:** Capture misses some output

**Solution:**

```bash
# Capture from beginning
tmux capture-pane -t "$SESSION" -p -S - > full_output.txt

# Increase limit size in ~/.tmux.conf
# set-option -g history-limit 10000

# Wait for output to stabilize
PREV=""
while true; do
  CURR=$(tmux capture-pane -t "$SESSION" -p)
  [ "$CURR" = "$PREV" ] && break
  PREV="$CURR"
  sleep 1
done
```

### Issue: ANSI Escape Sequences in Output

**Symptom:** Captured output contains control codes

**Solutions:**

```bash
# Strip control codes
tmux capture-pane -t "$SESSION" -p | sed 's/\x1b\[[0-9;]*m//g' > clean.txt

# Or use without -e flag (default)
tmux capture-pane -t "$SESSION" -p > output.txt

# If you need colors, use -e
tmux capture-pane -e -t "$SESSION" -p > colored.txt
```

## Verification Issues

### Issue: False Negatives

**Symptom:** grep fails to find text that exists

**Causes:**
- Timing (capturing before output appears)
- Case sensitivity
- Regex special characters

**Solutions:**

```bash
# Wait before checking
sleep 5
tmux capture-pane -t "$SESSION" -p | grep -q "text"

# Case insensitive
tmux capture-pane -t "$SESSION" -p | grep -iq "TEXT"

# Fixed strings
tmux capture-pane -t "$SESSION" -p | grep -F "text.with.dots"

# Wait for pattern
until tmux capture-pane -t "$SESSION" -p | grep -q "text"; do
  sleep 1
done
```

### Issue: Race Conditions

**Symptom:** Tests pass/fail randomly

**Solutions:**

```bash
# Use wait-for-stability pattern
PREV_MD5=""
STABLE=0
while [ $STABLE -lt 3 ]; do
  tmux capture-pane -t "$SESSION" -p > current.txt
  CURR_MD5=$(md5sum current.txt | awk '{print $1}')
  [ "$CURR_MD5" = "$PREV_MD5" ] && STABLE=$((STABLE + 1)) || STABLE=0
  PREV_MD5="$CURR_MD5"
  sleep 1
done

# Then verify
grep -q "expected" current.txt
```

## Performance Issues

### Issue: Slow Polling Loops

**Symptom:** Automation script takes too long

**Solution:**

```bash
# Increase sleep intervals
while ! condition; do
  check_condition
  sleep 5  # Instead of sleep 1
done

# Or use exponential backoff
WAIT=1
while ! condition; do
  check_condition
  sleep $WAIT
  WAIT=$((WAIT * 2))
  [ $WAIT -gt 30 ] && WAIT=30  # Max 30 seconds
done
```

### Issue: Too Many Sessions

**Symptom:** System slows with many sessions

**Solution:**

```bash
# Limit concurrent sessions
MAX_SESSIONS=5
CURRENT=$(tmux list-sessions | wc -l)

if [ $CURRENT -ge $MAX_SESSIONS ]; then
  echo "Too many sessions, waiting..." >&2
  wait_for_sessions_to_free
fi

# Cleanup old sessions
tmux list-sessions -F "#{session_name}" | \
  grep "old_pattern" | \
  xargs -I {} tmux kill-session -t {}
```

## Environment Issues

### Issue: Wrong Shell

**Symptom:** Commands behave differently

**Solution:**

```bash
# Explicitly set shell
tmux send-keys -t "$SESSION" "bash -c 'command'" Enter

# Or check shell in session
tmux send-keys -t "$SESSION" "echo \$SHELL" Enter
```

### Issue: Wrong Environment

**Symptom:** Commands fail due to missing PATH/variables

**Solution:**

```bash
# Source profile first
tmux send-keys -t "$SESSION" "source ~/.bashrc" Enter
sleep 1
tmux send-keys -t "$SESSION" "command" Enter

# Or set explicitly
tmux send-keys -t "$SESSION" "export PATH=/custom/bin:\$PATH" Enter
tmux send-keys -t "$SESSION" "command" Enter
```

### Issue: Tmux Not Installed

**Symptom:** Script fails with "tmux: not found"

**Solution:**

```bash
# Check for tmux
if ! command -v tmux &> /dev/null; then
  echo "tmux not found, installing..." >&2
  sudo apt-get install -y tmux  # Debian/Ubuntu
  # brew install tmux  # macOS
fi

# Or document requirement
echo "Requires: tmux >= 3.0" >&2
exit 1
```

## Debugging Techniques

### 1. Attach to Session

```bash
# Watch automation run
tmux attach -t "$SESSION"

# Detach: Ctrl+b, d
```

### 2. Verbose Logging

```bash
# Log all commands
set -x

# Log pane output periodically
while tmux has-session -t "$SESSION"; do
  {
    echo "=== $(date) ==="
    tmux capture-pane -t "$SESSION" -p
  } >> debug.log
  sleep 5
done
```

### 3. Capture with Metadata

```bash
# Capture with context
{
  echo "Session: $SESSION"
  echo "Timestamp: $(date)"
  echo "Working directory: $(pwd)"
  echo "--- Output ---"
  tmux capture-pane -t "$SESSION" -p
} > context_output.txt
```

### 4. Step-by-Step Debugging

```bash
# Add debug prompts
tmux send-keys -t "$SESSION" "echo 'Step 1: Starting...'" Enter
read -p "Press Enter to continue..."
tmux send-keys -t "$SESSION" "actual_command" Enter
sleep 2
tmux send-keys -t "$SESSION" "echo 'Step 1 done'" Enter
read -p "Press Enter to continue..."
```

## Prevention Checklist

Before running automation:

- [ ] Check tmux installed
- [ ] Kill existing sessions with same name
- [ ] Set trap for cleanup
- [ ] Verify session created successfully
- [ ] Add appropriate sleep delays
- [ ] Quote complex commands properly
- [ ] Set timeouts for all waits
- [ ] Plan for error handling
- [ ] Enable logging for debugging

## Common Error Messages

### "duplicate session: X"

**Cause**: Session already exists

**Fix**: Kill existing session first or use unique name

### "session not found: X"

**Cause**: Session doesn't exist or already killed

**Fix**: Verify session exists before use

### "can't find tmux"

**Cause**: tmux not installed or not in PATH

**Fix**: Install tmux or add to PATH

### "failed to connect to server"

**Cause**: tmux server not running

**Fix**: Start tmux server manually: `tmux start-server`

### "no sessions"

**Cause**: No active sessions

**Fix**: Create session before trying to use it

## Getting Help

- **tmux manual**: `man tmux`
- **Stack Overflow**: https://stackoverflow.com/questions/tagged/tmux
- **tmux GitHub**: https://github.com/tmux/tmux/issues
- **Check version**: `tmux -V` (some features require 3.0+)

## Quick Fixes

| Problem | Quick Fix |
|---------|-----------|
| Session won't create | `tmux kill-server && tmux start-server` |
| Commands not working | Add `sleep 1` before sending keys |
| Capture empty | Wait longer or use `-S -` flag |
| Orphan sessions | `tmux kill-server` (kills all) |
| Can't attach | Session already attached elsewhere |
| Escape sequences | Use `sed` to strip control codes |
| Timing issues | Increase sleep delays |
| Race conditions | Wait for output stability |

## Debugging Script Template

```bash
#!/usr/bin/env bash
# Template for debugging tmux automation

SESSION="debug_test"
DEBUG=1  # Set to 1 for verbose output

debug() {
  [ "$DEBUG" = "1" ] && echo "[DEBUG] $*" >&2
}

cleanup() {
  debug "Cleaning up session: $SESSION"
  tmux kill-session -t "$SESSION" 2>/dev/null
}
trap cleanup EXIT INT TERM

# Create session
debug "Creating session: $SESSION"
tmux new-session -d -s "$SESSION"

if ! tmux has-session -t "$SESSION" 2>/dev/null; then
  echo "Failed to create session" >&2
  exit 1
fi

# Send command
debug "Sending command"
tmux send-keys -t "$SESSION" "your_command" Enter

# Wait and capture
debug "Waiting for output"
sleep 3

OUTPUT=$(tmux capture-pane -t "$SESSION" -p)
debug "Captured output:"
debug "$OUTPUT"

# Verify
if echo "$OUTPUT" | grep -q "expected"; then
  debug "Verification passed"
else
  debug "Verification failed"
  exit 1
fi
```
