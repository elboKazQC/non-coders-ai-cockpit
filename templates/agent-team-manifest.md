# Mission Brief: {short name of this run}

> Copy this file into a new folder per run, e.g. `runs/2026-01-15-add-csv-export/manifest.md`.
> You (the pilot) fill this in BEFORE spawning any agent. It's the brief the whole crew reads.
> Fill in every `{...}`. Delete the guidance lines once you're comfortable.

## Intent
{One sentence, in your own words: what you want and why. Example: "Add a button that exports the report as a CSV file, because users keep asking to open it in a spreadsheet."}

## Team for this run
{Which roles you're using. Most runs need 3-4, not all of them.
Example: Architect (plan) → Builder (code) → Verifier (prove it works).}

## Done criteria (concrete and checkable)
> If you can't write these as things someone could TICK OFF, the task isn't clear enough to delegate yet. Make each one observable.
- [ ] {e.g. Clicking "Export" downloads a file named report.csv}
- [ ] {e.g. The file opens in a spreadsheet with columns: Date, Item, Amount}
- [ ] {e.g. The app shows a "Download ready" message and logs no errors}

## Constraints (non-negotiable for this run)
- {e.g. Don't touch the existing report screen layout}
- {e.g. Build on the current code, no rewrites}
- {e.g. Nothing public/shareable in the output (OPSEC)}

## Rough effort budget
{Your gut estimate of how big this is: small / medium / large, or a rough time/cost.
This is your trip-wire: if a run blows WAY past it, stop and look, because something's off.}

## Plan of agents (sequence; mark any that can run in parallel)
1. {role}: {one-sentence mission for this agent}
2. {role}: {one-sentence mission}
3. {role}: {one-sentence mission}
> Rule: agents that touch the SAME file must run one after another, never in parallel.

## State (tick as you go)
- [ ] Step 1: {role}, {file it will write, e.g. plan.md}
- [ ] Step 2: {role}, {file, e.g. implementation.md}
- [ ] Step 3: {role}, {file, e.g. verify.md}

## Pilot's log (your notes as the run unfolds)
{Where you jot decisions: when you change direction, re-run an agent, or approve something risky. Future-you will thank present-you.}

## ESCALATE (if an agent hits a wall)
{If an agent must stop because it found something risky, ambiguous, or that could cost real money/data, it writes the reason here and halts. You decide the next move.}

## Outcome (fill in at the end)
{Two sentences for the archive: what shipped, and anything worth remembering. Consider turning a lesson here into a memory card.}
