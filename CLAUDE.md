# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project overview

`caspian` is a swiss-army knife for OIDC & OAuth2: visualize, run, and troubleshoot auth flows across CLI, TUI, desktop, mobile, and web. It is in early development — the design document is `ARCHITECTURE.md`, and it should be consulted before making structural decisisons. Follow the build order in §5.

The key design constraint: **this tool exposes protocol steps rather than hiding them.** Existing OAuth crates like `oauth2`/`openidconnect` abstract away the steps; caspian deliberately does not use them as an engine for this reason.

## Planned workspace layout

Cargo workspace + pnpm workspace at the repo root.

**Rust crates** (`crates/`):
- `caspian-core` — the shared brain; no_std-ish, wasm-safe. Contains flow state machines, the trace model, discovery, JWT, PKCE, HTTP/redirect traits, provider presets, linter, and error codes.
- `caspian-runtime-native` — reqwest `HttpClient`, loopback redirect server, keyring storage
- `caspian-runtime-wasm` — fetch-based `HttpClient`, wasm-bindgen exports
- `caspian-cli` — clap CLI (binary: `caspian`)
- `caspian-tui` — ratatui TUI (feature-gated; `caspian tui`)
- `caspian-mcp` — MCP server over stdio (`caspian mcp`)

**Frontend** (`apps/`, `packages/`):
- `apps/desktop/` — Tauri 2 shell (also builds iOS/Android) + Svelte frontend
- `apps/web/` — SvelteKit + caspian-runtime-wasm
- `packages/ui/` — shared Svelte 5 components (Tailwind + Skeleton v3)
- `packages/trace-view/` — pure `(trace, options) → SVG string` renderer; keep it UI-framework-agnostic
- `packages/ts-types/` — TypeScript types generated from Rust via ts-rs/specta

## Expected build commands

Once scaffolded, commands will follow these patterns:

```bash
# Rust
cargo build                        # build all crates
cargo test                         # run all tests
cargo test -p caspian-core         # test a single crate
cargo clippy -- -D warnings        # lint
cargo run -p caspian-cli -- <args> # run the CLI

# Frontend (pnpm workspace)
pnpm install
pnpm -F @caspian/ui build
pnpm -F @caspian/web dev

# Desktop
cd apps/desktop && pnpm tauri dev
```

## Architecture: the Flow Trace

Everything renders the same `FlowEvent` data structure — a stream of NDJSON events emitted by the core engine as it executes a flow. CLI output, TUI panes, the desktop sequence diagram, and MCP responses are all projections of this trace. The `FlowEvent` JSON schema (generated via `schemars`) is the cross-boundary contract; it must never drift from the Rust types.

## Architecture: two platform-isolation traits

All platform differences are isolated behind two traits in `caspian-core`:

- **`HttpClient`** — native = reqwest; wasm = fetch(); Tauri = reqwest in Rust host (dodges CORS)
- **`RedirectCapture`** — how the auth callback returns: loopback server (CLI/TUI/desktop), deep link (mobile), same-origin `/callback` + postMessage (web), or manual paste

The web frontend is the only surface subject to CORS. When CORS failures occur, the engine detects and reports them explicitly as browser limitations, not protocol errors.

## Architecture: clio-auth engine

`clio-auth` (redirect-based flow engine) will be refactored into a sans-io state machine (`clio-auth-core`) that yields `FlowState` variants before consuming them. The key state is `ExchangeRequestReady { request: HttpRequest }` — request in hand *before* it's sent — which enables both trace observation and Step Mode (pause/edit/replay) with one design. `caspian-core/flows/auth_code.rs` consumes this rather than reimplementing.

## Key design decisions

- **Secrets**: native platforms use OS keychain via `keyring` crate; never plaintext. Traces redact secrets by default (`[REDACTED]` + hash suffix).
- **Output modes**: `--output human` (TTY default), `--output json` (final document), `--output ndjson` (streaming, for agents and pipes). `--no-input` guarantees no interactive prompts.
- **Error codes**: stable `CASPIAN-Exxx` codes in every error, documented in `docs/errors.md`.
- **MCP tools** map 1:1 to CLI commands; inputs/outputs use the same JSON schemas as `--output json`.
- **UI actor colors**: client = blue, AS = purple, user = green, RS = orange — consistent across CLI terminal colors, TUI, and GUI.
- **Svelte 5 + Skeleton v3** for all frontend; `packages/trace-view` stays a pure function to keep embeddability open.

## Build order (per ARCHITECTURE.md §5)

0. Refactor `clio-auth` → sans-io `clio-auth-core`
1. `caspian-core`: trace model + auth-code+PKCE + device flows + discovery + JWT
2. `caspian-cli`: validates the trace model before any UI work
3. `packages/trace-view` + Tauri desktop
4. Web (wasm runtime) — CORS handling gets hardened here
5. MCP + skill, then mobile, then TUI
