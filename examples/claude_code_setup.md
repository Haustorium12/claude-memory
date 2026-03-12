# Wiring claude-memory into Claude Code

This guide shows how to integrate `claude-memory` with Claude Code so your AI assistant has persistent memory across sessions.

## 1. Install

```bash
pip install claude-memory
```

## 2. Initialize

```bash
claude-memory init
```

## 3. Configure Your Paths

Edit `~/.claude-memory/config.json`:

```json
{
  "index_paths": [
    {"path": "/home/you/projects/myapp/docs", "depth": 3},
    {"path": "/home/you/notes", "depth": 2}
  ],
  "evergreen_patterns": [
    "README.md",
    "CLAUDE.md",
    "ARCHITECTURE.md",
    "decisions/",
    "ADR-"
  ],
  "category_rules": [
    {"pattern": "/daily/", "category": "daily"},
    {"pattern": "/docs/", "category": "reference"},
    {"pattern": "/adr/", "category": "reference"},
    {"pattern": "/notes/", "category": "project"}
  ]
}
```

## 4. Build the Index

```bash
claude-memory index
```

## 5. Add to CLAUDE.md

Add this block to your project's `CLAUDE.md` or your global `~/.claude/CLAUDE.md`:

```markdown
# Memory System

## On Startup
Load recent context by running:
  claude-memory daily --load
  claude-memory periodic --load

## Before Deep Questions
When answering questions about the project's history, architecture, or past decisions,
search memory first:
  claude-memory search "relevant topic" --json

## During Work
Log significant events so the next session has context:
  claude-memory daily --append "Fixed the auth token refresh bug in middleware"
  claude-memory daily --append "Decided to switch from Redis to PostgreSQL for session storage"

## Periodic Notes
At the end of the week, synthesize daily logs into a weekly summary:
  claude-memory weekly --synthesize
At the end of the month, synthesize weekly notes into a monthly summary:
  claude-memory monthly --synthesize
Append high-level observations any time:
  claude-memory weekly --append "Shipped v2.0 of the API"
  claude-memory monthly --append "Team grew from 3 to 5 engineers"

## Periodic Re-index
After significant documentation changes:
  claude-memory index
```

## 6. Automate Indexing (Optional)

### On Every Claude Code Session Start

Add to your shell profile (`.bashrc`, `.zshrc`, etc.):

```bash
# Re-index memory on shell start (fast -- delta sync skips unchanged files)
claude-memory index 2>/dev/null &
```

### As a Cron Job

```bash
# Re-index every hour
0 * * * * claude-memory index >> /tmp/claude-memory-index.log 2>&1
```

### With a File Watcher (fswatch/inotifywait)

```bash
# macOS with fswatch
fswatch -o ~/notes ~/projects/*/docs | xargs -n1 -I{} claude-memory index

# Linux with inotifywait
inotifywait -m -r -e modify,create,delete ~/notes ~/projects/*/docs |
  while read; do claude-memory index; done
```

## Tips

- **Evergreen patterns matter.** Mark your architecture docs, decision records, and
  team/people notes as evergreen so they never decay in search results.

- **Daily logs are the bridge.** The most important thing for session continuity is
  logging what you did. A one-liner at the end of each session saves 5 minutes of
  re-explanation at the start of the next one.

- **Categories help at scale.** If you have hundreds of documents, use category
  filters (`-c project`) to narrow search results.

- **JSON output for programmatic use.** The `--json` flag outputs structured data
  that other tools can parse:

  ```bash
  claude-memory search "auth" --json | python -c "import sys,json; print(json.load(sys.stdin)[0]['source'])"
  ```
