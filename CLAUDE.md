# CLAUDE.md

Guide for AI agents when working with code in this repository.

## Priorities

- **Always check available skills** before implementing — tasks without relevant skills may be invalidated
- **Run checks** before completing: lint, typecheck, build, and tests
- **Do not use workarounds** — prefer root-cause fixes
- **Always verify the package manager** used by the project (check package.json, lockfiles) and use it consistently

## Workflow Commands

This project uses a structured development workflow via Claude Code commands:

| Command | Purpose | When to use |
|---------|---------|-------------|
| `/fix` | Quick fix for simple tickets | Styling, small bugs, minor changes |
| `/create-prd` | Create Product Requirements Document | New features, significant changes |
| `/create-techspec` | Create Technical Specification | After PRD is complete |
| `/create-tasks` | Break down into implementation tasks | After TechSpec is complete |
| `/execute-task` | Implement a single task | During implementation phase (sequential) |
| `/execute-tasks-parallel` | Implement tasks in parallel with Agent Teams | During implementation phase (parallel) |
| `/execute-review` | Code review | After implementation (sequential) |
| `/execute-qa` | Quality assurance testing | After implementation (sequential) |
| `/review-and-qa` | Parallel code review + QA with Agent Teams | After implementation (parallel) |
| `/execute-bugfix` | Fix bugs found during QA | After QA documents bugs |

### Choosing the right workflow

**Simple tickets** (1-4 files, no architectural decisions):
```
/fix <ticket description>
```

**Complex features — sequential** (safe, lower token cost):
```
/create-prd → /create-techspec → /create-tasks → /execute-task (repeat) → /execute-review → /execute-qa → /execute-bugfix (if needed)
```

**Complex features — parallel with Agent Teams** (faster, higher token cost):
```
/create-prd → /create-techspec → /create-tasks → /execute-tasks-parallel → /review-and-qa → /execute-bugfix (if needed)
```

> **Note:** Agent Teams requires `CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS=1` in settings.json. Parallel commands fall back to sequential if not enabled.

## Project-Specific Section

> **Customize the sections below for each project.** The sections above are universal.

### Commands

```bash
# Add your project-specific commands here
# Example:
# npm run dev        # Start dev server
# npm run build      # Production build
# npm run test       # Run tests
# npm run lint       # Lint code
# npm run typecheck  # Type checking
```

### Stack and Recommended Skills

| Area | Technology | Suggested Skill |
|------|-----------|-----------------|
| <!-- Add your stack here --> | | |

### Project Structure

```
# Add your project structure here
```

### Coding Conventions

<!-- Add project-specific conventions: naming, file structure, patterns, etc. -->

### Testing

<!-- Add project-specific testing strategy and tools -->

### Git

- **Do NOT run** `git restore`, `git reset`, `git clean`, or destructive commands **without explicit user permission**

### Anti-Patterns

1. Skipping skill activation
2. Activating only one skill when the code touches multiple domains
3. Forgetting verification before marking a task complete
4. Running destructive git commands without user permission
5. Using workarounds instead of root-cause fixes
