# A fourth round of papers into the research box

## fetch the sources once
# Want: add more data where the box is still thin: fault localization (3 files) and self-repair (8), and sampling many tries and picking with tests.
# LLM explainable fault localization (AutoFL)
- snapshot -- fetch --url https://arxiv.org/pdf/2308.05487 --to SOURCES/pdf --name 2308.05487.pdf
# LLMAO test-free fault localization
- snapshot -- fetch --url https://arxiv.org/pdf/2310.01726 --to SOURCES/pdf --name 2310.01726.pdf
# RepoGraph
- snapshot -- fetch --url https://arxiv.org/pdf/2410.14684 --to SOURCES/pdf --name 2410.14684.pdf
# OrcaLoca
- snapshot -- fetch --url https://arxiv.org/pdf/2502.00350 --to SOURCES/pdf --name 2502.00350.pdf
# SpecRover
- snapshot -- fetch --url https://arxiv.org/pdf/2408.02232 --to SOURCES/pdf --name 2408.02232.pdf
# SWE-Search
- snapshot -- fetch --url https://arxiv.org/pdf/2410.20285 --to SOURCES/pdf --name 2410.20285.pdf
# CodeMonkeys
- snapshot -- fetch --url https://arxiv.org/pdf/2501.14723 --to SOURCES/pdf --name 2501.14723.pdf
# Large Language Monkeys
- snapshot -- fetch --url https://arxiv.org/pdf/2407.21787 --to SOURCES/pdf --name 2407.21787.pdf
# S* test-time scaling for code
- snapshot -- fetch --url https://arxiv.org/pdf/2502.14382 --to SOURCES/pdf --name 2502.14382.pdf
# SCoRe self-correction via RL
- snapshot -- fetch --url https://arxiv.org/pdf/2409.12917 --to SOURCES/pdf --name 2409.12917.pdf
# CRITIC
- snapshot -- fetch --url https://arxiv.org/pdf/2305.11738 --to SOURCES/pdf --name 2305.11738.pdf
# Self-consistency
- snapshot -- fetch --url https://arxiv.org/pdf/2203.11171 --to SOURCES/pdf --name 2203.11171.pdf
# When can LLMs correct their own mistakes
- snapshot -- fetch --url https://arxiv.org/pdf/2406.01297 --to SOURCES/pdf --name 2406.01297.pdf
# DebugBench
- snapshot -- fetch --url https://arxiv.org/pdf/2401.04621 --to SOURCES/pdf --name 2401.04621.pdf

## read them into words
# Want: read the tables in a research paper PDF.
- pdf -- mirror --from SOURCES/pdf --to PILE/read/pdf
