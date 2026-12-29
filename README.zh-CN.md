# tui

[English](README.md) | 简体中文

零依赖、100% 纯 Lin 全屏终端 UI 框架，提供双缓冲 `ScreenBuffer` 与 `@NoGC` ANSI 差分渲染、Sans-IO VT100/CSI/SS3/OSC/SGR 鼠标输入解码、Elm 风格单向数据流、内置组件库以及 `Lin Cyan Editorial` 默认配色与 `NO_COLOR` 支持。

## 特性一览

- **100% `[pure]` 且零外部依赖**：不使用 `std.ffi`、`@Extern`、`@Link`、`unsafe`，也不调用 `stty` 等外部子进程。
- **双缓冲 ANSI 差分渲染**：`ScreenBuffer` 维护扁平二维 `Cell` 网格，通过 `DiffAnsi` / `DiffAnsiInto` 仅输出变更单元格的光标移动与最小化 SGR 样式差量（`80x24` 稀疏更新实测 `0 B` / `0 allocs/op`）。
- **Sans-IO 输入解码器**：`ParseInputEvents` / `ParseInputEventsWithLimits` 完整支持方向键、`Home`/`End`/`PageUp`/`PageDown`/`Insert`/`Delete`、`Tab`/`BackTab`、`Enter`/`Esc`/`Backspace`、`Ctrl+a..z`、`Alt+key`、`F1..F12`、xterm 修饰键、SGR 鼠标（`Down`/`Up`/`Drag`/`Move`/`ScrollUp`/`ScrollDown`）、括号粘贴（bracketed paste）与多字节 UTF-8；截断、畸形或未知 CSI/OSC/DCS/APC 序列安全丢弃，嵌套 `ESC` 立即中止异常序列防吞字节。
- **分配前硬预算与结构化错误**：`TuiLimits` 在分配前严格校验 `maxWidth`、`maxHeight`、`maxInputBytes` 与防溢出的 `maxCells`，返回结构化 `TuiError`。
- **开箱即用组件库**：内置 `Block`（`None`/`Plain`/`Rounded`/`Double`）、`Paragraph`、`ListWidget`、`TableWidget`、`TextInput`、`Gauge` 与 `Tabs`。
- **Lin Cyan Editorial 主题与 `NO_COLOR`**：默认采用 `#0EA5E9` / `#06B6D4` / `#10B981` / `#F59E0B` / `#F43F5E` / `#64748B` Design Tokens（`Theme.Default()`、`Theme.Dark()`、`Theme.Light()`、`Theme.NoColor()`），并提供受 `BuildTarget.HAS_PROCESS` 门控的 `EnvNoColor()`。
- **控制字符注入防护**：对标题、列表项、表头与单元格、输入框文本、进度条标签及页签标题中的 ASCII C0/DEL 与 C1 控制字符统一转义（`ESC` -> `^[`），防止终端劫持。
- **无头并发安全测试与可插拔后端**：提供 `Terminal` trait（`Size`、`WriteAnsi`、`Flush`）与 `MockTerminal`（通过 `lock_threads.lin` / `lock_single.lin` 按目标门控锁实现，同时兼容 `--race` 与 `wasm32-wasi`）。
- **终端后端 DIP 抽象层（`src/backend.lin`、`src/backend_posix.lin`）**：`TerminalBackend` trait（`EnterRawMode`、`LeaveRawMode`、`Size`、`WriteAnsi`、`ReadInput`）、内存后端 `MemoryBackend`、`PosixSttyBackend`（基于 `SanitizeSttyState` 与 `ParseSttySize` 安全处理 POSIX `stty` 状态与尺寸）以及 `ResizeTracker`。
- **进阶组件（`src/widgets_pro.lin`）**：`ScrollTable`（键盘/翻页滚动、横向滚动与边界夹紧）、`ModalDialog`（居中模态弹窗与焦点循环）及 `SplitPane`（`SplitOrientation`、`SplitPaneLayout`、`ComputeLayout`、`ResizeBy`、`RenderDivider`）。

## 安装

在 `lin.toml` 中添加依赖：

```toml
[dependencies]
"lin-community/tui" = "0.1.4"
```

最低支持工具链：`lin >= 0.22.0-rc.1`。

## 快速上手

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

	let tabs = tui.Tabs{ titles: ["概览", "日志", "设置"]; selected: 0 }
	tabs.Render(buf, rows[0])

	let tbl = tui.TableWidget{
		headers: ["服务", "区域", "延迟", "状态"]
		rows: [["api", "us-east", "12ms", "OK"], ["worker", "eu-west", "28ms", "OK"]]
		widths: [2, 2, 1, 1]
		selected: .Some(0)
		block: .Some(tui.Block{ title: "集群状态"; borderStyle: .Rounded; titleStyle: theme.TitleStyle() })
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

### 输入事件解码

```lin
let events = match tui.ParseInputEvents("\x1b[A\x1b[<0;10;5M".Bytes()) {
	.Ok(v) => v
	.Err(e) => return .Err(e)
}
```

## 公开 API 概览

- **错误与预算**：`TuiErrorKind`、`TuiError`、`TuiLimits`（默认 `maxWidth = 1024`、`maxHeight = 512`、`maxInputBytes = 65536`、`maxCells = 262144`）
- **几何与单元格**：`Color`（`Default`、`Ansi16`、`Index256`、`Rgb`）、`CellStyle`、`Cell`、`Rect`（`SplitHorizontal`、`SplitVertical`、`Inner`）
- **主题 Tokens**：`Theme`、`COLOR_PRIMARY`、`COLOR_ACCENT`、`COLOR_SUCCESS`、`COLOR_WARN`、`COLOR_ERROR`、`COLOR_MUTED`、`EnvNoColor`
- **双缓冲与渲染**：`ScreenBuffer`（`New`、`NewWithLimits`、`Width`、`Height`、`Clear`、`SetCell`、`GetCell`、`WriteText`、`FillRect`、`DiffAnsi`、`DiffAnsiInto`、`Clone`）、`FrameRenderer`
- **输入事件**：`KeyCode`、`KeyEvent`、`MouseKind`、`MouseEvent`、`InputEvent`、`ParseInputEvents`、`ParseInputEventsWithLimits`
- **终端与后端抽象**：`Terminal` trait（`Size`、`WriteAnsi`、`Flush`）、`MockTerminal`（`New`、`Output`、`WriteCount`、`FlushCount`、`ClearOutput`、`Resize`、`Close`）、`TerminalBackend` trait、`MemoryBackend`、`PosixSttyBackend`、`ResizeTracker`、`ParseSttySize`、`SanitizeSttyState`
- **组件**：`BorderStyle`、`Block`、`Paragraph`、`ListWidget`、`TableWidget`、`TextInput`、`Gauge`、`Tabs`、`ScrollTable`、`ModalDialog`、`SplitOrientation`、`SplitPaneLayout`、`SplitPane`
- **文本工具**：`SanitizeText`、`SanitizeCellChar`、`DisplayWidth`、`CharDisplayWidth`、`TruncateToWidth`、`WrapTextToWidth`

## 性能基准（Performance Benchmarks）

在 `Lin 0.22.0-rc.1`（`aarch64-macos`、`samples=5`、`warmup=50ms`、`time=200ms`，100% 纯安全 Lin、`0 unsafe`）下执行 `lin bench . --opt speed --samples 5 --time 200ms` 实测对比：

| 基准测试 | 基线 (`0.1.3`) | 优化后 (`0.1.4`) | 加速比 | B/op | allocs/op |
| :--- | ---: | ---: | ---: | ---: | ---: |
| `BenchRenderTableWidget100` | `81.5 us` (`427 B / 10a`) | **`9.4 us`** | **`8.67×`** | `172 B` | `4` |
| `BenchDiffScreenBuffer80x24` | `41.2 us` (`0 B / 0a`) | **`5.1 us`** | **`8.08×`** | `0 B` | `0` |
| `BenchLayoutSplitTree` | `2.1 us` (`851 B / 18a`) | **`1.3 us`** | **`1.62×`** | `624 B` | `12` |
| `BenchParseAnsiInputBurst` | `1.3 us` (`1003 B / 8a`) | **`1.0 us`** | **`1.30×`** | `711 B` | `3` |

## 已知限制（Known Limitations）

- `ScreenBuffer` 与核心 `Terminal` trait 保持 100% 纯 Lin（零 `std.ffi`）；可选的 `PosixSttyBackend` 通过 `stty` 处理 POSIX 终端 raw 模式切换与尺寸查询（`ParseSttySize`）。非 POSIX 或单线程目标（如 `wasm32-wasi`）使用 `MemoryBackend` 与 `lock_single.lin`。
- `ScreenBuffer.WriteText` 支持东亚宽字符/CJK 双宽字符与常见组合标记，但暂未实现完整 Unicode 字素簇（如 ZWJ emoji 序列）切分。
- `ParseInputEvents` 支持 SGR 鼠标协议（`CSI < b ; x ; y M/m`）；旧版 X10 / UTF-8 鼠标报告将被安全忽略。

## 本地验证

```bash
lin fmt --check .
lin check --deny-warnings .
lin test --no-cache -v .
lin test --no-cache --race -v .
lin bench . --samples 5 --time 200ms
```

## 许可证

Apache-2.0，详见 [LICENSE](LICENSE)。
