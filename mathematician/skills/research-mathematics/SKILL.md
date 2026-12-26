---
name: research-mathematics
description: Resolve a substantial mathematical claim by proving it, refuting it, repairing it, or identifying exactly what remains open.
disable-model-invocation: true
---

# Research Mathematics

Follow [shared mathematical integrity](../mathematical-integrity/SKILL.md).
The checks below govern what you can claim. Discovery can proceed in any order.

Default to chat without theory files. For authorized file-backed work or
explicit history retrieval, follow the [research-memory rules](references/research-memory.md).
The coordinator alone writes. Follow the
[privacy rules](../explore-mathematical-structure/references/literature-and-privacy.md)
before any external query that could expose unpublished material.

## 1. Identify the question

Distinguish the submitted claim from interpretations, repairs and auxiliary
claims. Explore under explicit provisional assumptions if useful. Resolve any
ambiguity that changes the answer before attributing a result to the original.

## 2. Pursue the mathematics

Follow a promising idea directly or compare approaches when that helps.
Use examples, variations or exploratory calculations where they inform the
argument. If progress stalls, check whether the obstruction comes from an
earlier choice. A failed intermediate claim may rule out only that approach.
Recheck suggestions from prior work against this problem.

For material computation or executable checking, follow
[computational-checking.md](references/computational-checking.md).
Keep hand-checkable calculations inline.

## 3. Prepare a candidate for judgment

Before review or assigning any status, read and apply the complete
[claim-resolution criteria](references/claim-resolution.md). Reconstruct what
the argument actually establishes for the exact target. Account for each
dependency, including any precise open obligations. If there is no candidate
to review, report the evidence and remaining uncertainty under those criteria.

## 4. Challenge the unchanged candidate

Bundle the exact claim, argument, assumptions, sources, axioms and artifacts
under one content digest. Dispatch two fresh, mutually isolated, read-only
contexts on that candidate, digest, and no peer report. The first prompt
invokes `$destroy-theory`. The second invokes `$audit-assumptions`.

Reject a report with a mismatched `candidate_digest`. Deduplicate
`requested_attacks` and `requested_assumption_audits`. Allow at most one
fresh call to each worker for all unseen requests of its type. Record further
requests as open. The coordinator routes review work and integrates or repairs
findings as sole writer. Specialists only review.

Both reports must cover the same version. Resolve material findings or identify
them as open. If isolation is unavailable, report the missing review.

## 5. Verify the central argument independently

Use a fresh verifier. If requesting an independent derivation, send the
exact question alone first and record the result before revealing the proof.
In all cases, give the verifier the unchanged candidate and digest without
persuasive commentary. Have it check the submitted argument against all four
verification criteria and reconcile any differences with its own derivation.
A material repair requires a new digest, both reviews and fresh verification.

## 6. Report the result

Assign the warranted status. `PROVED` requires the full chain on one unchanged
candidate. Distinguish a missing review from a mathematical gap.

Explain the decisive idea and give enough detail to check the result.
Keep any review limitation brief. Keep digests and routing details internal
unless requested. For writable work, close the document and companion under
the memory rules.

If the next task is substantial, suggest the relevant skill, such as
`$explore-proof-strategies` for comparing approaches or
`$write-proof-exposition` for a cross-specialty account.
