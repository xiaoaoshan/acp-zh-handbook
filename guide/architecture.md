# 架构

ACP 为 AI Agent 与客户端应用之间的通信定义了标准接口。其架构追求灵活、可扩展，并且独立于具体平台。

## 设计理念

1. **与 MCP 协作。** ACP 建立在 JSON-RPC 上，并尽可能复用 MCP 的类型，免去集成方为通用数据再设计一种表示。
2. **以使用体验为先。** ACP 面向人与 AI Agent 交互时的体验问题，给界面足够的灵活性去清晰表达 Agent 的意图，同时把抽象控制在实际需要的程度。
3. **在信任前提下工作。** ACP 面向使用编辑器与受信任的模型交互的情景。用户仍能控制 Agent 的工具调用，编辑器也会让 Agent 访问本地文件和 MCP 服务器。

## 建立连接

用户尝试连接 Agent 时，编辑器按需启动 Agent 子进程。以该本地架构为例，通信经过标准输入和标准输出。每条连接可以承载多个并行会话，因此用户可以同时推进多条思路。

ACP 大量使用 JSON-RPC 通知，让 Agent 向界面实时传送更新。借助 JSON-RPC 的双向请求，Agent 也能向编辑器发起请求，例如为工具调用征求权限。

## MCP

编辑器通常拥有用户配置的 MCP 服务器。编辑器把这些配置提供给 Agent，Agent 便可直接连接相应服务器。

编辑器本身也可以提供基于 MCP 的工具。它可以在配置中提供自己的 MCP 服务器。如果 Agent 只支持通过 stdio 使用 MCP，编辑器可以提供一个小型代理，将请求经由代理转回编辑器自身。

## 原文示意图

- [客户端与 Agent](https://github.com/agentclientprotocol/agent-client-protocol/blob/927e31867b31b1e3c961c7edee7e3680b90be718/docs/images/server-client.svg)
- [Agent 与 MCP 服务器](https://github.com/agentclientprotocol/agent-client-protocol/blob/927e31867b31b1e3c961c7edee7e3680b90be718/docs/images/mcp.svg)
- [通过代理回连 MCP](https://github.com/agentclientprotocol/agent-client-protocol/blob/927e31867b31b1e3c961c7edee7e3680b90be718/docs/images/mcp-proxy.svg)

## 校注
- 原文在架构叙述中把 MCP 配置的传递与转发输入放在一起讲。v1 消息契约把 `mcpServers` 放在 `session/new`、`session/load`、`session/resume` 的参数里。一条普通 `session/prompt` 主要携带会话 ID 和内容块。见[会话设置](../v1/session-setup.md)。
- 「可以承载多个并行会话」说的是连接能区分不同的会话。它本身并未约定同一个会话内并发处理多个回合时的排队或抢占策略。
- 原文的「信任」指对授权范围和 Agent 的信任前提。客户端仍要在本地判断路径、资源和每项工具操作。见[安全注意事项](../v1/security.md)。

---

[官方原页](https://agentclientprotocol.com/get-started/architecture) · [固定版本原文](https://github.com/agentclientprotocol/agent-client-protocol/blob/927e31867b31b1e3c961c7edee7e3680b90be718/docs/get-started/architecture.mdx) · [返回目录](../README.md)
