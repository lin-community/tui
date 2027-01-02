# tui Roadmap

## Current Status (`v0.1.6` — Grade `A`)

- **Toolchain**: Verified on `Lin 0.22.0` (`aarch64-macos`), 100% pure safe Lin (`0 unsafe`, `0 FFI`, `0` external dependencies).
- **Benchmarks (`v0.1.6`, `Lin 0.22.0 --opt speed --samples 5 --time 100ms`, `aarch64-macos`)**:
  - `BenchRenderTableWidget100`: `10.1 us` (`-17.0%`, `168 B / 3a`)
  - `BenchDiffScreenBuffer80x24`: `7.0 us` (`-0.4%`, `0 B / 0a`)
  - `BenchLayoutSplitTree`: `1.9 us` (`-29.7%`, `624 B / 12a`)
  - `BenchParseAnsiInputBurst`: `1.4 us` (`-9.3%`, `713 B / 3a`)

## Evolution Stages & Dependency Prerequisites

| Stage | Target Scope | Dependency Prerequisites |
| :--- | :--- | :--- |
| **Stage 1 (Done · `0.1.x`)** | Double-buffered `ScreenBuffer` (`0 B` diff), Sans-IO VT100/CSI/SGR-mouse decoder, `TuiLimits`, control-byte sanitization, `Terminal`/`TerminalBackend` DIP, core + pro widgets (`ScrollTable`, `ModalDialog`, `SplitPane`), `Lin Cyan Editorial` theme & `NO_COLOR` | `Lin >= 0.22.0` (target-gated `Mutex` via `lock_threads.lin`/`lock_single.lin`) |
| **Stage 2 (Next · `0.2.0`)** | Sparkline / bar-chart and tree-view widgets; synchronized output mode (`DEC 2026`) option in `FrameRenderer`; Kitty keyboard protocol flag negotiation; Windows Console VT backend adapter | `semver-check 0 breaking` on `0.1.x` `Terminal`/`TerminalBackend` traits and widget structs |
| **Stage 3 (Pre-1.0 · `0.3.x`)** | Declarative constraint layout solver (`Min`/`Max`/`Percentage`/`Fill`) and full UAX #29 grapheme cluster width engine | Shared pure-Lin Unicode width tables |

## Quality Tier Exit Criteria (S / A / B / C)

- **Grade C (Prototype)**: Basic buffer rendering and key decoding compile; lacks limits, sanitization, or tests.
- **Grade B (Usable)**: Widgets, `MockTerminal`, and input tests pass; may have >600L files or unoptimized diff allocations.
- **Grade A (Current · `0.1.6`)**: `0` external deps, `0 unsafe`, `0 FFI`, `0 Channel[Bool](1)`, all non-test `.lin <= 600L`, `fmt`/`check --deny-warnings --include-tests`/`test` (def/`--opt speed`/`--race`) pass, `semver-check 0 breaking`, `publish --dry-run` pass, `0 B / 0a` diff benchmark, Tier 2 four-piece docs complete.
- **Grade S (Flagship Target)**: All Grade A criteria plus >=60s concurrent `FrameRenderer` + `ParseInputEventsWithLimits` fuzz/resize/malformed-CSI stress soak with 0 panics/errors/leaks and bounded peak RSS.
