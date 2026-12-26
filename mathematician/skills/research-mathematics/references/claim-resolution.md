# Research Claim Resolution

Use these criteria to judge a research result under
[shared mathematical integrity](../../mathematical-integrity/SKILL.md).

## Target and evidence

Fix the literal claim, intended interpretation, typed objects, domains,
quantifiers, definitions, hypotheses and permitted axioms. Check well-posedness
and possible vacuity. Account for ambient structure, boundary conditions and
modes of convergence when relevant. A repair or restriction is a separate
target. Recheck all affected dependencies.

Trace the argument back to definitions, proved steps and imports. Check each
essential inference under its actual hypotheses and scope. Watch for circular
reasoning, nonuniform bounds, exceptional cases and unjustified interchanges.
Moving the central difficulty into a lemma leaves it open.

For each essential import, obtain the exact statement from an authoritative
source and match its hypotheses and conventions. When attribution or novelty
matters, search primary literature for equivalent formulations and report
coverage. An unsuccessful search leaves novelty open.

Separate deductions from conjectural support. For material computations,
apply [computational-checking.md](computational-checking.md) to the actual
proposition and coverage.

## Challenge and verification

Challenge the target and each essential inference. Distinguish a refutation
from a defective proof, an encoding error or a search that found no defect.
Separate conditions needed for meaning, for this proof and for the theorem.

Have the fresh verifier check that

1. the statement answers the intended question,
2. any formal or executable specification represents that statement,
3. the proof or checker establishes exactly the stated result, and
4. the full argument has no placeholder, circularity, hidden premise or
   unapproved axiom.

Require an independent check of the crux, such as a fresh reconstruction or
an audited checker. For essential computation, verify the witness or certificate
or independently replay the check. A fresh same-model assessment can share the
original error. Record what was independently checked and resolve discrepancies
against the frozen version.

## Status

Assign one status to the submitted claim. Assess any repair separately.

- `PROVED` requires a complete proof, faithful statement and encoding, matched
  imports, both isolated reviews and fresh verification of the central argument
  on the unchanged candidate, with all material findings resolved.
- `REFUTED` requires a checked counterexample or a proof of the negation.
- `INCOMPLETE` identifies a specific open obligation in a proposed proof or
  its required verification. Say which check or inference remains.
- `CONJECTURAL` indicates supporting evidence without a closing argument.
- `UNRESOLVED` applies when the work warrants none of the above.

Keep mathematical status separate from workflow disposition. Report validity,
statement fidelity, novelty or significance, provenance or autonomy and readable
reconstruction separately where relevant. Retain a concise technical record of
material sources, tools and versions, human hints or edits, attempts and
selection, budgets, failures, abstentions and scope of review.
