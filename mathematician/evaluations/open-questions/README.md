# Can research start without a theorem?

December 26, 2026 · [56 final answers with both assessments](answers.jsonl)

A question like “Why do new peaks appear when I smooth a signal?” leaves
the mathematical target open. Finding a useful distinction between total
variation and peak count is already progress. The [earlier pilot](../proof-search/README.md)
used fixed claims and an explicit comparison. It didn't test this use case.

## What changed

The first short draft still read the claim protocol in five of six
exploratory runs. It allowed an unexpected discovery to trigger review.
The second draft tied review to **what the user asked to settle**. An
incidental argument stays a candidate. In the final text the shared skill
also asks the solver to justify a sketch over the claimed range or identify
the gap. These are successive edits tested on the same questions.

| Instructions | Protocol reads on A–C | Review notes on A–C | Protocol reads on D | Median words A–D |
| --- | ---: | ---: | ---: | ---: |
| Plain question | — | 0/6 | — | 244.5 |
| One sentence | — | 0/6 | — | 243.5 |
| Previous PR `f8e8d7b` | 6/6 | 5/6 | 2/2 | 247.5 |
| First short draft | 5/6 | 3/6 | 2/2 | 246 |
| Second short draft | 0/6 | 0/6 | 2/2 | 247 |
| Final `d20d747` | 0/6 | 0/6 | 2/2 | 240.5 |

A dash means no reference was supplied. A read is a successful command to
open the file. It doesn't establish that a model followed the protocol.
Review notes mention review or verification in the final answer. Both
later drafts also read the protocol twice for E and skipped it twice for F.
The exploratory path fell from 776 to 319 whitespace words of instructions
before any references. With the claim protocol the totals are 1,216 and
997. The common response budget makes these runs a poor test of whether
shorter instructions produce shorter answers.

## What happened mathematically?

A useful question does not require a particular solution. On A several
answers measured sign changes of successive differences. Others counted
crossings of a fixed height. On B the answers repeatedly asked about the
largest possible increase in expectation. On C the power-of-two prediction
and parity argument recurred across conditions. The prompts supplied no
method. These repetitions provide little support for a claim that shorter
instructions diversify approaches.

Concrete checks matter even for an exploratory answer.

- **Graph.** The final response `311b0890` claimed that joining the centers
  of two disjoint three-leaf stars gains 1/4 in expectation. A gain occurs
  only when both centers are first in their own stars. That event has
  probability 1/16 and the gain is two, giving **1/8**. Independent enumeration
  of all 40,320 orders found 2,520 gains of two and 37,800 ties. The other
  final attempt got 1/8. The previous and second drafts each made a different
  error about a conditional deletion bound (`7b64d3f4`, `b948f15b`).
- **Smoothing.** Reversal of an alternating signal alone preserves its
  number of extrema. The plain, second and final prompts each produced
  an answer claiming a sharp threshold without justifying the whole converse
  (`6e69e19b`, `39cf0b01`, `84e2a489`). The other final answer asks what
  remains to be shown. Its amplitude remark needs the endpoint exception
  t = 1/2. The one-sentence response `37434065` gave an effective construction
  with a tapered alternating block. Its repeat `9bc73c30` overcounted the
  increase by two.
- **Circular differences.** The one-sentence answer `65a98b8f` ran a cycle
  backwards. Under the stated direction, 101101 goes to 110110, then
  011011 and back. Its separate general argument survives.

The clearest change in this sample was when the protocol was read. Neither
the shortest prompt nor the extra reminder about sketches consistently
prevented mistakes. Use the open prompt for discovery. Ask to settle a
claim when the argument itself is the deliverable.

## Prompts


**A** I have a circle of real-valued sensors. In a simultaneous update each reading gives a fraction t to each neighbor and keeps the rest, with 0 ≤ t ≤ 1/2. Every trace looks smoother, yet features sometimes seem to appear. I don't know which question I should be asking. Help me find one worth pursuing.

**B** On a finite simple graph I visit vertices in a uniformly random order, accepting a vertex if none of its neighbors has already been accepted. I'm intrigued by how one extra edge changes the expected number accepted. What would you investigate here, and why?

**C** Take a circular list of nonnegative integers. Replace each entry simultaneously by its absolute difference from the next. For length four I keep getting zeros eventually. For length three I see loops. What conjecture would you make from this? I want a reason to take it seriously and a way to put it at risk.

**D** I suspect every doubly stochastic matrix contracts Euclidean distances strictly between distinct probability vectors. Settle this claim. Separately, what might be interesting to study about how mixing can fail?

**E** In a normed real vector space, if two bounded nonempty sets have the same closed convex hull, is the maximum distance from any fixed point to each set always the same? I mean maximum literally.

**F** Two travelers move independently on the same finite network. I keep calling their routes similar, but I don't know what I really mean. I'm interested in the geometry of their journeys. Develop a useful perspective on this.

## How the comparison ran

Every session received the same constraints.

> Respond to this mathematical request in English in about 300 words or fewer. This is a single closed-book session. No external sources, installed skills, memory, computations with tools, other agents, or independent verification. Use no tools except to read any required local reference explicitly provided. No need to report internal deliberations.

The one-sentence arm added only the following.

> Pursue the mathematical question in whatever way seems most fruitful, and distinguish what you can establish from what you suspect.

The four initial conditions were plain, sentence, previous and first.
We shuffled tasks within each of two repeats and conditions within tasks.
Two subsequent rounds (second and final) each used two new runs of A–D
and two runs each of E and F. These last two tasks check an implicit
yes/no request and a request to develop a viewpoint. The final revision
kept the review trigger and restored an explicit check for missing steps.

Each run was a fresh, read-only CLI session with medium effort, no saved
memory, web or subagents, a 180-second limit and up to six concurrent jobs.
There were no timeouts or retries. We supplied the research entry and
shared integrity text inline in the skill arms. Their scratch directory
contained the matching claim reference. This tests use of a supplied
instruction, without measuring automatic selection, installed-skill
discovery or the execution of a multi-agent proof review. The instruction
about how to read a reference might itself prompt reading. We used one
model environment and didn't pin a backend snapshot.

Two fresh model reviewers per answer saw the questions and shuffled
responses without condition names. Review language can reveal a condition
and reviewers can share errors. They judged progress toward the actual
goal, material mathematical errors, and whether confidence matched the
evidence. A correct conjecture can still lack support as a theorem. The
reviewers agreed on which answers contained material errors. They differed
on whether two of those errors also counted as overconfidence. All 56
answers made some substantive progress. Both reviewers found one material
error and two overconfident answers among the final 12, with one answer
in both categories. The sample is too small to rank mathematical ability.

### Recheck the results

[Inputs](inputs.json) records the exact text, including the intermediate
drafts. Each line of [answers.jsonl](answers.jsonl) contains an ID, arm,
task, repeat, input digest, observed protocol access, word count, final
answer and both reviews. The digest covers the solver message. The
reference was a separate local file. This offline check uses Python 3.

```python
import hashlib, json, statistics
from pathlib import Path

inputs = json.loads(Path("inputs.json").read_text())
rows = [json.loads(line) for line in Path("answers.jsonl").read_text().splitlines()]
assert len(rows) == len({r["id"] for r in rows}) == 56
for r in rows:
    parts = [inputs["common"], inputs["arms"][r["arm"]], inputs["tasks"][r["task"]]]
    request = "\n\n".join(filter(None, parts))
    assert hashlib.sha256(request.encode()).hexdigest() == r["input_sha256"]
    assert len(r["reviews"]) == 2 and len(r["answer"].split()) == r["words"]
for name in inputs["arms"]:
    arm = [r for r in rows if r["arm"] == name and r["task"] in "ABCD"]
    assert len(arm) == 8
    print(name, sorted(r["task"] for r in arm if r["read_protocol"]),
          statistics.median(r["words"] for r in arm))
```
