# Trace worksheet: inbound document triage

Follow one behavior from intent to evidence. Keep the headings and the labels in the first column: Mona reads them
to check your work.

## Trace 1

| Link | What you found |
| --- | --- |
| Intent | Brief prompt: "Classify each document with a confidence score; auto-route confident ones, send the rest to people." |
| Requirement | 003-FR-004: auto-route only non-Other documents at or above their type's threshold; the rest go to human review with a reason |
| Scenario | 003-US1-AS1: claim forms at 0.96 and 0.72 against a 0.90 threshold |
| Feature | features/document-triage.feature, "Confidence determines who routes a claim form" (0.96, 0.90 and 0.72) |
| Code | src/document-triage.js, triageDocument: confidence < threshold sends the document to human-review |
| Evidence | npm run test:bdd -- --tags @003-US1-AS1: 3 scenarios (3 passed) |
| Not proven by the evidence | That a document sent to human review carries a reason, and that Operations can change a type's threshold (003-FR-005) |


## Trace 2

| Link | What you found |
| --- | --- |
| Intent | The brief asks to "Time prior-authorization requests and appeals; flag expedited ones; alert at half the window." |
| Requirement | The spec places 003-US4-AS3 under 003-FR-016, about half-window and after-hours alerts. The feature tags the scenario @003-FR-014, about starting the clock at receipt; this reference mismatch remains unresolved. |
| Scenario | 003-US4-AS3: an expedited appeal arrives at 11:40 p.m. on Saturday; when classified, its clock starts then and the on-call queue is notified. |
| Feature | features/document-triage.feature, "An expedited weekend appeal keeps its original clock", tagged @003-US4-AS3 @003-FR-014; its Then step checks the deadline clock start. The step definition also asserts expedited priority. |
| Code | src/document-triage.js, triageDocument returns clockStartsAt from receivedAt and expedited priority for timed documents; it does not notify an on-call queue. |
| Evidence | `npm run test:bdd -- --tags @003-US4-AS3` → `1 scenario (1 passed)`; `3 steps (3 passed)`. |
| Not proven by the evidence | That the on-call queue is notified, as promised by the spec's THEN line. |

## Gaps

- **Scenario with no automated evidence:** 003-US5-AS1: yesterday's intake report shows the specified measures by type without member identifiers.
- **Why it matters:** Without a daily, privacy-safe view, Operations cannot monitor routing, misroutes, deadline risk or page reconciliation.
- **Unconfirmed capability:** Generating the prior-day report with all specified measures while excluding member identifiers.
- **Who could confirm it:** The Operations/intake supervisor can confirm the measures and workflow; the Privacy Office can confirm the identifier exclusion.
