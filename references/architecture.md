# Agent Architecture: Tasks, Goals, Steps, and Turns

This document formalizes the execution model, state machine, and vocabulary for Jedi's AI pair-programming agent.

---

## 1. The Core Hierarchy

The agent execution lifecycle is structured strictly into four distinct concepts:

| Concept | Scope | Owner | Description |
| :--- | :--- | :--- | :--- |
| **Task** | Macro / Project | Human | The top-level mission requested by the developer (e.g. *"Implement debug_stack tool and test it live"*). A task spans multiple goals and conversational turns. |
| **Goal** | Meso / Baby Step | Agent / Shared | A concrete, actionable, verifiable milestone within a task (e.g. *"Inspect debugger APIs and extract frame info"*, *"Declare schema in `_ai.jazz`"*). Completing a goal lands code or produces an actionable result. |
| **Step** | Micro / Execution | Agent Engine | A single ReAct cycle (`Thought` $\rightarrow$ `Tool Action` $\rightarrow$ `Observation`) over the wire. Steps are ephemeral scaffolding. |
| **Turn** | Conversational | Interaction | One roundtrip volley between the developer and the agent (input prompt $\rightarrow$ progress/response). |

```
Task (Top-Level Mission)
 │
 ├── Goal 1 (Milestone / Baby Step) ── verified & landed
 │    ├── Step 1.1: Tool Read
 │    ├── Step 1.2: Tool Grep
 │    └── Step 1.3: Tool Replace
 │
 ├── Goal 2 (Milestone / Baby Step) ── in progress
 │    ├── Step 2.1: Tool Replace
 │    └── Step 2.2: Tool Run-Test
 │
 └── Goal 3 (Milestone / Baby Step) ── planned
```

---

## 2. State Machine

### Task States
- **`idle`**: No active task; waiting for developer instruction.
- **`running`**: Actively executing steps toward the current active goal.
- **`paused`**: Interrupted mid-flight by developer (via `Stop` button or `Escape`). The task, completed goals, and active goal are preserved.
- **`blocked`**: Agent explicitly stopped to ask the developer an unblocking question or request clarification.
- **`completed`**: All goals achieved, verified against tests, and landed.
- **`aborted`**: Cancelled explicitly by developer (e.g. via `/abort`).

### Goal States
- **`pending`**: Defined, waiting to be started.
- **`active`**: Currently executing.
- **`completed`**: Actionable result achieved, verified, receipt generated.
- **`abandoned`**: Replaced or discarded due to steering or revised plan.

---

## 3. The Goal Receipt Contract & Context Pruning

### Principle: Scaffolding is Ephemeral, Git & Disk are Permanent
Intermediate tactical steps (reading 500 lines of source, inspecting compiler dumps, failed syntax attempts) belong to the active goal's scratchpad.

When a **Goal** completes:
1. Changes are tested and verified on disk.
2. A **Goal Receipt** is created:
   ```scheme
   [Goal: "Declare debug_stack tool schema"]
   - Modified: /jazz/ai/_ai.jazz (+18 lines)
   - Status: verified (syntax clean, exported)
   ```
3. The raw step clutter (observations, tool payloads) can be pruned from the active context graph or compacted into the receipt. The next goal starts with clean mental focus anchored to the receipts of preceding goals.

---

## 4. Steering and Interruption Protocol

### Developer Actions during `paused` or `blocked`
1. **/continue `[optional guidance]`**:
   - Resumes the active goal immediately.
   - If guidance is provided, it is injected into the active goal as a steering vector.
2. **/abort**:
   - Aborts the active task cleanly.
   - Resets state to `idle`.
3. **New instruction without slash command**:
   - Evaluated in context: if the active task is `paused`, the engine prompts whether this is a steering refinement of the current task or a brand new task.

---

## 5. Jedi Console Interface (Slash Commands)

The console input intercepts slash commands before model submission:
- `/continue [notes]`: Resume paused execution with optional guidance.
- `/abort`: Cancel active task and return to idle.
- `/status`: Print the current Task, list of completed Goal receipts, and active Goal.
- `/clear`: Clear console transcript while preserving active Task state.
