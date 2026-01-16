# 🔍 Claude Code Utilities

![Demo](demo.gif)

> CLAUDE.md analyzer + Git repo status scanner with ASCII diagrams

[![Claude Code Plugin](https://img.shields.io/badge/Claude%20Code-Plugin-blue?style=for-the-badge&logo=anthropic)](https://claude.ai/claude-code)
[![Version](https://img.shields.io/badge/version-1.1.0-green?style=for-the-badge)](https://github.com/ybouhjira/claude-md-checker/releases)
[![License](https://img.shields.io/badge/license-MIT-orange?style=for-the-badge)](LICENSE)

## 📋 What is this?

A Claude Code plugin with two utilities:

### `/mdchecker` - CLAUDE.md Analyzer
Analyzes your `CLAUDE.md` configuration files and provides:

- **Deep analysis** of your configuration rules
- **Categorized suggestions** for what to add, remove, or modify
- **Interactive checkboxes** to select which cleanups to apply
- **Safe modifications** with automatic backups

### `/gh` - Git Repo Status Scanner
Scans all git repos in current folder and shows:

- **Summary stats** (clean, dirty, ahead, behind)
- **ASCII diagram** of repo status
- **UML diagram** option (opens in UML Viewer)
- **Quick action suggestions**

```
┌─────────────────────────────────────────────────────────────┐
│                    📁 Projects (58 repos)                   │
├─────────────────────────────────────────────────────────────┤
│   ⚠️ DIRTY (30)              ✅ CLEAN (28)                  │
│   ┌─────────────┐            ┌─────────────┐               │
│   │ repo1  23∆  │            │ repo-a      │               │
│   │ repo2  18∆  │───commit──▶│ repo-b      │───synced──▶ ☁️│
│   └─────────────┘            └─────────────┘     GitHub    │
└─────────────────────────────────────────────────────────────┘
```

## ✨ Features

| Feature | Description |
|---------|-------------|
| 🎯 **Smart Analysis** | Detects redundant, outdated, and conflicting rules |
| 📊 **Health Score** | Get an overall score for your configuration |
| 🏷️ **8 Categories** | Organized analysis across formatting, tools, security, and more |
| ☑️ **Interactive** | Select exactly which changes to apply |
| 💾 **Safe** | Automatic backups before any modifications |

## 🚀 Installation

### Option 1: Add to your plugins (Recommended)

Add to your `~/.claude/plugins.json`:

```json
{
  "plugins": [
    "github:ybouhjira/claude-md-checker"
  ]
}
```

### Option 2: Clone locally

```bash
git clone https://github.com/ybouhjira/claude-md-checker.git ~/.claude/plugins/claude-md-checker
```

Then add to `~/.claude/plugins.json`:

```json
{
  "plugins": [
    "~/.claude/plugins/claude-md-checker"
  ]
}
```

## 📖 Usage

### /mdchecker
```bash
/mdchecker           # Analyze both global and project CLAUDE.md
/mdchecker global    # Global only
/mdchecker project   # Project only
```

### /gh
```bash
/gh                  # Simple ASCII output (default)
/gh simple           # Text-based diagram in terminal
/gh diagram          # Open visual UML diagram
/gh both             # Both text output + UML Viewer
```

## 📊 Example Output

```
╔══════════════════════════════════════════════════════════════╗
║                   CLAUDE.md HEALTH CHECK                      ║
╠══════════════════════════════════════════════════════════════╣
║  📊 Overall Score: 72/100                                     ║
║  📄 Files Analyzed: ~/.claude/CLAUDE.md                       ║
║  📏 Total Lines: 847                                          ║
╚══════════════════════════════════════════════════════════════╝

┌─────────────────────────────────────────┐
│ 🎨 FORMATTING & STYLE                   │
├─────────────────────────────────────────┤
│ Health: ████████░░ 80%                  │
│ Lines: 45 | Sections: 3                 │
└─────────────────────────────────────────┘

📋 Current Rules:
  ✓ Status block format defined
  ✓ Emoji usage preferences set

⚠️ Issues Found:
  • Duplicate formatting rules on lines 23 and 156
  • Overly verbose status block section (67 lines)

💡 Suggestions:
  REMOVE:
    □ Duplicate "keep responses concise" rule

  MODIFY:
    □ Consolidate status block instructions
```

## 🏷️ Analysis Categories

| Category | What it checks |
|----------|----------------|
| 🎨 **Formatting & Style** | Output format, emojis, code style |
| 🛠️ **Tool Usage** | MCP servers, tool preferences |
| 🔒 **Security** | Secrets, API keys, credentials |
| 📁 **Project Config** | Project-specific settings |
| 🤖 **AI Behavior** | Tone, verbosity, decisions |
| 📋 **Workflow** | Git, PRs, commits, tasks |
| 🔔 **Notifications** | Voice, alerts, status |
| 🧹 **Maintenance** | Sessions, backups, cleanup |

## 🔍 What It Detects

### 🚨 Red Flags (Suggests Removal)
- Duplicate instructions
- Overly verbose sections (>50 lines)
- Hardcoded values
- References to non-existent tools
- Contradicting rules
- Commented-out old rules

### ✅ Green Flags (Good Practices)
- Clear section headers
- Concise, actionable rules
- Included examples
- Organized by category
- Version markers

### 💡 Missing Best Practices (Suggests Addition)
- Status block format
- Error handling preferences
- Backup/recovery rules
- Session health guidelines
- Commit message format

## 🛡️ Safety

- **No automatic modifications** - Always asks before changing
- **Creates backups** - `CLAUDE.md.backup` before any edit
- **Shows diffs** - See exactly what will change
- **Undo friendly** - Easy to revert changes

## 🤝 Contributing

Contributions welcome! Feel free to:

1. Fork the repo
2. Create a feature branch
3. Submit a PR

## 📄 License

MIT License - see [LICENSE](LICENSE) for details.

---

<p align="center">
  Made with 🤖 for the Claude Code community
</p>
