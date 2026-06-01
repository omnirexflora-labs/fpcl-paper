# Second PDF Review Triage - 2026-05-29

This note records the second external review and the decision on each requested
change. The goal is to keep useful critique while avoiding blind acceptance.

## Accepted

- Fix the evaluation opening grammar. The current sentence contains an editing
  artifact and appears in an important section.
- Keep the research questions uninterrupted before the setup tables. This is a
  presentation issue that can confuse readers.
- Rewrite Invariant 2 so execution proceeds only after checks pass. Held,
  blocked, or escalated requests are not execution.
- Rewrite Theorem 1 to avoid conflating policy rejection with hold/escalation.
  The precise condition is lack of automatic approval.
- Clarify Appendix B so `ExternalOutcomeCheck` is nonterminal but not directly
  executable. This removes tension with the no-blind-replay theorem.
- Convert the outcome-unknown checklist figure to a compact table. The result is
  categorical and reads better as expected/observed evidence.
- Verify public artifact references, raw benchmark paths, package version, and
  figure-generation coverage before sending another PDF.

## Partial Accept

- Improve figure layout. The figures are conceptually useful, but the fix should
  prioritize readability and page flow without over-engineering the benchmark
  visuals at this stage.

## Deferred

- Add a larger related-work expansion on agent runtime/tool sandboxing. The
  current related work is acceptable for the next review pass; this remains a
  conference/journal strengthening item unless a concrete citation is selected.
- Create a release DOI for the benchmark package. A tagged release or DOI is a
  final submission packaging step; the current PDF review can cite the public
  repository while noting the need for a stable release identifier.
