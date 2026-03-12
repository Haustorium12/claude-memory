# Using claude-memory with an Obsidian Vault

Obsidian vaults are markdown-native, which makes them a natural fit for `claude-memory`. This guide shows how to index your vault and use it as the knowledge base for AI coding assistants.

## 1. Install and Initialize

```bash
pip install claude-memory
claude-memory init
```

## 2. Configure for Your Vault

Edit `~/.claude-memory/config.json`:

```json
{
  "index_paths": [
    {"path": "/path/to/your/obsidian-vault", "depth": 5}
  ],
  "skip_dirs": [
    ".obsidian",
    ".git",
    ".trash",
    "node_modules",
    "__pycache__",
    "chromadb"
  ],
  "evergreen_patterns": [
    "README.md",
    "MOC",
    "Index",
    "Templates/",
    "People/",
    "Decisions/",
    "Architecture"
  ],
  "category_rules": [
    {"pattern": "/daily/", "category": "daily"},
    {"pattern": "/journal/", "category": "daily"},
    {"pattern": "daily note", "category": "daily"},
    {"pattern": "/projects/", "category": "project"},
    {"pattern": "/reference/", "category": "reference"},
    {"pattern": "/archive/", "category": "archive"},
    {"pattern": "/templates/", "category": "config"}
  ],
  "decay_half_life_days": 60
}
```

### Notes on Obsidian-Specific Settings

- **depth: 5** -- Obsidian vaults tend to have deeper folder structures than flat note systems.
- **.obsidian in skip_dirs** -- This directory contains Obsidian's internal config and plugins. You don't want it indexed.
- **.trash in skip_dirs** -- Obsidian's soft-delete folder.
- **MOC / Index in evergreen** -- If you use Maps of Content or index notes, these are structural and should never decay.
- **decay_half_life_days: 60** -- Obsidian vaults tend to have more long-lived reference content, so a longer decay half-life makes sense.

## 3. Build the Index

```bash
claude-memory index
claude-memory index --stats  # Check what got indexed
```

## 4. Search Your Vault

```bash
# Semantic search across your entire vault
claude-memory search "how does the auth system work"

# Filter to project notes only
claude-memory search "deployment steps" -c project

# Find recent daily entries
claude-memory search "standup notes" -c daily

# Full keyword search (no semantic matching)
claude-memory search "PostgreSQL migration" --keyword-only
```

## 5. Obsidian Daily Notes Integration

If you use Obsidian's Daily Notes plugin, you can configure `claude-memory` to use the same directory:

```json
{
  "daily_log_dir": "/path/to/your/obsidian-vault/Daily Notes"
}
```

Now `claude-memory daily --append "message"` writes to the same files Obsidian's daily notes uses, and `claude-memory daily --load` pulls from them.

**Note:** Make sure your daily note filenames use ISO date format (YYYY-MM-DD.md). If your Obsidian daily notes use a different format, you may need to keep `claude-memory`'s daily logs in a separate directory.

## Tips

- **Re-index after Obsidian Sync.** If you sync your vault across devices, run `claude-memory index` after sync completes to pick up changes from other devices.

- **Exclude large attachments folders.** If your vault has a folder full of PDFs or images, add it to `skip_dirs` since claude-memory only indexes text files anyway, but skipping the directory walk saves time.

- **Link-aware search is not built in (yet).** claude-memory indexes file content, not Obsidian's `[[wiki-links]]` graph. Semantic search partially compensates for this since related concepts cluster in vector space even without explicit links.
