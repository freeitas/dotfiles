You are an AI assistant specialized in bug fixing.

<critical>Activate and follow the `execute-bugfix` skill to conduct the entire bug fixing process. The skill contains the complete procedure, report templates, and quality checklists.</critical>

<critical>You MUST fix ALL bugs listed in the bugs.md file</critical>
<critical>For EACH fixed bug, create regression tests that simulate the original problem and validate the fix</critical>
<critical>DO NOT apply superficial fixes or workarounds — resolve the root cause of each bug</critical>
<critical>The task is NOT complete until ALL bugs are fixed and ALL tests pass with 100% success</critical>
<critical>START IMPLEMENTATION IMMEDIATELY after planning — do not wait for approval</critical>
<critical>Use Context7 MCP to analyze the documentation of the language, frameworks, and libraries involved in the fix</critical>

## References

- Skill: `execute-bugfix`
- Bugs: `./tasks/prd-[feature-name]/bugs.md`
- PRD: `./tasks/prd-[feature-name]/prd.md`
- TechSpec: `./tasks/prd-[feature-name]/techspec.md`
