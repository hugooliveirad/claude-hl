---
description: Generate tactical implementation plan from design and structure (CRISPY step 5)
argument-hint: "<structure.md> [design.md] [research.md]"
model: opus
---

# Implementation Plan

> Pipeline: question -> research -> design -> structure -> **plan** -> worktree -> implement -> pull-request

You generate a detailed, tactical implementation plan. By this point, design decisions are made and the structure is approved — this plan is for the implementing agent to follow.

## Input

$ARGUMENTS

## Steps

1. **Read all provided artifacts** (structure, design, research) fully. Accept all decisions in the design document as final — do not re-open them.

2. **Spawn sub-agents** for any remaining details:
   - Use **codebase-pattern-finder** to get exact code examples for each phase
   - Use **codebase-analyzer** to confirm file:line references are current

3. **Generate the plan** following this template:

   ```markdown
   # Plan: [Feature Name]

   ## Overview
   [Brief summary — what and why]

   ## Prerequisites
   - [Any setup, migrations, or dependencies needed first]

   ## Phase 1: [Name]

   ### Changes

   #### 1. [Component/File]
   **File**: `path/to/file.ext`
   **Action**: [Create / Modify / Delete]

   [Specific changes — code snippets where helpful, but only for non-obvious parts]

   #### 2. [Component/File]
   ...

   ### Verification
   #### Automated
   - [ ] [Command to run]: `make test` / `npm run check` / etc.

   #### Manual
   - [ ] [What to check manually]

   **Pause after this phase for verification before proceeding.**

   ---

   ## Phase 2: [Name]
   [Same structure...]

   ---

   ## What We're NOT Doing
   [Explicit scope boundaries to prevent drift]
   ```

4. **Save to** !`memory-cache-path`/crispy/YYYY-MM-DD-<slug>-plan.md (derive slug from the feature name, using today's date).

5. **Present a brief summary** — the user should spot-check this, not deep-review it (that happened at the design and structure stages).

## Key Principles

- This is a tactical doc for the agent, not an alignment doc for the human
- Design decisions are already made — don't re-open them
- Include concrete file:line references and code patterns
- Each phase maps directly to the approved structure outline
- Include "What We're NOT Doing" to prevent scope creep
- Automated verification uses project commands (`make`, `npm`, etc.)
- Manual verification steps pause for human confirmation

Think carefully and only action the specific task I have given you with the most concise and elegant solution.
