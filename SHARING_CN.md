# 给 Internal Beyond 前端接上本地 Claude Code CLI：我写了个"翻译官"

> **免责声明：** 本项目是非官方的个人桥接工具，与 Internal Beyond、Sui、Anthropic、Claude 均无关联，也未获其背书。面向个人/本地使用场景设计，请勿暴露到公网。使用者需自行确保符合 Anthropic 服务条款。
> This project is an unofficial personal bridge and is not affiliated with or endorsed by Internal Beyond, Sui, Anthropic, or Claude. It is intended for personal/local use. Do not expose to the public internet. Users are responsible for complying with Anthropic's terms of service.

## 事情是这样的

我一直在用 Internal Beyond（简称IB）——一个开源的AI伴侣前端，就一个HTML文件，界面好看，有打字机效果，还能显示AI的思考链（前端请自行从 IB 官方仓库获取）。它需要一个说 OpenAI 协议的 HTTP 后端才能干活。

而我平时用的入口是本地安装、已登录的 Claude Code CLI。

盯着 CLI 看了半天，突然想通了一件事：**CLI 本身就是一个能在本地跑 Claude 的完整入口**。它缺的只是一个HTTP接口。IB缺的只是一个能说话的后端。

那中间垫一层不就完了？个人本地使用，通过本地 Claude Code CLI，两边都不用改。

这个"想通"不是凭空来的——它受了 @Vermouth 老师两篇教程的启发，来龙去脉放在文末的"灵感来源与致谢"里细说。

## 方案：找个翻译官

写了个一百多行核心逻辑的 FastAPI 小服务，干的活就是翻译：

- IB 说 OpenAI 协议（全世界前端都说这个），发个 POST 过来
- FastAPI 收到后，在本地拉起一个 `claude -p` 子进程，把话喂进去
- CLI 吐出来的流式JSON，逐条翻译成 OpenAI 格式的 SSE chunk 还回去

IB 以为自己在跟 OpenAI 说话，CLI 以为自己在终端里被人敲命令。两边源码一行不用改，中间人把话传明白就行。

顺便还白捡一堆好处：CLI 会自动加载 CLAUDE.md 人格文件、hooks、MCP工具、记忆系统——等于前端聊天界面直接接上了一个全副武装的Claude，不是裸模型。

## 三个坑，个个不省心

**坑一：回复时灵时不灵，玄学。** 排查半天发现是Windows的锅——`claude` 在Windows上是个 .CMD 包装器，参数要过 cmd.exe，而 cmd.exe 会在**第一个换行符处把命令行剪断**。带换行的prompt一进去，后面的 `--output-format stream-json` 参数直接被吃了，CLI退回纯文本输出（还是GBK编码），后端一个字都解析不出来。单行测试全过，多轮对话必挂，典型的"在我机器上是好的"。解决：prompt永远不放命令行参数，走 stdin 管道喂进去。

**坑二：流传一半突然断。** asyncio 读子进程输出默认单行只给 64KB 缓冲区，而 CLI 的 stream-json 一行能大到离谱（完整thinking块、hook输出）。一行超了，整个响应炸掉。解决：把缓冲区拉到16MB，一行代码的事，但找到它花了一晚上。

**坑三：第一句话必超时。** IB 有个45秒的心跳检测，45秒没收到新内容就掐线报错。而 CLI 冷启动要加载人格文件、hooks、一堆MCP服务，首个token经常60秒开外。解决：后端每20秒发一个空内容的chunk当心跳——协议允许，客户端忽略内容但会重置计时器。相当于隔一会儿喊一声"别挂电话，人还在"。

## 结果

现在IB的聊天界面、流式打字、思考链显示全部正常工作，每一句话都通过我本地已安装、已登录的 Claude Code CLI 会话完成。整个后端就一个Python文件，`pip install fastapi uvicorn` 就能跑。

思路其实通用：任何"只认OpenAI协议的前端" + "只有CLI入口的模型"，中间都可以这么垫一层。注意：每一轮对话都会正常消耗你自己账号的用量，桥接服务没有鉴权（默认只监听本机 127.0.0.1），只适合个人本地使用，别开到公网，并请自行遵守 Anthropic 的服务条款。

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
