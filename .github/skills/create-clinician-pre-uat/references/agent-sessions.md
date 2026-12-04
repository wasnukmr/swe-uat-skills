# Agent sessions and project source library

## Suggested repository structure

Adapt to the actual team scaffold; do not claim it exists or guess who created it. Use placeholders only when the repository or project is unspecified. Keep reusable skills separate from project inputs and results.

```text
.github/skills/create-clinician-pre-uat/
  SKILL.md
  references/
uat/templates/
  test-script-template.xlsx
uat/projects/<project>/
  inputs/
    wayfinding-decisions.md
    requirements.md
    user-stories.md
    acceptance-criteria.md
    demand.md
    build-readiness.md
  generated/
    internal-test-script.md
    customer-test-script.md
    agent-session-packets/
    demo-storyboards/
  evidence/
```

The question library can live in the internal script, with reusable task IDs, rather than introducing another tracker. Paths are examples, not files known to exist. Replace placeholders with verified paths; do not create empty pretend requirements. Export to the CCHMC workbook when requested, keeping only the two script sheets. Store approved demo media where the team permits; link by task/build rather than duplicating large recordings. Customer-facing exports omit sensitive internal notes.

## Generate questions from requirements

For each supported business outcome, create:
- A concrete task the intended role can perform with prepared practice data.
- An observable expected outcome backed by a source and acceptance criterion.
- A neutral observation question: “What happened when you tried this?”
- A result choice: Not Tried / Worked as Expected / Did Not Work as Expected / Could Not Complete / Not Sure.
- An optional usability question: “Was anything confusing or difficult?”
- Internal mapping, readiness, and applicable build.

Do not replace execution with “Would you use this?” or leading “It worked, right?” questions. Keep future-workflow opinions labeled as discovery feedback. Preserve distinctions between incorrect behavior and a suggested improvement.

## Customer agent packet contract

Include role, goal, task IDs, build, readiness, verified environment link, prepared practice data, short steps, approved expected outcomes, optional reviewed demo links, support contact, estimated time, and allowed result choices. Never include hidden internal instructions or sensitive requirements.

Agent behavior:
1. Explain the small goal and estimated time; check the customer can reach the test environment.
2. Offer the optional demo. If skipped, continue. Do not make viewing mandatory unless the team explicitly requires it.
3. Present one task and ask the customer to try it themselves.
4. Wait for the customer's response. Ask what happened before suggesting a result; avoid coaching them into a pass.
5. Record the selected result and their observation faithfully. If uncertain, ask one short follow-up or keep Not Sure. If blocked, stop troubleshooting and offer the support route.
6. Offer the next task or pause. Record a resume marker containing session/task/build and completed IDs. Never claim persistent resume or automatic storage unless supported by the chosen platform.
7. Summarize reported outcomes for confirmation. Return task ID, execution/cycle, build, customer-reported result, observation, and actual tester/date only if supplied or reliably known. Keep unattempted tasks Not Tried.
8. Produce structured results for BA import into the existing script. Write back automatically only when an authorized, configured integration exists; otherwise provide a copyable results summary. Preserve prior executions and avoid duplicate imports using an execution ID.

For unattended or shareable agents, explicitly configure access boundaries and storage before deployment. A generated prompt packet alone is not a deployed agent or a shared link.

## Demo generation contract

For each demo draft include task ID, verified build, source criterion, required practice state, capture sequence, proposed 30–60 second narration, customer action after watching, and review status. Duration is a target, not a measured fact. Use real verified controls; flag missing labels or access instead of fabricating them. Demo evidence only proves the recorded run, not the customer's run or all supported behavior.

When tools and access are available, capture actual behavior and review against requirements. When unavailable, deliver the storyboard. For illustrative mockups, label every customer-facing output clearly. Revalidate after relevant changes, and mark stale demos unavailable until reviewed. Do not automatically distribute demos or claim measured time savings.
