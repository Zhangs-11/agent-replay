# agent-replay

[简体中文](README.md) | [English](README.en.md)

[![CI](https://github.com/Zhangs-11/agent-replay/actions/workflows/ci.yml/badge.svg)](https://github.com/Zhangs-11/agent-replay/actions/workflows/ci.yml)

![Default Interface](preview.png)

Single-file (`index.html`), zero-dependency offline session replay & trajectory inspector for **Codex** and **Claude Code** `.jsonl` logs. No build step, no backend server, and zero network requests—just open in any modern browser and drop a local log file.

## Features

- **Multi-format auto-detection**: Supports Claude Code JSONL, Codex Rollout JSONL (both wrapped & flat schemas), and `codex exec --json` streams.
- **Interactive timeline & playback**: Step through user prompts, assistant messages, reasoning blocks, tool calls, and errors with a global scrubber and variable-speed playback.
- **Tool pairing & latency metrics**: Pairs calls with results by `call_id` / `tool_use_id` to compute per-call, mean, P95, and slowest tool durations plus per-tool failure counts.
- **Failure triage**: Highlights tool errors, non-zero exit codes, API/stream errors, unpaired calls, and malformed JSONL lines with one-click navigation.
- **Token usage breakdown**: Aggregates input, output, cache read/write, and reasoning tokens while normalizing Claude multi-chunk deduplication and Codex cumulative/delta semantics.
- **Offline security & privacy**:
  - Strict `Content-Security-Policy` (`default-src 'none'; connect-src 'none'`) guarantees zero outbound requests.
  - Pure `textContent` & DOM API rendering—zero `innerHTML`, zero external image loads, and `Map`-indexed keys to prevent prototype pollution.

## Usage

1. Open [index.html](index.html) directly in a modern desktop browser.
2. Drag and drop a local Codex or Claude Code `.jsonl` session file (or click **Open JSONL**).
3. Filter by event kind, failure/slow/unpaired status, tool name, or keyword; use `j`/`k` to step, `e`/`Shift+E` to jump across failures, `Space` to play/pause, and `/` to search.

## Limitations

- Files are loaded into browser memory via the File API; logs of hundreds of MB depend on available RAM.
- Untrusted HTML/Markdown is rendered as plain text and embedded images are omitted (`[image omitted]`) for safety.
- Displays one `.jsonl` session at a time with no browser storage persistence.
