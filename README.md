# Legacy — For Vyaan Chezhiyan

A personal 25-year wealth-building tracker: monthly SIP logging for the
first 10 years (BUILD phase, 100% equity), then 15 years of compounding
with no new contributions, targeting age 25.

## What's inside

- **Home** — countdown to SIP stop (30 Nov 2036), corpus projection at
  10% / 12% / 14%, streak and discipline score, next SIP due
- **Log** — record each month's SIP amount, corpus value and note
- **Grow** — corpus builder: test returns from 8%–16%
- **Plan** — year-by-year ledger, allocation and glide path
- **Insights** — milestones (₹10L → ₹5 Cr) and ahead/behind schedule
- **Letter** — a letter to be read at 18 & 25, editable in-app

Planned path shown in the app: ~₹68.0L invested over 10 years →
~₹91.6L at Year 10 → ~₹5.02 Cr at Year 25 (at 12%). Projections are
illustrations, not guarantees; expenses and taxes are not deducted.

## Running it

Open `index.html` in a browser, or serve the folder with any static host
(e.g. GitHub Pages). No build step.

## Data & privacy

This was exported from a Meta AI artifact. The Meta runtime scripts were
removed, and the artifact's records backend (`investment_logs`,
`letter_to_vyaan`) is replaced by a small `localStorage` shim in
`index.html`, so logs and the letter are saved **in your browser only** —
they do not sync between devices, and clearing browser data erases them.
Use the in-app Export regularly as a backup.

The page contains personal names and financial plan details, and has no
login. It is published publicly at the owner's request; anyone can view
the plan details, but logged data stays in each visitor's own browser.

## Note on source

`index.html` is the compiled/minified React bundle from the artifact
export, not the original component source. It runs as-is, but future
changes are far easier from the original source if you still have it.
