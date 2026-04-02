---
name: execute-tasks-parallel
description: Orchestrates parallel task implementation using Claude Code Agent Teams. Reads task files, analyzes dependencies, groups independent tasks, spawns teammates, and coordinates parallel execution. Requires the CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS flag to be enabled. Use when multiple independent tasks can be implemented simultaneously. Falls back to sequential /execute-task if Agent Teams is unavailable.
---

# Parallel Task Execution

## Prerequisites

Agent Teams must be enabled:
```json
// ~/.claude/settings.json
{
  "env": {
    "CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS": "1"
  }
}
```

If Agent Teams is not enabled, inform the user and fall back to sequential execution with `/execute-task`.

## Procedures

**Step 1: Read All Task Files (Mandatory)**
1. Read the tasks summary at `./tasks/prd-[feature-slug]/tasks.md`.
2. Read EVERY individual task file (`01_task.md`, `02_task.md`, etc.).
3. Read the PRD at `./tasks/prd-[feature-slug]/prd.md` for context.
4. Read the Tech Spec at `./tasks/prd-[feature-slug]/techspec.md` for technical requirements.
5. Do NOT skip any task file.

**Step 2: Analyze Dependencies (Mandatory)**
1. For each task, identify:
   - Which files it will create or modify.
   - Which other tasks it depends on (must be done first).
   - Which tasks depend on it (blocked until this completes).
2. Build a dependency graph.
3. Identify tasks that are fully independent (no shared files, no dependency chain).

**Step 3: Group Tasks into Parallel Batches (Mandatory)**
1. Group independent tasks into batches that can run simultaneously.
2. Rules for grouping:
   - Tasks in the same batch MUST NOT modify the same files.
   - Tasks in the same batch MUST NOT have dependencies on each other.
   - Respect dependency order: if task 3 depends on task 1, they cannot be in the same batch.
3. Present the batch plan to the user for approval:
   ```
   Batch 1 (parallel): Task 1 (backend models), Task 4 (frontend types)
   Batch 2 (parallel): Task 2 (backend API), Task 5 (frontend components)
   Batch 3 (sequential): Task 6 (integration tests — depends on 2 + 5)
   ```
4. Wait for user approval before proceeding.

**Step 4: Size the Team (Mandatory)**
1. Count the maximum number of parallel tasks in any single batch.
2. Team size = min(batch size, 5). Never spawn more than 5 teammates.
3. Recommend the model for teammates (default: inherit from lead).

**Step 5: Create the Agent Team (Mandatory)**
1. Ask Claude to create an agent team with the planned size.
2. Assign each teammate a clear role based on the tasks they'll handle:
   - Example: "Backend teammate — tasks 1, 2", "Frontend teammate — tasks 4, 5"
3. Require plan approval before any teammate starts implementing.
4. Each teammate should:
   - Read the PRD and TechSpec for context.
   - Load relevant technology skills (React, Hono, shadcn, etc.).
   - Follow the same implementation standards as `/execute-task`.

**Step 6: Execute Batches (Mandatory)**
1. For each batch:
   a. Assign tasks to teammates.
   b. Teammates plan their approach (plan approval required).
   c. Lead reviews and approves each plan.
   d. Teammates implement in parallel.
   e. Wait for ALL teammates in the batch to complete before starting the next batch.
2. After each task completes:
   - Teammate runs tests for that task.
   - Teammate marks the task as complete in `tasks.md`.
3. Between batches, verify no file conflicts occurred.

**Step 7: Final Validation (Mandatory)**
1. After all batches complete, run the full test suite.
2. Run typecheck across the entire project.
3. Run lint.
4. If any check fails, identify which task caused the failure and fix it.

**Step 8: Clean Up the Team**
1. Ask all teammates to shut down.
2. Clean up the team via the lead.
3. Report results: which tasks completed, total time, any issues encountered.

## Core Principles
- Independence is the key constraint — never let teammates edit the same files.
- Batch execution respects dependencies — sequential where needed, parallel where possible.
- Plan approval prevents wasted effort — catch bad approaches before implementation starts.
- The lead coordinates but does NOT implement — teammates do the work.

## Quality Checklist
- [ ] All task files read and dependencies mapped.
- [ ] Batch plan approved by user.
- [ ] Team created with appropriate size.
- [ ] Plan approval required for each teammate.
- [ ] All batches executed in dependency order.
- [ ] Each task has passing tests.
- [ ] Full test suite passes after all batches.
- [ ] Team cleaned up.

## Error Handling
- If Agent Teams is not enabled, fall back to sequential `/execute-task` for each task.
- If a teammate fails or crashes, spawn a replacement for the remaining tasks.
- If file conflicts are detected between batches, resolve them before proceeding.
- If a dependency is not met (predecessor task failed), skip dependent tasks and report to user.
- If the batch plan is rejected, revise based on user feedback and re-present.
