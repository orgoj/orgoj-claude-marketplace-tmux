# Tmux Automation Marketplace

[![Marketplace](https://img.shields.io/badge/marketplace-tmux-blue)](https://github.com/orgoj/orgoj-claude-marketplace-tmux)
[![License](https://img.shields.io/badge/license-MIT-green)](LICENSE)

Tmux automation marketplace for testing TUI applications and automating interactive CLI commands.

**Marketplace:** `tmux`
**Repository:** https://github.com/orgoj/orgoj-claude-marketplace-tmux
**Maintainer:** [Orgoj](https://github.com/orgoj)

## Quick Start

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

## Available Plugins

### tmux-automation

Tmux automation skill with command and agent for terminal workflows.

- **Skill**: `tmux-automation` - Core tmux patterns and workflows
- **Command**: `/tmux` - Quick skill invocation
- **Agent**: `tmux-automation` - Automated workflow execution

**Version:** 1.1.1

## Features

- **Session Management**: Create, use, and cleanup tmux sessions
- **Command Automation**: Send keys, capture output, verify results
- **TUI Testing**: Test terminal applications (htop, vim, textual TUIs)
- **CLI Automation**: Interactive prompts, long-running processes
- **Error Handling**: Traps, timeouts, verification patterns

## Usage

### Quick Start with Command

```bash
/tmux
```

### Use Agent

Ask for tmux automation tasks and the tmux-automation agent will handle them.

### Example: Test a TUI Application

```bash
SESSION="htop_test"
trap "tmux kill-session -t '$SESSION' 2>/dev/null" EXIT

tmux new-session -d -s "$SESSION"
tmux send-keys -t "$SESSION" "htop" Enter
sleep 2

tmux capture-pane -t "$SESSION" -p | grep -q "CPU"
echo "htop running"
```

## Documentation

- **Plugin README**: [plugins/tmux-automation/README.md](plugins/tmux-automation/README.md)
- **Skill**: Core tmux automation knowledge with quick examples
- **References**:
  - `tui-testing.md` - TUI application testing patterns
  - `cli-automation.md` - Interactive CLI workflows
  - `patterns.md` - 25+ reusable automation recipes
  - `troubleshooting.md` - Common issues and solutions

## Development

### Local Testing

```bash
# Add local marketplace for testing
/plugin marketplace add /home/michael/work/ai/CLAUDE/marketplaces/orgoj-claude-marketplace-tmux

# Install plugin
/plugin install tmux-automation@tmux-automation

# Restart Claude Code

# Test: /tmux command loads skill
# Test: Agent responds to tmux automation requests

# Clean up
/plugin uninstall tmux-automation@tmux-automation
```

## Author

Michael Heca <michael.heca@gmail.com> (@orgoj)

## License

MIT License - see [LICENSE](LICENSE) for details.

## Version History

See [CHANGELOG.md](CHANGELOG.md) for detailed version history.

**Current version:** 1.1.1 (2026-01-23)

## Links

- [Claude Code Documentation](https://docs.claude.com/en/docs/claude-code/)
- [Plugin Reference](https://docs.claude.com/en/docs/claude-code/plugins-reference)
- [tmux Manual](https://man7.org/linux/man-pages/man1/tmux.1.html)
