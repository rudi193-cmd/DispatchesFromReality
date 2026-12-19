# A Research Runtime: the plan

**Status: a plan, not built.** This page names the parts, says which exist today and where, and lists the open steps. Nothing here runs yet.

The idea is the one [Osier](https://github.com/rudi193-cmd/osier) is for work: [Willow](https://github.com/willow-memory/Willow) as a particular kind of user runs it. Osier is Willow for an organisation, a pinned engine with a policy on top and a runtime that answers from what the install holds. This would be Willow for research: a packet's sources held, a stack that asks them, and every line of the paper a sourced card a reader can check. The runtime itself would not be written here; this repo points at the engine by a pin and keeps what a packet needs.

---

## The parts

| Part | What it is | Exists today | Open |
|------|------------|--------------|------|
| **Sources held by hash** | Every work a packet cites is kept, or named as not kept, with its SHA-256; paywalled works by hash only, never committed | [SOIL-PHYS-001](soil-phys-001/README.md): its [KEPT.md](soil-phys-001/KEPT.md) and the willow stack's catalog, made with Willow's `almanac-keep` | The same table for every packet, in one shape |
| **A stack that asks them** | A Willow box over the held sources, asked the paper's questions; what it finds and fails to find is evidence | [soil-phys-001/willow](soil-phys-001/willow/README.md), [before-the-minutes/willow](before-the-minutes/willow/README.md), [fever-chart-in-bursts/willow](fever-chart-in-bursts/willow/README.md), each a `stack.md` and a build script | One way to make and rerun a packet's stack, by the runtime, not a script per packet |
| **Every line a card** | Each claim a [Jeles](https://github.com/hornbook-knowledge/Jeles) nugget: question, answer, sources, who verified it and when, its rung on Jeles's ladder (verified, corroborated, institutional, unverified), marked measured, reading or heard | soil-phys-001's SOURCE lines as Jeles nuggets, in its willow stack; [A Checker in the Loop](checker-in-the-loop/README.md) marks every line measured, reading or heard, in prose | Decide how measured, reading and heard sit on Jeles's rungs; make the cards from a draft rather than by hand |
| **A data folder per packet** | `research/<topic>/data/`, with a README naming each file: source, licence, how it was made, SHA-256 | [checker-in-the-loop/data](checker-in-the-loop/data/README.md), empty until the competitions' deadlines | Hold each file to its listed hash in the check |
| **The engine, pinned** | Willow, or Osier on Willow, named by commit, run from a copy of that commit, as Osier and the Model Context Provider already do with `willow.pin.json` | Not here yet; each packet's stack names the Willow it was built with in its own README | A pin file here, and one command that checks it |

The check holds what it can see today: every data folder has its README, and every file in it is named there ([AGENTS.md](../AGENTS.md)).

---

## Why

A paper here is only as good as the check behind each line. The [checker-in-the-loop](checker-in-the-loop/README.md) packet is the argument for it in numbers: advice moved a weak model not at all, and a check at the moment of action did. A research runtime is that idea applied to writing: a line can't be marked measured unless a card says what measured it, and a card can't stand unless its source is held.

---

## Open steps, in order

1. Pin the engine: `willow.pin.json` here, or Osier's pin, and say which.
2. One shape for the sources table, from soil-phys-001's KEPT.md.
3. The cards: map measured, reading and heard onto Jeles's rungs, and make a packet's cards from its draft.
4. The check: hold data files to their hashes, and each card to a held source.
5. One command that rebuilds a packet's stack and cards from the pin.

Each step is the owner's to start; nothing above is decided past this page.
