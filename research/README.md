# Research Portfolio

**Sean Campbell** · Research vectors behind the professional portfolio

**Tags:** `research-portfolio`, `sociotechnical-ai`, `institutional-lineage`, `local-first-ai`, `systems-design`, `mechanics`, `restoration`

This section collects the research work that sits behind the public writing and Willow systems portfolio. Some artifacts are public packets in this repo; others are summarized from local research databases, drafts, and working notes. The purpose is to show the research method: build structured evidence, trace relationships, state boundaries, and connect systems across time.

---

## Current public research packets

| Packet | Focus | Status |
|--------|-------|--------|
| [The Illusion of Sovereign AI](sociotechnical-ai-sovereignty/README.md) | AI chokepoints, capital, hardware dependency, distribution infrastructure, local-first sovereignty | Public essay v3 + packet |
| [Post-WWII institutional legacies](postwar-institutional-legacies/README.md) | Operation Paperclip genealogy, institutional contractor lineages, Redstone → MSFC continuity | Working draft v1 + public packet |
| [Right to fix and mechanical knowledge](vintage-mechanical-restoration/README.md) | Disassembly epistemology, repair literacy, skilled labor, AI enclosure, right-to-fix | Working draft v1 + public packet |
| [Tabletop mechanical engines](tabletop-mechanical-engines/README.md) | Rules as engines, probability, emergent narrative, constraint design, the Gateway Momentum Engine | Working draft v1 + public packet |
| [Nobody counts the ad breaks](childrens-software-interruption/README.md) | Children's software, interruption as an unmeasured fact, provenance states, the measurement sold to publishers | Working draft v1 + public packet + shipped artifact |
| [The Fever Chart in Bursts](fever-chart-in-bursts/README.md) | Crane Brinton's *Anatomy of Revolution* read against 2008 to 2026: moderates, Thermidor from inside, dual sovereignty, bursts that fade while capacity pools | Working draft v1 + public packet |
| [SOIL-PHYS-001: the arbitrary seed and the bounded void](soil-phys-001/README.md) | A speculative ledger on zero, symmetry breaking and holography, every line marked source or reading and its sources held by hash; 61 lines checked against their texts, 42 of 53 works held, and the sources asked 7,637 questions with willow | Ledger rev 3 + checks + willow stack + packet |
| [Before It Was in the Minutes](before-the-minutes/README.md) | The Federal Reserve's own record, 2023 to 2026, read line by line: tariffs at the podium before the minutes, the Committee's vocabulary dated, the statement halved at the change of chair, the dollar against its rule of thumb | Working draft v1 + public packet + willow stack |
| [What Came Out the Bottom](what-came-out-the-bottom/README.md) | 108 papers on small models fixing code, the Aider leaderboards, a rebuttal, my notes and rat's record, merged and read by willow's add-ons: notes drifted from their papers, both sides of the JSON question, self-repair held back by the model's own feedback, and what the tools got wrong | Working draft v1 + public packet + willow stack |
| [Adversarially verified knowledge corpus](knowledge-corpus/README.md) | Cross-domain knowledge base (science, infrastructure, people, economics, law, health, labor), adversarially fact-checked and contradiction-challenged | v1 bundle + packet |
| [A Checker in the Loop](checker-in-the-loop/README.md) | Seven cards on checks made while they can still change something: Kaggle's Santa 2026 and PLE, a judge's own spread, a search kernel's honest zero rowed out, hooks that refuse versus rules that tell; reviewed card by card | Working draft v1 + public packet; data after the competitions close |

---

## Where research lands now

This folder is the home for the research as it happens, Kaggle work included: each paper as a draft and its packet, and the data behind it in the packet's own `data/` folder, outside Kaggle, so anyone can use it. Each data folder's README names every file with its source, licence, how it was made and its SHA-256; the repo's check refuses a file it doesn't name.

How it is meant to run is [A Research Runtime](RUNTIME.md): sources held by hash, a Willow stack that asks them, every line a sourced card. It is a plan, not built; the page says what exists today and what is open.

**For potential teammates.** What you can see now: every draft and packet here, with numbers and methods in prose. What comes after each deadline: the code and data from the Kaggle competitions, in the packet's `data/` folder (PLE after 2027-01-05, Santa 2026 after 2027-01-28). Why the wait: Kaggle's rules forbid sharing competition code or data privately, outside a team, while a competition runs. If you want to work on one together before then, the rules allow it as a team; ask.

---

## Research vectors

| Vector | Core question | Portfolio signal |
|--------|---------------|------------------|
| **Sociotechnical AI sovereignty** | What does it mean to control an AI system rather than merely access one? | Relational evidence base, infrastructure dependency analysis, local-first systems thesis |
| **Post-WWII industrial and institutional legacies** | How did technical, industrial, and intelligence networks migrate into postwar institutions? | Historical synthesis, OSINT-style lineage tracking, long-horizon institutional analysis |
| **Local-first AI coordination frameworks** | How should agents remember, coordinate, execute, and cite evidence without opaque cloud dependence? | Backend systems research: Postgres, MCP, Grove, SAFE, Kart, LoCoMo, local inference |
| **Tabletop mechanical engines and narrative systems** | How can rule systems generate strategy, agency, and emergent narrative without collapsing into arbitrariness? | Probability-aware systems design, mechanical balance, user experience, structured storytelling |
| **Vintage mechanical engineering and restoration** | How do small mechanical systems preserve design knowledge across maintenance, repair, and use? | Hands-on technical documentation, spatial reasoning, mechanical troubleshooting |
| **Checks in the loop** | Where does a check have to sit to change what a model does, and when is "nothing found" itself wrong? | Kaggle competition work, judge noise measured, pre-registered predictions counted by code |

---

## 1. Post-WWII Industrial And Institutional Legacies

This research vector traces how wartime technical expertise, industrial capacity, and intelligence networks moved into postwar institutional frameworks.

→ **Public packet:** [postwar-institutional-legacies/README.md](postwar-institutional-legacies/README.md)

| Area | Examples |
|------|----------|
| Transfer programs | Operation Paperclip and related postwar technical/intelligence transfer networks |
| Industrial continuity | Defense contractors, aerospace infrastructure, research parks, and institutional lineages |
| Long historical anchors | Earlier institutional patterns, including research atoms reaching back to the Queen Anne era (1702-1714) |
| Method | Entity tracking, lineage mapping, public-source synthesis, cross-era comparison |

**Portfolio value:** Shows the ability to connect deep historical context to present institutional structures without treating modern systems as ahistorical.

**Claim boundary:** This is research synthesis and lineage mapping, not a claim of archival completeness.

---

## 2. Local-First, Sovereign AI Coordination Frameworks

This is the technical research lane that became Willow.

| Topic | Work represented |
|-------|------------------|
| Bi-temporal knowledge systems | Modeling facts across historical time and transaction/update time |
| MCP server architecture | Local tool surfaces for LLMs operating inside development environments |
| Grove / SAFE / Kart | Messaging, app trust, and sandboxed execution patterns |
| LoCoMo-style memory evaluation | Benchmark thinking for long-context retrieval and memory behavior |
| Local inference | Ollama defaults, model routing, LiteLLM experiments, local Postgres/vector storage |

**Portfolio value:** Shows backend infrastructure research in decentralized/local-first AI: data privacy, memory quality, execution boundaries, and systems performance.

**Public anchors:** [Willow systems deep dive](../professional/willow-systems-portfolio.md), [Willow ecosystem inventory](../professional/willow-ecosystem-inventory.md), [The Illusion of Sovereign AI](sociotechnical-ai-sovereignty/README.md).

---

## 3. Tabletop Mechanical Engines And Narrative Generation

This vector treats tabletop systems as rule engines: probability, player agency, narrative state, and mechanical incentives.

→ **Public packet:** [tabletop-mechanical-engines/README.md](tabletop-mechanical-engines/README.md)

| Area | Examples |
|------|----------|
| Gateway Momentum Engine | Proprietary tabletop mechanics framework for strategic narrative generation |
| Campaign systems | Structural work around custom D&D 5e ecosystems, including the Valley of Vander |
| Creature/faction design | Custom stat blocks and factions, including Felfs |
| Method | Balance analysis, mechanical constraint design, emergent narrative modeling |

**Portfolio value:** Demonstrates systems design outside software: rules, incentives, feedback loops, probability, and player-facing complexity.

**Claim boundary:** This lane is best framed as design research and mechanics prototyping, not as a published commercial game line.

---

## 4. Vintage Mechanical Engineering And Industrial Restoration

This vector grounds the portfolio in physical systems, not only software and writing.

→ **Public packet:** [vintage-mechanical-restoration/README.md](vintage-mechanical-restoration/README.md)

| Area | Examples |
|------|----------|
| Vehicles | Vespa and Stella scooters; classic Italian/European two-stroke designs |
| Mechanical focus | Schematics, engine rebuild specifications, design evolution, maintenance methodology |
| Operational context | Small-scale enthusiast engineering, including Blue Smoke Garage |
| Method | Technical reading, parts reasoning, spatial diagnosis, repair documentation |

**Portfolio value:** Shows mechanical sympathy: how systems fail, how tolerances matter, and how documentation connects to real-world repair.

**Claim boundary:** This is hands-on technical research and restoration work, not a formal mechanical engineering credential.

---

## Shared method

Across domains, the pattern is consistent:

1. Build or identify a structured evidence base.
2. Track entities and relationships, not just isolated facts.
3. Separate claims from artifacts.
4. Make uncertainty visible.
5. Translate the research into a usable system, paper, lesson, or portfolio artifact.

That is the through-line connecting the sociotechnical paper, Willow, the education work, and the non-software systems research.

