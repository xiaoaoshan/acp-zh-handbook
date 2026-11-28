# ACP 与其他协议

ACP 规定编辑器或其他 Agent 等客户端如何与 AI 编程 Agent 交互。其他协议也覆盖相近场景，或者恰好共用缩写。

| 协议 | 用途 | 与本协议的关系 |
| --- | --- | --- |
| Agent Client Protocol | 通过交互式会话驱动 Agent | 本协议 |
| Model Context Protocol（MCP） | 为 Agent 提供工具与数据 | 可与 ACP 配合 |
| Agent2Agent（A2A） | 向独立 Agent 委派任务 | 交互模式不同 |
| Agent Communication Protocol | 在 Agent 之间传递消息 | 同名缩写的独立项目 |
| Language Server Protocol（LSP） | 为编辑器提供语言功能 | ACP 参考的架构 |

## Model Context Protocol

MCP 把 Agent 接到工具、资源和提示模板，ACP 把客户端接到 Agent。两者可同时使用，很多 ACP Agent 也充当 MCP 客户端。

- 客户端通过 `session/new` 传入用户配置的 MCP 服务器，Agent 直接连接。
- 客户端若要提供自己的工具，可以将它们作为 MCP 服务器公开，并把该服务器纳入配置。
- ACP 尽可能复用 MCP 的 JSON 表示，例如内容块，并为编程交互另定义差异、计划和权限请求等类型。

MCP-over-ACP 提案建议在同一条 ACP 连接上传送 MCP 请求，从而免去单独的 MCP 服务器进程。

## Agent2Agent

A2A 是 Linux Foundation 下用于向独立 Agent 委派任务的项目。A2A Agent 发布 Agent Card，说明它的技能和服务端点。其他 Agent 可向它提交任务，由它自行处理，再返回结果和产物。

ACP 规定客户端如何参与每个回合，包括提交提示、渲染流式进度和工具调用、回答权限请求，以及提供文件与终端访问。客户端也可以是另一个 Agent，用 ACP 驱动编程子 Agent。适合选哪个协议，取决于委派方是在每轮持续参与，还是让独立 Agent 自行完成后交付。

## Agent Communication Protocol

IBM BeeAI 项目的 Agent Communication Protocol 也曾使用 ACP 缩写，是面向 Agent、应用与人类通信的独立协议。原文说明，该项目已并入 Linux Foundation 的 A2A，仓库于 2025 年 8 月归档。在 BeeAI、IBM 或 Agent 间通信的上下文里看到 ACP，可以先检查全称。

## Language Server Protocol

LSP 让编辑器能使用任何兼容的语言服务器。ACP 把相近的互操作思想用到编程 Agent 上。两者都使用 JSON-RPC 2.0，本地常由编辑器启动子进程并经由 stdio 通信，初始化时双方均可协商能力。语言服务器处理关于文档的查询，ACP Agent 处理会持续更新、可能调用工具并请求授权的回合，因此有专门的方法。

## 校注
- RFD 是设计提案。看到「提议」不能把它当作当前稳定版已定义的互操作能力。
- 在同一个系统里，编辑器对 Agent 是 ACP 客户端，Agent 对工具服务器是 MCP 客户端。「客户端」的角色要连同接口一起读。
- 这里的「子 Agent」是一种使用方式。v1 的[子会话观测规则](../v1/subagents.md)另有精确条件。

---

[官方原页](https://agentclientprotocol.com/get-started/related-protocols) · [固定版本原文](https://github.com/agentclientprotocol/agent-client-protocol/blob/927e31867b31b1e3c961c7edee7e3680b90be718/docs/get-started/related-protocols.mdx) · [返回目录](../README.md)
