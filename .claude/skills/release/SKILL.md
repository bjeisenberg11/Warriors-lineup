---
name: release
description: Ship a change to the Warriors lineup app — bump BUILD, update the handoff and roadmap, push to main and report the new BUILD. Use at the end of every session that changed the app.
---

# Release

1. **Live or preview?** Design trials go in `preview/index.html` only. Copy a change into the live `index.html` only when the owner has said "make it live" (asset paths differ: preview uses `../`).
2. **Bump `BUILD`.** Set `const BUILD  = "YYYY-MM-DD.HHMM"` to the current Chicago date and time in each file you changed. Skip only if the session changed docs alone.
3. **Sanity check.** `FIREBASE_CONFIG` is the real config and `TEAM_ID` is the real team (not a test value). The `LOGIC:BEGIN`–`LOGIC:END` block is still DOM-free.
4. **Rewrite `docs/handoff.md`.** Update "Last updated", "Live BUILD", what changed, what's in preview, anything half-done, known issues. Replace stale lines; don't append a log.
5. **Update `docs/roadmap.md`** if the owner decided anything.
6. **Commit and push to `main`.**
7. **Tell the owner** the new `BUILD` (that's what Check for update shows) and whether it went to live or `/preview/`. GitHub Pages publishes in about a minute.
