---
name: destroy-theory
description: Challenge a mathematical claim, proof or encoding for counterexamples, gaps or validity limits, including fresh review for another skill.
---

# Destroy Theory

Test the claim, proof or encoding the user supplied. Follow
[shared mathematical integrity](../mathematical-integrity/SKILL.md).
Report only defects you can substantiate.

## Identify what would fail

Separate the literal claim from the intended meaning and any repair. Check
that the objects are defined. For each claim under attack, derive its exact
negation with the quantifiers and domains intact. For example, a unique
existence claim can fail through nonexistence or through distinct solutions.

Choose an attack suited to the claim or a vulnerable inference. A useful
test puts the suspected failure mechanism under pressure. A simpler witness
is valuable when it clarifies the result. Minimality needs its own proof.

For material computational searches, follow
[computational-checking.md](../research-mathematics/references/computational-checking.md)
in `falsify` mode. Record the encoded proposition, candidate family, budget
and stopping point. Verify any witness directly and exactly.

## Inspect the argument

Trace each essential inference in scope, including imported assumptions and
any hidden shift of domain, quantifier or uniformity. Identify the first
unsupported step and what it would require. A difficult or opaque step alone
is insufficient evidence of error.

Check a formal or executable encoding separately. Does it express the intended
claim, and does the checker establish what the argument needs?

## Report the finding

Distinguish outcomes, including cases where more than one applies.

- **The theorem is false.** Use `REFUTED` only with a proof of the negation
  or a counterexample verifying every hypothesis and the failed conclusion.
- **The proof fails.** Identify the invalid inference or missing obligation.
- **The encoding fails.** Exhibit the mismatch or unsupported conclusion.
- **No defect found in the tested scope.** Summarize the strongest tests and
  material gaps in coverage.

A failed proof or encoding alone leaves the theorem open. If the claim
survives the attacks, report `NOT FALSIFIED IN SCOPE` and what remains
untested. Give any proposed correction its own statement and proof obligations.

## Review and files

Default to chat. Nested review is read-only on the supplied candidate.
Append `candidate_digest` and `requested_assumption_audits`, even when empty,
outside the mathematics. Return requests to the coordinator without launching
another review. Standalone work may recommend `$audit-assumptions` for a
systematic weakening or `$research-mathematics` to investigate a repair.

For authorized writable work, follow the
[research-memory rules](../research-mathematics/references/research-memory.md)
as sole writer. Place checked counterexamples and validity limits beside the
claims they clarify.
