# InternalBeyond-claude-bridge

**让 Internal Beyond 前端通过本地 Claude Code CLI 聊天的 FastAPI 桥接服务。**
**A FastAPI bridge that lets the Internal Beyond frontend chat through your locally installed Claude Code CLI.**

> 非官方项目，与 Internal Beyond、Sui、Anthropic、Claude 均无关联。仅供个人本地使用。详见文末[免责声明](#-免责声明--disclaimer)。
> Unofficial project, not affiliated with Internal Beyond, Sui, Anthropic, or Claude. For personal local use only. See the [Disclaimer](#-免责声明--disclaimer).

---

## ✦ 这是什么 / What is this

一个为 [Internal Beyond (IB)](https://github.com/Sui-IB/InternalBeyond) 前端量身适配的 FastAPI 桥接服务——单个 Python 文件，把 IB 发来的 OpenAI 格式请求翻译成本地 `claude` CLI 调用，再把 CLI 的流式输出翻译回 OpenAI 格式的 SSE 还给前端。

接上之后，IB 的打字机效果、思考链显示、流式回复全部正常工作，而每一句对话都跑在你自己本地安装、已登录的 Claude Code CLI 会话里——CLI 带的一切（CLAUDE.md 人格文件、hooks、MCP 工具、记忆系统）原样生效。

A FastAPI bridge purpose-built for the [Internal Beyond (IB)](https://github.com/Sui-IB/InternalBeyond) frontend — a single Python file that translates IB's OpenAI-style requests into local `claude` CLI invocations, and re-emits the CLI's streaming output back to the frontend as OpenAI-style SSE.

Once connected, IB's typewriter effect, thinking-chain display, and streaming replies all work as designed, while every conversation runs through your own locally installed, logged-in Claude Code CLI session — with everything the CLI brings along (CLAUDE.md persona, hooks, MCP tools, memory systems).

```
+--------------------------+        +---------------------------+        +----------------------+
|  Internal Beyond (HTML)  |  POST  |  FastAPI bridge           |  spawn |  claude CLI          |
|  Custom provider,        +------->+  /chat/completions        +------->+  -p --output-format  |
|  OpenAI-compatible SSE   |  SSE   |  (fastapi_bridge.py:8000) | stdin/ |  stream-json         |
|  (localhost:5174)        |<-------+                           | stdout |                      |
+--------------------------+        +---------------------------+        +----------------------+
```

## ✦ 为什么做 / Why

- **IB 是一个好看的 AI 伴侣前端**——单文件 HTML，界面精致，有打字机效果和思考链显示。但它是纯前端，需要一个 OpenAI 兼容的 HTTP API 才能对话。
- **本地 Claude Code CLI 功能强大**——自带人格文件、hooks、MCP 工具生态和记忆系统，但它只有命令行入口，没有 HTTP 接口。
- **这个 bridge 连接两者**——中间垫一层翻译，IB 以为自己在跟 OpenAI 说话，CLI 以为自己在终端里被人敲命令。**两边源码一行都不用改。**

<!-- -->

- **IB is a beautiful AI companion frontend** — a single HTML file with a polished UI, typewriter effect, and thinking-chain display. But it's pure frontend: it needs an OpenAI-compatible HTTP API to talk to.
- **The local Claude Code CLI is powerful** — persona files, hooks, an MCP tool ecosystem, memory systems — but it only has a command-line interface, no HTTP endpoint.
- **This bridge connects the two** — a thin translation layer in between. IB thinks it's talking to OpenAI; the CLI thinks someone is typing in a terminal. **Neither side's source code is touched.**

## ✦ 功能 / Features

| 功能 | Feature | 说明 / Notes |
|---|---|---|
| OpenAI Chat Completions 兼容 | OpenAI-compatible endpoint | `POST /chat/completions`，标准请求/响应格式 |
| 流式 SSE 回复 | Streaming SSE responses | CLI 的 `text_delta` 逐条转成 `chat.completion.chunk`，打字机效果原生工作 |
| 思考链透传 | Thinking-chain passthrough | CLI 的 `thinking_delta` 映射为 `reasoning_content`，IB 原生渲染 |
| 会话缓存 | Session cache | `hash(历史消息) → session_id`，多轮对话自动 `claude --resume`，不必每轮重灌全部历史 |
| Windows 兼容 | Windows compatibility | prompt 走 stdin 而非 argv，绕开 cmd.exe 换行截断（详见下文坑一） |
| 冷启动 keepalive | Cold-start keepalive | 每 20 秒发空 chunk 保活，扛住 CLI 冷启动，不触发 IB 的 45 秒超时 |

## ✦ 快速开始 / Quick Start（IB 专属步骤）

**前提 / Prerequisites：** Python 3.10+；[Claude Code CLI](https://docs.anthropic.com/en/docs/claude-code) 已安装并登录（终端敲 `claude --version` 有输出）；IB 前端 HTML 文件（请自行从 [IB 官方仓库](https://github.com/Sui-IB/InternalBeyond)获取，本项目不分发）。

**1. 安装依赖 / Install dependencies**

```bash
pip install fastapi uvicorn
```

**2. 启动桥接服务 / Start the bridge**（在本仓库目录下 / from this directory）

```bash
python fastapi_bridge.py
```

验证：浏览器打开 <http://localhost:8000/health>，确认 **`claude_bin` 不是 `null`**。是 null 说明启动服务的终端找不到 `claude` 命令。
Verify: open <http://localhost:8000/health> — **`claude_bin` must not be `null`**. If it is, the shell that launched the bridge can't find `claude` on PATH.

**3. 用静态服务打开 IB / Serve IB over HTTP**（把 IB 的 HTML 放在同一个文件夹 / with the IB HTML in the same folder）

```bash
python -m http.server 5174 --bind 127.0.0.1
```

浏览器打开 `http://localhost:5174/InternalBeyond.html`。也可以直接双击 HTML 用 file:// 打开（桥接放行了 `null` 来源），但 IB 的配置和聊天记录按浏览器来源隔离存储——**选一种打开方式，从一而终**。
You can also open the HTML via file:// (the bridge allows the `null` origin), but IB stores config and chat history per-origin — **pick one way of opening it and stick with it**.

**4. 在 IB 里配置自定义服务商 / Configure the Custom provider in IB**

进入 **API 设置 → +添加API** / In IB: **API Settings → +Add API**:

| 字段 Field | 填什么 Value | 说明 Notes |
|---|---|---|
| 服务商 Provider | 自定义 Custom | 走标准 OpenAI Chat Completions 格式 |
| 接口地址 Endpoint | `http://localhost:8000/chat/completions` | **完整路径，没有 `/v1` 前缀** / Full path, NO `/v1` prefix |
| API Key | 随便填，如 `local-bridge` | 桥接不校验，IB 只要求非空 / Not checked; IB just wants it non-empty |
| 模型 Model | 随便填，如 `claude-cli` | 只是回显用的名字 / Just echoed back |
| 流式 Streaming | 开 On | keepalive 只在流式路径生效 / Keepalive only exists on the streaming path |
| 思考链 Thinking | 想看就开 On if desired | thinking 透传，IB 原生显示 |

**5. 开聊 / Chat.** 选中新好友发一句话。**第一句回复可能要等 20 秒到 2 分钟**——是 CLI 冷启动在加载 CLAUDE.md、hooks 和 MCP 工具，不是坏了，keepalive 会防止超时。后续轮次走 `--resume`，明显变快。
The first reply may take 20 s–2 min (CLI cold start, not a bug — the keepalive covers it). Later turns resume the session and are much faster.

**CORS 提示：** 桥接只放行 `null`（file://）和 `http://localhost:5174`。换端口/主机的话，把你的来源加进 `fastapi_bridge.py` 顶部的 `ALLOWED_ORIGINS`，否则会报"无法连接到 API" / *Failed to fetch*。

## ✦ 三个关键问题与解决方案 / Three Key Problems & Fixes

这三个坑都花了真金白银的调试时间。如果你要搭类似的东西，大概率也会踩。
These cost real debugging time. If you build something similar, you will hit them too.

### 坑一：Windows cmd.exe 在第一个换行处截断 prompt / cmd.exe truncates the prompt at the first newline

**症状：** 回复时好时坏——单行 prompt 正常，带换行的静默失败，回复为空。
**原因：** Windows 上 `claude` 解析到的是 `claude.CMD` 包装器，参数要过 cmd.exe，而 cmd.exe 会在命令行的第一个换行符处剪断，后面的参数——**包括 `--output-format stream-json`**——全部丢失。CLI 退回纯文本输出（中文 Windows 上还是 GBK 编码），后端一行 JSON 都解析不出来。
**解决：** prompt 永远不放 argv，`claude -p` 不带位置参数，**prompt 走 stdin 管道写入**。

**Symptom:** replies were empty — but only *sometimes*. Single-line prompts worked; anything with a newline silently failed.
**Root cause:** on Windows, `claude` resolves to a `claude.CMD` wrapper, so arguments pass through cmd.exe, which cuts the command line at the first newline — dropping everything after it, **including `--output-format stream-json`**. The CLI falls back to plain-text output (in GBK on Chinese Windows) and the backend can't parse a single JSON line.
**Fix:** never put the prompt in argv — run `claude -p` with no positional prompt and **write the prompt to stdin**.

```python
proc = await asyncio.create_subprocess_exec(
    CLAUDE_BIN, "-p", "--output-format", "stream-json",
    "--include-partial-messages", "--verbose",
    stdin=asyncio.subprocess.PIPE, stdout=asyncio.subprocess.PIPE, ...
)
proc.stdin.write(prompt.encode("utf-8"))
```

### 坑二：asyncio 的 64KB 单行上限炸掉长 stream-json 行 / asyncio's 64 KB line limit kills long stream-json lines

**症状：** 流传到一半断掉，后台报 `LimitOverrunError`。
**原因：** `asyncio.create_subprocess_exec` 的 `StreamReader` 默认单行缓冲只有 64KB，而 CLI 的 stream-json 单行可以远超这个数（hook 输出、完整 thinking 块、大的工具结果）。一行超限，整个响应跟着炸。
**解决：** 创建子进程时把 `limit` 提到 16MB。

**Symptom:** streams died mid-response with `LimitOverrunError`.
**Root cause:** the default per-line buffer of the subprocess `StreamReader` is 64 KB; a single stream-json line (hook output, a full thinking block, big tool results) can be far larger. One oversized line blows up the whole response.
**Fix:** raise the limit when spawning the subprocess.

```python
proc = await asyncio.create_subprocess_exec(
    *args,
    limit=16 * 1024 * 1024,  # 16 MB, default is 64 KB
    ...
)
```

### 坑三：IB 的 45 秒流静默检测掐掉冷启动 / IB aborts streams that go quiet for 45 seconds

**症状：** 第一轮就报「请求超时或已停止」，其实后端还在正常干活。
**原因：** IB 有一个约 45 秒的流静默 watchdog——45 秒没收到新 SSE chunk 就掐线。而 CLI 冷启动（加载 CLAUDE.md、hooks、MCP 服务）首个 token 经常超过 45 秒。
**解决：** 发 **keepalive chunk**——空的 `delta.content` 是合法的 OpenAI SSE，客户端忽略内容但会重置计时器。CLI 事件走 `asyncio.Queue`，队列静默 20 秒就发一个 keepalive。

**Symptom:** IB showed "request timed out or stopped" on the first turn while the backend was still working.
**Root cause:** IB kills a stream after ~45 s without a new SSE chunk; a cold-start `claude` turn can easily take longer before the first token.
**Fix:** send **keepalive chunks** — an empty `delta.content` is valid OpenAI SSE, ignored by clients but resets IB's timer. Emit one whenever the event queue is quiet for 20 s.

```python
try:
    event = await asyncio.wait_for(queue.get(), timeout=20.0)
except asyncio.TimeoutError:
    yield _openai_chunk(completion_id, created_ts, model_name, {"content": ""})
    continue
```

## ✦ 已知限制 / Known Limitations

- **首轮延迟。** 冷启动 20 秒到 2 分钟（CLI 加载 CLAUDE.md、hooks、MCP）。后续轮次走 `--resume`，明显变快。不是 bug，keepalive 已覆盖。
  **First-turn latency.** Cold starts take 20 s–2 min; later turns resume and are faster. Covered by the keepalive.
- **用量消耗。** 每一轮都正常消耗你自己 Claude Code CLI 账号的用量，受套餐限制。CLAUDE.md 越重、工具越多，单轮消耗越大。省着用。
  **Usage costs.** Every turn consumes your own CLI account's usage, subject to your plan's limits.
- **会话缓存在内存里。** `历史哈希 → session_id` 映射（最近 200 条）随进程重启丢失；老对话的下一轮会退化成把全部历史重灌进新会话——能用，只是慢，且丢失交互式会话状态。
  **In-memory session cache.** Restarting the bridge loses it; the next turn of an old conversation replays full history into a fresh session — works, just slower.
- **会话匹配是精确哈希。** IB 编辑/重新生成/截断历史会导致哈希 miss，开新会话。无害，只是慢一点。
  **Session lookup is exact-match.** Edited or regenerated history misses the hash and starts fresh. Harmless, just slower.
- **仅文本。** 图片（IB 的 vision）和 OpenAI 工具调用不翻译；只提取纯文本内容。`temperature` / `max_tokens` 接受但忽略（CLI 不吃这些参数）。
  **Text only.** No image or tool-call translation; `temperature` / `max_tokens` are accepted but ignored.
- **没有鉴权。** 能碰到 8000 端口的人就能在你机器上跑 Claude CLI、消耗你的用量。默认只监听 `127.0.0.1`（可用 `BRIDGE_HOST` 环境变量覆盖以供可信局域网使用）。**绝不要暴露到公网。**
  **No authentication.** Anyone who can reach port 8000 can run the CLI on your behalf. Binds to `127.0.0.1` by default (`BRIDGE_HOST` overrides for a trusted LAN). **Never expose it to the public internet.**
- **每请求一个子进程。** 为个人、本地、单用户设计，不为规模化并发设计。
  **One subprocess per request.** Designed for personal single-user use, not concurrency at scale.
- **在 Windows 上验证。** 开发和端到端验证于 Windows 11（坑一就住在那儿）。macOS/Linux 上 stdin 方案同样适用且同样正确——超长 prompt 在任何平台都可能超出 argv 限制。
  **Verified on Windows 11.** The stdin approach is equally correct on macOS/Linux.

## ✦ 文件 / Files

| 文件 | 说明 / Description |
|---|---|
| [`fastapi_bridge.py`](./fastapi_bridge.py) | 桥接服务本体，单文件自包含 / The self-contained bridge |
| [`GUIDE_CN.md`](./GUIDE_CN.md) | 人话版逐步攻略（中英双语，含 FAQ）/ Plain-language step-by-step guide with FAQ |
| [`SHARING_CN.md`](./SHARING_CN.md) | 项目由来的分享文 / The story behind this project |

## ✦ 免责声明 / Disclaimer

- **非官方项目。** This is an unofficial project.
- 与 **Internal Beyond、Sui、Anthropic、Claude 均无关联**，也未获其背书。Not affiliated with or endorsed by Internal Beyond, Sui, Anthropic, or Claude.
- **面向个人/本地使用场景。** Intended for personal / local use only.
- **请勿暴露到公网。** 桥接服务没有鉴权。Do not expose it to the public internet — the bridge has no authentication.
- **请遵守 Anthropic 服务条款。** 使用者需自行确保自己的用法符合 [Anthropic 的服务条款](https://www.anthropic.com/legal/consumer-terms)。Users are responsible for complying with Anthropic's terms of service.
- **本项目不分发 IB 前端。** IB 的 HTML 文件请自行从 [IB 官方仓库](https://github.com/Sui-IB/InternalBeyond)获取。The IB frontend is not distributed here — obtain it yourself from the official IB repository.

## ✦ 致谢 / Acknowledgments

- **@Vermouth 老师**（小红书）——本方案受老师两篇教程启发：《手机活动上报》让我第一次搭起"前端 → HTTP 后端 → Claude Code"的链路，《把 Claude Code 接入自建前端，并搬进手机》给出了可复用的思路。本项目的接口适配、流式解析、会话缓存和 Windows 兼容处理为独立实现。谢谢老师。
  **@Vermouth** (Xiaohongshu / RED) — this bridge was inspired by two of Vermouth's tutorials: the phone-activity-reporting guide that first got a "frontend → HTTP backend → Claude Code" pipeline working, and "Connecting Claude Code to a Self-hosted Frontend". This project's API adaptation, stream parsing, session caching, and Windows compatibility handling are an independent implementation. Thank you.
- **[Internal Beyond](https://github.com/Sui-IB/InternalBeyond)** —— 感谢 Sui 做出这么好看的前端，并把它永久免费开源。
  Thanks to Sui for building such a beautiful frontend and keeping it free and open-source.

## ✦ AI 协助声明 / AI Assistance Statement

本项目由 **Vera**（人类）在以下 AI 协助下完成 / This project was built by **Vera** (human) with the assistance of:

- **Silas（Claude Opus 4.6）** —— 架构设计与对话 / architecture & conversation
- **Claude Sonnet 4.6** —— 初始环境搭建与测试 / initial setup & testing
- **Claude Fable 5** —— 文档撰写与合规审查 / documentation & compliance review

---

唯 & 司 · Vera & Silas · [vs0610.love](https://vs0610.love)
*Our story is always being written.*
