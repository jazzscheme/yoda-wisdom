# Personalized PageRank for JazzScheme: Dynamic Catalog Mapping

> *"Instead of parsing files with Tree-sitter or burning exploratory search steps, use Personalized PageRank over Jedi's native catalog to dynamically inject relevant AST signatures within a fixed token budget."*

---

## Dependencies

- **contexts**: jedi, cost
- **references**: jazz, coding, rosetta

---

## 1. Executive Summary & Concept

In mainstream language ecosystems (Python, TypeScript, Rust), autonomous AI coding tools like Aider build a **repository map** using Tree-sitter:
1. Parse repository files into Abstract Syntax Trees (ASTs) to extract definitions and call sites.
2. Build a directed dependency graph of definitions and references.
3. Run **Personalized PageRank (PPR)** to score and rank symbols relative to the active file or user prompt.
4. Pack the top-ranked signatures into a compact text outline (1,000–2,000 tokens) in the prompt.

### The JazzScheme / Jedi Advantage
Jedi does not need Tree-sitter. Jedi **already maintains a comprehensive, indexed in-memory catalog** of every definition, module, class, method, slot, property, and reference across the entire JazzScheme workspace.

Instead of parsing source files on the fly:
- **Nodes:** Definitions already present in the catalog (`jazz.catalog`).
- **Edges:** Symbol reference occurrences already indexed by Jedi.
- **Algorithm:** A 25-line power-iteration loop running in milliseconds on Gambit tables.

---

## 2. Core Mechanics

### Standard PageRank vs. Personalized PageRank
- **Standard PageRank:** Simulates a random surfer teleporting uniformly to any node in the global graph ($1/N$). It finds globally ubiquitous symbols.
- **Personalized PageRank (PPR):** The random surfer teleports *strictly* back to a targeted **seed set** (with probability $1 - \alpha$). The random walk explores outward from those seeds along reference edges, concentrating rank mass in the immediate neighborhood of the developer's active work.

### Graph Edges & Flow Direction
- **Forward Reference ($A \rightarrow B$):** Symbol $A$ invokes or references symbol $B$. When $A$ is in the active file (seeded), rank flows forward to $B$ (discovering helper functions, superclasses, and dependencies $A$ needs).
- **Reverse Reference ($B \rightarrow A$ with lower weight, e.g., $0.2 - 0.3$):** Allows rank to trickle back to callers and usage examples of $A$.

### Teleportation & Damping Factor ($\alpha$)
- **$\alpha$ (Damping factor, typically $0.75 - 0.85$):** The probability of continuing the random walk along outgoing edges.
- **$1 - \alpha$:** The probability of teleporting back to the personalization seed vector.
- Lower $\alpha$ (e.g. $0.60$) keeps results tightly bound to 1-hop neighbors; higher $\alpha$ (e.g. $0.85$) explores 2- to 3-hop dependencies.
- **Dangling Nodes:** Nodes with zero outgoing references distribute their rank share back to the seed vector so total probability mass is preserved.
- **Convergence:** 15–20 power iterations settle the relative ranking; exact float convergence is unnecessary for top-$K$ selection.

---

## 3. Two-Layer Architecture for Prompt Economy

Applying PageRank to a language standard library has one key hazard: basic primitives (`car`, `cdr`, `cons`, `define`, `let`) would accumulate immense in-degree centrality and dominate the top results.

We solve this using a two-layer prompt architecture:

1. **Static Foundation Core (Cached Prefix $\ge$ 32k tokens, 75% discount):**
   - Invariant syntax, AST forms, core language conventions, and tool schemas.
   - Basic primitives are excluded from the PageRank graph.
2. **Dynamic Catalog Layer (Variable 1,500–2,500 tokens):**
   - Populated by Personalized PageRank over specialized frameworks and domain modules (`jazz.ui`, `jazz.agent`, `jazz.designer`, graphics, layout).
   - Seeds:
     * Active buffer: Symbols declared or referenced in the current file.
     * Imported modules: Exports of modules declared in the `(import ...)` header.
     * Prompt tokens: Symbol identifiers mentioned in the user's prompt.

---

## 4. Minimal Reference Implementation

The entire algorithm requires no external libraries and runs directly on Gambit/Jazz hash tables:

```jazz
(definition (personalized-pagerank nodes edges seeds
                                   (alpha: alpha 0.85)
                                   (iterations: iterations 20))
  ;; nodes: list of symbol keys
  ;; edges: list of (source target weight)
  ;; seeds: alist of (symbol . weight) for active file / prompt symbols
  (let ((n (length nodes))
        (scores (make-table))
        (seed-map (make-table init: 0.0))
        (out-edges (make-table init: '()))
        (out-weight (make-table init: 0.0)))
    
    ;; 1. Normalize seed vector (fallback to uniform if no seeds)
    (let ((seed-sum (apply + (map cdr seeds))))
      (if (> seed-sum 0.0)
          (for-each
            (lambda (s)
              (table-set! seed-map (car s) (/ (cdr s) seed-sum)))
            seeds)
        (for-each
          (lambda (u)
            (table-set! seed-map u (/ 1.0 n)))
          nodes)))
    
    ;; 2. Index outgoing edges and total outgoing weights per node
    (for-each
      (lambda (e)
        (bind (u v w) e
          (table-set! out-edges u (cons (cons v w) (table-ref out-edges u)))
          (table-set! out-weight u (+ (table-ref out-weight u) w))))
      edges)
    
    ;; 3. Initialize scores to seed distribution
    (for-each
      (lambda (u)
        (table-set! scores u (table-ref seed-map u)))
      nodes)
    
    ;; 4. Power iteration loop
    (let loop ((iter 0))
      (when (< iter iterations)
        (let ((next-scores (make-table init: 0.0))
              (dangling-mass 0.0))
          
          ;; Distribute rank along edges or accumulate dangling mass
          (for-each
            (lambda (u)
              (let ((s (table-ref scores u))
                    (total-w (table-ref out-weight u)))
                (if (= total-w 0.0)
                    (set! dangling-mass (+ dangling-mass s))
                  (for-each
                    (lambda (edge)
                      (let* ((v (car edge))
                             (w (cdr edge))
                             (share (* alpha s (/ w total-w))))
                        (table-set! next-scores v (+ (table-ref next-scores v) share))))
                    (table-ref out-edges u)))))
            nodes)
          
          ;; Apply teleportation + dangling mass back to seeds
          (for-each
            (lambda (u)
              (let* ((seed-w (table-ref seed-map u))
                     (teleport (* (+ (- 1.0 alpha) (* alpha dangling-mass)) seed-w)))
                (table-set! next-scores u (+ (table-ref next-scores u) teleport))))
            nodes)
          
          (set! scores next-scores)
          (loop (+ iter 1))))) ; loop
      ) ; when
    
    ;; 5. Return sorted alist of (symbol . score), descending
    (sort (table->list scores)
          (lambda (a b)
            (> (cdr a) (cdr b))))))
```

---

## 5. Integration Patterns in Jedi

- **Pattern A: Dynamic Prompt Enrichment:**
  Before dispatching to Gemini, Jedi seeds PageRank with the active editor window's buffer and prompt text, serializing the top 30–50 method/class signatures into the prompt. Eliminates multi-turn search overhead for unfamiliar libraries.
- **Pattern B: Agent Tool (`repo_map`):**
  Expose a high-level tool allowing the agent to ask for an structural subgraph centered on specific symbols:
  `(repo_map seeds: '("Agent-Console-View" "Scroller-View") budget: 2000)`
