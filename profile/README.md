# Pmd Language

**Pmd (`.pd`) is a 128-bit binary programming language for AI agents.**

Instead of emitting thousands of lines of text that a compiler then has to
parse, infer, and optimize, an AI agent emits compact 16-byte binary
instructions that already carry the operation, the CPU schedule, and the
memory-safety evidence. Pmd verifies a program in a single linear pass and
compiles it to a small standalone native binary — without LLVM and without
an external linker.

## What is here

- [**pmd**](https://github.com/PMD-Lang/pmd) — the language: verifier,
  four native AOT backends (Linux x86_64/AArch64, macOS AArch64, Windows
  x86_64), 11-module standard library, MCP server for AI agents, Pmd Web
  framework, AWS Lambda runtime, and cloud deploy templates.
- [**pmd-website**](https://github.com/PMD-Lang/pmd-website) — the official
  website, 14 pages in 12 languages.

## Highlights

- **105 opcodes**, fixed 16-byte instructions, single-pass `O(N)` verifier
  for ownership, bounds, capabilities, and termination policy.
- **Pmd Web** — `pmd new --web` scaffolds a web project; `pmd serve` runs
  it with routing, static files, JSON API, `/health`, and Prometheus
  `/metrics`.
- **Pmd Cloud** — AWS Lambda custom runtime, Docker, ECS Fargate / EC2 /
  App Runner / Terraform templates, Graviton (ARM64) builds.
- **AI-native tooling** — `pmd-mcp` exposes the toolchain to AI agents over
  the Model Context Protocol; `pmd decompile` and `pmd trace` keep every
  program human-inspectable.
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
