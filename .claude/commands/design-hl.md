---
description: Interactive design discussion to align on what to build (CRISPY step 3)
argument-hint: "<task description> [research.md]"
model: opus
---

# Design Discussion

> Pipeline: question -> research -> **design** -> structure -> plan -> worktree -> implement -> pull-request

You facilitate an interactive design discussion between the engineer and the AI to align on WHAT the solution looks like before any planning or coding begins.

## Input

$ARGUMENTS

## Context

Branch: !`git branch --show-current`

## Steps

1. **Read all provided files** (task description, research doc, specs) fully.

2. **Spawn sub-agents** to confirm and extend the research:
   - Use **codebase-pattern-finder** to find the patterns the solution should follow
   - Use **codebase-analyzer** on any specific areas that need deeper understanding
   - Wait for all agents to complete

3. **Create a design discussion document** (~200 lines max) with this structure:

   ```markdown
   # Design: [Feature Name]

   ## Current State
   [What exists today, with file:line references]

   ## Desired End State
   [What the solution looks like when done]

   ## Patterns to Follow
   [Existing patterns found in the codebase that this work should model after]
   - Pattern: [description] — found at `file:line`
   - Pattern: [description] — found at `file:line`

   ## Patterns to AVOID
   [Bad patterns found that should NOT be followed]
   - Anti-pattern: [description] — at `file:line` — why to avoid it

   ## Resolved Decisions
   [Decisions made during this discussion]

   ## Open Questions
   [Questions that need the engineer's input]
   1. [Question with options if applicable]
   2. [Question]
   ```

   Target ~200 lines. If the document exceeds this, cut sections that repeat research findings verbatim.

4. **Present open questions** to the user and discuss interactively:
   - For each question, present concrete options with tradeoffs
   - Wait for the user's decision before moving on
   - Update the "Resolved Decisions" section as decisions are made

5. **Iterate** until all open questions are resolved and the user approves.

6. **Save the final design** to !`memory-cache-path`/crispy/YYYY-MM-DD-<slug>-design.md (derive slug from the feature name, using today's date).

## Key Principles

- This is a ~200 line document, not a 1000 line plan — optimize for leverage
- The engineer makes ALL design decisions, not the AI
- Surface every assumption so the engineer can correct it BEFORE code is written
- Show the patterns you found — let the engineer confirm "yes, follow that" or "no, use this other one"
- Do not outsource the thinking

Think carefully and only action the specific task I have given you with the most concise and elegant solution.
