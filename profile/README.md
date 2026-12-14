# Pmd Language

**Pmd (`.pd`) is a 128-bit binary programming language for AI agents.**

Instead of emitting thousands of lines of text that a compiler then has to
parse, infer, and optimize, an AI agent emits compact 16-byte binary
instructions that already carry the operation, the CPU schedule, and the
memory-safety evidence. Pmd verifies a program in a single linear pass and
compiles it to a small standalone native binary — without LLVM and without
an external linker.

## What is here

- [**pmd**](https://github.com/PMD-Lang/pmd) — the language, **Pmd 1.0.28**:
  single-pass verifier, native AOT compiler with full 116/116 opcode
  coverage on Linux x86_64 and AArch64, SIMD code generation, Pmd Web
  framework (TLS via system OpenSSL, WebSocket echo at `/ws`), SQLite
  stdlib (`cap db`), Windows PE / macOS Mach-O core-subset backends
  (59 opcodes), AWS Lambda runtime, package registry, MCP/LSP servers,
  and a frame debugger.

  Recent releases:

  - **1.0.28** — Cross-platform distribution: Windows/macOS release assets, Homebrew tap, Scoop bucket, prepared winget/Chocolatey/AUR/Snap/nixpkgs manifests.
  - **1.0.27** — AI agent extensions: portable skill,
    Claude Code plugin + self-hosted marketplace, Codex
    plugin/skill, Cursor rules, VS Code extension (.vsix
    with LSP client + MCP provider), Gemini CLI extension,
    Cline rules; MCP tool annotations, `pmd new` scaffolds
    `AGENTS.md` + `.mcp.json`. Binary format 1.2 and 116
    opcodes unchanged, MCP still 22 tools, 301 tests.
  - **1.0.26** — correctness fixes: repair capability
    policy reads declared caps from the assembled program
    (cap whitespace variants cannot bypass --deny), native
    frame stack sized from declared call depth (deep
    recursion with many locals no longer segfaults), MCP
    run keeps partial stdout, JSON -0 keeps its sign,
    arena seq_mod validation, suggest-only
    number-to-path/SQL conversions, packaged-asset audit.
    Binary format 1.2 and 116 opcodes unchanged, MCP still
    22 tools, 293 tests.
  - **1.0.25** — repair-loop hardening and static SQLite:
    repair auto-apply rules measured on an oracle-judged
    48-program broken-code corpus (54/54 with MCP parity;
    lane fixes apply when downstream lanes disambiguate,
    opcode typos with a clear edit-distance margin,
    function/label/global/arena name typos like value typos,
    bounds diagnostics as `PMD_BOUNDS`); SQLite linked
    statically (vendored public-domain amalgamation 3.55.0)
    so `cap db` works in musl builds, plus an AArch64 glibc
    asset; new example apps `kv_store` and `repair_lab`;
    version-consistency audit gate. FFI/TLS still need
    dlopen (glibc build). Binary format 1.2 and 116 opcodes
    unchanged, MCP still 22 tools, 285 tests.
  - **1.0.24** — application-hardening fixes and example
    applications: native x86_64 host-effect opcodes
    (`file_*`, `ffi_call_*`, `time_now_ms`, SQLite) inside
    functions no longer segfault at any call depth (segment
    stack alignment); `pmd run` streams printed lines as
    they execute, so stdout survives runtime errors and FFI
    `exit` and stays ordered against FFI `write`, matching
    native; ZoneMap detection no longer drops a prunable
    site when a derived-vector filter-reduce follows it.
    Complete applications in `examples/apps/` (REST+SQLite
    web app, CLI/JSON/FFI tools, data pipeline) with
    independent acceptance suites (62 checks; 60 cases /
    417 checks; 76 checks). No argv/env/stdin/exit-code/
    stderr opcode exists — config-file parameters and FFI
    workarounds documented honestly. Binary format 1.2 and
    116 opcodes unchanged, MCP still 22 tools, 279 tests.
  - **1.0.23** — formal soundness verification: a 21-opcode
    i64/bool core fragment carries a typing-derivation proof
    object (`pmd-formal-proof/1`) that an independent checker
    re-derives from the program without calling the prover or
    the general verifier; forged, edited, or resealed proofs
    are rejected. Theorem `core-soundness/1`: with an accepted
    proof, reference-semantics evaluation is never stuck — it
    completes or ends in a defined error (integer overflow,
    division by zero, call depth, call budget) within
    `(call_budget + 1) * frames` steps. Surfaces: `pmd formal`,
    the MCP `formal` tool, and certificate `formalEvidence`
    beside `boundsEvidence`. The other 95 opcodes, native AOT
    code generation, and host memory safety are explicitly not
    covered; the induction argument is a documented proof
    sketch, not a proof-assistant development. Full assessment
    (prove + check) of 100,000 frames about 92.7 ms, no
    run-time cost. Binary format 1.2 and 116 opcodes unchanged,
    MCP grows to 22 tools (`formal`), 273 tests.
  - **1.0.22** — columnar execution: host typed-column engine over
    JSON/SQLite rows and arena buffers (f64/i64/bool/dictionary
    strings, validity bitmaps, zone-map block skipping, batched
    filter+aggregate, bit-identical sums, `PMD_COLUMNAR=off` row
    fallback; conversion cost measured — one query on fresh
    1M-row data loses to the row scan, break-even after roughly
    5 repeated queries). Binary format 1.2 and 116 opcodes
    unchanged, MCP grows to 21 tools (`columnar`), 265 tests.
  - **1.0.21** — ZoneMap block skipping in the interpreter
    (per-block min/max metadata over arena/owned buffers,
    generation-keyed cache, bit-identical results,
    `PMD_ZONEMAP=off`, `pmd zonemap` evidence); glibc dynamic Linux
    build next to the musl static one (musl cannot dlopen, so
    interpreter SQLite/FFI/TLS need the glibc build or `.deb`);
    empty-main native-compiler panic fix. Binary format 1.2 and
    116 opcodes unchanged, MCP 20 tools, 258 tests.
  - **1.0.20** — linear-scan register allocation: native x86_64
    scalar values in r8..r11, frame slot as spill home,
    slot-store elision, `PMD_REGALLOC=off` fallback; AArch64
    frame-slot unchanged. Binary format 1.2 and 116 opcodes
    unchanged, MCP 20 tools, 251 tests.
  - **1.0.19** — expanded SIMD operator fusion: native x86_64 fused
    vector chains up to three binops with optional cmp/select_zero
    filter ending in reduce_sum or a vector result, bare
    filter-reduce, map-reduce, standalone AVX2 cmp/select/select_zero.
    Binary format 1.2 and 116 opcodes unchanged, MCP 20 tools,
    246 tests.
  - **1.0.18** — versioned memory ownership for owned `vec<f64>`
    buffers (`own` / `own_snapshot` / `own_mutate` generation tokens;
    the verifier rejects stale-token, alias-conflict, and double
    mutation, snapshots stay immutable, the runtime generation check
    always remains enabled; binary format 1.2 and 116 opcodes
    unchanged); MCP grows to 20 tools (`ownership`).
  - **1.0.17** — hardware schedule hints (optional `schedule`
    directive, `--schedule`, `PMD_SCHEDULE`; advice only,
    bit-identical results, binary format 1.2 unchanged) and automatic
    hardware tuning (`pmd autotune`; oracle-verified candidates,
    per-CPU cache); MCP grows to 19 tools.
  - **1.0.16** — differential testing engine (`pmd difftest`, 10,000
    seeded programs vs an independent oracle + 200 native executions
    verified), static bounds evidence in proof certificates (constant
    + interval analysis, recomputed by `verify-cert`), and opt-in
    per-instruction telemetry (`pmd telemetry`); MCP grows to
    18 tools.
  - **1.0.15** — technical-review release (PMD-001..013): repair no
    longer widens capabilities by default — explicit approval
    required, deny always wins, with an audit trail; the verifier
    rejects statically proven out-of-bounds array indices; type-aware
    repair; proof-certificate scope and tamper checks; SQLite loader
    diagnostics; differential/fuzz tests; honest limitations
    documented, no token-saving figure claimed.
  - **1.0.14** — Windows PE encoding and core-subset fixes, SQLite in
    the Windows interpreter, .well-known serving in pmd serve, and
    interpreter/native performance gains (interpreter fib
    475.8 → 195.7 ms, same-session).
  - **1.0.13** — reproducible proof pack and macOS/Windows CI fixes.

  Also recent: an AI-agent benchmark harness (50 deterministic
  tasks), a fair same-algorithm vector benchmark, a positioning
  document with explicit verifier guarantees and limits, and faster
  x86_64 native codegen with inline string/JSON host ops.

  Downloads: .deb and Linux tarballs (musl static and glibc dynamic) on
  [GitHub Releases](https://github.com/PMD-Lang/pmd/releases).
- [**pmd-website**](https://github.com/PMD-Lang/pmd-website) — the official
  website (Pmd 1.0.28), 14 pages in 12 languages.

## Highlights

- **116 opcodes**, fixed 16-byte instructions, single-pass static verifier
  for SSA order, bounds, type lanes, signatures, recursion limits, and
  capability grants. The native compiler covers all 116 opcodes on both
  x86_64 (AVX2 with SSE2 fallback) and AArch64 (NEON).
- **Pmd Web** — `pmd new --web` scaffolds a web project; `pmd serve` runs
  it with routing, static files, JSON API, `/health`, Prometheus
  `/metrics`, keep-alive, chunked transfer, and gzip.
- **Pmd Cloud** — AWS Lambda custom runtime (`pmd new --lambda`), Docker,
  and Graviton (ARM64) builds.
- **AI-native tooling** — `pmd mcp` exposes 22 tools to AI agents over
  the Model Context Protocol, including structured repair, capability
  audit, semantic diff/fingerprint, budget estimation, proof
  certificates (`pmd certify` / `verify-cert`) with static bounds
  evidence, deterministic replay (`pmd record` / `replay`),
  differential testing (`pmd difftest`), per-instruction
  telemetry (`pmd telemetry`), automatic hardware tuning
  (`pmd autotune`), and versioned-ownership evidence
  (`pmd ownership`), columnar execution
  (`pmd columnar`), and formal soundness verification
  (`pmd formal`); `pmd lsp`, `pmd fmt`, the frame
  debugger, and `pmd decompile` keep every program human-inspectable.
- **Benchmarked against 11 languages** — same workloads, best of 5
  including startup, vs Rust, Go, C, C++, Java, Zig, Node, Deno, Bun,
  and Python. In the recorded suite Pmd native is fastest at vector,
  startup, and array scan, and ties Zig on file write+read; it still
  trails the native group on fib, strings, JSON, and small arrays,
  though later same-session optimizations cut those times substantially (e.g.
  small arrays 7.34 → 1.75 ms, JSON 130.03 → 74.24 ms, best of 9
  including startup on a shared VM). Full tables and honest losses
  are in the pmd repository.
- **Documentation in 12 languages** — English, Tiếng Việt, 中文， 日本語，
  한국어, Русский, Deutsch, Français, Español, Português, Italiano,
  Nederlands.

## Links

- Website: <https://pmdlang.com>
- Documentation: <https://pmdlang.com/spec/> ·
  [ISA](https://pmdlang.com/isa/) · [CLI](https://pmdlang.com/cli/) ·
  [Install](https://pmdlang.com/install/) ·
  [Pmd Web](https://pmdlang.com/web/) ·
  [Pmd Cloud](https://pmdlang.com/cloud/)
- Email: <thuong@pmdlang.com>
- Location: Ho Chi Minh City, Vietnam

Pmd is open source under MIT OR Apache-2.0.
