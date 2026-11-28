# 初始化

客户端与 Agent 通过初始化确定协议版本、能力和身份验证方法。创建会话前客户端必须调用 `initialize`，发送它支持的最新协议版本，并提供启用的客户端能力。双方应该提供自己的名称、版本。Agent 必须返回选定的协议版本和支持的能力。

## 协议版本

`protocolVersion` 是一个表示主版本的整数，仅在引入破坏性变更时递增。双方必须按协商版本的规范行动。客户端请求自己支持的最新版本。Agent 若支持该版本必须返回同一版本，否则必须返回自己支持的最新版本。客户端若不支持返回版本，应该关闭连接并告知用户。

## 能力

初始化请求中的能力可选，遗漏必须当成不支持。新能力可作为非破坏性演进加入，双方应支持对端能力的各种组合。能力可能控制某个方法、通知、参数或行为。自定义能力可以通过能力对象的 `_meta` 公告。

### 客户端能力

| 字段 | 意义与缺省 |
| --- | --- |
| `auth.terminal` | 为真时客户端能重现配置中的 Agent 启动方式并提供交互终端，Agent 可以公告终端认证 |
| `fs.readTextFile`、`fs.writeTextFile` | 分别提供文件读写 RPC |
| `terminal` | 提供整组 `terminal/*` 方法 |
| `elicitation.form`、`elicitation.url` | 各由非空对象公告，整个 `elicitation: {}` 并不公告任何一种 |
| `plan` | `{}` 公告 `plan_update` 和 `plan_removed`，省略或 `null` 时按基础计划发送 |
| `session.configOptions.boolean` | `{}` 公告布尔配置选项，任一层缺失或为 `null` 视为不支持 |
| `session.compaction` | `{}` 公告 ID 关联的压缩更新、摘要流及回放语义，未公告不得发送 |
| `session.notices` | `{}` 公告实时通知，可选且可空，未公告不得发送 |
| `subagents` | `{}` 公告子会话、会话间消息及相应的调用限制，未公告不得发送相关更新 |

### Agent 能力

`loadSession` 控制历史回放加载。`promptCapabilities` 声明额外提示内容类型，所有 Agent 必须支持 `text` 和 `resource_link`，可分别支持 `image`、`audio`、`embeddedContext`。`mcpCapabilities.http` 与 `mcpCapabilities.sse` 分别声明对应 MCP 传输支持，后者已在 MCP 中弃用。`auth.logout` 声明支持退出登录。

基础会话能力包含 `session/new`、`session/prompt`、`session/cancel`、`session/update`。会话扩展能力由 `sessionCapabilities` 声明。例如 `delete: {}` 支持从会话列表删除，`additionalDirectories: {}` 支持附加工作区根，`systemPrompt: {}` 支持增补系统提示，若还公告 `mode.override: {}` 则可替换默认系统提示。`session/load` 在 v1 仍由顶层 `loadSession` 控制。

## 实现信息

`clientInfo` 和 `agentInfo` 都以 `name` 表示程序可用标识，以 `version` 表示实现版本，以可选的 `title` 供用户阅读。未提供标题（包括 `null`）时用 `name` 显示。原文指出未来版本会要求提供实现信息。初始化完成后即可按需要认证并创建会话。

## 原文示例

以下按原页出现顺序保留报文、命令或流程图，字段和值保持原样。片段需结合该页上下文阅读。

```mermaid
sequenceDiagram
    participant Client
    participant Agent

    Note over Client, Agent: Connection established
    Client->>Agent: initialize
    Note right of Agent: Negotiate protocol<br/>version & capabilities
    Agent-->>Client: initialize response
    Note over Client,Agent: Ready for session setup
```

```json
{
  "jsonrpc": "2.0",
  "id": 0,
  "method": "initialize",
  "params": {
    "protocolVersion": 1,
    "clientCapabilities": {
      "auth": {
        "terminal": true
      },
      "fs": {
        "readTextFile": true,
        "writeTextFile": true
      },
      "terminal": true
    },
    "clientInfo": {
      "name": "my-client",
      "title": "My Client",
      "version": "1.0.0"
    }
  }
}
```

```json
{
  "jsonrpc": "2.0",
  "id": 0,
  "result": {
    "protocolVersion": 1,
    "agentCapabilities": {
      "loadSession": true,
      "promptCapabilities": {
        "image": true,
        "audio": true,
        "embeddedContext": true
      },
      "mcpCapabilities": {
        "http": true,
        "sse": true
      }
    },
    "agentInfo": {
      "name": "my-agent",
      "title": "My Agent",
      "version": "1.0.0"
    },
    "authMethods": []
  }
}
```

## 校注
- JSON-RPC 外层的 `"jsonrpc":"2.0"` 与握手中的 `"protocolVersion":1` 含义不同。
- 能力对象中的空对象含义由每个字段规定。`plan: {}` 公告功能，而 `elicitation: {}` 不公告具体模式。
- 兼容性以对端公告及收到的版本为准，包的发行版本不替代握手版本。

---

[官方原页](https://agentclientprotocol.com/protocol/v1/initialization) · [固定版本原文](https://github.com/agentclientprotocol/agent-client-protocol/blob/927e31867b31b1e3c961c7edee7e3680b90be718/docs/protocol/v1/initialization.mdx) · [返回目录](../README.md)
