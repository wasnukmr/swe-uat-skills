# Repository setup

Use this repository as the starter layout. Adapt it through the team's normal review process. Reusable instructions are in .github/skills; project inputs are separate.

## Reusable instructions
.github/skills/create-clinician-pre-uat/SKILL.md
.github/skills/create-clinician-pre-uat/references/

Keep the references beside SKILL.md. Confirm the chosen agent host supports this skill location. These Markdown instructions do not deploy a customer-facing agent by themselves.

## Project materials
Replace PROJECT_NAME with the actual project name. Fill the input placeholders with approved content, preserving source links, IDs, dates and decision status. Put the actual test-script workbook in uat/templates/. No sample workbook is supplied.

## Team invocation
Use create-clinician-pre-uat. Read the materials in uat/projects/PROJECT_NAME/inputs/ and the approved test-script template in uat/templates/. Generate internal tests, short customer tasks, an agent session packet, and optional demo storyboards. Map each task to source requirements. Flag unresolved rules and missing readiness evidence. Keep technical testing with developers. Use exactly two worksheets if producing a workbook.

## Before sharing externally
Choose the agent delivery channel and approved result destination. Give customers only the necessary task context, practice data and test link. Do not expose internal discovery notes or assume customers need repository access. Confirm layout before implementing automated generation, distribution or writeback.
