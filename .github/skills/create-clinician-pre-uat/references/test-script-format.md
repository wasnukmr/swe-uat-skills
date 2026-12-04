# Script formats

## Internal Test Script

Required information: case ID; source/story and criterion; workflow; test type; proposed owner/role; stage/build/environment; session ID; related customer task; prerequisites/data; numbered actions; approved expected result; priority/risk rationale; readiness/blocker; execution result; actual result/evidence; actual tester/date; official issue link; cycle/retest reference.

Readiness: Draft / Requirement clarification needed / Not Ready / Ready.
Execution: Not Started / Passed / Failed / Blocked / Not Applicable (with reason).
Keep readiness separate from execution: Ready does not mean Passed.

Inspect actual template headers before mapping. A historical CCHMC layout used Test ID, Round, Workstream/feature, Requirement/story ID, Scenario/test step, Criticality, Test type, Precondition/test data ref, Expected result, Tester, Planned date, Actual date, Status, Actual result/evidence, Issue ID, Retest of ID, Notes/next action. Do not assume a new workbook matches. Preserve matching fields. Use labeled notes for build/session/readiness/proposed owner when new columns would undermine the requested layout. Keep actual Tester blank initially and planned dates distinct from actual dates.

## Customer Test Script

Visible fields: task reference, title, before you start, what to do, what should happen, your result, optional comment. Put session/build, estimated total time, actual tester/date, and support contact in a small header. Keep internal mappings off the main customer view.

Result choices: Not Tried / Worked as Expected / Did Not Work as Expected / Could Not Complete / Not Sure.

Opening guidance:
“Please try this short task using the practice data provided. Choose the result that best matches your experience. If you get stuck, stop and tell us where; you do not need to troubleshoot. A short comment is enough.”

Session header: one business goal, intended role, total estimate including setup, verified test link and access instructions, stage/build/readiness, support contact. Mark missing details explicitly in drafts; do not distribute Draft—not ready as an actionable request.

Task card:

**[Reference]: [Familiar work task]**
**Before you start:** [Prepared practice record, role, starting screen.]
**Try this:**
1. [One action using a verified label.]
2. [Next action.]
3. [Observe the result.]
**What should happen:** [Observable source-supported business outcome.]
**Your result:** [Five choices above.]
**Optional comment:** What was confusing or different from what you expected?

Do not invent clinical rules or UI labels to fill a card. Keep affected tasks internal and in draft until resolved.

## Progression

Prototype feedback -> ready feature task -> integrated business workflow -> focused retest -> formal UAT.
Repeat as features become ready, not as five mandatory calendar rounds. Include integrated tasks so splitting tests does not conceal cross-feature problems.
