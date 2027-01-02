# tui Architecture (`v0.1.6`)

## 1. Position in the Lin Ecosystem DAG

`tui` is a **Tier 2 AI / UI / Document** fullscreen terminal UI framework with **zero external dependencies** (`[pure]`, `0 unsafe`, `0 FFI`, `Lin >= 0.22.0`). It underpins interactive terminal applications such as `showcase/ops-tui` and stays target-portable across POSIX terminals and headless/`wasm32-wasi` test hosts.

```text
Terminal Applications (showcase/ops-tui, interactive CLIs)
  └── tui (0 external deps, 100% pure safe Lin)
        ├── Layer 1 · Types, Theme, Text & Limits:
        │     src/errors.lin (TuiError, TuiErrorKind, TuiLimits),
        │     src/types.lin (Color, CellStyle, Cell, Rect),
        │     src/theme.lin (Lin Cyan Editorial Theme), src/env_os.lin (EnvNoColor),
        │     src/text.lin (DisplayWidth, SanitizeText, TruncateToWidth, WrapTextToWidth)
        ├── Layer 2 · Double-Buffered Diff Renderer & Sans-IO Input Decoder:
        │     src/buffer.lin (ScreenBuffer), src/buffer_ansi.lin, src/buffer_diff.lin (@NoGC DiffAnsiInto),
        │     src/input.lin (KeyCode, MouseEvent, InputEvent, ParseInputEventsWithLimits)
        ├── Layer 3 · Terminal & Backend DIP + Concurrency Locks:
        │     src/lock_threads.lin / src/lock_single.lin (target-gated Mutex),
        │     src/terminal.lin (Terminal trait, FrameRenderer, MockTerminal),
        │     src/backend.lin (TerminalBackend trait, MemoryBackend, ResizeTracker),
        │     src/backend_posix.lin (PosixSttyBackend, ParseSttySize, SanitizeSttyState)
        └── Layer 4 · Built-in & Pro Widgets:
              src/widgets.lin (Block, Paragraph, ListWidget, TextInput, Gauge, Tabs),
              src/widgets_table.lin (TableWidget),
              src/widgets_pro.lin (ScrollTable, ModalDialog, SplitPane)
```

## 2. Core Contracts & State Flows

- **Double-Buffered ANSI Diff Rendering (`ScreenBuffer` + `FrameRenderer`)**:
  - Maintains flat 2D `Cell` grids (`front` / `back`) bounded before allocation by `TuiLimits` (`maxWidth = 1024`, `maxHeight = 512`, `maxCells = 262_144`, `maxInputBytes = 65_536`).
  - `DiffAnsiInto` computes minimal cursor moves and SGR style transitions directly into a reusable byte/string buffer (`7.0 us`, `0 B / 0 allocs` on `80x24` sparse diffs).
- **Sans-IO Input State Machine (`src/input.lin`)**:
  - Decodes VT100/CSI/SS3/OSC/SGR-mouse (`CSI < b ; x ; y M/m`), bracketed paste, xterm modifiers, `F1..F12`, and multi-byte UTF-8 directly from `Slice[U8]` without blocking OS reads.
- **Control-Character Sanitization & `NO_COLOR`**:
  - `SanitizeText` / `SanitizeCellChar` escape ASCII C0/DEL and C1 control bytes (`ESC` -> `^[`) across all widget titles, cells, inputs, and labels to prevent terminal escape-sequence injection.
  - Ships `Lin Cyan Editorial` theme tokens (`Theme.Default()`, `Theme.Dark()`, `Theme.Light()`, `Theme.NoColor()`) and `EnvNoColor()` gated on `BuildTarget.HAS_PROCESS`.
- **Backend Dependency Inversion (`Terminal` & `TerminalBackend`)**:
  - `MockTerminal` and `MemoryBackend` enable deterministic, `--race`-clean unit and snapshot testing of entire TUI screens without a live TTY.
  - `PosixSttyBackend` handles optional POSIX raw-mode entry/restore and `stty size` parsing with `SanitizeSttyState` validation.

## 3. Failure Modes & Degradation

| Failure Mode | Handling / Degradation |
| :--- | :--- |
| Oversized viewport (`width * height > maxCells`) or input burst (`> maxInputBytes`) | Rejected pre-allocation with structured `TuiError` (`TuiLimits`). |
| Malformed, truncated, or unknown CSI/OSC/DCS/APC escape sequence | Safely discarded by `ParseInputEventsWithLimits` without panicking or stalling subsequent events. |
| Untrusted widget text containing `ESC` / C0 / C1 control bytes | Escaped deterministically by `SanitizeText` / `SanitizeCellChar` before entering `ScreenBuffer`. |
| Non-POSIX / single-threaded targets (`wasm32-wasi`) | Automatically selects `lock_single.lin` and works with `MockTerminal` / `MemoryBackend`. |

## 4. Explicit Non-Goals

- **No C `ncurses` / `termios` FFI**: Core stays 100% pure Lin (`0` external deps, `0` FFI); POSIX raw mode is an optional `stty` adapter.
- **No full Unicode UAX #29 grapheme-cluster segmentation**: `WriteText` supports East Asian Wide/Fullwidth CJK and common combining marks, but not complex ZWJ emoji sequences.
- **No legacy X10/UTF-8 mouse protocols**: Only modern SGR mouse reporting (`CSI < b ; x ; y M/m`) is decoded; legacy modes are safely ignored.
