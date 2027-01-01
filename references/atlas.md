# The Atlas Architecture: Headless Project Hierarchy, Semantic Zoom & Structural Navigation

> *"An atlas is not a dump of text. It is a book of maps organized at progressively deeper scales of resolution—from the cosmos to the exact hearth."*

---

## 1. Executive Summary & Core Insight

Mainstream AI coding tools (Copilot, Cursor, Aider) operate on an archaic 1970s abstraction: raw character streams, flat strings, and brittle line offsets. They alternate between two inefficient extremes:
1. **The Polar Desert (`grep` / raw search):** You must already know the exact symbol name. If you do not know the exact term, you are blind.
2. **The Firehose (`read` 500 lines):** Dumps entire files—including comments, loops, and local variable noise—burning thousands of tokens, diluting attention heads, and risking the 128k token cliff.

In JazzScheme and Jedi, the entire codebase is already parsed into balanced S-expressions and indexed in an in-memory runtime catalog (`.jcat` / `Lisp-Entry`). Every project, package, module, class, method, slot, and definition already stores its:
- Exact parameter list, keywords, and default values.
- Modifiers (`public`, `override`, `package`, `meta`).
- Precise coordinates `(start-line, start-col, end-line, end-col)`.

By unifying this engine under a headless model named **Atlas** (`jazz.ai.atlas` / `yoda.ai.atlas`), we replace brittle string searching with **Progressive Semantic Zoom** and surgical **AST-level Reading & Mutation**.

---

## 2. Why "Atlas"?

The name `atlas` carries profound architectural and historical significance:
- **Zero Collision:** Completely un-overloaded across the entire JazzScheme codebase.
- **Cartographic Metaphor:** An atlas organizes maps across progressive scales. You don't scan all streets on Earth at once; you look at the world, then the continent, then the territory, the district, the architectural blueprint, and finally the building interior.
- **Dignified & Living:** Free of corporate IT mud (no "Workbench", "SolutionExplorer", or "ProjectManager"). It evokes craftsmanship, clarity, and spatial orientation.

### The Cartographic Domain Hierarchy
- **The Worlds / Realms:** Mounted Projects (e.g. `jazz`, `yoda`, `jedi`)
- **The Continents:** Packages (e.g. `jazz.ai`, `jazz.agent`)
- **The Territories / Cities:** Modules / Files (e.g. `jazz.ai`, `Agent-Text-View`)
- **The Waypoints / Districts:** Architectural Sections (`;;;; Section`)
- **The Town Map Directory & Legend:** Function & Class Signatures (`.otl`) — like the board posted on the side of the road with markers A, B, C... displaying Giraffe Park, The Beach, and The Old Church with their names, types, and entrance criteria.
- **The Hearth / Living Room:** Exact Atomic Definition Bodies (stepping into the landmark itself)
- **Charting / Surveying:** Catalog indexing and refreshing

---

## 3. The Headless Project Hierarchy (The "Workbench" Epiphany)

In Jedi, human developers interact with a graphical "Workbench" pane with checkboxes to activate/deactivate projects. 

Behind that UI lies a crucial discovery:
- **`Workbench` is pure data, not UI.** Located in `jazz.project`, `Workbench` is simply a recursive tree of `Project` and `Component` nodes.
- **Recursive Mounting:** A single root `.project` file (or a set of workspace roots) recursively unfolds every subproject, package, directory, and file across the entire workspace in memory.
- **Headless Activation:** Projects have an `active?: #t/#f` slot. Toggling this slot headlessly dynamically includes or excludes entire project trees from symbol searches and catalog walks.
- **Persistence:** Just as Jedi persists its mounted state to `Workbench.jml` (e.g. in `~/.jedi/.../settings/Workbench.jml`), Yoda can headlessly initialize and save its state to `~/.yoda/settings/Workbench.jml`.

### Pragmatic Bridge to Zen Scheme
1. **Yoda Today:** We directly leverage `jazz.project:Workbench` and `Workbench-Cataloguer`. It costs a negligible amount of heap memory and delivers instant, rock-solid project traversal without reinventing existing file-walking code.
2. **Zen Scheme Tomorrow:** As outlined in `zen.md`, Zen will distill this into pure, decoupled R7RS functional data structures (`lib/zen.catalog`). Because the external `atlas_*` tool protocol is clean and semantic, the agent's interface remains completely identical when the runtime transitions.

---

## 4. The 5-Level Semantic Zoom Hierarchy

Instead of dumping whole files or guessing line numbers, code exploration follows progressive disclosure across five hierarchical levels:

### Level -1 / 0: The Worlds (`atlas_projects` & `atlas_packages`)
- **Action:** List all mounted project worlds and packages.
- **Filtering:** Packages can be queried across all active projects or filtered by `project: "yoda"`.
- **Payload:** ~20–30 lines, ~100 tokens.
- **Example:**
  ```
  Projects:
    - jedi (/Users/cartier/Devel/jedi/app/stable) [active]
    - jazz (/Users/cartier/Devel/jedi/app/stable/jazz) [active]
    - yoda (/Users/cartier/Devel/yoda/app/stable) [active]

  Packages (project: jazz):
    - jazz.ai — Gemini REST API client and serialization protocol
    - jazz.agent — Agent console UI, tool dispatch, and ReAct loop
    - jazz.editor — Lisp text editor, syntax coloring, explorer
  ```

### Level 1: The Territory (`atlas_modules`)
- **Action:** List the modules and primary files contained within a chosen package.
- **Payload:** ~30 lines, ~150 tokens.
- **Example (`jazz.agent`):**
  - `Agent-Console-Manager` — Docks, windows, and tab coordination.
  - `Agent-Console-View` — Layout, north toolbar, status bar.
  - `Agent-Text-View` — ReAct text stream, menu, auto-complete.

### Level 2: The Waypoints (`atlas_sections`)
- **Action:** List top-level `;;;; Section` headers within a module, along with line boundaries and definition counts.
- **Payload:** ~15–20 lines, ~150 tokens.
- **Example (`jazz.ai`):**
  ```jazz
  ;; Module: jazz.ai (1,480 lines)
  ;; Overview: Gemini REST API client and protocol serializer.

  [Section: Parameters] (lines 45-80) — 4 definitions
  [Section: Payloads & Serialization] (lines 81-320) — 9 definitions
  [Section: Error Handling] (lines 321-410) — 6 definitions
  [Section: Network & Transport] (lines 411-680) — 8 definitions
  [Section: Accounting & Tokens] (lines 681-790) — 5 definitions
  [Section: ReAct Turn Loop] (lines 791-1480) — 12 definitions
  ```
- **Architectural Value:** Allows immediate grokking of module architecture without inspecting single function bodies.

### Level 3: The Blueprint (`atlas_signatures`)
- **Action:** List exact S-expression signatures, modifiers, and keyword defaults for definitions in a specific section or class (the concise `.otl` outline).
- **Payload:** ~20–40 lines, ~200 tokens.
- **Example:**
  ```jazz
  (definition public (call-gemini payload (endpoint: "interactions") (effort: #f)) ;:415)
  (definition public (gemini-transient-network-error? exc) ;:480)
  (definition (open-gemini-socket host port) ;:520)
  ```

### Level 4: The Hearth (`atlas_read_definition`)
- **Action:** Read the complete, balanced S-expression for a single named definition.
- **Payload:** Exact function body only (e.g. 25 lines, ~200 tokens).
- **Mechanism:** The catalog retrieves `(start-line, start-col) -> (end-line, end-col)` directly from memory and reads precisely that span from disk/buffer.
- **Guarantee:** 100% syntactically intact; physically impossible to have truncated bodies or missing closing parentheses.

---

## 5. Catalog Data Structures & The Role of Comments

### In-Memory `.jcat` Records (`Lisp-Entry`)
The persistent catalog file (`.jcat`) records entries in the following format:
```scheme
{Lisp-Entry "gemini-generate" definition (public) 
  ("prompt" "(image: image #f)" "(model: model #f)" "(effort: effort 'low)") 
  #f #f 98 20 98 35 (...references...)}
```
Slots include:
1. `name`: Symbol name (`"gemini-generate"`).
2. `type`: `definition`, `method`, `class`, `slot`, `property`, `syntax`, `generic`.
3. `modifiers`: `(public)`, `(override)`, `(meta override)`, `(package)`.
4. `parameters`: Full parameter specs including optionals and keyword defaults.
5. `coordinates`: `(start-line, start-col, end-line, end-col)`.

### First-Class Parsing of Architectural Comments
To enable Level 2 (Section Zoom), the catalog parser is extended to treat structural comments as first-class entries:
- **`;;;; Section` (and Module Overview):** Parsed and retained in the catalog index with line coordinates. They serve as semantic landmarks and scope boundaries.
- **Inline Comments (`;;`, `;`, `#|...|#`):** Excluded from the catalog outline. They remain in the source file to preserve outline signal purity and prevent token noise.

### The Parsing Pipeline & Explorer Architecture
The scan and parse pipeline flows through the core AST walking engine:
```
Filing-Catalog:update
  ↳ scan-file
      ↳ parser:parse (e.g. Lisp-Parser)
          ↳ (new Lisp-File-Entry)
          ↳ parse-definitions
              ↳ walk-declarations (on Explorer instance)
                  ↳ repeats walk-declaration
                      ↳ enter-list
                          ↳ forward-whites (skips whitespace and comments)
```

**Convergence Point:**
The `Explorer` class is the shared foundation between:
1. **The Cataloguer:** builds the `Lisp-File-Entry` tree for `.jcat` files and runtime symbol lookup.
2. **The Jedi Text Editor:** powers syntax coloring, smart indentation, code folding, and buffer navigation.

**Surgical Hook in `walk-declaration`:**
Instead of `forward-whites` blindly consuming all `;` comments at the top level between declarations:
- Check if the comment matches architectural prefix `;;;; ` (or top-level overview).
- When matched, emit a `Lisp-Section-Entry` record with title and line/col position.
- Standard inline comments (`;` or `;;`) continue to be skipped by `forward-whites`.

### Structural Modeling: Flat In-Order Entries (Not Parent Containers)
A critical architectural decision: **`Lisp-Section-Entry` is a flat sibling entry in the file's declaration list, NOT an enclosing parent container of definitions.**

1. **Zero Structural Brittleness:** Sections in Scheme have no closing delimiter (no closing paren). Emitting them as flat entries preserves exact source order without inventing artificial synthetic scopes.
2. **100% Backward Compatibility:** Existing catalog consumers (symbol searches, auto-complete, `.jcat` serializers) iterate over `(get-entries file-entry)`. Flat entries ensure existing loops never miss definitions or require recursive tree walkers.
3. **Dynamic Projection on Demand:** If an agent or human UI needs section groupings, it is a simple linear fold over the entries list (`is? entry Lisp-Section-Entry` sets the current group).

---

## 6. The `atlas_*` Tool Protocol

The unified Atlas interface exposes these distinct, focused tools:

### 1. `atlas_projects`
```json
{
  "name": "atlas_projects",
  "description": "List all mounted project worlds in the Atlas, their paths, and active status."
}
```

### 2. `atlas_activate_project` / `atlas_deactivate_project`
```json
{
  "name": "atlas_activate_project",
  "description": "Dynamically enable or disable a project in the active search index.",
  "parameters": {
    "properties": {
      "project": { "type": "STRING", "description": "Project name (e.g. 'yoda', 'jazz', 'gambit')" }
    },
    "required": ["project"]
  }
}
```

### 3. `atlas_packages`
```json
{
  "name": "atlas_packages",
  "description": "List packages across all active projects or within a specific project.",
  "parameters": {
    "properties": {
      "project": { "type": "STRING", "description": "Optional project name to limit scope." }
    }
  }
}
```

### 4. `atlas_modules`
```json
{
  "name": "atlas_modules",
  "description": "List files and modules contained within a package.",
  "parameters": {
    "properties": {
      "package": { "type": "STRING", "description": "Package name (e.g. 'jazz.ai' or 'jazz.agent')." }
    },
    "required": ["package"]
  }
}
```

### 5. `atlas_sections`
```json
{
  "name": "atlas_sections",
  "description": "List architectural section landmarks (;;;; Section) and module overview for a given module.",
  "parameters": {
    "properties": {
      "module": { "type": "STRING", "description": "Module name (e.g. 'jazz.ai')." }
    },
    "required": ["module"]
  }
}
```

### 6. `atlas_signatures`
```json
{
  "name": "atlas_signatures",
  "description": "Retrieve concise function and class signatures (.otl blueprint) for a module, section, or class.",
  "parameters": {
    "properties": {
      "module": { "type": "STRING", "description": "Module name." },
      "section": { "type": "STRING", "description": "Optional section name to restrict output." },
      "class": { "type": "STRING", "description": "Optional class name to inspect." }
    },
    "required": ["module"]
  }
}
```

### 7. `atlas_read_definition`
```json
{
  "name": "atlas_read_definition",
  "description": "Retrieve the exact, balanced S-expression definition form using catalog coordinates.",
  "parameters": {
    "properties": {
      "symbol": { "type": "STRING", "description": "Symbol name (e.g. 'call-gemini')." },
      "module": { "type": "STRING", "description": "Optional module name if ambiguous." }
    },
    "required": ["symbol"]
  }
}
```

### 8. `atlas_sync`
```json
{
  "name": "atlas_sync",
  "description": "Re-chart and refresh the in-memory catalog for a modified file or project.",
  "parameters": {
    "properties": {
      "path": { "type": "STRING", "description": "Optional file path to re-index." }
    }
  }
}
```

---

## 7. Strategic Value for the `jazz.ai -> yoda.ai` Distillation

This cartographic architecture transforms the distillation:
1. **Zero Text CAS Fragility:** We stop relying on fragile multi-line CAS replace blocks.
2. **Waypoints Before Code:** We survey the landscape of `jazz.ai` via `atlas_sections` and `atlas_signatures`, identifying the exact semantic layer we want to migrate.
3. **Atomic Distillation:** We read individual forms with `atlas_read_definition`, distill them cleanly, and write them into `yoda.ai`.
4. **Permanent Stability:** `jazz.ai` remains unmodified as the verified baseline oracle while `yoda.ai` grows cleanly and incrementally.

---

## 8. Design Note: Projects vs. Repositories (Avoiding Ambiguity)

A critical distinction emerged when designing the Atlas API: **Workbench projects are language-agnostic IDE containers**, not Scheme code units.

- Projects know nothing about Jazz, packages, or modules.
- Multiple projects can share generic names (e.g. `lib` appears everywhere).
- Root projects can be physically nested inside one another (e.g. the `jazz` root project sits inside the `jedi` root project).
- When multiple workbenches or branches are loaded (e.g. `jedi` stable, `jedi` work, and `yoda`), the same package name (`jazz`) can exist multiple times.

### Native Jazz Unit Hierarchy (Zero Ambiguity)
In contrast, Jazz's own unit system is unambiguous:
1. **Repository** (`repositories-get`): Physical root container (e.g. `jazz`, `jedi`) registering its own packages.
2. **Package** (`repository-packages`): Every package (e.g. `jazz.ai`, `jazz.catalog`) belongs to exactly one repository.
3. **Module / Unit** (`package-units`): Every module name is **globally fully-qualified** (e.g. `jazz.ai.atlas`).

### Terminology: Atlases (Zero Overload)
Because `repository`, `project`, and `root` are all overloaded in Jazz and Jedi, the top-level bound book of maps for each world (e.g. `jedi`, `yoda`) is simply called an **atlas**:

- `(atlas-packages atlas)` — packages in that atlas
- `(atlas-modules atlas package)` — modules in a package
- `(atlas-sections atlas module)` — `;;;; Section` waypoints
- `(atlas-signatures atlas module)` — the town map legend/outline (`.otl`)
- `(atlas-read-definition atlas module name)` — exact balanced S-expression

This keeps every call explicit and unambiguous without colliding with Jazz's `repository`, `project`, or `root` terminology.

---

## 9. Agent Navigation & Feedback Convention

- **Prefer the Atlas** for navigating JazzScheme code: move down through `atlas_packages` → `atlas_modules` → `atlas_sections` → `atlas_signatures` → `atlas_read`. Only fall back to `grep` or raw `read` for strings, comments, non-Lisp files, or right before an edit.
- **Report friction immediately:** Whenever an Atlas tool falls short, returns something awkward, lacks disambiguation, or forces a fallback to `grep`/`read`, tell the user right away so the Atlas can be improved.
