# Common Tmux Automation Patterns

## Overview

Collection of reusable tmux automation patterns for common tasks. Ready-to-use recipes for session management, command execution, output capture, and verification.

## Session Management Patterns

### Pattern 1: Safe Session Creation

```bash
#!/usr/bin/env bash
SESSION_NAME="$1"

# Kill existing session if present
if tmux has-session -t "$SESSION_NAME" 2>/dev/null; then
  tmux kill-session -t "$SESSION_NAME"
fi

# Create new session
tmux new-session -d -s "$SESSION_NAME"

# Verify creation
if ! tmux has-session -t "$SESSION_NAME" 2>/dev/null; then
  echo "Failed to create session: $SESSION_NAME" >&2
  exit 1
fi

echo "Session created: $SESSION_NAME"
```

### Pattern 2: Memorable Session Names

```bash
# Generate memorable session name
PROJECT="${PWD##*/}"
PURPOSE="build"
CONTEXT="test"
SESSION="${PROJECT}_${PURPOSE}_${CONTEXT}"

tmux new-session -d -s "$SESSION"
echo "Created session: $SESSION"
```

### Pattern 3: Cleanup on Exit

```bash
SESSION="temp_workflow"

# Trap for cleanup
trap "tmux kill-session -t '$SESSION' 2>/dev/null; echo 'Cleaned up session'; exit" \
  EXIT INT TERM

tmux new-session -d -s "$SESSION"

# ... automation code ...

# Session killed automatically on exit
```

## Command Execution Patterns

### Pattern 4: Send Command with Verification

```bash
SESSION="cmd_verify"
COMMAND="ls -la"

trap "tmux kill-session -t '$SESSION' 2>/dev/null" EXIT

tmux new-session -d -s "$SESSION"

# Send command
tmux send-keys -t "$SESSION" "$COMMAND" Enter

# Wait for prompt to return (simple version)
sleep 2

# Verify command executed
OUTPUT=$(tmux capture-pane -t "$SESSION" -p)
if ! echo "$OUTPUT" | grep -q "total"; then
  echo "Command may not have executed" >&2
  exit 1
fi
```

### Pattern 5: Wait for Output Pattern

```bash
SESSION="wait_test"
PATTERN="command completed"
TIMEOUT=30

trap "tmux kill-session -t '$SESSION' 2>/dev/null" EXIT

tmux new-session -d -s "$SESSION"

# Send command
tmux send-keys -t "$SESSION" "long_running_command" Enter

# Poll for pattern
elapsed=0
while [ $elapsed -lt $TIMEOUT ]; do
  OUTPUT=$(tmux capture-pane -t "$SESSION" -p)
  if echo "$OUTPUT" | grep -q "$PATTERN"; then
    echo "Pattern found: $PATTERN"
    exit 0
  fi
  sleep 1
  elapsed=$((elapsed + 1))
done

echo "Timeout waiting for pattern: $PATTERN" >&2
exit 1
```

### Pattern 6: Multi-Line Command

```bash
SESSION="multi_line"

trap "tmux kill-session -t '$SESSION' 2>/dev/null" EXIT

tmux new-session -d -s "$SESSION"

# Using heredoc
tmux send-keys -t "$SESSION" "cat <<EOF" Enter
tmux send-keys -t "$SESSION" "line 1" Enter
tmux send-keys -t "$SESSION" "line 2" Enter
tmux send-keys -t "$SESSION" "EOF" Enter
```

### Pattern 7: Command with Pipes and Redirection

```bash
SESSION="pipes_test"

trap "tmux kill-session -t '$SESSION' 2>/dev/null" EXIT

tmux new-session -d -s "$SESSION"

# Quote the entire command properly
tmux send-keys -t "$SESSION" "find . -type f -name '*.py' | xargs wc -l | tail -1" Enter
```

## Output Capture Patterns

### Pattern 8: Capture and Save

```bash
SESSION="capture_test"

trap "tmux kill-session -t '$SESSION' 2>/dev/null" EXIT

tmux new-session -d -s "$SESSION"
tmux send-keys -t "$SESSION" "echo 'Hello World'" Enter
sleep 1

# Capture to file
tmux capture-pane -t "$SESSION" -p -S - > output.txt

# Verify capture
if [ ! -s output.txt ]; then
  echo "Capture failed or empty" >&2
  exit 1
fi

echo "Captured $(wc -l < output.txt) lines"
```

### Pattern 9: Capture with Regex Filtering

```bash
SESSION="filter_capture"

trap "tmux kill-session -t '$SESSION' 2>/dev/null" EXIT

tmux new-session -d -s "$SESSION"
tmux send-keys -t "$SESSION" "run_tests" Enter
sleep 5

# Capture and filter
tmux capture-pane -t "$SESSION" -p | \
  grep -E "^(PASS|FAIL|ERROR)" | \
  tee filtered_output.txt
```

### Pattern 10: Periodic Capture

```bash
SESSION="monitor"
INTERVAL=10
COUNT=0

trap "tmux kill-session -t '$SESSION' 2>/dev/null" EXIT

tmux new-session -d -s "$SESSION"
tmux send-keys -t "$SESSION" "long_process" Enter

# Capture periodically
while [ $COUNT -lt 6 ]; do  # Capture 6 times (1 minute)
  TIMESTAMP=$(date +%Y%m%d_%H%M%S)
  tmux capture-pane -t "$SESSION" -p > "capture_${TIMESTAMP}.txt"
  echo "Captured at $TIMESTAMP"
  sleep $INTERVAL
  COUNT=$((COUNT + 1))
done
```

### Pattern 11: Diff Captures

```bash
SESSION="diff_test"

trap "tmux kill-session -t '$SESSION' 2>/dev/null" EXIT

tmux new-session -d -s "$SESSION"

# Baseline
tmux send-keys -t "$SESSION" "initial_state" Enter
sleep 2
tmux capture-pane -t "$SESSION" -p > before.txt

# Make changes
tmux send-keys -t "$SESSION" "change_state" Enter
sleep 2
tmux capture-pane -t "$SESSION" -p > after.txt

# Compare
diff -u before.txt after.txt || true
```

## Verification Patterns

### Pattern 12: Check for Success Pattern

```bash
SESSION="success_check"

trap "tmux kill-session -t '$SESSION' 2>/dev/null" EXIT

tmux new-session -d -s "$SESSION"
tmux send-keys -t "$SESSION" "command" Enter
sleep 5

OUTPUT=$(tmux capture-pane -t "$SESSION" -p)

# Check for success indicators
SUCCESS=0
echo "$OUTPUT" | grep -qi "success" && SUCCESS=1
echo "$OUTPUT" | grep -qi "completed" && SUCCESS=1
echo "$OUTPUT" | grep -qi "done" && SUCCESS=1

if [ $SUCCESS -eq 1 ]; then
  echo "Command succeeded"
else
  echo "Command status unknown" >&2
  exit 1
fi
```

### Pattern 13: Error Detection

```bash
SESSION="error_detect"

trap "tmux kill-session -t '$SESSION' 2>/dev/null" EXIT

tmux new-session -d -s "$SESSION"
tmux send-keys -t "$SESSION" "command" Enter
sleep 5

OUTPUT=$(tmux capture-pane -t "$SESSION" -p)

# Check for errors
if echo "$OUTPUT" | grep -qiE "error|failed|exception"; then
  echo "Errors detected:" >&2
  echo "$OUTPUT" | grep -iE "error|failed|exception" >&2
  exit 1
fi
```

### Pattern 14: Count Occurrences

```bash
SESSION="count_test"

trap "tmux kill-session -t '$SESSION' 2>/dev/null" EXIT

tmux new-session -d -s "$SESSION"
tmux send-keys -t "$SESSION" "run_tests" Enter
sleep 5

OUTPUT=$(tmux capture-pane -t "$SESSION" -p)

# Count test results
PASSED=$(echo "$OUTPUT" | grep -c "PASSED")
FAILED=$(echo "$OUTPUT" | grep -c "FAILED")

echo "Tests: $PASSED passed, $FAILED failed"

if [ $FAILED -gt 0 ]; then
  exit 1
fi
```

### Pattern 15: Wait for Stability

```bash
SESSION="stability_test"

trap "tmux kill-session -t '$SESSION' 2>/dev/null" EXIT

tmux new-session -d -s "$SESSION"
tmux send-keys -t "$SESSION" "long_command" Enter

# Wait for output to stabilize
PREV_MD5=""
STABLE_COUNT=0
REQUIRED_STABLE=3  # 3 consecutive unchanged captures

while [ $STABLE_COUNT -lt $REQUIRED_STABLE ]; do
  tmux capture-pane -t "$SESSION" -p > current.txt
  CURR_MD5=$(md5sum current.txt | awk '{print $1}')

  if [ "$PREV_MD5" = "$CURR_MD5" ]; then
    STABLE_COUNT=$((STABLE_COUNT + 1))
  else
    STABLE_COUNT=0
  fi

  PREV_MD5="$CURR_MD5"
  sleep 1
done

echo "Output stabilized"
```

## Multi-Session Patterns

### Pattern 16: Run in Parallel

```bash
SESSIONS=()

# Create multiple sessions
for i in {1..5}; do
  SESSION="worker_$i"
  tmux new-session -d -s "$SESSION"
  tmux send-keys -t "$SESSION" "worker_task --id $i" Enter
  SESSIONS+=("$SESSION")
done

# Wait for all to complete
COMPLETE=0
while [ $COMPLETE -lt 5 ]; do
  COMPLETE=0
  for i in {1..5}; do
    SESSION="worker_$i"
    OUTPUT=$(tmux capture-pane -t "$SESSION" -p)
    echo "$OUTPUT" | grep -q "Done" && COMPLETE=$((COMPLETE + 1))
  done
  sleep 2
done

echo "All workers completed"

# Cleanup
for i in {1..5}; do
  tmux kill-session -t "worker_$i"
done
```

### Pattern 17: Broadcast to Multiple Sessions

```bash
# Send same command to multiple sessions
for SESSION in session1 session2 session3; do
  tmux send-keys -t "$SESSION" "deploy.sh" Enter
done
```

## Environment Setup Patterns

### Pattern 18: Set Environment Variables

```bash
SESSION="env_setup"

trap "tmux kill-session -t '$SESSION' 2>/dev/null" EXIT

tmux new-session -d -s "$SESSION"
tmux send-keys -t "$SESSION" "export TEST_ENV=1" Enter
tmux send-keys -t "$SESSION" "export PATH=/custom/bin:\$PATH" Enter
sleep 1
tmux send-keys -t "$SESSION" "run_command" Enter
```

### Pattern 19: Change Directory

```bash
SESSION="cd_test"

trap "tmux kill-session -t '$SESSION' 2>/dev/null" EXIT

tmux new-session -d -s "$SESSION"
tmux send-keys -t "$SESSION" "cd /path/to/project" Enter
sleep 1
tmux send-keys -t "$SESSION" "pwd" Enter  # Verify

# Verify directory changed
sleep 1
OUTPUT=$(tmux capture-pane -t "$SESSION" -p)
echo "$OUTPUT" | grep -q "/path/to/project"
```

### Pattern 20: Source Virtual Environment

```bash
SESSION="venv_test"

trap "tmux kill-session -t '$SESSION' 2>/dev/null" EXIT

tmux new-session -d -s "$SESSION"
tmux send-keys -t "$SESSION" "source .venv/bin/activate" Enter
sleep 2
tmux send-keys -t "$SESSION" "python script.py" Enter
```

## Debugging Patterns

### Pattern 21: Capture with Escape Sequences

```bash
SESSION="debug_colors"

trap "tmux kill-session -t '$SESSION' 2>/dev/null" EXIT

tmux new-session -d -s "$SESSION"

# Capture with colors
tmux capture-pane -e -t "$SESSION" -p > colored_output.txt

# View with less -R to see colors
less -R colored_output.txt
```

### Pattern 22: Monitor Real-Time

```bash
SESSION="live_monitor"

# In one terminal: run automation
# In another terminal: attach to watch
tmux attach -t "$SESSION"

# Detach with: Ctrl+b, d
```

### Pattern 23: Log All Activity

```bash
SESSION="log_all"
LOG_FILE="automation_$(date +%Y%m%d_%H%M%S).log"

trap "tmux kill-session -t '$SESSION' 2>/dev/null" EXIT

tmux new-session -d -s "$SESSION"

# Log pane output periodically
while tmux has-session -t "$SESSION" 2>/dev/null; do
  TIMESTAMP=$(date +%Y%m%d_%H%M%S)
  {
    echo "=== Capture at $TIMESTAMP ==="
    tmux capture-pane -t "$SESSION" -p
  } >> "$LOG_FILE"
  sleep 5
done
```

## Integration Patterns

### Pattern 24: CI/CD Integration

```bash
#!/usr/bin/env bash
# .github/workflows/tmux-test.sh

set -e
SESSION="ci_test_${GITHUB_RUN_ID:-manual}"

trap "tmux kill-session -t '$SESSION' 2>/dev/null" EXIT

tmux new-session -d -s "$SESSION"
tmux send-keys -t "$SESSION" "ci_setup.sh" Enter
sleep 30

OUTPUT=$(tmux capture-pane -t "$SESSION" -p)
if echo "$OUTPUT" | grep -qi "error"; then
  echo "CI failed" >&2
  echo "$OUTPUT" >&2
  exit 1
fi
```

### Pattern 25: Utility Functions

```bash
# Function: tmux_wait_for()
tmux_wait_for() {
  local session="$1"
  local pattern="$2"
  local timeout="${3:-30}"
  local elapsed=0

  while [ $elapsed -lt $timeout ]; do
    OUTPUT=$(tmux capture-pane -t "$session" -p)
    if echo "$OUTPUT" | grep -q "$pattern"; then
      return 0
    fi
    sleep 1
    elapsed=$((elapsed + 1))
  done

  return 1
}

# Usage
tmux_wait_for "$SESSION" "Done" 60

# Function: tmux_run_cmd()
tmux_run_cmd() {
  local session="$1"
  local command="$2"
  local wait_time="${3:-2}"

  tmux send-keys -t "$session" "$command" Enter
  sleep "$wait_time"
}

# Usage
tmux_run_cmd "$SESSION" "ls -la" 3

# Function: tmux_capture()
tmux_capture() {
  local session="$1"
  local output_file="$2"

  tmux capture-pane -t "$session" -p -S - > "$output_file"

  if [ ! -s "$output_file" ]; then
    echo "Capture failed or empty" >&2
    return 1
  fi

  echo "Captured to $output_file"
  return 0
}

# Usage
tmux_capture "$SESSION" "output.txt"

# Function: tmux_verify()
tmux_verify() {
  local output_file="$1"
  local pattern="$2"

  if ! grep -q "$pattern" "$output_file"; then
    echo "Pattern not found: $pattern" >&2
    echo "Output:" >&2
    cat "$output_file" >&2
    return 1
  fi

  echo "Verification passed: $pattern"
  return 0
}

# Usage
tmux_verify "output.txt" "expected_text"
```

## Complete Workflow Example

```bash
#!/usr/bin/env bash
# Complete tmux automation workflow

SESSION="complete_workflow"
trap "tmux kill-session -t '$SESSION' 2>/dev/null; exit" EXIT INT TERM

# Setup
tmux new-session -d -s "$SESSION" -x 120 -y 30

# Environment
tmux send-keys -t "$SESSION" "cd /workspace" Enter
sleep 1
tmux send-keys -t "$SESSION" "source .venv/bin/activate" Enter
sleep 2

# Run command
tmux send-keys -t "$SESSION" "python main.py" Enter

# Wait for completion
timeout=60
elapsed=0
while [ $elapsed -lt $timeout ]; do
  OUTPUT=$(tmux capture-pane -t "$SESSION" -p)

  if echo "$OUTPUT" | grep -q "Processing complete"; then
    echo "Workflow succeeded"

    # Capture output
    tmux capture-pane -t "$SESSION" -p -S - > workflow_output.txt

    # Verify
    if grep -q "Success" workflow_output.txt; then
      echo "Verification passed"
      exit 0
    fi
  fi

  if echo "$OUTPUT" | grep -qiE "error|failed"; then
    echo "Workflow failed"
    tmux capture-pane -t "$SESSION" -p -S - > error_output.txt
    exit 1
  fi

  sleep 2
  elapsed=$((elapsed + 2))
done

echo "Workflow timed out"
exit 1
```

## Best Practices Summary

1. **Always trap cleanup** - Prevent orphaned sessions
2. **Use specific timeouts** - Don't wait forever
3. **Verify assumptions** - Check sessions exist before use
4. **Log everything** - Save pane output for debugging
5. **Quote properly** - Handle spaces and special characters
6. **Test interactively first** - Attach to session to debug
7. **Use unique names** - Avoid session conflicts
8. **Handle failures gracefully** - Check for error patterns
9. **Capture full history** - Use `-S -` for complete output
10. **Monitor continuously** - Don't wait until the end
