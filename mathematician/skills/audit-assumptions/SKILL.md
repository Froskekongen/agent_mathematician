---
name: audit-assumptions
description: Audit mathematical hypotheses for well-posedness, proof use, necessity or weakening, including fresh review for another skill.
---

# Audit Assumptions

Follow [shared mathematical integrity](../mathematical-integrity/SKILL.md).
Keep three questions distinct. Does a hypothesis make the statement
meaningful? Does the present proof use it? Is it necessary for the theorem?

## Trace the dependencies

Fix the claim and the scope of the audit. For a focused question, follow
the relevant dependencies. For a full audit or nested review, cover every
explicit and hidden assumption and every essential proof use, including
definitions, ambient conventions and imported results.

Separate compound hypotheses. Identify the objects or inferences that rely
on each part and any interactions with other hypotheses. An assumption
unused by an argument may still be needed to state the theorem.

## Test what changes

For a necessity or weakening question, remove or relax the hypothesis while
holding the others fixed. State the exact variant and check whether it still
makes sense. Test joint changes if separate deletions obscure a dependence.
For a full audit, consider removal or weakening of each hypothesis.
A nested proof review checks claims about necessity or weakening made by
the candidate. It need not optimize the theorem.

Match each conclusion to its evidence.

- **Well-posedness** requires identifying what becomes undefined.
- **Proof use** requires pointing to the exact dependency. A failed step
  leaves open the possibility of a different argument.
- **Necessity** requires a checked example satisfying the remaining
  hypotheses and violating the conclusion, or a proof that such a violation
  exists.
- **Redundancy** requires a derivation from the other hypotheses or a checked
  proof of the same conclusion without the assumption.
- **Weakening** requires a proof under the revised hypotheses. For a proposal,
  identify the exact step still open.

For material computation, follow
[computational-checking.md](../research-mathematics/references/computational-checking.md)
in the mode appropriate to the evidence. Report the scope of any unsuccessful
search.

## Report the result

Explain what each hypothesis in scope contributes and which questions remain
unresolved. Show decisive counterexamples or interactions. Use a comparison
table if it helps.

Default to chat. Only for nested review, work read-only on the supplied
candidate and return its `candidate_digest` and a `requested_attacks` list
(possibly empty) to the coordinator. Do not launch another review.
A standalone audit may recommend `$destroy-theory` for a broader attack or
`$research-mathematics` to prove a proposed weakening.

For authorized writable work, follow the
[research-memory rules](../research-mathematics/references/research-memory.md)
as sole writer. Place accepted assumptions and proved weakenings beside the
theorem or proof they clarify.
