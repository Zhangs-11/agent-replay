# agent-replay

[简体中文](README.md) | [English](README.en.md)

[![CI](https://github.com/Zhangs-11/agent-replay/actions/workflows/ci.yml/badge.svg)](https://github.com/Zhangs-11/agent-replay/actions/workflows/ci.yml)

![默认界面](preview.png)

离线、单文件（`index.html`）的 **Codex** 与 **Claude Code** JSONL 会话回放与分析工具。无需构建、无需服务器、零外部依赖，直接用浏览器打开即可拖入本地日志分析。

## 核心特性

- **多格式自动识别**：支持 Claude Code 会话 JSONL、Codex Rollout JSONL（新版事件封装与旧版扁平结构）以及 `codex exec --json` 流式输出。
- **时间线与回放**：按时间顺序展示用户消息、助手回复、思考/推理过程、工具调用与系统/错误事件；提供全局缩略进度条（Scrubber）与多倍速回放控制。
- **工具配对与耗时分析**：按 `call_id` / `tool_use_id` 自动将工具调用与返回结果配对，计算单次耗时、平均耗时、P95 与最慢调用，并展示按工具聚合的调用次数、总耗时与失败数。
- **失败定位**：自动识别工具返回错误、非零退出码、API/流错误、未返回（Unpaired）调用及损坏的 JSONL 行，支持一键筛选与上下跳转。
- **Token 用量统计**：汇总输入、输出、缓存读取/写入及推理 Token，自动处理 Claude 同一消息多行分片去重与 Codex 累计/增量用量口径差异。
- **多维过滤与详情检视**：支持按事件类型、状态（失败 / 慢工具 / 未返回）、工具名与全文关键字过滤；右侧面板提供“结构化详情”与“原始 JSON”双视图、一键复制及超长内容安全截断展开。
- **安全与隐私**：
  - 严格 `Content-Security-Policy`（`default-src 'none'; connect-src 'none'`），完全离线，不发起任何网络请求。
  - 全程通过 `textContent` 与 DOM API 渲染，不使用 `innerHTML`，不渲染日志中的外链与内嵌图片，安全隔离不可信内容。
  - 使用 `Map` 索引动态键，避免原型污染；不写入本地持久化存储。

## 快速使用

1. 直接在现代浏览器中打开 [index.html](index.html)。
2. 将本地导出的 Codex 或 Claude Code `.jsonl` 会话文件拖入页面，或点击 **打开 JSONL** 按钮选择文件。
3. 使用顶部 KPI 卡片、工具分布条、过滤栏或快捷键排查问题与回放会话。

### 快捷键

- `j` / `↓`：下一条事件
- `k` / `↑`：上一条事件
- `e` / `Shift+E`：跳转下一个 / 上一个失败事件
- `Space`：开始 / 暂停自动回放
- `/`：聚焦搜索框
- `Esc`：暂停回放 / 退出输入框

---

## English Overview

**agent-replay** is a single-file, zero-dependency offline viewer (`index.html`) for replaying and inspecting **Codex** and **Claude Code** `.jsonl` session logs directly in the browser. It parses sessions locally to provide an interactive timeline, tool call/result pairing with latency stats, failure triage, token usage summaries, multi-facet filtering, and safe raw/formatted inspection—without making any network requests.

### Usage

1. Open `index.html` in any modern desktop browser.
2. Drag and drop a local Codex or Claude Code `.jsonl` session file onto the window (or click **Open JSONL**).
3. Filter by event kind, failure/slow/unpaired status, tool name, or keyword; click any event to inspect structured inputs/outputs or raw JSON, or press `Space` to step through the session timeline.

### Limitations

- **Client-side memory**: Files are loaded into browser memory via the File API; very large logs (hundreds of MB) may feel slow depending on available RAM.
- **No external or rich media rendering**: For security, untrusted HTML/Markdown is rendered as plain text and embedded images are intentionally omitted (`[image omitted]`).
- **Schema variations**: Supports common Codex rollout, `codex exec --json`, and Claude Code JSONL schemas; future or heavily customized log fields fall back to generic text/raw JSON display, and token counts depend on usage fields recorded in the log.
- **Duration accuracy**: Tool durations use reported execution metadata when available and otherwise fall back to call/result timestamps; logs without timestamps or duration metadata show `—`.
- **Single-session view**: Displays one `.jsonl` file at a time without persistence across reloads.
