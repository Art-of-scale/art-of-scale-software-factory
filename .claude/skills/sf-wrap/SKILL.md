---
name: sf-wrap
description: End a coding session cleanly - record what changed, what is next, and one lesson. Use when the Owner says "wrap up", "let's stop", "/sf-wrap", or when a session gets long.
---

# Wrap the session

1. Make sure everything is committed and pushed (or the pull request is open at Level 5).
2. Update `docs/PROGRESS.md`: current level, what was done today (bullets), the next 1–3 tasks, open questions for the Owner. If any Level 3 entry test is still ✗, list those items first under "Next" (Part 1 of `docs/AFTER-THE-LAB.md`).
3. Add CHANGELOG lines for anything shipped. If this is at least the second wrap note in `docs/PROGRESS.md`, tick `l3-wrap` in `docs/PASSPORT.md`.
4. Ask the Owner one question: "What one thing would have made today faster?" If it is a repeatable lesson, add it to AGENTS.md §7.
5. Show a 5-line wrap: done · live link · next task · one coach tip for next time · level status.
6. Suggest: "Start a fresh session for the next task and say 'continue my build'. I'll pick up from docs/PROGRESS.md." Always use exactly this phrase, "continue my build", at every level.
7. End with: "Three words from today?" The Owner answers with three words that sum up what they learned or felt. Write them in `docs/PROGRESS.md` under today's date. Do not comment on them beyond one line.
