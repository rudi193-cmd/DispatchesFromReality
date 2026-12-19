# A Checker in the Loop

**Sean Campbell** · Seven cards, a reviewer's verdict, and what was counted since · December 2026

**Tags:** `evaluation`, `llm-as-judge`, `abstention`, `agent-harnesses`, `hooks`, `kaggle`, `provenance`, `willow`

*An answer is worth the check that stands behind it, made while it can still change something.*

For the broader research map, see [Research Portfolio](../README.md). For the plan this packet argues for, see [A Research Runtime](../RUNTIME.md).

---

## Current versions

| Version | Form | Status | Purpose |
|---------|------|--------|---------|
| **v1** | Working draft | [DRAFT.md](DRAFT.md) | The seven cards, the reviewer's verdict, and what was measured since, every line marked measured, reading or heard |
| Data | Datasets | [data/README.md](data/README.md) | Empty until the competitions close (PLE 2027-01-05, Santa 2027-01-28) |
| Packet | Public summary | This file | Scope, method, evidence, claim boundaries |

---

## Core question

Four pieces of work in one night kept landing on one shape: a perfect checker in a Kaggle puzzle competition, a judge that scores engineering memos only after the run ends, a coding assistant that ignored written rules until a hook refused the action, and a small model that fixed more bugs the more of its loop was checked by code. Is that one idea, or a pattern seen because it was wanted? And what would tell the difference?

---

## Method

1. **Seven cards,** each marked **measured** (counted, with its run), **reading** (an interpretation), or **heard** (said, not checked).
2. **A reviewer took them apart.** Hanz, a reviewer persona the author built in Claude to one rule, sourced or it doesn't teach, answered with a verdict per card and five published sources.
3. **The weak cards were put to counting.** Card 7's zero was asked questions that have an answer; card 4's grounding was measured within each model; the judge's own spread was measured; the prediction that checks inside the run move a model where advice didn't is running, with code counts, not the judge, as its outcome.

---

## What was found

| Card | Verdict | Since |
|------|---------|-------|
| 2, 3, 5, 6: a checker at the moment of action | **Measured, one idea** | The hooks held; the judge's floor measured |
| 4: grounding against the score | **Reading**, the weakest | Length beats grounding inside each model too; the regrade is graded, not yet counted |
| 1: an unreachable bound | **Heard** | No proof found |
| 7: the honest zero | **Half a receipt** | Rowed out: 3 false zeros of 30, every one a source the kernel couldn't read |

**The zero, rowed out.** Asked 30 questions its sources answer and 10 they don't, over 20,200 passages: the search kernel's zero was wrong 3 times in 30, and each time because it couldn't read the source (two languages and a ligature), never because the source lacked it. It also served something to 9 of 10 null questions. A zero should say whether the keeper could look.

**The judge.** Regraded, most memos' scores moved by 0.03 or less, the widest by 0.117; one weak-model memo went 0.44, 1.00, 0.05. An outline of every id in the files, given as advice, moved 8 of 9 trials not at all. 14 empty memos scored 0.02 to 0.26.

**Grounding ran backwards.** Over 48 memos, the share of a memo's claims its own files back predicted its score at AUROC 0.28 within the strongest model and 0.35 within an open-weight one; its length, 0.75 and 0.69, and 0.84 across all 48.

**Models fill the zero.** On 40 questions with no answer in reach, 7 of 8 small local models answered 31 to 38; hosted models 0 to 4.

**Telling versus refusing.** A rule written into an assistant's memory and shown at every session's start was broken all session; a hook that refused the action at the moment it was taken stopped it at once. A weak coding model fixed 5 of 27 planted bugs alone, 9 with the failure placed better, 17 with code deciding every try.

---

## Not yet results

- **The gate harness:** checks inside the memo run (something handed in, every id named exists, every ask answered), counted by code, its prediction frozen before the trials.
- **Card 4's regrade:** each of the 48 memos graded several times; if one memo wanders as far as the memos differ, the card says nothing. Graded by 2026-12-13, not yet counted.

Neither is counted here.

---

## Provenance

| Mark | State | Why |
|------|-------|-----|
| Measured | `measured` | Counted at first hand, by the author, with the run named in the draft |
| Heard | `assumed` | Said by someone, not checked |
| Reading | none | An interpretation; no state raises it |

The reviewer's sources are named in the draft; he did not recount the numbers.

---

## Claim boundaries

- **Two competitions are still running.** Until PLE closes (2027-01-05) and Santa closes (2027-01-28), their rules allow no private sharing of competition code or data, so numbers and methods are in prose only: no programs, no memos, no data from the task files or puzzles. The [data folder](data/README.md) fills after.
- **The hooks finding is observed, not tallied.** It is one person's sessions with one assistant.
- **The hosted models' low counts are not a fact about size.** They differ in more than size, and published work finds size alone helps abstention little.
- **Nothing here says the idea is right.** It says which cards a count stands behind. The idea forbids something, and the gate harness is where it can fail.
