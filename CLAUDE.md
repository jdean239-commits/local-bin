# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Overview

This directory (`C:\Users\jdean\.local\bin`) is a Claude Code CLI installation directory, not a source code project. It contains only the pre-compiled `claude.exe` binary (Windows x86-64, ~233 MB).

There is no source code, build system, or test suite here.

## Using Claude Code

```bash
# Interactive session
claude

# Non-interactive prompt
claude -p "your prompt"

# Resume previous session
claude --continue

# Select a specific model
claude --model opus
```

## Configuration

User configuration and state are stored in `~/.claude/`:

- `settings.json` — user preferences
- `projects/` — per-project session data and memory
- `memory/` — persistent auto-memory files used across sessions
