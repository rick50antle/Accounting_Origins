# The Accounting Time Machine — Development Plan

## Overview

This document outlines the work needed to bring the Time Machine version of Accounting Origins to parity with the original sequential version (v1), while adapting it for the new standalone, "choose your own destination" structure.

---

## Core Design Principle

> **Maximize productive friction, minimize unproductive friction.**

Accounting exists as a complementary cognitive artifact—it helps reduce the cognitive load of tracking value, verifying information, and making decisions. To understand *why* accounting matters, students need to feel the weight of the problems it solves.

But the learning experience itself shouldn't create unnecessary cognitive load. Every piece of friction should serve the learning goal.

**Productive cognitive load** (keep and emphasize):
- Feeling the frustration of searching for a trading partner
- Experiencing the confusion when records don't agree
- Wrestling with how to compare unlike things
- The struggle that makes the solution meaningful

**Unproductive cognitive load** (minimize or eliminate):
- Remembering complex character names
- Wondering "why am I doing this?"
- Navigating unclear UI or instructions
- Tracking cross-references to content in other moments

---

## Design Decisions

The following decisions have been made based on student feedback and pedagogical goals:

### 1. Accounting Connection
**Decision:** Add a "Why This Matters for Accounting" section to each Arrival page, AND reframe the moment descriptions on the home page to explicitly state the accounting concept each moment illuminates.

**Rationale:** Reduces the unproductive friction of "why am I here?" so students can focus on the productive friction of the problems themselves.

### 2. Character Names (Babylon)
**Decision:** Use a mix approach. Names for recurring characters who appear across multiple experiences (the mentor, perhaps one other key figure). Titles/roles for everyone else ("the grain officer," "the soldier," "the inspector").

**Rationale:** Names create connection to major characters; titles reduce cognitive noise for minor ones.

### 3. Story and Narrative
**Decision:** Keep the full narrative. The story is the vehicle for productive cognitive load—it makes the problems *felt* rather than just described.

**Rationale:** The immersive experience is the pedagogy. Cutting the story would remove the mechanism by which students experience the friction that accounting solves.

### 4. Suggested Path
**Decision:** Add a gentle suggestion on the home page: "Not sure where to start? The moments are ordered chronologically—earlier ones set up the problems that later ones solve. But feel free to jump to whatever intrigues you."

**Rationale:** Provides guidance for uncertain students without making sequential navigation feel mandatory.

### 5. Arrival Page Structure
**Decision:** Use a layered structure:
1. **Accounting Connection** — Why this moment matters for understanding accounting (2-3 sentences)
2. **What You'll Experience** — Brief preview of what you'll do
3. **Historical Note** — What's known vs. imagined
4. **Full Narrative Immersion** — The scene-setting story
5. **Ready** — Transition to first Experience

**Rationale:** Front-loads the "why" for goal-oriented learners while preserving the full narrative for immersion.

---

## Structural Changes from v1

| v1 Concept | Time Machine Concept | Notes |
|------------|---------------------|-------|
| Act | Moment | Each is a self-contained destination |
| Tutorial | Experience | Active, immersive terminology |
| Welcome | Arrival | Sets context + accounting connection + historical note |
| Review | Reflection | Within-moment consolidation |
| — | Departure | NEW: Synthesis + Related Moments |
| Sequential navigation | Return to Time Machine | No assumed order |

---

## Moments to Develop

### 1. Before the Markets (~3500 BCE)
**Status:** Arrival page complete (needs update for new structure). Experiences and Reflection/Departure needed.

**Evidence level:** Imagined scenario (pre-literate period)

**Accounting connection:** "Accounting exists because exchange is hard. Before you can understand why records matter, it helps to experience a world without them—where every transaction requires finding partners, negotiating terms, and somehow agreeing on what things are worth. The frictions you'll encounter here are the problems that accounting was invented to solve."

**Files to create:**
- [x] `arrival.html` — Done (needs update for layered structure)
- [ ] `experience-1.html` — The Search (adapt from tutorial-1-1.html)
- [ ] `experience-2.html` — The Negotiation (adapt from tutorial-1-2.html)
- [ ] `experience-3.html` — The Marketplace (adapt from tutorial-1-3.html)
- [ ] `experience-4.html` — The Common Standard (adapt from tutorial-1-4.html)
- [ ] `experience-5.html` — The Bountiful Harvest (adapt from tutorial-1-5.html)
- [ ] `reflection.html` — Within-moment review (adapt from act-1-review.html)
- [ ] `departure.html` — Synthesis + Related Moments (new)

**Adaptation tasks for each Experience:**
1. Update page title to "Experience N: [Name] | Before the Markets"
2. Replace "Tutorial X.Y" references with "Experience N"
3. Remove "as you learned in the previous tutorial" language
4. Update navigation: "Back" goes to previous Experience or Arrival; "Next" goes to next Experience or Reflection
5. Add "Return to Time Machine" option in header
6. Review for any cross-moment dependencies and make them optional references

---

### 2. The Scribes of Babylon (~1800 BCE)
**Status:** Not started. Folder exists.

**Evidence level:** Rich archaeological record (500,000+ cuneiform tablets)

**Accounting connection:** "When societies grow beyond what memory can hold, they need records. But records create a new problem: how do you trust information you didn't produce yourself? In Babylon, scribes discovered that the discipline of balance—recording every flow from two perspectives—creates records that verify themselves. This is the foundation of double-entry bookkeeping."

**Character naming:**
- **Named:** The Head Scribe (mentor) — simplify from Nabu-rimanni to something shorter, perhaps just "Master Nabu" or use title only
- **Titled:** grain officer, inspector, soldier, temple administrator, etc.

**Files to create:**
- [ ] `arrival.html` — Adapt from act-2-welcome.html + accounting connection + historical note
- [ ] `experience-1.html` — The Scribe's Craft (adapt from tutorial-2-1.html)
- [ ] `experience-2.html` — Inconsistent Reports (adapt from tutorial-2-2.html)
- [ ] `experience-3.html` — The Investigation (adapt from tutorial-2-3.html)
- [ ] `experience-4.html` — Tablets That Speak with One Voice (adapt from tutorial-2-4.html)
- [ ] `experience-5.html` — The Discipline of Balance (adapt from tutorial-2-5.html)
- [ ] `experience-6.html` — Promises and Payments (adapt from tutorial-2-6.html)
- [ ] `reflection.html` — Within-moment review (adapt from act-2-review.html)
- [ ] `departure.html` — Synthesis + Related Moments (new)

**Historical note content:**
- Over 500,000 cuneiform tablets have been found from ancient Mesopotamia
- Writing was invented ~3200 BCE specifically for accounting purposes
- Many tablets are administrative records: wages, receipts, inventories, contracts
- We know a great deal about how Babylonian record-keeping worked
- The specific scenarios and characters are imagined, but grounded in what these records tell us

---

### 3. A Standard of Worth (~550 BCE)
**Status:** Placeholder only. Content incomplete in v1.

**Evidence level:** Moderate (coins survive, some written records)

**Files to create:** Deferred until v1 content is more developed.

---

## Departure Page Template

Each Departure page should include:

1. **What You Witnessed** — 2-3 paragraph synthesis of the key insight from this moment
2. **Why It Matters** — Brief connection to modern accounting
3. **Related Moments** — Optional links to other moments that connect thematically:
   - Before the Markets → Scribes of Babylon: "See how writing and the discipline of balance solved the information problems you encountered"
   - Scribes of Babylon → Before the Markets: "Experience the world before records existed—the problems that made writing necessary"
4. **Return to Time Machine** — Primary call to action

---

## Navigation Pattern

```
[Time Machine Home]
       ↓
   [Arrival]
       ↓
 [Experience 1] → [Experience 2] → ... → [Experience N]
       ↓
  [Reflection]
       ↓
  [Departure] → [Related Moments] or [Time Machine Home]
```

Every page includes a "Return to Time Machine" link in the header.

---

## Home Page Updates Needed

1. Add gentle path suggestion: "Not sure where to start? The moments are ordered chronologically—earlier ones set up the problems that later ones solve. But feel free to jump to whatever intrigues you."

2. Reframe moment descriptions to be explicit about accounting concepts:
   - **Before the Markets:** Currently focuses on the scenario. Add: "Discover why exchange is costly without institutions—the problems that accounting was invented to solve."
   - **Scribes of Babylon:** Currently focuses on records disagreeing. Add: "Learn how the discipline of balance creates records that verify themselves—the foundation of double-entry bookkeeping."

---

## Shared Components

Consider extracting these into a shared CSS/JS file:
- Color variables and typography
- Navigation header component
- Progress indicators
- Glossary modal
- Historical note styling
- Accounting connection styling

For now, keep everything self-contained in each HTML file (matching v1 approach), but structure the code so extraction is easy later.

---

## File Naming Convention

```
moments/
├── before-the-markets/
│   ├── arrival.html
│   ├── experience-1.html
│   ├── experience-2.html
│   ├── experience-3.html
│   ├── experience-4.html
│   ├── experience-5.html
│   ├── reflection.html
│   └── departure.html
├── scribes-of-babylon/
│   ├── arrival.html
│   ├── experience-1.html
│   ├── ... (6 experiences)
│   ├── reflection.html
│   └── departure.html
└── standard-of-worth/
    └── (coming later)
```

---

## Work Sequence

### Phase 1: Before the Markets (Complete the Moment)
1. Update Arrival page with new layered structure (accounting connection first)
2. Adapt Experience 1-5 from v1 tutorials
3. Adapt Reflection from v1 review
4. Create Departure page
5. Test full flow from Arrival through Departure

### Phase 2: Scribes of Babylon
1. Create Arrival page with accounting connection + historical note about cuneiform evidence
2. Simplify character names per naming decision
3. Adapt Experience 1-6 from v1 tutorials
4. Adapt Reflection from v1 review
5. Create Departure page with Related Moments links
6. Test full flow

### Phase 3: Cross-linking and Polish
1. Add Related Moments links to both Departure pages
2. Update home page with path suggestion and reframed descriptions
3. Review all navigation for consistency
4. Test complete user journeys

### Phase 4: Supporting Materials
1. Decide whether to include arbitrage exercise (Extras)
2. Decide whether to include value-language-guide
3. Create any additional supporting content

---

## Resolved Questions

1. **Glossary approach:**
   - **Decision:** Moment-specific glossaries
   - **Rationale:** Fits the standalone philosophy. Each moment is self-contained. If a term appears in multiple moments, we ensure definitions are consistent, but we're not building an encyclopedia.

2. **Progress persistence:**
   - **Decision:** Defer to real website; keep simple for now
   - **Rationale:** For a GitHub-hosted static site, proper progress tracking requires either localStorage (fragile, doesn't sync) or a backend (complexity). When the site moves to a real hosted platform with user accounts, we can build rich analytics: time spent per experience, where students struggle, drop-off points, answer patterns, A/B testing, and correlation with course outcomes. For now, simplicity means faster development and no technical debt from half-solutions.

3. **Experience titles:**
   - **Decision:** Evocative name + descriptive subtitle
   - **Example:** "Experience 1: The Search — Finding someone who has what you need"
   - **Rationale:** The evocative name preserves narrative feel; the subtitle reduces "what am I about to do?" friction. Consistent with the design principle—a small investment that reduces unproductive friction.

4. **Time estimates:**
   - **Decision:** Use ranges (e.g., "10–15 min")
   - **Rationale:** Sets expectations without false precision. Reduces pressure while still helping students plan.

---

## Done

- [x] Home page with timeline navigation
- [x] "Before the Markets" Arrival page (basic version)
- [x] Historical fiction notes (home page + arrival)
- [x] Evidence badges on moment cards
- [x] Basic folder structure
- [x] Core design principle established
- [x] Key design decisions made

---

*Last updated: January 2026*
