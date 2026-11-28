# 删除会话

完成初始化后，客户端必须先检查 Agent 是否公告 `sessionCapabilities.delete`。省略或为 `null` 表示不支持，`{}` 表示支持。调用 `session/delete` 时提供 `sessionId`，成功返回空结果。

## 语义

- 被删除的会话不再出现在之后的 `session/list` 结果中。
- 重复删除和删除从未存在的会话应静默成功。若收到 `-32002`，客户端应当作删除成功。
- Agent 可以软删或硬删。加载已删除会话、删除仍活跃的会话如何处理，均由实现定义。

## 原文示例

以下按原页出现顺序保留报文、命令或流程图，字段和值保持原样。片段需结合该页上下文阅读。

```mermaid
sequenceDiagram
    participant Client
    participant Agent

    Note over Agent,Client: Initialized

    Client->>Agent: session/list
    Agent-->>Client: session/list response (sessions)

    alt User deletes a session
        Client->>Agent: session/delete (sessionId)
        Agent-->>Client: session/delete response
    end

    Client->>Agent: session/list
    Agent-->>Client: session/list response (without deleted session)
```

```json
{
  "jsonrpc": "2.0",
  "id": 0,
  "result": {
    "protocolVersion": 1,
    "agentCapabilities": {
      "sessionCapabilities": {
        "delete": {}
      }
    }
  }
}
```

```json
{
  "jsonrpc": "2.0",
  "id": 3,
  "method": "session/delete",
  "params": {
    "sessionId": "sess_abc123def456"
  }
}
```

```json
{
  "jsonrpc": "2.0",
  "id": 3,
  "result": {}
}
```

## 校注
- 不能依据 `session/delete` 的空结果承诺底层备份或所有数据已物理清除。
- 关闭活跃工作使用 `session/close`。清理列表使用 `session/delete`，二者分别受能力控制。

---

[官方原页](https://agentclientprotocol.com/protocol/v1/session-delete) · [固定版本原文](https://github.com/agentclientprotocol/agent-client-protocol/blob/927e31867b31b1e3c961c7edee7e3680b90be718/docs/protocol/v1/session-delete.mdx) · [返回目录](../README.md)
