# Let It Say What It Sees

**Sean Campbell** · Small models asked to choose, and asked to describe · December 2026

**Tags:** `small-models`, `local-llm`, `pre-registration`, `prompting`, `willow`, `provenance`

*A frozen test of whether a small model does better describing a thing, read by code, than choosing an answer. The first run failed because of how its question was worded; the second freeze asks again with both questions cut to one plain question.*

---

## Current versions

| Version | Form | Status | Purpose |
|---------|------|--------|---------|
| **v0** | Working draft | [DRAFT.md](DRAFT.md) | The guess, the items, both ways of asking, both runs and why each failed |
| **Packet** | Public summary | This file | Scope, method, evidence, claim boundaries |

---

## Core question

Asked about a line from a person's files, does a small local model do better describing it in a few words, with code reading those words, than choosing yes or no?

---

## Method

- **Frozen first.** Items, labels, questions, readers, score and four pass rules were committed, with the SHA-256 hashes of the tools and model files, before any model was asked. A change is a new freeze in its own commit.
- **100 items.** The twenty lines found on the most days for each of five made-up people in Willow's demo folder, labelled from the programs that write their files: 30 habit, 69 not, 1 excluded.
- **Four models.** Qwen2.5 0.5B Instruct, Coder 1.5B and 3B Instruct, and 3B Instruct, four-bit, temperature 0, fixed seed.
- **Balanced accuracy.** Unsure counts as wrong. One answer to everything scores 0.5.
- **Said plainly.** The labeller knew the answers, and a three-line probe was read before the plan. Both are in the draft.

---

## Evidence: run 1 (freeze 1)

`measured`: every reply is kept in Willow's demo/describe-read.

| Model | choose | describe | describe, unsure |
|---|---|---|---|
| Qwen 0.5B | 0.448 | 0.038 | 96% |
| Coder 1.5B | 0.580 | 0.133 | 79% |
| Coder 3B | 0.722 | 0.149 | 81% |
| Qwen 3B | 0.500 | 0.093 | 90% |

- Rule 1 (choosing collapses) **passed**: Qwen 3B said no to all 99 items, and Coder 1.5B said yes to 89%.
- Rules 2 and 3 (describing wins) **failed**. "What is the line X, written on N different days?" was answered as a counting question ("It is 5 lines.").
- Rule 4 passed only because an unreadable answer is unsure, not wrong.

## Evidence: run 2 (freeze 2)

`measured`: both questions cut to one plain question.

| Model | choose | describe | describe, unsure | describe, wrong |
|---|---|---|---|---|
| Qwen 0.5B | 0.448 | 0.288 | 61% | 7% |
| Coder 1.5B | 0.567 | 0.446 | 51% | 3% |
| Coder 3B | 0.528 | 0.496 | 42% | 8% |
| Qwen 3B | 0.500 | 0.448 | 55% | 4% |

- Rule 1 **passed** again. Rules 2 and 3 **failed** again. Rule 4 **passed**, at 3%.
- The unsure answers described what the line said ("It is foggy until eleven."), not what kind of writing it was.
- Counted after the run, not a rule: a read answer was mostly right (Coder 1.5B, 46 of 49). Choosing was wrong on 30% to 72%.

---

## Claim boundaries

- One task, five made-up people, one model family, one labeller who also wrote the reader.
- Run 1 does not show that describing fails. It shows that this describe question asked something else.
- Run 2's "a read answer is mostly right" was counted after the run. It is a reading, not a frozen result.
- Nothing here is a claim about large models.
