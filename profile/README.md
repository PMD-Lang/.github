# Pmd Language

**Pmd (`.pd`) is a 128-bit binary programming language for AI agents.**

Instead of emitting thousands of lines of text that a compiler then has to
parse, infer, and optimize, an AI agent emits compact 16-byte binary
instructions that already carry the operation, the CPU schedule, and the
memory-safety evidence. Pmd verifies a program in a single linear pass and
compiles it to a small standalone native binary — without LLVM and without
an external linker.

## What is here

- [**pmd**](https://github.com/PMD-Lang/pmd) — the language, **Pmd 1.0.1**:
  single-pass verifier, native AOT compiler with full 112/112 opcode
  coverage on Linux x86_64 and AArch64, SIMD code generation, Pmd Web
  framework, AWS Lambda runtime, package registry, MCP/LSP servers, and
  a frame debugger. Downloads: .deb and Linux tarballs on
  [GitHub Releases](https://github.com/PMD-Lang/pmd/releases).
- [**pmd-website**](https://github.com/PMD-Lang/pmd-website) — the official
  website, 14 pages in 12 languages.

## Highlights

- **112 opcodes**, fixed 16-byte instructions, single-pass static verifier
  for SSA order, bounds, type lanes, signatures, recursion limits, and
  capability grants. The native compiler covers all 112 opcodes on both
  x86_64 (SSE2) and AArch64 (NEON).
- **Pmd Web** — `pmd new --web` scaffolds a web project; `pmd serve` runs
  it with routing, static files, JSON API, `/health`, Prometheus
  `/metrics`, keep-alive, chunked transfer, and gzip.
- **Pmd Cloud** — AWS Lambda custom runtime (`pmd new --lambda`), Docker,
  and Graviton (ARM64) builds.
- **AI-native tooling** — `pmd mcp` exposes the toolchain to AI agents over
  the Model Context Protocol; `pmd lsp`, `pmd fmt`, the frame debugger,
  and `pmd decompile` keep every program human-inspectable.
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
