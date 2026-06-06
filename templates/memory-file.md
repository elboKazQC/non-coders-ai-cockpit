---
name: {short_snake_case_id, e.g. pref_one_line_verdict_first}
description: "{one line, plain language. What this lesson is. Make it searchable: a future agent should grasp it from this line alone}"
type: {preference | technical-lesson | project-state}
status: active
date: {YYYY-MM-DD}
---

# {Readable title of the lesson}

## What happened (context, dated)
{When and why this came up, in 1-3 sentences. The concrete situation.
Example: "2026-01-15: the agent reported a config save as 'done', but the file was actually empty. The save tool returned success even though nothing was written."}

## Why it matters
{The stakes. Why a future agent needs to know this, in 1-2 sentences.
Example: "Trusting the tool's 'success' silently corrupted the config and broke the next run. This will keep happening until it's checked."}

## How to apply it
{The concrete change in behavior: what to DO differently from now on.
Example: "After any write to an important file, read the file back and confirm the content is actually there before reporting done. Never trust the save tool's success message alone."}

---

> Notes on using this template:
> - ONE lesson per file. If you're capturing two things, make two cards.
> - Keep it ~10-15 lines total. The detail that doesn't fit probably isn't durable.
> - Only write it if it's NON-OBVIOUS, DURABLE, and NOT already captured elsewhere. No duplicates, because duplicates drift apart and you stop trusting any of them.
> - When a lesson becomes FALSE, don't delete it: change `status:` to `superseded`. You keep the history without acting on the stale version.
> - For anything private (personal, financial, internal), keep these files local; don't let them sync to any public place.
> - After creating a card, add a one-line entry for it in your MEMORY.md index.
