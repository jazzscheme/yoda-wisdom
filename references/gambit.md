# Gambit Runtime Reference

Gambit Scheme v4.8.9 baseline primitives, runtime mechanisms, and foreign interfaces.

## Primitives & Foundation
- Official Gambit Manual: https://gambitscheme.org/4.8.9/manual
- JazzScheme runs on Gambit v4.8.9 and inherits all core Scheme and Gambit primitives natively.

## Concurrency & Threads
- Cooperative green threading system.
- `make-thread`, `thread-start!`, `thread-yield!`, `thread-sleep!`.
- Mutexes and condition variables: `make-mutex`, `mutex-lock!`, `mutex-unlock!`, `make-condition-variable`.

## Ports & I/O
- Character and binary ports: `open-tcp-client`, `open-tcp-server`.
- Line & block I/O: `read-line`, `read-substring`, `write-substring`, `force-output`.
- Subprocesses: `open-process` with arguments and environment redirection.

## Tables & Data Structures
- Hash tables: `make-table`, `table-ref`, `table-set!`, `table->list`.
- Exact test predicates: `test: eq?`, `test: equal?`.

## C Foreign Function Interface (FFI)
- `c-lambda` for calling C functions directly with specified argument and return types.
- `c-define` for exposing Scheme procedures to C callers.
- Embedded C code snippets with `##inline-host-code` / `##c-code`.
