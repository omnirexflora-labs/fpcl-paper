# PDF Review Triage

This note records the external PDF review and how we are treating each point.
The rule is not to accept every suggestion blindly. Suggestions are accepted
only when they improve rigor, reduce overclaiming, or improve readability
without changing the paper's actual evidence.

## Decisions

| Review point | Decision | Reason |
| --- | --- | --- |
| Remove distracting recipient-side/seller-side scope language | Accept with neutral wording | The paper should stay focused on the initiating agent's financial-control path. |
| Shorten and smooth the abstract | Accept with caution | The abstract should remain direct and human, but must preserve limitations. |
| Tighten broad storage/locking assumption | Accept | More precise assumptions are harder to attack. |
| Make theorem/evidence boundary explicit | Accept | Theorems, artifact mapping, and benchmark evidence are different things. |
| Rename paper-facing lifecycle labels | Accept | Internal abbreviations such as `settle_chk` should not appear in the paper figure. |
| Add RQ1-RQ7 before evaluation | Accept | Research questions make the evaluation easier to audit. |
| Clarify benchmark repetition/statistics in captions | Accept | Especially concurrency and retry figures. |
| Convert outcome-unknown figure to a table | Defer | Current checklist figure is acceptable; revisit after reviewing layout. |
| Add dedicated Authorization Binding subsection | Accept | HMAC-bound authorization is important enough to explain. |
| Move scope before problem statement | Defer | Current order still reads coherently; structure changes can wait. |
| Add more related work | Defer pending citation verification | Do not add unverified citations just to make the section look fuller. |
| Add GitHub release or Zenodo DOI | Defer | Good before final submission, but not needed for this revision pass. |
| Expand idempotency benchmark attempts beyond five | Defer | This changes the benchmark suite; keep current reproducible evidence stable for now. |
| Improve figure layout generally | Partially accept | Fix state labels and captions now; broader visual polish can be a later pass. |

## Current Revision Pass

This pass should only make low-risk manuscript and figure-label changes:

- neutralize external-side scope wording,
- tighten Assumption 2,
- add theorem artifact-evidence boundaries,
- add Evaluation Questions,
- add Authorization Binding subsection,
- clean lifecycle state labels,
- improve figure captions,
- recompile the PDF,
- have sub-agents review the result before treating it as final.
