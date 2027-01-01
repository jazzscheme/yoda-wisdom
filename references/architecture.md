# Agent Architecture: Tasks, Goals, Steps, and Turns

This document formalizes the execution model, state machine, and vocabulary for Jedi's AI pair-programming agent.

---

## 1. The Core Hierarchy

The agent execution lifecycle is structured strictly into four distinct concepts:

- **Task (Macro / Mission):** The top-level objective requested by the developer (e.g. *"Implement debug_stack tool and test it live"*). A task spans multiple goals and conversational turns. Owned by the human.
- **Goal (Meso / Baby Step):** A named, concrete, actionable, verifiable milestone within a task (e.g. `inspect-debugger-apis`, `safe-frame-serializer`). Completing a goal lands code or produces an actionable result.
- **Step (Micro / Tactical Execution):** A single ReAct cycle (`Thought` -> `Tool Action` -> `Observation`) over the wire. Steps are ephemeral scaffolding. Owned by the agent engine.
- **Turn (Conversational):** One roundtrip volley between the developer and the agent (input prompt -> progress/response).

---

## 2. The Goal Stack: Flat Execution with Dynamic Push

Rather than an unmanageable recursive tree of sub-goals, goals are managed via a **Goal Stack**:

1. **Flat Goals:** Every goal is strictly linear: `Steps -> Verification -> Receipt`. A goal never has child goals.
2. **Top of Stack is Active:** The engine always executes the goal at the top of the stack (`(car stack)`).
3. **Dynamic Discovery (Push):** If an active goal discovers a prerequisite, it pushes the prerequisite goal onto the top of the stack.
4. **Resumption (Pop):** When the prerequisite goal completes, it pops off, leaving its verified receipt, and the parent goal resumes execution.
5. **Named Goals (No Hardcoded Numbers):** Goals are identified by semantic kebab-case titles (e.g. `declare-debug-tools`), preventing off-by-one index shifts when prerequisites are inserted.

```
Stack Progression Example:

[Initial Plan]
  Top -> declare-debug-tools
         wire-handlers
         live-test

[Prerequisite Discovered & Pushed]
  Top -> safe-frame-serializer      <-- Active (executing)
         declare-debug-tools        <-- Waiting on stack
         wire-handlers
         live-test

[Prerequisite Completes & Pops]
  Top -> declare-debug-tools        <-- Resumed with prerequisite receipt in hand
         wire-handlers
         live-test
```

---

## 3. Console UX: The Append-Only Narrative

In a linear streaming console, text only moves forward. Rather than trying to visually insert retroactive goals above existing text, the console follows an **Append-Only Chronological Narrative**:

- **Goals:** Displayed in **Orange / Bold** (`◆`).
- **Steps:** Indented underneath in **Muted Gray** (`▹`).
- **Completions:** Marked in **Green** (`✔`).
- **Stack Push / Pop Stream:** When a prerequisite is pushed or finished, the narrative logs cleanly at the bottom:
  ```
  ◆ declare-debug-tools: Paused (needs safe-frame-serializer first)

  ◆ safe-frame-serializer: Implement safe frame/object serializer
    ▹ read frame.jazz (lines 40–90)
    ▹ replace frame.jazz (+12 lines)
  ✔ safe-frame-serializer: Completed [syntax verified]

  ◆ declare-debug-tools: Resumed
    ▹ replace _ai.jazz (+18 lines)
  ✔ declare-debug-tools: Completed [syntax verified]
  ```

---

## 4. State Machine

### Task States
- **`idle`**: No active task; waiting for developer instruction.
- **`running`**: Actively executing goals on the stack.
- **`paused`**: Interrupted mid-flight by developer (via `Stop` button or `Escape`). The task, completed goals, and stack are preserved.
- **`blocked`**: Agent explicitly stopped to ask the developer an unblocking question or request clarification.
- **`completed`**: All goals on the stack achieved, verified against tests, and landed.
- **`aborted`**: Cancelled explicitly by developer (e.g. via `/abort`).

### Goal States
- **`pending`**: On the stack waiting to become top.
- **`active`**: At the top of the stack and currently executing steps.
- **`paused`**: Temporarily yielded because a prerequisite was pushed above it, or because the developer hit Escape.
- **`completed`**: Actionable result achieved, verified, receipt generated.
- **`abandoned`**: Discarded due to steering or plan revision.

---

## 5. Git Micro-Commits, Stack Savepoints, and Working-Tree Invariants

### 1. Dirty Working-Tree Policy at Task Start
- **Default Policy (Strict Safety):** A task must start from a clean git working tree (`git status --porcelain` is empty).
- If uncommitted changes exist, the engine refuses to start the task with a clean error message:
  ```text
  [Task Error] Working tree has uncommitted changes. Please commit or stash before starting.
  ```

#### The 4 Pre-Task Dirty Working-Tree Options
When a developer initiates a task with uncommitted changes on their desk, there are four conceptual approaches:

1. **Option 1: Reject / Error (Default & Safest to start):**
   - *Behavior:* Engine detects dirty repo and refuses to run until the developer commits or stashes.
   - *Rationale:* Zero ambiguity, 100% safe. Eliminates any risk of the agent clobbering or commingling manual developer edits.

2. **Option 2: Incorporate into Shared Workbench:**
   - *Behavior:* Task starts immediately and leaves all existing uncommitted edits right in the working tree.
   - *Rationale:* Ideal for handoffs (*"Hey AI, I just drafted this function signature, take it from here"*).
   - *Risk:* If the task aborts or runs `git reset --hard`, manual user edits can be lost, and early commits might unintentionally scoop up half-finished code.

3. **Option 3: Pre-Task Savepoint Commit:**
   - *Behavior:* Engine auto-creates a temporary snapshot commit `[savepoint: user manual edits]` before the task starts, then sets that commit as `task-baseline-sha`.
   - *Rationale:* Protects user work 100% in the git object store while giving the AI a clean `git diff` against baseline. If aborted, `git reset --soft` restores user edits back to uncommitted state cleanly.

4. **Option 4: Automatic Stash Sandbox (`git stash`):**
   - *Behavior:* Engine runs `git stash push -m "jedi-pre-task-user-work"` to tuck non-compiling or broken manual scratchpad code away, giving the AI a clean, compilable baseline to run its own tests.
   - *Rationale:* Often, a developer has broken code mid-thought but wants to ask the AI to do a quick, unrelated chore or tool implementation. Stashing gives the AI a green repo, and on task completion (or abort), the stash is popped back.

*(Future interactive UX: Jedi can offer a 1-key prompt: `[S] Stash & start clean | [I] Incorporate into task | [C] Cancel`).*

### 2. Nested Subgoals and the Soft-Reset Invariant
When Goal A is active with dirty uncommitted edits on disk, and needs to push prerequisite Goal B:
1. **Savepoint Commit on Stack Push:** Before Goal B begins, the engine creates an internal savepoint commit:
   ```bash
   git commit -m "[savepoint: paused <goal-A>]"
   ```
2. **Clean Baseline for Subgoal B:** Goal B begins with a completely clean working tree.
   - Goal B's `git diff` reflects **only** Goal B's modifications.
   - If Goal B discovers broken code or syntax in the repository, it fixes it in place.
   - Goal B verifies its work with tests and completes with its own savepoint commit:
     ```bash
     git commit -m "[savepoint: finished <goal-B>]"
     ```
3. **Soft Reset on Stack Pop (`git reset --soft`):**
   When Goal B pops off the stack and Goal A resumes:
   ```bash
   git reset --soft <goal-A-baseline-sha>
   ```
   - **Intermediate savepoints dissolve:** The temporary commits are removed from git history.
   - **Working tree remains 100% intact:** All edits from Goal A, Goal B, and intermediate fixes remain in the working tree.
   - **Unified Workbench:** Goal A wakes up with all changes (both A's and B's) present in its uncommitted working view (`git diff`), ready to complete the rest of Goal A.
4. **Arbitrary Stack Depth:** This mechanism is fractal and recursive: whether $A \rightarrow B \rightarrow C$ or deeper, popping a child scope always soft-resets back to the parent scope's baseline SHA.
5. **Final Clean Commit on Completion:**
   When the top-level goal (or whole task) completes and tests pass, a single, verified, pristine micro-commit is written to the repository log:
   ```bash
   git commit -m "[<goal-id>] <summary>"
   ```

### 3. Ephemeral Scaffolding vs. Permanent Ground Truth
- Raw tool calls (file reads, grep output, compiler retry cycles) are ephemeral scaffolding pruned from conversational context.
- In-memory **Goal Receipts** provide lean cognitive summaries for the model.
- Git commits provide mechanical ground truth, rollback anchors, and bisectability.

---

## 6. Steering and Interruption Protocol

### Developer Actions during `paused` or `blocked`
1. **/continue `[optional guidance]`**:
   - Resumes the active goal at the top of the stack immediately.
   - If guidance is provided, it is injected into the active goal as a steering vector.
2. **/abort**:
   - Aborts the active task cleanly.
   - Resets state to `idle`.
3. **New instruction without slash command**:
   - If the task is paused, the agent asks whether to append to/steer the current task or start a fresh task.

---

## 7. Jedi Console Interface (Slash Commands)

The console input intercepts slash commands before model submission:
- `/continue [notes]`: Resume paused execution with optional guidance.
- `/abort`: Cancel active task and return to idle.
- `/status`: Print the current Task, list of completed Goal receipts, and active Goal stack.
- `/clear`: Clear console transcript while preserving active Task state.
