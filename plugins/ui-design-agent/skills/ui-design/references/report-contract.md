# Design report contract

Use this contract for specialist returns and lead synthesis. Adapt presentation length to the user's request; do not expose long internal design monologues.

## Specialist return

- Lens and execution: name, native worker or serial, upstream entrypoint read, additional references or queries used.
- Sources inspected: exact files/lines, Figma URLs/frame identifiers, supplied screenshot names, or runtime routes/captures. State whether each is current code, observed runtime, proposed design, or reference guidance.
- Findings: each includes priority (`P1` task blocked or materially misleading, `P2` meaningful usability/state gap, `P3` optional improvement), evidence, task impact, recommendation, confidence, and needed verification. Treat uncertain risks as risks, not observed failures.
- Source gaps and contradictions: missing frames, inaccessible runtime, unverified metrics, unclear requirements, or conflicting tokens. Identify what would resolve each material gap.

When browser inspection is relevant, include the route, viewport, task, state, observed result, and capture reference if available. Mark checks observed, not run, or blocked and explain gaps. Keep static evidence separate from observed interaction behavior.

For visual work use the [capability inventory](visual-refinement.md). Keep a compact record of capability, trigger, applied decision or evidence, and any relevant skip or blocker. Distinguish available, read, applied, and independently checked. In comparisons report separate visual and task verdicts, the preserved baseline strength, and any unresolved regression. Include the record for audits or benchmarks. Keep ordinary answers proportionate.

## Lead report

Lead with the recommended outcome and the user's most important design decision. Include:

1. **Scope and execution:** target surface/audience, discovery/design/critique mode and whether the caller authorized implementation (execution remains with Poteto), `native-swarm`, `batched-native-swarm`, or `serial`; which of the three lenses completed and any package/tool gap.
2. **Evidence:** compact source inventory and its limits. Reuse worker findings; identify unresolved contradictions and the basis for decisions. For material specialist disagreements, record competing recommendations, supporting evidence, the chosen direction and remaining uncertainty.
3. **Recommendation:** prioritized changes tied to user tasks. For discovery/design work, include the current versus desired journey where known, proposed workflow/IA, viable options and tradeoffs, and a testable validation plan. Mark research evidence, working hypotheses, and proposals distinctly. For comparison work, a table with information area, current evidence, proposed evidence, recommendation, and priority. Mark unknown or uninspected cells explicitly.
4. **Design/data contract:** only where useful, the needed fields, definitions, state distinctions, existing-system constraints, and proposed examples. Label suggested capabilities and synthetic values.
5. **Verification and artifacts:** what was actually checked, concrete artifact paths, proposed implementation handoff, and remaining validation. A heuristic review is not a full accessibility, performance, or runtime audit.
6. **Needs engineering investigation:** explicitly list uncertain capabilities, backend data availability, failure mechanisms, and the evidence required. Write `none identified` when applicable; do not let these gaps disappear during synthesis.
7. **Caller handoff:** next actionable step and unresolved decisions. For Temari, status is `advisory-ready` or `advisory-partial`; Temari determines acceptance and closeout.

For consequential recommendations, specify a representative user and task, the measure (such as completion, errors or time), the proposed decision criterion, and what evidence is still needed. Label targets as proposed and results as observed only when measured. For material disagreements, include the evidence for each option and the conditions for revisiting the decision.

Do not claim that a native swarm ran when only serial analysis occurred. Do not infer customer behavior or system capability from attractive mockups, source matches, or upstream guidelines. Keep private customer data, screenshots, proprietary source, and project-specific briefs out of the public agent repository; report through the authorized caller or its chosen private artifact location.
