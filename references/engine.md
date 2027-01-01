# Execution Engine: Goals, Steps, Receipts, and Steering

This reference specifies the operational protocol for AI pair programming in Jedi.
The engine structures execution hierarchically to keep context lean, progress transparent, and code delivery verifiable.

> **HUGE RULE: NO DEFENSIVE CODING.**
> Never add speculative `#f` / `null` guards, silent fallbacks, or empty-list returns (`'()`) to hide missing state or uninitialized collaborators (like `(and cataloguer ...)` or `(if (not entry) '() ...)`). Let it fail loudly at the point of misuse so the root cause is immediately visible and fixed.

---

## 1. Execution Hierarchy

- **Task (Macro / User Mission):** Top-level objective requested by the user (e.g. *"Implement stack unwinder and add unit tests"*). Spans multiple goals.
- **Goal (Meso / Milestone):** Named, concrete, actionable, verifiable milestone. Completing a goal lands tested code or produces an actionable result.
- **Step (Micro / Tool Action):** A single tool call cycle (`Thought` -> `Action` -> `Observation`). Ephemeral scaffolding.
- **Turn (Conversational):** One roundtrip volley between developer and agent.

---

## 2. Dynamic Goal Stack (`(car stack)` Active)

Goals are organized as a flat, dynamic stack. Execution always focuses exclusively on the goal at the top of the stack:

1. **Stack Execution:** The active goal is always `(car stack)`. Only the active goal executes tool steps.
2. **Dynamic Prerequisite Push:** If an active goal discovers a prerequisite requirement (e.g. `wire-client` requires `add-protocol-schema` first), push the prerequisite to the top of the stack. The parent goal pauses and waits.
3. **Resumption on Pop:** When the prerequisite completes and verifies, it pops off the stack. The parent goal resumes with the prerequisite receipt in hand.
4. **Kebab-Case Goal Identifiers:** Goals are identified by semantic kebab-case symbols (e.g. `parse-status-command`, `update-layout-view`), avoiding fragile index numbering.

---

## 3. Lisp Baby-Step Cadence

Work follows strict baby steps: `Form -> Evaluate -> Verify`.

1. **Inspect First:** Read target files and search references before modifying code.
2. **Surgical Edits:** Apply incremental, minimal edits using `replace`. Never rewrite entire files when targeted changes suffice.
3. **Continuous Verification:** Run tests or compile after every meaningful change (`run_test`, `gsc`). Never accumulate unverified edits.
4. **Disk as Primary Memory:** Working state belongs on disk and in code, not in conversational memory.

---

## 4. Goal Protocol & Annotations

When planning or advancing work, announce goal transitions using structured markers so the runtime console narrative can style and track them:

- **Decomposing Goals:**
  ```text
  [GOAL] <goal-id>: <summary>
  ```
- **Activating Goal:**
  ```text
  [ACTIVE-GOAL] <goal-id>
  ```
- **Completing Goal:**
  Once code changes are verified against tests:
  ```text
  [COMPLETED-GOAL] <goal-id>
  ```

---

## 5. Console UX Narrative

The user console displays an append-only styled stream:
- `◆ <goal-id>: <summary>`: Active or resumed goal.
- `▹ <action-description>`: Tool action executed.
- `✔ <goal-id>: Completed`: Goal verified and completed.

---

## 6. Atomic Git Micro-Commits, Savepoints, and Working-Tree Invariants

1. **Dirty Working Tree Policy at Task Start:**
   - Tasks must start from a clean repository (`git status --porcelain` is empty).
   - If uncommitted changes exist, the engine refuses to start:
     ```text
     [Task Error] Working tree has uncommitted changes. Please commit or stash before starting.
     ```
2. **Fractal Soft-Reset on Nested Subgoals (`git reset --soft`):**
   - When Goal A pauses to push prerequisite Subgoal B, a temporary savepoint commit is recorded:
     ```bash
     git commit -m "[savepoint: paused <goal-A>]"
     ```
   - Goal B starts with a clean `git diff` against HEAD, fixes any broken code in place, tests, and commits `[savepoint: finished <goal-B>]`.
   - When Goal B completes and pops, the engine issues:
     ```bash
     git reset --soft <goal-A-baseline-sha>
     ```
   - **The intermediate savepoints dissolve** from history while all code changes (A + B + fixes) remain untouched on disk in the uncommitted working tree.
   - Goal A resumes with its full unified workbench visible in `git diff`.
   - The same soft-reset collapse applies recursively at any stack depth ($A \rightarrow B \rightarrow C \dots$).
3. **Pristine Milestone Commits:**
   - Once the top-level goal (or overall task) passes all verification tests, one clean, atomic commit is recorded in git history:
     ```bash
     git commit -m "[<goal-id>] <summary>"
     ```
4. **Cognitive Receipts vs. Git Reality:**
   - In-memory **Goal Receipts** give the LLM prompt a lean recap without token bloat.
   - **Git commits** provide the physical ground truth: instant rollback anchors (`git reset --hard`), isolated `git diff` metrics, and bisectable history for the human developer.

---

## 7. Interactive Steerability & Slash Commands

The developer steers the agent mid-flight via slash commands intercepted at the prompt:

- **`/continue [guidance]`**: Resumes the active goal or task with optional developer guidance.
- **`/abort [reason]`**: Immediately halts running execution, marks the task failed, and restores prompt control.
- **`/status`**: Prints the full structured task status: mission, active goal (`◆`), pending stack (`⏳`), completed receipts (`✔`), and token metrics.
- **`/clear`**: Clears the console output and restores the input prompt.
- **`/done`**: Completes the active task, logs final receipt, saves the session, and resets to idle.