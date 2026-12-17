# Claude Code Log

A Python CLI tool that converts Claude Code and Pi transcript JSONL files into readable HTML format.

## Project Overview

This tool processes Claude Code and Pi transcript files (stored as JSONL) and generates clean, minimalist HTML pages with comprehensive session navigation and token usage tracking. It's designed to create a readable log of your AI coding agent interactions with rich metadata and easy navigation.

## Key Features

- **Project Hierarchy Processing**: Process entire `~/.claude/projects/` directory with linked index page
- **Individual Session Files**: Generate separate HTML files for each session with navigation links
- **Session Navigation**: Interactive table of contents with session summaries and quick navigation
- **Token Usage Tracking**: Display token consumption for individual messages and session totals
- **Runtime Message Filtering**: JavaScript-powered filtering to show/hide message types
- **Date Range Filtering**: Filter messages using natural language (e.g., "today", "yesterday")
- **Markdown Rendering**: Server-side markdown with syntax highlighting using mistune

## Usage

```bash
# Process all Claude Code projects (default)
claude-code-log

# Process all Pi sessions
claude-code-log --pi

# Single file (auto-detects format)
claude-code-log path/to/transcript.jsonl

# With browser open
claude-code-log --open-browser

# Date filtering (natural language)
claude-code-log --from-date "yesterday" --to-date "today"
claude-code-log --from-date "last week"
```

**Output Files Generated:**
- `~/.claude/projects/index.html` (or `~/.pi/agent/sessions/index.html` with `--pi`) - Master index
- `project-name/index.html` - Project session index
- `project-name/session-{id}.html` - Individual session pages

## Regeneration

Normal runs are fully incremental: transcript (JSONL) file changes are detected automatically via mtime comparison, triggering re-parsing and HTML regeneration for affected sessions. No flags needed for transcript updates.

The flags below are for when the *rendering code* changes (templates, CSS, formatters) but transcripts haven't:

- **`--regenerate N`**: Invalidates HTML cache for sessions active in the last N seconds, then regenerates. Fast (skips JSONL re-parsing). Use during development after template/CSS changes.
- **`--clear-cache`**: Deletes all cached data (JSONL parse cache + HTML cache), then re-parses and regenerates everything. Nuclear option.
- **`--clear-output`**: Deletes all HTML files on disk, then regenerates from cached data. Use if HTML files are corrupted or out of sync with the cache DB.

## Development

See @CONTRIBUTING.md for detailed development setup, testing, architecture, and release process.

### Worktree Usage

When working in a git worktree, use `uv run --directory /path/to/worktree` (not `cd /path && uv run`) to ensure `uv` picks up the worktree's source code rather than the repo root's.

### Claude-Specific Testing Tips

**Always use `-n auto` for parallel test execution:**

```bash
# Unit tests (fast, recommended for development)
just test
# or: uv run pytest -n auto -m "not browser" -v

# Browser tests
just test-browser
# or: uv run pytest -n auto -m browser

# All tests
just test-all
```

**Tip:** Add `-x` to stop on first failure (e.g., `uv run pytest -n auto -m "not browser" -v -x`).

### Code Quality

```bash
ruff format           # Format code
ruff check --fix      # Lint and fix
uv run pyright        # Type check
uv run ty check       # Alternative type check
```

### Performance Profiling

```bash
CLAUDE_CODE_LOG_DEBUG_TIMING=1 claude-code-log path/to/file.jsonl
```

## Architecture

For detailed architecture documentation, see:
- [dev-docs/rendering-architecture.md](dev-docs/rendering-architecture.md) - Data flow and rendering pipeline
- [dev-docs/messages.md](dev-docs/messages.md) - Message type reference
- [dev-docs/css-classes.md](dev-docs/css-classes.md) - CSS class combinations
