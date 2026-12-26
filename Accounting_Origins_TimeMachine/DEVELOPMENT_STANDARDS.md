# Time Machine Development Standards

**Version:** 1.0
**Date:** January 30, 2026

This document defines standards for developing content in the Accounting Time Machine. It adapts the original Tutorial Development Standards for the new "Moment/Experience" structure.

---

## Table of Contents

1. [Terminology Changes](#terminology-changes)
2. [Project Structure](#project-structure)
3. [Color Palette](#color-palette)
4. [Page Types](#page-types)
5. [Rabbit Holes vs Deep Dives](#rabbit-holes-vs-deep-dives)
6. [Component Architecture](#component-architecture)
7. [Interactive Mechanics](#interactive-mechanics)
8. [Sound Feedback](#sound-feedback)
9. [Navigation Patterns](#navigation-patterns)
10. [Historical Notes](#historical-notes)
11. [Terminology Guidelines](#terminology-guidelines)
12. [Mobile Responsiveness](#mobile-responsiveness)
13. [Testing Checklist](#testing-checklist)

---

## Terminology Changes

The Time Machine uses different terminology from the original v1 project:

| Original (v1) | Time Machine | Notes |
|---------------|--------------|-------|
| Act | Moment | Self-contained destination, can be visited in any order |
| Tutorial | Experience | Active, immersive terminology |
| Welcome | Arrival | Sets context + accounting connection + historical note |
| Review | Reflection | Within-moment consolidation |
| — | Departure | NEW: Synthesis + Related Moments links |
| "Next Tutorial" | "Continue to Experience N" | No assumed sequence between moments |

---

## Project Structure

### File Organization

```
Accounting_Origins_TimeMachine/
├── index.html                    # Topic-first home page
├── DEVELOPMENT_PLAN.md           # Planning and decisions
├── DEVELOPMENT_STANDARDS.md      # This document
├── HANDOFF.md                    # Session continuity
└── moments/
    ├── before-the-markets/
    │   ├── arrival.html          # Context + accounting connection
    │   ├── experience-1.html     # The Search
    │   ├── experience-2.html     # The Negotiation
    │   ├── experience-3.html     # The Marketplace
    │   ├── experience-4.html     # The Common Standard
    │   ├── experience-5.html     # The Bountiful Harvest
    │   ├── reflection.html       # Within-moment review
    │   └── departure.html        # Synthesis + related moments
    ├── scribes-of-babylon/
    │   ├── arrival.html
    │   ├── experience-1.html through experience-6.html
    │   ├── reflection.html
    │   └── departure.html
    └── [future moments]/
```

### File Naming

- All lowercase with hyphens: `experience-1.html`
- Moment folders use kebab-case: `before-the-markets/`
- No version suffixes in filenames (use git for versioning)

---

## Color Palette

**STANDARD COLORS — Use this exact object in every file:**

```javascript
const colors = {
    // Primary
    primary: '#00356b',       // Yale Blue — headers, buttons, emphasis
    primaryLight: '#1a4a7a',  // Lighter blue for gradients

    // Earth tones (historical/narrative feel)
    sand: '#f5f1e8',          // Background, narrative blocks
    sandLight: '#faf8f3',     // Page background
    earth: '#8b7355',         // Secondary text, borders
    earthLight: '#d4c4a8',    // Light borders, dividers
    earthDark: '#5c4d3d',     // Dark text on light backgrounds
    accent: '#c9a227',        // Gold — callouts, narrative borders, progress
    accentWarm: '#d4a84b',    // Warmer gold for icons

    // Text
    textDark: '#2c2416',      // Primary text
    textMuted: '#6b5d4d',     // Secondary text

    // Clay tones (tablets — for Babylon and later)
    clay: '#c4a574',          // Tablet background
    clayLight: '#e8dcc8',     // Tablet header, light areas
    clayDark: '#a08050',      // Tablet borders

    // Feedback
    success: '#22c55e',       // Correct answers
    successBg: '#f0fdf4',     // Success panel background
    warning: '#f59e0b',       // Hints, partial answers
    warningBg: '#fffbeb',     // Warning panel background
    error: '#dc2626',         // Wrong answers (3rd strike)
    errorBg: '#fef2f2',       // Error panel background

    // Rabbit Holes (Purple) — short optional asides
    rabbitHole: '#7c3aed',
    rabbitHoleLight: '#ede9fe',
    rabbitHoleBorder: '#a78bfa',

    // Deep Dives (Purple, same family) — full mini-tutorials
    deepDive: '#7c3aed',
    deepDiveLight: '#f5f3ff',
    deepDiveBorder: '#a78bfa',
};
```

---

## Page Types

### 1. Home Page (index.html)

- Topic-first navigation: "What do you want to explore?"
- Six topic cards with modern accounting questions
- "Browse by Era" toggle for timeline view
- Historical fiction note at bottom

### 2. Arrival Page

Each moment has one Arrival page with layered structure:

1. **Accounting Connection** — Why this matters for understanding accounting (2-3 sentences). Dark blue card with balance scale icon.
2. **What You'll Experience** — Preview of experiences with evocative titles + subtitles and time estimates.
3. **Historical Note** — What's known vs. imagined. Collapsible-style presentation.
4. **Full Narrative** — Immersive scene-setting (can span multiple sections).
5. **Ready** — Transition to first Experience.

### 3. Experience Pages

Interactive tutorials adapted from v1. Each includes:

- Header with progress bar and navigation
- Narrative blocks (story content)
- Interactive questions with three-strike system
- Insight panels after correct answers
- Glossary modal
- "Return to Time Machine" link

### 4. Reflection Page

Within-moment consolidation:

- Summary of key insights from all experiences
- Synthesis questions
- Connection to broader accounting concepts
- Link to Departure page

### 5. Departure Page

New for Time Machine:

- "What You Witnessed" — 2-3 paragraph synthesis
- "Why It Matters" — Connection to modern accounting
- "Related Moments" — Links to thematically connected moments
- "Return to Time Machine" — Primary call to action

---

## Rabbit Holes vs Deep Dives

The Time Machine offers two types of optional enrichment content:

### Rabbit Holes

**Purpose:** Short, optional asides that enrich without interrupting flow.

| Aspect | Description |
|--------|-------------|
| **Duration** | 1-3 minutes |
| **Presentation** | Modal overlay (user stays in current experience) |
| **Placement** | Inline within experience phases |
| **Visual** | Dashed purple border, Rabbit icon |
| **Behavior** | Opens modal, closes back to same spot |

**Use for:**
- Historical tangents ("What happened to Hammurabi's code?")
- Terminology clarifications
- "But what if..." side questions
- Interesting facts that would break narrative flow

**Rabbit Hole Button Component:**

```jsx
const RabbitHoleButton = ({ title, explored, onClick }) => (
    <button
        onClick={onClick}
        style={{
            display: 'flex',
            alignItems: 'center',
            gap: '10px',
            padding: '12px 16px',
            border: `2px dashed ${explored ? colors.rabbitHoleBorder : colors.rabbitHole}`,
            borderRadius: '8px',
            background: explored ? colors.rabbitHoleLight : 'white',
            color: colors.rabbitHole,
            cursor: 'pointer',
            width: '100%',
            textAlign: 'left',
            marginTop: '16px',
        }}
    >
        {/* Rabbit icon */}
        <svg width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" strokeWidth="2">
            <path d="M20 21v-8a2 2 0 0 0-2-2H6a2 2 0 0 0-2 2v8" />
            <path d="M4 16s.5-1 2-1 2.5 2 4 2 2.5-2 4-2 2 1 2 1" />
            <path d="M10 3c-.5 2.5-2.5 4-2.5 6 0 1.5 1.5 2 2.5 2s2.5-.5 2.5-2c0-2-2-3.5-2.5-6z" />
            <path d="M14 3c.5 2.5 2.5 4 2.5 6 0 1.5-1.5 2-2.5 2" />
        </svg>
        <span style={{ flex: 1 }}>
            <strong>Rabbit Hole:</strong> {title}
        </span>
        {explored && (
            <svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke={colors.rabbitHole} strokeWidth="2">
                <path d="M20 6L9 17l-5-5" />
            </svg>
        )}
    </button>
);
```

**Rabbit Hole Modal Component:**

```jsx
const RabbitHoleModal = ({ rabbitHole, onClose }) => (
    <div style={{
        position: 'fixed',
        inset: 0,
        background: 'rgba(0,0,0,0.5)',
        display: 'flex',
        alignItems: 'center',
        justifyContent: 'center',
        padding: '20px',
        zIndex: 1000,
    }}>
        <div style={{
            background: 'white',
            borderRadius: '16px',
            maxWidth: '500px',
            width: '100%',
            maxHeight: '80vh',
            overflow: 'auto',
            boxShadow: '0 20px 60px rgba(0,0,0,0.3)',
        }}>
            {/* Header */}
            <div style={{
                background: colors.rabbitHole,
                color: 'white',
                padding: '20px 24px',
                display: 'flex',
                alignItems: 'center',
                gap: '12px',
            }}>
                {/* Rabbit icon */}
                <h2 style={{ margin: 0, fontSize: '18px', fontWeight: '600', flex: 1 }}>
                    {rabbitHole.title}
                </h2>
                <button onClick={onClose} style={{
                    background: 'none',
                    border: 'none',
                    color: 'white',
                    cursor: 'pointer',
                    fontSize: '24px',
                }}>×</button>
            </div>

            {/* Content */}
            <div style={{ padding: '24px' }}>
                {rabbitHole.content}
            </div>

            {/* Footer */}
            <div style={{
                padding: '16px 24px',
                borderTop: `1px solid ${colors.earthLight}`,
                display: 'flex',
                justifyContent: 'flex-end',
            }}>
                <button onClick={onClose} style={{
                    padding: '10px 24px',
                    border: 'none',
                    borderRadius: '8px',
                    background: colors.rabbitHole,
                    color: 'white',
                    fontSize: '15px',
                    fontWeight: '500',
                    cursor: 'pointer',
                }}>
                    Back to Experience
                </button>
            </div>
        </div>
    </div>
);
```

**Rabbit Hole Data Structure:**

```javascript
const RABBIT_HOLES = {
    hammurabiCode: {
        id: 'hammurabiCode',
        title: "What happened to Hammurabi's Code?",
        content: (
            <div>
                <p style={{ marginBottom: '12px' }}>
                    The Code of Hammurabi survived because it was carved in stone...
                </p>
                {/* More content */}
            </div>
        ),
    },
    // More rabbit holes...
};
```

**State Management for Rabbit Holes:**

```javascript
// Track which rabbit holes have been explored
const [exploredRabbitHoles, setExploredRabbitHoles] = useState([]);
const [activeRabbitHole, setActiveRabbitHole] = useState(null);

const handleRabbitHoleClick = (rabbitHoleId) => {
    playRabbitHoleSound();
    setActiveRabbitHole(RABBIT_HOLES[rabbitHoleId]);
    if (!exploredRabbitHoles.includes(rabbitHoleId)) {
        setExploredRabbitHoles(prev => [...prev, rabbitHoleId]);
    }
};
```

### Deep Dives

**Purpose:** Full mini-tutorials that explore topics in depth.

| Aspect | Description |
|--------|-------------|
| **Duration** | 5-15 minutes |
| **Presentation** | Separate page (navigation away from current experience) |
| **Placement** | At natural breakpoints, often at end of experience |
| **Visual** | Purple color scheme, Layers icon, solid border |
| **Behavior** | Links to separate HTML file |

**Use for:**
- Extended explorations requiring interaction
- Topics that need their own question/answer flow
- Content substantial enough to be its own experience

**Deep Dive Link Component:**

```jsx
const DeepDiveLink = ({ title, href, description }) => (
    <a
        href={href}
        style={{
            display: 'block',
            padding: '16px',
            border: `2px solid ${colors.deepDiveBorder}`,
            borderRadius: '8px',
            background: colors.deepDiveLight,
            color: colors.deepDive,
            textDecoration: 'none',
            marginTop: '16px',
        }}
    >
        <div style={{ display: 'flex', alignItems: 'center', gap: '12px', marginBottom: '8px' }}>
            {/* Layers icon */}
            <svg width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" strokeWidth="2">
                <path d="M12 2L2 7l10 5 10-5-10-5zM2 17l10 5 10-5M2 12l10 5 10-5" />
            </svg>
            <span style={{ fontWeight: 600 }}>Deep Dive: {title}</span>
        </div>
        {description && (
            <p style={{ fontSize: '0.9rem', color: colors.textMuted, margin: 0 }}>
                {description}
            </p>
        )}
    </a>
);
```

### Rabbit Hole Counter in Header

When an experience has rabbit holes, show a counter in the header:

```jsx
<button
    onClick={() => setShowRabbitHoleList(true)}
    style={{
        display: 'flex',
        alignItems: 'center',
        gap: '4px',
        background: colors.rabbitHoleLight,
        color: colors.rabbitHole,
        padding: '4px 10px',
        borderRadius: '12px',
        fontSize: '13px',
        fontWeight: '500',
        border: 'none',
        cursor: 'pointer',
    }}
    title="View all rabbit holes"
>
    {/* Rabbit icon */}
    <span>{exploredRabbitHoles.length}/{Object.keys(RABBIT_HOLES).length}</span>
</button>
```

Clicking this opens a **Rabbit Hole List Modal** showing all rabbit holes with checkmarks for explored ones, allowing users to revisit any rabbit hole.

### When to Use Each

| Scenario | Use |
|----------|-----|
| Quick historical fact (1-2 paragraphs) | Rabbit Hole |
| "What if..." tangent | Rabbit Hole |
| Term definition that needs context | Rabbit Hole |
| Extended exploration with questions | Deep Dive |
| Topic substantial enough for 5+ minutes | Deep Dive |
| Content that builds on but isn't required for the experience | Either (based on length) |

---

## Component Architecture

### Technology Stack

- **HTML5** with embedded JavaScript
- **React 18** loaded via CDN (unpkg.com)
- **Babel Standalone** for JSX transpilation in browser
- **Google Fonts** for typography (Cormorant Garamond + Source Sans 3)
- No build step required — files work directly on GitHub Pages

### Standard HTML Template

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>[Page Title] | The Accounting Time Machine</title>
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Cormorant+Garamond:ital,wght@0,400;0,500;0,600;0,700;1,400;1,500&family=Source+Sans+3:wght@300;400;500;600&display=swap" rel="stylesheet">
    <script src="https://unpkg.com/react@18/umd/react.production.min.js"></script>
    <script src="https://unpkg.com/react-dom@18/umd/react-dom.production.min.js"></script>
    <script src="https://unpkg.com/@babel/standalone/babel.min.js"></script>
    <style>
        /* Base styles and CSS variables */
    </style>
</head>
<body>
    <div id="root"></div>
    <script type="text/babel">
        const { useState, useEffect } = React;

        // Colors object
        const colors = { ... };

        // Component definition
        function PageComponent() {
            // State and logic
            return (
                // JSX
            );
        }

        ReactDOM.createRoot(document.getElementById('root')).render(<PageComponent />);
    </script>
</body>
</html>
```

### State Management

```javascript
// Phase-based progression
const [phase, setPhase] = useState('intro');

// Question state (per question)
const [q1Answer, setQ1Answer] = useState('');
const [q1Attempts, setQ1Attempts] = useState(0);
const [q1Submitted, setQ1Submitted] = useState(false);

// UI state
const [showGlossary, setShowGlossary] = useState(false);
const [devMode, setDevMode] = useState(false);
const [headerClickCount, setHeaderClickCount] = useState(0);
```

### Dev Mode Toggle

**REQUIRED on all pages with multiple phases/sections.**

Dev mode is activated by triple-clicking the header title area. This allows jumping directly to any phase during development/testing.

```javascript
const handleHeaderClick = () => {
    const newCount = headerClickCount + 1;
    setHeaderClickCount(newCount);
    setTimeout(() => setHeaderClickCount(0), 500); // Reset after 500ms
    if (newCount >= 3) {
        setDevMode(!devMode);
        setHeaderClickCount(0);
    }
};
```

When devMode is true, show phase navigation buttons:

```jsx
{devMode && (
    <div style={{
        marginTop: '12px',
        paddingTop: '12px',
        borderTop: '1px solid rgba(255,255,255,0.2)'
    }}>
        <p style={{ fontSize: '0.75rem', opacity: 0.7, marginBottom: '8px' }}>
            Dev Mode: Skip to phase
        </p>
        <div style={{ display: 'flex', flexWrap: 'wrap', gap: '4px' }}>
            {phases.map(p => (
                <button
                    key={p}
                    onClick={() => setPhase(p)}
                    style={{
                        padding: '4px 8px',
                        fontSize: '0.75rem',
                        borderRadius: '4px',
                        border: 'none',
                        background: phase === p ? 'white' : 'rgba(255,255,255,0.2)',
                        color: phase === p ? colors.primary : 'white',
                        cursor: 'pointer'
                    }}
                >
                    {p}
                </button>
            ))}
        </div>
    </div>
)}
```

### Restart Handler

```javascript
const handleRestart = () => {
    playContinueClick();
    setPhase('intro');
    // Reset all question state
    setQ1Answer('');
    setQ1Attempts(0);
    setQ1Submitted(false);
    // ... repeat for all questions
    setShowGlossary(false);
    setDevMode(false);
    window.scrollTo(0, 0);
};
```

---

## Interactive Mechanics

### Three-Strike System

All questions use progressive hints:

- **Strike 1:** Show hint 1, allow retry
- **Strike 2:** Show hint 2, allow retry
- **Strike 3:** Play buzzer, **explicitly reveal correct answer**, allow continue

**CRITICAL: Answer Revelation Requirements**

When a learner exhausts three strikes, you MUST:

1. **Show the correct answer explicitly** — Display "The answer was: [answer]" or similar, not just an insight panel that explains the concept
2. **Distinguish correct from incorrect** — The submit button should show "✓ Correct" only for correct answers; for three strikes, show "→ Continue" or similar
3. **Show the answer immediately** — Don't wait until the end of all questions on the page; show the answer right after the third strike on that specific question

**State pattern for tracking correctness:**

```javascript
// Track both submission and correctness separately
const [q1Submitted, setQ1Submitted] = useState(false);
const [q1Correct, setQ1Correct] = useState(false);  // NEW: track if answer was correct

const handleSubmit = (evaluator) => {
    const result = evaluator(answer);
    if (result.isCorrect || result === true) {
        playSuccessTone();
        setSubmitted(true);
        setCorrect(true);  // Mark as correct
        setFeedback('');
    } else {
        const newAttempts = attempts + 1;
        setAttempts(newAttempts);
        if (newAttempts >= 3) {
            playBuzzer();
            setSubmitted(true);
            setCorrect(false);  // Mark as incorrect (three strikes)
        } else {
            playSoftNope();
            setFeedback(result.feedback || `Not quite. (${3 - newAttempts} attempts remaining)`);
        }
    }
};
```

**UI for showing answers after three strikes:**

```jsx
{submitted && !correct && (
    <div style={{
        background: colors.warningBg,
        border: `2px solid ${colors.warning}`,
        borderRadius: '8px',
        padding: '16px',
        marginTop: '12px'
    }}>
        <p style={{ fontWeight: 'bold', color: '#92400e', marginBottom: '8px' }}>
            The answer was:
        </p>
        <p style={{ color: colors.textDark }}>
            [Correct answer here — use simple, direct language]
        </p>
    </div>
)}
```

**Button state after submission:**

```jsx
<button disabled={submitted}>
    {submitted
        ? (correct ? '✓ Correct' : '→ Continue')
        : 'Submit'
    }
</button>
```

### Lenient Grading for Open-Text Questions

**CRITICAL:** Open-text evaluators must be generous. Students express correct understanding in many ways.

**Principles:**

1. **Accept synonyms and variations** — If the concept is "hides information," also accept: "loses," "destroys," "erases," "misses," "can't see," "can't learn," "no way to know," etc.

2. **Check for conceptual keywords, not exact phrases** — A student who writes "you miss the chance to learn from the loss" understands the concept, even if they didn't use "hides" or "destroys."

3. **Err on the side of acceptance** — If a reasonable teacher would give credit, the evaluator should too.

4. **Test your evaluators** — Before finalizing, test with 5-10 plausible student answers to ensure they're accepted.

**Example of a GOOD evaluator (lenient):**

```javascript
const evaluateWhyNotAdjust = (answer) => {
    const lower = answer.toLowerCase();
    // Accept any of these conceptual indicators
    const acceptablePatterns = [
        // Direct matches
        'hides', 'destroys', 'loses', 'erases', 'conceals', 'removes',
        // "Can't" patterns
        'can\'t learn', 'cannot learn', 'can\'t see', 'cannot see',
        'can\'t find', 'cannot find', 'can\'t know', 'cannot know',
        // "No" patterns
        'no information', 'no data', 'no record', 'no trail', 'no evidence',
        'no way to', 'no pattern',
        // "Miss" patterns
        'miss', 'misses', 'missed', 'missing',
        // "Lose" patterns
        'lose the', 'loses the', 'lost the', 'losing',
        // Conceptual phrases
        'covers up', 'cover up', 'hidden', 'invisible',
        'won\'t know', 'wouldn\'t know', 'never know',
        'information is lost', 'data is lost',
        'opportunity', 'chance to learn'
    ];

    for (let pattern of acceptablePatterns) {
        if (lower.includes(pattern)) {
            return { isCorrect: true };
        }
    }
    return { isCorrect: false };
};
```

**Example of a BAD evaluator (too strict):**

```javascript
// DON'T DO THIS - too few accepted answers
const evaluateWhyNotAdjust = (answer) => {
    const lower = answer.toLowerCase();
    return {
        isCorrect: lower.includes('hides information') || lower.includes('destroys evidence')
    };
};
```

### Question/Answer Alignment

**CRITICAL:** The question must match what the evaluator expects.

- If the question asks "What do we call...?" → The evaluator should accept **terms/names** (e.g., "unobserved flow")
- If the question asks "What happens when...?" → The evaluator should accept **descriptions of events/consequences**
- If the question asks "Why...?" → The evaluator should accept **explanations/reasons**

**Test by reading the question aloud:** If a student gives a technically correct answer that the evaluator rejects, the question or evaluator needs revision.

---

### Enter Key Submission

**REQUIRED:** All text inputs (`<input>` and `<textarea>`) must support Enter key submission. Users expect to press Enter to submit their answer.

```javascript
// Helper for Enter key submission (Shift+Enter for newline in textareas)
const handleKeyDown = (e, evaluator) => {
    if (e.key === 'Enter' && !e.shiftKey && answer.trim()) {
        e.preventDefault();
        handleSubmit(evaluator);
    }
};
```

**Usage:** Add `onKeyDown` to every input element:

```jsx
<input
    type="text"
    value={answer}
    onChange={(e) => setAnswer(e.target.value)}
    onKeyDown={(e) => handleKeyDown(e, myEvaluatorFunction)}
    placeholder="Your answer..."
/>

<textarea
    value={answer}
    onChange={(e) => setAnswer(e.target.value)}
    onKeyDown={(e) => handleKeyDown(e, myEvaluatorFunction)}
    placeholder="Your answer..."
    rows={3}
/>
```

**Note:** The evaluator function passed to `onKeyDown` must match the one used in the Submit button's `onClick`.

### Placeholder Text Guidelines

**REQUIRED:** Placeholder text must NOT reveal the answer format or structure.

**DO use generic placeholders:**
```jsx
placeholder="Your answer..."
placeholder="?"  // for numeric inputs
```

**DO NOT use format-revealing placeholders:**
```jsx
// BAD - reveals exact answer format
placeholder="e.g., 2 mina wool per sila barley"
placeholder="e.g., Name1, Name2"
placeholder="e.g., Typical: X mina/sila. Best available: Y mina/sila"
```

**Why this matters:** If the placeholder shows the answer structure, learners can pattern-match without understanding. The question becomes "fill in the blanks" rather than "figure out what's being asked."

**Hints vs. Placeholders:**
- Placeholders appear *before* the learner tries — they should be neutral
- Hints appear *after* incorrect attempts — they can guide toward the answer format

### Input Types

**Numeric Input:**
```jsx
<input
    type="text"
    inputMode="numeric"
    pattern="[0-9]*"
    value={answer}
    onChange={(e) => setAnswer(e.target.value)}
    onKeyDown={(e) => handleKeyDown(e, evaluatorFunction)}
    disabled={submitted}
    placeholder="?"
    style={{ width: '80px', padding: '8px', textAlign: 'center' }}
/>
```

**Two-Choice Questions:**
```jsx
<div style={{ display: 'grid', gridTemplateColumns: '1fr 1fr', gap: '12px' }}>
    <button
        onClick={() => handleChoice('optionA')}
        disabled={submitted}
        style={{
            padding: '16px',
            border: `2px solid ${selected === 'optionA' ? colors.primary : colors.earthLight}`,
            borderRadius: '8px',
            background: selected === 'optionA' ? colors.sand : 'white'
        }}
    >
        Option A
    </button>
    <button onClick={() => handleChoice('optionB')} ...>
        Option B
    </button>
</div>
```

**Text/Essay Input:**
```jsx
<textarea
    value={answer}
    onChange={(e) => setAnswer(e.target.value)}
    onKeyDown={(e) => handleKeyDown(e, evaluatorFunction)}
    disabled={submitted}
    placeholder="Your answer..."
    rows={3}
    style={{ width: '100%', padding: '12px', resize: 'none' }}
/>
```

---

## Sound Feedback

Include these functions in every Experience file:

```javascript
const createAudioContext = () => {
    return new (window.AudioContext || window.webkitAudioContext)();
};

// Success: Ascending triad (C-E-G)
const playSuccessTone = () => {
    try {
        const ctx = createAudioContext();
        const notes = [523.25, 659.25, 783.99];
        const startTime = ctx.currentTime;

        notes.forEach((freq, i) => {
            const oscillator = ctx.createOscillator();
            const gainNode = ctx.createGain();

            oscillator.connect(gainNode);
            gainNode.connect(ctx.destination);

            oscillator.frequency.value = freq;
            oscillator.type = 'sine';

            const noteStart = startTime + (i * 0.1);
            const noteEnd = noteStart + 0.15;

            gainNode.gain.setValueAtTime(0, noteStart);
            gainNode.gain.linearRampToValueAtTime(0.3, noteStart + 0.02);
            gainNode.gain.exponentialRampToValueAtTime(0.01, noteEnd);

            oscillator.start(noteStart);
            oscillator.stop(noteEnd + 0.1);
        });

        setTimeout(() => ctx.close(), 600);
    } catch (e) {
        console.log('Audio not available');
    }
};

// Soft nope: Gentle descending two notes
const playSoftNope = () => {
    try {
        const ctx = createAudioContext();
        const notes = [400, 300];
        const startTime = ctx.currentTime;

        notes.forEach((freq, i) => {
            const oscillator = ctx.createOscillator();
            const gainNode = ctx.createGain();

            oscillator.connect(gainNode);
            gainNode.connect(ctx.destination);

            oscillator.frequency.value = freq;
            oscillator.type = 'sine';

            const noteStart = startTime + (i * 0.12);
            const noteEnd = noteStart + 0.12;

            gainNode.gain.setValueAtTime(0, noteStart);
            gainNode.gain.linearRampToValueAtTime(0.2, noteStart + 0.02);
            gainNode.gain.exponentialRampToValueAtTime(0.01, noteEnd);

            oscillator.start(noteStart);
            oscillator.stop(noteEnd + 0.05);
        });

        setTimeout(() => ctx.close(), 400);
    } catch (e) {
        console.log('Audio not available');
    }
};

// Buzzer: Third strike sound
const playBuzzer = () => {
    try {
        const ctx = createAudioContext();
        const oscillator = ctx.createOscillator();
        const gainNode = ctx.createGain();

        oscillator.connect(gainNode);
        gainNode.connect(ctx.destination);

        oscillator.frequency.value = 150;
        oscillator.type = 'sawtooth';

        const startTime = ctx.currentTime;
        gainNode.gain.setValueAtTime(0.25, startTime);
        gainNode.gain.exponentialRampToValueAtTime(0.01, startTime + 0.3);

        oscillator.start(startTime);
        oscillator.stop(startTime + 0.35);

        setTimeout(() => ctx.close(), 400);
    } catch (e) {
        console.log('Audio not available');
    }
};

// Click: Navigation sound
const playContinueClick = () => {
    try {
        const ctx = createAudioContext();
        const oscillator = ctx.createOscillator();
        const gainNode = ctx.createGain();

        oscillator.connect(gainNode);
        gainNode.connect(ctx.destination);

        oscillator.frequency.value = 600;
        oscillator.type = 'sine';

        const startTime = ctx.currentTime;
        gainNode.gain.setValueAtTime(0, startTime);
        gainNode.gain.linearRampToValueAtTime(0.15, startTime + 0.01);
        gainNode.gain.exponentialRampToValueAtTime(0.01, startTime + 0.08);

        oscillator.start(startTime);
        oscillator.stop(startTime + 0.1);

        setTimeout(() => ctx.close(), 150);
    } catch (e) {
        console.log('Audio not available');
    }
};

// Rabbit Hole: Mysterious/curious sound
const playRabbitHoleSound = () => {
    try {
        const ctx = createAudioContext();
        const notes = [392, 494, 588]; // G4, B4, D5 - ascending mystery
        const startTime = ctx.currentTime;

        notes.forEach((freq, i) => {
            const oscillator = ctx.createOscillator();
            const gainNode = ctx.createGain();

            oscillator.connect(gainNode);
            gainNode.connect(ctx.destination);

            oscillator.frequency.value = freq;
            oscillator.type = 'sine';

            const noteStart = startTime + (i * 0.08);
            const noteEnd = noteStart + 0.2;

            gainNode.gain.setValueAtTime(0, noteStart);
            gainNode.gain.linearRampToValueAtTime(0.2, noteStart + 0.02);
            gainNode.gain.exponentialRampToValueAtTime(0.01, noteEnd);

            oscillator.start(noteStart);
            oscillator.stop(noteEnd + 0.1);
        });

        setTimeout(() => ctx.close(), 500);
    } catch (e) {
        console.log('Audio not available');
    }
};
```

### When to Play Each Sound

| Event | Sound Function |
|-------|----------------|
| Correct answer | `playSuccessTone()` |
| Wrong answer (1st or 2nd attempt) | `playSoftNope()` |
| Wrong answer (3rd attempt) | `playBuzzer()` |
| Continue/Next button | `playContinueClick()` |
| Opening a Rabbit Hole | `playRabbitHoleSound()` |
| Reflection submitted | `playSuccessTone()` |

---

## Navigation Patterns

### Header Component

Every Experience page includes a consistent header with these elements (in order):

1. **Title** — Experience name
2. **Sound Toggle** — Button with Volume2/VolumeX icons
3. **Rabbit Hole Counter** — (if rabbit holes exist) Clickable "🐰 2/5" showing explored/total
4. **Glossary Button** — Book icon + "Glossary" text
5. **Restart Button** — Restart icon

```jsx
const Header = ({ title, subtitle, progress, soundEnabled, onSoundToggle,
                  exploredRabbitHoles, totalRabbitHoles, onRabbitHoleList,
                  onGlossary, onRestart }) => (
    <header style={{
        background: `linear-gradient(135deg, ${colors.primary} 0%, ${colors.primaryLight} 100%)`,
        color: 'white',
        padding: '16px',
        borderRadius: '12px',
        marginBottom: '16px'
    }}>
        <div style={{ display: 'flex', justifyContent: 'space-between', alignItems: 'flex-start' }}>
            <div>
                <h1 style={{ fontSize: '1.25rem', fontWeight: 'bold', marginBottom: '4px' }}>{title}</h1>
                <p style={{ fontSize: '0.875rem', opacity: 0.85 }}>{subtitle}</p>
            </div>
            <div style={{ display: 'flex', gap: '8px', alignItems: 'center' }}>
                {/* Sound Toggle */}
                <button onClick={onSoundToggle} title={soundEnabled ? "Mute sounds" : "Enable sounds"}>
                    {soundEnabled ? /* Volume2 icon */ : /* VolumeX icon */}
                </button>

                {/* Rabbit Hole Counter (if applicable) */}
                {totalRabbitHoles > 0 && (
                    <button
                        onClick={onRabbitHoleList}
                        style={{
                            display: 'flex',
                            alignItems: 'center',
                            gap: '4px',
                            background: colors.rabbitHoleLight,
                            color: colors.rabbitHole,
                            padding: '4px 10px',
                            borderRadius: '12px',
                            fontSize: '13px',
                            fontWeight: '500',
                            border: 'none',
                            cursor: 'pointer',
                        }}
                    >
                        {/* Rabbit icon */}
                        <span>{exploredRabbitHoles}/{totalRabbitHoles}</span>
                    </button>
                )}

                <button onClick={onGlossary} title="Glossary">
                    {/* Book icon */} Glossary
                </button>
                <button onClick={onRestart} title="Restart">
                    {/* Restart icon */}
                </button>
            </div>
        </div>

        {/* Progress bar */}
        <div style={{ marginTop: '16px' }}>
            <div style={{ display: 'flex', justifyContent: 'space-between', fontSize: '0.75rem', opacity: 0.7, marginBottom: '4px' }}>
                <span>Progress</span>
                <span>{progress}%</span>
            </div>
            <div style={{ height: '8px', background: 'rgba(255,255,255,0.2)', borderRadius: '4px' }}>
                <div style={{
                    height: '100%',
                    width: `${progress}%`,
                    background: colors.accent,
                    borderRadius: '4px',
                    transition: 'width 0.3s ease'
                }} />
            </div>
        </div>
    </header>
);
```

### Navigation Links

**Within a Moment:**
```
Arrival → Experience 1 → Experience 2 → ... → Experience N → Reflection → Departure
```

**Back to Time Machine:**
Every page includes a "Return to Time Machine" link in the header.

**Between Moments:**
The Departure page includes "Related Moments" links to other moments.

---

## Historical Notes

### Placement

- **Arrival pages:** Layered structure with Historical Note as third section
- **Experience pages:** No separate historical note (context established in Arrival)
- **Home page:** Historical fiction note at bottom of main content

### Content by Moment

**Before the Markets (~3500 BCE):**
> This scenario is imagined. We have no written records from this period—writing itself hadn't been invented yet. The specific characters, conversations, and settings are fictional.
>
> In fact, anthropologists have found no evidence that "pure barter economies" ever existed. Pre-monetary exchange appears to have relied more on gift-giving, reciprocity within kin groups, and informal credit than on the spot trades we'll depict here.
>
> So why use this scenario? Because the *problems* are real. Search costs, the double coincidence of wants, information asymmetry—these frictions exist in any exchange system. By stripping away the institutions that normally help (markets, money, shared price information), we can see these problems clearly.
>
> Think of this as a thought experiment in historical costume, not a documentary.

**Scribes of Babylon (~1800 BCE):**
> While Babylonian scribes did keep detailed records on clay tablets, the specific scenarios and characters in this moment are fictional. The tablet formats shown are simplified for teaching purposes—actual cuneiform records were more complex.
>
> Over 500,000 cuneiform tablets have been found from ancient Mesopotamia, many containing accounting records. We know a great deal about how Babylonian record-keeping worked. The situations you'll encounter are grounded in what these records tell us.

---

## Terminology Guidelines

### Words to Avoid

| Avoid | Use Instead | Reason |
|-------|-------------|--------|
| measure / measuring stick | common standard / standard for comparison | "Measure" implies false precision |
| the value of wool | what wool can command | Value is relational, not intrinsic |
| wool is worth 30 barley | wool commands 30 barley | Same |
| posted prices | shouted rates (Act I) | No writing exists in 3500 BCE |
| T-account | two-column tablet (Act II) | Anachronistic term |
| double-entry | coordinated records / tablets that speak with one voice | Same |
| debit/credit | received/distributed | Same |
| coherent / cohere | line up / consistent | Plain language |
| numeraire | common standard | Technical jargon |

### Experience-First Naming

Students should experience a concept before learning its technical name.

**Pattern:**
1. Students experience the problem/phenomenon
2. Students work through the implications
3. THEN introduce the formal term: "This process has a name: **[term]**."

**Example:** Students watch Kira profit from trading cycles → Students discover rates must "line up" → THEN: "This process has a name: **arbitrage**."

---

## Mobile Responsiveness

### Key Requirements

1. **Touch targets:** Minimum 44×44 pixels for all interactive elements
2. **Input font size:** Minimum 16px to prevent iOS zoom
3. **Layouts:** Stack side-by-side elements on mobile
4. **Input width:** Minimum 80px for numeric inputs
5. **No horizontal scroll:** Test at 320px width

### Responsive Patterns

```jsx
// Use CSS media queries or conditional styles
const cardStyle = {
    display: 'grid',
    gridTemplateColumns: window.innerWidth > 768 ? '1fr 1fr' : '1fr',
    gap: '16px'
};
```

---

## Testing Checklist

### Before Submitting Any Page

**Functionality:**
- [ ] All questions evaluate correctly
- [ ] Three-strike system works for each question
- [ ] Hints appear on 1st and 2nd incorrect attempts
- [ ] Answer revealed on 3rd strike
- [ ] Sound feedback plays (success, soft nope, buzzer, click)
- [ ] Progress bar updates correctly
- [ ] Enter key submits answer (all text inputs and textareas)
- [ ] Placeholder text is generic ("Your answer...") — does NOT reveal answer format

**Rabbit Holes (if applicable):**
- [ ] Rabbit Hole buttons display correctly (dashed border, rabbit icon)
- [ ] Rabbit Hole modals open and close properly
- [ ] Explored rabbit holes show checkmark
- [ ] Rabbit Hole counter in header shows correct count
- [ ] Rabbit Hole List Modal accessible from header counter
- [ ] Rabbit hole sound plays when opening

**Deep Dives (if applicable):**
- [ ] Deep Dive links display correctly
- [ ] Links navigate to correct Deep Dive pages
- [ ] Deep Dive pages have "Return to Experience" link

**Navigation:**
- [ ] All phases/sections reachable
- [ ] Continue buttons advance correctly
- [ ] "Return to Time Machine" link works
- [ ] No dead ends or blank screens

**Historical Context:**
- [ ] Accounting connection appears first (Arrival pages)
- [ ] Historical note present and accurate
- [ ] Terminology follows guidelines (no anachronisms)

**Mobile (Test at 320px width):**
- [ ] All content visible without horizontal scroll
- [ ] Touch targets ≥ 44px
- [ ] Inputs large enough to tap
- [ ] Text readable (≥ 14px body, ≥ 16px inputs)
- [ ] No overlapping elements

**Visual:**
- [ ] Colors match palette
- [ ] Consistent spacing
- [ ] No broken layouts
- [ ] Character encoding correct (—, ", ', etc.)

---

## Version History

| Date | Version | Changes |
|------|---------|---------|
| 2026-01-30 | 1.0 | Initial Time Machine standards document |

---

## Quick Reference

```
NAVIGATION FLOW
---------------
Home (index.html)
    ↓ Select topic or moment
Arrival
    ↓
Experience 1 → Experience 2 → ... → Experience N
    ↓
Reflection
    ↓
Departure → Related Moments or Home

SOUND QUICK REFERENCE
---------------------
Correct answer:     playSuccessTone()
Wrong (1st/2nd):    playSoftNope()
Wrong (3rd):        playBuzzer()
Navigation:         playContinueClick()
Rabbit Hole open:   playRabbitHoleSound()

ENRICHMENT CONTENT
------------------
Rabbit Hole:  Short (1-3 min), modal overlay, stays in experience
Deep Dive:    Long (5-15 min), separate page, full mini-tutorial

TERMINOLOGY QUICK REFERENCE
---------------------------
Before the Markets: "shouted rates" not "posted prices"
Scribes of Babylon: "two-column tablet" not "T-account"
General: "line up" not "cohere"
General: "what X can command" not "the value of X"
General: Introduce technical terms AFTER experience
```
