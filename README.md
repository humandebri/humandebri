# Hello! 👋

I'm **hude** ([@humandebri](https://github.com/humandebri)) — a backend / full-stack & AI engineer based in Japan.

I build **AI agent infrastructure (MCP / memory / RAG), full-stack web apps, systems/storage runtimes, and Git-native CAD** — primarily in **Rust, TypeScript, and Python**.

## Tech Stack

- **Core**: Rust, TypeScript, Python
- **AI / Agent Infra**: Remote MCP Servers, Agent Memory & Knowledge Stores, RAG, Quantized LLM & Embedding Inference (Rust/Wasm, Python), Formal Verification (Z3, cvc5, Quint, Verus, Kani, Lean 4)
- **Web / Backend / Cloud**: React, Next.js, TanStack Start, Hono, Supabase (PostgreSQL), SQLite, Cloudflare Workers / D1 / R2, AWS (EC2), GitHub Actions
- **Other**: Swift (iOS / macOS), MapLibre

## AI & Agent Engineering

- 📚 [Kinic Wiki](https://github.com/ICME-Lab/kinic-wiki) — Persistent four-store agent memory & knowledge platform (`memory` / `knowledge` / `skill` / `session`) with remote MCP servers, `etag`-guarded VFS writes, evaluation suite, Web UI, CLI, Chrome extension, and iOS app ([live](https://wiki.kinic.xyz)).
- ✅ [formal-verify](https://github.com/humandebri/formal-verify) — Counterexample-driven formal verification orchestrator for coding agents (Z3/cvc5, Quint, Verus, Kani, Lean 4).
- 🧠 [ic-imajev](https://github.com/humandebri/ic-imajev) — INT8 quantized 4B decision inference runtime in Rust/Wasm with Python client & React Web Worker playground.
- 🔎 [ic-embeddings](https://github.com/humandebri/ic-embeddings) — Serverless multilingual text embedding inference (384-dim vectors) in Rust/Wasm.

## CAD & Domain Tooling

- 📐 [CAD](https://github.com/humandebri/CAD) — Git-native CAD source tooling for Jw_cad-style 2D architectural drafting in Rust (AI-editable NDJSON/TOML source, transactional editor, Git review, styled PDF/SVG output).

## Full-Stack Web & Data

- 🚌 [route-bus](https://github.com/humandebri/route-bus) — Nationwide sightseeing bus route map app built with TanStack Start, React, TypeScript, MapLibre, Cloudflare Workers / D1 / R2, and Python data pipelines ([live demo](https://route-bus.dreamvault.workers.dev)).

## Systems & Storage Infrastructure

- 🗄️ [ic-sqlite-vfs](https://github.com/humandebri/ic-sqlite-vfs) — Custom SQLite VFS (`sqlite3_vfs`) written in Rust for persistent Wasm virtual memory (published on crates.io).
- 🧩 [ic-cell](https://github.com/humandebri/ic-cell) — Self-hosted Durable Objects runtime combining `celld` and a custom Rust SQLite VFS.
- 🔥 [ic-hono](https://github.com/humandebri/ic-hono) — Worker-compatible Hono runtime in Rust/Wasm.
