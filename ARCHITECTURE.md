# `caspian` — Design Document
*A swiss army knife for OIDC & OAuth2: visualize, run, and troubleshoot auth flows on CLI, desktop, mobile, and web.*

> `caspian` is a working name (OIDC + eXplorer). Rename at will — the design doesn't care.

---

## 1. Core design principle: the Flow Trace

Everything in this tool — CLI output, TUI panes, desktop diagrams, web visualizations, MCP responses — renders the **same underlying data structure**: a stream of structured **flow trace events** emitted by the core engine as it executes a flow.

```jsonc
// One event in a trace stream (NDJSON on the wire / CLI)
{
  "seq": 4,
  "ts": "2026-07-06T17:42:03.114Z",
  "flow_id": "f_9x2k",
  "step": "token_exchange",
  "phase": "request",                  // request | response | note | error | user_action
  "actor": "client",                   // client | authorization_server | resource_server | user_agent | user
  "detail": {
    "method": "POST",
    "url": "https://oauth2.googleapis.com/token",
    "headers": { "content-type": "application/x-www-form-urlencoded" },
    "body_form": { "grant_type": "authorization_code", "code": "…", "code_verifier": "[REDACTED]" }
  },
  "annotations": [
    { "kind": "spec", "ref": "RFC 6749 §4.1.3", "text": "Access Token Request" },
    { "kind": "hint", "text": "code_verifier proves possession of the PKCE challenge sent in step 1" }
  ]
}
```

Why this matters:

* **One engine, many skins.** The GUI sequence diagram, the CLI's pretty output, the TUI, and the agent-facing JSON are all projections of the trace. No per-platform protocol logic.
* **Troubleshooting is replay.** Traces are serializable. Save a failing flow, share it, re-open it in the desktop app, diff it against a working one.
* **Teachable.** Annotations carry spec references and plain-English hints, so the same trace powers both "debug my prod issue" and "explain PKCE to me."

---

## 2. Architecture & project structure

### 2.1 Monorepo layout (Cargo workspace + pnpm workspace)

```
caspian/
├── Cargo.toml                      # workspace root
├── crates/
│   ├── caspian-core/                  # ★ the shared brain (no_std-ish, wasm-safe)
│   │   ├── src/
│   │   │   ├── flows/              # each flow = a resumable state machine
│   │   │   │   ├── auth_code.rs    #   (auth code ± PKCE)
│   │   │   │   ├── device.rs
│   │   │   │   ├── client_creds.rs
│   │   │   │   ├── ropc.rs         #   legacy, behind a "here be dragons" flag
│   │   │   │   ├── implicit.rs     #   deprecated; kept for education/diagnosis
│   │   │   │   ├── refresh.rs
│   │   │   │   └── token_exchange.rs  # RFC 8693
│   │   │   ├── trace.rs            # FlowEvent, TraceSink trait
│   │   │   ├── discovery.rs        # .well-known/openid-configuration
│   │   │   ├── jwt.rs              # decode, validate, JWKS resolution & caching
│   │   │   ├── pkce.rs             # verifier/challenge, S256 + plain
│   │   │   ├── http.rs             # HttpClient trait — see §2.2
│   │   │   ├── redirect.rs         # RedirectCapture trait — see §2.2
│   │   │   ├── presets/            # google.rs, microsoft.rs, auth0.rs, okta.rs,
│   │   │   │   └── …               # keycloak.rs, github.rs … (data-driven TOML + quirks code)
│   │   │   ├── lint.rs             # flow linter: warns on insecure/deprecated config
│   │   │   └── error.rs            # machine-readable error codes (CASPIAN-Exxx)
│   │   └── Cargo.toml              # features: native, wasm
│   ├── caspian-runtime-native/        # reqwest HttpClient, loopback server, keyring storage
│   ├── caspian-runtime-wasm/          # fetch-based HttpClient, wasm-bindgen exports
│   ├── caspian-cli/                   # clap CLI (binary: `caspian`)
│   ├── caspian-tui/                   # ratatui TUI (invoked as `caspian tui`, feature-gated)
│   └── caspian-mcp/                   # MCP server over stdio (invoked as `caspian mcp`)
├── apps/
│   ├── desktop/                    # Tauri 2 shell → also builds iOS/Android
│   │   ├── src-tauri/              # thin Rust layer: commands → caspian-core
│   │   └── src/                    # Svelte app (imports packages/ui)
│   └── web/                        # SvelteKit + caspian-runtime-wasm
├── packages/
│   ├── ui/                         # shared Svelte 5 components (Tailwind + Skeleton)
│   ├── trace-view/                 # the sequence-diagram renderer (pure, trace-in/SVG-out)
│   └── ts-types/                   # TS types generated from Rust via ts-rs/specta
├── skills/
│   └── caspian/SKILL.md               # pre-built Claude skill wrapping the CLI/MCP
└── docs/
```

### 2.2 The two traits that make multi-platform work

Almost every platform difference is isolated behind two traits in `caspian-core`:

```rust
/// Platform-agnostic HTTP. Native = reqwest; wasm = fetch();
/// Tauri = reqwest in the Rust host (dodges CORS entirely).
#[async_trait]
pub trait HttpClient: Send + Sync {
    async fn execute(&self, req: HttpRequest) -> Result<HttpResponse, HttpError>;
}

/// How the authorization response (code/tokens) gets back to us.
#[async_trait]
pub trait RedirectCapture {
    /// Returns the redirect_uri to register/use, then awaits the callback.
    fn redirect_uri(&self) -> Url;
    async fn capture(&self) -> Result<AuthorizationResponse, CaptureError>;
}
```

`RedirectCapture` implementations per platform:

| Platform | Implementation | Notes |
|---|---|---|
| CLI / TUI | Loopback HTTP server on `127.0.0.1:{port}` | RFC 8252 native-app best practice; opens system browser |
| Desktop (Tauri) | Loopback server **or** deep link (`caspian://callback`) | Loopback is the default; deep link for testing mobile-style config |
| Mobile (Tauri 2) | App links / custom scheme via tauri-plugin-deep-link | iOS Universal Links / Android App Links |
| Web | Same-origin `/callback` route + `postMessage` from popup | The app's own deployed redirect URI |
| Manual (anywhere) | "Paste the redirect URL here" | Escape hatch when nothing else works — great for troubleshooting |

### 2.3 Platform capability matrix

The engine exposes this matrix programmatically (`caspian flows --json`), and every frontend uses it to gray-out / warn rather than fail mysteriously.

| Flow | CLI | TUI | Desktop | Mobile | Web | Caveats |
|---|---|---|---|---|---|---|
| Auth Code + PKCE | ✅ | ✅ | ✅ | ✅ | ✅ | The happy path everywhere |
| Auth Code (secret) | ✅ | ✅ | ✅ | ⚠️ | ⚠️ | Web/mobile: engine lints "confidential client secret in a public client" |
| Device Authorization | ✅ | ✅ | ✅ | ✅ | ✅ | Shines on CLI/TUI; no redirect needed |
| Client Credentials | ✅ | ✅ | ✅ | ⚠️ | ❌* | *Web: browser can't keep a secret; allowed only with a loud warning for lab use |
| Refresh Token | ✅ | ✅ | ✅ | ✅ | ✅ | |
| ROPC (password) | ✅ | ✅ | ✅ | ✅ | ⚠️ | Deprecated; behind `--i-know-this-is-legacy` / an "unsafe flows" toggle |
| Implicit | ✅ | ✅ | ✅ | ✅ | ✅ | Deprecated; kept for education & diagnosing old apps |
| Token Exchange (8693) | ✅ | ✅ | ✅ | ✅ | ⚠️ | |
| Introspection / Revocation | ✅ | ✅ | ✅ | ✅ | ⚠️ | Web hits CORS on many ASes — engine detects & explains |

A hard-won troubleshooting truth baked into the design: **the web app is the only frontend subject to CORS**, because Tauri and the CLI make requests from Rust. The web frontend detects CORS failures and says so explicitly ("this is a browser limitation, not a protocol error — try the desktop app or CLI"), which is itself a diagnostic feature.

### 2.4 Secrets & storage

* Native (CLI/TUI/desktop/mobile): profiles in `~/.config/caspian/`, secrets in the OS keychain via the `keyring` crate. Never plaintext on disk by default.
* Web: session-only by default; opt-in `localStorage` for non-secret config only.
* Traces **redact secrets by default** (`[REDACTED]` with a hash suffix so you can still diff). `--no-redact` exists for lab environments and demands confirmation.

### 2.5 Svelte vs Lit — a recommendation

Go **Svelte 5**. You mentioned Skeleton, and Skeleton v3 is Svelte-first; fighting that pairing buys you nothing. The one place Lit would earn its keep is if you want the flow-diagram widget embeddable in arbitrary third-party pages (docs sites, blog posts). Hedge cheaply: keep `packages/trace-view` a pure function `(trace, options) → SVG string` with a thin Svelte wrapper. If embeddability ever matters, wrap the same core in a Lit element in an afternoon.

---

## 3. CLI design

### 3.1 Shape

```
caspian <noun> <verb> [args]        # resource-style for tools
caspian flow <flow-name> [args]     # the star of the show
```

```text
USAGE: caspian [GLOBAL FLAGS] <COMMAND>

COMMANDS
  flow          Run an auth flow (auth-code, device, client-credentials, refresh, ropc, implicit, exchange)
  discover      Fetch & pretty-print .well-known/openid-configuration
  token         decode | validate | introspect | refresh | revoke | compare
  jwks          fetch | resolve <kid> | check <jwt>
  preset        list | show <name>            # google, microsoft, auth0, okta, keycloak, github…
  profile       save | list | use | rm        # named configs; secrets → OS keychain
  trace         show | diff | export <file>   # work with saved flow traces
  lint          Analyze a config/trace for security & spec issues
  tui           Launch the full-screen TUI
  mcp           Run as an MCP server (stdio)
  flows         List flows + platform capability matrix

GLOBAL FLAGS
  -o, --output <human|json|ndjson>   Output mode (default: human on TTY, ndjson when piped)
      --no-input                     Never prompt; fail with a machine-readable error instead
      --profile <name>               Load a saved profile
      --trace-file <path>            Also write the full trace to a file
      --redact / --no-redact         Secret redaction in output (default: redact)
      --timeout <secs>               Overall flow deadline (default: 300)
  -q / -v / -vv                      Quietness / verbosity
```

### 3.2 Human experience

```console
$ caspian flow auth-code --preset google --client-id $CID --scopes "openid email" --pkce
● Discovery      https://accounts.google.com/.well-known/openid-configuration … ok (142 ms)
● PKCE           S256 challenge generated
● Authorize      opening browser → accounts.google.com/o/oauth2/v2/auth
                 listening on http://127.0.0.1:53127/callback …
✔ Callback       code received (state verified)
● Token          POST oauth2.googleapis.com/token … 200 (203 ms)
✔ ID Token       verified  iss ✓  aud ✓  exp ✓ (59m)  sig ✓ (kid=a1b2, RS256)

  access_token   ya29.a0Af… (expires in 3599s)   [copied hint: caspian token decode --last]
  id_token       eyJhbGci… → sub=1098…, email=mac@example.com

Trace saved: ~/.local/share/caspian/traces/2026-07-06T1742-google-authcode.json
```

Interactive niceties: missing required params prompt with sensible defaults; `caspian flow` with no args opens a picker; errors always end with a "likely causes + next command to try" block:

```
✘ Token exchange failed: invalid_grant (CASPIAN-E203)
  Likely causes:
    • authorization code already used (they're single-use)
    • redirect_uri mismatch between /authorize and /token requests
  Try: caspian trace show --last --step token_exchange
```

### 3.3 Agent experience

Design contract: **anything a human can do interactively is achievable non-interactively**, and every outcome is parseable.

* `--output ndjson` streams trace events as they happen (agents can react mid-flow, e.g. to a `user_action` event carrying the device-code verification URL).
* `--output json` emits one final document: `{ ok, error?, tokens?, trace[] }`.
* `--no-input` guarantees no hangs; missing params → exit 64 with `{"error":{"code":"CASPIAN-E010","missing":["client_id"]}}`.
* Stable **exit codes**: `0` success, `2` flow denied by AS, `3` validation failure, `4` network, `64` usage, `70` internal.
* Stable **error codes** (`CASPIAN-Exxx`) documented in `docs/errors.md` — agents can branch on them.
* Secrets accepted via env (`CASPIAN_CLIENT_SECRET`), `--client-secret-file`, or stdin — never required on argv.
* `caspian flow device` is the agent MVP: no browser choreography, the agent just relays `verification_uri_complete` to the user and polls (or lets `caspian` poll).

```console
$ caspian flow device --preset microsoft --client-id $CID --output ndjson --no-input
{"seq":1,"step":"discovery","phase":"response","detail":{"status":200,…}}
{"seq":2,"step":"device_authorization","phase":"user_action","detail":{"verification_uri_complete":"https://microsoft.com/devicelogin?…","user_code":"BXR7-KQ2M","expires_in":900}}
{"seq":3,"step":"token_poll","phase":"note","detail":{"status":"authorization_pending","interval":5}}
…
{"seq":9,"step":"complete","phase":"response","detail":{"ok":true,"token_type":"Bearer","expires_in":3599}}
```

### 3.4 MCP server & skill

`caspian mcp` exposes tools mapping 1:1 to CLI commands: `run_flow`, `discover`, `decode_token`, `validate_token`, `lint_config`, `diff_traces`, `list_presets`. Inputs/outputs are the same JSON schemas as `--output json` (generated from the Rust types via `schemars`, so CLI, MCP, and TS types can never drift). The bundled `skills/caspian/SKILL.md` teaches an agent the common troubleshooting playbooks ("token rejected by API" → decode → check aud/iss/exp → check JWKS kid → introspect).

---

## 4. UI wireframes

Design language: Tailwind + Skeleton, generous whitespace, a single accent color per "actor" (client = blue, AS = purple, user = green, RS = orange) used consistently across *all* frontends — the CLI uses the same four colors in terminal output, so the mental model transfers.

### 4.1 Desktop / web — main layout: the Flow Canvas

```
┌──────────────────────────────────────────────────────────────────────────────┐
│ ⬡ caspian      [ Run Flow ] [ Inspect Token ] [ Discovery ] [ Traces ]    ⚙ 🌙 │
├───────────────┬──────────────────────────────────────────┬───────────────────┤
│ FLOWS         │            FLOW CANVAS                   │ INSPECTOR         │
│ ▸ Auth Code   │                                          │                   │
│   + PKCE   ●  │   User      Client      AuthServer       │ Step 4 of 6       │
│ ▸ Device      │    │           │            │            │ Token Exchange    │
│ ▸ Client      │    │           │──(1)──────▶│  /authorize│ ─────────────     │
│   Credentials │    │◀──(2)─────│            │            │ ▾ Request         │
│ ▸ Refresh     │    │═══(3)═════════════════▶│  login+    │  POST /token      │
│ ▸ Legacy…     │    │           │◀───(4)─────│  consent   │  grant_type=      │
│               │    │           │  code      │            │   authorization_  │
│ PRESETS       │    │           │──(5)──────▶│  /token  ⏳│   code            │
│ G Google      │    │           │◀───(6)─────│  tokens    │  code=SplxlO…     │
│ M Microsoft   │    │           │            │            │  code_verifier=   │
│ 0 Auth0       │    │  ● done  ● done  ● active  ○ next   │   dBjftJeZ… ⓘ    │
│ K Keycloak    │    │                                     │ ▸ Response        │
│ + Custom      │   [▶ Run]  [⏸ Step Mode]  [↻ Restart]   │ ▸ Spec: RFC 6749  │
│               │                                          │   §4.1.3          │
│ PROFILES      │   ⚠ 1 lint warning: redirect_uri uses    │ ▸ Hints (2)       │
│ ▸ work-azure  │     http on a non-loopback host          │                   │
└───────────────┴──────────────────────────────────────────┴───────────────────┘
```

Key interactions:

* **Step Mode** pauses before each request; the inspector shows the *exact* outgoing request, editable before sending (change a param, break it on purpose, see what happens — the troubleshooting superpower).
* Clicking any arrow in the diagram focuses that step in the inspector; completed steps stay clickable for post-mortem.
* Lint warnings appear inline under the canvas and as badges on the offending step.

### 4.2 Flow configuration (before running)

```
┌────────────────────────────────────────────────────────────┐
│  Authorization Code + PKCE                    Preset: G ▾  │
│  ──────────────────────────────────────────────────────    │
│  Issuer          [ https://accounts.google.com        ] ✓  │
│                  ✓ discovery ok · 7 endpoints found        │
│  Client ID       [ 1234-abc.apps.googleusercontent.com ]   │
│  Client Secret   [ ••••••••••••••  🔑 keychain ] (optional)│
│  Scopes          [openid ×] [email ×] [profile ×] [ + ]    │
│  Redirect        (•) Loopback :auto  ( ) Custom  ( ) Manual│
│  PKCE            [✓] S256 ▾        Response mode  query ▾  │
│  ▸ Advanced (prompt, login_hint, audience, resource, …)    │
│  ──────────────────────────────────────────────────────    │
│  ⓘ This provider quirk: Google requires access_type=       │
│    offline for refresh tokens.  [ Add it ]                 │
│                                                            │
│              [ Save as profile ▾ ]   [ ▶ Run flow ]        │
└────────────────────────────────────────────────────────────┘
```

Presets pre-fill issuer, quirks, and doc links; everything stays editable. The quirk hints (per-provider knowledge encoded in `caspian-core/presets`) are half the "swiss army knife" value.

### 4.3 Token Inspector

```
┌──────────────────────────────────────────────────────────────────────┐
│  Inspect Token                        [ Paste ] [ From last flow ▾ ] │
│ ┌──────────────────────────┐ ┌─────────────────────────────────────┐ │
│ │ eyJhbGciOiJSUzI1NiIsImt… │ │ HEADER    alg RS256   kid a1b2 ✓    │ │
│ │ (color-coded segments:   │ │ PAYLOAD                             │ │
│ │  header.payload.sig)     │ │  iss  https://accounts.google.com ✓ │ │
│ │                          │ │  aud  1234-abc.apps.google…       ✓ │ │
│ └──────────────────────────┘ │  exp  in 12m ⚠ (soon)              │ │
│  VALIDATION                  │  iat  47m ago    sub 10986…         │ │
│  ✓ Signature (JWKS: a1b2)    │  email mac@example.com              │ │
│  ✓ iss matches profile       │  nonce ✓ matches request            │ │
│  ⚠ exp in 12m                └─────────────────────────────────────┘ │
│  [ Introspect ]  [ Refresh ]  [ Compare with… ]  [ Copy as curl ]    │
└──────────────────────────────────────────────────────────────────────┘
```

### 4.4 Mobile (Tauri 2, same Svelte components, stacked)

```
┌───────────────┐   ┌───────────────┐
│ ⬡ caspian     ⚙ │   │ ◀ Auth Code   │
│               │   │  ┌─────────┐  │
│ Run Flow    ▶ │   │  │ diagram │  │   Canvas becomes a vertical
│ Inspect     ▶ │   │  │ (vert.) │  │   step list; tapping a step
│ Discovery   ▶ │   │  └─────────┘  │   slides the inspector up as
│ Traces      ▶ │   │ ● Discovery ✓ │   a bottom sheet. Redirect
│               │   │ ● Authorize ⏳│   capture via app links.
│ ◉ work-azure  │   │ ○ Token       │
└───────────────┘   └───────────────┘
```

### 4.5 TUI (ratatui — lower priority, but the layout is the desktop one, ASCII-fied)

```
┌ caspian ── auth-code+pkce ── preset:google ─────────────── [F5 run] [q] ┐
│ FLOWS        │ User    Client    AS        │ INSPECTOR: token_exch  │
│ >auth-code   │  │        │──1──▶ │ /authz  │ POST /token            │
│  device      │  │◀──2────│       │         │  grant_type=auth_code  │
│  client-cred │  │═══3═══════════▶│ consent │  code=SplxlO…          │
│  refresh     │  │        │◀──4── │ code    │  code_verifier=dBjf…   │
│──────────────│  │        │──5──▶ │ /token  │────────────────────────│
│ PROFILES     │  │        │◀──6── │ tokens  │ RFC 6749 §4.1.3        │
│  work-azure  │  ●●●○○○  step 4/6           │ hint: verifier proves… │
└ tab:panes  enter:inspect  s:step-mode  e:edit-request  t:trace ─────┘
```

---

## 5. Suggested build order

0. **Refactor `clio-auth`** into a sans-io core + convenience shell (see §7) — this is the engine for redirect-based flows.
1. **`caspian-core`** with the trace model + auth-code+PKCE (via `clio-auth-core`) + device flows, discovery, JWT decode/validate. Test against a local Keycloak in CI.
2. **`caspian-cli`** human + ndjson output. This validates the trace model is truly sufficient before any pixels are drawn.
3. **`packages/trace-view`** (pure trace→SVG) + **Tauri desktop** shell.
4. **Web** (wasm runtime) — this is where CORS/limitation handling gets hardened.
5. **MCP + skill**, then **mobile** (mostly config: deep links, signing), then **TUI**.

## 6. Key crates & libs

| Concern | Pick | Why |
|---|---|---|
| Flow engine (redirect flows) | `clio-auth-core` (ours, post-refactor) | Sans-io state machine exposes every step — see §7 |
| CLI | `clap` (derive) + `clap_complete` | Standard, great help, shell completions |
| HTTP (native) | `reqwest` | rustls, proxies, sane defaults |
| JWT/JWKS | `jsonwebtoken` + hand-rolled JWKS cache | Full control over validation reporting (we want *explainable* failures, not bools) |
| Serialization | `serde` + `schemars` + `ts-rs`/`specta` | One source of truth → JSON Schema (MCP) + TS types (UI) |
| Secrets | `keyring` | Cross-platform OS keychain |
| TUI | `ratatui` + `crossterm` | |
| Desktop/mobile | Tauri 2 + `tauri-plugin-deep-link`, `tauri-plugin-shell` | One shell, four OS targets |
| Web glue | `wasm-bindgen` / `wasm-pack` | |
| MCP | `rmcp` (official Rust MCP SDK) | stdio transport |

Notably *not* using the ecosystem OAuth client crates (`oauth2`/`openidconnect`) as the engine: they're built to *hide* protocol steps, and this tool's whole job is to *expose* them. They remain useful as reference implementations to test against. Instead, `clio-auth` gets refactored into a step-exposing engine we own — see §7.

---

## 7. clio-auth & the event/control plane

`clio-auth` (prior art: a one-shot loopback server + PKCE token exchange for CLIs) becomes the **reference engine** for the redirect-based flows, rather than being bypassed. The blocker isn't the library — it's the API shape, which currently hides the steps caspian needs to expose.

### 7.1 Sans-io refactor: clio-auth-core + convenience shell

Split into a state machine that *yields* protocol steps; the existing one-shot API becomes a thin driver over it (zero breakage for current users):

```rust
// clio-auth-core: the machine
pub enum FlowState {
    AuthorizationUrlReady { url: Url, pkce: PkceChallenge },
    AwaitingCallback { redirect_uri: Url },
    CallbackReceived { code: AuthCode, state_valid: bool },
    ExchangeRequestReady { request: HttpRequest },   // ← interceptable
    TokensReceived { response: TokenResponse },
    Failed { error: FlowError },
}

// clio-auth: existing ergonomic API, now just drives the machine to completion
```

`ExchangeRequestReady` (request in hand, *before* it's sent) is what makes both observation and Step Mode interception fall out of one design. `caspian-core/flows/auth_code.rs` consumes `clio-auth-core` instead of reimplementing.

### 7.2 The two planes

Framing: **caspian is a debugger for auth flows.** The right prior art is DAP (Debug Adapter Protocol), not message brokers — events flow out, control requests flow in.

**Event plane (out):**

* In-process: `TraceSink` trait + `FlowEvent` (the §1 trace model), or a `tokio::sync::broadcast<FlowEvent>`. No wire protocol needed inside one process — that's just ceremony.
* Cross-process: NDJSON over stdout / unix socket (named pipe on Windows). The CLI's `--output ndjson` already *is* this transport. Exporters (HAR, OTel, file) are just sinks.
* The serde/`schemars`-published **`FlowEvent` JSON schema is the contract**; everything else is transport choice.

**Control plane (in):**

* JSON-RPC over the same socket, DAP-style verbs: `continue`, `pause_before(step)`, `modify_request`, `abort`.
* This is the *same plumbing* the GUI needs for Step Mode — documenting it is what turns internal plumbing into an extension API.

### 7.3 Extension ecosystem

An extension is any process speaking the protocol: custom lints, provider quirk packs, alternate frontends, exporters — language-agnostic, out-of-process. Requirements when we get there: versioned schema + a capability-negotiation handshake so old extensions degrade gracefully.

### 7.4 Plan of attack

1. **Refactor clio-auth** → `clio-auth-core` (sans-io state machine) + existing shell API over it.
2. **Event plane v1:** `FlowEvent` + `TraceSink` in core; publish the JSON schema.
3. **Adopt in caspian-core** for auth-code±PKCE; NDJSON cross-process transport comes free via the CLI.
4. **Defer the control plane** until Step Mode forces its real requirements. Event schemas are cheap to get right; speculatively designed control protocols grow warts you support forever. Let the first real consumer (our own GUI) shape it.

Net effect: clio-auth graduates from "CLI helper" to reference engine, and caspian is its flagship consumer.
