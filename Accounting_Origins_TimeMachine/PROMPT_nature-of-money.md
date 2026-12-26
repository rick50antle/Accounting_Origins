# Task: Develop "The Nature of Money" Moment for the Accounting Time Machine

## Project Context

The Accounting Time Machine is an interactive educational experience teaching accounting concepts through historical "Moments." Each Moment is a self-contained set of Experiences (interactive tutorials) with an Arrival page, 4-6 Experiences, a Reflection page, and a Departure page.

**Location:** `Accounting_Origins_TimeMachine/`

**Read first:**
- `DEVELOPMENT_STANDARDS.md` — Technical requirements, color palette, component patterns, Enter key submission requirement
- `moments/before-the-markets/` — Reference implementation for structure and style
- `moments/before-the-markets/experience-5.html` — Content about barley as unstable numeraire (starting point for Experience 1)

## The Concept: Money Is Information

This Moment explores how money evolved as an **information technology** — a way to encode economic value so it can travel across time and space without loss.

**Core thesis:** Every improvement in money (barley → silver → coin → paper → digital) reduces information friction. Money's properties aren't arbitrary — they determine how well it carries information.

## Suggested Arc

### Experience 1: The Unstable Standard
- Adapt content from existing `experience-5.html` (The Bountiful Harvest)
- Barley works for comparison but fails as a store of value
- When harvests vary, the "measuring stick" changes length
- Problem: You need something that holds still

### Experience 2: Properties of Good Money
- What makes something work as money?
- Physical: Durable, portable, divisible, fungible
- Supply: Scarce, stable supply, hard to counterfeit
- Usability: Recognizable, verifiable, acceptable, low storage cost
- Interactive: Evaluate different commodities against these criteria

### Experience 3: The Metals
- Silver and gold solve the stability problem
- Slow to mine = stable supply
- Don't rot = information persists across time
- Dense = portable (information travels across space)
- Divisible and fungible = standardized units

### Experience 4: Separating Information from Substance
- Coins: stamped value (information) on metal (substance)
- Paper money: information references metal stored elsewhere
- The abstraction begins — trust becomes crucial
- "Is the gold really there?"

### Experience 5: Pure Information
- Fiat money: backed by institutional trust, not metal
- Digital money: entries in ledgers
- Cryptocurrency: distributed ledger — money IS the record
- The information has become the thing itself

### Experience 6: The Connection to Accounting
- Money and accounting are twins
- Both encode economic information
- Both require trust and verification
- Ledgers (accounting) and currency (money) evolved together

## The Information Lens

Frame each property of money as an information quality:

| Property | Information Function |
|----------|---------------------|
| Durable | Information persists across time |
| Portable | Information travels across space |
| Divisible | Information scales to any transaction size |
| Fungible | Information is standardized (no ambiguity) |
| Stable supply | The unit of measure holds still |
| Verifiable | Information can be authenticated |
| Acceptable | Shared protocol for encoding/decoding |

## Properties of Good Money (Reference)

### Physical Properties
- **Durable** — Doesn't rot, rust, or decay (barley fails; gold excels)
- **Portable** — High value-to-weight ratio (cattle fail; gold okay; digital perfect)
- **Divisible** — Can split into smaller units without losing proportional value (gold yes; diamonds no; digital infinitely)
- **Fungible** — One unit identical to another (gold yes; cattle no; each cow is different)

### Supply Properties
- **Scarce** — Limited enough to hold value (air fails)
- **Stable supply** — Doesn't flood the market unpredictably (barley fails; gold slow to mine; Bitcoin capped)
- **Hard to counterfeit** — Can't easily create fake units (gold has density; crypto has cryptography)

### Usability Properties
- **Recognizable/Verifiable** — Easy to confirm it's genuine (gold has weight/color; bills have security features)
- **Acceptable** — Others will take it (network effect / coordination)
- **Low storage cost** — Cheap to hold over time (grain needs silos; gold is dense; digital is near-zero)

## Technical Requirements

- React 18 via CDN (no build step)
- Follow `DEVELOPMENT_STANDARDS.md` exactly
- Three-strike question system with sound feedback
- Enter key submission on all text inputs (REQUIRED)
- Dev mode via triple-click on title
- Mobile responsive (test at 320px)

## Deliverables

1. Create `moments/nature-of-money/` folder
2. `arrival.html` — Accounting connection + what you'll experience + historical note
3. `experience-1.html` through `experience-6.html`
4. `reflection.html` — Synthesis of learnings
5. `departure.html` — Connection to other Moments

## Tone

- Experience-first: Let learners discover concepts before naming them
- Historical grounding but acknowledge what's imagined vs. documented
- Plain language: "what X can command" not "the value of X"
- The goal is insight, not memorization

## Notes

- This Moment was split from "Before the Markets" — the numeraire instability content (Experience 5) became the seed for this broader exploration
- The "money is information" framing connects to the overall Time Machine theme: accounting exists to solve information problems
