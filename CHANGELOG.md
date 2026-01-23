# Changelog

All notable changes to this marketplace will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [1.1.1] - 2026-01-23

### Fixed
- **Marketplace naming** - Changed marketplace name from "tmux" to "tmux-automation" to match plugin name and eliminate double-colon display in skill list
- **Skill description compliance** - Removed workflow summary from description, now focuses only on triggering conditions per superpowers:writing-skills CSO guidelines

### Changed
- Improved skill description per Claude Search Optimization best practices

## [1.1.0] - 2025-12-30

### Changed
- **Refactored basic skill** - Simplified SKILL.md from 340 to 124 lines
- Focus on interactive CLI usage, not automation patterns
- Removed advanced automation patterns (already in references)
- Removed multi-session management (see patterns.md)
- Removed complex error handling patterns (see troubleshooting.md)
- Kept: session naming, core commands, basic workflow, debugging

### Note
Advanced automation patterns remain available in reference files:
- `cli-automation.md` - Polling, timeouts, process monitoring
- `patterns.md` - Multi-session, verification patterns
- `troubleshooting.md` - Error handling, debugging

## [1.0.0] - 2025-12-30

### Added
- Initial release of tmux automation marketplace
- **tmux-automation plugin** with:
  - Core skill for tmux session management and automation
  - `/tmux` command for quick skill invocation
  - `tmux-automation` agent for automated workflows
- Session naming convention (memorable names, NO timestamps)
- TUI testing patterns for terminal applications
- CLI automation workflows for interactive commands
- 25+ reusable automation recipes
- Comprehensive troubleshooting guide
- Error handling patterns with traps and timeouts
- Multi-session management support
- Output capture and verification techniques

### Features
- Session lifecycle management (create, use, kill)
- Command automation (send-keys with proper timing)
- Output capture (full history, colors, filtering)
- Verification patterns (success checks, error detection)
- Interactive prompt handling (yes/no, multi-input)
- Long-running process monitoring
- TUI navigation testing (arrow keys, vim keys)
- Real-time output monitoring
- Parallel session execution
- Debugging techniques and tools

### Documentation
- Marketplace README with quick start guide
- Plugin README with usage examples
- 4 comprehensive reference files:
  - tui-testing.md (~800 lines)
  - cli-automation.md (~700 lines)
  - patterns.md (~900 lines)
  - troubleshooting.md (~500 lines)

## Links

- [Version 1.0.0](https://github.com/orgoj/orgoj-claude-marketplace-tmux/releases/tag/v1.0.0)
- [Marketplace](https://github.com/orgoj/orgoj-claude-marketplace-tmux)
