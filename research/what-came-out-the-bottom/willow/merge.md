# Merge what the research box holds, and see what comes out the bottom

Written by hand, the forge left out. Each want above its step.

## what the box holds twice, or says two ways
# Want: the same thing kept twice: my notes against the papers they came from, and papers quoting each other.
- duplicates -- --box {box}
# Want: two passages that disagree about one date or amount, across 45 papers and the notes.
- contradictions -- --box {box}

## the notes against their papers
# Want: a figure my note says that its paper never does. pair-drift on a second box of pairs, each folder the paper's text as DRAFT.md and my note as README.md (copies: pair-drift reads a pair in one folder). It reads %, $, scale words and numbers of three digits or more; bare numbers under 100, most table cells, it leaves out.
- pair-drift -- --box BOXES/research-pairs

## sorted into what the research is about
# Want: the files sorted into rat's own questions, by fixed phrases; what no phrase reaches is said.
- sort -- --box {box} --categories categories.txt

## rat's beliefs held to the sources
# Want: a claim checked against the sources: which passages hold all of it, which only part. Worded in the papers' own words, since rat's words missed last time.
- claim-check -- --box {box} "format restrictions degrade reasoning performance"
- claim-check -- --box {box} "self-repair is bottlenecked by the model's ability to provide feedback"
- claim-check -- --box {box} "agentless outperforms agent-based approaches"
- claim-check -- --box {box} "regenerate the buggy function without making any change"
- claim-check -- --box {box} "structured generation does not hurt performance"
- claim-check -- --box {box} "smaller models with more samples outperform larger models"

## one question, every folder its turn
# Want: one question asked of papers, my notes, rat's own OPEN.md (pointed at, not copied), the PDFs and the pages, each folder ranked on its own so 45 PDFs can't crowd out 4 notes.
- fair-merge -- --box {box} "does self-repair help small models fix bugs"
- fair-merge -- --box {box} "which edit format do small models get right"
- fair-merge -- --box {box} "does sampling many patches and picking with tests beat one try"
- fair-merge -- --box {box} "how well do models localize the fault before the fix"
- fair-merge -- --box {box} "are benchmark results inflated by contamination or weak tests"
