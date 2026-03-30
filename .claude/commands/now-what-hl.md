---
description: Figure out where you are in the CRISPY workflow and what to do next
argument-hint: "[question about the workflow] # question > research > design > structure > plan > worktree > implement > pull-request"
---

# Now What?

> Pipeline: question > research > design > structure > plan > worktree > implement > pull-request

You help the user figure out where they are in the CRISPY workflow and what to do next. You also answer questions about the workflow.

## CRISPY Workflow Reference

| Step | Command | Input | Output | Purpose |
|------|---------|-------|--------|---------|
| 1 | `/question-hl` | Task description or ticket | `YYYY-MM-DD-<slug>-research-questions.md` | Decompose task into objective research questions (hides intent from research) |
| 2 | `/research-hl` | `*-research-questions.md` | `YYYY-MM-DD-<slug>-research.md` | Fact-only codebase exploration via sub-agents. No opinions. |
| 3 | `/design-hl` | Task + `*-research.md` | `YYYY-MM-DD-<slug>-design.md` | Interactive ~200-line design discussion. Human makes all decisions. |
| 4 | `/structure-hl` | `*-design.md` + `*-research.md` | `YYYY-MM-DD-<slug>-structure.md` | ~2-page outline: vertical phases, signatures, test checkpoints |
| 5 | `/plan-hl` | `*-structure.md` + `*-design.md` + `*-research.md` | `YYYY-MM-DD-<slug>-plan.md` | Tactical plan for the agent. Spot-check only — deep review already happened. |
| 6 | `/worktree-hl` | Branch name + `*-plan.md` | Git worktree | Isolated workspace for implementation |
| 7 | `/implement-hl` | `*-plan.md` | Code changes | Phase-by-phase execution with verification pauses |
| 8 | `/pull-request-hl` | CRISPY artifacts | Draft PR | PR with context from design/structure decisions |

## Steps

1. **If the user asked a question** about the workflow (`$ARGUMENTS`), answer it using the reference above and stop.

2. **Detect current state** by checking what artifacts exist in !`memory-cache-path`/crispy/:
   ```
   *-research-questions.md  → question step done
   *-research.md            → research step done
   *-design.md              → design step done
   *-structure.md           → structure step done
   *-plan.md                → plan step done
   ```
   Also check:
   - Git worktree status: `git worktree list`
   - Current branch vs main
   - Uncommitted changes: `git status --porcelain`
   - Open PRs on this branch: `gh pr status 2>/dev/null`

3. **Review conversation context** for any in-progress work or decisions that indicate where the user is.

4. **Report clearly**:
   ```
   You're at: [step name]
   Completed: [list of done steps with artifact paths]
   Next step: /[command] [suggested arguments]
   ```

5. **If artifacts are missing or out of order**, note it:
   - "You have a plan.md but no design.md — the design step was skipped. This is fine for simple tasks, but for complex work you may want to go back and run `/design-hl`."

Think carefully and only action the specific task I have given you with the most concise and elegant solution.
