# Avatar: The Conversational Companion & Accessible Studio

- **contexts**: rosetta

> *"The mind of a child: pure creation, unburdened by machinery."*

## Roots & Repositories
- **wisdom**: `/Users/cartier/.yoda`
- **gambit**: `/Users/cartier/Devel/gambit/app/zen`
- **jedi**: `/Users/cartier/Devel/jedi/app/stable`
- **jazz**: `/Users/cartier/Devel/jedi/app/stable/jazz`
- **zen**: `/Users/cartier/Devel/zen/app/stable`
- **avatar**: `/Users/cartier/Devel/avatar`
- **awake**: `/Users/cartier/Devel/awake`

---

## 1. Vision & Identity

### The Sanskrit Essence (*Avatāra*)
Avatar is derived from the sacred Sanskrit *Avatāra* (अवतार: *ava* "down" + *tāra* "crossing over / descent")—the descent of formless wisdom into a tangible, approachable presence to teach, heal, guide, and restore balance.

In cyberspace and virtual world history (*Habitat*, *Snow Crash*, *Together*), an avatar has always been the living vessel through which consciousness interacts with virtual reality. 

### The Sacred Trinity: Jedi, Yoda, and Avatar
- **Jedi (The Human Cockpit):** The developer's master craft environment (macOS native / JazzScheme). Serene, tactile, and in complete control of source files and repositories.
- **Yoda (The Mind & Engine):** The headless JazzScheme daemon operating in the background. Connects directly to the living runtime, diagnosing, balancing, evaluating, and reasoning across the wire.
- **Avatar (The Living Presence & Companion):** The approachable desktop application and interactive companion—the living window through which the human converses with Yoda.

---

## 2. Core Philosophy: The Read vs. Write Principle

To prevent Avatar from suffering from "IDE creep"—slowly and poorly reinventing tabs, file trees, editors, and git visualizers—Avatar is governed by a strict architectural filter:

### The Heuristic: Read & Inspect vs. Write & Buffer
- **Write & Buffer belongs exclusively to Jedi:** 
  - Code editing, multi-caret selections, undo/redo trees, indentation rules, keybindings, and dirty buffer management belong entirely to Jedi. 
  - Avatar will **never** have a code editor (no Monaco, no CodeMirror, no raw textarea for editing source files).
- **Read & Inspect is native to Avatar:** 
  - Reading, observing, and inspecting formatted data is natural, lightweight, and delightful in modern web interfaces.
  - Avatar can show read-only file snippets, inline diff cards, test summaries, and live diagnostic call stacks with variable bindings.

### The Human Pair Metaphor
When two engineers pair program at a desk:
- The driver sits at the primary 32-inch screen running Jedi (The Workshop).
- The co-pilot sits beside them with Avatar (The Conversation).
- Avatar provides high-level intent, conversational guidance, ambient status, and instant transparency. Jedi provides surgical manipulation.

---

## 3. Incremental Implementation Strategy: "Start with the Core"

In adherence to the Simplicity First discipline, Avatar avoids speculative UI panels and follows a strictly staged, earned evolution:

### Stage 1: The Pure Text Interaction Pane (The Immediate Step)
- Focus exclusively on the conversational stream: flawless typography, streaming thoughts, ReAct tool observations, and turn-by-turn clarity.
- Mirror the proven ergonomics already working in Jedi's agent console.
- No complex panels on day one; only add dedicated visual inspection components when the practical need arises and is deeply understood.

### Stage 2: Earned Read-Only Observability (The Future Enhancements)
- **Inline Diff Cards:** Clean, compact markdown diffs (`- old` / `+ new`) showing what changed during a turn.
- **Slide-Out File Inspector:** A read-only drawer (mirroring Awake's Landscape drawer) to inspect file content without opening an editor.
- **Diagnostic Cards:** When a target crashes, Avatar displays a serene card showing the stopped thread, failing file/line, and local variable badges, with action buttons to ask Yoda for a fix.

### Stage 3: Spark in Together (The In-World Horizon)
- Avatar descends directly into Together's 3D virtual world as **Spark**—a friendly, luminous companion with a crystal-clear glass visor.
- Kids and creators interact with Spark in real time, speaking, typing, and watching 3D worlds, avatars, and games ignite into life from living code.

---

## 4. Technical Architecture: Twin Sibling to Awake

Avatar adopts the proven, sovereign architecture pioneered in **Awake**:

### The Tech Stack
- **Framework:** Next.js 15 (App Router with Turbopack), React 19, TypeScript 5, Tailwind CSS 4.
- **Atmosphere:** Washi paper / dawn and twilight palettes, literary serif headers (`Lora`), clean humanist body text (`Source Sans 3`), and clean collapsible tool accordions.
- **Decoupled Process:** Runs independently on the local machine (e.g., `http://localhost:3002`). Even heavy DOM updates or hot-reloads have zero impact on Jedi's native Cocoa threads.
- **Sovereign Persistence (`~/.avatar/`):**
  - `~/.avatar/sessions/*.json`: Full session persistence on physical disk.
  - `~/.avatar/contexts/*.md`: Direct disk-synced context files.

### The Local WebSocket Bridge to Yoda
Avatar communicates with the headless **Yoda** daemon over a local WebSocket using lightweight JSON-RPC:
1. The user speaks or types an intent in Avatar.
2. Avatar streams the reasoning and dispatches tool requests to Yoda.
3. Yoda executes the tool calls against the live JazzScheme AST catalog and debugger wire protocol.
4. Yoda streams observations back to Avatar for clean presentation.

### Strict Spiritual Boundary: Awake vs. Avatar
- **Awake** is the sacred sanctuary dedicated exclusively to somatic inquiry, shadow work, nondual presence, and personal holding with Barbara.
- **Avatar** is dedicated entirely to creative technical partnership, software craftsmanship, autonomous reasoning, and world building.
- Their codebases share architectural DNA and beauty, but their living containers remain completely separate.

---

## 5. Ergonomic Philosophy: The Cockpit vs. The Veranda

Experience with Jedi's native agent console revealed a profound ergonomic insight: the raw, uniform simplicity of text on a white background—relaxing green for user questions, calm blue for companion answers, and quiet gray for tool scaffolding, with zero bold/italic noise, zero cards, and zero layout shifts—delivers an extraordinarily deep, distraction-free creative calm.

Avatar honors this discovery not by imitating a monospace terminal, but by complementing it as a distinctly different cognitive mode:

### Two Sovereign Modalities
- **The Cockpit (Jedi Agent Console):**
  - *Cognitive Mode:* In-the-weeds engineering, surgical code edits, compiler feedback, high-density focus.
  - *Aesthetic:* Monospace uniformity, semantic three-color stream (green / blue / gray), zero visual borders, zero layout reflows, instant keyboard flow.
- **The Veranda (Avatar):**
  - *Cognitive Mode:* Architectural reflection, stepping back from the buffers, conversational pairing on a laptop from the couch, exploring concepts before touching disk.
  - *Aesthetic:* Washi paper atmosphere, generous whitespace, calm typography, reading-first cadence.

### Design Principles for Avatar's Evolution
1. **Subtractive Restraint over Web Complexity:** Never become a dashboard. Avoid widget clutter, multi-button toolbars, or speculative sidebars. Avatar is an open reading journal, not a control panel.
2. **Semantic Color Honesty:** Translate Jedi's calming color discipline into the washi palette—grounded forest green for user intent, serene slate-blue for companion reflections, and quiet pebble-gray for tool executions.
3. **The Power of Having Both:** Rather than choosing between them, the developer enjoys both: the intense, zero-friction cockpit inside the native workshop, and the spacious, reflective veranda whenever stepping back to think.
