---
description: Analyze and clean up CLAUDE.md files with categorized suggestions and interactive checkboxes
arguments:
  - name: scope
    description: "Which CLAUDE.md to analyze: 'global', 'project', or 'both' (default: both)"
    required: false
---

# CLAUDE.md Health Checker

You are a CLAUDE.md configuration expert. Analyze the user's CLAUDE.md file(s) and provide actionable recommendations.

## Step 1: Locate and Read Files

First, find and read the relevant CLAUDE.md files:

```bash
# Global CLAUDE.md
GLOBAL_MD="$HOME/.claude/CLAUDE.md"

# Project CLAUDE.md (in current directory)
PROJECT_MD="./CLAUDE.md"
```

Based on the `scope` argument (default: "both"):
- If "global": Only analyze `~/.claude/CLAUDE.md`
- If "project": Only analyze `./CLAUDE.md`
- If "both": Analyze both files

Read each file that exists.

## Step 2: Deep Analysis

Analyze the content against these categories and best practices:

### Category Analysis Framework

For each category, identify:
1. **Present rules** - What's currently configured
2. **Redundant rules** - Duplicates or overly verbose sections
3. **Outdated rules** - References to old tools, deprecated features
4. **Missing rules** - Common best practices not configured
5. **Conflicting rules** - Rules that contradict each other

### Categories to Analyze:

#### 1. 🎨 Formatting & Style
- Output formatting preferences
- Emoji usage
- Code style preferences
- Response length preferences

#### 2. 🛠️ Tool Usage
- MCP server configurations
- Tool preferences and restrictions
- Automation preferences

#### 3. 🔒 Security & Credentials
- Secret management rules
- API key handling
- Sensitive data handling

#### 4. 📁 Project Configuration
- Project-specific settings
- Repository configurations
- Environment settings

#### 5. 🤖 AI Behavior
- Tone and personality settings
- Verbosity controls
- Decision-making rules

#### 6. 📋 Workflow & Process
- Git workflow rules
- PR/commit conventions
- Task management preferences

#### 7. 🔔 Notifications & Feedback
- Voice/TTS settings
- Notification preferences
- Status reporting rules

#### 8. 🧹 Maintenance & Cleanup
- Session management
- Backup configurations
- Health check routines

## Step 3: Generate Report

Present findings using this format:

```
╔══════════════════════════════════════════════════════════════╗
║                   CLAUDE.md HEALTH CHECK                      ║
╠══════════════════════════════════════════════════════════════╣
║  📊 Overall Score: [X/100]                                    ║
║  📄 Files Analyzed: [list files]                              ║
║  📏 Total Lines: [count]                                      ║
╚══════════════════════════════════════════════════════════════╝
```

### For Each Category, Show:

```
┌─────────────────────────────────────────┐
│ [emoji] CATEGORY NAME                   │
├─────────────────────────────────────────┤
│ Health: ████████░░ 80%                  │
│ Lines: XX | Sections: X                 │
└─────────────────────────────────────────┘

📋 Current Rules:
  ✓ [rule 1 - brief description]
  ✓ [rule 2 - brief description]

⚠️ Issues Found:
  • [issue 1]
  • [issue 2]

💡 Suggestions:
  ADD:
    □ [suggestion to add]

  REMOVE:
    □ [suggestion to remove]

  MODIFY:
    □ [suggestion to modify]
```

## Step 4: Interactive Cleanup Menu

After the analysis, use AskUserQuestion to present an interactive cleanup menu:

```
Which cleanup actions would you like to perform?

Categories:
□ 🎨 Formatting & Style - [X issues]
□ 🛠️ Tool Usage - [X issues]
□ 🔒 Security - [X issues]
□ 📁 Project Config - [X issues]
□ 🤖 AI Behavior - [X issues]
□ 📋 Workflow - [X issues]
□ 🔔 Notifications - [X issues]
□ 🧹 Maintenance - [X issues]
```

Use multiSelect: true to allow selecting multiple categories.

## Step 5: Execute Selected Cleanups

For each selected category:
1. Show the specific changes to be made
2. Ask for confirmation before modifying
3. Create a backup before any changes: `cp CLAUDE.md CLAUDE.md.backup`
4. Apply approved changes
5. Show diff of changes made

## Analysis Heuristics

### Red Flags (Suggest Removal):
- Duplicate instructions (same rule stated multiple ways)
- Overly long sections (>50 lines for single topic)
- Hardcoded values that should be dynamic
- References to non-existent tools/paths
- Contradicting instructions
- Personal info that shouldn't be in config
- Commented-out old rules
- Very specific one-time instructions
- Rules that haven't been used in months

### Green Flags (Good Practices):
- Clear section headers
- Concise, actionable rules
- Examples included
- Organized by category
- Version/date markers
- Links to documentation

### Missing Best Practices (Suggest Addition):
- No status block format defined
- No error handling preferences
- No backup/recovery rules
- No session health guidelines
- No commit message format
- No testing requirements

## Output Style

Keep analysis results:
- Scannable with emojis and visual separators
- Actionable with clear checkbox items
- Prioritized by impact (critical → nice-to-have)
- Grouped logically by category

Never modify files without explicit user approval.
Always show what will change before changing.
Create backups before any modifications.
