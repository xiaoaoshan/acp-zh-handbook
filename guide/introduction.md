# 导言

开始了解 Agent 客户端协议。

Agent 客户端协议（Agent Client Protocol，简称 ACP）统一了代码编辑器或集成开发环境（IDE）与编程 Agent 之间的通信方式，适用于本地和远程场景。

## 为什么需要 ACP？

AI 编程 Agent 与编辑器联系紧密，但默认无法互通。每个编辑器都必须为它想支持的每个 Agent 开发专门的集成，而 Agent 要接触到用户，也必须实现各编辑器专用的 API。

这带来了几个问题。

- **集成成本。** 每增加一种 Agent 与编辑器的组合，都要单独开发。
- **兼容性有限。** 每个 Agent 只能与部分编辑器配合使用。
- **开发者被绑定。** 选择一个 Agent，往往意味着也得接受它所提供的交互界面。

ACP 通过为 Agent 和编辑器之间的通信制定统一标准来解决这些问题。这与[语言服务器协议（LSP）](https://microsoft.github.io/language-server-protocol/)统一语言服务器集成方式的做法类似。

实现 ACP 的 Agent 可以与任何兼容的编辑器配合使用。支持 ACP 的编辑器也可以接入整个 ACP 兼容 Agent 生态。这种解耦使双方可以各自创新，同时让开发者自由选择最适合自己工作流程的工具。

## 概览

ACP 假定用户主要在编辑器中工作，并希望在处理特定任务时调用 Agent 来协助自己。

ACP 适用于本地和远程两种场景。

- **本地 Agent** 作为代码编辑器的子进程运行，通过标准输入和标准输出（stdio）交换 JSON-RPC 消息。
- **远程 Agent** 可以部署在云端或独立的基础设施上，通过 HTTP 或 WebSocket 通信。

> 对远程 Agent 的完整支持仍在开发中。我们正与 Agent 平台合作，确保协议能够满足云端托管和远程部署场景的具体需求。

ACP 尽可能复用 MCP 所用的 JSON 表示方式，同时也定义了自己的类型，用于支持编程 Agent 交互中有用的功能，例如展示代码差异。

供用户阅读的文本默认采用 Markdown。它足以表达丰富的格式，编辑器也无需具备渲染 HTML 的能力。

## 校注

- 导言描述 ACP 的用途与部署方向。[v1 传输规范](../v1/transports.md)把 stdio 定义为标准传输，远程标准化仍在推进。看到 HTTP 或 WebSocket 时，应检查双端使用的是哪一份传输约定。
- 「子进程」描述本地部署常见关系。「stdin/stdout」描述哪两条流承载协议。日志走独立的 stderr，便于保持 stdout 可按协议解析。
- ACP 和 MCP 都可能出现在同一产品内。ACP 用于客户端与 Agent 交互，MCP 用于让 Agent 接触工具和资源。见[ACP 与其他协议](related-protocols.md)。

---

[官方原页](https://agentclientprotocol.com/get-started/introduction) · [固定版本原文](https://github.com/agentclientprotocol/agent-client-protocol/blob/927e31867b31b1e3c961c7edee7e3680b90be718/docs/get-started/introduction.mdx) · [返回目录](../README.md)
