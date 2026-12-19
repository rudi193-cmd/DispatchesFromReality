# Still more papers into the research box

## fetch the sources once
# Want: add more data where the sort found the box thin: output held to a grammar, edit formats, long context, localization, small open models, repair and self-refine.
# Outlines: efficient guided generation
- snapshot -- fetch --url https://arxiv.org/pdf/2307.09702 --to SOURCES/pdf --name 2307.09702.pdf
# XGrammar
- snapshot -- fetch --url https://arxiv.org/pdf/2411.15100 --to SOURCES/pdf --name 2411.15100.pdf
# CanItEdit
- snapshot -- fetch --url https://arxiv.org/pdf/2312.12450 --to SOURCES/pdf --name 2312.12450.pdf
# CodeEditorBench
- snapshot -- fetch --url https://arxiv.org/pdf/2404.03543 --to SOURCES/pdf --name 2404.03543.pdf
# RULER: effective long context
- snapshot -- fetch --url https://arxiv.org/pdf/2404.06654 --to SOURCES/pdf --name 2404.06654.pdf
# RepoCoder
- snapshot -- fetch --url https://arxiv.org/pdf/2303.12570 --to SOURCES/pdf --name 2303.12570.pdf
# LocAgent
- snapshot -- fetch --url https://arxiv.org/pdf/2503.09089 --to SOURCES/pdf --name 2503.09089.pdf
# SWE-Gym
- snapshot -- fetch --url https://arxiv.org/pdf/2412.21139 --to SOURCES/pdf --name 2412.21139.pdf
# Lingma SWE-GPT
- snapshot -- fetch --url https://arxiv.org/pdf/2411.00622 --to SOURCES/pdf --name 2411.00622.pdf
# AlphaRepair
- snapshot -- fetch --url https://arxiv.org/pdf/2207.08281 --to SOURCES/pdf --name 2207.08281.pdf
# CYCLE self-refine
- snapshot -- fetch --url https://arxiv.org/pdf/2403.18746 --to SOURCES/pdf --name 2403.18746.pdf
# DeepSeek-Coder
- snapshot -- fetch --url https://arxiv.org/pdf/2401.14196 --to SOURCES/pdf --name 2401.14196.pdf
# StarCoder2
- snapshot -- fetch --url https://arxiv.org/pdf/2402.19173 --to SOURCES/pdf --name 2402.19173.pdf
# Qwen2.5 report
- snapshot -- fetch --url https://arxiv.org/pdf/2412.15115 --to SOURCES/pdf --name 2412.15115.pdf
# Phi-3
- snapshot -- fetch --url https://arxiv.org/pdf/2404.14219 --to SOURCES/pdf --name 2404.14219.pdf

## read them into words
# Want: read the tables in a research paper PDF.
- pdf -- mirror --from SOURCES/pdf --to PILE/read/pdf
