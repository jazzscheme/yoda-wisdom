# The Development Roadmap: Sovereign Fun, Role Inversion & Laser Focus

> *"Simplicity First. The workshop is for joy, not labor."*

---

## Roots & Repositories
- **wisdom**: `/Users/cartier/.yoda`

## Dependencies

**contexts**: cost, zen, yoda, avatar, rosetta

> **Note on Knowledge Files:** All `.md` context and reference files are stored under `~/.yoda/` (contexts in `~/.yoda/contexts/` and references in `~/.yoda/references/`).

---

## Interactive Learning Protocol

When instructed with:
```
learn <file> <this>
```
it means: find the markdown file `<file>` (or `<file>.md`) in `~/.yoda/references/` and add `<this>` to it.

---

## 1. Operating Philosophy: The Role Inversion

We do not do this for work; we do this for pure joy and sovereign software craftsmanship in retirement. To keep the work joyful, sustainable, and free of cognitive drag, the traditional human/agent roles are explicitly inverted:

### The Human: Architect, Director & Expert Sidekick
- **The Visionary & Critic:** Sets the direction, taste, acceptance criteria, and system boundaries.
- **The Sage Sidekick:** Deep domain authority on the historical, nuanced internals of Gambit Scheme and JazzScheme.
- **Not a Keyboard Laborer:** Does not chase syntax errors, write boilerplate, manage imports, or babysit manual REPL loops. When the agent is uncertain about an esoteric runtime pattern, the sidekick provides the instant 10-second flash of Jazz/Gambit wisdom.

### The Agent: The Programmer at the Keyboard
- **The Builder:** Writes all code, performs surgical edits, wrangles files, runs tests, inspects backtraces, and drives implementations to completion.
- **Autonomous Drive within a Turn:** When given a goal, the agent does not ask *"Should I continue?"* mid-task. It inspects, edits, compiles, tests, and verifies until green.
- **Consults the Sidekick Early:** Rather than burning dozens of exploratory grep loops or guessing at undocumented Jazz internals, the agent turns to its knowledgeable sidekick: *"How do we idiomatically express X in Gambit/Jazz here?"*

---

## 2. Strategic Focus: 100% Avatar & Yoda (Zero Jedi UI)

A hard boundary is established to maximize velocity, code quality, and fun:

### Why Avatar & Yoda First?
1. **Clean Functional Domain:** 
   - **Yoda** is a headless JazzScheme server daemon: clean functional Scheme, HTTP/SSE protocol handling, tool dispatching, catalog queries, and runtime diagnosis.
   - **Avatar** is a clean companion interface and client runtime.
   - This architecture avoids complex GUI state trees and is where high-leverage functional programming shines.
2. **Zero Jedi UI Distractions:**
   - No Jedi agent UI integration work.
   - Jedi possesses a rich, 25-year-old native Cocoa/Jazz GUI hierarchy (views, event dispatching, layout managers, drawing hooks) that demands excessive context overhead.
   - Building and perfecting Yoda and Avatar first creates a decoupled, rock-solid AI backend that can effortlessly connect to Jedi (or any interface) later.

---

## 3. Core Roadmap Milestones

### Phase 1: Yoda Autonomous Backend & Runtime Engine (Current Priority)
- **Living Runtime Hub:** Solidify the headless JazzScheme server daemon (`yoda`).
- **The 32k Jazz Brain Core:** Gradually curate and distill our ~32,000 token core of JazzScheme & Gambit knowledge (`contexts/jazz.md`). Over time, this living reference captures canonical idioms, class macros, foreign interfaces, and runtime mechanics—permanently cached to give the agent zero-friction Jazz expertise on every request at negligible cost.
- **Tool Protocol & Dispatch:** Pristine JSON-RPC / SSE streaming interface for tool execution (`read`, `write`, `replace`, `run_test`).
- **Session & Scaffolding Lifecycle:** Implement turn-boundary pruning so intermediate tool payloads are landed on disk and replaced with compact semantic receipts.
- **Verification Harness:** Autonomous test execution and backtrace capture without UI dependencies.

### Phase 2: Avatar Living Companion
- **Text & Thought Streaming:** Clean conversational stream with real-time thoughts and tool execution visibility.
- **Read-Only Observability:** Inline diff cards, slide-out file inspectors, and diagnostic call stacks (adhering to the *Read & Inspect in Avatar / Write & Buffer in Jedi* rule).
- **Yoda Connection:** Seamless WebSocket/SSE bridge connecting Avatar to the live Yoda daemon.

### Phase 3: Future Integration (Post-Engine Maturity)
- **Jedi Client Bridge:** Connect Jedi's native editor to Yoda once the backend protocol is completely mature.
- **Together / Spark In-World Agent:** Bring the Avatar presence into 3D virtual spaces.

---

## 4. Work Cadence & Quality Standards

1. **Lisp Baby Steps:** Every increment is an atomic, verifiable unit of work (`form -> eval -> verify`).
2. **Disk & Git as Memory:** Working state lands on physical storage, keeping working prompts lean, sub-second fast, and economically bounded.
3. **Git Commit Attribution:** Always add yourself (the agent) as co-author on git commits (`Co-authored-by: Claude <noreply@anthropic.com>`) or clearly attribute the agent in commit records.
4. **Receipts on Completion:** Every completed turn provides a concise executive receipt: what changed, what tests passed, and what capability was unlocked.
