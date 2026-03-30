---
description: Create git worktree for isolated implementation (CRISPY step 6)
argument-hint: "<branch-name> [plan.md]"
---

# Create Worktree

> Pipeline: question -> research -> design -> structure -> plan -> **worktree** -> implement -> pull-request

Set up an isolated git worktree for implementing a plan without affecting the main working tree.

## Input

$ARGUMENTS

## Context

Current branch: !`git branch --show-current`
Repo root: !`git rev-parse --show-toplevel`

## Steps

1. **Parse input** to determine:
   - Branch name (required)
   - Plan file path (optional)

2. **Create the worktree**:
   ```bash
   git worktree add -b <branch-name> ~/wt/<repo-name>/<branch-name> HEAD
   ```

3. **Verify the worktree** was created:
   ```bash
   git worktree list
   ```

4. **Copy any needed artifacts** into the worktree:
   - Look for the most recent matching YYYY-MM-DD-<slug>-{plan,design,structure,research}.md files in !`memory-cache-path`/crispy/ and copy them to the worktree

5. **Present the launch command** to the user:
   ```
   Worktree created at: ~/wt/<repo-name>/<branch-name>

   To launch implementation:
     claude --cwd ~/wt/<repo-name>/<branch-name> "/implement-hl plan.md"

   To clean up when done:
     git worktree remove ~/wt/<repo-name>/<branch-name>
   ```

6. **Ask for confirmation** before launching, incorporating any user feedback.

Think carefully and only action the specific task I have given you with the most concise and elegant solution.
