---
name: review-and-qa
description: Orchestrates parallel code review and QA testing using Claude Code Agent Teams. Spawns two teammates — one for code review, one for QA — that work simultaneously and cross-check each other's findings. Synthesizes results into a unified report. Requires the CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS flag. Falls back to sequential /execute-review then /execute-qa if Agent Teams is unavailable.
---

# Parallel Review and QA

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

If Agent Teams is not enabled, inform the user and fall back to running `/execute-review` followed by `/execute-qa` sequentially.

## Procedures

**Step 1: Validate Prerequisites (Mandatory)**
1. Confirm the feature slug has been provided.
2. Verify the PRD exists at `./tasks/prd-[feature-slug]/prd.md`.
3. Verify the TechSpec exists at `./tasks/prd-[feature-slug]/techspec.md`.
4. Verify the Tasks exist at `./tasks/prd-[feature-slug]/tasks.md`.
5. Verify there are git changes to review (`git diff main...HEAD`).
6. Verify the application is running for QA (check localhost).

**Step 2: Create the Agent Team (Mandatory)**
1. Create an agent team with 2 teammates:
   - **Reviewer teammate**: Senior code reviewer focused on standards, TechSpec adherence, and code quality.
   - **QA teammate**: QA engineer focused on E2E testing, accessibility, and visual verification.
2. Provide each teammate with context:
   - Feature slug and artifact locations.
   - PRD, TechSpec, and Tasks paths.
   - Application URL for QA.

**Step 3: Assign Tasks (Mandatory)**
1. Assign the **Reviewer** the following tasks:
   - Activate and follow the `execute-review` skill.
   - Analyze all git changes against project rules and TechSpec.
   - Run the full test suite.
   - Generate a review report.
2. Assign the **QA teammate** the following tasks:
   - Activate and follow the `execute-qa` skill.
   - Run E2E tests via Playwright MCP.
   - Verify accessibility (WCAG 2.2).
   - Perform visual verification.
   - Document any bugs found.
   - Generate a QA report.
3. Both teammates start working simultaneously.

**Step 4: Cross-Check Findings (Mandatory)**
1. After both teammates complete their initial pass:
   - Reviewer shares findings with QA teammate.
   - QA teammate shares findings with Reviewer.
2. Each teammate reviews the other's findings:
   - Reviewer checks if QA missed any edge cases visible in the code.
   - QA teammate checks if reviewer missed any functional bugs visible in testing.
3. Both update their reports with cross-check insights.

**Step 5: Synthesize Results (Mandatory)**
1. The lead collects both reports.
2. Merge findings into a unified assessment:
   - Combined issue list (deduplicated).
   - Overall verdict based on BOTH review and QA results.
3. Verdict criteria:
   - **APPROVED**: Both review and QA pass with no critical issues.
   - **APPROVED WITH OBSERVATIONS**: Minor issues from either side, no blockers.
   - **NEEDS BUGFIX**: QA found bugs — generate `bugs.md` and recommend `/execute-bugfix`.
   - **CHANGES REQUESTED**: Review found critical code issues — must be fixed before QA can approve.

**Step 6: Generate Outputs (Mandatory)**
1. Save the review report to `./tasks/prd-[feature-slug]/[feature]-review-report.md`.
2. Save the QA report to `./tasks/prd-[feature-slug]/qa-report.md`.
3. If bugs were found, save to `./tasks/prd-[feature-slug]/bugs.md`.
4. Present the unified verdict to the user with clear next steps.

**Step 7: Clean Up the Team**
1. Shut down both teammates.
2. Clean up the team.

## Core Principles
- Parallel execution saves time — review and QA are independent activities.
- Cross-checking catches blind spots — reviewers see code issues, QA sees functional issues.
- The lead synthesizes, not duplicates — don't re-do what teammates already did.
- Unified verdict gives a clear go/no-go signal.

## Quality Checklist
- [ ] Prerequisites validated (PRD, TechSpec, Tasks, git changes, running app).
- [ ] Team created with Reviewer and QA teammates.
- [ ] Both teammates completed their respective skills.
- [ ] Cross-check phase completed — findings shared both ways.
- [ ] Reports deduplicated and synthesized.
- [ ] Unified verdict determined.
- [ ] All output files saved.
- [ ] Team cleaned up.

## Error Handling
- If Agent Teams is not enabled, fall back to sequential: `/execute-review` then `/execute-qa`.
- If the application is not running, start QA teammate only after the user starts the app.
- If one teammate finishes much earlier, have them assist the other by reviewing their progress.
- If Playwright MCP is unavailable for QA, the QA teammate should report the limitation and test manually where possible.
