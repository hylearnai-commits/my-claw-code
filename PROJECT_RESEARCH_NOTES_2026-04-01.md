# Claw Code Project Research Notes (2026-04-01)

## Scope

This document summarizes a local code-level review of `instructkr/claw-code` performed on 2026-04-01.
The goal was to determine what is actually implemented, what is placeholder-only, and what the practical engineering risks are.

## Methods

1. Read repository docs and key entrypoints.
2. Read Python core modules under `src/`.
3. Read Rust core modules under `rust/crates/`.
4. Run Python test suite.
5. Inspect commit activity and repository structure.

## Verified Facts

1. Python tests pass: `22/22`.
2. Python tree is lightweight compared to Rust:
   - Python: 66 files, 1691 lines
   - Rust: 35 files, 20770 lines
3. Recent commits on `main` (dated 2026-04-01) are Rust-heavy and feature-focused.

## Findings

### 1) Repository is dual-track, but not equal-weight

- `src/` (Python) is mostly a mirrored metadata/workspace shell.
- `rust/` is the real runtime implementation track.

Evidence:
- `src/commands.py` and `src/tools.py` execute mirrored messages, not real runtime behavior.
- `rust/crates/tools/src/lib.rs` contains concrete tool specs and execution routing.
- `rust/crates/runtime/src/conversation.rs` contains real turn loop and tool execution flow.

### 2) Python side is useful for surface mapping, not production runtime parity

- Python CLI commands are largely reporting/introspection commands.
- Many subsystem packages are placeholders exposing archive metadata.
- Parity audit depends on a local ignored archive snapshot.

Evidence:
- `src/assistant/__init__.py` declares placeholder package behavior.
- `src/parity_audit.py` reports "Local archive unavailable" when archive is missing.

### 3) Rust side already includes substantial CLI/runtime capability

- Session loop, tools, slash commands, OAuth path, MCP config support, permission modes, cost/session utilities are present.
- Additional slash commands (for example bughunter/commit/pr/issue/ultraplan/teleport) are implemented in CLI command handling.

Evidence:
- `rust/crates/commands/src/lib.rs`
- `rust/crates/rusty-claude-cli/src/main.rs`
- `rust/crates/runtime/src/lib.rs`

### 4) `PARITY.md` appears partially outdated vs current code

- `PARITY.md` says hooks are config-only and not executed.
- Current Rust runtime executes `PreToolUse` and `PostToolUse` through `HookRunner` in the conversation loop.

Evidence:
- Doc claim: `PARITY.md`
- Runtime behavior: `rust/crates/runtime/src/conversation.rs`, `rust/crates/runtime/src/hooks.rs`

### 5) Documentation and repository hygiene gaps exist

- README still frames Rust as "in progress / expected to merge today", while `main` already contains active Rust implementation work.
- `rust/README.md` says license is in repository root, but no root `LICENSE` file exists.
- No GitHub Actions workflow files were found (`.github` only has `FUNDING.yml`).

## Practical Conclusion

If this project is used for real development, treat the Rust workspace as the primary implementation target.
Treat Python `src/` as a compatibility and analysis layer, not as a full runtime-equivalent implementation.

## Risk Summary

1. Documentation drift can mislead contributors about real architecture status.
2. Missing root license can create legal ambiguity for downstream reuse.
3. Lack of CI workflows increases regression risk.
4. Some parity statements are stale and should not be trusted without code verification.

## Suggested Next Actions

1. Update README/PARITY docs to match current Rust reality.
2. Add a root `LICENSE` file (if intended by maintainers).
3. Add CI workflows for at least:
   - Python tests
   - Rust `fmt`, `clippy`, and `test`
4. Explicitly label Python layer as metadata/parity harness if that is the intended positioning.

