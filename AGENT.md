# "Do next"

1. Open `ORDER.md`. Take the rows from the top.
2. For each row, read only that repo's `tracker/STATUS.md`. Skip the row if its phase shows all tasks done.
3. The first unfinished row is the target. Clone that repo and follow **its own `AGENT.md`**.
4. In its phase file, take the first task not marked `[x]`. Do **one task**.
5. Check it against "Done when". Update that repo's tracker, commit with the task ID, push to `main`.
6. Reply with: repo, task ID, result, how it was checked, and what comes next.

## Rules

- Write logs, notes, decisions and archives **in the target repo** (`tracker/` notes, `DECISIONS.md`), never here.
- Do not edit this repo during tasks.
- The target repo must make sense on its own after this repo is deleted.
- Blocked (`[!]`): record why in the target repo and tell the owner. Move to a later row only if it does not
  depend on the blocked task.
- A decision only the owner can make: ask, with a proposed default. Record the answer in the target repo.
- If an earlier phase has cleared a "Blocked" line in another repo's `STATUS.md`, update it when you get there.
- Synthetic data only. Never commit tokens, keys or patient data.
- Access: use repos attached to the chat, or ask the owner for a token. Never save a token in any file.
