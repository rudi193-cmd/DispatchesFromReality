# What Came Out the Bottom

**Sean Campbell** · A research pile on small models that fix code, merged and read by willow's add-ons · December 2026

*I wasn't the first to research how small models fix code, so I put the research together in one place: 108 papers, the Aider leaderboards and a rebuttal, my own notes, and the record of rat, the local runtime the research is for. Then I let willow's add-ons read it, sort it, check it against itself, and put questions to it. This is what fell out, including what the add-ons got wrong.*

---

## Why a pile

rat is a runtime for local coding models, built from willow's add-ons. It runs on a card: the same code serves a 3B, a 7B or a 32B, and only the card changes. Its record so far comes from a small box: Qwen2.5-Coder at 3B and 7B, on 40 QuixBugs bugs and plants it made itself. Every question it raises has been asked before, often by people with more compute. Should the model be held to JSON? Does feedback from failing tests help a small model? Is an agent loop better than a fixed pipeline? Do the benchmarks measure what they say?

The answers are spread over papers, leaderboards and blog posts. Read one at a time, each says what its authors found. Read together, they agree in some places and disagree in others, and a summary of them drifts from what they say. So the papers went into one pile, read by tools that only return passages with their file and line.

## What went in

The pile was built in six rounds, each a stack of willow add-ons with the want written above each step.

- **snapshot** fetched each source once and kept its address, the time and its SHA-256: 109 PDFs and 8 web pages. One address answered 404 and was written down, not dropped. Two of the PDFs turned out to be the same paper, *Let Me Speak Freely?*, once from arXiv and once from the ACL Anthology, so the pile holds 108 papers.
- **pdf** read each PDF into text, a block per page, so an answer gives its page.
- **web-pages** read the saved pages: six of Aider's, a blog post on SWE-bench sampling, and the Outlines makers' reply to *Let Me Speak Freely?*, *Say What You Mean*.
- **ocr** was put on the stack for the figures and had nothing to read. Aider's charts are not pictures: the browser draws them from data kept in the page's scripts, which no add-on reads yet. That became an idea on willow's list, page-data.
- My own 21 notes on the papers and on rat's runs, and rat's own record, its OPEN.md. The record is pointed at where it lives, not copied, so the box reads it as it changes.

The rounds went where the pile was thin. The first held the papers behind the notes. The second added self-repair, agent loops and repair tools. The third added output held to a grammar, edit formats, long context and small open models. The fourth added the benchmarks rat is measured against, tool use, quantization and grammar-held decoding. The fifth added fault localization, sampling many tries, and self-correction. The last was asked for on purpose: papers that cut against what the pile leaned toward, and the case for small models, so it was not only doubt.

## How it was read

Ten add-ons, run as one stack after each round:

- **duplicates**, for passages two files share;
- **contradictions**, for two passages that give one thing two dates or amounts;
- **pair-drift**, each of my notes held against the paper it came from, for a figure the note says and the paper never does;
- **sort**, every file into rat's own questions by fixed phrases;
- **claim-check**, six claims, for the passages that hold all of a claim's words and the ones that hold only some;
- **fair-merge**, five questions, each folder ranked on its own and merged in turns, so 108 papers cannot crowd out 21 notes.

None of them uses a model. Each says what it read and what it left out.

## What came out

### My notes had drifted from their papers

The first finding was about me. pair-drift held five of my notes against their papers. Two had no drift. Three had figures the papers never say:

- I had rounded: 18.3% for the paper's 18.33%, 60% for 60.07%, 0.15% for 0.148%.
- I had added figures of my own: a model's size the leaderboard does not give, and "under 8%" where the paper gives three numbers.
- I had one wrong. I wrote that Agentless's selection, with the tests SWE-bench provides, "would reach about 98% of the best possible". The paper's footnote says using those tests would give 98 resolved on SWE-bench Lite, a count, not a share.

Each was fixed against the paper's text. The notes had been written from summaries made by an agent reading web pages. Once the papers were in the pile as their own text, the summaries could be held to them.

### Both sides of the JSON question hold

rat holds its model to a JSON schema through the server. *Let Me Speak Freely?* says format restrictions cost reasoning, and that when GPT-3.5 Turbo was put in JSON mode, "100% of GPT 3.5 Turbo JSON-mode responses placed the 'answer' key before the 'reason' key": it answered before it reasoned. *Say What You Mean*, from the makers of the Outlines library, answers that "whether or not structured generation hurts performance: the answer is a clear no", and puts the paper's poor JSON results down to how it prompted and parsed.

claim-check found the second claim held in full by the rebuttal, and the first held in all but one word by the paper. The pile does not settle it. What it does is make the fork plain: the question for rat is not whether to use a schema, but whether the cost is the schema itself or the way the schema is asked for. That is a test rat can run.

### Self-repair is held back by the model's own feedback

*Is Self-Repair a Silver Bullet for Code Generation?* finds that "when the cost of carrying out repair is taken into account, performance gains are often modest", and hypothesises "that this is because self-repair is bottlenecked by the model's ability to provide feedback on its own code". claim-check found the paper holds that claim in full. The Qwen2.5-Coder report's own Aider table shows the same shape by size: a second try after seeing the failures takes the 7B from 55.6 to 68.4, and the 3B from 33.8 to 39.1. rat's own run of the hand-back to fix, on the 7B, is still going; the same run on the 3B is not yet done.

### Models hand the bug back

OctoPack's HumanEvalFix, a bug planted in each of 164 functions, is the hardest of its tasks for most models. They "commonly regenerate the buggy function without making any change". claim-check found that held word for word. In rat this is the refusal and the loop on the same reply, and it is why rat's fix tries its own code-only steps before asking the model.

### A fixed pipeline, and tests to choose

Agentless, with no agent loop, resolved 96 of SWE-bench Lite's 300 issues (32.00%), against SWE-agent's 55 (18.33%) with the same model. Its patch selection shows where the tests earn their place: majority voting alone picks 77 (25.67%), adding the regression tests 81 (27.00%), and adding a reproduction test 96. rat has the failing tests from the start, which Agentless did not.

### Smaller models, more tries

*The Larger the Better?* finds that, under the same compute budget, "smaller models (7B, 8B and 13B) outperform the larger ones (34B and 70B) by a margin of up to 15%", generating many outputs and picking the best. *Large Language Monkeys* says the same of repeated sampling. With Agentless's tests to choose, this is the case for rat sampling several patches and letting the tests pick, rather than asking a small model once. The claim worded as I would say it matched only in part. The papers say "under a fixed compute budget", not "with more samples".

### What cuts against it

The last round was meant to argue back, and it did.

- METR found that experienced open-source developers with AI tools took 19% longer: "AI tooling slowed developers down".
- *LLMs Get Lost in Multi-Turn Conversation* finds every top model it tests does worse over several turns than in one, "with an average drop of 39% across six generation tasks". The models "make assumptions in early turns and prematurely attempt to generate final solutions, on which they overly rely". rat's seat is a multi-turn chat.
- SWE-Bench+ finds that "32.67% of the successful patches involve 'cheating' as the solutions were directly provided in the issue report or the comments". The code contamination study and *Are Large Language Models Memorizing Bug Benchmarks?* question the benchmarks too. rat's QuixBugs are old and public.
- *Why Do Multi-Agent LLM Systems Fail?*, *AI Agents That Matter* and *Small Language Models Need Strong Verifiers to Self-Correct Reasoning* came in on the same side. They are in the pile; I have read them no further than their abstracts, and they are not quoted here.

And one for small models that rat should read closely. SWE-Protégé post-trains Qwen2.5-Coder-7B-Instruct, the model rat runs, to 42.4% on SWE-bench Verified with SWE-agent, "while using expert assistance sparsely (≈4 calls per task and 11% of total tokens)". A small model that knows when to ask a larger one is close to rat's hand-off, turned the other way.

## What the add-ons got wrong

The tools were honest about what they read, and still wrong in places. Each is worth fixing, and each is said here.

- **contradictions** gave 113 pairs, nearly all false: different numbers in different contexts set side by side. The one I first took for real was SWE-Protégé, which seemed to say "≈4" in one place and "≈11%" in another. Read at its lines, it says both, "≈4 calls per task and 11% of total tokens"; a line break had cut the phrase in two.
- **pair-drift** read a PDF table's empty cell, written "-", as the dash of a range, so "$0.17 - 38.7%" became one figure. Seven of its first eleven flags on the Agentless note were this.
- **sort** placed 136 of 139 files, but it matched my category "rat" inside "rate", which put 138 hits in Aider's leaderboard (its "pass rate") under rat's own work, until the phrase was changed. It also places a file by its biggest count, so the long-context benchmark RULER went to small models, because "7B" outnumbered its context words.
- **claim-check** missed every claim worded my way and found two of four once they were worded the papers' way. A claim has to be put in its source's words before it can be checked.
- **duplicates** gave 114 pairs. Most were the same paper fetched twice, which was worth knowing. The rest were shared citation lists and two of my own notes that share sentences on purpose.
- **web-pages** said "address: not in the file" for the rebuttal page. snapshot keeps each address in a hidden log beside the file, and web-pages does not read it, so the two add-ons do not hand the address on.
- The Code Llama paper's text came out with 2,496 null characters in it. It reads, but some passages may be damaged.

## What it is, and is not

This is a reading of a pile, not a review of a field. The pile is what I chose to fetch, in six rounds, and the last round was chosen to argue. Every finding above is a passage the add-ons served with its file and line, or a count they printed, and where a claim matched only in part, that is said. None of it is a result of rat's own: rat's record is in the pile as one more source, and its runs are small.

What the pile gives rat is a list of tests it can run on its own box: the schema against free text asked well; several samples picked by the tests against one try; a checker the model does not write; and a hand-off to a larger model only when it is needed.
