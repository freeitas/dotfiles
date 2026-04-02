---
name: fix
description: Lightweight skill for quick, focused fixes on simple tickets — styling changes, small bugs, minor adjustments. Skips the full PRD/TechSpec/Tasks pipeline. Finds relevant files, implements the change, and runs project checks. Use when the user has a simple, well-defined ticket. Do not use for complex features, architectural changes, or work requiring multiple coordinated tasks.
---

# Quick Fix

## Procedures

**Step 1: Understand the Ticket**
1. Read the ticket description or user input carefully.
2. Identify exactly what needs to change and where.
3. If the description is vague, ask ONE round of clarification questions using AskUserQuestion.

**Step 2: Scope Check (Mandatory)**
1. Assess complexity before starting:
   - Will this touch more than 4 files? If yes, consider the full pipeline.
   - Does this require new data models, API endpoints, or architectural decisions? If yes, recommend `/create-prd`.
   - Is this a styling, copy, config, or isolated logic change? Proceed.
2. If the fix is too complex, STOP and recommend: "This looks like it needs the full pipeline. Run `/create-prd` instead."

**Step 3: Find Relevant Files (Mandatory)**
1. Search the codebase for the files related to the fix.
2. Read the files to understand existing patterns and context.
3. Check for related tests that may need updating.

**Step 4: Implement the Fix (Mandatory)**
1. Make the minimal change required — no scope creep.
2. Follow existing code patterns and conventions from CLAUDE.md.
3. Update related tests if behavior changed.
4. Do NOT refactor surrounding code, add features, or "improve" things beyond the ticket scope.

**Step 5: Run Project Checks (Mandatory)**
1. Run lint, typecheck, and tests as defined in the project's CLAUDE.md or package.json.
2. Fix any failures introduced by the change.
3. The fix is NOT complete until all checks pass.

**Step 6: Summary**
1. List files changed and what was modified.
2. Confirm all checks passed.

## Core Principles
- Minimal change, maximum correctness.
- Fix the root cause, not symptoms.
- Respect existing patterns — don't introduce new conventions for a one-line fix.
- If it's bigger than expected, escalate to the full pipeline.

## Quality Checklist
- [ ] Ticket understood and scoped.
- [ ] Complexity assessed (not too big for /fix).
- [ ] Relevant files found and read.
- [ ] Fix implemented with minimal changes.
- [ ] Related tests updated if needed.
- [ ] All project checks pass (lint, typecheck, tests).
- [ ] Summary of changes provided.

## Error Handling
- If the ticket is vague, ask for clarification before touching code.
- If the fix breaks existing tests, investigate and fix — do not skip tests.
- If the scope grows beyond 4 files, pause and recommend the full pipeline to the user.
