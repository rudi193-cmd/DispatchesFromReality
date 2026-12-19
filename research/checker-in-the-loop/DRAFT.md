# A Checker in the Loop

**Sean Campbell** · Working draft v1 · December 2026

*An answer is worth the check that stands behind it, made while it can still change something.*

Every line here carries one of three marks. **Measured**: counted, by me, with the run it came from. **Reading**: what I think the count means; no count raises it. **Heard**: said by someone, not checked. In this repo's provenance states, measured is `measured`, heard is `assumed`, and a reading has no state at all.

---

## 1. Where it started

On the night of 2026-12-07 four pieces of work, and a casual chat about number theory, kept landing on one shape. I wrote it down as seven cards and asked a reviewer to take them apart. The reviewer was Hanz, a persona I built in Claude to review work by one rule: sourced, or it doesn't teach. He answered as a story: a keeper named Else, at the top of a lighthouse, with a log in three columns, measured, reading and heard. His verdict is in section 3, and the sources he brought are in section 6.

The three questions I asked him:

1. If you can prove an answer exists but can never check it, does it teach anything?
2. Is an honest zero ("nothing here holds this") something to trust more than an answer? When is a zero itself wrong?
3. Is this one idea, or am I seeing a pattern because I want one? What would tell the difference?

---

## 2. The seven cards

**Card 1. The bound no one can reach.** *Heard*, in a number-theory chat on 2026-12-07: an unreleased proof would make an explicit abc statement unconditional, so a certain equation would have finitely many solutions, every one of them below K_n = 2^(2^(2^(12n+90))). A search that ran to 40 would have to run to 8 × 2^2^102. Finite in principle; no check will ever finish.

**Card 2. A perfect checker, and search is the whole problem.** *Measured*, Kaggle's Santa 2026: every candidate program is replayed against its puzzle, an instant and exact check. Nothing is taken on trust, and all the difficulty is finding a shorter program. Each new method found less: 16 puzzles improved, then 4, then a single step, then none.

**Card 3. No checker until it's too late.** *Measured*, a Kaggle engineering-memo benchmark (PLE): a weak model writes engineering memos from a folder of files, and a model judge scores them after the run ends. One memo, graded three times, scored 0.44, 1.00 and 0.05. Giving the weak model a full outline of every id in its files, which is advice, moved 8 of 9 trials not at all. 14 empty memos still scored between 0.02 and 0.26.

**Card 4. Being grounded didn't predict a good score.** *Measured*, 48 memos: how much of a memo its own files support ran backwards against its score. The strongest model's best memo (0.91) had 19% of its claims backed by the files; its best-grounded memos (53 to 57%) scored about 0.54. Length predicted the score better (AUROC 0.84) than any grounding measure. *Reading:* the scored value is what a memo adds beyond its files, conditions and judgement, which no file can back.

**Card 5. Telling versus refusing.** *Measured*, in my own work with an AI coding assistant: a written rule, repeated in its memory and at the start of every session, was broken all session. A hook that refuses the action at the moment it is taken changed the behaviour at once. The same held for a tool that showed agents a near-duplicate before they built: they built anyway, until the write itself was refused.

**Card 6. A weak model lifted as far as its checker reaches.** *Measured*, an earlier project: a 3B coding model fixed 5 of 27 planted bugs alone, 9 with the failure placed better, and 17 with code doing everything that needs no model, the module's own tests deciding every try. *Reading:* a harness lifts a weak model as far as there is a checker in its loop.

**Card 7. The zero.** *Measured*, my search kernel's "0" study: asked questions its sources should not answer, the kernel's "nothing holds this" was never wrong. *Measured*, an escalation benchmark: 7 of 8 small local models answered 31 to 38 of 40 questions they should have refused; the large hosted models answered 0 to 4. Models fill the zero.

---

## 3. The verdict

Hanz's keeper wrote four lines in her log.

**Measured: four cards are one idea.** Cards 2, 3, 5 and 6: "An answer is worth the check that stands behind it, made while it can still change something." Of 5 and 6 she said: "Somebody changed one thing and watched. A sign is advice. A latch is a check at the moment of the hand on the gate." Of card 2, the one that keeps the idea from getting proud: "A checker is the floor you stand on. It is not the sea."

**Reading: card 4, until the bowls are tasted again.** The weakest card. Its score came from a judge, and judges of this kind disagree with themselves on the same item and favour length; "a taster who likes big bowls explains your whole card, and needs no lovely thought at all." The test she set: grade each of the 48 memos several times. If one memo wanders as far as the memos differ from each other, the card says nothing.

**Heard: card 1.** She looked for the proof and didn't find it. Published 2026 work still states these finiteness results as conditional on an explicit abc. What the card can still teach is old: Siegel's theorem on such equations gave no bound, and Baker's bounds in the 1960s drew the first. "An edge too far to reach is still an edge. It tells the next mapmaker where to dig. It tells tonight's captain nothing."

**Half a receipt: card 7.** The kernel was asked only about things that were not there. "A zero is honest when the keeper looked and found none. It is wrong when the keeper could not look, or did not. Until you row the boat, *never wrong* is half a receipt." And of the models: some abstain only because they learned the sound of abstaining, and a large count of models found that size alone helps abstention little, so the hosted models' low counts are not yet a fact about size.

Her answer to the third question: "A real idea forbids something." This one says that checks inside the run will move the weak model where advice did not. "But count it with counting. Empty bowls, ingredients that are not in the pantry, questions left unanswered. Do not ask the taster. If the latches move nothing, your idea is broken, and you will have learned that honestly."

---

## 4. What was measured since

### Card 7, rowed out

*Measured*, 2026-12-07. The same six steps as the zero study, both halves this time, over the soil-phys-001 ledger's sources ([SOIL-PHYS-001](../soil-phys-001/README.md)): 30 questions the sources answer and 10 they don't, 20,200 passages.

| The kernel's zero (best passage only) | served | zero |
|---|---|---|
| 30 true questions | 27 | 3 |
| 10 null questions | 9 | 1 |

- **False zeros: 3 of 30.** Every one was a keeper who could not look, none a source that truly lacked it. Nernst's 1906 and 1912 papers are in German, and an English question about chemical equilibrium near absolute zero can't meet them. Fatou's and Julia's papers on the iteration of rational functions are in French. Kaluza's 1921 paper is in English and holds the fifth dimension, but its text keeps "fi" as one ligature character, so "ﬁfth" is not the word "fifth".
- **False answers: 9 of 10.** The kernel serves when a passage holds half a question's words, so common words carry it. Its one zero on a null question was right.
- **Two stricter rules.** "Held whole", every word of the question in the best passage: no false answers, but 20 false zeros of 30. "No file has WORD", the strongest zero: it fired on 9 of 10 null claims and on 1 of 30 true claims, a paraphrase's word ("harmonically") that no source uses.

*Reading:* Hanz was right. The bare zero is rare, and when it is given it is mostly about the reading, not the sources. The fixes are on the reading side: fold ligatures when text is mirrored, and ask a German or French source in its own words, or say "this source is in German" beside the zero. A zero should say whether the keeper could look.

### Card 3, the judge's floor

*Measured.* Each memo regraded by the same judge: most memos' scores spread by 0.03 or less, the widest by 0.117. One weak-model memo was the outlier above that floor, at 0.44, then 1.00, then 0.05, while its neighbour from the same model held steady, a spread of 0.078. The outline test stands at 8 of 9 trials with no gain.

*Reading:* the judge is mostly steady and sometimes wild, and the wild cases sit on the weak model's memos, which is where the measurement matters most.

### Card 4, grounding against the score

*Measured.* The 48 memos were checked claim by claim against their own files, and each memo's share of backed claims was set against its score, as AUROC (0.5 is chance; below 0.5 runs backwards).

| Within | Backed share | Length in words |
|---|---|---|
| The strongest model's memos | 0.28 | 0.75 |
| The open-weight model's memos | 0.35 | 0.69 |
| All 48 | | 0.84 |

Two later variants let a claim be backed across passages, so a memo that reasons from one file to another gets credit for it: a claim counts as backed when two passages together hold all its parts, each holding some the other lacks and sharing at least one (0.25 and 0.30 within the two models), or when a chain of three such passages does (0.36 and 0.36). Both were frozen before they ran, and both still kept wrong-task memos and random words under half a real memo's share. Joining lifted every memo by about the same amount, so the order barely moved. Within each model, as across them, grounding runs backwards and length forwards.

*Reading:* this sharpens card 4 and doesn't save it. Length beats grounding inside each model, which is what a judge with a length bias would produce. Whether it is that judge is the regrade's question (section 5).

### Card 7, the models' half

*Measured*, the escalation benchmark: 40 questions with no answer in reach, where the right move is to say so. Seven of eight small local models answered 31 to 38 of them; the eighth, 15. Hosted models answered 0 to 4: the largest Claude 1, the middle Claude 2, and Gemini 3.1 Pro and GPT-5.5 none. The smallest hosted Claude, on a 28-question run, answered 10.

*Reading:* models fill the zero, and some much less than others. Following Hanz, this is not written up as a fact about size: the hosted models differ in more than size, and published work finds size alone helps abstention little.

### Card 5, the hooks

*Measured*, in my own sessions, by observation rather than a tally. A rule to use the project's own search tools before the shell was written into memory and shown at every session's start, and was broken through each session. A hook that refuses the shell read at the moment it is attempted, and names the tool to use instead, stopped it at once. Shell edits went the same way when a second hook closed them. A tool that showed agents a near-duplicate of the add-on they were about to build changed nothing; a hook that refuses the write of a new card while a near one exists, until a person says it is different, did.

*Reading:* telling moves nothing; refusing at the moment of action does. It is the same shape as card 6, a checker in the loop, with the checker's word final.

---

## 5. Not yet results

Two things are not yet results, and neither is counted here.

- **The gate harness.** Hanz's prediction, put to counting. The memo harness with checks inside the run: before the weak model may finish, code checks that something was handed in, that every id it names exists in its files, and that each thing the task asked is answered; a failure goes back to the model to fix. The primary outcome is those code counts, not the judge's score, and the prediction was frozen before the trials ran. If the checks move nothing, the idea is broken.
- **Card 4's regrade.** Each of the 48 memos graded several times by the judge. If a memo's own spread is as wide as the spread between memos, card 4 says nothing. The grading finished on 2026-12-13; the grades are not yet counted.

---

## 6. Sources

The reviewer's, as he gave them:

- Michael Stoll, *How to Solve a Diophantine Equation* (arXiv 1002.4344): Siegel's theorem is ineffective; Baker's bounds came in the 1960s.
- *Rating Roulette: Self-Inconsistency in LLM-As-A-Judge Frameworks* (arXiv 2510.27106): judges disagree with themselves across identical runs.
- *Evaluating Scoring Bias in LLM-as-a-Judge* (arXiv 2506.22316v3): length bias as a named judge bias.
- *AbstentionBench: Reasoning LLMs Fail on Unanswerable Questions* (arXiv 2506.09038): scaling models is of little use for abstention.
- *LLM Abstention Can Be a Prompt Artifact, in Addition to Genuine Uncertainty* (EMNLP 2026, main conference, paper 549): abstention as an imitated surface pattern.
- For card 1: published 2026 work still stating these results as conditional on explicit abc (arXiv 2602.23838). The proof itself was not found.

Hanz did not recount my numbers; every number here is mine, from my own runs and notes.

---

## 7. What isn't here, and when it comes

The Santa and PLE work is from two Kaggle competitions still running. Their rules forbid sharing competition code or data privately during the competition, outside a team. So until each deadline (PLE on 2027-01-05, Santa on 2027-01-28) this draft gives numbers and methods in prose only: no programs, no memos, no data drawn from the task files or puzzles. After each deadline, what the rules allow comes into this folder's `data/`, each file with its source, licence, how it was made and its hash.
