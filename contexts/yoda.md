# Yoda: The Autonomous Scripting & Live AI Debugging Architecture

- **contexts**: rosetta

> *"Truly wonderful, the mind of a child is."*  
> *"Always in motion is the future."*  
> — Master Yoda

- **system**: base, rosetta
- **contexts**: jedi, avatar
- **references**: roadmap, cost

## Roots & Repositories
- **wisdom**: `/Users/cartier/.yoda`
- **gambit**: `/Users/cartier/Devel/gambit/app/zen`
- **yoda**: `/Users/cartier/Devel/yoda/app/stable`
- **jazz**: `/Users/cartier/Devel/yoda/app/stable/jazz`
- **avatar**: `/Users/cartier/Devel/avatar`

---

## 1. The Vision & Origin Story
Eight years ago, the **Together** application was born: an uninterrupted, real-time 3D audio/video world where participants could interact via avatars and script anything on the fly—from kids building games to developers rendering custom 3D views.

Because JazzScheme had `Ctrl-Enter` at its foundation for dynamic code evaluation, scripting seemed like it should be trivial. In reality, it became one of the most convoluted, fragile, and buggy layers in the system. The original attempts suffered from:
1. **The Sandbox Paradox:** Trying to cripple the module system (hiding `module`, `import`, `export` and providing synthetic "safe" shims) created an unmaintainable uncanny valley. In practice, developers reverted to "free/unsecure" mode to get real work done.
2. **The In-App IDE Trap:** Recreating editors, source mappers, stack inspectors, and error dialogs inside a consumer application was an engineering nightmare.
3. **Stop-the-World GC & Heap Contamination:** Loading hundreds of interpreted source files, ASTs, and compilers into the main process ballooned live heap memory, causing Gambit's stop-the-world GC pauses to spike from 2ms to 100ms+, causing audible audio crackles and frame drops in real-time 3D.
4. **The Monolith vs. Client-Server Mistake:** Bundling everything in-process initially made the eventual transition to multi-user distributed networking immensely painful.

**The Paradigm Shift with AI:**
With modern AI (e.g. Gemini via `jazz.ai`), the human or child no longer writes raw boilerplate, deals with syntax errors, or needs a user-facing debugger UI. The AI writes the code, the runtime executes it, and if an issue occurs, the AI diagnoses and self-heals it.

Most importantly: **By solving the Jedi AI integration, we solve Together's scripting system.** They are the exact same architecture.

---

## 2. Core Architectural Pillars

### Pillar I: Pure Expressiveness via Object Capabilities
- **No Neutered DSLs or Toy Dialects:** The AI writes 100% pure, idiomatic ZenScheme (`define`, `lambda`, `class`, `slot`, `method`, pattern matching).
- **No Ambient Authority (Rejecting the Failed Java Stack-Walking Model):** Rather than ambient global functions intercepted by runtime security managers, sandboxing is achieved by **absence of ambient authority**. 
- Code executed in an isolated environment simply has no bindings for raw OS operations (`delete-file`, `open-process`).
- **Domain Capabilities:** The host explicitly passes domain objects (e.g., `(world/spawn-particle ...)` or `(scene/find-node ...)`). Standard computation is harmless; destructive OS mutation is syntactically impossible.

### Pillar II: Multi-Process Decoupling (Two Developers, One Debuggee)
The AI Brain does **not** live inside the Jedi IDE process, nor does it puppet Jedi's UI windows (which would cause focus-stealing, visual chaos, and undo-stack collisions). 

Instead, the system uses a clean 3-point process topology:

```
                    +------------------------------------+
                    |       TARGET / REAL-TIME APP       |
                    |        (Together / Zen App)        |
                    |                                    |
                    | - 60fps rendering, audio/video     |
                    | - Featherweight heap (sub-ms GC)   |
                    | - Multi-Debugger (debuggee) Socket |
                    +-----------------+------------------+
                                      ^
                                      | Debuggee Wire Protocol
                     +----------------+----------------+
                     |                                 |
                     v                                 v
       +---------------------------+     +---------------------------+
       |         JEDI IDE          |     |          AI BRAIN         |
       |     (The Human Desk)      |     |     (The AI Co-worker)    |
       |                           |     |                           |
       | - Human UI (Cocoa/Views)  |     | - Headless Zen/Gambit     |
       | - Human cursor & buffers  |     | - Tool executions         |
       | - Human stack inspector   |     | - LLM prompt & DAG        |
       | - File system watcher     |     | - Self-healing hot-eval   |
       +---------------------------+     +---------------------------+
                     ^                                 ^
                     |                                 |
                     +----------------+----------------+
                                      |
                                      v
                           [ SHARED SOURCE REPO ]
```

1. **The Target (Real-Time Engine):**
   - Pure, lean execution engine.
   - Tiny live memory footprint (sub-millisecond GC pauses; no compiler or AST baggage).
   - Exposes the minimal R7RS `(debuggee)` socket listener.
2. **The AI Brain (The Headless Sidecar):**
   - Dedicated headless process.
   - Holds the LLM context, AST walkers, project catalog, and tool runners.
   - Connects to the Target over the wire as an autonomous supervisor.
3. **The Jedi IDE (The Human Cockpit):**
   - The developer's serene interface.
   - Watches files on disk; never has its editor buffers or cursors hijacked by the AI.

---

## 3. The Multi-Debugger Wire Protocol
To allow true collaboration between the human developer and the AI agent, the Gambit/Zen debug protocol evolves from 1-to-1 to a **broadcast/multi-client hub**:
- **Shared Live Canvas:** Both Jedi and the AI Brain connect to the Target process simultaneously.
- **Synchronized Breakpoints & Suspensions:** When a thread halts or throws an exception in the Target, both Jedi and the AI receive the event.
- **Collaborative Problem Solving:**
  - The AI can inspect a call stack and say in session: *"Looking at thread 3 frame `mesh-collide`, the normal is `#f`. Take a look."*
  - The developer clicks Thread 3 in Jedi and instantly inspects the exact same frame in the IDE GUI.
  - The developer suggests a strategy; the AI hot-patches the function across the wire and resumes the thread.

---

## 4. Why "Yoda"?
- **The Ultimate Master of the Jedi:** Where Jedi is the apprentice/knight's living development environment, Yoda is the serene, all-seeing master operating behind the scenes.
- **Small in Size, Vast in Power:** Like Master Yoda, the runtime footprint of this architecture is tiny, devoid of heavy baggage, yet commands immense expressive power.
- **Guiding the Living Force:** Instead of clumsy mechanical intervention (puppeting windows), Yoda connects directly to the living runtime ("The Force"), diagnosing, balancing, and healing code in flight.
- **Companion Frontends:** Yoda exposes a clean headless daemon interface (via debugger sockets and JSON-RPC over WebSockets). It powers both Jedi's internal tooling and external conversational companions such as **Avatar** (see `avatar.md`).

---

## 5. The Ergonomics of Pair Programming: "4-Player Blitz" & Decoupled Windows

### The Friction with Single-Window Embedded AI
Embedding the AI agent directly into a pane inside Jedi introduces constant ergonomic friction:
- Navigating files, jumping to definitions, or rearranging split editors can obscure or displace the AI conversation view.
- Performing work on the agent itself inside Jedi creates a risky bootstrap paradox: an experimental change or unhandled exception in the agent layer can freeze or crash the developer's entire IDE and edit sessions.

### The Side-by-Side Companion Window (The "4-Player Blitz" Model)
Inspired by competitive 4-player blitz (bughouse) chess, where two partners play separate boards side-by-side with full ambient awareness of the shared game state:
- **Jedi IDE** sits on one side of the desktop as the developer's focused editing and navigation cockpit.
- **Avatar** (or external client) sits right alongside it on the Mac desktop (or secondary monitor) as the dedicated companion application into Yoda's consciousness.
- **Ambient Awareness, Zero Disruption:** The companion displays the ongoing conversation, reasoning traces, live tool feedback, and process health without stealing focus, hijacking keyboard input, or altering editor cursors.
- **Immunity & Live Hot-Patching:** Because Jedi acts as the master debugger over Yoda, experimental agent modifications can be evaluated live (`Ctrl-Enter`) straight into the running Yoda process. If the agent hits an issue, it breaks cleanly in Jedi's debugger for inspection—Jedi itself remains 100% stable and never needs to restart.

---

## 6. Target Architecture: The Headless Yoda Daemon & Avatar Bridge

Yoda's core architecture remains focused purely on the Scheme engine as the single source of intelligence:
- **Autonomous Headless Daemon:** A dedicated JazzScheme process containing the LLM ReAct agent loop (`jazz.ai`), AST walkers, and project catalog indexes.
- **Sole LLM Orchestrator:** Yoda directly communicates with the LLM provider (Gemini). It manages tool schemas, prompt graphs, conversation context, and execution loops. Client applications (Avatar, Jedi, or external tools) do not talk directly to the LLM; they connect to Yoda.
- **Multi-Debugger Wire Protocol:** Directly connects to target runtimes (`Together`, `C4`, etc.) and the host debugger hub for live evaluation, call stack inspection, and runtime hot-patching.
- **Lightweight Communication Layer (HTTP + SSE):**
  - **No WebSockets:** Avoids the framing, handshake complexity, and connection fragility of RFC-6455 WebSockets in custom Scheme runtimes.
  - **Server-Sent Events (SSE) / Chunked Streams:** Yoda exposes a clean, minimal local HTTP interface (e.g. `POST /chat`, `GET /health`). It streams structured newline-delimited event packets (`thought`, `tool_call`, `tool_result`, `text`) directly over standard text streams.
  - **Graceful Cancellation & Interop:** Standard browser `AbortController` cleanly drops the socket to cancel generation. Any client (Next.js, Python, or Jedi Scheme code) can talk to Yoda via standard HTTP.
- **Avatar as Pure Presentation Companion:**
  - Avatar (`/Users/cartier/Devel/avatar`) serves as the serene desktop presentation window (Next.js 15 / React 19).
  - Strictly follows the **Read vs. Write Principle**: no embedded code editor (no Monaco/CodeMirror); code manipulation stays in Jedi.
  - Avatar renders streaming thoughts, tool accordions, inline diff cards, and diagnostic badges received from Yoda's SSE stream.
- **Context & Knowledge Engine:** Resolves modular context dependency graphs (DAG) and serves on-demand reference material to the reasoning loop.

---

## 7. Modular Context & Knowledge Architecture

> *"Clear your mind must be, if you are to discover the truth."*

As the system expands across domains—from IDE tooling (`jedi`) to runtime engines (`yoda`) and conversational companions (`avatar`)—context files can easily suffer from two complementary failure modes:
1. **The Monolithic Silo:** Duplicating shared architecture across multiple context documents, leading to documentation drift, stale specifications, and maintenance friction.
2. **Context Window Saturation:** Stuffing hundreds of lines of low-level project file formats and language specifications into every prompt turn, degrading model reasoning latency and attention quality.

Yoda resolves this with a **Modular Context Graph** composed of three tiered layers: **Transitive Context Dependencies**, **Foundation References**, and **On-Demand Knowledge Repositories**.

### 7.1 Transitive Context Dependencies (The Context Graph)
Contexts are not isolated islands; they form an inheritance DAG (Directed Acyclic Graph). Higher-level domains inherit the foundational architecture of their upstream layers:
- **Example:** `avatar` naturally depends on `yoda` (and in turn `jedi`). An Avatar session requires intimate awareness of Yoda's headless daemon and debugger topology without manually copy-pasting Yoda's architectural brief into `avatar.md`.
- **Topological Resolution:** When Yoda activates a context (e.g., `avatar.md`), it topologically resolves upstream dependencies (`jedi` -> `yoda` -> `avatar`), deduplicating common ancestors and prepending them to the system prompt in logical order.

### 7.2 Foundation References (Active Injections)
Foundation references represent persistent, global guidelines that must actively govern code synthesis, styling, and structural etiquette:
- **Example:** `coding.md` (defining vertical spacing conventions, `block`/`unit`/`module` structural forms, and comment headers).
- Rather than repeating these rules inside every context document, contexts explicitly declare reference inclusions that are woven into the active prompt pipeline alongside the context text.

### 7.3 The On-Demand Knowledge Base (`~/.yoda/references/`)
Not all knowledge belongs in the prompt upfront. Detailed technical manuals, low-level configuration grammars, and deep-dive documentation should be consulted **on demand** rather than front-loaded:
- **Latent vs. Eager Knowledge:** Files in `~/.yoda/references/` (such as `jazz-project.md`, `jazz-package.md`, `jazz-language.md`, `jazz-ideas.md`) reside in a shared reference library.
- **Just-In-Time Retrieval:** The agent is aware of the reference catalog. When tasked with a domain-specific challenge (e.g., configuring `.project` / `.buildini` descriptors or investigating package syntax), the agent pulls in the exact reference document dynamically using tools, preserving token economy and razor-sharp attention.

### 7.4 Declarative Manifest Format
Context documents specify their upstream graph and required references via a clean, human-readable manifest header:

```markdown
## Dependencies
- **contexts**: `yoda`, `jedi`
- **references**: `coding.md`
```

### 7.5 Resolution Pipeline
When an agent session begins or switches context:
1. **Manifest Parse:** Yoda inspects the context manifest for declared `contexts` and `references`.
2. **DAG Traversal & Deduplication:** Upstream context files are recursively collected and ordered.
3. **Prompt Composition:** The effective system prompt is assembled:
   ```
   [Base System Prompt]
         +
   [Foundation References (e.g., coding.md)]
         +
   [Resolved Context Graph (e.g., jedi.md -> yoda.md -> avatar.md)]
   ```
4. **Reference Indexing:** Available files in `~/.yoda/references/` are exposed to the agent as an accessible reference library for just-in-time lookup.

---

## 8. Development Workflow: Rewriting `jazz.ai` into Yoda
After experimenting with alternating between AI-led and human-led coding, the arrival of **Gemini Helium** (after 3 months on Gemini 3.8 Fast) marks a decisive inflection point in comprehension, speed, and surgical tool efficiency across the Jazz codebase.

- **AI-Led Rewrite:** For `yoda`, the rewrite of `jazz.ai` into `yoda` is back to AI-led coding.
- **Oracle Strategy:** `jazz.ai` remains untouched as the working oracle while its architecture is cleanly distilled into `yoda`.



