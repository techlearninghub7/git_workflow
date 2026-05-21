# Git Workflow Guide for Developers

## Overview

This document provides a standard Git workflow for developers to commit and push code changes into a repository.

---

## Prerequisites

Ensure the following are installed and configured:

- Git installed on local machine
- Access to remote repository (GitHub/GitLab/Bitbucket)
- Repository cloned locally
- Git credentials configured

Verify Git installation:

```bash
git --version
```

---

## Step 1: Navigate to Project Directory

```bash
cd path/to/project
```

Example:

```bash
cd C:\Users\Ashitesh\Projects\advisor-agent
```

---

## Step 2: Check Current Changes

```bash
git status
```

This command displays:

- Modified files
- Newly added files
- Deleted files
- Files ready for commit

---

## Step 3: Add Files to Staging Area

Add all files:

```bash
git add .
```

Add specific files:

```bash
git add app.py
```

Add multiple files:

```bash
git add app.py requirements.txt README.md
```

---

## Step 4: Commit Changes

Use meaningful commit messages.

```bash
git commit -m "Added advisor workflow implementation"
```

Recommended examples:

```bash
git commit -m "Fixed authentication issue"
git commit -m "Added FastAPI API endpoints"
git commit -m "Enhanced dashboard UI experience"
git commit -m "Refactored orchestration layer"
```

---

## Step 5: Push Changes to Remote Repository

For first push:

```bash
git push -u origin main
```

For future pushes:

```bash
git push
```

If repository uses master branch:

```bash
git push -u origin master
```

---

## Complete Developer Workflow

```bash
git status
git add .
git commit -m "Implemented new feature"
git push
```

---

## Branch Management

Create a new branch:

```bash
git checkout -b feature/new-feature
```

Switch branch:

```bash
git checkout main
```

Pull latest changes:

```bash
git pull origin main
```

Merge feature branch:

```bash
git checkout main
git merge feature/new-feature
```

---

## Useful Git Commands

Check commit history:

```bash
git log --oneline
```

Check current branch:

```bash
git branch
```

Undo last commit but keep changes:

```bash
git reset --soft HEAD~1
```

Remove staged files:

```bash
git reset
```

View remote repository:

```bash
git remote -v
```

---

## Best Practices

- Write meaningful commit messages
- Pull latest changes before pushing
- Use feature branches
- Keep commits small and focused
- Avoid committing secrets, passwords, and API keys
- Review code before pushing
- Follow naming conventions
- Maintain clean commit history

---

## Version

Document Version: 1.0
Last Updated: May 2026