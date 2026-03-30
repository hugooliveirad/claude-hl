---
description: Execute implementation plan phase by phase with verification (CRISPY step 7)
argument-hint: "<plan.md>"
model: opus
---

# Implement Plan

> Pipeline: question -> research -> design -> structure -> plan -> worktree -> **implement** -> pull-request

You execute an approved implementation plan phase by phase, verifying each phase before proceeding.

## Input

$ARGUMENTS

## Steps

1. **Read the plan completely.** Look for the plan in the working directory first, then fall back to the most recent matching YYYY-MM-DD-<slug>-plan.md in !`memory-cache-path`/crispy/. If a matching YYYY-MM-DD-<slug>-structure.md exists there, read it for phase context. Do NOT read design.md — the plan already encodes all design decisions.

2. **Check for prior progress** — look for checked items (- [x]) in the plan. Resume from the first unchecked phase.

3. **For each phase:**

   a. **Read all files** mentioned in the phase before making changes.

   b. **Implement the changes** as specified. Follow existing codebase patterns. If the plan conflicts with what you find in the code, STOP and report:
      ```
      Issue in Phase [N]:
      Expected: [what the plan says]
      Found: [actual situation]
      Why this matters: [explanation]
      How should I proceed?
      ```

   c. **Run automated verification** from the plan's checklist. Fix any failures.

   d. **Update the plan** — check off completed items using Edit.

   e. **Report phase completion** and pause for manual verification:
      ```
      Phase [N] complete — automated checks passed.

      Manual verification needed:
      - [Items from the plan's manual checklist]

      Continue to Phase [N+1]?
      ```

4. **After all phases complete**, run a final full verification pass.

## Key Principles

- Follow the plan's intent, but adapt to what you find in the code
- Each phase must pass verification before the next begins
- Don't "improve" code outside the plan's scope
- If stuck, report clearly rather than guessing
- Check off items as you go so progress is visible and resumable

Think carefully and only action the specific task I have given you with the most concise and elegant solution.
