# Handoff Document: The Accounting Time Machine

## Project Summary

We are rebuilding the "Accounting Origins" educational site with a new structure. The original version (`Accounting_Origins_v1/`) uses sequential "Acts" that build on each other. The new version (`Accounting_Origins_TimeMachine/`) reframes these as standalone "Moments" that visitors can explore in any order—like a time machine where you choose your destination.

---

## Where to Find Things

```
Accounting_Origins/
├── Accounting_Origins_v1/          ← Original site (reference only, don't modify)
│   ├── index.html
│   ├── act-1/                      ← 5 tutorials + welcome + review
│   ├── act-2/                      ← 6 tutorials + welcome + review
│   ├── act-3/                      ← Incomplete (1 tutorial + welcome)
│   └── extras/                     ← Arbitrage exercise
│
└── Accounting_Origins_TimeMachine/ ← New site (active development)
    ├── index.html                  ← Timeline-based home page (done)
    ├── DEVELOPMENT_PLAN.md         ← Full plan with decisions and rationale
    ├── HANDOFF.md                  ← This document
    └── moments/
        ├── before-the-markets/
        │   └── arrival.html        ← Done (needs update for new structure)
        ├── scribes-of-babylon/     ← Empty, ready for content
        └── standard-of-worth/      ← Empty, deferred
```

---

## Core Design Principle

> **Maximize productive friction, minimize unproductive friction.**

Accounting is a complementary cognitive artifact—it reduces cognitive load. To understand why it matters, students need to feel the weight of the problems it solves. But the learning experience itself shouldn't create unnecessary friction.

**Productive friction** (keep): Struggling to find a trading partner, confusion when records don't agree, wrestling with how to compare unlike things.

**Unproductive friction** (eliminate): Remembering complex character names, wondering "why am I here?", unclear navigation.

---

## Key Design Decisions

1. **Accounting connection**: Each Arrival page starts with a clear statement of why this moment matters for understanding accounting.

2. **Character names (Babylon)**: Use names only for recurring characters (the mentor). Everyone else gets titles ("the grain officer," "the inspector").

3. **Story**: Keep the full narrative. It's the vehicle for productive friction.

4. **Suggested path**: Gentle suggestion on home page that moments are chronological, but visitors can jump anywhere.

5. **Arrival structure**: Layered—accounting connection → what you'll experience → historical note → full narrative → ready.

6. **Glossary**: Moment-specific (each moment is self-contained).

7. **Progress tracking**: Defer to future real website with backend.

8. **Experience titles**: Evocative + subtitle (e.g., "The Search — Finding someone who has what you need").

9. **Time estimates**: Use ranges ("10–15 min").

---

## Terminology Changes

| Original (v1) | Time Machine | Notes |
|---------------|--------------|-------|
| Act | Moment | Self-contained destination |
| Tutorial | Experience | Active, immersive |
| Welcome | Arrival | Sets context + accounting connection + historical note |
| Review | Reflection | Within-moment consolidation |
| — | Departure | NEW: Synthesis + Related Moments links |

---

## Current Status

**Done:**
- [x] Home page with timeline navigation
- [x] Before the Markets Arrival page (basic version—needs update for layered structure)
- [x] Historical fiction notes (home page + arrival)
- [x] Evidence badges on moment cards ("Imagined scenario" / "Rich archaeological record")
- [x] Development plan with all decisions
- [x] All design decisions finalized and documented

**Next (Phase 1: Before the Markets):**
1. **Update Arrival page** with new layered structure:
   - Accounting connection (why this matters)
   - What you'll experience (preview)
   - Historical note (already exists, reorder)
   - Full narrative (already exists, reorder)
   - Ready
2. Adapt Experience 1-5 from v1 tutorials (with evocative title + subtitle format)
3. Create Reflection page (from v1 review)
4. Create Departure page (new—synthesis + Related Moments)

**After that (Phase 2: Scribes of Babylon):**
1. Create Arrival page with historical note about cuneiform evidence
2. Simplify character names
3. Adapt Experience 1-6 from v1 tutorials
4. Create Reflection and Departure pages

---

## Adaptation Tasks for Each Experience

When converting a v1 tutorial to a Time Machine experience:

1. Update page title: "Experience N: [Name] — [Subtitle] | [Moment Name]"
2. Replace "Tutorial X.Y" references with "Experience N"
3. Remove "as you learned in the previous tutorial" language
4. Update navigation: Back/Next within moment; "Return to Time Machine" in header
5. Review for cross-moment dependencies—make optional or remove

---

## Accounting Connections (draft text)

**Before the Markets:**
> "Accounting exists because exchange is hard. Before you can understand why records matter, it helps to experience a world without them—where every transaction requires finding partners, negotiating terms, and somehow agreeing on what things are worth. The frictions you'll encounter here are the problems that accounting was invented to solve."

**Scribes of Babylon:**
> "When societies grow beyond what memory can hold, they need records. But records create a new problem: how do you trust information you didn't produce yourself? In Babylon, scribes discovered that the discipline of balance—recording every flow from two perspectives—creates records that verify themselves. This is the foundation of double-entry bookkeeping."

---

## How to Continue

In a new session, just say:

> "Read the handoff document in `Accounting_Origins_TimeMachine/HANDOFF.md` and continue where we left off."

The handoff document will always reflect current status and next steps.

---

## Working Agreement

The handoff document is kept updated as we work. It always reflects:
- Current status (what's done, what's next)
- Any new decisions
- Changes to the plan

---

*Last updated: January 2026*
