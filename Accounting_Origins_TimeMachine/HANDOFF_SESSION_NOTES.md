# Session Handoff Notes

**Date:** January 31, 2026
**Project:** Accounting Origins Time Machine

---

## What Was Accomplished This Session

### 1. Created Deep Dive: "What Makes Money Money?"
**Location:** `moments/nature-of-money/deep-dives/what-makes-money-money.html`

Key insight: Money isn't *just* information. It requires three things:
- **Information** — encodes purchasing power
- **Transferability** — can move between parties
- **Acceptance** — recipients trust it

Linked from Experience 5 (Pure Information) completion screen.

### 2. Adjusted "Money is Information" Language
Softened claims across Nature of Money files to acknowledge that money is more than information:
- arrival.html
- experience-1.html
- experience-5.html
- experience-6.html
- reflection.html
- departure.html

Changed "money IS information technology" to "money CARRIES information" with acknowledgment of transferability and acceptance requirements.

### 3. Planned Scribes of Babylon Moment
Reviewed original Act 2 files in `Accounting_Origins_v1/act-2/` and developed understanding of core concepts:

**Two key insights this Moment teaches:**

1. **Centralization solves coordination** — When departments keep separate records, errors hide at boundaries. Babylon's solution: centralize record-keeping so one scribal office sees all flows.

2. **Discipline of Balance / Unobserved Flows** — When grain goes missing (rats, spoilage), you have two choices:
   - Silent adjustment (erases information)
   - Record as flow to "Losses" (creates analyzable data)

   The discipline of balance = refuse unexplained adjustments; every change must be a named flow.

**Created:** `PROMPT_scribes-of-babylon.md` with full specification

---

## Project Status: Moments

| Moment | Status | Notes |
|--------|--------|-------|
| before-the-markets | ✅ Built | Mesopotamia ~2000 BCE, barter frictions |
| nature-of-money | ✅ Built | Evolution from barley to Bitcoin |
| scribes-of-babylon | 📋 PROMPT ready | ~1800 BCE, centralization + discipline of balance |
| standard-of-worth | 📋 PROMPT exists | ~550 BCE Lydia, why measure in money |
| merchants-books | 📋 PROMPT exists | ~1494 Venice, journal → ledger → trial balance |

---

## Deep Dives Created for Nature of Money

| Deep Dive | Topic |
|-----------|-------|
| what-is-worth.html | Exchange value vs consumption value |
| what-makes-a-standard.html | The stick analogy — quantity must hold still |
| what-makes-money-money.html | Information + transferability + acceptance |

---

## Key Conceptual Clarifications Made

### 1. "Stable money" vs "Stable quantity of money"
Money itself doesn't need to be stable — values fluctuate. The *quantity* of money must be stable for the unit to hold still. Fixed this language throughout Nature of Money.

### 2. The arc from Babylon to Venice
- **Babylon:** Centralization solves coordination (works for command economy)
- **Venice:** Merchants are independent — can't centralize. Solution: internalize coordination within your own books (double-entry as information processing pipeline for a merchant with many shops/agents)

### 3. Pacioli's context
Not about coordinating with other parties — about managing your *own* records at scale when all processing is done by hand. Journal → Ledger → Posting → Trial Balance is an information processing pipeline.

---

## Files Modified This Session

- `moments/nature-of-money/arrival.html` — language adjustments
- `moments/nature-of-money/experience-1.html` — language adjustments
- `moments/nature-of-money/experience-5.html` — added Deep Dive link, language adjustments
- `moments/nature-of-money/experience-6.html` — language adjustments
- `moments/nature-of-money/reflection.html` — language adjustments
- `moments/nature-of-money/departure.html` — language adjustments
- `moments/nature-of-money/deep-dives/what-makes-money-money.html` — **NEW**
- `PROMPT_scribes-of-babylon.md` — **NEW**
- `DEVELOPMENT_STANDARDS.md` — **UPDATED** (added Rabbit Holes section)
- `HANDOFF_SESSION_NOTES.md` — **NEW** (this file)

---

## New Feature: Rabbit Holes

Added Rabbit Holes to DEVELOPMENT_STANDARDS.md — short (1-3 min) optional asides that appear as modal overlays. Distinct from Deep Dives (5-15 min separate pages).

| Feature | Rabbit Hole | Deep Dive |
|---------|-------------|-----------|
| Duration | 1-3 min | 5-15 min |
| Presentation | Modal overlay | Separate page |
| Flow | Stays in experience | Navigates away |
| Use for | Quick tangents, definitions | Extended explorations |

Includes:
- RabbitHoleButton component (dashed purple border)
- RabbitHoleModal component
- Rabbit Hole Counter in header (🐰 2/5)
- Rabbit Hole List Modal
- playRabbitHoleSound() function
- Sound toggle in header

---

## Next Steps

1. **Build Scribes of Babylon Moment** using `PROMPT_scribes-of-babylon.md`
   - Start with arrival.html
   - Adapt experiences from Act 2 source files
   - Create the "What Loss Patterns Reveal" Deep Dive
   - Consider Rabbit Holes for historical tangents (Hammurabi, cuneiform, etc.)

2. **Build Standard of Worth Moment** using existing PROMPT

3. **Build Merchant's Books Moment** using existing PROMPT

---

## Important Context for Future Sessions

- User is Rick (rick.antle@yale.edu)
- Project uses React 18 via CDN, no build step
- Follow DEVELOPMENT_STANDARDS.md exactly
- Original v1 files use Tailwind; new files use inline styles with standard palette
- Three-strike question system, sound feedback, Enter key submission are mandatory
- Deep Dives are optional enrichment (purple color #7c3aed)
- Placeholder text must be generic ("Your answer...") — never reveal answer format
