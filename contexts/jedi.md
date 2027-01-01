# Jedi: AI Integration & Agent Tooling

- **system**: base, rosetta
- **references**: cost, atlas

## Atlases
- **jedi**: `/Users/cartier/Devel/jedi/app/stable` (contains `jedi:jazz`)

## Repositories
- **jedi**: `/Users/cartier/Devel/jedi/app/stable`
- **jazz**: `/Users/cartier/Devel/jedi/app/stable/jazz`
- **gambit**: `/Users/cartier/Devel/gambit/app/zen`

## Paths
- **chats**: `/Users/cartier/.jedi/1.0.0/chats`
- **wisdom**: `/Users/cartier/.yoda`

> **Note on Repositories & Engine Divergence:**
> Currently working in the stable Jedi environment without the new engine (which is currently too rough around the edges for daily use). The stable repo will be temporarily diverging from the work repo containing the new engine inside a new engine jazz branch. Both repositories will need to be reconciled and merged at some point once the new engine stabilizes.

## Core Philosophy: The Pair Programming Principle
The north star of Jedi's AI integration is **true interactive pair programming**. It must feel like a thoughtful collaborator is sitting right next to you at the desk:
- **Fluid Back-and-Forth Rhythm:** Low latency (2-3s turns) is essential to conversational thought. We reject batch-job style lag in favor of real-time dialog.
- **Steerable Mid-Flight (Primary Design Goal):** The developer is always in the driver's seat. You can tap the agent on the shoulder at any point—interrupt execution mid-flight using Stop/Escape, provide a precision, clarify intent, or change direction, and then say "continue". Because the server-side interaction session graph (`previous_interaction_id`) retains all prior tool observations, file reads, and reasoning steps, the agent picks up immediately with zero lost context and zero need to re-upload history.
- **Pure Craftsmanship & Transparency:** No arbitrary cutoff panics, clear status checkpoints, and collaborative problem-solving over black-box automation.

---

## 1. Overview & Architecture
- **Purpose:** Native autonomous coding agent and conversational co-pilot embedded directly inside the Jedi IDE.
- **Model Engine:** Powered by Google Gemini 3.8 Flash (`gemini-3.8-flash`).
- **Core Modules:**
  - **`jazz.ai`**: Low-level Gemini API client (payload construction, tool schema declarations, interactions endpoint, response parsing).
  - **`jazz.agent`**: Jedi UI layer (`Agent-Console-Manager`, `Agent-Console-View`, `Agent-Text-View`, ReAct execution loop, session serialization).

---

## 2. Declared Agent Tools
The agent interacts with the local environment via native function calling:
- **`read`**: File reading with 1-based start line and line limit. Unified on `char-encoding: 'UTF'`.
- **`write`**: File creation and overwriting. Unified on `char-encoding: 'UTF'`.
- **`replace`**: Surgical exact string replacement with whitespace-forgiving line matching (handles CRLF, trailing spaces, and indentation differences). Unified on `char-encoding: 'UTF'`.
- **`grep`**: Regular expression search across workspace search roots.
- **`locate`**: Glob pattern searching across repository directories.
- **`list_directory`**: Directory contents inspection. Updated to return friendly formatted strings on non-existent directories rather than throwing fatal Scheme errors *(Commit `c5821192b`)*.
- **`git`**: Native git command execution. Enhanced with `split-command-line` to properly parse multi-word quoted arguments (e.g. `commit -m "message"`).
- **`run_test`**: Script and product test runner. Protected with a **45-second timeout** and closed stdin to permanently prevent child processes from hanging Jedi.

---

## 3. Performance & Thinking Effort
- **Latency Root Cause:** In Gemini 3.8 Flash, `thinking_level: "medium"` generated 2,000 to 4,000 hidden reasoning tokens before outputting text, causing 15 to 60-second stalls even on simple turns.
- **The Sweet Spot (`low`):**
  - Default thinking effort changed to **`low`** across `jazz.ai` and `jazz.agent` *(Commit `9fe3a0117`)*.
  - Generates 300 to 500 thinking tokens: provides full parenthesis balancing and multi-step reasoning while slashing turn latency from 60s down to 2-3 seconds.
  - Initial cold-start turn after a Jedi restart takes ~15-20s if the server-side interaction session expired, after which subsequent turns run fast.

---

## 4. Agents Pane UI & Living Context Selector
- **Secondary Toolbar Pattern:** Modeled after `Tracking-Results.jazz`, `Agent-Console-View` extends `Layout-View` with a `border` layout containing:
  1. **North Toolbar (`location: north`, height: 24):**
     - **`Combo-Box name: context`**: Dynamically discovers context files from `~/.yoda/contexts/*.md` (`jedi.md`, `zen.md`). Displays `#f` as `"None"`. Automatically switches attached system context and persists cleanly with the session.
     - **`Combo-Box name: effort`**: (`Low`, `Medium`, `High`) allowing instant switching of thinking levels.
  2. **1-Pixel Divider Line:** An explicit `<View size: {Dimension 100 1} location: north background: {Color Dark}>` running edge-to-edge right below the toolbar.
  3. **Center Area (`location: center`):** The `Scroller-View` housing the `<Agent-Text-View name: text>`.
- **Top Toolbar Decluttering:** Removed redundant buttons; clicking the top-left "Awake" title toggles the Sessions archive.

---

## 5. Turn Limit Management & Non-Destructive Continuations (Option E)
- **Turn Ceiling (`max-turns 50`):** Default ReAct loop ceiling raised from 25 to 50 turns in `_ai.jazz` *(Commit `51ae16afb`)*.
- **Continuation Checkpoint:** Rather than an abrupt hard cutoff with lost edits, hitting the limit now triggers a graceful checkpoint:
  1. The agent stops immediately and summarizes: what was inspected, what remains, and estimated remaining steps.
  2. The agent prompts: *"Would you like me to continue or abort?"*
  3. The user replies `"continue"`, and because `previous_interaction_id` retains all file reads and thoughts on the server, the agent continues seamlessly without starting over or repeating work.

---

## 6. End-to-End UTF-8 Pipeline
- **Root Cause of Mojibake & Replace Failures:** Previously, default Gambit port encoding (ISO-8859-1/ASCII) caused UTF-8 characters (em-dashes, typographic quotes, accents) to get transcoded into multi-byte sequences (`Ã¢Â€Â”`), causing `replace` CAS (compare-and-swap) to fail.
- **Universal UTF-8:** Standardized `char-encoding: 'UTF'` across:
  - `gemini-read-file` and `gemini-write-file`.
  - `gemini-str-replace` (both source reading and output writing).
  - `call-gemini` temporary payload JSON file generation.
  - Subprocess communication with `curl` in `open-process`.
- **Result:** Native support for full typographic punctuation, mathematical symbols, and multilingual text throughout the IDE.

Clean ASCII formatting only—no Unicode symbols or markers like `◆` that could render as unprintable square glyphs in the console.

---

## 7. Persistence & Context Management
- **Autosave:** Conversations automatically serialize from memory (`conversation-messages` and `response-id`) to `~/.yoda/sessions/*.session` after every turn. Clearing the console view does not truncate history.
- **Console Uniqueness:** Process agent consoles are keyed uniquely per process rather than per thread break, preventing duplicate console buttons.
- **Context Priming:** Uses living Markdown specs in `~/.yoda/contexts/` to prime sessions cleanly as `system_instruction` without inflating session turn history. Context property is stored cleanly as `#f` for None, or filename string (e.g. `"jedi.md"`).

---

## 8. Todo & Future Explorations
- **Context Rollup / Tree Rewind via `previous_interaction_id`:**
  - *Concept:* When executing a complex or noisy multi-turn investigation (reading large files, running lengthy test suites, extensive greps), execute the work on an exploratory sub-branch of interaction IDs.
  - *Mechanism:* Upon task completion and synthesis of findings/code changes, summarize the outcome and attach the subsequent turn back to the pre-task interaction ID checkpoint (e.g. ID 17).
  - *Benefit:* Keeps the main conversational context pristine and compact, prevents prompt dilution and cache churn, and maintains near-instant time-to-first-token (TTFT) while preserving all disk/code modifications.
- **Mid-Flight Steerability & Interruption Protocol:**
  - Ensure that when the user interrupts mid-flight with clarifying information or guidance (e.g. providing a path or precision), the agent treats the user's input as an update/modifier to the interrupted task and immediately resumes the original goal rather than treating the clarification in isolation.
- **Explicit Slash Commands (`jazz.agent` UI / Client Interception):**
  - *Rationale:* Avoid fragile heuristic guessing between topic switches vs. task steering. Explicit commands provide predictable, zero-friction developer control.
  - *Flow & Lifecycle Commands:*
    - `/continue [notes]` (or `/resume [notes]`): Resumes the interrupted task, explicitly formatting the trailing notes as unblocking steering guidance for the original goal.
    - `/abort` (or `/cancel`): Explicitly discards the interrupted task state client-side without consuming API tokens.
    - `/summarize` (or `/compact`): Triggers a context rollup, pruning noisy intermediate tool outputs and rewinding to an earlier interaction checkpoint (`previous_interaction_id`) with a clean synthesized summary.
    - `/clear` (or `/reset`): Resets the interaction graph for a fresh start.
  - *UI Experience:* Trigger an auto-completion popup on typing `/` in the prompt input field for muscle-memory speed and full discoverability.

---

## 9. Working Memory: Where We Left Off
- **Last Updated:** April 2025
- **Recent Discussion & Insights:**
  - Explored image/multimodal input mechanics (patching, base64 encoding, multipart JSON payloads for Gemini).
  - Unpacked context token economics, attention dilution, and the power of the **Interaction DAG / Tree Rewind** pattern (`previous_interaction_id`) for context rollups.
  - Formulated the **Explicit Slash Commands** design (`/continue`, `/abort`, `/summarize`, `/clear`) to replace brittle linguistic heuristics when interrupting or steering tasks mid-flight.
- **Next Steps / Ready To Tackle:**
  - **Live Debugger Integration (Top Priority):** Give the AI agent access to runtime debugging introspection—inspecting running/suspended threads, call stack frames, local variables, and environments.
  - Prototype slash command interception and auto-completion popup in `jazz.agent` (`Agent-Console-View`) (`/continue`, `/abort`, `/summarize`, `/clear`).
  - Explore implementing tree-based context rewind (`/summarize` / rollup) via `previous_interaction_id`.
