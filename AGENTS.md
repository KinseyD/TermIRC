# Repository Guidelines

## Project Overview

TermIRC (`termirc` v0.7.0) is a terminal IRC client in Rust: ratatui/crossterm TUI (scrollable chat pane, sidebar, composer), TOML-configured servers with one connection per server, SASL PLAIN auth, IRCv3 CAP negotiation (`server-time`, `echo-message`), and daily rotating logs. MIT licensed.

## Architecture & Data Flow

Single crate, lib + bin. `src/lib.rs` is a module map only — every module is `pub`; layering is enforced by convention ("main only assembles resources"), not visibility.

| Layer | Files | Owns |
|---|---|---|
| Domain | `src/core.rs` (std-only by design), `src/history.rs` | `ServerId`, `BufferId`/`BufferKind`, `MessageId`, `Draft`, `RoutedMessage`, bounded `HistoryStore` (5,000 msg in-memory cap; optionally mirrored to a SQLite archive via `Session::with_persist`, opt-in through the `[history]` config: `persist`/`retention_days`/`exclude`) |
| Protocol | `src/protocol.rs` | wire ↔ domain conversion; `irc`-crate types are confined to the `protocol` and `connection` layers and never reach `core`/`application`/`tui` |
| Commands | `src/command.rs` | slash-command parsing only, no execution |
| Connection | `src/connection/{mod,session,channels,sasl}.rs` | one worker thread per server; tokio confined inside |
| Persistence | `src/persist.rs` | opt-in SQLite history sink (`HistorySink`): append-on-push, drain-on-open restore, retention purge |
| I18n | `src/i18n.rs` | user-visible string catalog: `REGISTRY` (built-in English) + locale overlay (`locales/<lang>.toml`) |
| Theme | `src/theme.rs` | `[theme]` color roles: config keys → renderer color map, built-in dark defaults |
| Coordination | `src/application.rs` + `application/{channels,queries}.rs` | `Session` owns all state; submodules are `impl Session` extensions |
| TUI | `src/tui/{mod,events,view,render,layout,input,mouse}.rs` | event loop, view state, rendering |
| Services | `src/config.rs`, `src/logging.rs`, `src/main.rs` | config load, tracing init, assembly only |

**Network → screen**: socket → `protocol::decode_message` → `RoutedMessage` → `std::sync::mpsc` (`IrcEvent`) → `tui::events::run` loop → `Session::handle_event` → `push_message` (echo dedup, query routing) → `HistoryStore` → `App` view sync → render.

**Input → network**: crossterm key → `Draft` (512-char cap) → Enter → `application::submit_composer` → `Session::prepare_input` returns `Outgoing` (validated, `encode_outgoing` + `try_send` on `ConnectionHandle.outgoing`, plus optimistic local echo `DeliveryState::Unconfirmed`) or `Slash` (`SlashCommand::action` → `Composer::execute_command` → `handle.control.try_send`); raw `JOIN`/`PART` lines are intercepted as `ConnectionCommand`. Failed validation leaves draft text and cursor untouched.

**Threading model (critical)**: no shared async runtime, no `Arc<Mutex>` anywhere. Each server gets an OS thread running its own `tokio current_thread` runtime (`spawn_irc`); UI thread owns everything else. Events flow worker→UI via std mpsc; UI→worker via bounded tokio mpsc (`outgoing` cap 64, `control` cap 16), always `try_send` — UI never blocks. Worker threads are deliberately not joined. `App` wraps `Session` via `Deref`/`DerefMut` and adds per-buffer `ViewState` (scroll, layout cache).

## Key Directories

- `src/` — lib + binary; all production code.
- `src/connection/` — IRC workers, retry/reconnect, SASL, join/part intent deadlines.
- `src/application/` — `Session` coordination plus its large test files (`channel_tests.rs`, `query_tests.rs`).
- `src/tui/` — ratatui frontend; `src/tui/view/tests.rs` is a dedicated ~1,769-line `App` test module.
- `tests/` — 10 integration test files (mock IRC servers over real sockets).
- `examples/` — `layout_benchmark.rs` only (deterministic, no network/config).
- `.github/workflows/` — `ci.yml` (fmt/clippy/test matrix), `release.yml` (tag-driven, 8 native targets).

## Development Commands

Local validation (canonical, from README — CI enforces the same):

```sh
cargo fmt --all --check
cargo clippy --all-targets --locked --offline -- -D warnings
cargo test --locked --offline --all-targets
git diff --check
```

```sh
cargo run --release                                            # run app; needs ~/.config/termirc/config.toml
cargo run --release --locked --offline --example layout_benchmark
cargo test --test dynamic_channels                             # one integration file
cargo test --test sasl_capability sasl_failure_is_permanent    # one test fn
```

Always use `--locked` (Cargo.lock is authoritative; CI and release builds require it).

## Code Conventions & Common Patterns

- **Errors, hybrid, no thiserror**: `anyhow::Result` at boundaries (`main.rs`, `config.rs`, `logging.rs`, `tui::events::run`); hand-rolled `Copy` error enums with manual `Display` for domain errors (`protocol::SendError`, `command::CommandError`); `Result<_, &'static str>` with machine-readable reasons (`"channel_busy"`, `"sasl_requires_username_and_password"`) on the composer/worker path, logged via `tracing::debug!(target: "termirc::slash", reason)`.
- **Credential hygiene**: never log raw TOML source lines or passwords; `ServerConfig` has a manual `Debug` that redacts `password`/`sasl_password`. Preserve this.
- **Identity vs display**: `ServerId` is lowercased identity, `server_label` is display; `BufferId(u64)` is stable, `BufferKind` is the mutable name. Compare case-insensitively with `eq_ignore_ascii_case` (`ServerId` is ASCII-case-insensitive).
- **Non-blocking sends**: worker→UI `let _ = tx.send(...)`; UI→worker always `try_send`. Never block the UI thread.
- **Test seams by parameter, not traits**: `RetryPolicy`/`spawn_irc_with_policy` control timing; tests fabricate `ConnectionHandle` from bare `tokio::sync::mpsc::channel(8)` halves; `App::with_caps(w, h, message_cap, cache_budget)` overrides capacities.
- **Zero-dependency hand-rolling**: base64 in `connection/sasl.rs`, ISO-8601 parser in `protocol.rs` — prefer extending these over adding crates.
- **Docs**: `//!` preamble on every module stating responsibility and boundaries; `///` on public items explaining *why*; `//` comments for security/ordering/crate-quirk rationales.
- **Naming**: predicate fns `is_*`/`can_*`/`own_*`; paired transitions (`open_query`/`close_query`); behavior-sentence test names (`history_evicts_only_from_the_target_buffer_and_never_reuses_message_ids`), no `test_` prefix, no `#[should_panic]`.
- **Testing**: behavior is developed test-first — see Testing & QA.

## Important Files

- `src/main.rs` — entry point: panic hook (restores terminal before backtrace), config load, per-server thread spawn, hands off to `tui::events::run`.
- `src/lib.rs` — module map and layering contract.
- `src/application.rs` — `Session`, `submit_composer`, `prepare_input`, `InputSubmission` enum; the largest coordination surface.
- `src/connection/mod.rs` — `spawn_irc`/`spawn_irc_with_policy`, `ConnectionHandle`, `IrcEvent`, `ConnectionCommand`, `RetryPolicy`.
- `src/connection/session.rs` — worker main loop: three-arm `tokio::select! { biased; ... }`, retry backoff (1s × 2^n, max 30s, 3 retries), `End::{Stop,Restart,Shutdown,Failed}`.
- `src/tui/events.rs` — UI event loop (50 ms poll), `run()`.
- `src/tui/view.rs` + `src/tui/view/tests.rs` — `App` state and its test module.
- `src/config.rs` — TOML parsing/validation; `config.example.toml` documents all keys (`[servers.<name>]`: username, nickname, server, use_tls, port, channels, queries, optional sasl_username/sasl_password as all-or-nothing pair; `[servers.<name>.proxy]`: SOCKS5 host/port with optional username/password; `[history]`: persist/retention_days/exclude; `[ui]`: language; `[theme]`: per-role color overrides).
- `.github/workflows/ci.yml`, `.github/workflows/release.yml` — CI gates and release targets.

## Runtime/Tooling Preferences

- Rust stable ≥ 1.88 (edition 2024, `rust-version = 1.88`). Cargo only — no just/make/scripts directory, no feature flags, no dev-dependencies.
- TLS is `native-tls`/OpenSSL via the `irc` crate — system OpenSSL headers required to build (release workflow installs `libssl-dev:i386` etc. for 32-bit targets).
- App config path is hardcoded: `~/.config/termirc/config.toml`; logs at `~/.config/termirc/logs/` (daily rotation, 7-day retention, no chat content).
- Protocol constants to respect: 512-byte outbound wire limit, 30s connection timeout, 5,000-message history cap.
- Deliverable/review documents (design docs, reports) are written in Chinese; code comments and user-facing docs stay English unless requested.
- PR workflow: open PRs via GitHub Flow (feature branch → PR → CI green), but NEVER merge or delete a branch without explicit user approval — no gh pr merge, no branch deletion, until the user says so.

## Testing & QA

- **Test-first development is mandatory**: for every new behavior, write the test and run it BEFORE writing the implementation — the failing run is the evidence the behavior is not there yet, and sessions/reports that require it keep the literal red output. Then write the minimum implementation that makes the test pass; refactor only while green. Fixes included: the failing test reproducing the reported defect comes first.
- **Tests must be able to fail**: no tautological assertions. If a new test passes before any production change, either it pins existing behavior (acceptable — say "already green") or it proves nothing; fix it or delete it.
- **Changing pinned behavior**: when work changes behavior an existing test pins, rewriting that existing test to the new expected behavior IS the red step for that change — the old assertion is never silently deleted or weakened.
- **All tests are sync** `#[test]` — zero `#[tokio::test]`. Integration tests use OS threads, `std::sync::mpsc`, polling loops with `Instant` deadlines, and per-file `WAIT` constants (3–5 s). Follow this; do not introduce async test infrastructure.
- **Integration tests** (`tests/*.rs`) each own a self-contained mock IRC server (`MockSession`/`CapMock`: `TcpListener` on `127.0.0.1:0`, drives real `spawn_irc_with_policy` workers over the socket). Mocks are intentionally not shared between files — copy-adapt into the file you extend.
- **Inline unit tests** live in `#[cfg(test)] mod tests { use super::*; }` at the bottom of each `src/` module. Large suites get dedicated files wired via `#[cfg(test)] mod ...;`: `src/application/{query,channel}_tests.rs`, `src/tui/view/tests.rs`.
- **UI tests** use `ratatui::TestBackend` (`src/tui/render.rs`, `tests/refactor_regressions.rs` — covers resize/eviction/CJK-width/u16-overflow edge cases).
- Style: plain `assert_eq!`/`assert!(matches!(...))` with descriptive messages, table-driven `for input in [...]` loops, Arrange/Act/Assert comments in unit tests.
- No coverage tooling exists. CI = `fmt --check` + `clippy -D warnings` + `cargo test --locked` on ubuntu/windows/macos; doc-only (`**.md`) pushes skip CI.
- `examples/layout_benchmark.rs` is compiled by `cargo test`/`clippy --all-targets` but only runs manually — keep it deterministic and offline.
- Where to add a test: pure domain/UI logic → inline module of the touched file; `App` behavior → `src/tui/view/tests.rs`; composer/`Session` submission → `application/{channel,query}_tests.rs` (reuse `connected_session()` builders); wire/protocol/reconnect → matching `tests/*.rs` file.
