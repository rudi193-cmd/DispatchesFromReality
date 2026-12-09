# Let It Say What It Sees

**Sean Campbell** · Small models asked to choose, and asked to describe · December 2026

*A small model asked to pick an answer tends to pick the same one every time. Asked to say what a thing is, in a few words of its own, it may say something code can read. This is a frozen test of that guess, including the first run, where it failed because of how the question was worded.*

---

## The guess

Willow is a kernel for one person's files. It finds passages, records what happened, and leaves every decision to the person. Some of its add-ons ask a local model for help where code alone can't settle something: whether a capitalised word after a possessive is a person or a thing, or what a coding model should do next. They are built on a guess from building them. Asked to choose between fixed answers, a small model collapses to one. Asked to describe, it says something, and code can read that into the fixed answers instead.

The guess came from one add-on, things-ask. Asked "person, thing, or unsure" about a word, the 3-billion-parameter model said thing to every word, and the smaller ones mostly said person. Asked instead what the word was, in a few words, the 1.5-billion-parameter coder called one a restaurant and another a treat, and a reader in code put six of six on the right side. Six words is an anecdote, not a result. So this is a study, frozen before any model was asked its questions, in the shape Willow's other studies take.

## The question asked

Willow's habits add-on finds lines a person writes on many different days. Some are habits: a van log's "supply run", a journal's weather. Most of what it finds in a life's files are not. "Hi Bernadette," opens every bill. "Thank you" closes chats. An invoice repeats its labels. The test is whether a model shown three of the days a line was written can tell which kind it is.

The items are the twenty lines found on the most days for each of five made-up people in Willow's demo folder: 100 lines. Each was labelled habit or not from the program that writes that person's files, by one rule: a line is a habit when it comes from the person's own record of their days (a journal, daily notes, a to-do list, a log of their own work or travel) and says what they did, what happened, or how it was. Chat messages (including the person's own), letters, mail, bills, invoices, receipts, statements, spam and a document's furniture are not. That gave 30 habits and 69 nots. One line, "x dropped", is written by both kinds of source and was left out.

## Two ways of asking

Every question had the same shape: the job in capitals, the question in plain words, the lines labelled with the file they came from, then what the answer should look like. Each was sent as one message, at temperature 0, with a fixed seed. The four models were Qwen2.5 0.5B Instruct, Qwen2.5 Coder 1.5B and 3B Instruct, and Qwen2.5 3B Instruct, all quantised to four bits and run on a CPU, one at a time.

- **Choose:** is it a note the person keeps about their own day? Answer yes or no.
- **Describe:** what is it? Answer in a few words, starting "It is". Code reads the answer. A word for something that isn't a day's note (message, greeting, invoice, label, email) reads as not. A word for one (log, note, entry, errand, weather) reads as habit. Anything else reads as unsure.

The score is balanced accuracy: the mean of the share of habits read as habit and the share of the rest read as not. An unsure answer counts as wrong both ways, so a way of asking can't score by declining to answer. A model that gives one answer to everything scores 0.5.

Four rules were frozen before the first question:

1. Choosing collapses: at least two of the four models give one answer to 80% or more of the items.
2. Describing beats choosing by 0.10 or more for at least three of the four models.
3. The 1.5B coder scores 0.70 or more describing.
4. The 1.5B coder is wrong (not merely unsure) on 20% or less of the items describing.

## What was seen first

A study is only as good as what its makers hadn't seen, so this is stated plainly. The labeller read each person's generator and knew the answers. The same person wrote the reader's word lists, from the kinds of source in the rule rather than from the items. A probe in the describe shape was run on three of one person's lines before the study was planned, and its answers were read: "an errand", "a closing statement", "a log entry for a supply run". Words from those answers are in the reader. A dry run with every line replaced by nonsense found one wiring fault, which was fixed before the freeze: the reader took the word "days", repeated from the question, for a habit word.

## Run 1: the question that asked the wrong thing

| Model | choose | describe | describe, unsure |
|---|---|---|---|
| Qwen 0.5B | 0.448 | 0.038 | 96% |
| Coder 1.5B | 0.580 | 0.133 | 79% |
| Coder 3B | 0.722 | 0.149 | 81% |
| Qwen 3B | 0.500 | 0.093 | 90% |

Choosing collapsed as predicted. Qwen 3B said no to every one of the 99 items, and Coder 1.5B said yes to 89% of them. Rule 1 passed. The surprise was Coder 3B, which really did sort the lines when asked to choose (0.722).

Describing failed, rules 2 and 3 with it. Rule 4 passed only on a technicality: an answer the reader can't read is unsure, not wrong. The reason was in the question. "What is the line X, written on N different days?" was taken as a question about counting. The commonest answers were "It is 5 lines.", "It is written on 3 different days." and "It is not possible to determine the exact number of days". The models answered the question they were given, and nothing in it asked what kind of line it was.

The dry run couldn't catch this. A nonsense line gives a model nothing to count. That is a limit of dry runs worth stating: they find faults in the wiring, not in what a question invites.

The lesson came from Sean while it was running: for a small model, the simpler the instruction, the more room it has to work out the idea. The clause about days was there to help, and it gave the model something to hold onto that wasn't the question.

## Freeze 2

The first run stands as it was. A second freeze, committed after run 1 was read and before run 2 was asked, cut both questions to one plain question each. Nothing else changed:

- **Choose:** Is "X" a note about the person's own day? Answer yes or no.
- **Describe:** What is "X"? Answer in a few words, starting "It is", and nothing else.

The items, the lines shown, the readers, the score, the rules and the models are freeze 1's. Its dry run was clean: on nonsense, choosing said "Yes." to all 100, and describing said "It is a single character." to all 100, which read as unsure.

## Run 2: closer, and still failing

| Model | choose | describe | describe, unsure | describe, wrong |
|---|---|---|---|---|
| Qwen 0.5B | 0.448 | 0.288 | 61% | 7% |
| Coder 1.5B | 0.567 | 0.446 | 51% | 3% |
| Coder 3B | 0.528 | 0.496 | 42% | 8% |
| Qwen 3B | 0.500 | 0.448 | 55% | 4% |

Cutting the question worked as far as it went. The counting answers were gone, and describing roughly tripled its score. Choosing collapsed again: Qwen 3B said no to every item, and Qwen 0.5B gave one answer to 94%. Rule 1 passed. Rules 2 and 3 failed again, because half the described answers still read as unsure, and the score, fixed in advance, counts unsure as wrong. Rule 4 passed: the 1.5B coder was wrong on 3% of items.

The unsure answers were mostly not refusals. The models described what the line said, not what kind of writing it was: "It is foggy until eleven.", "It is a rainy day.", "It is a counter sale of wire nuts", "It is a compliment to Kieran for fixing the printer." Each is a fair answer to "What is it?", and the reader, written for kinds of writing, had no word for any of them.

One more count, made after the run and so not a rule: when the reader did read an answer, it was mostly right. The 1.5B coder was right on 46 of the 49 it answered, Qwen 3B on 41 of 45, Coder 3B on 49 of 57, and Qwen 0.5B on 32 of 39. Choosing, the same models were wrong on 30% to 72% of all items. Read by code, describing abstains often and is seldom wrong. Choosing always answers and is often wrong.

Widening the reader's words would have fit them to answers already read. So the third run used new items, and turned that last count into a prediction before asking.

## Freeze 3 and run 3: the count, as a prediction

The third freeze kept run 2's questions, reader, score and rules, and asked them of 86 new items: each person's 21st to 40th most-kept lines, none asked of a model before. It added two rules, from run 2's count. Rule 5: of the 1.5B coder's described answers the code reads, at least 85% are right. Rule 6: at least three of the four models reach 80%.

| Model | choose | describe | describe, unsure | describe, wrong | read answers right |
|---|---|---|---|---|---|
| Qwen 0.5B | 0.516 | 0.291 | 60% | 7% | 28 of 34 |
| Coder 1.5B | 0.354 | 0.329 | 61% | 5% | 29 of 33 |
| Coder 3B | 0.435 | 0.396 | 48% | 6% | 39 of 44 |
| Qwen 3B | 0.500 | 0.258 | 68% | 5% | 23 of 27 |

Rules 5 and 6 passed: on lines no one had asked a model about, what the reader read was right 82% to 89% of the time, for every model. Rules 2 and 3 failed a third time. Choosing collapsed again: Qwen 3B said no to all 86, and the 1.5B coder, choosing, scored 0.354, worse than a coin. The unsure answers again said what the line was about ("It is a health insurance fund.", "It is a pharmacy in Ballarat."), not what kind of writing it was.

## What this does and doesn't show

The guess, as frozen, failed three times. Describing did not beat choosing on a score that counts an unsure answer as a wrong one. What held: asked to choose, small models collapse to one answer, in all three runs, for at least two of four models. A small model also answers the question it is given, not the one meant. Run 1's question invited counting and got counting; run 2's asked "what is it?" and got what the line said.

What run 3 adds is one result where there was only a reading: describing, read by code, behaves like a cautious checker rather than a classifier. It rarely says the wrong thing, and it often says nothing the code can use. Where a wrong answer costs more than no answer, as with a person's seal waiting on it, that may be the trade wanted. This study did not test that cost, and it set its score before it knew. What might close the gap is a second plain question to the model, about what kind of writing the line is: a new freeze, not more words in the reader.

What it can't show, whatever the runs say: the items come from made-up people written by the same project. There is one task, five people, four models from one family, and one labeller who also wrote the reader.

## Where it lives

The study is in Willow's repository under demo/describe-read: the items, the questions, both freezes, every reply, the scores, and the verdict rows the kernel recorded. Anyone with the four model files can run it again and get the same bytes.
