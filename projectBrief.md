# rhm — Rust Harness Manager (Project Brief)

**Repository:** `littledog-inds/rhm`  
**Binary:** `rhm`  
**Status:** Planned — active implementation begins after `harness-mgr` (`hm`) v3.0.0 freezes its CLI, JSON, MCP, and remote-control contracts.

---

## 1. What `rhm` Is

`rhm` (Rust Harness Manager) is a fast, native single-binary CLI and terminal UI (TUI) for discovering, installing, updating, diagnosing, backing up, and controlling AI coding harnesses and their surrounding ecosystem across Windows (native + WSL2), macOS, and Linux.

It covers the full surface area pioneered by `harness-mgr` (`hm`):

- **Harness lifecycle:** detect, install, update (package-manager-first across Homebrew, Scoop, WinGet, npm, pnpm, Volta, Bun, and native updaters), repair, and deduplicate coding agents (Claude Code, Codex CLI, Gemini CLI, OpenCode, and the broader 116-entry catalog).
- **Ecosystem management:** inspect and manage MCP servers, skills (including lockfile revisions and provenance), LSP servers, rules/instructions, hooks, sessions, and token/cost usage.
- **Doctor & safe backups:** tiered diagnostics (`safe-auto`, `confirm-with-diff`, `manual-guided`), change-detected automatic CAS backups with tiered retention, pre-mutation safety snapshots, and manual-only restore with redacted diff previews.
- **Interactive TUI:** responsive full-screen terminal interface with strict `--ascii`, `NO_COLOR`, theme, and narrow-viewport support.
- **MCP server:** stdio JSON-RPC 2.0 server (`rhm mcp-server`) exposing read-only and opt-in `--allow-write` tools with strict schema validation and zero secret or home-path leakage.
- **Hardened remote control:** opt-in IPC/HTTPS remote inspection and automation with a hard kill-switch (`RHM_NO_REMOTE=1`), capability opt-in for host mutations, TLS 1.2+, rate/connection caps, and full ANSI/C1 sanitization.
- **Privacy & offline mode:** hard `--offline` kill-switch, network trace mode, and local-data wipe controls.

---

## 2. Why Build a Native Rust Version

`harness-mgr` (`hm`) proved the product and accumulated deep cross-platform QA coverage on Node.js with zero runtime npm dependencies. `rhm` targets the next tier of performance, portability, and OS integration:

1. **Sub-25 ms cold start** (compared with ~80–150 ms Node.js startup overhead), making shell hooks, scripts, and status checks feel instantaneous.
2. **Zero runtime prerequisite:** a single compiled binary eliminates the Node.js LTS version floor for users who work outside the JavaScript ecosystem.
3. **Native OS primitives:** direct Win32 and POSIX APIs for file locking (`LockFileEx`/`flock`), Windows named-pipe ACL and server-PID verification, atomic `0600` file writes, and zero-GC TUI rendering.
4. **Native config parsers:** real TOML, YAML, and JSON parsing without maintaining custom parsers or taking Node runtime dependencies.
5. **Side-by-side adoption:** `rhm` installs cleanly alongside `hm` without shadowing `hm` on `PATH`, allowing users and CI suites to verify parity incrementally.

---

## 3. Target Architecture & Crate Stack

| Subsystem | Planned Rust Stack |
|---|---|
| CLI parsing & shell completions | `clap` + `clap_complete` (preserving exact exit codes `0`/`1`/`2`, `--json`, `--plain`, `--ci`, `--no-input`, `--ascii`, `NO_COLOR`) |
| Interactive TUI | `ratatui` + `crossterm` (explicit state store, effects, and modular controllers) |
| Subprocess / WSL / package managers | `std::process::Command` / `tokio::process` (always direct argv execution, never shell interpolation) |
| Config, catalog & file locks | `serde`, `serde_json`, `toml`, `serde_yaml`, native OS locks + atomic `0600` temp-and-rename |
| Remote IPC & HTTPS server | `rustls`, `hyper`/`axum`, Unix domain sockets / Windows named pipes with native peer-PID and ACL checks |
| Remote SVG/PNG captures | Pure SVG emitter + `tiny-skia` / `png` / `ab_glyph` |
| MCP stdio JSON-RPC 2.0 server | `serde_json` over buffered stdin/stdout with strict input-schema validation |
| Security & secret hygiene | Secret/PII redaction module + `zeroize` for bearer tokens and sensitive buffers |

---

## 4. Engineering Invariants (Day-One Guardrails)

Lessons carried forward from `harness-mgr`:

- **Modular boundaries from the start:** no monolithic god-functions or multi-thousand-line files; enforce workspace crate boundaries and file/function size caps in CI.
- **No swallowed errors:** explicit `Result` propagation and typed error handling everywhere (especially in backup, dotfiles, doctor-fixer, and updater mutation paths).
- **Zero shell injection:** direct argv execution (`Command::new`) everywhere; never build shell command strings from untrusted input.
- **Safety & redaction:** atomic `0600` writes, symlink/junction traversal refusal, secret and home-path redaction on all outputs, logs, diagnostics, and MCP responses.
- **Supply-chain discipline:** pinned `Cargo.lock`, minimal crate feature flags, `cargo-audit` and `cargo-deny` enforced in CI, and SLSA build provenance on releases.
- **High coverage on mutators:** >=80% line/branch coverage enforced on every module that creates, edits, or deletes user files.

---

## 5. Shared Contract & Black-Box Conformance Strategy

Rather than porting line-by-line by hand, `rhm` will validate behavior against the frozen **`harness-mgr` v3.0.0** contracts using shared catalog data and black-box conformance suites:

- **Shared catalog & schemas:** evaluate sharing the harness catalog (`registry.json`), JSON output schemas, MCP tool schemas, and remote protocol spec between `harness-mgr` and `rhm` so features can stay in sync without diverging silently.
- **Conformance harness:** run the existing cross-OS black-box suites directly against the compiled `rhm` binary:
  - CLI option matrix (every subcommand, flag, exit code, `--json` and `--plain` contract)
  - Live stdio MCP E2E matrix (all MCP tools and `inputSchema` parameters, zero secret/path leaks)
  - Multi-viewport TUI smoke, geometry, and `--ascii` zero-leak suites across Windows, macOS, Linux, and WSL
  - Ugly-world sandbox scenarios, seeded TUI chaos fuzzer, and multi-OS fleet contact sheets

---

## 6. Distribution

`rhm` ships as a standalone native Rust application — **no npm package is required** (`harness-mgr` remains the npm package):

- **crates.io:** `cargo install rhm`
- **GitHub Releases:** prebuilt, checksummed, provenance-attested binaries for Windows (`x64`/`arm64`), macOS (`arm64`/`x64`), and Linux (`x64`/`arm64`, gnu + musl)
- **Package managers:** Homebrew (`brew install rhm` / tap), Scoop, and WinGet
- **Binary trust:** macOS Apple Developer notarization and Windows Authenticode code signing before general release

---

## 7. Phased Roadmap

1. **Prerequisite (`harness-mgr` v2.12 → v3.0):** finish `harness-mgr` hardening, modularity refactors, and v3.0.0 breaking CLI/schema freeze.
2. **Phase 0 — Architecture RFC:** finalize crate selections, workspace layout, shared catalog strategy, supply-chain policy, and signing pipeline.
3. **Phase 1 — Core CLI & Read-Only Stack:** catalog loader, cross-OS scanner (Windows/WSL/macOS/Linux), `status`, `discover`, `ecosystem`, `ps`, `usage`, `--json`/`--plain`/`--ci`, and completions.
4. **Phase 2 — Mutators, Backups & Doctor:** atomic CAS backups, pre-mutation guards, package-manager-first `install`/`update`/`dedupe`/`repair`, and tiered Doctor fixers.
5. **Phase 3 — TUI, MCP & Remote:** `ratatui` TUI, `rhm mcp-server`, and hardened `rhm remote` IPC/HTTPS server.
6. **Phase 4 — Conformance & Release:** pass 100% of black-box conformance suites across Windows, macOS, Linux, and WSL; verify `<25 ms` cold start; publish signed releases.
