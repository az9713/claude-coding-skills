# Migration to Claude Code Plugin Conventions

This document details the changes made to update the `andrej-karpathy-skills` plugin to follow current Claude Code conventions (as of v2.1.x).

---

## Summary of Changes

| File | Change | Reason |
|------|--------|--------|
| `plugin.json` | Removed `displayName` | Not a documented manifest field |
| `plugin.json` | Changed `author` format | Must be object, not string |
| `plugin.json` | Changed `skills` path format | Should point to directory, not individual files |
| `plugin.json` | Added `homepage` and `keywords` | Improves discoverability |
| `SKILL.md` | Removed `license` from frontmatter | Not a valid skill frontmatter field |
| `README.md` | Updated install command | CLI syntax changed |
| All docs | Updated skill invocation name | Plugin skills are namespaced |

---

## Detailed Changes

### 1. Plugin Manifest (`plugin.json`)

#### Before
```json
{
  "name": "andrej-karpathy-skills",
  "displayName": "Karpathy Coding Guidelines",
  "version": "1.0.0",
  "description": "Behavioral guidelines...",
  "author": "forrestchang",
  "license": "MIT",
  "repository": "https://github.com/forrestchang/andrej-karpathy-skills",
  "skills": [
    "skills/karpathy-guidelines/SKILL.md"
  ]
}
```

#### After
```json
{
  "name": "andrej-karpathy-skills",
  "version": "1.0.0",
  "description": "Behavioral guidelines...",
  "author": {
    "name": "forrestchang"
  },
  "license": "MIT",
  "repository": "https://github.com/forrestchang/andrej-karpathy-skills",
  "homepage": "https://github.com/forrestchang/andrej-karpathy-skills",
  "keywords": ["coding", "guidelines", "best-practices", "code-quality", "karpathy"],
  "skills": "./skills/"
}
```

#### Why Each Change

| Change | Reason |
|--------|--------|
| Removed `displayName` | The [plugin manifest schema](https://code.claude.com/docs/en/plugins-reference.md) does not include `displayName`. The `name` field serves as both identifier and display name. |
| `author` → object | Per the schema, `author` must be an object with optional `name`, `email`, and `url` fields. A plain string is invalid and may cause validation errors. |
| `skills` → directory path | The `skills` field should be a string or array pointing to directories, not individual files. Claude Code auto-discovers `SKILL.md` files within skill subdirectories. Paths must start with `./`. |
| Added `homepage` | Provides documentation URL for users browsing plugins. |
| Added `keywords` | Enables plugin discovery when users search marketplaces. |

---

### 2. Skill File (`skills/karpathy-guidelines/SKILL.md`)

#### Before
```yaml
---
name: karpathy-guidelines
description: Behavioral guidelines to reduce common LLM coding mistakes...
license: MIT
---
```

#### After
```yaml
---
name: karpathy-guidelines
description: Behavioral guidelines to reduce common LLM coding mistakes...
---
```

#### Why

The [skill frontmatter reference](https://code.claude.com/docs/en/skills.md) documents these valid fields:

- `name` - Display name for the skill
- `description` - What the skill does (used by Claude to decide when to load it)
- `argument-hint` - Hint for autocomplete
- `disable-model-invocation` - Prevent Claude from auto-invoking
- `user-invocable` - Hide from `/` menu
- `allowed-tools` - Tools Claude can use without permission
- `model` - Model to use when skill is active
- `context` - Set to `fork` for subagent execution
- `agent` - Subagent type for `context: fork`
- `hooks` - Hooks scoped to this skill

`license` is **not** a valid frontmatter field. License information belongs in the plugin manifest (`plugin.json`) or a separate `LICENSE` file.

---

### 3. Installation Command

#### Before
```bash
claude plugins add https://github.com/forrestchang/andrej-karpathy-skills
```

#### After
```bash
claude plugin install andrej-karpathy-skills
```

Or for local development:
```bash
claude --plugin-dir /path/to/andrej-karpathy-skills
```

#### Why

The CLI command syntax changed. The current [CLI reference](https://code.claude.com/docs/en/plugins-reference.md#cli-commands-reference) documents:

- `claude plugin install <plugin>` - Install from marketplace
- `claude plugin uninstall <plugin>` - Remove plugin
- `claude plugin enable/disable <plugin>` - Toggle without removing
- `claude plugin update <plugin>` - Update to latest version

The old `claude plugins add` syntax is no longer valid.

---

### 4. Skill Invocation Name

#### Before
The documentation implied the skill would be invoked as `/karpathy-guidelines`.

#### After
Plugin skills are namespaced: `/andrej-karpathy-skills:karpathy-guidelines`

#### Why

From the [plugins documentation](https://code.claude.com/docs/en/plugins.md):

> Plugin skills are always namespaced (like `/greet:hello`) to prevent conflicts when multiple plugins have skills with the same name.

The namespace is the plugin `name` from `plugin.json`, followed by `:`, followed by the skill name. This prevents collisions when multiple plugins define skills with the same name.

---

## Directory Structure Conventions

### Correct Structure
```
my-plugin/
├── .claude-plugin/
│   └── plugin.json      ← ONLY the manifest goes here
├── skills/              ← At plugin root, NOT inside .claude-plugin/
│   └── my-skill/
│       └── SKILL.md
├── commands/            ← At plugin root (legacy, use skills/ for new work)
├── agents/              ← At plugin root
└── hooks/               ← At plugin root
```

### Common Mistake
```
my-plugin/
├── .claude-plugin/
│   ├── plugin.json
│   ├── skills/          ← WRONG: skills inside .claude-plugin/
│   └── commands/        ← WRONG: commands inside .claude-plugin/
```

### Why

From the [plugins documentation](https://code.claude.com/docs/en/plugins.md):

> **Common mistake**: Don't put `commands/`, `agents/`, `skills/`, or `hooks/` inside the `.claude-plugin/` directory. Only `plugin.json` goes inside `.claude-plugin/`. All other directories must be at the plugin root level.

---

## References

- [Plugins documentation](https://code.claude.com/docs/en/plugins.md) - Creating and structuring plugins
- [Plugins reference](https://code.claude.com/docs/en/plugins-reference.md) - Complete manifest schema and CLI commands
- [Skills documentation](https://code.claude.com/docs/en/skills.md) - Skill file format and frontmatter fields
- [Changelog](https://github.com/anthropics/claude-code/blob/main/CHANGELOG.md) - Version history and breaking changes
