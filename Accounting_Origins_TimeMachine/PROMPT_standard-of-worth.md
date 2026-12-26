# Task: Develop "A Standard of Worth" Moment for the Accounting Time Machine

## Project Context

The Accounting Time Machine is an interactive educational experience teaching accounting concepts through historical "Moments." Each Moment is a self-contained set of Experiences (interactive tutorials) with an Arrival page, 4–6 Experiences, a Reflection page, and a Departure page.

**Location:** `Accounting_Origins_TimeMachine/moments/standard-of-worth/`

**Read first:**
- `DEVELOPMENT_STANDARDS.md` — Technical requirements, color palette, component patterns, Enter key submission requirement
- `moments/before-the-markets/arrival.html` — Reference implementation for arrival page structure
- `moments/before-the-markets/experience-1.html` — Reference implementation for experience pages
- `index.html` (lines 89–98) — Core pedagogical goal and context from home page

## The Moment: A Standard of Worth

### Historical Context

**Time:** ~550 BCE
**Place:** Sardis, capital of Lydia (modern-day western Turkey)
**The Setting:** A crossroads of Greek and Persian trade, where merchants encounter a fundamental economic problem: comparing value across time and goods.

#### What's Documented

- **Lydian coinage:** King Croesus (ca. 595–546 BCE) is credited with minting the world's first official coins around 600 BCE. Early coins were crude lumps of electrum (gold-silver alloy) stamped with official marks.
- **Archaeological evidence:** Over 500 coins from this period have been found. They represent the state's attempt to standardize unit of account and medium of exchange.
- **Greek adoption:** By 550 BCE, Greek city-states were beginning to mint their own coins, suggesting the technology had proven valuable.
- **Babylon and beyond:** Records of cuneiform trade show merchants in ancient Near East using silver bullion by weight as a medium of exchange before coinage appeared.
- **Croesus's wealth:** Ancient sources (Herodotus) describe Croesus as fabulously wealthy, largely because he controlled the gold sources and early coinage gave him enormous economic power.

#### What's Imagined

- The specific merchant household and characters are invented.
- The detailed conversations and market interactions are constructed.
- We have no written records of traders' actual thoughts or daily negotiations from this period.
- The "problem discovery" sequence is pedagogically designed, not historically documented.

#### Why This Scenario Works

The *problems* are real and documented in the archaeological record:
- Pre-monetary societies **did** struggle with comparing value across different goods and times.
- The invention of coined money **did** solve specific information problems that prior systems (barter, debt records, commodity standards) struggled with.
- Sardis **was** a crucial trade hub where the practical need for standardization would have been acute.
- By framing this as a thought experiment in historical costume, we expose the real frictions that accounting evolved to solve.

---

## Core Pedagogical Goal

**Central Question:** "Why do we measure everything in money?"

**The Problem:** Quantities alone don't capture worth. The same quantity of barley commands vastly different prices after drought versus after harvest. Without a stable unit of account, merchants cannot compare value across time or make informed decisions about trade.

**The Insight:** Money is not primarily a medium of exchange (it solves that, but not exclusively). Money is an **information technology**—it encodes value in a standardized, portable, durable form so that economic information can be compared, stored, and communicated reliably.

**Connection to Accounting:** Accounting measures economic activity in monetary units because:
- Money creates a **common denominator** for diverse assets and liabilities
- Monetary measurement creates **comparable records** that can be aggregated and analyzed
- Money's properties (durability, divisibility, fungibility) ensure that **records remain accurate** across time
- A single monetary unit allows a single **unified record** (the balance sheet, income statement) where all phenomena are expressed in the same language

**The Broader Arc:**
1. Quantities work fine for exchange but fail as a basis for comparison and memory.
2. Money succeeds because of specific physical and social properties.
3. Those same properties make money ideal for accounting.
4. Understanding money's role as information clarifies why accounting exists and why it's structured the way it is.

---

## Suggested Experience Arc (5 experiences)

### Experience 1: The Barley Problem (Quantities Fail)
**Time estimate:** 12–15 minutes

**Narrative Setup:**
- You are an apprentice scribe in a wealthy merchant house in Sardis.
- Your merchant employer keeps careful records of quantities: 100 baskets of barley in storage. You also know they received 30 baskets of wool from a recent trade.
- The problem: your employer asks you to compare the wealth in storage this year to last year. You have quantities (100 baskets barley + 30 baskets wool) but no way to say whether this is more or less valuable than last year's mix (120 baskets barley + 20 baskets wool).

**Core Experiences:**
1. **The Variability Problem:** Show students a price table for barley across the seasons/years (wet season: 1 barley = 2 copper units; dry season: 1 barley = 8 copper units; after harvest: 1 barley = 0.5 copper units). Ask: "If we measured wealth in barley, why does its value change so dramatically? What does that do to your records?"

   *Question:* "Explain in your own words why recording '100 baskets of barley' doesn't tell your employer whether they're richer or poorer than last year."
   - Evaluator: Accepts answers that mention: harvest timing, price changes, can't compare to other goods, doesn't know what it's worth in real terms.
   - Hint 1 (wrong): "Think about when harvests happen and how that affects supply."
   - Hint 2 (wrong): "If barley's value changes, what does that mean for your ledger?"

2. **The Comparison Problem:** Show two inventory snapshots:
   - Year 1: 150 baskets barley, 10 bolts of linen
   - Year 2: 80 baskets barley, 25 bolts of linen

   Ask: "Is the merchant richer or poorer? How would you decide?"

   *Question:* "Without a common measure, how do you compare 80 baskets + 25 bolts to 150 baskets + 10 bolts?"
   - Evaluator: Accepts: "You can't without knowing relative prices," "You need a way to express both in the same unit," "You'd need to know what each is worth."
   - Hint 1: "You have two different kinds of goods. What would let you compare them?"
   - Hint 2: "Think about a measure that could apply to both barley and linen..."

3. **The Memory Problem:** Show a scenario: "Three years ago, your merchant bought wool at 20 baskets of barley per bolt. Last year, it cost 30 baskets per bolt. This year it costs 50 baskets per bolt. Is wool getting more scarce, or is barley getting cheaper? Should they stop trading in wool?"

   *Question:* "How would you figure out whether wool's actual value is changing or if it's just barley's value that's changing?"
   - Evaluator: Accepts: "You'd need a third measure to check," "You need something stable to measure against," "Without a standard, you can't tell."
   - Hint 1: "When you have two things changing, how do you know which one is really moving?"
   - Hint 2: "You'd need a third measure that stays still..."

**Insight Panel (after Experience 1):**
> Your employer nods thoughtfully at your complaint. "You're right. Barley is a terrible measure of wealth—it spoils, its value shifts with the harvest, and everyone has different amounts. What we need is something that holds its value year after year. Something that everyone agrees on. Something that can be divided, compared, and stored without rotting away."

---

### Experience 2: Properties of Good Money
**Time estimate:** 10–12 minutes

**Narrative Setup:**
- Your employer travels to Sardis's marketplace and points out the various commodities traders use to settle accounts: barley, wool, olive oil, silver ingots, copper pieces, even bolts of fine linen.
- She asks you: "Why might some of these work better as a standard than others?"

**Core Experiences:**

1. **Evaluating Commodities:** Present six commodities in a table with scenarios:
   - Barley: spoils within a year, price varies by season, hard to compare small amounts
   - Wool: durable, varies in quality by source, fungible once cleaned
   - Olive oil: liquid, easy to spill, goes rancid over months
   - Silver ingots: dense, requires scales to verify, doesn't spoil, can be divided
   - Copper pieces: corrosive in salt air, small value units, can rust
   - Linen bolts: varies in length and quality, durable, valuable but not divisible

   *Question 1 (Two-choice):* "A merchant wants to store their wealth and retrieve it next year unchanged. Which commodity is most reliable for that?"
   - Option A: Barley (spoils) / Option B: Silver (doesn't spoil)
   - Correct: Silver
   - Hint 1: "What happens to barley in storage over a year?"
   - Hint 2: "Metals don't rot or decay like organic goods do."

2. **The Divisibility Test:** "Your employer wants to sell 2 baskets of barley but only buy 0.3 bolts of linen in return. Can they do that?"

   *Question 2 (Text):* "Why is divisibility important for money? Give an example."
   - Evaluator: Accepts answers that show you understand splitting a unit: "So you can buy different amounts without wasting value," "You can't cut a bolt of linen into thirds easily but you could divide silver," "You need small units for small purchases."
   - Hint 1: "Think about a purchase where you don't want to trade a whole bolt of linen..."
   - Hint 2: "Money needs to be divisible so people can make any size trade..."

3. **Fungibility:** Show images of three bolts of linen (all different qualities) and three piles of silver of equal weight.

   *Question 3 (Two-choice):* "If you're a merchant, which is easier to trust as payment: three different-quality bolts of linen or three equal-weight piles of silver?"
   - Option A: Linen (variable quality) / Option B: Silver (identical if verified)
   - Correct: Silver
   - Hint 1: "Fungible means each unit is exactly like the others."
   - Hint 2: "One bolt of linen might be loosely woven; another tightly woven. But silver of the same weight is silver."

4. **Portability vs. Value:** Present the problem: "A merchant needs to travel to Babylon (900 km away) to settle a debt of 10,000 baskets of barley. What's the practical problem?"

   *Question 4 (Text):* "Explain why portability matters for money using this example."
   - Evaluator: Accepts: "You can't carry 10,000 baskets," "Silver is dense so high value fits in small space," "Portability means you can carry significant wealth."
   - Hint 1: "How would you physically move 10,000 baskets of barley?"
   - Hint 2: "Money should be dense—high value in a small, portable form."

**Insight Panel (after Experience 2):**
> Your employer points to a merchant opening a clay pot filled with silver ingots. "You see? Silver is slow to mine, so it holds value. It doesn't spoil like grain. It can be melted and divided into exact amounts. Everyone recognizes it. It travels well. It's everything barley isn't. That's why silver is becoming the merchant's standard for measuring worth."

---

### Experience 3: The Shift to Coined Money
**Time estimate:** 12–15 minutes

**Narrative Setup:**
- Your employer takes you to the royal mint, where you witness coins being stamped with the official mark of King Croesus.
- "The king has solved something crucial," she says. "Before, merchants had to weigh every transaction. Now the stamp guarantees weight and purity. That changes everything."

**Core Experiences:**

1. **The Authentication Problem:** Two scenarios:
   - **Before coins:** A merchant receives "50 pieces of silver" (loose ingots, no official mark). How can they verify:
     - It's actually silver (not lead coated in silver)?
     - The weight is correct?
     - The purity is what they expect?

   *Question 1:* "List two reasons why an uncoined silver ingot is riskier than a coined one."
   - Evaluator: Accepts: authentication/verification, weight uncertainty, purity uncertainty, need for scales/testing
   - Hint 1: "What could someone cheat about with loose silver?"
   - Hint 2: "Loose ingots require verification of weight, purity, and authenticity."

2. **Information Separation:** Explain the innovation:
   - Pre-coinage: You store value AND verify value yourself. Weight matters. You need scales and testing.
   - Coins: The state has verified value for you. The stamp is a **guarantee**. You don't need scales for small transactions.

   *Question 2 (Two-choice):* "What does a coin's stamp primarily accomplish?"
   - Option A: It makes silver pretty (no)
   - Option B: It certifies weight, purity, and the state's backing (yes)
   - Hint 1: "The stamp isn't about decoration..."
   - Hint 2: "The stamp replaces individual verification."

3. **The Trust Dimension:** Show this scenario:
   - A merchant offers to pay your employer in coins stamped with the mark of King Croesus.
   - A week later, a war breaks out between Lydia and Persia.
   - Does the coin still have value?

   *Question 3 (Text):* "Explain how coinage introduces a new kind of risk that bullion didn't have."
   - Evaluator: Accepts: dependence on state authority/trust, political risk, value depends on others accepting it, network effect
   - Hint 1: "What could make people stop accepting Croesus's coins?"
   - Hint 2: "Unlike bullion, coins depend on people's confidence in the issuing authority."

4. **The Information Stack:** Present this progression:
   - **Barter:** No standard. Information scattered across many individual exchange rates.
   - **Bullion:** Silver as standard. Requires verification. Still high information friction.
   - **Coinage:** Verified units. Reduces verification burden. Creates "standard information packages."

   *Question 4:* "How does coinage reduce the information burden compared to bullion?"
   - Evaluator: Accepts: stamp eliminates need for testing/weighing, standardized units, trust in state, faster transactions
   - Hint 1: "Without coinage, what does every merchant have to do for every transaction?"
   - Hint 2: "Coinage pre-verifies information..."

**Insight Panel (after Experience 3):**
> "The stamp is genius," your employer says. "It separates the information from the substance. The state guarantees the weight and purity, so traders don't need scales for every small transaction. One coin equals another coin equals another coin. Information is encoded once—in the stamped mark—and travels with the metal. That's what makes coinage revolutionary."

---

### Experience 4: From Exchange Medium to Accounting Standard
**Time estimate:** 12–15 minutes

**Narrative Setup:**
- Your employer shows you something new: she's starting to keep records not in quantities (baskets, bolts) but in "silver units."
- Every transaction is now recorded as a conversion to the equivalent weight in silver, even if the actual trade was in goods.
- "This changes how we think about our business," she says.

**Core Experiences:**

1. **Quantity to Value Conversion:** Present a ledger fragment:
   ```
   Transaction 1: Traded 100 baskets barley for 20 bolts linen
   Barley price today: 0.5 silver coins per basket
   Linen price today: 2.5 silver coins per bolt

   In silver terms: 50 silver coins out, 50 silver coins in (balanced)
   ```

   *Question 1:* "Why would a merchant convert every transaction into silver equivalents even if the actual trade was in goods?"
   - Evaluator: Accepts: compare trades, aggregate value, see profit/loss, measure wealth consistently
   - Hint 1: "If you trade goods for goods, how do you know if you got a fair deal?"
   - Hint 2: "To compare different trades, you need a common language..."

2. **Measuring Profit:** Present:
   ```
   Year 1: Started with 50 baskets barley + 10 bolts linen
   Year 2: Ended with 40 baskets barley + 20 bolts linen

   Prices: 0.5 silver per basket barley, 2.5 silver per bolt linen
   ```

   *Question 2:* "Did the merchant make a profit, loss, or break even? Show your work."
   - Year 1 value: (50 × 0.5) + (10 × 2.5) = 25 + 25 = 50 silver coins
   - Year 2 value: (40 × 0.5) + (20 × 2.5) = 20 + 50 = 70 silver coins
   - Correct answer: 20 silver coin profit
   - Hint 1: "Convert each quantity to its silver equivalent, then add."
   - Hint 2: "Compare total silver value at start vs. end."

3. **The Stability Requirement:** Present this dilemma:
   - A merchant wants to measure profit over multiple years.
   - But silver prices (in terms of goods) fluctuate too.
   - Year 1: 1 bolt linen = 2.5 silver coins
   - Year 2: 1 bolt linen = 2.3 silver coins (linen got cheaper relative to silver)

   *Question 3:* "If you measure wealth in silver, does a change in silver's value affect your measurement of profit?"
   - Evaluator: Accepts: yes, silver's value fluctuates, need a stable standard, inflation/deflation affects comparisons
   - Hint 1: "If the silver coin's value changes year to year, what does that do to your profit calculation?"
   - Hint 2: "For accounting to work, you need the unit of measure to stay still..."

4. **Accounting Connection:** Present the key insight:
   ```
   Barter: "We traded 100 barley for 20 linen"
      Problem: Can't compare. Can't aggregate. Can't measure profit.

   Money: "We gained 50 silver coins worth of value"
      Benefit: Can compare. Can aggregate. Can measure profit precisely.

   Accounting: Records entire economic activity in one monetary language
      Enables: Balance sheets, income statements, precise analysis
   ```

   *Question 4:* "Why is money essential for accounting? What would accounting look like without a monetary standard?"
   - Evaluator: Accepts: need common denominator, can't aggregate different goods, can't make comparable records, money allows unified ledger
   - Hint 1: "Without money, how would you add up all your assets if they're different goods?"
   - Hint 2: "Accounting needs a single language. What provides that language?"

**Insight Panel (after Experience 4):**
> Your employer taps the silver coins on her desk. "You're beginning to see it. Money isn't just for trade. Money is how we think about value. When we measure everything in silver, we can ask questions we couldn't ask before: Did we profit? Where did wealth flow? What's our true financial position? That's accounting. And it wouldn't be possible without a monetary standard."

---

### Experience 5: Why Accounting Depends on Money
**Time estimate:** 10–12 minutes

**Narrative Setup:**
- A traveling merchant from Babylon tells your employer about the problem scribes there face.
- They keep careful quantity records (clay tablets with cuneiform) but struggle with the same problem: how do you summarize the state's wealth when it's stored as thousands of different goods?
- "The temple has 10,000 baskets of grain, 500 bolts of linen, 200 head of cattle, jars of oil, ingots of silver, recorded debts from farmers... how do you know if the temple is growing or shrinking in wealth?"

**Core Experiences:**

1. **The Aggregation Problem:** Present an inventory without monetary values:
   - Warehouse A: 500 baskets barley, 50 bolts linen
   - Warehouse B: 300 baskets barley, 20 jars olive oil
   - Treasury: 200 silver ingots

   *Question 1:* "You're the king's accountant. The king asks: 'Are we wealthier this year than last?' Last year you had: 600 baskets barley, 40 bolts linen, 150 silver ingots, and no olive oil. Can you answer yes or no without prices?"
   - Evaluator: Accepts: No, you can't aggregate, you need prices to convert to common standard, different goods can't be compared directly
   - Hint 1: "You have six different kinds of goods. How do you measure 'total wealth'?"
   - Hint 2: "To compare then-vs-now, you need everything in the same units..."

2. **Multiple Recording Systems:** Show the chaos of pre-monetary accounting:
   ```
   Grain ledger (managed by grain steward):
   - In: 200 baskets (tax), 100 baskets (purchase)
   - Out: 50 baskets (rations), 30 baskets (trade)

   Linen ledger (managed by textile steward):
   - In: 20 bolts (tax), 15 bolts (trade)
   - Out: 40 bolts (robes for soldiers)

   Silver ledger (managed by treasurer):
   - In: 50 ingots (sale of surplus grain)
   - Out: 30 ingots (payment for linen)
   ```

   *Question 2:* "If three different people keep records in three different commodities, how do you verify the kingdom's true financial position?"
   - Evaluator: Accepts: can't, inconsistency, contradictions, need unified system, need common denominator
   - Hint 1: "What if the grain steward and treasurer have different views of reality?"
   - Hint 2: "You'd need a way to check: is our total wealth up or down?"

3. **The Double-Entry Preview:** Present this dilemma:
   - A merchant trades 100 barrels of oil (worth 50 silver) for 25 bolts of linen (worth 50 silver).
   - In the quantity system: "Oil ledger: -100 barrels. Linen ledger: +25 bolts."
   - But how do you know this was a fair trade or if someone cheated?

   *Question 3:* "How would recording this trade in monetary terms (silver in, silver out) help prevent theft or fraud?"
   - Evaluator: Accepts: both sides must equal out, can detect imbalances, verifies fairness, creates check-and-balance, money provides accountability
   - Hint 1: "If you record both sides in silver, what should be true about the numbers?"
   - Hint 2: "Money creates a way to verify that both sides of a trade are balanced..."

4. **Synthesis:** Show how money solves the accounting problem:
   ```
   WITHOUT MONEY (Quantity system):
   Problem: "Our wealth is 500 baskets + 40 bolts + 200 ingots + X other items"
   → Can't aggregate. Can't compare. Can't detect fraud. Requires multiple systems.

   WITH MONEY (Monetary system):
   Solution: "Our wealth is 1,000 silver coins equivalent"
   → Can aggregate. Can compare. Can detect imbalances. Single ledger.
   ```

   *Question 4:* "In 2-3 sentences, explain why money is essential for accounting, using what you've learned."
   - Evaluator: Accepts any answer showing: money is common measure, enables aggregation, allows comparison, creates unified records, enables verification
   - Hint 1: "Think about why quantity records alone aren't enough..."
   - Hint 2: "Money solves what problems we've encountered throughout this moment?"

**Insight Panel (after Experience 5):**
> "Now you see," your employer says. "Accounting exists because exchange is complicated. Money solves that complication. By expressing everything in one language—money—we can track value, measure profit, verify integrity, and understand the true position of the enterprise. Without money, you have scattered records. With money, you have a unified account of reality. That's what accounting is."

---

## Key Concepts to Cover

### 1. Quantity vs. Worth Distinction
- **The Problem:** "100 baskets of barley" is an objective fact, but "worth" changes with context, time, and circumstance.
- **The Insight:** Recording quantities preserves precision but loses information about value. Recording value requires a standard of measurement.
- **The Application:** Accounting records both—quantity AND monetary value—because each answers different questions.

### 2. How Prices Encode Information About Scarcity
- **Mechanism:** When harvests are abundant, barley prices fall (supply up). When drought strikes, barley prices rise (supply down).
- **The Problem:** If you only look at quantity records, you can't see this information about scarcity.
- **The Insight:** Money, expressed through prices, encodes information about scarcity and abundance that quantities alone don't convey.
- **The Application:** Fair value accounting recognizes this—market prices tell you things that historical cost records can't.

### 3. Why a Stable Unit of Account Matters
- **The Problem:** If your unit of measurement (barley, linen, olive oil) changes in value, your records become inconsistent over time.
- **The Insight:** Money's scarcity and resistance to supply shocks makes it a more stable unit. Stability allows meaningful comparison across time.
- **The Application:** This is why accounting systems need to define and maintain a stable unit (a currency). Inflation/deflation is an accounting problem because it destabilizes the unit of measure.

### 4. Connection to Accounting's Monetary Measurement Principle
- **The Principle:** Financial statements measure assets, liabilities, equity, revenues, and expenses in a single monetary unit.
- **Why It Works:** Money provides a common denominator. Without it, you can't aggregate diverse economic phenomena into a coherent statement.
- **What It Assumes:** That money is stable enough to be a reliable unit. (When inflation is high, this assumption breaks down, and accounting becomes more difficult.)
- **What It Enables:** Meaningful financial analysis, comparison across time periods, detection of errors or fraud through verification of balances.

---

## Technical Requirements

### From DEVELOPMENT_STANDARDS.md

**Technology Stack:**
- HTML5 with embedded JavaScript
- React 18 via CDN (unpkg.com)
- Babel Standalone for JSX transpilation
- Google Fonts: Cormorant Garamond (serif) + Source Sans 3 (sans-serif)
- No build step; all files work directly on GitHub Pages

**Color Palette (use exact values):**
```javascript
const colors = {
    primary: '#00356b',       // Yale Blue
    primaryLight: '#1a4a7a',
    sand: '#f5f1e8',          // Background
    sandLight: '#faf8f3',     // Page background
    earth: '#8b7355',         // Secondary text
    earthLight: '#d4c4a8',    // Borders
    earthDark: '#5c4d3d',     // Dark text
    accent: '#c9a227',        // Gold
    accentWarm: '#d4a84b',    // Warm gold
    textDark: '#2c2416',      // Primary text
    textMuted: '#6b5d4d',     // Secondary text
    success: '#22c55e',       // Correct answers
    successBg: '#f0fdf4',
    warning: '#f59e0b',       // Hints
    warningBg: '#fffbeb',
    error: '#dc2626',         // Wrong answers
    errorBg: '#fef2f2',
};
```

**Mandatory Components:**

1. **Dev Mode Toggle** (required on all multi-phase pages)
   - Activate: Triple-click page title
   - Shows: Phase/section navigation buttons
   - Allows: Jumping to any phase during development

2. **Three-Strike Question System**
   - Strike 1: Show hint 1, allow retry
   - Strike 2: Show hint 2, allow retry
   - Strike 3: Play buzzer, reveal answer, allow continue
   - Always provide 2+ hints

3. **Sound Feedback** (include these functions in every Experience):
   - `playSuccessTone()` — Ascending triad C-E-G (correct answer)
   - `playSoftNope()` — Descending two-note (wrong answer, 1st/2nd attempt)
   - `playBuzzer()` — Sawtooth 150Hz (wrong answer, 3rd strike)
   - `playContinueClick()` — 600Hz sine (navigation button)

4. **Enter Key Submission** (REQUIRED on all text inputs)
   - Add `onKeyDown` handler to every input and textarea
   - Pattern: `if (e.key === 'Enter' && !e.shiftKey) { handleSubmit(); }`
   - TextAreas: Allow Shift+Enter for newline

5. **Header Component** (all Experience pages)
   - Title, subtitle, progress bar
   - Glossary button (icon: book)
   - Restart button (icon: redo)
   - Progress percentage (calculated from current phase)

6. **Glossary Modal** (available on all pages)
   - Activated by glossary button
   - Overlay with close button
   - Scrollable term definitions
   - Include 5–8 key terms per page

7. **Mobile Responsiveness**
   - Minimum touch target: 44×44 pixels
   - Input font: minimum 16px (prevents iOS zoom)
   - Stack side-by-side layouts on mobile
   - Test at 320px width; no horizontal scroll

---

## Page Structure

### 1. Arrival Page: `arrival.html`

**Layered Structure:**
1. Header with "Return to Time Machine" + Glossary + Restart buttons
2. Era Badge (~550 BCE • The Invention of Money)
3. Main title + subtitle
4. Accounting Connection (blue card with balance icon)
5. What You'll Experience (list of 5 experiences with subtitles + time estimates)
6. Historical Note (collapsible-style, explains documented vs. imagined)
7. Full Narrative (scene-setting, immersive)
8. Ready? (transition section)
9. Navigation (Previous/Next buttons, Next becomes "Begin Experience 1" on last section)

**Glossary Terms to Include:**
- Numeraire: "A commodity used as a standard measure of value. Barley is an unstable numeraire; silver is a stable one."
- Fungible: "Identical and interchangeable. One silver coin is indistinguishable from another silver coin of equal weight."
- Medium of Exchange: "Anything widely accepted in trade. Both barley and money serve this role, but with different transaction costs."
- Unit of Account: "The standard measure in which prices are expressed. If everything is priced in silver coins, silver coins are the unit of account."
- Store of Value: "The ability to preserve purchasing power over time. Money works better than barley because it doesn't spoil."
- Coinage: "Standardized metal units, stamped by authority, certifying weight and purity. Reduces verification burden compared to bullion."
- Information Asymmetry: "When one party to a transaction knows something the other doesn't. Coins reduce information asymmetry by certifying quality."

### 2. Experience Pages: `experience-1.html` through `experience-5.html`

**Structure (each experience):**
- Header with title, subtitle, progress, Glossary, Restart
- Phases: intro → narrative blocks + questions → insight → conclusion
- Dev mode: triple-click title to access phase navigation
- Every question: 3-strike system, 2+ hints, Enter key submission
- Sound feedback on all interactions
- Progress bar updates per question answered
- "Return to Time Machine" footer link

**Question Types:**
- Text input (barley problem, divisibility importance, profit calculation)
- Two-choice (coin stamps, silver vs. barley, impact of deflation)
- Essay/reflection (explain concepts in your own words)
- Numeric (profit calculation from quantities)

### 3. Reflection Page: `reflection.html`

**Structure:**
- Header with navigation
- Summary of 5 key insights from the experiences
- Synthesis questions (2–3) that connect all experiences
- Connection to broader accounting principles
- "Continue to Departure" button

**Content:**
- "What You Learned" section synthesizing all experiences
- Reflection prompts that require synthesis (not just recall)
- Glossary available throughout
- Dev mode for testing

### 4. Departure Page: `departure.html`

**Structure:**
- "What You Witnessed" — 2–3 paragraph synthesis of the moment
- "Why It Matters" — Connection to modern accounting
- "Related Moments" — Links to:
  - Before the Markets (the prerequisites: barter and exchange friction)
  - Scribes of Babylon (double-entry as another solution to information problems)
  - (Future moments: Merchant's Books, etc.)
- "Return to Time Machine" — Primary CTA

---

## Narrative Voice & Tone

**Principles:**
- **Experience-first:** Learners encounter a problem, work through it, discover the insight, THEN learn the formal name.
- **Plain language:** Use "what X can command" instead of "the value of X." Use "line up" instead of "cohere."
- **Socratic method:** Ask guiding questions rather than lecturing. Let learners discover the principle.
- **Historical grounding:** Anchor in documented facts (Croesus, coins, Sardis, trade routes) but be honest about what's imagined.
- **No anachronisms:** Don't use terms like "T-account," "depreciation," "ledger" in the narrative. Introduce them in insight panels only after the concept is experienced.

**Example Dialogue:**
> Your employer nods. "You see the problem now. Barley is a terrible measure—it spoils, its value shifts, and it's hard to split precisely. What we need is something durable, stable, and standardized. Something everyone agrees on."

**Not:**
> "We need a more stable numeraire. Silver's scarcity and divisibility make it a superior medium of exchange."

---

## Testing Checklist (Before Submission)

**Functionality:**
- [ ] All questions evaluate correctly
- [ ] Three-strike system works on every question
- [ ] Hints appear on strikes 1 and 2; answer revealed on strike 3
- [ ] Sound feedback plays (success, soft nope, buzzer, click)
- [ ] Enter key submits text inputs and textareas
- [ ] Progress bar updates accurately
- [ ] Dev mode activates via triple-click on title
- [ ] Glossary opens/closes correctly
- [ ] Restart button resets all state

**Navigation:**
- [ ] All phases/sections reachable
- [ ] Continue buttons advance correctly
- [ ] "Return to Time Machine" links work from all pages
- [ ] Arrival → Experiences 1–5 → Reflection → Departure flow works
- [ ] No dead ends

**Content:**
- [ ] Accounting connection appears first (Arrival)
- [ ] Historical note present with documented/imagined distinction
- [ ] No anachronisms in narrative (no "T-accounts," etc.)
- [ ] Terminology follows guidelines (see DEVELOPMENT_STANDARDS.md)
- [ ] Glossary terms present on all pages

**Mobile (test at 320px width):**
- [ ] All content visible without horizontal scroll
- [ ] Touch targets ≥ 44px
- [ ] Inputs ≥ 16px font
- [ ] Text readable
- [ ] No overlapping elements

**Visual:**
- [ ] Colors match palette exactly
- [ ] Consistent spacing and layout
- [ ] No broken styles
- [ ] Character encoding correct (em dashes, quotes, etc.)

---

## Deliverables

```
moments/standard-of-worth/
├── arrival.html              # Context + accounting connection + historical note
├── experience-1.html         # The Barley Problem
├── experience-2.html         # Properties of Good Money
├── experience-3.html         # The Shift to Coined Money
├── experience-4.html         # Exchange Medium to Accounting Standard
├── experience-5.html         # Why Accounting Depends on Money
├── reflection.html           # Synthesis of all experiences
└── departure.html            # Connection to other moments + return home
```

---

## References & Inspiration

**Historical Sources:**
- Herodotus, *Histories*, Book 1 (Croesus and early coinage)
- Kraay, C. M. *Archaic and Classical Greek Coins* (1976)
- Archaeological reports from Sardis excavations

**Pedagogical Approach:**
- The moment follows the same structure as "Before the Markets" and "Scribes of Babylon"
- Emphasizes problems-first, names-later (as per DEVELOPMENT_STANDARDS.md)
- Uses Socratic questioning and interactive feedback

**Conceptual Framework:**
- Money as information technology (Hirsch, *The Social Limits to Growth*)
- Accounting as institutional response to coordination problems (Gleeson-White, *Double Entry*)
- Historical development of monetary systems (Ferguson, *The Ascent of Money*)

---

## Notes for Developers

1. **Coordinate with index.html:** This moment is referenced in index.html as answering the question "Why do we measure everything in money?" Ensure consistency with that framing.

2. **Build from existing assets:**
   - Arrival page structure mimics `moments/before-the-markets/arrival.html`
   - Experience pages follow the pattern of `before-the-markets/experience-1.html`
   - Use the same color palette and component patterns

3. **Test thoroughly on mobile:** The three-choice questions and numeric inputs must work smoothly on 320px screens.

4. **Sound feedback is essential:** Users expect audio cues. Test that playSuccessTone, playSoftNope, playBuzzer, and playContinueClick all work in modern browsers.

5. **Dev mode is your friend:** Triple-click the title during development to jump between sections and test quickly.

6. **Maintain consistency:** Every page should feel like part of the same educational experience. Reuse the header component, color palette, typography, and interaction patterns from the other moments.

---

## Success Criteria

A developer has successfully completed this moment when:

1. All five experiences are interactive with working three-strike systems and sound feedback
2. Questions test understanding of quantity vs. worth, money's properties, coin advantages, accounting's dependence on monetary standards
3. The narrative arc shows progression from "quantities don't work" through "why money is better" to "why accounting requires money"
4. Historical accuracy for documented facts (Croesus, coins ~600 BCE, Sardis as trade hub)
5. Transparency about what's imagined (characters, specific conversations, scenarios)
6. Full mobile responsiveness and accessibility (touch targets, font sizes, no horizontal scroll)
7. All pages include Glossary, Restart, and "Return to Time Machine" navigation
8. Dev mode accessible for testing
9. Tone: plain language, experience-first, Socratic questioning
10. Visual consistency with existing moments (colors, spacing, typography, layout patterns)

