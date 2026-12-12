# What Came Out the Bottom: the willow stack

**Sean Campbell** · Working stack · December 2026

How to rebuild the pile behind the [packet](../README.md) and rerun every
reading in it. It runs on the [willow](https://github.com/willow-memory/Willow)
kernel and its add-ons, local only. Written by hand, one want above each step;
the forge add-on was left out.

| File | What |
|------|------|
| [read.md](read.md) | Round 1: the papers and pages behind the notes, fetched by snapshot and read by pdf, web-pages and ocr |
| [more.md](more.md) | Round 2: self-repair, agent loops, repair tools, long context |
| [more2.md](more2.md) | Round 3: grammar-held output, edit formats, context, localization, small open models |
| [more3.md](more3.md) | Round 4: benchmarks, tool use and agents, code models, quantization, grammar decoding |
| [more4.md](more4.md) | Round 5: fault localization, sampling many tries, self-correction |
| [more5.md](more5.md) | Round 6: well rounded and contrary, and the rebuttal page |
| [data.md](data.md) | The data round: HumanEvalFix, SWE-bench Lite and Verified as rows; rat's sittings gathered; json-paths reads them |
| [data-read.md](data-read.md) | The data round without the fetch, and rat's results pointed at through a list |
| [data-merge.md](data-merge.md) | The data round's merge: duplicates, contradictions, sort, five fair-merge questions |
| [merge.md](merge.md) | The merge: duplicates, contradictions, pair-drift, sort, claim-check, fair-merge |
| `categories.txt` | The thirteen categories the sort reads |

---

## Build it

The stack files name three places: `SOURCES` (what snapshot fetches), `PILE`
(the box's folder, with the mirrors under `PILE/read`) and `BOXES`. The data
round adds `RUNS` (rat's run folders), `RAT` (rat's checkout) and `LISTS`
(where gather writes its lists). Replace
them with your own paths, then:

    python WILLOW/kernel.py init --box BOXES/research --pile PILE --key KEY
    python WILLOW/adapters/stdlib/stack/stack.py --box BOXES/research --stack read.md --to RUN

and the same for each round in order. The readers need pypdf, and ocr
needs Pillow and the tesseract program.

**pair-drift** reads a pair in one folder: a second box over
`BOXES/research-pairs`, one folder per note, the paper's text as DRAFT.md and
the note as README.md. Those are copies, made only for this check.

**rat's record** is pointed at, not copied:

    python WILLOW/kernel.py move --box BOXES/research --pile PILE --from rat=RAT/docs

and its results through gather's list:

    python WILLOW/kernel.py move --box BOXES/research --pile PILE --from rat=RAT/docs --from results=@LISTS/results.list

Each box needs a key of its own. Nothing in this stack seals.
