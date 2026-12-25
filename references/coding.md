# Coding Conventions

## 1. Vertical Spacing
- **Top-Level Forms:**
  - Usually **2 blank lines** between top-level forms.
  - **1 blank line** between forms when they logically belong together.
  - **0 blank lines** when forms align beautifully horizontally (e.g., a tight series of `(property ...)` or closely related declarations/parameters).
- **Section Comments:**
  - **2 blank lines** after section comment headers (`;;;\n;;;; Section\n;;;\n\n\n(form ...)`).

## 2. File and Module Structure
- Historical JazzScheme had 3 structural levels:
  1. **`block`**: Minimal wrapper enabling a name for Jedi to parse.
  2. **`unit`**: Basic top-level parsing (definitions, macros, syntax).
  3. **`module`**: Full module system with complete export/import semantics.
- ZenScheme bootstraps similarly: basic parsing lives in `seed/unit.scm` before full modules are implemented.
