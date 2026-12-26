---
name: write-proof-exposition
description: Reconstruct an established proof for readers outside the specialty without changing the result.
disable-model-invocation: true
---

# Write Proof Exposition

Reconstruct an established proof so a mathematically mature reader outside
the specialty can recover every essential step. Follow
[shared mathematical integrity](../mathematical-integrity/SKILL.md).
Exposition preserves the source's mathematical status. It does not prove,
repair or strengthen the result.

Suggest `$explain-mathematics` when the goal is intuitive understanding without
a complete proof, or `$research-mathematics` when a missing argument needs to
be developed or certified.

## Reconstruct the proof

Identify the exact theorem, assumptions, conventions, scope and provenance.
Determine which prerequisites the reader can supply and which need to be
recalled, developed or cited. A self-contained account is complete relative
to those prerequisites.

Show how the key idea overcomes the main difficulty. Let the argument determine
the order. In a long proof, orient the reader by explaining what each stage
accomplishes and how the stages fit together.

Introduce definitions where needed. For each nonroutine step, explain what
suggests the move and why it works under the stated hypotheses. Expand
specialist shorthand around the crux. Give every essential inference or cite
a precise result after matching its assumptions and conventions. Compress
only work the intended reader can reliably reconstruct.

For a machine-checked source, distinguish the mathematical statement from
its encoding. State exactly what the checker established and assumed. Explain
how the human argument corresponds to the certificate and where it differs.

## Check against the source

Check the individual inferences and the argument as a whole. Compare the exact
statement, definitions, hypotheses, quantifiers, dependencies, scope, status
and provenance with the source. Verify added examples, formulas, diagrams and
citations.

If a step cannot be justified or the reconstruction would change the result,
identify the discrepancy. Attribute any status claim to the source and
mark the reconstruction incomplete.
Refer substantive proof work to `$research-mathematics`, targeted challenges to
`$destroy-theory` or hypothesis questions to `$audit-assumptions`.

## Files

Default to chat. Sources and companions stay read-only unless the user asks
to update a named canonical target. An in-place rewrite authorizes only that
target's Markdown/SQLite pair. A separate proof exposition has its own
companion and leaves the source pair read-only. No two Markdown documents
share one database.

For history or writable work, follow the
[research-memory rules](../research-mathematics/references/research-memory.md).
Read history as background only. As sole writer, draft separately and publish
only after the source comparison succeeds. Keep accepted mathematics and
provenance in canonical Markdown and file mechanics outside the exposition.
