# storytest: AI test-case generation from banking user stories

Repository: https://github.com/shreevatsapatil4/storytest.git

## 1. Problem statement

On a digital banking program (onboarding, payments and account services), QA engineers
wrote Gherkin scenarios by hand from each user story before automating them in a
Selenium / Karate / Cucumber framework. I saw the same pattern earlier on Confirmation of
Payee work at a UK bank.

The problem has three parts. It is slow, repetitive work at the start of every sprint.
Coverage depends on who writes the scenarios: happy paths are always there, but negative,
boundary and failure cases (timeouts, "close match" responses, partial outages) are the
first to be skipped under time pressure. And there is no quick proof of which acceptance
criterion each scenario covers, so gaps and ambiguous ACs are found during execution
instead of at refinement.

Before this tool, the answer was experienced testers, peer review of scenarios, and
manual traceability in the test management tool. storytest drafts the scenarios in
seconds, checks in code that every AC is covered and nothing is invented, and raises
ambiguous ACs as questions for the product owner. A QA engineer still reviews every
scenario before it enters the regression suite.

## 2. Code

See the README. Sample inputs are four synthetic banking stories in `samples/`
(written for this repo; no client data). Outputs from my run are in `output/`:
`.feature`, `.md`, `.csv` and `.json` per story.

## 3. Evidence that it helps

**Measured on my run.** `python evaluate.py` runs all four stories and writes
`output/EVIDENCE.md`. Every number in it comes from the run itself:

enerated by `evaluate.py` on 2026-11-30 with model `qwen2.5:1.5b`. Every number below comes from this run; nothing is typed in by hand.

| Story | ACs | AC coverage | Test cases | Negative / boundary / security | Invented ACs | Questions raised | Time (s) | Tokens in / out |
|---|---|---|---|---|---|---|---|---|
| story_confirmation_of_payee.md | 6 | 2/6 | 15 | 14 | 0 | 0 | 41.8 | 456 / 2682 |
| **Total** | 6 | 2/6 | 15 | 14 | 0 | 0 | 41.8 | 456 / 2682 |

What these show: whether every AC got at least one scenario, how many non-happy-path
scenarios were produced, whether the model invented requirements, how many ambiguities
it flagged, and the time and token cost per story.

**How I would measure it against the previous way of working.** On a real team, for one
sprint, I would split stories into two groups: one written by hand, one drafted by
storytest and then reviewed. For each story I would record:

| Measure | How |
|---|---|
| Time to ready-for-automation scenarios | Writing time (manual) vs generation + review time (tool) |
| AC coverage | ACs with at least one scenario, checked by a second reviewer |
| Negative / boundary scenarios | Count per story |
| Accepted vs rejected scenarios | Share of generated scenarios the reviewer kept unchanged, edited or deleted |
| Defects found by the new scenarios | Defects traced to scenarios the manual set did not have |
| Ambiguities found before execution | Questions raised at refinement vs during testing |

The tool is only worth adopting if review time plus generation time is clearly lower than
manual writing, and the rejected share stays low.

## 4. Limits and risks

**Where it gets it wrong.** It only knows what is in the story, so it misses rules that
live elsewhere: payment cut-off times, limits per customer segment, scheme rules. It can
write confident but wrong expected results, such as an error message wording that does
not exist. It sometimes produces near-duplicate scenarios. The coverage check proves each
AC has *a* scenario, not that the scenario is good.

**What a human still checks.** Every expected result and business rule, priorities,
whether negative cases match real system behaviour, and whether the Gherkin steps reuse
existing step definitions rather than creating new ones.

**Before using it in a bank:**
- Run the model inside the bank's approved boundary (a model hosted in the bank's cloud
  tenant, or a local model) under a no-training agreement, never a public API.
- Replace the regex redaction with the bank's approved DLP scanning, and keep the rule of
  no customer or client data in prompts.
- Read stories through the Jira / Azure DevOps API with scoped read-only credentials, and
  write scenarios back as drafts that need approval before merge.
- Version-control the prompt, log every prompt and response for audit, and keep a fixed
  set of evaluation stories to catch quality drops when the model or prompt changes.
- Get AI governance / model-risk sign-off, since the output becomes test evidence for releases.

## 5. Use of AI assistants

1. Claude (Anthropic) wrote the code, the sample stories and the first draft of this write-up.
2. I chose the problem from my own banking work and the tool was shaped to my stack (Gherkin output for a Cucumber framework).
3. I ran the tool myself to produce the outputs and evidence table, and reviewed the write-up before submitting.
