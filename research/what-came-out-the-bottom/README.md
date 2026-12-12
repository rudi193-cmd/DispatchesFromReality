# What Came Out the Bottom

**Sean Campbell** · A research pile on small models that fix code, merged and read by willow's add-ons · December 2026

**Tags:** `local-first-ai`, `small-models`, `program-repair`, `structured-output`, `benchmarks`, `provenance`, `willow`, `rat`

*108 papers, the Aider leaderboards, a rebuttal, three benchmarks as rows, my notes and rat's own record and runs, put in one pile and read by tools that only return passages with their file and line. What fell out, and what the tools got wrong.*

For the broader research map, see [Research Portfolio](../README.md). For the provenance states used here, see [Nobody Counts the Ad Breaks](../childrens-software-interruption/README.md). For the same willow method on the Federal Reserve's record, see [Before It Was in the Minutes](../before-the-minutes/README.md).

---

## Current versions

| Version | Form | Status | Purpose |
|---------|------|--------|---------|
| **v1** | Working draft | [DRAFT.md](DRAFT.md) | Full prose: what went in, how it was read, the six findings, what cuts against them, a round of data, what the add-ons got wrong |
| **Packet** | Public summary | This file | Scope, method, evidence, claim boundaries |
| **Stack** | willow stack | [willow/README.md](willow/README.md) | The six reading rounds, the data round and the merge stacks, each step with its want |

---

## Core question

Read together, what does the published work on small models fixing code say about rat's open questions, and where does a summary of it drift from what it says?

---

## Thesis

1. **My notes had drifted.** Three of five notes, written from an agent's summaries, carried figures their papers never say: rounding, figures of my own, and one wrong.
2. **Both sides of the JSON question hold.** *Let Me Speak Freely?* finds format restrictions cost reasoning; the Outlines makers answer "a clear no". The question for rat is how the schema is asked for.
3. **Self-repair is held back by the model's own feedback**, and the gain from a second try grows with size.
4. **A fixed pipeline with tests to choose** beats an agent loop with the same model, and smaller models with more tries beat larger ones under the same compute.
5. **The pile argues back.** Multi-turn chats lose the thread, benchmarks leak their solutions, and experienced developers with AI tools were slower.
6. **The data says what the papers can't.** Read as rows beside the papers, rat's own sittings show fix testing the same failed edits again and again, and SWE-bench Lite and Verified share issues.

---

## Method

- **One pile, fetched once.** 109 PDFs and 8 web pages, each kept with its address, time and SHA-256 by willow's snapshot. One address answered 404 and was written down. Two PDFs are the same paper, so the pile holds 108 papers.
- **Read, not summarised.** willow's pdf and web-pages add-ons turned each into text; rat's OPEN.md is pointed at where it lives.
- **Merged by ten add-ons** after each of six rounds: duplicates, contradictions, pair-drift, sort, six claim-checks and five fair-merge questions. No model is asked.
- **Then data, as rows.** HumanEvalFix's Python half (164), SWE-bench Lite (300) and SWE-bench Verified (500), fetched by snapshot in ten pages from Hugging Face's rows service and read by json-paths into a folder of their own; 97 of rat's sitting transcripts gathered; rat's results read where they live, through a list of 22 text files. Merged again: duplicates, contradictions, sort and five more fair-merge questions.
- **Tag every claim by provenance.** `measured` (read in the publisher's own file in the pile), `fitted` (a stated rule over measured figures), `assumed` (single source or none).

---

## Evidence base

| Claim | Figure | Source named in the draft | Provenance |
|-------|--------|---------------------------|------------|
| Pile | 109 PDFs, 108 papers; 8 web pages; 21 notes; rat's OPEN.md | snapshot's log, the pile | `measured` |
| Notes against their papers | 5 held; 2 with no drift; 3 with figures the paper never says | pair-drift | `measured` |
| JSON mode answers first | "100% of GPT 3.5 Turbo JSON-mode responses placed the 'answer' key before the 'reason' key" | *Let Me Speak Freely?* | `measured` |
| Structured generation | "the answer is a clear no" | *Say What You Mean* | `measured` |
| Self-repair | Gains "often modest"; "bottlenecked by the model's ability to provide feedback on its own code" | *Is Self-Repair a Silver Bullet for Code Generation?* | `measured` |
| A second try, by size | Qwen2.5-Coder-7B-Instruct 55.6 to 68.4; 3B 33.8 to 39.1 (Aider, whole format) | Qwen2.5-Coder report, Table 19 | `measured` |
| Bugs handed back | Models "commonly regenerate the buggy function without making any change"; 164 planted bugs | OctoPack (HumanEvalFix) | `measured` |
| Pipeline against loop | 96 of 300 (32.00%) against SWE-agent's 55 (18.33%), same model | Agentless | `measured` |
| Tests to choose | Majority voting 77 (25.67%); with regression tests 81 (27.00%); with a reproduction test 96 | Agentless | `measured` |
| Smaller, more tries | 7B, 8B and 13B outperform 34B and 70B "by a margin of up to 15%" under the same compute | *The Larger the Better?* | `measured` |
| Multi-turn | "an average drop of 39% across six generation tasks" | *LLMs Get Lost in Multi-Turn Conversation* | `measured` |
| Solution leakage | "32.67% of the successful patches involve 'cheating'" | SWE-Bench+ | `measured` |
| Developers slowed | Completion time up 19% with AI tools | METR | `measured` |
| A 7B that asks | Qwen2.5-Coder-7B-Instruct to 42.4% on SWE-bench Verified, "≈4 calls per task and 11% of total tokens" of expert help | SWE-Protégé | `measured` |
| contradictions | 113 pairs, nearly all false; the one taken for real was a line break | the add-on, then the paper's lines | `measured` |
| duplicates | 114 pairs, most the same paper fetched twice | the add-on | `measured` |
| sort | 136 of 139 files placed; "rat" matched inside "rate" until changed | the add-on | `measured` |
| Data in | 164 HumanEvalFix rows, 300 SWE-bench Lite, 500 SWE-bench Verified; 97 sittings; 22 result files | snapshot's log, gather, json-paths | `measured` |
| fix retries | In the 7B's `lis` sitting, 21 different edits to one line, each tested and failed 8 times | duplicates, then the sitting's lines | `measured` |
| Benchmarks overlap | 17 passages shared between SWE-bench Lite and Verified | duplicates | `measured` |
| Data round, merged | duplicates 461 pairs; contradictions 124, mostly test code in rows; sort 275 of 308 placed, from 183 of 341 unsorted | the add-ons | `measured` |
| claim-check | 2 of 4 claims held in full once worded in the papers' words; none worded my way | the add-on | `measured` |

---

## Claim boundaries

- A reading of a pile I chose, in six rounds; the last was chosen to argue. Not a review of the field.
- Every finding is a passage served with its file and line, or a count an add-on printed. A claim matched only in part is said to.
- Three papers on the contrary side are in the pile and read no further than their abstracts; they are named, not quoted.
- rat's own runs are small: 40 QuixBugs bugs and plants on one machine. Its record is one more source here, not a result.
- The data round's overlap is passages, not a count of shared issues; the retries are one sitting's, not a rate across rat's runs.
- The add-ons' own misreadings are listed in the draft beside the findings.

---

## What it gives rat

Tests to run on its own box: the schema against free text asked well; several samples picked by the tests against one try; a checker the model does not write; a hand-off to a larger model only when it is needed. And a fix it needs now: fix should remember a candidate that failed, and not test it again.
