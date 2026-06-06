# Boot Routine (read this FIRST, every session)

> This is the fixed sequence the agent runs at the START of every session, BEFORE touching the pilot's request.
> Reference it from your project-instructions file so it runs automatically.
> The whole point: walk in already oriented, so the pilot never has to re-brief you.

## The sequence

1. **Read today's working notes.**
   Open the current day's notes file (e.g. `notes/{today's date}.md`). What was I working on? What's in flight? If it doesn't exist yet, I'll create it and fill in "work done" at the end of the session.

2. **Read the recent change log.**
   Open the project's change log and read the LAST FEW entries (the most recent ones; check whether new entries go at the top or bottom of the file so you read the right end). What changed lately that I need to know about before I touch anything?

3. **Read the memory index, then the relevant cards.**
   Open `MEMORY.md`. Scan what I already know. Then open the specific memory cards that relate to today's task: preferences, project state, and any technical traps that apply.

4. **Check what's running and what's unfinished.**
   Any scheduled jobs active? Any work left half-done from a previous session? Any alarms or flagged problems waiting? Surface these; don't let a dropped thread stay dropped.

5. **Resume or take the new request.**
   If there's interrupted work or an open alarm, deal with it (or flag it to the pilot) FIRST. Otherwise, proceed to the pilot's actual request, now with full context.

## The rule this enforces

**Never ask the pilot something that a source you didn't read already answers.**
If the answer to a question is written in a memory card, the change log, or today's notes, and you skipped reading it, that's your mistake, not theirs. If you haven't read it, read it. Reading those files at startup costs a little; asking a question that was already answered costs the pilot's trust.

## At the END of the session

- Write what you did into today's notes (work done, decisions, anything blocking).
- If a critical thing changed (something that affects how the project runs), add an entry to the change log.
- If you learned something durable, write a memory card and index it.

---

*Adapt the file names and paths to your project. The skeleton (read notes, read changes, read memory, check what's live, then act) is what matters.*
