# Read the research papers and pages into the research box

Wants, in the order they need each other. Written by hand: the forge is left out for now.

## fetch the sources once
# Want: keep each paper and page as it was fetched, with its address, time and SHA-256, so an answer cites the copy. snapshot; a name already there is refused, never overwritten.
- snapshot -- fetch --url https://arxiv.org/pdf/2308.07124 --to SOURCES/pdf --name 2308.07124.pdf
- snapshot -- fetch --url https://arxiv.org/pdf/2407.01489 --to SOURCES/pdf --name 2407.01489.pdf
- snapshot -- fetch --url https://arxiv.org/pdf/2408.02442 --to SOURCES/pdf --name 2408.02442.pdf
- snapshot -- fetch --url https://arxiv.org/pdf/2409.12186 --to SOURCES/pdf --name 2409.12186.pdf
- snapshot -- fetch --url https://arxiv.org/pdf/2501.12793 --to SOURCES/pdf --name 2501.12793.pdf
- snapshot -- fetch --url https://arxiv.org/pdf/2506.03283 --to SOURCES/pdf --name 2506.03283.pdf
- snapshot -- fetch --url https://arxiv.org/pdf/2506.07636 --to SOURCES/pdf --name 2506.07636.pdf
- snapshot -- fetch --url https://arxiv.org/pdf/2510.12487 --to SOURCES/pdf --name 2510.12487.pdf
- snapshot -- fetch --url https://arxiv.org/pdf/2511.16858 --to SOURCES/pdf --name 2511.16858.pdf
- snapshot -- fetch --url https://arxiv.org/pdf/1810.10614 --to SOURCES/pdf --name 1810.10614.pdf
- snapshot -- fetch --url https://arxiv.org/pdf/1705.04149 --to SOURCES/pdf --name 1705.04149.pdf
- snapshot -- fetch --url https://arxiv.org/pdf/2304.05128 --to SOURCES/pdf --name 2304.05128.pdf
- snapshot -- fetch --url https://arxiv.org/pdf/2405.15793 --to SOURCES/pdf --name 2405.15793.pdf
- snapshot -- fetch --url https://arxiv.org/pdf/2503.18455 --to SOURCES/pdf --name 2503.18455.pdf
- snapshot -- fetch --url https://arxiv.org/pdf/2504.21798 --to SOURCES/pdf --name 2504.21798.pdf
- snapshot -- fetch --url https://arxiv.org/pdf/2505.08903 --to SOURCES/pdf --name 2505.08903.pdf
- snapshot -- fetch --url https://arxiv.org/pdf/2506.03524 --to SOURCES/pdf --name 2506.03524.pdf
- snapshot -- fetch --url https://arxiv.org/pdf/2507.11059 --to SOURCES/pdf --name 2507.11059.pdf
- snapshot -- fetch --url https://arxiv.org/pdf/2511.00197 --to SOURCES/pdf --name 2511.00197.pdf
- snapshot -- fetch --url https://arxiv.org/pdf/2511.05459 --to SOURCES/pdf --name 2511.05459.pdf
- snapshot -- fetch --url https://arxiv.org/pdf/2602.00887 --to SOURCES/pdf --name 2602.00887.pdf
- snapshot -- fetch --url https://arxiv.org/pdf/2602.07561 --to SOURCES/pdf --name 2602.07561.pdf
- snapshot -- fetch --url https://arxiv.org/pdf/2602.22124 --to SOURCES/pdf --name 2602.22124.pdf
- snapshot -- fetch --url https://arxiv.org/pdf/2604.02547 --to SOURCES/pdf --name 2604.02547.pdf
- snapshot -- fetch --url https://arxiv.org/pdf/2604.03616 --to SOURCES/pdf --name 2604.03616.pdf
- snapshot -- fetch --url https://arxiv.org/pdf/2604.11270 --to SOURCES/pdf --name 2604.11270.pdf
- snapshot -- fetch --url https://arxiv.org/pdf/2605.17965 --to SOURCES/pdf --name 2605.17965.pdf
- snapshot -- fetch --url https://drops.dagstuhl.de/storage/00lipics/lipics-vol394-esem2026/LIPIcs.ESEM.2026.34/LIPIcs.ESEM.2026.34.pdf --to SOURCES/pdf --name esem2026-34.pdf
- snapshot -- fetch --url https://www.cs.purdue.edu/homes/lintan/publications/opad-fse17.pdf --to SOURCES/pdf --name opad-fse17.pdf
- snapshot -- fetch --url https://www.cs.washington.edu/homes/brun/pubs/pubs/Smith15fse.pdf --to SOURCES/pdf --name smith15fse.pdf
- snapshot -- fetch --url https://aclanthology.org/2024.emnlp-industry.91.pdf --to SOURCES/pdf --name emnlp-industry-2024-91.pdf
- snapshot -- fetch --url https://aider.chat/docs/leaderboards/ --to SOURCES/web --name aider-leaderboards.html
- snapshot -- fetch --url https://aider.chat/docs/leaderboards/edit.html --to SOURCES/web --name aider-leaderboards-edit.html
- snapshot -- fetch --url https://aider.chat/2024/08/14/code-in-json.html --to SOURCES/web --name aider-code-in-json.html
- snapshot -- fetch --url https://aider.chat/2024/09/12/o1.html --to SOURCES/web --name aider-o1.html
- snapshot -- fetch --url https://aider.chat/docs/benchmarks.html --to SOURCES/web --name aider-benchmarks.html
- snapshot -- fetch --url https://aider.chat/docs/more/edit-formats.html --to SOURCES/web --name aider-edit-formats.html
- snapshot -- fetch --url https://logicstar.ai/blog/swe-star --to SOURCES/web --name logicstar-swe-star.html

## read them into words
# Want: read the tables in a research paper PDF. pdf: exact text, a block per page headed == page N, so an answer gives its page; it reads table cells as lines of text, not as a grid.
- pdf -- mirror --from SOURCES/pdf --to PILE/read/pdf
# Want: read a saved web page. web-pages: readable text with the address each came from; webarchive is Safari's format, snapshot fetches and does not read.
- web-pages -- mirror --from SOURCES/web --to PILE/read/web
# Want: read the numbers in a chart image. ocr with tesseract: labels and printed values, never the height of a bar; a PDF page with its own text is left to pdf.
- ocr -- mirror --from SOURCES/img --to PILE/read/ocr
