# A third round of papers into the research box

## fetch the sources once
# Want: add more data: the benchmarks rat is measured against, tool use and agents, code models at small sizes, quantization (the GGUF weights rat runs), and grammar-held decoding.
# LLMs for software engineering survey
- snapshot -- fetch --url https://arxiv.org/pdf/2308.10620 --to SOURCES/pdf --name 2308.10620.pdf
# CodeAct
- snapshot -- fetch --url https://arxiv.org/pdf/2402.01030 --to SOURCES/pdf --name 2402.01030.pdf
# Toolformer
- snapshot -- fetch --url https://arxiv.org/pdf/2302.04761 --to SOURCES/pdf --name 2302.04761.pdf
# Gorilla
- snapshot -- fetch --url https://arxiv.org/pdf/2305.15334 --to SOURCES/pdf --name 2305.15334.pdf
# InterCode
- snapshot -- fetch --url https://arxiv.org/pdf/2306.14898 --to SOURCES/pdf --name 2306.14898.pdf
# MapCoder
- snapshot -- fetch --url https://arxiv.org/pdf/2405.11403 --to SOURCES/pdf --name 2405.11403.pdf
# LATS
- snapshot -- fetch --url https://arxiv.org/pdf/2310.04406 --to SOURCES/pdf --name 2310.04406.pdf
# Self-Edit
- snapshot -- fetch --url https://arxiv.org/pdf/2305.04087 --to SOURCES/pdf --name 2305.04087.pdf
# Codex / HumanEval
- snapshot -- fetch --url https://arxiv.org/pdf/2107.03374 --to SOURCES/pdf --name 2107.03374.pdf
# MBPP
- snapshot -- fetch --url https://arxiv.org/pdf/2108.07732 --to SOURCES/pdf --name 2108.07732.pdf
# Code Llama
- snapshot -- fetch --url https://arxiv.org/pdf/2308.12950 --to SOURCES/pdf --name 2308.12950.pdf
# WizardCoder
- snapshot -- fetch --url https://arxiv.org/pdf/2306.08568 --to SOURCES/pdf --name 2306.08568.pdf
# Magicoder
- snapshot -- fetch --url https://arxiv.org/pdf/2312.02120 --to SOURCES/pdf --name 2312.02120.pdf
# LiveCodeBench
- snapshot -- fetch --url https://arxiv.org/pdf/2403.07974 --to SOURCES/pdf --name 2403.07974.pdf
# BigCodeBench
- snapshot -- fetch --url https://arxiv.org/pdf/2406.15877 --to SOURCES/pdf --name 2406.15877.pdf
# EvalPlus
- snapshot -- fetch --url https://arxiv.org/pdf/2305.01210 --to SOURCES/pdf --name 2305.01210.pdf
# GPTQ
- snapshot -- fetch --url https://arxiv.org/pdf/2210.17323 --to SOURCES/pdf --name 2210.17323.pdf
# AWQ
- snapshot -- fetch --url https://arxiv.org/pdf/2306.00978 --to SOURCES/pdf --name 2306.00978.pdf
# Grammar prompting
- snapshot -- fetch --url https://arxiv.org/pdf/2305.19234 --to SOURCES/pdf --name 2305.19234.pdf
# SynCode
- snapshot -- fetch --url https://arxiv.org/pdf/2403.01632 --to SOURCES/pdf --name 2403.01632.pdf

## read them into words
# Want: read the tables in a research paper PDF.
- pdf -- mirror --from SOURCES/pdf --to PILE/read/pdf
