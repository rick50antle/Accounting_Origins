# Tablet Format Specification

## Purpose

This document defines the standard format for displaying tablets (T-accounts) across all tutorials in the Accounting Origins project. All tablet presentations must follow this two-column format for consistency.

---

## Standard T-Account Tablet Format

```
┌─────────────────────────────────────────────┐
│            [TABLET TITLE]                   │
│         e.g. BARLEY COUNT / GRANARY         │
├─────────────────────┬───────────────────────┤
│      RECEIVED       │     DISTRIBUTED       │
│      (Inflows)      │      (Outflows)       │
├─────────────────────┼───────────────────────┤
│ Carried forward: X  │ To Construction: Y    │
│ From Tax: Z         │ To Losses: W          │
│ From Fields: A      │                       │
├─────────────────────┼───────────────────────┤
│ Total: [sum]        │ Total: [sum]          │
└─────────────────────┴───────────────────────┘

         RECEIVED  −  DISTRIBUTED
           [X]     −     [Y]

            SHOULD REMAIN
              [Balance]
```

---

## Component Structure

### Required Elements

1. **Tablet Title** — Centered at top (e.g., "BARLEY COUNT", "GRANARY TABLETS", "LOSSES TABLETS")

2. **Two-Column Header**
   - Left: "RECEIVED" (or "INFLOWS")
   - Right: "DISTRIBUTED" (or "OUTFLOWS")

3. **Entry Rows** — Each row spans both columns
   - Left side: Source and amount (e.g., "From Tax Collector: 50 garu")
   - Right side: Destination and amount (e.g., "To Construction: 170 garu")
   - Entries align to their respective columns
   - Empty cells are acceptable (not all rows have both inflow and outflow)

4. **Column Totals** — Bottom of each column
   - Left: "Total: [sum of inflows]"
   - Right: "Total: [sum of outflows]"

5. **Balance Calculation** — Below the tablet
   - Shows: RECEIVED − DISTRIBUTED
   - With actual numbers: [inflow total] − [outflow total]

6. **Balance Result** — "SHOULD REMAIN" with the calculated balance

---

## Visual Styling

### Colors (from project palette)

| Element | Color | Hex |
|---------|-------|-----|
| Tablet background | Clay | #c4a574 |
| Tablet border | Clay Dark | #a08050 |
| Header background | Clay Light | #e8dcc8 |
| Text | Earth Dark | #5c4d3d |
| Totals/Balance | Primary (Yale Blue) | #00356b |
| Column divider | Earth Light | #d4c4a8 |

### Typography

- **Title:** Bold, centered, larger font
- **Column headers:** Bold, centered within column
- **Entries:** Regular weight, left-aligned within column
- **Amounts:** Monospace or tabular figures for alignment
- **Totals:** Bold
- **Balance:** Bold, larger font

---

## React Component Template

```jsx
const TAccountTablet = ({ title, received, distributed, showBalance = true }) => (
  <div 
    className="rounded-lg border-2 overflow-hidden mb-4"
    style={{ backgroundColor: colors.clay, borderColor: colors.clayDark }}
  >
    {/* Title */}
    <div 
      className="py-2 text-center font-bold border-b-2"
      style={{ backgroundColor: colors.clayLight, borderColor: colors.clayDark, color: colors.earthDark }}
    >
      {title}
    </div>
    
    {/* Two-column header */}
    <div className="grid grid-cols-2 border-b-2" style={{ borderColor: colors.clayDark }}>
      <div 
        className="py-2 text-center font-bold border-r"
        style={{ borderColor: colors.earthLight, color: colors.earthDark }}
      >
        RECEIVED
      </div>
      <div className="py-2 text-center font-bold" style={{ color: colors.earthDark }}>
        DISTRIBUTED
      </div>
    </div>
    
    {/* Entry rows */}
    <div className="grid grid-cols-2">
      {/* Left column - Received/Inflows */}
      <div className="border-r p-3 space-y-1" style={{ borderColor: colors.earthLight }}>
        {received.map((entry, i) => (
          <div key={i} className="flex justify-between text-sm">
            <span style={{ color: colors.earthDark }}>{entry.label}:</span>
            <span className="font-mono" style={{ color: colors.primary }}>{entry.value}</span>
          </div>
        ))}
        <div className="flex justify-between pt-2 border-t font-bold" style={{ borderColor: colors.earthLight }}>
          <span style={{ color: colors.earthDark }}>Total:</span>
          <span className="font-mono" style={{ color: colors.primary }}>
            {received.reduce((sum, e) => sum + (e.amount || 0), 0)} {received[0]?.unit || 'garu'}
          </span>
        </div>
      </div>
      
      {/* Right column - Distributed/Outflows */}
      <div className="p-3 space-y-1">
        {distributed.map((entry, i) => (
          <div key={i} className="flex justify-between text-sm">
            <span style={{ color: colors.earthDark }}>{entry.label}:</span>
            <span className="font-mono" style={{ color: colors.primary }}>{entry.value}</span>
          </div>
        ))}
        <div className="flex justify-between pt-2 border-t font-bold" style={{ borderColor: colors.earthLight }}>
          <span style={{ color: colors.earthDark }}>Total:</span>
          <span className="font-mono" style={{ color: colors.primary }}>
            {distributed.reduce((sum, e) => sum + (e.amount || 0), 0)} {distributed[0]?.unit || 'garu'}
          </span>
        </div>
      </div>
    </div>
    
    {/* Balance calculation */}
    {showBalance && (
      <div 
        className="border-t-2 p-3 text-center"
        style={{ backgroundColor: colors.clayLight, borderColor: colors.clayDark }}
      >
        <div className="text-sm mb-1" style={{ color: colors.earthDark }}>
          RECEIVED − DISTRIBUTED
        </div>
        <div className="font-mono text-lg font-bold" style={{ color: colors.primary }}>
          {received.reduce((sum, e) => sum + (e.amount || 0), 0)} − {distributed.reduce((sum, e) => sum + (e.amount || 0), 0)}
        </div>
        <div className="mt-2 text-sm font-bold" style={{ color: colors.earthDark }}>
          SHOULD REMAIN
        </div>
        <div className="font-mono text-xl font-bold" style={{ color: colors.primary }}>
          {received.reduce((sum, e) => sum + (e.amount || 0), 0) - distributed.reduce((sum, e) => sum + (e.amount || 0), 0)} {received[0]?.unit || 'garu'}
        </div>
      </div>
    )}
  </div>
);
```

---

## Usage Examples

### Example 1: Granary Tablet

```jsx
<TAccountTablet
  title="GRANARY TABLETS"
  received={[
    { label: 'Carried forward', value: '2,970 garu', amount: 2970, unit: 'garu' },
    { label: 'From Royal Fields', value: '150 garu', amount: 150, unit: 'garu' },
    { label: 'From Tax Collector', value: '50 garu', amount: 50, unit: 'garu' }
  ]}
  distributed={[
    { label: 'To Construction', value: '170 garu', amount: 170, unit: 'garu' }
  ]}
/>
```

### Example 2: Losses Tablet

```jsx
<TAccountTablet
  title="LOSSES TABLETS"
  received={[
    { label: 'From Granary (rats)', value: '2 sila', amount: 2, unit: 'sila' },
    { label: 'From Granary (spillage)', value: '1 sila', amount: 1, unit: 'sila' }
  ]}
  distributed={[]}
  showBalance={true}
/>
```

### Example 3: Side-by-Side Tablets (for coordinated system)

```jsx
<div className="grid md:grid-cols-2 gap-4">
  <TAccountTablet
    title="GRANARY TABLETS"
    received={[...]}
    distributed={[
      { label: 'To Losses', value: '2 sila', amount: 2, unit: 'sila' }
    ]}
  />
  <TAccountTablet
    title="LOSSES TABLETS"
    received={[
      { label: 'From Granary', value: '2 sila', amount: 2, unit: 'sila' },
      { label: 'Cause noted', value: 'Rats, NW wall', amount: 0 }
    ]}
    distributed={[]}
  />
</div>
```

---

## Variations

### Compact Version (without balance calculation)

For situations where only the tablet contents matter, not the running balance:

```jsx
<TAccountTablet
  title="TAX COLLECTOR TABLETS"
  received={[...]}
  distributed={[...]}
  showBalance={false}
/>
```

### With Verification Badge

Add a verification indicator when records have been confirmed against physical count:

```jsx
{showVerified && (
  <div className="flex justify-center pt-2">
    <span 
      className="text-xs px-2 py-1 rounded" 
      style={{ backgroundColor: colors.successBg, color: colors.success }}
    >
      ✓ Verified by physical count
    </span>
  </div>
)}
```

### With Cause/Note Field (for Losses tablets)

When recording the reason for a loss:

```jsx
received={[
  { label: 'From Granary', value: '2 sila', amount: 2, unit: 'sila' },
  { label: 'Cause noted', value: 'Rats, northwest wall', amount: 0 }
]}
```

---

## Terminology by Context

| Tablet Type | Left Column | Right Column |
|-------------|-------------|--------------|
| General | RECEIVED | DISTRIBUTED |
| Granary | RECEIVED | DISTRIBUTED |
| Tax Collector | COLLECTED | DELIVERED |
| Losses | INFLOWS | (usually empty) |
| Construction | RECEIVED | USED |

---

## Common Mistakes to Avoid

1. **Don't use vertical list format** — Always use two-column T-account structure
2. **Don't omit the balance calculation** — Unless specifically using `showBalance={false}`
3. **Don't mix terminology** — Be consistent with RECEIVED/DISTRIBUTED or INFLOWS/OUTFLOWS within a tablet
4. **Don't forget totals** — Each column must show its total
5. **Don't use the old `TabletDisplay` component** — Replace with `TAccountTablet`

---

## Migration Notes

The old `TabletDisplay` component showed entries as simple label/value rows:

```jsx
// OLD - DO NOT USE
<TabletDisplay 
  title="Granary Records"
  entries={[
    { label: 'Previous Balance', value: '55 buru 5 garu' },
    { label: 'Disbursed to Losses', value: '-2 sila' },
    { label: 'New Balance', value: '55 buru 4 garu 8 sila' }
  ]}
/>
```

This must be converted to the two-column T-account format:

```jsx
// NEW - CORRECT FORMAT
<TAccountTablet
  title="GRANARY TABLETS"
  received={[
    { label: 'Previous balance', value: '55 buru 5 garu', amount: 5550, unit: 'garu' }
  ]}
  distributed={[
    { label: 'To Losses', value: '2 sila', amount: 2, unit: 'sila' }
  ]}
/>
```

---

## File Manifest

| File | Description |
|------|-------------|
| Tablet-Format-Specification.md | This document |

---

## Tutorials Requiring Update

The following tutorials should be reviewed to ensure tablet displays conform to this specification:

- [ ] Tutorial 2.1: The Scribe's Craft
- [ ] Tutorial 2.2: Inconsistent Reports
- [ ] Tutorial 2.3: The Investigation
- [ ] Tutorial 2.4: Tablets That Speak with One Voice
- [ ] Tutorial 2.5: The Discipline of Balance ← **Current focus**
- [ ] Tutorial 2.6: The King's Dilemma
- [ ] Tutorial 2.7: Value Tracking
