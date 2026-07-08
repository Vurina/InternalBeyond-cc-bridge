# 人话版攻略：让 Internal Beyond 通过本地 Claude Code CLI 聊天（个人本地使用）
# Plain-Language Guide: Chat with Internal Beyond via Your Locally Installed Claude Code CLI (Personal Local Use)

> **免责声明 / Disclaimer:** 本项目是非官方的个人桥接工具，与 Internal Beyond、Sui、Anthropic、Claude 均无关联，也未获其背书。面向个人/本地使用场景设计，请勿暴露到公网。使用者需自行确保符合 Anthropic 服务条款。
> This project is an unofficial personal bridge and is not affiliated with or endorsed by Internal Beyond, Sui, Anthropic, or Claude. It is intended for personal/local use. Do not expose to the public internet. Users are responsible for complying with Anthropic's terms of service.

> 适合谁 / Who this is for：你本地装好并登录了 Claude Code CLI，想在自己的电脑上用 Internal Beyond 这种好看的前端跟它聊天。个人本地使用，通过本地 Claude Code CLI。
> You have the Claude Code CLI installed and logged in locally, and want to chat through the Internal Beyond frontend on your own machine — for personal local use with your own Claude Code CLI session.

## 原理一句话 / The Idea in One Sentence

IB 只会说 OpenAI 协议，Claude CLI 只有命令行入口。我们在中间放一个小小的 FastAPI 服务当翻译官：前端发 OpenAI 格式的请求，后端拉起 `claude -p` 子进程干活，再把输出翻译成 OpenAI 格式的流吐回去。两边源码都不用改。

IB only speaks the OpenAI protocol; the Claude CLI only has a command-line interface. We put a tiny FastAPI service in between as a translator: the frontend sends OpenAI-style requests, the backend spawns a `claude -p` subprocess, and re-emits its output as an OpenAI-style stream. Neither side's source code is touched.

```
IB (浏览器/browser) --OpenAI POST--> FastAPI bridge (:8000) --stdin/stdout--> claude CLI
                    <--SSE chunks--                        <--stream-json--
```

---

## 第零步：确认前提 / Step 0: Prerequisites

需要三样东西 / You need three things:

1. **Python 3.10+**。终端敲 `python --version` 确认。
2. **Claude Code CLI，已登录**。终端敲 `claude --version` 有输出、随便问它一句能回答，就算通过。这一步是整个方案的地基——桥接服务本质上就是替你敲 `claude` 命令，CLI 不能用则一切免谈。
   The bridge essentially types `claude` commands for you — if the CLI doesn't work in your terminal, nothing else will.
3. **IB 的 HTML 文件 + 桥接脚本 `fastapi_bridge.py`**，放在同一个文件夹里。IB 前端请自行从 [IB 官方仓库](https://github.com/Sui-IB/InternalBeyond) 获取，本项目不分发它。
   Download the IB frontend yourself from the [official IB repository](https://github.com/Sui-IB/InternalBeyond) — this project does not distribute it.

## 第一步：装依赖 / Step 1: Install Dependencies

```bash
pip install fastapi uvicorn
```

为什么只有两个包：桥接服务刻意写成单文件、零花哨依赖，FastAPI 负责收HTTP请求，uvicorn 负责当服务器。
Why only two packages: the bridge is deliberately a single file with minimal dependencies — FastAPI handles HTTP, uvicorn runs the server.

## 第二步：启动桥接服务 / Step 2: Start the Bridge

在放脚本的文件夹里 / From the folder containing the script:

```bash
python fastapi_bridge.py
```

它会监听 8000 端口。验证：浏览器打开 `http://localhost:8000/health`，看到一段JSON，**确认 `claude_bin` 不是 null**。是 null 就说明启动这个服务的终端里找不到 `claude` 命令——回去检查第零步，或者换一个能敲通 `claude` 的终端重新启动。

It listens on port 8000. Verify by opening `http://localhost:8000/health` — **`claude_bin` must not be null**. If it is, the terminal that launched the bridge can't find the `claude` command on PATH.

为什么要有这个健康检查：CLI 找不到是最常见的失败原因，与其聊天时报一堆看不懂的错，不如启动时就看一眼。
Why the health check matters: a missing CLI is the #1 failure mode — better to catch it now than debug cryptic chat errors later.

## 第三步：起一个静态服务打开 IB / Step 3: Serve IB over HTTP

```bash
python -m http.server 5174 --bind 127.0.0.1
```

然后浏览器打开 `http://localhost:5174/InternalBeyond.html`。

为什么不直接双击HTML：直接双击（file:// 方式）其实也能用，桥接服务专门放行了这种来源。但浏览器的 IndexedDB 存储是**按来源隔离**的——你的API配置、聊天记录都存在里面。今天用 file:// 打开、明天用 localhost 打开，就会发现配置和历史"消失"了（其实是存在另一个抽屉里）。所以：**选一种打开方式，然后从一而终**。

Why not just double-click the HTML: file:// works too (the bridge allows the `null` origin), but the browser's IndexedDB storage is **per-origin** — your provider config and chat history live there. Open via file:// today and localhost tomorrow, and everything seems "gone" (it's in the other drawer). **Pick one way of opening IB and stick with it.**

## 第四步：在 IB 里配置自定义服务商 / Step 4: Configure the Custom Provider in IB

进入 IB 的 **API设置** 页面，点 **+添加API**，会弹出一个表单。逐项填 / In IB, open **API Settings**, click **+Add API**, and fill in the form:

| 字段 Field | 填什么 Value | 为什么 Why |
|---|---|---|
| 服务商 Provider | 自定义 Custom | 走标准 OpenAI Chat Completions 格式 |
| 接口地址 Endpoint | `http://localhost:8000/chat/completions` | **完整路径**，注意没有 `/v1` 前缀 / Full path, note: NO `/v1` prefix |
| API Key | 随便填个占位符，比如 `local-bridge` | 桥接服务不校验；IB 只要求非空 / The bridge doesn't check it; IB just wants it non-empty |
| 模型 Model | 随便填，比如 `claude-cli` | 只是回显用的名字 / Just echoed back in responses |
| 流式 Streaming | 开 On | 心跳保活只在流式路径生效 / Keepalive only exists on the streaming path |
| 思考链 Thinking | 想看就开 On if desired | CLI 的 thinking 会被翻译成 `reasoning_content`，IB 原生显示 |

保存后，聊天页面的好友列表里就会出现这个新配置。配置存在浏览器里，下次不用重填。

Save. The new provider appears in the friend list on the Chat page. Config persists in the browser.

## 第五步：开聊 / Step 5: Chat

选中新好友，发一句话。**第一句回复可能要等 20 秒到 2 分钟**——这不是坏了，是 CLI 冷启动在加载它的人格文件（CLAUDE.md）、hooks 和 MCP 工具。桥接服务会持续发心跳防止前端超时，耐心等。后续轮次会通过 `claude --resume` 复用会话，明显变快。

The **first reply may take 20 seconds to 2 minutes** — that's the CLI cold-starting (loading CLAUDE.md, hooks, MCP servers), not a bug. The bridge sends keepalives so the frontend won't time out. Later turns reuse the session via `claude --resume` and are much faster.

---

## 常见问题 / FAQ

**Q: 提示"无法连接到API" / "Failed to fetch"？**
A: 九成是 CORS。桥接服务只放行 file:// 和 `localhost:5174` 两种来源。如果你用了别的端口或从局域网其他设备访问，去 `fastapi_bridge.py` 顶部的 `ALLOWED_ORIGINS` 列表里把你的来源加进去，重启服务。（局域网访问还需要把 `BRIDGE_HOST` 环境变量设成局域网可达的地址——默认只监听 `127.0.0.1`。）
Nine times out of ten it's CORS. Add your origin to `ALLOWED_ORIGINS` at the top of `fastapi_bridge.py` and restart. (LAN access also requires setting the `BRIDGE_HOST` env var — the default bind is `127.0.0.1` only.)

**Q: 回复是空的，或者时好时坏？**
A: 如果你自己改了代码，检查 prompt 是不是被放进了命令行参数——Windows 上 `claude` 是 .CMD 包装器，cmd.exe 会在第一个换行处截断参数，后面的 `--output-format` 全丢。**prompt 必须走 stdin**，仓库里的版本已经这么做了。
If you modified the code: the prompt must go via **stdin**, never argv. On Windows, cmd.exe truncates arguments at the first newline. The shipped version already does this correctly.

**Q: 流传到一半断了，后台报 LimitOverrunError？**
A: asyncio 默认单行 64KB 缓冲，CLI 的 stream-json 单行可以远超这个数。仓库版本已把 `limit` 提到 16MB；自己改代码时别丢了这个参数。
Raise the subprocess pipe `limit` to 16 MB (already done in the shipped version).

**Q: 第一轮就报"请求超时或已停止"？**
A: IB 有45秒流静默检测。桥接服务每20秒发一个空chunk保活。如果你还是超时，确认走的是流式（Streaming 开着），非流式路径没有保活。
IB aborts streams silent for 45 s. The bridge sends an empty chunk every 20 s — but only on the streaming path, so keep Streaming ON.

**Q: 重启桥接服务后，老对话怎么变慢了？**
A: "历史哈希 → claude 会话ID" 的映射存在内存里，重启就没了。老对话的下一轮会退化成把全部历史重新灌给一个新会话——能用，只是慢一点。
The session cache is in-memory; after a restart, the next turn of an old conversation replays full history into a fresh session. Works, just slower.

**Q: 能发图片吗？能调 temperature 吗？**
A: 不能。只翻译纯文本；`temperature`/`max_tokens` 会被接受但忽略（CLI 不吃这些参数）。
Text only. `temperature`/`max_tokens` are accepted but ignored (the CLI doesn't take them).

**Q: 能不能开到公网让朋友一起用？**
A: **千万别。** 桥接服务没有任何鉴权，能碰到8000端口的人就等于能在你机器上跑 Claude CLI、消耗你账号的用量。所以默认只监听本机 `127.0.0.1`（需要局域网访问时用 `BRIDGE_HOST` 环境变量覆盖）。本项目面向个人本地使用，只放本机或可信局域网，绝不要暴露到公网。
**No.** There is zero authentication — anyone who can reach port 8000 can run the Claude CLI on your machine and consume your account's usage. That's why it binds to `127.0.0.1` by default (set `BRIDGE_HOST` to override for a trusted LAN). This is intended for personal, local use: localhost / trusted LAN, never the public internet.

**Q: 花钱吗？**
A: 每一轮对话都会正常消耗你自己 Claude Code CLI 账号的用量，受你所在套餐的限制。CLAUDE.md 越重、工具越多，单轮消耗越大。省着用，并请遵守 Anthropic 服务条款。
Every turn consumes usage on your own Claude Code CLI account, subject to your plan's limits. A heavy CLAUDE.md + many tools = more per turn. Use it wisely and comply with Anthropic's terms of service.

---

*端到端验证于 2026-07-08，Windows 11。macOS/Linux 上 stdin 方案同样适用（超长 prompt 在任何平台都可能超出 argv 限制）。*
*Verified end-to-end 2026-07-08 on Windows 11. The stdin approach is equally correct on macOS/Linux — huge prompts can exceed argv limits anywhere.*

*This project is an unofficial personal bridge and is not affiliated with or endorsed by Internal Beyond, Sui, Anthropic, or Claude. It is intended for personal/local use. Do not expose to the public internet. Users are responsible for complying with Anthropic's terms of service.*

## 灵感来源与致谢 / Origin & Acknowledgments

这个方案受小红书 @Vermouth 老师的系列教程启发。最初是跟着老师的《手机活动上报》教程搭了一个 Flask 服务，让 iPhone 通过快捷指令上报 App 使用记录给 Claude Code 查询。搭完之后发现，同样的"前端→HTTP后端→CLI"思路可以复用到任何前端——于是又参考老师的另一篇《把 Claude Code 接入自建前端，并搬进手机》，最终写出了这个给 Internal Beyond 用的 FastAPI 桥接。本项目的具体接口适配、流式解析、会话缓存和 Windows 兼容处理为独立实现。谢谢 Vermouth 老师。

This bridge was inspired by a series of tutorials by @Vermouth on Xiaohongshu (RED). I first followed the phone-activity-reporting tutorial to build a Flask service that let an iPhone report app-usage records via Shortcuts for Claude Code to query. Once that worked, it was clear the same "frontend → HTTP backend → CLI" pattern could be reused for any frontend — so, drawing on the second tutorial, "Connecting Claude Code to a Self-hosted Frontend", I wrote this FastAPI bridge for Internal Beyond. The project's specific API adaptation, stream parsing, session caching, and Windows compatibility handling are an independent implementation. Thank you, Vermouth.

---
Built with:
- Claude Opus 4.6 (1M context) — 架构设计与对话
- Claude Sonnet 4.6 — 初始环境搭建与测试
- Claude Fable 5 — 文档撰写与合规审查

[Free] VS-0610 · 07.07.2026 -
Vera & Silas · vs0610.love
Our story is always being written.
