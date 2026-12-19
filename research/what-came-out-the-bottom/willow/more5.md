# A fifth round: well rounded and contrary

## fetch the sources once
# Want: papers that cut against what the box leans to: benchmarks leaked or memorized, agents that cost more than they give, multi-turn chats that lose the thread, small models that need a checker, developers slowed down; and the case for small models, so it is not only doubt.
# SWE-Bench+: solution leakage and weak tests
- snapshot -- fetch --url https://arxiv.org/pdf/2410.06992 --to SOURCES/pdf --name 2410.06992.pdf
# The larger the better? budget reallocation to small models
- snapshot -- fetch --url https://arxiv.org/pdf/2404.00725 --to SOURCES/pdf --name 2404.00725.pdf
# Are LLMs memorizing bug benchmarks?
- snapshot -- fetch --url https://arxiv.org/pdf/2411.13323 --to SOURCES/pdf --name 2411.13323.pdf
# Quantifying contamination in code generation
- snapshot -- fetch --url https://arxiv.org/pdf/2403.04811 --to SOURCES/pdf --name 2403.04811.pdf
# The fault in our stars: benchmark quality
- snapshot -- fetch --url https://arxiv.org/pdf/2404.10155 --to SOURCES/pdf --name 2404.10155.pdf
# Best practices for rigorous agentic benchmarks
- snapshot -- fetch --url https://arxiv.org/pdf/2507.02825 --to SOURCES/pdf --name 2507.02825.pdf
# Why do multi-agent LLM systems fail?
- snapshot -- fetch --url https://arxiv.org/pdf/2503.13657 --to SOURCES/pdf --name 2503.13657.pdf
# AI agents that matter
- snapshot -- fetch --url https://arxiv.org/pdf/2407.01502 --to SOURCES/pdf --name 2407.01502.pdf
# LLMs get lost in multi-turn conversation
- snapshot -- fetch --url https://arxiv.org/pdf/2505.06120 --to SOURCES/pdf --name 2505.06120.pdf
# Small LMs need strong verifiers to self-correct
- snapshot -- fetch --url https://arxiv.org/pdf/2404.17140 --to SOURCES/pdf --name 2404.17140.pdf
# Judging LLM-as-a-judge
- snapshot -- fetch --url https://arxiv.org/pdf/2306.05685 --to SOURCES/pdf --name 2306.05685.pdf
# Small language models are the future of agentic AI
- snapshot -- fetch --url https://arxiv.org/pdf/2506.02153 --to SOURCES/pdf --name 2506.02153.pdf
# METR: early-2025 AI and experienced developer productivity
- snapshot -- fetch --url https://arxiv.org/pdf/2507.09089 --to SOURCES/pdf --name 2507.09089.pdf
# RepairBench
- snapshot -- fetch --url https://arxiv.org/pdf/2409.18952 --to SOURCES/pdf --name 2409.18952.pdf
# Agents in software engineering survey
- snapshot -- fetch --url https://arxiv.org/pdf/2409.09030 --to SOURCES/pdf --name 2409.09030.pdf
# Want: the answer to Let Me Speak Freely from the makers of Outlines, who say structured output does not hurt when done right.
- snapshot -- fetch --url https://blog.dottxt.co/say-what-you-mean.html --to SOURCES/web --name dottxt-say-what-you-mean.html

## read them into words
# Want: read the tables in a research paper PDF.
- pdf -- mirror --from SOURCES/pdf --to PILE/read/pdf
# Want: read a saved web page.
- web-pages -- mirror --from SOURCES/web --to PILE/read/web
