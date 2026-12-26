# Continuation Prompt — Accounting Origins Time Machine

**Copy everything below this line into a new session to continue.**

---

## Project Overview

I'm building the **Accounting Origins Time Machine**, an educational web application that teaches accounting history through interactive "Moments" — immersive, self-contained experiences set in different historical periods. The user is **Rick (rick.antle@yale.edu)**, a Yale accounting professor.

The project lives at: `Accounting_Origins/Accounting_Origins_TimeMachine/`

There is also an older `Accounting_Origins_v1/` folder (reference only, don't modify).

## Architecture

- **Single-file HTML apps** using React 18 + Babel standalone (no build step)
- **No framework, no bundler** — each `.html` file is self-contained
- Fonts: Cormorant Garamond (narrative), Source Sans 3 (UI)
- Color palette: Yale blue (#00356b), sand/earth tones, gold accent (#c9a227)
- Three-strike question system with sound feedback
- Mobile and Desktop variants for experience pages (e.g., `experience-1.html` + `experience-1-desktop.html`)
- Device routing via `localStorage.getItem('timeMachineDevice')` — set on each moment's arrival page

## Critical Technical Pattern

**Phase content must be plain JSX variables (`const xPhaseJSX = (...)`), NOT inner component functions.** Inner components cause React to remount on state change, destroying input focus. This was a hard-won lesson.

**Unicode in JSX**: `\u2014` renders literally in JSX text. Must use `{"\u2014"}` expressions.

**Navigation between pages**: Always check localStorage for device preference:
```jsx
onClick={(e) => { e.preventDefault(); const d = localStorage.getItem('timeMachineDevice'); window.location.href = d === 'desktop' ? '...-desktop.html' : '....html'; }}
```

## File Structure

```
Accounting_Origins_TimeMachine/
├── index.html                          # Timeline-based home page
├── DEVELOPMENT_PLAN.md                 # Planning and decisions
├── DEVELOPMENT_STANDARDS.md            # Full standards (READ THIS FIRST for any new work)
├── HANDOFF.md                          # Original handoff doc
├── HANDOFF_SESSION_NOTES.md            # Session notes
├── PROMPT_scribes-of-babylon-revised.md # Content spec for Scribes moment
├── PROMPT_losses-that-teach.md
├── PROMPT_merchants-books.md
├── PROMPT_nature-of-money.md
├── PROMPT_standard-of-worth.md
└── moments/
    ├── before-the-markets/             # ✅ Complete (Mesopotamia ~2000 BCE, barter frictions)
    │   ├── arrival.html, experience-1 through 4, reflection, departure
    │   └── deep-dives/
    ├── nature-of-money/                # ✅ Complete (Evolution from barley to Bitcoin)
    │   ├── arrival.html, experience-1 through 6, reflection, departure
    │   └── deep-dives/
    ├── scribes-of-babylon/             # ✅ Complete (Babylon ~1800 BCE, centralized records)
    │   ├── arrival.html                # Plain HTML, device selection, two artifact images
    │   ├── experience-1.html           # Mobile: The Scribe's Craft
    │   ├── experience-1-desktop.html   # Desktop variant
    │   ├── experience-2.html           # Mobile: Tablets That Speak with One Voice (coordinated records)
    │   ├── experience-2-desktop.html   # Desktop variant
    │   ├── experience-3.html           # Mobile: The Discipline of Balance (losses tablet)
    │   ├── experience-3-desktop.html   # Desktop variant
    │   ├── reflection.html             # React app, progressive reveal of 3 insight cards
    │   └── departure.html              # Plain HTML synthesis + related moments
    ├── losses-that-teach/              # ✅ Complete
    │   ├── arrival.html, experience-1 through 4, reflection, departure
    │   └── deep-dive-loss-patterns.html
    ├── merchants-books/                # ✅ Complete (Venice ~1494, journal → ledger → trial balance)
    │   ├── arrival.html, experience-1 through 5, reflection, departure
    │   └── deep-dives/
    └── standard-of-worth/              # ✅ Complete (Lydia ~550 BCE)
        ├── arrival.html, experience-1 through 5, reflection, departure
```

## Conceptual Accuracy — Critical Points (established through iterative correction)

These conceptual points were carefully refined over multiple rounds of discussion. They are essential to get right:

1. **A single tablet does NOT verify itself.** It simply tracks flows (in and out). Verification only happens when you *combine* records — comparing what one department distributed against what another received.

2. **A single tablet does NOT imply a balance.** Balance only emerges when you combine multiple tablets. A single tablet just records what came in and what went out.

3. **The system has a conservation property per transaction** (one event, two records), but **the whole system doesn't balance as a single equation** until you invent equity or net asset accounts to close the books. That refinement takes centuries.

4. **This IS the beginning of double-entry bookkeeping**, even though incomplete. Don't overcorrect and call it merely a "precursor" or "ingredient." Use language like "where double-entry begins" and "the beginning of what modern accountants call double-entry bookkeeping."

These points are reflected in the current language across reflection.html, departure.html, experience-2.html, and experience-2-desktop.html.

## Artifact Images Currently In Use

All pages in `scribes-of-babylon/` have real cuneiform tablet photographs:

| Image | Source | License | Used In |
|-------|--------|---------|---------|
| Barley & emmer distribution (DP297601) | Met Museum | CC0 | arrival.html (hero), experience-2.html/desktop, departure.html |
| Malt & barley groats (DP293251) | Met Museum | CC0 | experience-1.html/desktop |
| Malt & barley groats view 2 (DP293245) | Met Museum | CC0 | reflection.html |
| Promissory note for barley/wheat (ME86_11_386) | Met Museum | CC0 | experience-3.html/desktop |
| Room 55 British Museum display | Mujtaba Chohan | CC BY-SA 4.0 | arrival.html (historical note) |

Wikimedia Commons thumbnail URL pattern:
`https://upload.wikimedia.org/wikipedia/commons/thumb/HASH[0]/HASH[0:2]/FILENAME/WIDTHpx-FILENAME`
where HASH is MD5 of the exact filename.

## Last Completed Work

- Added real artifact photographs to ALL scribes-of-babylon pages
- Found Room 55 British Museum display photo for arrival page
- Three rounds of conceptual accuracy corrections (see above)
- Fixed navigation routing bugs in desktop variants
- Fixed CSS bugs in departure.html (JSX syntax in plain HTML)

## Pending / Unresolved

**Archaeologist excavation photos**: Rick asked for photos of archaeologists uncovering storehouses of cuneiform tablets. I searched extensively for freely-licensed photos from the Ebla archive discovery (1974-75, ~20,000 tablets found by Paolo Matthiae), Sippar temple library (1985-86, 800 tablets found in situ on shelves by Walid al-Jadir), and Nippur excavations. No suitable CC0/public domain excavation photographs were found on Wikimedia Commons. The Wikimedia categories `Category:Ebla tablets` and `Category:Clay tablets` exist but couldn't be fully browsed. This task remains open — Rick may want to revisit it or may have moved on.

## Key Reference Documents

Before doing any new work, read:
1. `DEVELOPMENT_STANDARDS.md` — Full technical standards, color palette, component patterns
2. `PROMPT_scribes-of-babylon-revised.md` — Content specification for the Scribes moment
3. The relevant experience files themselves (they're large: 800-940 lines each)

## Design System Quick Reference

- Desktop: 1100px maxWidth, 32px 40px padding
- Mobile: 720px maxWidth
- Narrative font: `'Cormorant Garamond', serif` at 18-20px, line-height 1.8
- UI font: `'Source Sans 3', sans-serif`
- Tablet background: #c4a574 (clay), header: #e8dcc8 (clayLight)
- Success: #22c55e, Warning: #f59e0b
- Deep Dives / Rabbit Holes: purple #7c3aed

Please read the HANDOFF.md and DEVELOPMENT_STANDARDS.md files to get oriented, then ask me what I'd like to work on.
