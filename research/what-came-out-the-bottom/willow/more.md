# More papers into the research box

## fetch the sources once
# Want: add more data: the papers behind rat's open questions (self-repair, agent loops, repair tools, long context). snapshot keeps each with its address and SHA-256.
# SWE-bench
- snapshot -- fetch --url https://arxiv.org/pdf/2310.06770 --to SOURCES/pdf --name 2310.06770.pdf
# Reflexion
- snapshot -- fetch --url https://arxiv.org/pdf/2303.11366 --to SOURCES/pdf --name 2303.11366.pdf
# Self-Refine
- snapshot -- fetch --url https://arxiv.org/pdf/2303.17651 --to SOURCES/pdf --name 2303.17651.pdf
# ChatRepair
- snapshot -- fetch --url https://arxiv.org/pdf/2304.00385 --to SOURCES/pdf --name 2304.00385.pdf
# RepairAgent
- snapshot -- fetch --url https://arxiv.org/pdf/2403.17134 --to SOURCES/pdf --name 2403.17134.pdf
# AutoCodeRover
- snapshot -- fetch --url https://arxiv.org/pdf/2404.05427 --to SOURCES/pdf --name 2404.05427.pdf
# LDB debugger
- snapshot -- fetch --url https://arxiv.org/pdf/2402.16906 --to SOURCES/pdf --name 2402.16906.pdf
# AlphaCodium
- snapshot -- fetch --url https://arxiv.org/pdf/2401.08500 --to SOURCES/pdf --name 2401.08500.pdf
# CodeT
- snapshot -- fetch --url https://arxiv.org/pdf/2207.10397 --to SOURCES/pdf --name 2207.10397.pdf
# OpenHands
- snapshot -- fetch --url https://arxiv.org/pdf/2407.16741 --to SOURCES/pdf --name 2407.16741.pdf
# ReAct
- snapshot -- fetch --url https://arxiv.org/pdf/2210.03629 --to SOURCES/pdf --name 2210.03629.pdf
# APR in the era of LLMs
- snapshot -- fetch --url https://arxiv.org/pdf/2210.14179 --to SOURCES/pdf --name 2210.14179.pdf
# Lost in the middle
- snapshot -- fetch --url https://arxiv.org/pdf/2307.03172 --to SOURCES/pdf --name 2307.03172.pdf
# LLMs cannot self-correct reasoning yet
- snapshot -- fetch --url https://arxiv.org/pdf/2310.01798 --to SOURCES/pdf --name 2310.01798.pdf
# Is self-repair a silver bullet
- snapshot -- fetch --url https://arxiv.org/pdf/2306.09896 --to SOURCES/pdf --name 2306.09896.pdf

## read them into words
# Want: read the tables in a research paper PDF. pdf: a name already mirrored is written again the same, so the run is whole.
- pdf -- mirror --from SOURCES/pdf --to PILE/read/pdf
