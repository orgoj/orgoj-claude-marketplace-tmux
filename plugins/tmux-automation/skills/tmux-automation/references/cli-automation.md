# CLI Automation Patterns

## Overview

Automate interactive CLI tools and long-running agents using tmux. Handle:
- Interactive prompts (npm, apt-get, installers)
- Long-running background processes
- CLI agents requiring user interaction
- Multi-step command workflows
- Output monitoring and alerting

## Interactive Command Automation

### Pattern 1: Yes/No Prompts

```bash
SESSION="install_test"
trap "tmux kill-session -t '$SESSION' 2>/dev/null" EXIT

tmux new-session -d -s "$SESSION"

# Send command with yes response
tmux send-keys -t "$SESSION" "yes | apt-get install package" Enter

# Or interactive:
tmux send-keys -t "$SESSION" "apt-get install package" Enter
sleep 2
tmux send-keys -t "$SESSION" "y" Enter
sleep 5
tmux send-keys -t "$SESSION" "y" Enter
```

### Pattern 2: Multi-Input Prompts

```bash
SESSION="interactive_setup"
trap "tmux kill-session -t '$SESSION' 2>/dev/null" EXIT

tmux new-session -d -s "$SESSION"

# Interactive CLI requiring multiple inputs
tmux send-keys -t "$SESSION" "interactive_setup.sh" Enter
sleep 1
tmux send-keys -t "$SESSION" "value1" Enter  # First prompt
sleep 1
tmux send-keys -t "$SESSION" "value2" Enter  # Second prompt
sleep 1
tmux send-keys -t "$SESSION" "" Enter       # Default (empty)
```

### Pattern 3: Password Prompts

```bash
SESSION="password_test"
trap "tmux kill-session -t '$SESSION' 2>/dev/null" EXIT

tmux new-session -d -s "$SESSION"

# Using expect-like pattern with tmux
tmux send-keys -t "$SESSION" "command_requiring_password" Enter
sleep 2
tmux send-keys -t "$SESSION" "your_password" Enter
```

## Long-Running Process Management

### Start and Monitor Pattern

```bash
SESSION="build_agent"
trap "tmux kill-session -t '$SESSION' 2>/dev/null" EXIT

tmux new-session -d -s "$SESSION"

# Start long-running command
tmux send-keys -t "$SESSION" "npm run build" Enter

# Monitor for completion
timeout=300  # 5 minutes
elapsed=0
while true; do
  OUTPUT=$(tmux capture-pane -t "$SESSION" -p)

  # Check for success
  if echo "$OUTPUT" | grep -q "Build complete"; then
    echo "Build succeeded"
    break
  fi

  # Check for failure
  if echo "$OUTPUT" | grep -qiE "error|failed"; then
    echo "Build failed"
    tmux capture-pane -t "$SESSION" -p > build_error.txt
    exit 1
  fi

  # Timeout check
  if [ $elapsed -ge $timeout ]; then
    echo "Build timed out"
    tmux capture-pane -t "$SESSION" -p > build_timeout.txt
    exit 1
  fi

  sleep 5
  elapsed=$((elapsed + 5))
done

# Save output
tmux capture-pane -t "$SESSION" -p -S - > build_log.txt
```

### Background Process Pattern

```bash
SESSION="agent_runner"
trap "tmux kill-session -t '$SESSION' 2>/dev/null" EXIT

tmux new-session -d -s "$SESSION"

# Start agent in background with PID tracking
tmux send-keys -t "$SESSION" "python agent.py & echo \$! > /tmp/agent.pid" Enter
sleep 2

# Monitor process
while [ -f /tmp/agent.pid ]; do
  PID=$(cat /tmp/agent.pid)
  if ! kill -0 "$PID" 2>/dev/null; then
    echo "Agent exited"
    break
  fi
  sleep 5
done
```

## CLI Agent Automation

### Pattern: Interactive Agent Session

```bash
SESSION="claude_agent"
trap "tmux kill-session -t '$SESSION' 2>/dev/null" EXIT

tmux new-session -d -s "$SESSION"

# Start Claude Code CLI agent
tmux send-keys -t "$SESSION" "cd /project" Enter
sleep 1
tmux send-keys -t "$SESSION" "claude" Enter
sleep 3

# Send task to agent
tmux send-keys -t "$SESSION" "Implement feature X" Enter
sleep 10

# Check for completion indicator
OUTPUT=$(tmux capture-pane -t "$SESSION" -p)
if echo "$OUTPUT" | grep -q "I've completed"; then
  echo "Agent finished task"
  tmux send-keys -t "$SESSION" "/exit" Enter
else
  echo "Agent still working or failed"
fi
```

### Pattern: Multi-Turn Conversation

```bash
SESSION="multi_turn_agent"
trap "tmux kill-session -t '$SESSION' 2>/dev/null" EXIT

tmux new-session -d -s "$SESSION"
tmux send-keys -t "$SESSION" "agent_tool" Enter
sleep 2

# Turn 1: Initial request
tmux send-keys -t "$SESSION" "Help me debug this code" Enter
sleep 5
tmux send-keys -t "$SESSION" "Here's the error: ..." Enter
sleep 5

# Turn 2: Follow-up
tmux send-keys -t "$SESSION" "Can you explain that solution?" Enter
sleep 5

# Capture conversation
tmux capture-pane -t "$SESSION" -p -S - > conversation.txt
```

## Output Monitoring and Alerting

### Real-Time Monitoring

```bash
SESSION="monitored_process"
trap "tmux kill-session -t '$SESSION' 2>/dev/null" EXIT

tmux new-session -d -s "$SESSION"
tmux send-keys -t "$SESSION" "long_running_process" Enter

# Poll for specific patterns
while true; do
  OUTPUT=$(tmux capture-pane -t "$SESSION" -p)

  # Alert on error
  if echo "$OUTPUT" | grep -qi "error"; then
    echo "ERROR DETECTED:" >&2
    echo "$OUTPUT" >&2
    # Send notification
    notify-send "Process Error" "Check $SESSION" 2>/dev/null || true
  fi

  # Alert on completion
  if echo "$OUTPUT" | grep -q "Done"; then
    echo "Process completed successfully"
    break
  fi

  sleep 10
done
```

### Log Pattern Matching

```bash
# Capture output periodically
SESSION="log_monitor"
INTERVAL=60  # Every minute

while true; do
  TIMESTAMP=$(date +%s)
  tmux capture-pane -t "$SESSION" -p > "log_$TIMESTAMP.txt"

  # Check for new errors
  if grep -qi "error" "log_$TIMESTAMP.txt"; then
    echo "Error found at $TIMESTAMP"
  fi

  sleep $INTERVAL
done
```

## Multi-Step Workflows

### Deployment Automation

```bash
SESSION="deploy_workflow"
trap "tmux kill-session -t '$SESSION' 2>/dev/null" EXIT

tmux new-session -d -s "$SESSION"

# Step 1: Pull latest
echo "Step 1: Pulling latest code"
tmux send-keys -t "$SESSION" "git pull origin main" Enter
sleep 5
OUTPUT=$(tmux capture-pane -t "$SESSION" -p)
if ! echo "$OUTPUT" | grep -q "Already up to date\|Fast-forward"; then
  echo "Git pull failed"
  exit 1
fi

# Step 2: Install dependencies
echo "Step 2: Installing dependencies"
tmux send-keys -t "$SESSION" "uv sync" Enter
sleep 30
OUTPUT=$(tmux capture-pane -t "$SESSION" -p)
if echo "$OUTPUT" | grep -qi "error"; then
  echo "Dependency install failed"
  exit 1
fi

# Step 3: Run tests
echo "Step 3: Running tests"
tmux send-keys -t "$SESSION" "uv run pytest" Enter
sleep 60
OUTPUT=$(tmux capture-pane -t "$SESSION" -p)
if echo "$OUTPUT" | grep -q "failed"; then
  echo "Tests failed"
  exit 1
fi

# Step 4: Deploy
echo "Step 4: Deploying"
tmux send-keys -t "$SESSION" "./deploy.sh" Enter
sleep 20

echo "Deployment workflow complete"
```

## Verification Patterns

### Exit Code Verification

```bash
SESSION="exit_code_test"
trap "tmux kill-session -t '$SESSION' 2>/dev/null" EXIT

tmux new-session -d -s "$SESSION"

# Run command with explicit exit code
tmux send-keys -t "$SESSION" "command; echo EXIT_CODE:\$?" Enter
sleep 5

# Parse exit code
OUTPUT=$(tmux capture-pane -t "$SESSION" -p)
EXIT_CODE=$(echo "$OUTPUT" | grep "EXIT_CODE:" | awk '{print $2}')

if [ "$EXIT_CODE" != "0" ]; then
  echo "Command failed with exit code $EXIT_CODE"
  exit 1
fi
```

### Output Pattern Verification

```bash
# Verify expected output structure
SESSION="output_test"
trap "tmux kill-session -t '$SESSION' 2>/dev/null" EXIT

tmux new-session -d -s "$SESSION"
tmux send-keys -t "$SESSION" "json_output_tool" Enter
sleep 3

OUTPUT=$(tmux capture-pane -t "$SESSION" -p)

# Verify JSON format
if ! echo "$OUTPUT" | jq . > /dev/null 2>&1; then
  echo "Output is not valid JSON"
  exit 1
fi

# Verify specific fields
if ! echo "$OUTPUT" | jq -e '.status == "success"' > /dev/null; then
  echo "Status not success"
  exit 1
fi
```

## Advanced Patterns

### Parallel Session Management

```bash
# Run multiple agents in parallel
SESSIONS=()

for i in {1..3}; do
  SESSION="agent_$i"
  tmux new-session -d -s "$SESSION"
  tmux send-keys -t "$SESSION" "agent.py --task task_$i" Enter
  SESSIONS+=("$SESSION")
done

# Monitor all sessions
for SESSION in "${SESSIONS[@]}"; do
  OUTPUT=$(tmux capture-pane -t "$SESSION" -p)
  echo "=== $SESSION ==="
  echo "$OUTPUT"
done

# Cleanup
for SESSION in "${SESSIONS[@]}"; do
  tmux kill-session -t "$SESSION"
done
```

### Session Snapshot Testing

```bash
# Capture state at multiple points
SESSION="snapshot_test"
trap "tmux kill-session -t '$SESSION' 2>/dev/null" EXIT

tmux new-session -d -s "$SESSION"

for step in setup configure run; do
  # Execute step
  tmux send-keys -t "$SESSION" "$step.sh" Enter
  sleep 5

  # Snapshot
  tmux capture-pane -t "$SESSION" -p > "snapshot_${step}.txt"
done

# Compare snapshots
diff -u snapshot_setup.txt snapshot_configure.txt
```

## Error Recovery

### Retry Pattern

```bash
SESSION="retry_test"
MAX_ATTEMPTS=3
ATTEMPT=1

trap "tmux kill-session -t '$SESSION' 2>/dev/null" EXIT

while [ $ATTEMPT -le $MAX_ATTEMPTS ]; do
  tmux new-session -d -s "$SESSION"
  tmux send-keys -t "$SESSION" "flaky_command" Enter
  sleep 10

  OUTPUT=$(tmux capture-pane -t "$SESSION" -p)

  if echo "$OUTPUT" | grep -q "Success"; then
    echo "Command succeeded on attempt $ATTEMPT"
    tmux kill-session -t "$SESSION"
    exit 0
  fi

  echo "Attempt $ATTEMPT failed, retrying..."
  tmux kill-session -t "$SESSION"
  ATTEMPT=$((ATTEMPT + 1))
  sleep 5
done

echo "All $MAX_ATTEMPTS attempts failed"
exit 1
```

## Concrete Examples

### Example 1: npm install automation

```bash
SESSION="npm_install"
trap "tmux kill-session -t '$SESSION' 2>/dev/null" EXIT

tmux new-session -d -s "$SESSION"
tmux send-keys -t "$SESSION" "cd /project" Enter
sleep 1
tmux send-keys -t "$SESSION" "npm install" Enter

# Wait for completion
timeout=120
elapsed=0
while [ $elapsed -lt $timeout ]; do
  OUTPUT=$(tmux capture-pane -t "$SESSION" -p)
  if echo "$OUTPUT" | grep -q "added .* packages"; then
    echo "npm install succeeded"
    break
  fi
  if echo "$OUTPUT" | grep -qiE "error"; then
    echo "npm install failed"
    exit 1
  fi
  sleep 5
  elapsed=$((elapsed + 5))
done
```

### Example 2: Interactive CLI wizard

```bash
SESSION="cli_wizard"
trap "tmux kill-session -t '$SESSION' 2>/dev/null" EXIT

tmux new-session -d -s "$SESSION"
tmux send-keys -t "$SESSION" "setup_wizard.sh" Enter
sleep 1

# Answer wizard questions
tmux send-keys -t "$SESSION" "project_name" Enter
sleep 1
tmux send-keys -t "$SESSION" "Enter"  # Accept default
sleep 1
tmux send-keys -t "$SESSION" "y" Enter  # Confirm
sleep 5

# Verify completion
OUTPUT=$(tmux capture-pane -t "$SESSION" -p)
echo "$OUTPUT" | grep -q "Setup complete"
```

### Example 3: Long-running build monitor

```bash
SESSION="build_monitor"
trap "tmux kill-session -t '$SESSION' 2>/dev/null" EXIT

tmux new-session -d -s "$SESSION"
tmux send-keys -t "$SESSION" "make -j4" Enter

# Monitor with progress indication
last_progress=""
while true; do
  OUTPUT=$(tmux capture-pane -t "$SESSION" -p)
  progress=$(echo "$OUTPUT" | grep -o "Building.*%" || echo "")

  if [ -n "$progress" ] && [ "$progress" != "$last_progress" ]; then
    echo "Progress: $progress"
    last_progress="$progress"
  fi

  if echo "$OUTPUT" | grep -q "Built target"; then
    echo "Build complete"
    break
  fi

  if echo "$OUTPUT" | grep -qiE "error"; then
    echo "Build failed"
    exit 1
  fi

  sleep 5
done
```

## Best Practices

1. **Use timeouts for all waits** - Prevent infinite loops
2. **Capture full pane history** - Use `-S -` for complete context
3. **Parse output carefully** - Handle escape sequences and control codes
4. **Clean up sessions** - Always use trap for cleanup
5. **Monitor for errors continuously** - Don't wait until the end
6. **Test idempotency** - Commands should be safe to retry
7. **Log everything** - Save pane output for debugging
8. **Handle interactive prompts** - Account for confirmation dialogs
9. **Verify exit codes** - Check command success explicitly
10. **Use process monitoring** - Track PIDs for long-running commands
