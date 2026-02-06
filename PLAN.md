# md-cli 实现方案

## 项目目标

终端 Markdown 渲染与预览工具，支持语法高亮、表格绘制、交互式分页浏览。

## 依赖选型

| 用途 | crate | 理由 |
|------|-------|------|
| Markdown 解析 | `pulldown-cmark` | Rust 生态最成熟的 CommonMark 解析器 |
| CLI 参数 | `clap` (derive feature) | 标准选择，derive 宏写法简洁 |
| 终端样式 | `crossterm` | 跨平台终端控制，无外部 C 依赖 |
| 语法高亮 | `syntect` | 支持 Sublime Text 语法定义，语言覆盖面广 |
| 终端宽度检测 | `terminal_size` | 轻量，用于自适应排版 |

## 模块拆分

```
src/
├── main.rs          — 入口，组装各模块
├── cli.rs           — 命令行参数定义与解析
├── parser.rs        — Markdown 解析，输出事件流
├── renderer.rs      — 核心：将事件流转为终端 styled 文本
├── highlight.rs     — 代码块语法高亮
└── pager.rs         — 交互式分页浏览（滚动、键盘控制）
```

---

## 模块 1: `cli.rs`

**职责**: 定义和解析所有命令行参数。

**对外接口**:

```rust
pub struct Args {
    pub file: PathBuf,         // 要渲染的 .md 文件路径
    pub theme: Option<String>, // 颜色主题 (dark/light)
    pub pager: bool,           // 是否启用分页模式
    pub width: Option<u16>,    // 手动指定渲染宽度
}

pub fn parse() -> Args;
```

**实现要点**:
- 使用 `clap` derive 宏定义参数
- `file` 为位置参数 (positional)，必填
- `--theme` 默认 `dark`
- `--pager` / `-p` 为开关
- `--width` / `-w` 可选，未指定时运行时通过 `terminal_size` 自动检测

**依赖**: `clap`

---

## 模块 2: `parser.rs`

**职责**: 读取 Markdown 文本，用 `pulldown-cmark` 产出事件流。

**对外接口**:

```rust
pub fn parse(content: &str) -> Vec<pulldown_cmark::Event<'_>>;
```

**实现要点**:
- 开启扩展: Tables, Strikethrough, TaskLists, Footnotes
- 这层较薄，主要隔离解析库细节，方便后续替换

**依赖**: `pulldown-cmark`

---

## 模块 3: `renderer.rs` (核心)

**职责**: 消费 Markdown 事件流，输出带 ANSI 转义的终端文本。

**对外接口**:

```rust
pub struct Renderer {
    width: u16,
    theme: Theme,
}

impl Renderer {
    pub fn new(width: Option<u16>, theme: Option<String>) -> Self;
    pub fn render(&self, events: &[pulldown_cmark::Event<'_>]) -> String;
}
```

**渲染规则**:

| Markdown 元素 | 终端表现 |
|---------------|---------|
| `# H1` | 粗体 + 高亮色 + 下划线 |
| `## H2` ~ `###### H6` | 粗体 + 递减亮度/不同颜色 |
| `**bold**` | ANSI bold |
| `*italic*` | ANSI italic |
| `` `inline code` `` | 反色/灰底 |
| fenced code block | 委托 `highlight.rs`，外框用 box drawing |
| `> blockquote` | 左侧竖线 `│` + 缩进 + 暗色文字 |
| `- list` | 缩进 + bullet `•`，嵌套递增缩进 |
| `1. list` | 缩进 + 数字序号 |
| `---` | 全宽横线 `─` 填充 |
| `[text](url)` | 蓝色下划线文字 + OSC 8 超链接转义 |
| `![alt](url)` | `[Image: alt]` 占位显示 |
| Table | Unicode box drawing `┌─┬─┐ │ │ │ └─┴─┘` |
| `- [x]` / `- [ ]` | `☑` / `☐` + 文字 |

**实现要点**:
- 用状态机遍历事件流
- 维护 style stack（进入粗体/斜体时 push，离开时 pop）
- 维护缩进 stack（列表嵌套）
- 表格需先收集所有行，计算列宽后再一次性输出
- 使用 `crossterm::style` 生成 ANSI 转义序列
- 自动按 `width` 做 word wrap

**依赖**: `crossterm`, `terminal_size`

---

## 模块 4: `highlight.rs`

**职责**: 对 fenced code block 内容做语法着色。

**对外接口**:

```rust
pub fn highlight(code: &str, language: &str, theme_name: &str) -> String;
```

**实现要点**:
- 使用 `syntect` 加载内置语法集和主题
- 主题映射: `"dark"` → `base16-ocean.dark`, `"light"` → `base16-ocean.light`
- 无法识别的语言回退为纯文本（不着色，仅保留代码块边框）
- 输出带 ANSI 转义的字符串，由 `renderer.rs` 直接嵌入

**依赖**: `syntect`

---

## 模块 5: `pager.rs`

**职责**: 提供类似 `less` 的交互式分页浏览。

**对外接口**:

```rust
pub fn run(content: &str) -> anyhow::Result<()>;
```

**交互键位**:

| 按键 | 动作 |
|------|------|
| `j` / `↓` | 下滚一行 |
| `k` / `↑` | 上滚一行 |
| `d` / `Page Down` | 下滚半页 |
| `u` / `Page Up` | 上滚半页 |
| `g` | 跳到顶部 |
| `G` | 跳到底部 |
| `q` / `Esc` | 退出 |

**实现要点**:
- `crossterm` 进入 raw mode + alternate screen
- 将 content 按行分割，维护 `scroll_offset`
- 每次按键后重绘可视区域
- 底部状态栏显示当前位置百分比
- 退出时恢复终端状态（alternate screen + cooked mode）

**依赖**: `crossterm`

---

## 模块 6: `main.rs`

**职责**: 入口，串联所有模块。

```rust
fn main() -> anyhow::Result<()> {
    let args = cli::parse();
    let content = std::fs::read_to_string(&args.file)?;
    let events = parser::parse(&content);
    let renderer = renderer::Renderer::new(args.width, args.theme);
    let output = renderer.render(&events);

    if args.pager {
        pager::run(&output)?;
    } else {
        print!("{output}");
    }
    Ok(())
}
```

**依赖**: `anyhow` (错误处理)

---

## Cargo.toml 依赖清单

```toml
[dependencies]
clap = { version = "4", features = ["derive"] }
pulldown-cmark = "0.10"
crossterm = "0.27"
syntect = "5"
terminal_size = "0.3"
anyhow = "1"
```

---

## 开发阶段

| 阶段 | 内容 | 验收标准 |
|------|------|---------|
| **P1** | 项目初始化 + `cli.rs` + `parser.rs` + `main.rs` 骨架 | `cargo run -- test.md` 能读取文件并打印解析事件流 |
| **P2** | `renderer.rs` 基础元素 | 标题、粗体、斜体、列表、分割线、引用块、inline code 正确渲染 |
| **P3** | `highlight.rs` + renderer 代码块集成 | fenced code block 带语法高亮输出 |
| **P4** | `renderer.rs` 高级元素 | 表格 (box drawing)、链接 (OSC 8)、任务列表正确渲染 |
| **P5** | `pager.rs` | `cargo run -- -p test.md` 进入交互式浏览，键盘操作正常 |
| **P6** | 测试 + 质量 | 集成测试覆盖主要场景，`cargo clippy` 无警告，`cargo fmt` 通过 |

## 并行开发说明

以下模块可以并行开发（互相无依赖）:

- **`cli.rs`** — 独立模块，无内部依赖
- **`parser.rs`** — 独立模块，仅依赖 `pulldown-cmark`
- **`highlight.rs`** — 独立模块，仅依赖 `syntect`
- **`pager.rs`** — 独立模块，仅依赖 `crossterm`

以下模块需要在上述模块完成后开发:

- **`renderer.rs`** — 依赖 `parser.rs` 的事件类型定义和 `highlight.rs` 的接口
- **`main.rs`** — 依赖所有其他模块

建议并行策略: 先同时开发 `cli.rs` + `parser.rs` + `highlight.rs` + `pager.rs`，再开发 `renderer.rs`，最后组装 `main.rs`。
