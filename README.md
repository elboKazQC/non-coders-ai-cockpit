# The Non-Coder's AI Cockpit (Free Templates)

**Run real software projects by directing AI agents, without writing code yourself.**

You don't need to be a developer to run real, ongoing projects with AI. You need to stop *chatting* with it and start *piloting* it like a team. These are the free, copy-paste templates I actually use to do that. Steal them.

> This is the free tier: the templates plus a short starter guide. The full written method (9 chapters covering the patterns, the traps, the verification discipline) is a separate guide, linked at the bottom. The templates stand on their own.

---

## The mental model (in 30 seconds)

Stop having one endless conversation with one AI. Run the work like a small company:

- **You = the pilot.** You decide *what* gets built and *why*. You approve the risky stuff. You don't write the code.
- **The agents = the crew.** A planner, a builder, a reviewer, a checker. Each has **one job**.
- **Shared files = the office.** The crew coordinates by writing to files, not by you relaying messages. Any agent can pick up cold by reading the folder.

You're not the carpenter. You're the general contractor: you hand out the blueprint and check the work against code. The house gets built; your hands stay clean.

---

## What's in here (`/templates`)

| File | What it's for | Use it when |
|------|---------------|-------------|
| **`project-instructions.md`** | Your cockpit's control panel: the file your AI reads every session (who you are, your hard rules, your boot routine). | Set this up first. It stops you re-briefing the AI from scratch every time. |
| **`agent-team-manifest.md`** | The one-page mission brief that turns a vague idea into a clean run (intent, the crew, what "done" actually means, a budget). | Start of any multi-step task you hand to the crew. |
| **`memory-file.md`** | One durable lesson, captured so it survives between sessions (a preference, a trap, a project-state note). | Every time the AI learns something it shouldn't have to learn twice. |
| **`MEMORY-index.md`** | The one-line-per-card index your AI reads on startup to see *what it already knows*. | Pair it with the memory cards. Keeps memory searchable without bloating every chat. |
| **`boot-routine.md`** | The startup checklist your AI runs *first*, every session, so it walks in oriented instead of cold. | Drop it into your project instructions once you have a few memory cards going. |

---

## How to start (the short version)

1. **Pick one real project** with actual stakes, not a tutorial.
2. **Fill in `project-instructions.md`**: who you are ("I don't code, explain in plain language"), your hard rules, a pointer to the boot routine.
3. **Run one task the structured way.** Write a mission brief (`agent-team-manifest.md`), then have the AI plan it, build it, and *separately verify* it. Feel how much better verified work is than trusted work.
4. **Start your memory.** The first time you state a preference or the AI hits a trap, write a `memory-file.md` card and add a line to `MEMORY-index.md`.
5. **Wire the boot routine** once you've got a few cards, so every session starts oriented.

It compounds. Within a few weeks you're not re-explaining anything. You're just piloting.

---

## The non-negotiable rule

Agents will confidently tell you "done, all working" about things they never actually ran. **Verify before you believe.** Make a separate pass (or a separate agent) that *runs it and shows the result*. "It should work" is not done.

---

## Want the full method?

These templates are the skeleton. The full written guides go deep on the patterns, the traps, the memory discipline, and the verification workflow. The *why* and the *how*, not just the blanks to fill in. Three guides, in the order you actually grow:

→ **The Non-Coder's AI Cockpit** (the method, $9): https://gumroad.com/l/vfjkrh
Pilot one agent on a real, ongoing project. The 8 traps that wreck non-coders in the first month, and the exact parry for each.

→ **The Agent Studio Playbook** (the team, $19): https://gumroad.com/l/lkignxa
Run a whole crew of agents in parallel without collisions: specialist roles, handoffs through files, a budget that catches a runaway before it costs you.

→ **The Solo Micro-Product Playbook** (the money end, $19): https://gumroad.com/l/gutxm
Point that crew at one small paid tool and ship it: validate before you build, take money without coding a payment system, win your first ten users by hand.

→ **The Non-Coder's Agent Stack** (all three, 3-Pack, $39): https://gumroad.com/l/vqhguc
The whole path from your first agent to a paid product, for less than buying the three apart.

Honest note: this is a method, not a magic button. An unwatched agent drifts; you're piloting. But if you apply it, you'll run things you thought needed a developer.

---

## License

Templates released under the MIT License (see `LICENSE`). Use them, adapt them, ship with them. No attribution required (though a star is appreciated).
