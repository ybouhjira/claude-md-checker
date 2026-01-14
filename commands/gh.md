---
description: Show local and GitHub status of all git repos in current folder
arguments:
  - name: mode
    description: "Output mode: 'simple' (text only), 'diagram' (opens UML Viewer), or 'both' (default: simple)"
    required: false
---

# Git Hub Status Scanner

Scan all git repositories in the current directory and show their sync status with GitHub.

## Mode Selection

Based on the `mode` argument (default: "simple"):
- **simple**: Text-based ASCII diagram in terminal
- **diagram**: Open visual diagram in UML Viewer app
- **both**: Show text output AND open UML Viewer

## Step 1: Scan Repositories

For each subdirectory that contains a `.git` folder, collect:
- Repository name
- Current branch
- Number of uncommitted changes (staged + unstaged)
- Commits ahead of remote
- Commits behind remote
- Remote URL (GitHub repo)

```bash
for dir in */; do
  if [ -d "$dir/.git" ]; then
    cd "$dir"
    BRANCH=$(git branch --show-current)
    CHANGES=$(git status --porcelain | wc -l | tr -d ' ')
    AHEAD=$(git rev-list --count @{u}..HEAD 2>/dev/null || echo "?")
    BEHIND=$(git rev-list --count HEAD..@{u} 2>/dev/null || echo "?")
    REMOTE=$(git remote get-url origin 2>/dev/null)
    # collect data...
    cd ..
  fi
done
```

## Step 2: Categorize Repos

Group repositories into:
1. **🔴 Critical** - 10+ uncommitted changes
2. **🟡 Warning** - 1-9 uncommitted changes
3. **🟢 Clean** - No changes, synced with remote
4. **⬆️ Ahead** - Has commits to push
5. **⬇️ Behind** - Has commits to pull

## Step 3: Generate Output

### Simple Mode (default)

Output a compact text-based summary:

```
╔══════════════════════════════════════════════════════════════╗
║  📁 [current_folder] ([count] repos)                         ║
╠══════════════════════════════════════════════════════════════╣
║  ✅ Clean: X  │  ⚠️ Dirty: X  │  ⬆️ Ahead: X  │  ⬇️ Behind: X ║
╚══════════════════════════════════════════════════════════════╝

⚠️ REPOS NEEDING ATTENTION:
┌──────────────────────┬────────┬────────┬───────┐
│ Repo                 │ Branch │ Changes│ ↑/↓   │
├──────────────────────┼────────┼────────┼───────┤
│ 🔴 repo-name         │ main   │ 23∆    │ 1↑    │
│ 🟡 another-repo      │ feat   │ 5∆     │ 0     │
└──────────────────────┴────────┴────────┴───────┘

┌─────────────────────────────────────────────────────────────┐
│                    📁 Folder (X repos)                      │
├─────────────────────────────────────────────────────────────┤
│   ⚠️ DIRTY (X)               ✅ CLEAN (X)                   │
│   ┌─────────────┐            ┌─────────────┐               │
│   │ repo1   X∆  │            │ repo-a      │               │
│   │ repo2   X∆  │───commit──▶│ repo-b      │───synced──▶ ☁️│
│   │ repo3   X∆  │            │ +X more     │     GitHub    │
│   └─────────────┘            └─────────────┘               │
└─────────────────────────────────────────────────────────────┘
```

### Diagram Mode

Create a Mermaid diagram file and open with UML Viewer:

```bash
# Create diagram at /tmp/gh-status-[timestamp].mmd
"/Applications/UML Viewer.app/Contents/MacOS/uml-viewer" /tmp/gh-status.mmd &
```

Diagram content:
```mermaid
graph LR
    subgraph "⚠️ Needs Attention"
        A[repo-name<br/>X∆]
    end

    subgraph "✅ Clean"
        B[repo-name]
    end

    A -->|push| GitHub
    B -->|synced| GitHub
```

## Output Format Rules

- Sort dirty repos by change count (highest first)
- Show max 10 dirty repos in detail, summarize rest
- For clean repos, just list names in a compact row
- Use emojis for quick visual scanning:
  - 🔴 = 10+ changes (critical)
  - 🟡 = 1-9 changes (warning)
  - 🟢 = clean
  - ⬆️ = ahead (needs push)
  - ⬇️ = behind (needs pull)
  - ☁️ = GitHub remote

## Quick Actions

After showing status, suggest actions:
```
💡 Quick actions:
  • cd repo-name && git add -A && git commit -m "msg"
  • cd repo-name && git push
```
