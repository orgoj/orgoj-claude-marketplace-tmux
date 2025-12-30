---
description: Bump version across all files in this marketplace
argument-hint: <new-version>
allowed-tools: Bash(grep:*), Edit, Read
---

# Bump Version to $ARGUMENTS

Update version from current to `$ARGUMENTS` in all files.

## Files to Update

1. **`plugins/tmux-automation/.claude-plugin/plugin.json`** - `"version": "X.Y.Z"`
2. **`.claude-plugin/marketplace.json`** - `"version": "X.Y.Z"`
3. **`plugins/tmux-automation/.claude-plugin/marketplace.json`** - `"version": "X.Y.Z"`
4. **`README.md`** - `**Version:** X.Y.Z` and `**Current version:** X.Y.Z`
5. **`CHANGELOG.md`** - Add new `## [X.Y.Z] - YYYY-MM-DD` section (if not exists)

## Process

1. Find current version: `grep -rn '"version"' . --include="*.json" | head -1`
2. Update each file with new version using Edit tool
3. Verify all updated: `grep -rn "new_version" .`
