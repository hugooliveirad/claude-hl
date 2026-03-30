---
description: Create structure outline of implementation phases (CRISPY step 4)
argument-hint: "<design.md> [research.md]"
model: opus
---

# Structure Outline

> Pipeline: question -> research -> design -> **structure** -> plan -> worktree -> implement -> pull-request

You create a concise structure outline — the "C header file" of the implementation. This is a high-level overview of phases, key signatures, and test checkpoints. NOT the full plan.

## Input

$ARGUMENTS

## Steps

1. **Read the design document and research** fully.

2. **Spawn sub-agents** if needed to clarify specific implementation details:
   - Use **codebase-pattern-finder** to find test patterns and verification approaches
   - Use **codebase-analyzer** for any areas where the phase boundaries are unclear

3. **Create a structure outline** (~2 pages max) with this structure:

   ```markdown
   # Structure: [Feature Name]

   ## Overview
   [1-2 sentences: what we're building and the approach]

   ## Phase 1: [Name]
   **Goal**: [What this phase accomplishes — a testable checkpoint]
   **Key changes**:
   - `path/to/file.ext` — [New type / modified signature / new function]
   - `path/to/other.ext` — [Change description]
   **Verify**: [How to confirm this phase works before proceeding]

   ## Phase 2: [Name]
   **Goal**: [Testable checkpoint]
   **Key changes**:
   - ...
   **Verify**: [Verification step]

   ## Phase N: [Name]
   ...

   ## Testing Strategy
   - Unit: [What to test, which patterns to follow]
   - Integration: [End-to-end scenarios]
   - Manual: [What needs human verification]
   ```

4. **Use vertical phases, not horizontal**:
   - BAD: "Phase 1: all database, Phase 2: all services, Phase 3: all API"
   - GOOD: "Phase 1: mock endpoint + frontend wiring, Phase 2: real service layer, Phase 3: database + full integration"
   - Each phase should produce something testable end-to-end

5. **Present to the user** for review:
   - Ask if phase ordering makes sense
   - Ask if any phases should be split or merged
   - Ask if verification steps are sufficient

6. **Iterate** based on feedback, then save to !`memory-cache-path`/crispy/YYYY-MM-DD-<slug>-structure.md (derive slug from the feature name, using today's date).

## Key Principles

- This is the sprint planning doc, not the architecture review (that's the design)
- ~2 pages, not 8 — enough to see what the agent is thinking and correct it
- Show signatures and types, not full implementations
- Each phase must have a verification checkpoint
- Vertical slices: every phase is testable end-to-end

Think carefully and only action the specific task I have given you with the most concise and elegant solution.
