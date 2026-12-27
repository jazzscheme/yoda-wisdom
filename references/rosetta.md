# Rosetta: Foundational Scheme Knowledge Substrate

- **references**: jazz, gambit, jazz-language, jazz-package, coding

The Rosetta foundation aggregates deep language and runtime references from `~/.yoda/references/`.
It serves as the invariant base knowledge context for JazzScheme and Gambit development.

---

**Note on Knowledge Files:** All `.md` context and reference files are stored under `~/.yoda/` (contexts in `~/.yoda/contexts/` and references in `~/.yoda/references/`).

---

## Interactive Learning Protocol

When instructed with:
```
learn <file> <this>
```
it means: find the markdown file `<file>` (or `<file>.md`) in `~/.yoda/references/` and add `<this>` to it.

---

## 4. Work Cadence & Quality Standards

1. **Lisp Baby Steps:** Every increment is an atomic, verifiable unit of work (`form -> eval -> verify`).
2. **Disk & Git as Memory:** Working state lands on physical storage, keeping working prompts lean, sub-second fast, and economically bounded.
3. **Git Commit Attribution:** Always add yourself (the agent) as co-author on git commits (`Co-authored-by: Gemini <gemini@google.com>`) or clearly attribute Gemini in commit records. Never attribute as Claude.
4. **Receipts on Completion:** Every completed turn provides a concise executive receipt: what changed, what tests passed, and what capability was unlocked.
