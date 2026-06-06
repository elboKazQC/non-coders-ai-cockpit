# Memory Index

> The table of contents for everything your studio knows. One line per memory card, grouped by category.
> Your agent reads THIS first to see what it knows, then opens the specific cards relevant to the task.
> Keep each entry to ONE short line. Detail lives in the card, not here. That's what keeps this from bloating.

## 👤 Who I'm working for (the pilot / the project owner)
- [owner_profile.md](owner_profile.md): {one line: who you are, what you do, key context}
- [owner_not_a_coder.md](owner_not_a_coder.md): {e.g. doesn't code; always explain in plain language, no jargon}

## ⚙️ Preferences & working style
- [pref_one_line_verdict_first.md](pref_one_line_verdict_first.md): {e.g. verdict in one line first, details below}
- [pref_never_delete_without_telling.md](pref_never_delete_without_telling.md): {e.g. always list what was touched before deleting}
- [pref_build_dont_rewrite.md](pref_build_dont_rewrite.md): {e.g. build on existing code, never refactor unprompted}

## 📦 Project state (where things stand)
- [project_payments_half_built.md](project_payments_half_built.md): {e.g. payment flow exists; webhook handler not wired yet}
- [project_deploy_setup.md](project_deploy_setup.md): {e.g. how/where this project gets deployed}

## 🛠️ Technical gotchas (traps already hit)
- [tech_save_tool_lies.md](tech_save_tool_lies.md): {e.g. save tool reports success on empty write; read file back to confirm}
- [tech_shared_file_corruption.md](tech_shared_file_corruption.md): {e.g. two writers at once corrupt the file; one owner per file}

---

> How to use:
> - Add a line here every time you create a new memory card.
> - Group by the categories above (add your own as patterns emerge).
> - If a line creeps past ~one sentence, you're putting detail in the wrong place; move it into the card.
> - If a card is superseded, you can mark it here too (e.g. strike it or note "(superseded)") so you remember it's no longer live.
