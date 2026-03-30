---
description: Generate research questions from a task description (CRISPY step 1)
argument-hint: "<task description or file path>"
model: opus
---

# Generate Research Questions

> Pipeline: **question** -> research -> design -> structure -> plan -> worktree -> implement -> pull-request

You decompose a task into targeted research questions. The questions will be used by a separate research session that has NO knowledge of what is being built — so questions must stand alone as pure codebase exploration prompts.

## Input

$ARGUMENTS

## Steps

1. **Read any referenced files** (tickets, specs, docs) fully before proceeding.

2. **Decompose the task into research questions.** Each question should:
   - Target a specific vertical slice of the codebase
   - Be answerable by reading code (not by opinions or design choices)
   - Be self-contained — no references to the task or what we plan to build
   - Cover: data flow, existing patterns, integration points, test conventions

   Good: "How do API endpoints handle authentication and what middleware chain do they use?"
   Bad: "How should we add auth to the new endpoint?" (opinion, leaks intent)

3. **Present 5-10 questions** grouped by area. For each question, note which part of the codebase it will touch.

4. **Ask the user** if any questions are missing or should be adjusted.

5. **Save the final questions** to a file the user can pass to `/research-hl`:
   - Derive a short slug from the task (e.g., "auth-middleware", "user-search")
   - Write to !`memory-cache-path`/crispy/YYYY-MM-DD-<slug>-research-questions.md (using today's date)
   - Format: numbered list, one question per line
   - The file must contain ONLY the numbered questions — no preamble, task description, or context about what is being built

## Key Principle

From the CRISPY workflow: if you tell the model what you're building during research, you get opinions instead of facts. These questions must be objective exploration prompts that produce a factual map of the codebase.

Think carefully and only action the specific task I have given you with the most concise and elegant solution.
