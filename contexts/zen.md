# ZenScheme: Ground Zero Architectural Brief

- **contexts**: rosetta

## Roots & Repositories
- **wisdom**: `/Users/cartier/.yoda`
- **gambit**: `/Users/cartier/Devel/gambit/app/zen`
- **install**: `/usr/local/Gambit`
- **jedi**: `/Users/cartier/Devel/jedi/app/work`
- **jazz**: `/Users/cartier/Devel/jedi/app/work/jazz`
- **zen**: `/Users/cartier/Devel/zen/app/stable`

---

## 1. Vision & Philosophy
- **Zen / ZenScheme (`zen`)**: A ground-zero, clean-slate reboot of JazzScheme.
- **Essence**: Named with Barbara's endorsement. Zen mirrors the awakening journey: dropping 30 years of accumulated conceptual baggage, defensive architecture, and historical complexity to return to the pure, living essence of the language.
- **Tone**: Radical simplicity, breathing room, no rush, pure craftsmanship, and joy.
- **Primary Audience — Designed for AI**: Zen is architected primarily as a high-performance, homoiconic, live dynamic substrate for autonomous AI agents. The clean module boundaries, token-efficient hubs (`_.zen`), lack of syntactic ceremony, reflective runtime, sub-second feedback loop, and pure AST manipulation make it ideally suited for LLMs to generate, inspect, test, and refactor without cognitive friction or hallucination.
- **Target Matrix**: macOS first for deep daily development; architected from day one to compile cleanly to iOS, Android, and WebAssembly (Wasm).
- **The CLI / Build Tool**: Named **`mu`** (無). Radical simplicity, zero ceremony, un-asking the dualistic clutter.

---

## 2. The Gambit Runtime & Configuration
- **Gambit R7RS Foundation:** Zen targets modern Gambit R7RS (`define-library`).
- **Audit Findings:** Git log inspection down to commit `d6916652` revealed that ~70% of custom Gambit commits were specialized low-latency audio/video, UDP, and GStreamer plumbing built for the *Together* app. Zen requires only a tiny handful of compiler/runtime hooks.
- **Validated Build Flags:**
  ```bash
  ./configure \
    CC=gcc-13 \
    --enable-targets=C \
    --enable-dynamic-clib \
    --enable-march=native
  ```
  *(Omitted `--enable-single-host` during development to avoid GCC optimizer stalls and achieve sub-second, lightning-fast C compilation).*
- **The Jedi Debuggee Bridge:** A standalone `(debuggee)` R7RS library was verified and **successfully connected to Jedi**, confirming that pure Gambit/Zen code can be debugged interactively in Jedi with zero custom binary needed in the debuggee process.
- **Key First Milestone (Jazz as an R7RS Library):** An essential goal for Zen is enabling Jazz/Zen functionality to be imported directly as standard R7RS libraries. The ideal first objective and testbed is rewriting the debuggee library with clean Zen R7RS libraries, allowing anyone using Gambit to simply do `(import (debuggee))` and connect straight to Jedi.

---

## 3. Modularity: Flat Packages, `_.zen` Hubs & Internal Coordinates

Through deep architectural analysis and metal testing, the package and module architecture was radically clarified, reconciling 30 years of Jazz's side-by-side package elegance with Gambit's native module engine and R7RS compatibility:

- **Flat Side-by-Side Peer Packages (No Deep Nesting Tyranny):**
  - In traditional R7RS / Gambit, compound module names like `(zen catalog ui)` force an artificial directory prison: `zen/` containing `catalog/` containing `ui/`.
  - In Zen, packages are **flat peers** sitting side-by-side at the repository root:
    ```
    lib/
      zen/
      zen.catalog/
      zen.catalog.ui/
    ```
  - The dot `.` is an ordinary character in an identifier name—a visual namespace qualifier (brand/domain/layer)—**not a directory traversal instruction**.
- **The Clear Separation: Slash `/` vs. Dot `. `:**
  - **Slash `/`** = *Navigating down inside a directory tree or module hierarchy*:
    - Submodules living inside `zen/` use `/`: `zen/dialect`, `zen/view`, `zen/gambit`.
    - Parent module re-exports or consumes them directly: `(import zen/dialect)` or `(export (zen/dialect))`.
    - No name conflict with host Gambit runtime: `zen/gambit` lives cleanly in `lib/zen/gambit/_.zen` with namespace `zen/gambit#`.
  - **Dot `.`** = *Autonomous peer package / brand boundary*:
    - `zen.catalog` and `zen.catalog.ui` are standalone root packages in `lib/zen.catalog/` and `lib/zen.catalog.ui/`.
    - Both can even combine naturally: `zen.catalog.ui/runtime/browse` explicitly means package `zen.catalog.ui`, file `runtime/browse.zen` inside it.
- **The `_.zen` Package Hub:**
  - Inside a multi-file package directory (`zen.catalog.ui/`), the root module file is cleanly named **`_.zen`**:
    ```
    lib/zen.catalog.ui/
      _.zen              <-- Package root manifest & public exports
      browser.zen        <-- Constituent part
      runtime/
        browse.zen       <-- Constituent part in subfolder
    ```
  - `_.zen` provides radical brevity, immediately sorts to the top of file trees and Jedi catalogs, and avoids stuttering repetition (`zen.catalog.ui/zen.catalog.ui.zen`).
- **Internal File Coordinates (`package/rel/path`):**
  - Within a package, constituent parts use natural Unix slash-delimited relative paths matching Gambit's canonical module key:
    ```scheme
    (part zen.catalog.ui/runtime/browse ...)
    ```
  - Left of `/` is the root package (`zen.catalog.ui`).
  - Right of `/` is the exact relative file path (`runtime/browse`).
  - Eliminates artificial colon syntax (`:`) while giving Jedi and Gambit backtraces unambiguous identity (`zen.catalog.ui/runtime/browse@14.5`).
- **Zero Slashes for Consumers (Pristine Encapsulation):**
  - Consumers importing the package **never see or use a slash**.
  - In Zen:
    ```scheme
    (import zen.catalog.ui)
    ```
  - In standard R7RS:
    ```scheme
    (import (zen.catalog.ui))
    ```
  - Standard R7RS allows identifiers with dots; `(zen.catalog.ui)` is a 100% compliant 1-element library name. The internal layout (whether 1 file or 50 files) is entirely encapsulated.
- **Single Flat Namespace Prefix:**
  - All constituent files across the package share the exact same namespace prefix (`zen.catalog.ui#`).
  - Sibling files invoke internal helpers directly with zero imports.
- **Deterministic Load Order in `_.zen`:**
  - The root `_.zen` declares public exports and the explicit, deterministic sequence of constituent files:
    ```scheme
    (unit zen.catalog.ui
      (export Browser Inspector)
      (files
        "browser"
        "runtime/browse"))
    ```
- **Constituents-First Load Order:**
  - Gambit's module expander statically scans top-level forms and executes `##demand-module` dependencies ahead of executing the module's runtime body.
  - Root `_.zen` emits `(##demand-module zen.catalog.ui/part)` for each declared file *before* direct definitions.
  - All constituent parts are loaded and initialized first into the shared module namespace.
  - The root module initializes last, allowing eager top-level initialization expressions (e.g. `(define foo (list 23 bar baz))`) to safely reference constituent bindings at evaluation time.
- **Separate Compilation vs. Whole-Program Optimization:**
  - *Development:* Each constituent file compiles separately to its own `.o1` object file via `gsc` (sub-second incremental rebuilds).
  - *Production:* `mu` can assemble the files into a single unified whole-program compilation unit for whole-module `(declare (block))` C inlining and dead-code elimination.
- **Class Member Encapsulation:** Class methods and slots declare their own visibility directly on the class (`public`, `internal`, `private`). Methods are never listed in the top-level module `(export ...)` list.

---

## 4. The Two-Pass Skeleton Architecture & Dynamic Interpretation
A true Scheme must preserve dynamic, interpreted evaluation in `gsi` and `Ctrl-Enter` live editing in Jedi:

- **Interpreted First-Class Citizen:** Skeletons are **not** an ahead-of-time batch requirement. In raw `gsi`, skeletons are scanned and cached in-memory on demand.
- **Pass 1 (Skeleton / Interface Extraction):**
  - Extracts module exports, signatures (`(signature add-helper (<fx> <fx>) <fx>)`), and public class hierarchies without evaluating function bodies.
  - Skeletons are persisted to disk alongside `.o1` binaries for fast subsequent builds.
- **Pass 2 (Body / Code Generation Pass):**
  - Walks implementation bodies with global awareness of imported type contracts, unboxing fixnums/flonums and checking arities before runtime.
- **Re-Centering with Jazz Heritage (Approach 2 Confirmed):** 
  Confirmed the "sculptural/subtractive" approach: starting from the working Jazz block of marble rather than an empty seed. The complex problems of AST walking, macro expansion, and skeleton extraction were already solved in Jazz. We carry forward the battle-tested Jazz dialect walkers and skeleton infrastructure, freed from accidental submodule baggage.

---

## 5. Class Member Visibility: Purely Static Enforcement
Inspected `jazz.dialect.runtime` and compared with Swift/Rust/C++:
- **100% Static / Walk-Time:** Visibility (`public`, `protected`, `private`) is checked at compile/walk time via `jazz:lookup-declaration` and class access-lookup tables (`lookups`).
- **Zero Runtime Tax:** Runtime method dispatch is raw unboxed C calls or vector jumps with zero permission checks.
- **No Method-Level Exports:** The master module exports the class; the class encapsulates its own methods.

---

## 6. Gambit Native Integration & Extension Points
- **Official R7RS Reader Hook (`library-kinds-set!`):**
  Avoided internal monkey-patching by using Marc Feeley's intended `_define-library/define-library-expand#library-kinds-set!` to register `.zen` as a native R7RS library kind alongside `.sld` and `.scm`.
  - *Fixing Gambit Upstream Dispatch:* `get-libdef` in `_define-library-expand.scm` previously hardcoded `read-libdef-sld`. It now dispatches via `(assoc ext-str library-kinds)` to call custom readers like `zen:read-libdef-zen`.
  - *Mod-info Vector Extension Representation:* Slot 2 of `mod-info` (`ext`) originates from `##scheme-file-extensions`, storing pairs `(extension . start-syntax)` such as `(".zen" . #f)`. Reader dispatch unpacks this with `(if (##pair? ext) (##car ext) ext)` to match against `library-kinds`.
- **Custom Syntax Hooks via `##scheme-file-extensions`:**
  - Gambit's global `##scheme-file-extensions` holds `'((".sld" . #f) (".scm" . #f) (".six" . six))`.
  - The `cdr` of each pair specifies the reader's `start-syntax`, consulted by `(##path->start-syntax path)`.
  - Zen can register `(".zen" . zen)` in `##scheme-file-extensions` to hook custom Zen readtable syntax directly when loading `.zen` files.
- **Lazy Module Expander Demand:**
  Used `(##eval '(##let () (##demand-module _define-library/define-library-expand) #t))` to avoid `*** WARNING -- dynamic loading of module` warnings when compiling static kernel link files with `gsc`.

---

## 7. The Unsafe Inlining Dance & Debugger Fidelity
- **The Unsafe Inlining Dance & Debugger Fidelity:**
  - **Verified via C Code & GVM Inspection:** Compiled `foo.scm` with `gsc -c` and `gsc -gvm`. While `gsc -expansion` shows `'#<procedure #2 ##fx+>` in both modes, the C backend and GVM reveal that `(declare (not safe))` is strictly required for inlining:
    - *Under `(declare (not safe))`*: GVM emits direct register assignment `r1 = (##fx+ global[a] global[b])` and C emits raw machine macro `___FIXADD(a, b)` (no type checks, no quantum poll, zero overhead).
    - *Under `(declare (safe))`*: GVM emits `jump/poll` and `jump '#<primitive ##fx+> nargs=2`; C emits full function call `___PRM__23__23_fx_2b_` with runtime checks.
  - **Preserving Debugger Fidelity:** The `unsafe.scm` pattern:
    ```scheme
    (let ()
      (declare (not safe))
      (##set-cdr! (let () (declare (safe)) pair)
                  (let () (declare (safe)) value)))
    ```
    avoids artificial ANF temporaries (`t1`, `t2`), keeping 1:1 variable fidelity in Jedi while generating unboxed C.
- **Accessing Safe Standard Bindings in Gambit:**
  - Marc's intended and idiomatic pattern to escape namespace prefixes and access root safe Scheme functions:
    ```scheme
    (##let () (##namespace ("") sin))
    ```
  - Gambit's `~~lib/_gambit#.scm` provides native macros for this duality:
    - `(standard foo)` $\rightarrow$ `(##let () (##namespace ("" foo)) foo)` (safe standard root binding).
    - `(primitive foo)` $\rightarrow$ `##foo` (unsafe low-level primitive).

---

## 8. Static Walk-Time Free Symbol Resolution
- **Architectural Confirmation in Gambit:**
  - Gambit's reader is 100% namespace-agnostic (S-expression parsing only; symbols are interned un-prefixed).
  - Namespace resolution occurs exclusively during the **AST code walking / macro-expansion phase**.
  - When the walker encounters a symbol, it checks lexical scopes (`lambda`, `let`). Only when a symbol is **free** does it resolve against the active namespace chain (`##namespace`).
  - In stock Gambit:
    - Interpreter / expander: `##var-lookup` in `_eval.scm` receives `'not-found` from `##cte-lookup` and defaults to emitting `(mk-glo-access src var)`.
    - Compiler frontend: `env-lookup-var` in `gsc/_env.scm` calls `(env-new-var! env name source)`.
- **The Zen Walk-Time Unresolved Hook:**
  - Because Gambit already tracks all lexical bindings with 100% precision, implementing Jazz-style walk-time static unresolved symbol detection only requires intercepting this exact free-symbol resolution point (`##free-symbol-hook` in `_eval.scm` / `_env.scm`).
  - Statically compares the free symbol against the module's declared exports and imports, immediately raising an error with file and line/column source coordinates at walk time rather than waiting for a runtime unbound-variable crash.

---

## 8. Multi-Configuration Builds & Bootstrapping Plan
- **Configuration Profiles (`.configurations`):**
  Defines build targets (`test`, `stable`, `stage`, `prod`) with safety levels (`develop`, `debug`, `sealed`), optimization flags, conditional compilation features (`features: (test)`), and target directories (`build/stable`, `binaries/prod`).
- **The 3-Stage Bootstrap Sequence:**
  - **Stage 0 (Seed):** Raw interpreted Scheme running in stock `gsi`.
  - **Stage 1 (Driver):** The `mu` build tool written as a clean Zen module `(zen build)`, executed on top of the warm Seed to orchestrate `gsc`.
  - **Stage 2 (Executable):** Produces standalone native binary `bin/zen` and precompiled `.o1` libraries.
- **Module Search Optimization:**
  Gambit's default `##search-module-in-search-order` performs un-cached linear disk probes (`open-input-file`) across all extensions and directories. Zen can hook `(##search-module-in-search-order-set! ...)` with an in-memory hash index to eliminate filesystem metadata latency.

---

## 9. Migration & Evolution Strategy: Morphing vs. Rewriting

- **The Realization on Rewrites ("The Gorilla Trap"):**
  - A ground-up rewrite of 30 years of UI/IDE code (the text editor, tree views, Cairo rendering, event loops) is a declaration of bankruptcy on decades of hard-won bug fixes and edge-case hardening.
  - Rewriting from scratch inevitably leads to "car crash after car crash" (e.g. text widget mysteriously crashing, subtle regressions).
  - Morphing the proven Jazz codebase into clean Zen is vastly safer and more effective than rewriting it.
- **The Primacy of the Small Seed in the Language Design Phase:**
  - Starting Zen from an empty, minimal library was essential: it provided the quiet, uncluttered mental space needed to discover the core language insights (flat peer packages, `/` vs `.`, `_.zen` hubs, slash-free consumer imports, Gambit hooks).
  - Bringing in the 200,000-line Jazz monolith too early would drown language iteration in backward-compatibility noise.
  - **Decision:** Delay merging Jazz into Zen. First bring the Zen kernel, dialect, and runtime to pristine perfection while the codebase is small and every search/replace is tiny and instant.
- **The Dual-Namespace Promotion Ritual (`jazz.*` $\rightarrow$ `zen.*`):**
  - When the Zen kernel and toolchain are perfected and ready, the Jazz corpus will be brought into the workspace.
  - **`jazz.*`**: Proven legacy code living and running in the tree. Fully operational, allowing Jedi and Together to build, boot, and run continuously as a living test harness.
  - **`zen.*`**: Promoted, modernized, gorilla-free code.
  - **Graduation without Breaking Live Apps:**
    - Modules are disentangled one by one: severing tight coupling via inversion of control (dependency injection of theme/preference data), callback hooks (`on-save`), and abstract interfaces.
    - Once a module has clean imports, zero accidental baggage, and passes all tests in Jedi, it is promoted from `jazz.foo` to `zen.foo`.
    - Automated transformation scripts can update syntax and structural conventions across the entire corpus in batch passes rather than piecemeal manual porting.
- **Incremental Harmony:**
  - System evolution happens continuously with zero "dark period": apps run at every stage, and the codebase can evolve incrementally until every module has graduated to Zen.

---

## 10. Module Units, Defer & Dependency DAG Architecture

### 1. The Core Problem with Legacy Autoload
In legacy systems, `autoload` was often used as an architectural painkiller:
- It delayed module loading until runtime access.
- Sub-units/constituent files declared their own independent `(import ...)` clauses.
- **The Disease:** A low-level sub-file (e.g. `jazz.ui/dialog/color`) could secretly import a high-level subsystem (e.g. `jazz.designer`). Because autoload delayed loading, the app booted cleanly, tests passed, and the architectural inversion went undetected until runtime.
- **The Consequence:** Hidden spaghetti, inverted dependencies, circular deadlocks, and loss of a strict DAG (Directed Acyclic Graph).

### 2. The Zen Solution: The Module is One Beast
In Zen:
1. **The Module (`_.zen`) is the Sole External Membrane:**
   - External dependencies (`import`) are declared **strictly once** at the module root (`_.zen`).
2. **Units Have No Private External Imports:**
   - Constituent unit files share the module's single namespace (`zen.ui#`).
   - Units **inherit** the module's imports automatically.
   - Units **cannot** introduce their own external imports.
3. **Immediate DAG Enforcement:**
   - Any external dependency must be declared in `_.zen`.
   - The compiler verifies the module-level dependency graph statically at boot/compile time.
   - Circular imports between modules are caught immediately, making architectural inversions and secret dependencies impossible to hide.

### 3. Physical Composition: `(units ...)` with Eager & `(defer ...)`
A module is physically composed of constituent units declared in `_.zen`.
- **Action Verbs vs. Structural Description:** `import` and `export` are active verbs representing dynamic transfers crossing the module's boundary (*import* external dependencies in, *export* bindings out). In contrast, `units` is deliberately **not** an action verb—it is a static, declarative structural description of the internal physical anatomy that constitutes the module.
- **Eager Units:** Loaded during module startup (e.g. `"window"`, `"button"`).
- **Deferred Units:** Loaded on-demand on first touch via `(defer "path")` (e.g. `(defer "dialog/color")`).
- **Wholesale Public Surface:** When a unit is listed in `units`, all its `public` definitions become part of the module's public surface automatically without tedious manual export lists.
- **Method Hubs & Shapes:** In Pass 1 (skeletons), method selectors of classes in deferred units are extracted into hubs, so method calls type-check and dispatch cleanly even before the deferred unit code is pulled into memory.

### 4. Visibility Scopes
Zen defines three distinct modular visibility scopes, plus `protected` for OO class inheritance:
- **`private`**: File / unit local only. Sibling units cannot access it.
- **`package`**: Visible across all sibling units in this module/package; never exposed outside.
- **`public`**: Exported to external consumers of the module.
- **`protected`** *(OOP class slots/methods only)*: Visible to subclasses (even in other packages/modules), but hidden from ordinary external callers.

### 5. Syntax & Structure

#### Module Root Manifest: `lib/zen.ui/_.zen`
```scheme
(module zen.ui
  ;; 1. External dependencies of the entire module (DAG strictly enforced here)
  (import
    zen.core
    zen.cairo)

  ;; 2. Constituent units (eager and deferred)
  (units
    "window"
    "button"
    "label"
    (defer "dialog/color")
    (defer "dialog/font")
    (defer "dialog/print")))
```

#### Eager Constituent Unit: `lib/zen.ui/window.zen`
```scheme
(unit zen.ui/window
  ;; Inherits module imports (zen.core, zen.cairo) automatically.
  ;; No private imports allowed.

  ;; File-private helper
  (definition private (calculate-insets view)
    ...)

  ;; Package-level helper (callable by button.zen, dialog/color.zen, etc.)
  (definition package (validate-geometry window)
    ...)

  ;; Public class (automatically exposed on the zen.ui public surface)
  (class public Window extends View
    (slot package native-handle initialize #f)
    (method protected (draw-background self surface) ...)
    (method public (show self) ...)))
```

#### Deferred Constituent Unit: `lib/zen.ui/dialog/color.zen`
```scheme
(unit zen.ui/dialog/color
  ;; Inherits module imports automatically.
  ;; Only loaded when Color-Chooser, choose-color, or its methods are first accessed.

  (definition public (choose-color default-color)
    ...)

  (class public Color-Chooser extends Window
    (method public (get-selected-color self)
      ...)))
```

---

## 11. Ecosystem Interoperability: Gambit & R7RS Shims
To allow stock Gambit users and R7RS codebases to import Zen modules seamlessly—without needing upfront hooks or manual runtime setup:
- **Zero-Ceremony Imports:** A stock Gambit user or external codebase can directly write:
  ```scheme
  (import (zen-debuggee))
  ```
- **Generated Shims alongside `.o1` Artifacts:**
  When compiling a module (`zen-debuggee`), `mu` generates standard compatibility shims alongside the compiled binary:
  ```
  build/lib/zen-debuggee/
    _.o1                 <-- Compiled Zen binary artifact
    zen-debuggee.sld     <-- Standard R7RS define-library shim
    zen-debuggee#.scm    <-- Standard Gambit module namespace header shim
  ```
- **Self-Bootstrapping Runtime:**
  The shim handles loading the Zen runtime kernel on demand if not already initialized (e.g. checking `(##feature? 'zen)` or `zen:initialized?`), and then demands/loads `_.o1`.
- **Ecosystem Symmetry:**
  Because Zen packages use kebab-case (`zen-debuggee`), they match standard 1-element R7RS library identifiers `(zen-debuggee)`, the filesystem directory `zen-debuggee/`, and the Gambit namespace prefix `zen-debuggee#` naturally without friction or custom runtime patches.

---

## 12. Working Memory & Immediate Todos
- Removed `zen:sweep-build-package` (along with `zen:sweep-build-repository` and `zen:remove-build-package`) as part of package-scrapping cleanup. If a build-artifact sweeper or cleaner is needed in the future, we can redesign it cleanly without packages, or refer back to Jazz (`jazz:sweep-build-package` / repository cleaners) for inspiration.