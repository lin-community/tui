# tui

English | [简体中文](README.zh-CN.md)

Zero-dependency, 100% pure-Lin fullscreen terminal UI framework featuring a double-buffered `ScreenBuffer` with `@NoGC` ANSI delta formatting, a Sans-IO VT100/CSI/SS3/OSC/SGR-mouse input decoder, Elm-friendly state flow, built-in widgets with `Lin Cyan Editorial` defaults, and `NO_COLOR` support.

## Features

- **100% `[pure]` & zero dependencies**: No `std.ffi`, no `@Extern`, no `@Link`, no `unsafe`, and no external `stty` subprocesses.
- **Double-buffered ANSI diff renderer**: `ScreenBuffer` tracks a flat 2D grid of `Cell` values and emits minimal cursor-move and SGR style delta sequences via `DiffAnsi` / `DiffAnsiInto` (`0 B` / `0 allocs/op` on sparse `80x24` diffs).
- **Sans-IO input decoder**: `ParseInputEvents` and `ParseInputEventsWithLimits` decode arrows, `Home`/`End`/`PageUp`/`PageDown`/`Insert`/`Delete`, `Tab`/`BackTab`, `Enter`/`Esc`/`Backspace`, `Ctrl+a..z`, `Alt+key`, `F1..F12`, xterm modifiers, SGR mouse (`Down`, `Up`, `Drag`, `Move`, `ScrollUp`, `ScrollDown`), bracketed paste, and multi-byte UTF-8 while safely discarding truncated/unknown CSI/OSC/DCS/APC sequences.
- **Pre-allocation budgets & structured errors**: `TuiLimits` enforces `maxWidth`, `maxHeight`, `maxInputBytes`, and overflow-safe `maxCells` before allocation, returning structured `TuiError` values.
- **Built-in widgets**: `Block` (`None`/`Plain`/`Rounded`/`Double`), `Paragraph`, `ListWidget`, `TableWidget`, `TextInput`, `Gauge`, and `Tabs`.
- **Lin Cyan Editorial theme & `NO_COLOR`**: Ships with `#0EA5E9` / `#06B6D4` / `#10B981` / `#F59E0B` / `#F43F5E` / `#64748B` design tokens (`Theme.Default()`, `Theme.Dark()`, `Theme.Light()`, `Theme.NoColor()`), plus `EnvNoColor()` gated on `BuildTarget.HAS_PROCESS`.
- **Control-character sanitization**: Escapes ASCII C0/DEL and C1 control bytes (`ESC` -> `^[`) inside titles, list items, table headers/cells, text input values, gauge labels, and tab labels to prevent terminal hijack attacks.
- **Headless concurrency-safe testing & pluggable backend**: `Terminal` trait (`Size`, `WriteAnsi`, `Flush`) and `MockTerminal` (with target-gated locking via `lock_threads.lin` / `lock_single.lin` for `--race` and `wasm32-wasi` compatibility) make full TUI apps deterministically testable.
- **Terminal backend DIP layer (`src/backend.lin`, `src/backend_posix.lin`)**: `TerminalBackend` trait (`EnterRawMode`, `LeaveRawMode`, `Size`, `WriteAnsi`, `ReadInput`), in-memory `MemoryBackend`, `PosixSttyBackend` (using safe `stty` state handling via `SanitizeSttyState` and `ParseSttySize`), and `ResizeTracker`.
- **Advanced widgets (`src/widgets_pro.lin`)**: `ScrollTable` (keyboard/page scrolling, horizontal scroll, clamping), `ModalDialog` (centered overlay with focus cycling), and `SplitPane` (`SplitOrientation`, `SplitPaneLayout`, `ComputeLayout`, `ResizeBy`, `RenderDivider`).

## Installation

Add `tui` to your `lin.toml`:

```toml
[dependencies]
"lin-community/tui" = "0.1.4"
```

Minimum supported toolchain: `lin >= 0.22.0-rc.1`.

## Quick Start

```lin
import "lin-community/tui"

fun RenderDashboard() -> String ! tui.TuiError {
	let term = match tui.MockTerminal.New(80, 24) {
		.Ok(t) => t
		.Err(e) => return .Err(e)
	}
	let renderer = match tui.FrameRenderer.New(80, 24, false) {
		.Ok(r) => r
		.Err(e) => return .Err(e)
	}

	let root = tui.Rect{ x: 0; y: 0; width: 80; height: 24 }
	let rows = root.SplitVertical([3, 18, 3])
	let theme = tui.Theme.Default()
	let buf = renderer.Buffer()

	let tabs = tui.Tabs{ titles: ["Overview", "Logs", "Settings"]; selected: 0 }
	tabs.Render(buf, rows[0])

	let tbl = tui.TableWidget{
		headers: ["Service", "Region", "Latency", "Status"]
		rows: [["api", "us-east", "12ms", "OK"], ["worker", "eu-west", "28ms", "OK"]]
		widths: [2, 2, 1, 1]
		selected: .Some(0)
		block: .Some(tui.Block{ title: "Cluster"; borderStyle: .Rounded; titleStyle: theme.TitleStyle() })
	}
	tbl.Render(buf, rows[1])

	let gauge = tui.Gauge{ ratio: 0.72; label: "CPU 72%" }
	gauge.Render(buf, rows[2])

	match renderer.Present(term) {
		.Ok(_) => .Ok(term.Output())
		.Err(e) => .Err(e)
	}
}
```

### Decoding Input Events

```lin
let events = match tui.ParseInputEvents("\x1b[A\x1b[<0;10;5M".Bytes()) {
	.Ok(v) => v
	.Err(e) => return .Err(e)
}
```

## Exact Public API Overview

- **Errors & Limits**: `TuiErrorKind`, `TuiError`, `TuiLimits` (`maxWidth = 1024`, `maxHeight = 512`, `maxInputBytes = 65536`, `maxCells = 262144`)
- **Geometry & Cells**: `Color` (`Default`, `Ansi16`, `Index256`, `Rgb`), `CellStyle`, `Cell`, `Rect` (`SplitHorizontal`, `SplitVertical`, `Inner`)
- **Theme Tokens**: `Theme`, `COLOR_PRIMARY`, `COLOR_ACCENT`, `COLOR_SUCCESS`, `COLOR_WARN`, `COLOR_ERROR`, `COLOR_MUTED`, `EnvNoColor`
- **Buffers & Renderer**: `ScreenBuffer` (`New`, `NewWithLimits`, `Width`, `Height`, `Clear`, `SetCell`, `GetCell`, `WriteText`, `FillRect`, `DiffAnsi`, `DiffAnsiInto`, `Clone`), `FrameRenderer`
- **Input Events**: `KeyCode`, `KeyEvent`, `MouseKind`, `MouseEvent`, `InputEvent`, `ParseInputEvents`, `ParseInputEventsWithLimits`
- **Terminal & Backend**: `Terminal` trait (`Size`, `WriteAnsi`, `Flush`), `MockTerminal` (`New`, `Output`, `WriteCount`, `FlushCount`, `ClearOutput`, `Resize`, `Close`), `TerminalBackend` trait, `MemoryBackend`, `PosixSttyBackend`, `ResizeTracker`, `ParseSttySize`, `SanitizeSttyState`
- **Widgets**: `BorderStyle`, `Block`, `Paragraph`, `ListWidget`, `TableWidget`, `TextInput`, `Gauge`, `Tabs`, `ScrollTable`, `ModalDialog`, `SplitOrientation`, `SplitPaneLayout`, `SplitPane`
- **Text Utilities**: `SanitizeText`, `SanitizeCellChar`, `DisplayWidth`, `CharDisplayWidth`, `TruncateToWidth`, `WrapTextToWidth`

## Performance Benchmarks

Measured with `lin bench . --opt speed --samples 5 --time 200ms` on `Lin 0.22.0-rc.1` (`aarch64-macos`, `samples=5`, `warmup=50ms`, `time=200ms`, 100% pure safe Lin, `0 unsafe`):

| Benchmark | Baseline (`0.1.3`) | Optimized (`0.1.4`) | Speedup | B/op | allocs/op |
| :--- | ---: | ---: | ---: | ---: | ---: |
| `BenchRenderTableWidget100` | `81.5 us` (`427 B / 10a`) | **`9.4 us`** | **`8.67×`** | `172 B` | `4` |
| `BenchDiffScreenBuffer80x24` | `41.2 us` (`0 B / 0a`) | **`5.1 us`** | **`8.08×`** | `0 B` | `0` |
| `BenchLayoutSplitTree` | `2.1 us` (`851 B / 18a`) | **`1.3 us`** | **`1.62×`** | `624 B` | `12` |
| `BenchParseAnsiInputBurst` | `1.3 us` (`1003 B / 8a`) | **`1.0 us`** | **`1.30×`** | `711 B` | `3` |

## Known Limitations

- `ScreenBuffer` and the core `Terminal` trait stay 100% pure Lin (zero `std.ffi`); `PosixSttyBackend` is an optional adapter using `stty` for POSIX raw mode and live dimension queries (`ParseSttySize`). Non-POSIX/single-threaded targets (such as `wasm32-wasi`) use `MemoryBackend` and `lock_single.lin`.
- `ScreenBuffer.WriteText` handles East Asian Wide / Fullwidth CJK characters and common combining marks, but does not implement full Unicode grapheme-cluster segmentation (e.g., ZWJ emoji sequences).
- `ParseInputEvents` handles SGR mouse reporting (`CSI < b ; x ; y M/m`); legacy X10/UTF-8 mouse modes are ignored safely.

## Verification

```bash
lin fmt --check .
lin check --deny-warnings .
lin test --no-cache -v .
lin test --no-cache --race -v .
lin bench . --samples 5 --time 200ms
```

## License

Apache-2.0. See [LICENSE](LICENSE).
