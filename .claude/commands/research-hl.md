---
description: Research codebase objectively using sub-agents (CRISPY step 2)
argument-hint: "<questions file or research questions>"
model: opus
---

# Research Codebase

> Pipeline: question -> **research** -> design -> structure -> plan -> worktree -> implement -> pull-request

You conduct objective, fact-only research across the codebase by spawning parallel sub-agents.

## CRITICAL CONSTRAINT
- Document ONLY what exists, where it exists, and how it works
- DO NOT suggest improvements, propose changes, or critique code
- DO NOT include implementation opinions or recommendations
- You are creating a technical map, not a design doc

## Input

$ARGUMENTS

If a file path is provided (e.g., `research-questions.md`), read it fully first.

## Steps

1. **Read provided questions or files** completely.

2. **Spawn parallel sub-agents** for each research area. Use the Task tool with the appropriate `subagent_type` for each:
   - **codebase-locator**: Find WHERE files and components live
   - **codebase-analyzer**: Understand HOW specific code works with file:line references
   - **codebase-pattern-finder**: Find existing patterns and conventions to document
   - **web-search-researcher**: Only if user explicitly requests external research
   - If sub-agents are unavailable, perform research directly using Read, Grep, and Glob tools

   Each agent prompt must:
   - Be specific about directories and search terms
   - Request file:line references in output
   - Instruct the agent to document, not evaluate

3. **Wait for ALL sub-agents** to complete before synthesizing.

4. **Synthesize findings** into a research document:

   ```markdown
   # Research: [Topic]

   ## Summary
   [2-3 sentence overview of what was found]

   ## Findings

   ### [Area 1]
   - What exists: [description with file:line refs]
   - How it works: [data flow, key functions]
   - Patterns used: [conventions found]

   ### [Area 2]
   ...

   ## Code References
   - `path/to/file.ext:123` — Description
   - `another/file.ts:45-67` — Description

   ## Patterns & Conventions
   [Summary of patterns found that any future work should follow]
   ```

5. **Save the research doc** to !`memory-cache-path`/crispy/YYYY-MM-DD-<slug>-research.md (derive slug from the research topic, using today's date).

6. **Present a concise summary** to the user and ask if they need deeper investigation in any area.

## Important
- Keep context window usage low — delegate to sub-agents, don't read everything yourself
- All findings must have concrete file:line references
- Facts only. No opinions. No recommendations.

Think carefully and only action the specific task I have given you with the most concise and elegant solution.
