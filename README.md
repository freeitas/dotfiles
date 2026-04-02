# Claude Code Development Workflow

A portable, structured development workflow for Claude Code. Provides slash commands that guide AI agents through a complete software delivery pipeline — from requirements to QA.

## Quick Start

### Installation (one-time setup)

Copy everything to your global Claude Code config:

```bash
# Commands (slash commands)
cp -r commands/* ~/.claude/commands/

# Skills (detailed procedures)
cp -r skills/* ~/.claude/skills/

# Agents (subagent definitions)
mkdir -p ~/.claude/agents
cp -r agents/* ~/.claude/agents/

# Global CLAUDE.md (optional — customize per project)
cp CLAUDE.md ~/.claude/CLAUDE.md
```

After this, every project you open with Claude Code will have access to all commands.

### New machine setup

```bash
git clone <this-repo-url> ~/dotfiles-claude
cp -r ~/dotfiles-claude/commands/* ~/.claude/commands/
cp -r ~/dotfiles-claude/skills/* ~/.claude/skills/
mkdir -p ~/.claude/agents && cp -r ~/dotfiles-claude/agents/* ~/.claude/agents/
```

---

## Two-Tier Workflow

Not every ticket needs the full pipeline. Choose the right tier:

### Tier 1: Quick Fix (`/fix`)

For simple, well-defined tickets that touch 1-4 files and need no architectural decisions.

```
/fix adjust the header padding to 16px on mobile
/fix update button hover color to #3B82F6
/fix add aria-label to the search icon
/fix fix typo in the footer copyright text
```

**What happens:** Claude finds the relevant files, makes the minimal change, runs all project checks (lint, typecheck, tests), and summarizes the result. No artifacts, no task files.

**When to escalate:** If the fix grows beyond 4 files or needs architectural decisions, `/fix` will recommend switching to the full pipeline.

### Tier 2: Full Pipeline (Sequential)

For complex features, multi-component work, or anything requiring coordination.

```
/create-prd → /create-techspec → /create-tasks → /execute-task → /execute-review → /execute-qa → /execute-bugfix
```

Each phase produces an artifact that feeds the next. All artifacts are stored in `./tasks/prd-[feature-name]/`.

### Tier 3: Full Pipeline with Agent Teams (Parallel)

Same pipeline, but the implementation and review/QA phases run in parallel using Agent Teams. Faster execution, higher token cost.

```
/create-prd → /create-techspec → /create-tasks → /execute-tasks-parallel → /review-and-qa → /execute-bugfix
```

**Requirements:** Agent Teams must be enabled:
```json
// ~/.claude/settings.json
{
  "env": {
    "CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS": "1"
  }
}
```

**When to use Tier 3 over Tier 2:**
- 5+ independent tasks that can run in parallel
- Frontend and backend tasks with no shared files
- You want review and QA to cross-check each other's findings
- You're willing to spend ~3x tokens for speed

Both parallel commands fall back to their sequential equivalents if Agent Teams is not enabled.

---

## Commands Reference

### `/create-prd` — Product Requirements Document

**Purpose:** Define WHAT to build and WHY, without implementation details.

**Process:**
1. Claude asks clarification questions (mandatory — will not skip)
2. Creates a plan and presents it for alignment
3. Drafts the PRD using a standardized template
4. Saves to `./tasks/prd-[feature-name]/prd.md`

**Key rules:**
- No implementation details in the PRD
- Must ask clarification questions before generating
- Numbered functional requirements required

**Output:** `./tasks/prd-[feature-name]/prd.md`

---

### `/create-techspec` — Technical Specification

**Purpose:** Define HOW to build it — architecture, interfaces, data models, testing strategy.

**Prerequisites:** Completed PRD at `./tasks/prd-[feature-name]/prd.md`

**Process:**
1. Reads and analyzes the PRD completely
2. Deep-dives into the existing codebase (files, patterns, dependencies)
3. Researches technical questions via Context7 MCP and web search (minimum 3 searches)
4. Asks technical clarification questions
5. Maps compliance with project skills
6. Generates the Tech Spec using a standardized template

**Key rules:**
- Must explore the project before asking questions
- Must research before clarifying
- Focuses on HOW, not WHAT (PRD owns the what/why)

**Output:** `./tasks/prd-[feature-name]/techspec.md`

---

### `/create-tasks` — Task Breakdown

**Purpose:** Convert the PRD + Tech Spec into a sequenced list of implementable tasks.

**Prerequisites:** Completed PRD and Tech Spec

**Process:**
1. Analyzes both PRD and Tech Spec for requirements and technical decisions
2. Presents a high-level task list for your approval (mandatory gate)
3. After approval, generates individual task files with subtasks, tests, and success criteria

**Key rules:**
- Shows high-level list BEFORE generating files
- Each task is a functional, incremental deliverable
- Each task must have its own test suite
- Maximum 15 tasks (grouped as needed)
- Does NOT implement anything

**Output:**
- `./tasks/prd-[feature-name]/tasks.md` (summary with checkboxes)
- `./tasks/prd-[feature-name]/01_task.md`, `02_task.md`, etc.

---

### `/execute-task` — Task Implementation

**Purpose:** Implement a single task from the task list.

**Usage:** `/execute-task 1` (to implement task 1)

**Process:**
1. Reads the task file, PRD, and Tech Spec for full context
2. Loads relevant technology skills (React, backend framework, etc.)
3. Analyzes the task and creates an approach plan
4. Implements immediately after planning
5. Creates and runs all task tests
6. Marks the task as complete in `tasks.md`
7. Automatically spawns the **task-reviewer agent** for quality review

**Key rules:**
- Must read PRD + TechSpec before starting
- Starts implementation immediately after planning
- Must pass all tests before marking complete
- Always runs task-reviewer at the end

> **Note:** The task-reviewer is a **subagent** (defined in `agents/task-reviewer.md`), not a slash command. It runs automatically as a separate Claude session after each task, reviewing the implementation against code standards and generating a `[num]_task_review.md` artifact. See [Agents](#agents) below.

---

### `/execute-tasks-parallel` — Parallel Task Implementation (Agent Teams)

**Purpose:** Implement multiple tasks simultaneously using Agent Teams. The lead coordinates, teammates implement.

**Prerequisites:** Completed task files + Agent Teams enabled

**Process:**
1. Reads ALL task files and maps dependencies
2. Groups independent tasks into parallel batches (no shared files allowed)
3. Presents the batch plan for your approval
4. Creates an agent team (max 5 teammates)
5. Executes batches in dependency order — parallel within each batch
6. Each teammate requires plan approval before implementing
7. Runs full test suite after all batches complete
8. Cleans up the team

**Key rules:**
- Teammates must NOT edit the same files
- Plan approval required before each teammate starts
- Dependencies respected — sequential between batches, parallel within
- Falls back to sequential `/execute-task` if Agent Teams is not enabled

**Example batch plan:**
```
Batch 1 (parallel): Task 1 (backend models), Task 4 (frontend types)
Batch 2 (parallel): Task 2 (backend API), Task 5 (frontend components)
Batch 3 (sequential): Task 6 (integration tests — depends on 2 + 5)
```

---

### `/review-and-qa` — Parallel Review + QA (Agent Teams)

**Purpose:** Run code review and QA testing simultaneously with cross-checking between teammates.

**Prerequisites:** Completed implementation + Agent Teams enabled + application running

**Process:**
1. Validates prerequisites (PRD, TechSpec, Tasks, git changes, running app)
2. Spawns 2 teammates: **Reviewer** and **QA Engineer**
3. Both work simultaneously on their respective skills
4. After initial pass, teammates share findings and cross-check each other
5. Lead synthesizes a unified verdict
6. Generates both review and QA reports

**Key rules:**
- Cross-checking is mandatory — each teammate reviews the other's findings
- Unified verdict requires BOTH review and QA to pass
- Falls back to sequential `/execute-review` then `/execute-qa` if Agent Teams is not enabled

**Verdicts:**
- **APPROVED**: Both review and QA pass
- **APPROVED WITH OBSERVATIONS**: Minor non-blocking issues
- **NEEDS BUGFIX**: QA found functional bugs → generates `bugs.md`
- **CHANGES REQUESTED**: Review found critical code issues

**Output:** Review report + QA report + bugs.md (if any)

---

### `/execute-review` — Code Review

**Purpose:** Comprehensive code review against project standards, Tech Spec, and task requirements.

**Process:**
1. Reads Tech Spec, tasks, and project rules for context
2. Analyzes all git changes (diff, log, status)
3. Verifies rules conformance (naming, structure, patterns)
4. Checks Tech Spec adherence (architecture, interfaces, data models)
5. Verifies task completeness
6. Runs full test suite — **review is REJECTED if any test fails**
7. Assesses code quality (complexity, DRY, SOLID, security)
8. Generates a structured review report

**Verdicts:**
- **APPROVED** — all criteria met
- **APPROVED WITH OBSERVATIONS** — minor non-blocking issues
- **REJECTED** — test failures, rule violations, or security issues

**Output:** `./tasks/prd-[feature-name]/[feature]-review-report.md`

---

### `/execute-qa` — Quality Assurance

**Purpose:** Validate the feature against all PRD requirements through E2E testing, accessibility checks, and visual verification.

**Process:**
1. Extracts all functional requirements from the PRD
2. Prepares the test environment (app must be running on localhost)
3. Runs E2E tests via Playwright MCP for each requirement
4. Verifies accessibility (keyboard nav, labels, contrast, WCAG 2.2)
5. Performs visual verification with screenshots
6. Documents all bugs found with evidence
7. Generates a comprehensive QA report

**Key rules:**
- QA is NOT complete until ALL verifications pass
- All bugs documented with screenshots
- WCAG 2.2 compliance required

**Output:**
- `./tasks/prd-[feature-name]/qa-report.md`
- `./tasks/prd-[feature-name]/bugs.md` (if bugs found)

---

### `/execute-bugfix` — Bug Fixing

**Purpose:** Fix all bugs documented during QA, with regression tests for each fix.

**Prerequisites:** `./tasks/prd-[feature-name]/bugs.md` from QA phase

**Process:**
1. Reads all documented bugs, PRD, and Tech Spec for context
2. Plans fixes with root cause analysis for each bug
3. Implements fixes in severity order (High → Medium → Low)
4. Creates regression tests for each fix
5. Validates frontend fixes visually with Playwright
6. Runs full test suite — not complete until 100% pass
7. Updates bugs.md with fix status
8. Generates a bugfix report

**Key rules:**
- Fix root causes, not symptoms
- Every fix needs a regression test
- Starts immediately after planning
- 100% test pass rate required

**Output:** `./tasks/prd-[feature-name]/bugfix-report.md`

---

### `/fix` — Quick Fix

**Purpose:** Fast, focused fixes for simple tickets without the full pipeline.

**Process:**
1. Reads the ticket description
2. Checks scope — recommends full pipeline if too complex (5+ files, architectural changes)
3. Finds and reads relevant files
4. Implements the minimal change
5. Runs all project checks
6. Summarizes changes

**Key rules:**
- Minimal change, maximum correctness
- No scope creep — fix only what the ticket asks
- If scope grows beyond 4 files, escalate to `/create-prd`
- Must pass all checks before completing

---

## Agents

Agents are different from commands and skills. They are **subagent definitions** — separate Claude sessions that get spawned automatically by other commands.

### `task-reviewer` (automatic)

**Location:** `agents/task-reviewer.md`

**What it is:** A senior code reviewer agent that runs automatically after `/execute-task` completes. It spawns as a separate Claude session with its own context window.

**What it does:**
1. Identifies the completed task and its changed files via git
2. Reviews code against a strict standards checklist (naming, complexity, SOLID, security)
3. Classifies issues by severity: CRITICAL, MAJOR, MINOR, POSITIVE
4. Runs typecheck and tests
5. Generates a structured review artifact

**Verdicts:**
- **APPROVED** — no critical or major issues, production-ready
- **APPROVED WITH OBSERVATIONS** — minor or few non-blocking issues
- **CHANGES REQUESTED** — critical issues or multiple major issues

**Output:** `./tasks/prd-[feature-name]/[num]_task_review.md`

**How it differs from `/execute-review`:**

| | `task-reviewer` agent | `/execute-review` command |
|---|---|---|
| **Trigger** | Automatic (after each task) | Manual (you type it) |
| **Scope** | Single task's changes | Full branch diff (all tasks) |
| **Focus** | Code standards, naming, patterns | TechSpec adherence, architecture, completeness |
| **When** | During implementation | After all tasks are done |

Think of it as: **task-reviewer is the per-task gate, execute-review is the final sign-off.**

---

## Artifact Directory Structure

All pipeline artifacts are organized per feature:

```
./tasks/
└── prd-user-notifications/
    ├── prd.md                          # Product requirements
    ├── techspec.md                     # Technical specification
    ├── tasks.md                        # Task summary (checkboxes)
    ├── 01_task.md                      # Individual task files
    ├── 01_task_review.md               # Task review (auto-generated by task-reviewer agent)
    ├── 02_task.md
    ├── 02_task_review.md
    ├── 03_task.md
    ├── 03_task_review.md
    ├── user-notifications-review-report.md   # Code review report
    ├── qa-report.md                    # QA report
    ├── bugs.md                         # Bug documentation (if any)
    └── bugfix-report.md                # Bugfix report (if any)
```

---

## End-to-End Example: Building "User Notifications"

### 1. Create the PRD
```
> /create-prd
```
Claude asks: "What problem does this solve? Who are the primary users? What are the main flows?"
You describe the feature. Claude generates `./tasks/prd-user-notifications/prd.md`.

### 2. Create the Tech Spec
```
> /create-techspec
```
Claude reads the PRD, explores your codebase, researches frameworks, asks technical questions, then generates `./tasks/prd-user-notifications/techspec.md`.

### 3. Create Tasks
```
> /create-tasks
```
Claude shows you a high-level task list:
1. Backend: notification data model + API endpoints
2. Backend: notification service logic
3. Frontend: notification list component
4. Frontend: notification badge + real-time updates
5. E2E: integration tests

You approve. Claude generates `tasks.md` + individual task files.

### 4. Execute Tasks

**Option A — Sequential** (one at a time):
```
> /execute-task 1
> /execute-task 2
> /execute-task 3
...
```
Each task is implemented, tested, and reviewed by the task-reviewer agent.

**Option B — Parallel with Agent Teams** (all at once):
```
> /execute-tasks-parallel
```
Claude analyzes dependencies, groups independent tasks, presents a batch plan for approval, spawns teammates, and executes in parallel. Faster, but uses more tokens.

### 5. Review + QA

**Option A — Sequential** (review first, then QA):
```
> /execute-review
> /execute-qa
```
Claude reviews the full branch diff, then runs QA separately.

**Option B — Parallel with Agent Teams** (both at once):
```
> /review-and-qa
```
Claude spawns a Reviewer and QA teammate that work simultaneously and cross-check each other's findings. Generates unified verdict.

### 7. Bugfix (if needed)
```
> /execute-bugfix
```
Claude fixes each bug with regression tests, then loops back to validation.

---

## Tips for Adoption

1. **Don't skip phases.** The PRD → TechSpec → Tasks sequence is where the real value is. It forces thinking before coding.

2. **Start with `/fix` for confidence.** Use it on a few simple tickets to see how the skill system works before running the full pipeline.

3. **The human checkpoint matters.** Each phase asks for your input (clarification questions, task list approval). This is a feature, not friction.

4. **Customize CLAUDE.md per project.** The global CLAUDE.md provides the workflow. Each project's CLAUDE.md should add stack-specific commands, structure, and conventions.

5. **Artifacts are documentation.** The PRD, TechSpec, and task files aren't just for the AI — they're useful for team communication and onboarding.

---

## Architecture: Commands vs Skills vs Agents

```
You type: /execute-task 1
    ↓
Loads: commands/execute-task.md          (command — entry point)
    ↓
Activates: skills/execute-task/SKILL.md  (skill — detailed procedure)
    ↓
At the end, spawns: agents/task-reviewer.md  (agent — separate Claude session)
    ↓
Which activates: skills/task-review/SKILL.md (skill — review procedure)
```

| Concept | Location | What it is |
|---------|----------|------------|
| **Command** | `commands/` | Slash command entry point — lightweight, defines persona and constraints |
| **Skill** | `skills/` | Detailed procedure with steps, templates, checklists, and references |
| **Agent** | `agents/` | Subagent definition — spawns a separate Claude session with its own context |

---

## File Structure

```
dotfiles/
├── README.md                           # This file
├── CLAUDE.md                           # Global CLAUDE.md template
├── agents/                             # Subagent definitions
│   └── task-reviewer.md                # Auto-spawned after /execute-task
├── commands/                           # Slash command entry points
│   ├── create-prd.md
│   ├── create-techspec.md
│   ├── create-tasks.md
│   ├── execute-task.md
│   ├── execute-tasks-parallel.md       # Agent Teams: parallel task execution
│   ├── execute-review.md
│   ├── execute-qa.md
│   ├── review-and-qa.md                # Agent Teams: parallel review + QA
│   ├── execute-bugfix.md
│   └── fix.md
└── skills/                             # Detailed procedural skills
    ├── create-prd/
    │   ├── SKILL.md
    │   └── assets/prd-template.md
    ├── create-techspec/
    │   ├── SKILL.md
    │   └── assets/techspec-template.md
    ├── create-tasks/
    │   ├── SKILL.md
    │   ├── assets/tasks-template.md
    │   └── assets/task-template.md
    ├── execute-task/
    │   └── SKILL.md
    ├── execute-review/
    │   ├── SKILL.md
    │   ├── assets/review-report-template.md
    │   └── references/code-quality-checklist.md
    ├── execute-qa/
    │   ├── SKILL.md
    │   ├── assets/qa-report-template.md
    │   └── references/playwright-tools.md
    ├── execute-bugfix/
    │   ├── SKILL.md
    │   └── assets/bugfix-report-template.md
    ├── fix/
    │   └── SKILL.md
    ├── task-review/                    # Used by task-reviewer agent
    │   ├── SKILL.md
    │   ├── assets/review-artifact-template.md
    │   └── references/code-standards.md
    ├── execute-tasks-parallel/         # Agent Teams: parallel execution
    │   └── SKILL.md
    └── review-and-qa/                  # Agent Teams: parallel review + QA
        └── SKILL.md
```
