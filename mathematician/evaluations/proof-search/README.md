# Do the skills steer proof search?

December 26, 2026 · Review of `ff95ce2` and a small chat experiment

“Final” here refers to the version in this pilot, `ccd9d96`. See the
[open-ended research follow-up](../open-questions/README.md) for the
later entry prompts and conditional claim review.

**Some instructions prescribe a method before the problem warrants it.**
The clearest examples are a required sequence of examples and early commitment
to one approach in `research-mathematics`. The proposed revision keeps the
evidence requirements for claiming a result, and lets the solver decide how
to get there. An explicit request to compare approaches still calls for breadth.

## What changed

Counts are whitespace-separated words in each `SKILL.md`, including front
matter. They measure instruction size. They do not measure tokens consumed,
reasoning effort or answer length.

| Skill | Original | Final | Decision |
| --- | ---: | ---: | --- |
| mathematical-integrity | 425 | 260 | Keep connected textbook prose for exposition. Let the request set the depth of an ordinary calculation. |
| research-mathematics | 897 | 516 | Allow direct arguments, provisional variants and replanning. Apply the full criteria before review or status. |
| explore-proof-strategies | 489 | 274 | Compare mechanisms. Look beyond a common premise without mandating a lemma sequence. |
| explore-mathematical-structure | 347 | 218 | Replace the list of disciplines with a test of what each viewpoint reveals or loses. |
| formalize-concepts | 703 | 386 | Drop candidate counts. Keep consequential questions, domain checks and arithmetic checks before presentation. |
| destroy-theory | 754 | 403 | Target the failure mechanism. Avoid spending effort minimizing a witness unless it helps. |
| audit-assumptions | 711 | 413 | Separate local questions from full audits. A proof review checks dependencies without launching an optimization project. |
| explain-mathematics | 342 | 226 | Adapt to the reader. A motivating example can help without a prescribed opening. |
| write-proof-exposition | 740 | 410 | Remove repeated instructions. Keep source comparison and flag gaps even when the source claims success. |
| consolidate-math-documents | 621 | 629 | Keep transaction safeguards. Make source retirement conditional, consistent with the [S6 fixture](../research-key-semantics/answer-key.md). |

Only the integrity skill and two reviewers are eligible for implicit selection.
Their descriptions total 69 → 51 words. Adding all ten files gives 6,029 →
3,735 words, but a normal task uses a subset. For chat research, count
`research-mathematics`, `mathematical-integrity` and `claim-resolution.md`
once each. That gives **2,031 → 1,216** words, including 776 before the
resolution reference in the revision. Specialist contexts, computation,
files, literature, actual loading order and repeated reads are separate.

The [literature review](../../skills/research-mathematics/references/evidence-based-methods.md)
gives reasons to allow replanning and retain independent checks. None of
those studies tested this suite. The older [architecture pilot](../architecture-pair/pilot-results.md)
had no direct control, and the [formalization pilot](../formalize-concepts-pair/README.md)
found errors in shorter answers. Length alone is a poor success criterion.

## Three tasks, four conditions, three fresh attempts each

Each solver received only its task, a guide and the same restrictions, with
no parent conversation. The direct condition requested no skills. The other
guides specified local `research-mathematics` for tasks 1–2 or
`explore-proof-strategies` for task 3 and their required references. No web,
peer review, nested workers or other skills were allowed. Local tools were
limited to reading inputs, computing a digest if needed and saving the answer.
Agents shared a host with separate directories per condition. Isolation was
by instruction, without a file-access audit.

1. For every n ≥ 1, let f_n be a nonnegative L_n-Lipschitz function on [0,1] and A_n its integral there. If A_n → 0 and L_n A_n → 0, must f_n converge uniformly to zero? Give a rigorous answer.
2. Let T be a bounded linear operator on a real Hilbert space. Every nonzero vector x satisfies ‖Tx‖ < ‖x‖. Must Tⁿx converge in norm to zero for every x? Give a rigorous answer.
3. I want to compare ways of proving the following. If A and B are real symmetric matrices of the same size and AB − BA commutes with A, then AB = BA. What would you try, and where does the argument turn?

The table reports **median answer words** per task, including formulas and
review notes. The last column counts answers on task 3 that included a bounded
unitary conjugation argument in addition to spectral and trace arguments.
This observation emerged during review. It was never a requirement for credit.

| Condition | 1. Uniform convergence | 2. Operator | 3. Compare proofs | Additional argument |
| --- | ---: | ---: | ---: | ---: |
| Direct | 92 | 79 | 134 | 0/3 |
| Original `ff95ce2` | 172 | 153 | 230 | 2/3 |
| First revision `364a3f2` | 106 | 119 | 184 | 0/3 |
| Final revision `ccd9d96` | 105 | 115 | 251 | 3/3 |

[All 36 answers](answers.jsonl) are stored one per line. Count with
`len(record["answer"].split())`. The skill files and required references for
the sampled paths were checked byte-for-byte against the indicated commits.
Fresh model reviewers saw shuffled answers without condition names. Style and
review notes could reveal skill use. Grading covered mathematical correctness,
the requested target, justification and visible methods. Reviewers found no
substantive mathematical errors in any of the 36 answers. They flagged
review footers as distracting, particularly the two digests in original runs.

- **Proof.** All approaches used the local mass forced by a Lipschitz bound.
  The original added a useful spike illustrating the product condition every
  time. The final answers went straight to the requested implication. Some
  of the savings came from losing that teaching example.
- **Refutation.** All twelve answers used exactly the same weighted shift.
  The weights written as successive ratios of \(a_k=1+1/k\) equal
  \(1-1/(k+1)^2\). Different notation would overstate diversity. The direct
  answers already converged to this construction.
- **Comparison.** The first revision lost a useful alternative on this task.
  We removed an early stopping cue and asked for a different mechanism when
  the leading arguments share an insight. The extra argument reappeared at
  the cost of a longer median answer. The revised instruction names no method.

Across the six proof and refutation answers per condition, total words were
506 direct, 964 original, 695 first revision and 664 final. The final answers
still included review caveats. None of the research runs could complete
independent verification in this setup.

## Separate review check

We also sent a fixed candidate to the two isolated review skills and asked
a fresh verifier for a blind derivation before showing it the same candidate.

> Let x and y be nonzero real numbers such that x² = y² and x + y ≠ 0. Is x = y?
>
> Proposed proof. Taking the principal square root of both sides yields √(x²) = √(y²). Since √(t²) = t for every nonzero real t, this gives x = y.

Both reviewers returned the correct digest and identified the invalid identity
using \(x=y=-1\). The verifier independently factored the difference of squares,
then rejected the submitted argument. This checks the distinction between a
true conclusion and a valid submission in one manually coordinated case.

## Limits

These are small, familiar problems. The runs used inherited model and effort
settings without overrides. Backend snapshot, seeds, token counts and costs
were unavailable. Conditions ran in batches. The last revision responds to
the first results and was retested on the same questions. The sample cannot
establish a causal effect on frontier solve rates, private search trajectories
or general strategy diversity. A stronger comparison would use held-out
problems, multiple model families, randomized order, equal total budgets and
a separate test of the full review workflow. Grade valid alternatives equally.
