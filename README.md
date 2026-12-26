# Agent Mathematician

Ten skills for exploring, proving, reviewing, and explaining mathematics.

## Skills

- `mathematical-integrity` develops intuitive yet precise mathematical exposition
  and supplies the shared principles used by the other skills.
- `formalize-concepts` turns an informal idea into precise mathematics.
- `explore-mathematical-structure` develops a viewpoint on a phenomenon
  or compares what different viewpoints reveal.
- `explore-proof-strategies` compares different proof ideas, their main
  difficulties, and useful next steps.
- `research-mathematics` investigates open-ended questions and resolves
  specific claims.
- `destroy-theory` searches for counterexamples, proof gaps, failed encodings,
  and validity boundaries.
- `audit-assumptions` determines what each hypothesis contributes to a theorem
  and its proof.
- `explain-mathematics` develops an intuitive exposition of mathematics from
  the reader's existing knowledge.
- `write-proof-exposition` reconstructs an established proof as a complete,
  cross-specialty account.
- `consolidate-math-documents` reconciles several mathematical documents into
  one coherent account.

## Use

Install the skills for your agent:

```sh
git clone https://github.com/Froskekongen/agent_mathematician.git
cd agent_mathematician

python3 mathematician/install_skills.py codex   # Codex or Cursor
python3 mathematician/install_skills.py claude  # Claude Code
python3 mathematician/install_skills.py all     # All supported locations
```

Restart the agent, then name the skill in your prompt:

```text
$mathematical-integrity Rewrite this passage to make the mathematics intuitive and precise: ...
$formalize-concepts Formalize this idea: ...
$research-mathematics Local averaging smooths my signal, yet new peaks appear. What's worth investigating?
$explore-mathematical-structure What does the graph Laplacian reveal about this averaging rule?
$research-mathematics Prove or refute this claim: ...
$explain-mathematics Explain this proof to a graduate student: ...
```

Choose the skill that fits the question. For a direct mathematical answer,
`mathematical-integrity` works on its own without research files or a review
workflow. Its folder can be installed alone. The suite installer includes all
ten skills. Only `mathematical-integrity`, `destroy-theory` and
`audit-assumptions` are configured for automatic selection.

You can start `research-mathematics` with an observation. For example,
“smoother” might mean smaller variation or fewer local maxima. Finding a
case where these disagree could be the useful result. You can also ask for
a conjecture, a construction or a question worth pursuing. Use
`explore-proof-strategies` when you specifically want a comparison of
approaches to a claim.

When you ask to settle a claim, the [review protocol](mathematician/skills/research-mathematics/references/claim-resolution.md)
applies even if the answer is incomplete. The label `PROVED` requires two
isolated reviews and a fresh verification of the same candidate. If these
are unavailable, the answer should distinguish missing review from a gap
in the mathematics.

## Citation

> Aune, E. (2026). *Agent Mathematician: Agent skills for mathematical
> research* (Version 0.1.1) [Computer software]. Zenodo.
> https://doi.org/10.5281/zenodo.21996114

```bibtex
@software{aune_agent_mathematician_2026,
  author = {Aune, Erlend},
  title = {Agent Mathematician: Agent Skills for Mathematical Research},
  version = {0.1.1},
  year = {2026},
  publisher = {Zenodo},
  doi = {10.5281/zenodo.21996114},
  url = {https://doi.org/10.5281/zenodo.21996114}
}
```

This concept DOI resolves to the latest release. For strict reproducibility,
cite the version DOI shown by Zenodo for that release. See
[`CITATION.cff`](CITATION.cff) and [`LICENSE`](LICENSE).
