---
name: sanity-check
description: Establish or reuse acceptance criteria and assess implementation and verification coverage within the assigned lead, implementation, or QA role.
---

# Sanity Check

Maintain traceability between requested behavior and evidence of delivery within your assigned scope. This workflow applies to leads, implementation agents, and QA; it does not change their ownership or authorize additional work.

## Establish the test basis

- Read the work item, relevant decisions, and any supplied acceptance checklist before implementation or verification.
- For delegated work, reuse the lead's criteria and identifiers. Map your assigned scope to them; report ambiguities, missing criteria, or proposed changes to the lead instead of independently redefining acceptance.
- For direct work without a supplied checklist, extract testable criteria, scope boundaries, and existing behavior to preserve from the user's request. Clarify unresolved decisions that materially affect expected behavior.

## Apply within your role

- Lead: establish the overall checklist, assign relevant criteria, and reconcile implementation, automated checks, and manual verification across applications. Do not mark a criterion satisfied solely because an assignment is complete.
- Implementation: map assigned criteria to code changes and relevant automated checks. Run checks within your responsibility, report their actual results, and identify criteria needing integration or manual QA. In direct application work, establish and reconcile the local checklist yourself without claiming unavailable cross-application evidence.
- QA: map supplied criteria to manual scenarios and record expected and observed behavior, evidence, and passed/failed/blocked status. Report unexercised criteria and missing prerequisites. Existing automated checks may support findings but do not replace manual observations.

## Reconcile evidence

- Before handoff or final reporting, give each relevant criterion an outcome supported by implementation references and verification evidence. Identify missing behavior, scope creep, and relevant side effects in adjacent flows.
- Keep implementation evidence, automated results, and manual observations distinct. Report checks as passed, failed, or unavailable; report manual scenarios as passed, failed, or blocked. Missing evidence is not a pass.
- Distinguish confirmed defects, plausible regressions, and verification gaps. State what evidence or action remains necessary and route it to the appropriate owner.
- Use the affected application's local architecture-validation skill for structural assessment. This checklist does not replace architecture review or the actual execution of tests and manual scenarios.

**Output.** An established or adopted acceptance checklist before work; at handoff or final review, each relevant criterion's outcome, supporting references/results, and remaining gaps. Specialists return scoped evidence; the lead reconciles the overall outcome.
