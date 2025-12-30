# TUI Testing Patterns

## Overview

Test terminal user interfaces (Textual, ncurses, curses) using tmux automation. These patterns help you:
- Send keyboard navigation to TUIs
- Capture screen state for assertions
- Test interactive elements (menus, modals, inputs)
- Verify UI rendering and layout
- Automate screenshot-based testing

## Core TUI Testing Workflow

### Setup Phase

```bash
SESSION="tui_test"
trap "tmux kill-session -t '$SESSION' 2>/dev/null" EXIT

# Create session with specific dimensions
tmux new-session -d -s "$SESSION" -x 120 -y 30

# Set environment
tmux send-keys -t "$SESSION" "export TERM=xterm-256color" Enter
sleep 1

# Launch TUI application
tmux send-keys -t "$SESSION" "your_tui_app" Enter
sleep 3  # Allow startup
```

### Navigation Testing

**Test arrow keys**:
```bash
SESSION="nav_test"
trap "tmux kill-session -t '$SESSION' 2>/dev/null" EXIT

tmux new-session -d -s "$SESSION"
tmux send-keys -t "$SESSION" "tui_app" Enter
sleep 2

# Send arrow keys
tmux send-keys -t "$SESSION" "Down" "Down" "Up" "Enter"
sleep 1

# Verify navigation worked
tmux capture-pane -t "$SESSION" -p | grep -q "Selected: Second Item"
```

**Test vim keys**:
```bash
tmux send-keys -t "$SESSION" "j" "j" "k" "Enter"
sleep 1

# Verify cursor moved
tmux capture-pane -t "$SESSION" -p | grep -q "Selected: First Item"
```

### Screen Assertion Pattern

```bash
# 1. Capture clean screen state
tmux capture-pane -t "$SESSION" -p -S - > screen_state.txt

# 2. Verify UI elements present
grep -q "Main Panel" screen_state.txt
grep -q "Sidebar" screen_state.txt

# 3. Verify absence of errors
! grep -iE "error|exception|traceback" screen_state.txt

# 4. Count elements
item_count=$(grep -c "^│.*item" screen_state.txt)
[ "$item_count" -eq 5 ]
```

### Interactive Input Testing

```bash
SESSION="input_test"
trap "tmux kill-session -t '$SESSION' 2>/dev/null" EXIT

tmux new-session -d -s "$SESSION"
tmux send-keys -t "$SESSION" "tui_app" Enter
sleep 2

# Activate filter
tmux send-keys -t "$SESSION" "/"
sleep 0.5

# Type search query
tmux send-keys -t "$SESSION" "test_query"
sleep 0.5

# Verify filter appears
OUTPUT=$(tmux capture-pane -t "$SESSION" -p)
echo "$OUTPUT" | grep -q "Filter: test_query"

# Cancel
tmux send-keys -t "$SESSION" "Escape"
sleep 0.5

# Verify filter cleared
OUTPUT=$(tmux capture-pane -t "$SESSION" -p)
! echo "$OUTPUT" | grep -q "Filter:"
```

## Concrete Examples

### Example 1: Test htop

```bash
SESSION="htop_test"
trap "tmux kill-session -t '$SESSION' 2>/dev/null" EXIT

# Setup
tmux new-session -d -s "$SESSION" -x 80 -y 24
tmux send-keys -t "$SESSION" "htop" Enter
sleep 2

# Verify htop is running
OUTPUT=$(tmux capture-pane -t "$SESSION" -p)
echo "$OUTPUT" | grep -q "CPU"
echo "$OUTPUT" | grep -q "Mem"

# Test navigation
tmux send-keys -t "$SESSION" "F1"  # Help
sleep 1
OUTPUT=$(tmux capture-pane -t "$SESSION" -p)
echo "$OUTPUT" | grep -q "Help"

# Exit
tmux send-keys -t "$SESSION" "q"
```

### Example 2: Test vim

```bash
SESSION="vim_test"
trap "tmux kill-session -t '$SESSION' 2>/dev/null" EXIT

# Setup
tmux new-session -d -s "$SESSION"
tmux send-keys -t "$SESSION" "vim /tmp/test.txt" Enter
sleep 2

# Verify vim opened
OUTPUT=$(tmux capture-pane -t "$SESSION" -p)
echo "$OUTPUT" | grep -q "VIM"

# Test editing
tmux send-keys -t "$SESSION" "i" "Hello World" "Escape"
sleep 1
tmux send-keys -t "$SESSION" ":wq" Enter
sleep 1

# Verify file content
cat /tmp/test.txt | grep -q "Hello World"
```

### Example 3: Test lazyclaude Marketplace View

```bash
SESSION="lazyclaude_marketplace"
PROJECT_DIR="/home/michael/work/ai/PROJECTS/lazyclaude"
trap "tmux kill-session -t '$SESSION' 2>/dev/null" EXIT

# Setup
cd "$PROJECT_DIR" || exit 1
tmux new-session -d -s "$SESSION" -x 120 -y 40
tmux send-keys -t "$SESSION" "uv run lazyclaude --debug" Enter
sleep 3

# Test 1: Launch verification
echo "Test 1: App launched"
OUTPUT=$(tmux capture-pane -t "$SESSION" -p)
echo "$OUTPUT" | grep -q "LazyClaude"
echo "PASS: App launched"

# Test 2: Switch to marketplace view
echo "Test 2: Marketplace view"
tmux send-keys -t "$SESSION" "M"
sleep 1
OUTPUT=$(tmux capture-pane -t "$SESSION" -p)
echo "$OUTPUT" | grep -q "Marketplace"
echo "PASS: Marketplace view active"

# Test 3: Navigation
echo "Test 3: Navigation"
tmux send-keys -t "$SESSION" "j" "j" "k"
sleep 1
OUTPUT=$(tmux capture-pane -t "$SESSION" -p)
echo "$OUTPUT" | grep -q "superpowers"
echo "PASS: Navigation working"

# Test 4: Filter
echo "Test 4: Filter"
tmux send-keys -t "$SESSION" "/"
sleep 0.5
tmux send-keys -t "$SESSION" "developing"
sleep 0.5
OUTPUT=$(tmux capture-pane -t "$SESSION" -p)
echo "$OUTPUT" | grep -q "developing-claude-code"
echo "PASS: Filter working"
tmux send-keys -t "$SESSION" "Escape"

# Test 5: Exit
echo "Test 5: Clean exit"
tmux send-keys -t "$SESSION" "q"
sleep 1
! tmux has-session -t "$SESSION" 2>/dev/null
echo "PASS: Clean exit"

echo "All tests passed!"
```

## Screenshot Testing Pattern

```bash
# Capture baseline
SESSION="screenshot_test"
trap "tmux kill-session -t '$SESSION' 2>/dev/null" EXIT

tmux new-session -d -s "$SESSION"
tmux send-keys -t "$SESSION" "tui_app" Enter
sleep 2
tmux capture-pane -t "$SESSION" -p > baseline.txt

# Make changes
tmux send-keys -t "$SESSION" "action_sequence"
sleep 1

# Capture new state
tmux capture-pane -t "$SESSION" -p > current.txt

# Compare (allowing for timestamps)
diff -u baseline.txt current.txt || true
```

## Common TUI Testing Scenarios

### Scenario 1: Menu Navigation Test

```bash
SESSION="menu_nav_test"
trap "tmux kill-session -t '$SESSION' 2>/dev/null" EXIT

tmux new-session -d -s "$SESSION"
tmux send-keys -t "$SESSION" "menu_app" Enter
sleep 2

# Test navigation
for key in Down Down Down Enter; do
  tmux send-keys -t "$SESSION" "$key"
  sleep 0.3
done

# Verify correct screen
OUTPUT=$(tmux capture-pane -t "$SESSION" -p)
echo "$OUTPUT" | grep -q "Selected: Third Option"
```

### Scenario 2: Input Modal Test

```bash
SESSION="modal_test"
trap "tmux kill-session -t '$SESSION' 2>/dev/null" EXIT

tmux new-session -d -s "$SESSION"
tmux send-keys -t "$SESSION" "app_with_modal" Enter
sleep 2

# Activate modal
tmux send-keys -t "$SESSION" "a"
sleep 0.5

# Type input
tmux send-keys -t "$SESSION" "test_input"
sleep 0.5

# Submit
tmux send-keys -t "$SESSION" "Enter"
sleep 0.5

# Verify submission
OUTPUT=$(tmux capture-pane -t "$SESSION" -p)
echo "$OUTPUT" | grep -q "Added: test_input"
```

### Scenario 3: Error Handling Test

```bash
SESSION="error_test"
trap "tmux kill-session -t '$SESSION' 2>/dev/null" EXIT

tmux new-session -d -s "$SESSION"
tmux send-keys -t "$SESSION" "app" Enter
sleep 2

# Trigger error
tmux send-keys -t "$SESSION" "invalid_command"
sleep 1

# Verify error message shown
OUTPUT=$(tmux capture-pane -t "$SESSION" -p)
echo "$OUTPUT" | grep -q "Error:"

# Verify app still responsive
tmux send-keys -t "$SESSION" "q"
sleep 0.5
OUTPUT=$(tmux capture-pane -t "$SESSION" -p)
! echo "$OUTPUT" | grep -q "Error:"  # Error cleared
```

## Verification Techniques

### 1. Content-Based Verification

```bash
# Check for expected text
tmux capture-pane -t "$SESSION" -p | grep -q "Expected Text"

# Check for absence
tmux capture-pane -t "$SESSION" -p | ! grep -q "Unexpected Error"

# Count occurrences
count=$(tmux capture-pane -t "$SESSION" -p | grep -c "Item")
[ "$count" -eq 10 ]
```

### 2. Layout Verification

```bash
# Check panel structure (Textual apps)
OUTPUT=$(tmux capture-pane -t "$SESSION" -p)
echo "$OUTPUT" | grep -q "┌─.*─┐"  # Borders present

# Check columns aligned
echo "$OUTPUT" | awk '{print NR, $1}' | grep -q "^1   Header1"
```

### 3. Interactive State Verification

```bash
# Send query command
tmux send-keys -t "$SESSION" "?"
sleep 0.5

# Verify help shown
OUTPUT=$(tmux capture-pane -t "$SESSION" -p)
echo "$OUTPUT" | grep -q "Key Bindings"

# Exit help
tmux send-keys -t "$SESSION" "q"
sleep 0.5

# Verify back to main screen
OUTPUT=$(tmux capture-pane -t "$SESSION" -p)
echo "$OUTPUT" | grep -q "Main Panel"
```

## Debugging TUI Tests

### Enable Verbose Mode

```bash
# Launch with debug flags
tmux send-keys -t "$SESSION" "app --debug --verbose 2>&1 | tee app.log" Enter
```

### Capture Color Output

```bash
# Preserve escape sequences for debugging
tmux capture-pane -e -t "$SESSION" -p > debug_output.txt
```

### Monitor Session Real-Time

```bash
# Attach to watch test (in separate terminal)
tmux attach -t "$SESSION"

# Detach: Ctrl+b, d
```

### Check Session Dimensions

```bash
# Verify terminal size
OUTPUT=$(tmux capture-pane -t "$SESSION" -p)
LINES=$(echo "$OUTPUT" | wc -l)
echo "Screen has $LINES lines"
```

## Best Practices

1. **Always use trap for cleanup** - Prevents orphaned TUI sessions
2. **Add sufficient sleep delays** - TUIs need time to render
3. **Test session dimensions** - Apps behave differently at various sizes
4. **Capture full pane history** - Use `-S -` to catch startup messages
5. **Debug with attachment** - Watch tests run in real-time when troubleshooting
6. **Preserve escape sequences** - Use `-e` flag when debugging rendering issues
7. **Test keyboard alternatives** - Verify both vim (j/k) and arrow keys work
8. **Verify clean exit** - Ensure app exits properly without orphan sessions

## Common Issues

### Issue: TUI Doesn't Render

**Solution**: Set TERM and wait longer
```bash
tmux send-keys -t "$SESSION" "export TERM=xterm-256color" Enter
sleep 2
tmux send-keys -t "$SESSION" "tui_app" Enter
sleep 5  # Give more time
```

### Issue: Commands Not Received

**Solution**: Check TUI is ready for input
```bash
# Wait for prompt
sleep 3
tmux send-keys -t "$SESSION" "command" Enter
```

### Issue: Screen Too Small/Large

**Solution**: Create session with specific size
```bash
tmux new-session -d -s "$SESSION" -x 120 -y 40
```

### Issue: Escape Sequences in Output

**Solution**: Strip control codes for verification
```bash
tmux capture-pane -t "$SESSION" -p | sed 's/\x1b\[[0-9;]*m//g' > clean.txt
```
