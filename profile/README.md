# Pmd Language

**Pmd (`.pd`) is a 128-bit binary programming language for AI agents.**

Instead of emitting thousands of lines of text that a compiler then has to
parse, infer, and optimize, an AI agent emits compact 16-byte binary
instructions that already carry the operation, the CPU schedule, and the
memory-safety evidence. Pmd verifies a program in a single linear pass and
compiles it to a small standalone native binary — without LLVM and without
an external linker.

## What is here

- [**pmd**](https://github.com/PMD-Lang/pmd) — the language, **Pmd 1.0.10**:
  single-pass verifier, native AOT compiler with full 116/116 opcode
  coverage on Linux x86_64 and AArch64, SIMD code generation, Pmd Web
  framework (TLS via system OpenSSL, WebSocket echo at `/ws`), SQLite stdlib (`cap db`), Windows PE / macOS Mach-O core-subset backends (59 opcodes), AWS Lambda runtime, package registry, MCP/LSP servers, and
  a frame debugger. Downloads: .deb and Linux tarballs on
  [GitHub Releases](https://github.com/PMD-Lang/pmd/releases).
- [**pmd-website**](https://github.com/PMD-Lang/pmd-website) — the official
  website, 14 pages in 12 languages.

## Highlights

- **116 opcodes**, fixed 16-byte instructions, single-pass static verifier
  for SSA order, bounds, type lanes, signatures, recursion limits, and
  capability grants. The native compiler covers all 116 opcodes on both
  x86_64 (SSE2) and AArch64 (NEON).
- **Pmd Web** — `pmd new --web` scaffolds a web project; `pmd serve` runs
  it with routing, static files, JSON API, `/health`, Prometheus
  `/metrics`, keep-alive, chunked transfer, and gzip.
- **Pmd Cloud** — AWS Lambda custom runtime (`pmd new --lambda`), Docker,
  and Graviton (ARM64) builds.
- **AI-native tooling** — `pmd mcp` exposes 16 tools to AI agents over
  the Model Context Protocol, including structured repair, capability
  audit, semantic diff/fingerprint, budget estimation, proof
  certificates (`pmd certify` / `verify-cert`), and deterministic
  replay (`pmd record` / `replay`); `pmd lsp`, `pmd fmt`, the frame
  debugger, and `pmd decompile` keep every program human-inspectable.
- **Benchmarked against 11 languages** — same workloads, best of 5
  including startup, vs Rust, Go, C, C++, Java, Zig, Node, Deno, Bun,
  and Python. Pmd native has the fastest startup (0.2 ms), array scan,
  and file write+read in the suite; full tables and honest losses are
  in the pmd repository.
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
