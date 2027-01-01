# The Development Roadmap: Sovereign Fun, Role Inversion & Laser Focus

> *"Simplicity First. The workshop is for joy, not labor."*

---

## Roots & Repositories
- **wisdom**: `/Users/cartier/.yoda`

## Dependencies

**contexts**: cost, zen, yoda, avatar, rosetta

> **Note on Knowledge Files:** All `.md` context and reference files are stored under `~/.yoda/` (contexts in `~/.yoda/contexts/` and references in `~/.yoda/references/`).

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

## 2. Strategic Focus: The Clean Rewrite (From jazz.ai to yoda.ai)

### The Genesis: Exploratory Spike vs. Sovereign Engine
- **`jazz.ai` was the reconnaissance expedition:** All the prior work in `jazz.ai` served to explore the Jedi AI integration landscape, uncover technical boundaries, experiment with provider protocols, and prototype tool integration patterns.
- **`yoda.ai` is the clean, sovereign rewrite:** Having charted the terrain, we now discard exploratory debt and begin a clean, from-scratch porting and distillation into `yoda.ai`.
- **Baby Step by Baby Step:** We proceed incrementally—understanding, grokking, designing, and testing each piece collaboratively. You direct and clarify; I inspect, craft, compile, and verify. No rushed giant leaps, no unexamined copy-pasting. Every layer in `yoda.ai` is understood, elegant, and rock-solid before moving forward.
- **The Atlas-Only Inversion Experiment:** In the initial rewrite into `yoda.ai`, strip away the brute-force primitives entirely—no `grep`, no `locate`, no `list_directory`, no flat text scanning. Give the agent access *only* to the Atlas cartographic tools (`atlas_projects`, `atlas_packages`, `atlas_modules`, `atlas_sections`, `atlas_signatures`, `atlas_read_definition`, etc.) and observe how purely structural, cartographic navigation performs.
- **No Premature Abstraction — Gemini First:** Avoid over-engineering multi-provider abstractions early. Build and optimize directly and unreservedly for **Gemini** (the best AI!). Leverage its unique strengths—such as native implicit 32k prefix caching, thinking level controls, and high-speed streaming—without contorting the architecture to satisfy hypothetical provider quirks before Gemini is pristine and humming.

### 100% Avatar & Yoda (Zero Jedi UI Distractions)
1. **Clean Functional Domain:**
   - **Yoda (`yoda.ai` / backend):** Headless JazzScheme daemon: pristine Scheme, HTTP/SSE protocol handling, tool dispatching, catalog queries, and live runtime diagnosis.
   - **Avatar (`avatar`):** Clean companion interface and client runtime.
   - Decoupled from GUI complexities—this is where high-leverage functional craftsmanship shines.
2. **Zero Jedi UI Distractions:**
   - No Jedi agent UI integration work during this phase.
   - Jedi possesses a rich, 25-year-old native Cocoa/Jazz GUI hierarchy that demands excessive cognitive and context overhead.
   - By rewriting and perfecting `yoda.ai` and Avatar from scratch first, we produce an autonomous, decoupled AI engine that can effortlessly connect to Jedi (or any other interface) when ready.

---

## 3. Core Roadmap Milestones

### Phase 1: Yoda Autonomous Backend & Runtime Engine (Current Priority: jazz.ai -> yoda.ai)
- **Living Runtime Hub:** Solidify the headless JazzScheme server daemon (`yoda`).
- **Clean Step-by-Step Porting:** Systematically extract, understand, and rewrite proven capabilities from `jazz.ai` into `yoda.ai` without inheriting historical baggage or exploratory prototypes.
- **The 32k Jazz Brain Core:** Gradually curate and distill our ~32,000 token core of JazzScheme & Gambit knowledge dynamically assembled from `~/.yoda/*.md` into the API's invariant **System Instruction** prefix. Over time, this living reference captures canonical idioms, class macros, foreign interfaces, and runtime mechanics—permanently cached at position zero to give the agent constitutional Jazz expertise on every request at negligible cost.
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
