# A deep dive into the Blood programming language

By Flavio

Updated

Tagged: Tools

How the Blood programming language handles memory safety without lifetimes, typed effects, built-in verification, WebAssembly sizes, and pre-alpha limits.

On December 22, 2026 Kit Langton announced Blood, a new open-source systems programming language from Anomaly, the team behind OpenCode.

Within 2 days, the Blood GitHub repository passed 7,900 stars.

Blood is an early pre-alpha language and I haven’t shipped a production project with it yet, so take this as a technical look at how it is designed and why it caught so many people’s attention.

The short pitch on blood-lang.org is ambitious. Blood compiles to native binaries and WebAssembly, enforces memory safety at compile time without a garbage collector or lifetime annotations, builds typed effects into function signatures, and ships with property testing, model checking, and a native GPU UI library in the same repository.

Most new languages pick one of those ideas and spend 5 years getting a hello world to compile. Blood showed up on day one with a self-hosting compiler, a 3.6 million line repository, and working CLI tools like `bgrep`, `bfd`, `bjq`.

## What Blood is trying to solve

If we look at how people build software today, systems languages still force an awkward trade-off.

Rust gives you native speed and memory safety without garbage collection, but you pay for it with lifetime annotations, slower clean builds, and an ecosystem where every web service glues together dozens of third-party crates. If you want to learn that model properly, I wrote the Rust Handbook (PDF or EPUB) covering it end to end.

Go goes the other way. Builds are instant and the standard library covers a lot of ground, at the cost of a garbage collector and a much looser type system. (I covered how that feels in the Go Handbook.)

Blood is a bet on a third combination:

- Compile-time memory safety with no garbage collector and no `'a` lifetime syntax.
- Explicit side effects in function signatures so tests can swap out the file system, clock, or network without mocks or runtime containers.
- Fast incremental checks and selective test runs so the edit-test loop stays under a second even in a huge codebase.
- Built-in verification tools (refinement types, shrinking property tests, and finite model checking) that catch logic bugs automatically.

This combination also happens to fit how coding agents work. An agent can write fast, messy code in seconds, so the bottleneck shifts from typing syntax to verifying that the code actually obeys your rules.

Blood even ships an agent skill right inside `skills/blood/SKILL.md` along with an offline `blood guide` command built into the compiler binary.

## Memory safety without lifetime syntax

Blood’s memory model is like Rust’s one writer or many readers, except you never write lifetime parameters on functions or structs.

Every value has a single owner that frees it when it goes out of scope. There is no garbage collector, and no hidden reference counting on strings or vectors.

When we pass a value to a function, the call site tells us what happens to it:

- `f(x)` lends `x` as a read-only borrow.
- `f(mut x)` lends exclusive mutable access so `f` can modify `x`.
- `f(move x)` hands ownership over to `f`, and `x` is gone in the caller until you reassign it.

Instead of asking you to name lifetimes, the compiler tracks where every borrowed **view** comes from (its origins) and ends each loan at the last line where that view is used. If you hold a `view str` slice into a string or a `view` into a `Vec`, the compiler will refuse any write to the original container while that view is still live, and it will block you from returning a view of a local variable.

For resources that must be cleaned up explicitly, Blood adds **linear types**. A `linear` value, like a file descriptor (`std.os.Fd`) or a spawned `Task`, must be consumed exactly once. You can’t accidentally drop it on an error path.

Let’s see how this looks in practice. Paired with `defer` and `errdefer`, file cleanup is still very simple:

```
fn write_line(path: str, line: str) -> () needs { std.sys.Fs } fails { std.sys.IoError } {
    let fd: std.os.Fd = std.sys.Fs.open(path, std.sys.OpenHow.Truncate)?
    defer std.sys.Fs.close_quiet(move fd)
    std.sys.Fs.write_all(fd, line)?
}
```
Notice `move fd` inside `defer`. The compiler will check that `fd` is closed on every exit path, including if `write_all` fails and returns early using `?`.

Blood also keeps `unsafe` out of normal packages. Low-level memory operations require `std.Unsafe`, which is restricted to `std`, the compiler, and local packages that explicitly declare `ffi`. External dependencies you pull in cannot touch raw pointers or host access by default.

## Typed effects with `needs` and `provide`

This is the design choice in Blood I find most useful for everyday software.

In most languages, any function can silently read an environment variable, open a file, check the system clock, or make an HTTP call. We only discover those hidden dependencies when we try to write a unit test and end up monkey-patching globals or wrapping everything in interfaces.

In Blood, functions declare the services they depend on right in their signature with `needs { ... }`, and the error types they can raise with `fails { ... }`.

We wire the concrete implementation at the boundary (`main` or a `test` block) with `provide`, and the compiler resolves every service call at compile time.

Let’s see how a function that reads a config file can be tested without touching the disk:

```
fn page_size() -> u64 needs { std.sys.Fs } {
    let text = std.sys.Fs.read_text("page_size.txt") ?? ""
    std.num.parse_u64(text.trim()) ?? 25
}
test "read the page size from a file" {
    provide { std.sys.MemFs } {
        std.sys.write_text("page_size.txt", "50\n")?
        assert page_size() == 50
    }
}
```
`page_size` only asks for `std.sys.Fs`. Inside the test `provide { std.sys.MemFs }` swaps in an in-memory file system for that block, and `??` supplies a default when reading or parsing fails.

The same pattern applies to the clock (`std.sys.Clock.Fixed`), environment variables (`Env.Test`), standard I/O (`Stdio.Capture`), and even HTTP calls (`http.Call.Loopback`). You can test an entire HTTP endpoint and client round-trip without opening a single TCP socket.

## Built-in verification, shrinking, and refinement types

Most languages treat testing as an external library you bolt on later. Blood bakes three verification tools directly into the language and standard toolchain.

### Refinement types

A refinement type is a way to attach a plain condition to a type, so that invalid values can’t even exist in your core logic.

Here’s a `Month` type, restricted to numbers from 1 to 12:

```
type Month = u8 where self >= 1 && self <= 12
fn quarter(m: Month) -> str {
    match m {
        1 | 2 | 3 => "Q1"
        4 | 5 | 6 => "Q2"
        7 | 8 | 9 => "Q3"
        10 | 11 | 12 => "Q4"
    }
}
```
Since `m` is guaranteed to be between 1 and 12, the `match` does not need a fallback `_` arm.

Better yet, the compiler uses the unused byte values for niche optimization, so `Option<Month>` takes 1 byte in memory, instead of the 2 bytes that `Option<u8>` would take.

### Property-based testing with shrinking

Regular unit tests only check the examples we remembered to write. Blood’s `test` blocks can accept a seed and a `std.Tape` generator to test properties across many generated inputs.

Let’s look at this subtle rounding bug in a pagination helper:

```
fn page_count(rows: u64) -> u64 { rows / 25 }
test "all rows fit on the pages" (seed: u64, mut random: std.Tape) {
    let rows = random.pick(1000)
    assert page_count(rows) * 25 >= rows
}
```
With seed 0, `blood test` finds a failure at 535 rows, automatically shrinks it down to the smallest failing input (1 row), and prints a `--replay` token so you can re-run that exact failure deterministically.

### Deterministic concurrency and model checking

Concurrency bugs are notoriously hard to reproduce, because thread scheduling is different every time.

Blood pairs structured concurrency (`scope`, `fork`, `all`, `race`, `with_timeout`) with a deterministic task runner (`std.tasks.Tasks.Deterministic`) that runs on fibers inside the test VM:

```
test "the faster replica responds first" {
    provide { std.tasks.Tasks.Deterministic } {
        let source = race {
            { std.tasks.sleep(std.time.millis(40))?; "primary" },
            { std.tasks.sleep(std.time.millis(10))?; "replica" },
        }
        assert source == "replica"
    }
}
```
`race` takes the first result, cancels the slower branch, and waits for it to stop cleanly before returning. No flaky sleeps, no leaked background tasks.

For state machines and protocols, the included `pkg/verify` package goes one step further and runs exhaustive model checking across every reachable state of a finite model (e.g. verifying that an airlock can never open both doors at once).

If you want to build stronger testing habits in any language, the Testing, Debugging & CI/CD Handbook covers the fundamentals.

## Incremental speed, WebAssembly, and batteries included

A strict compiler is painful if every edit makes you wait 10 seconds.

Blood keeps project artifacts outside the repository in a versioned workspace cache under `<cache>/v1/ws/<key>/f<format>/` (configurable via `--slot`, `BLOOD_CACHE_DIR`, and `BLOOD_CACHE_MAX_GB`, while locked packages live under `<cache>/v1/pkgs/`) and tracks fine-grained dependencies between functions and tests.

The project README says that checking a one-line change to a compiler function in Blood’s own 3.6M lines of code takes \~0.2s with `blood check`, and `blood test` skips tests whose results cannot have changed.

On the output side, Blood targets native binaries and freestanding WebAssembly (`wasm32-unknown-unknown`).

The repository includes a reproducible benchmark comparing 6 real workloads (CSV parsing, CSV counting, multi-pattern regex, NDJSON decoding, BLAKE3, and SHA-256) compiled with Blood 0.0.18 and Rust 1.100.1 with SIMD enabled and zero host imports.

Here are the binary sizes in bytes (lower is better):

| Build mode | Blood raw ↓ | Rust raw ↓ | Blood gzip ↓ | Rust gzip ↓ | 
|---|---|---|---|---|
| Speed ( `opt-level=3`) | 228,558 | 255,238 | 70,195 | 95,585 | 
| Size ( `--opt z` / `opt-level="z"`) | 154,361 | 200,803 | 56,040 | 74,777 | 
| Size + `wasm-opt -Oz` | 140,377 | 175,300 | 52,093 | 71,464 | 

Key: green marks the smaller binary in each pair. Red with a dotted underline marks the larger binary.

After gzip compression, Blood’s WebAssembly module is 25% - 27% smaller than Rust’s stock standard library build, across every build mode.

I like that the authors are upfront about the caveats too: the benchmark does not include speed numbers until they are re-measured, and Rust’s numbers use its stock standard library rather than a custom size-tuned rebuild.

The other surprise is how much ships in the main repository. Instead of leaving you to find compatible libraries, Blood ships:

- **Native and terminal UI**: `pkg/ui` (GPU-accelerated native windows), `pkg/tui`, and `pkg/ui/web` for browser apps.
- **Databases**: `sql`, `bsqlite` (a SQLite implementation written in Blood), `pg`, `redis`, and `kv`.
- **Networking and APIs**: `http`, `grpc`, `jsonrpc`, `otel`, and `@derive(http.Api)`, which generates both the server router and typed client from a single service definition.
- **Data and text**: JSON, TOML, YAML, CSV, Protobuf, Markdown, regex, diff, and compression (`gzip`, `zstd`, `lz4`, `zip`, `tar`).

One `@derive` example from the README shows how tight that ergonomics loop is:

```
@derive(std.Json, Eq, Show)
struct User { id: i64, name: str }
@derive(http.Api)
service Users {
    @http.get(path: "/users/{id}")
    fn get(id: i64) -> User
}
layer UsersLive: Users {
    fn get(id: i64) -> User { User { id, name: "Ada" } }
}
test "get a user" {
    provide { UsersLive, Users.App, http.Call.Loopback } {
        assert Users.Client { base: "http://local" }.get(42)?.name == "Ada"
    }
}
```
One service block defines the route, and generates both the server wiring and the typed client, and we can test it in memory without opening a socket.

## What is rough or unfinished right now

Blood’s own security policy and traps guide are very honest about what you should not trust yet.

- **No stability before 1.0**: the language is early pre-alpha and syntax or APIs will break regularly (the CLI includes `blood rewrite --to <version>` to automate parts of an upgrade).
- **Ownership checker gaps**: the checker still accepts some unsafe programs today, so treat memory safety as a work in progress rather than a finished guarantee.
- **Unaudited crypto and TLS**: `std.crypto`, BLAKE3, and `pkg/tls` have not had an independent security audit. The maintainers explicitly tell you to terminate TLS in front of Blood with Caddy, nginx, HAProxy, or Cloudflare instead.
- **Missing conveniences**: there are no `import` statements yet (anything outside `@prelude` uses full paths like `std.sys.Fs`), closures are second-class and cannot declare their own failures, and Windows support is experimental throughout `0.x`.
- **Closed to outside PRs**: bug reports and ideas are welcome in GitHub issues, yet the team is not accepting external pull requests right now.

## How I would use Blood

Because Blood is pre-alpha, I would not put it anywhere near a production web backend, customer data, or anything that handles authentication and TLS. For production systems work today, Rust and Go are still the right picks.

Where I would try Blood right now is on small, self-contained side projects where I want to test the workflow firsthand:

1. **A single-purpose CLI tool**: something like a log analyzer, CSV cleaner, or Markdown linter that reads stdin or local files and writes stdout. Installing takes two commands (`install.sh` plus `blood new`), and testing file handling with `provide { std.sys.MemFs }` is much nicer than juggling temporary directories.
2. **A freestanding WebAssembly module**: a pure data-processing kernel (parsing, hashing, or validation) that runs inside a browser or Cloudflare Worker where every kilobyte of gzipped `.wasm` counts.
3. **Agent-driven experiments**: pairing Blood with a coding agent using its bundled `skills/blood/SKILL.md` file. Having sub-second `blood check`, explicit `needs` boundaries, and shrinking property tests built into the toolchain is a great way to see whether stricter languages actually make agent-written code more reliable in practice.

Even if I never ship a line of Blood in production, you can learn a lot by spending an afternoon reading its guides and trying `blood new hello`.

Every few years a language takes ideas that used to live in academic papers (typed effects, refinement types, built-in model checking) and puts them into one fast, practical toolchain.

Blood is the most interesting attempt at that I’ve seen in a while.
