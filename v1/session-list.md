# 会话列表

客户端可以从 Agent 获取历史或当前会话的列表。调用前必须完成初始化，且确认 `agentCapabilities.sessionCapabilities.list` 已公告。省略或为 `null` 不支持，`{}` 表示支持。

## 请求与响应

`session/list` 可传绝对 `cwd` 以限定目录，并可传上一页的 `nextCursor` 作为 `cursor`。Agent 必须返回 `sessions`，无匹配也要返回空数组。列表项有 `sessionId`、`cwd`，可附标题、更新时间等信息。支持附加目录时可报告 `additionalDirectories`。收到新列表时该字段代表报告的完整值，不能同旧值合并或从旧记录推导额外根。 `nextCursor` 缺失表示结束。客户端必须把游标视为不透明的短期令牌，不得解析、修改或持久化。Agent 应对非法游标返回 `-32602`，并控制合理页大小。

## 元数据更新与其他会话方法

Agent 可用 `session_info_update` 主动报告标题、最后更新时间等元数据。列出会话和让会话在当前连接活跃是两个动作。客户端根据能力使用加载或恢复继续对话；删除后不再出现在将来的列表。

## 原文示例

以下按原页出现顺序保留报文、命令或流程图，字段和值保持原样。片段需结合该页上下文阅读。

```mermaid
sequenceDiagram
    participant Client
    participant Agent

    Note over Agent,Client: Initialized

    Client->>Agent: session/list
    Agent-->>Client: session/list response (sessions)

    alt User selects a session
        Client->>Agent: session/load (sessionId)
        Note over Agent,Client: Replay conversation history...
        Agent-->>Client: session/load response
    end

    Note over Client,Agent: Ready for prompts
```

```json
{
  "jsonrpc": "2.0",
  "id": 0,
  "result": {
    "protocolVersion": 1,
    "agentCapabilities": {
      "sessionCapabilities": {
        "list": {}
      }
    }
  }
}
```

```json
{
  "jsonrpc": "2.0",
  "id": 2,
  "method": "session/list",
  "params": {
    "cwd": "/home/user/project",
    "cursor": "eyJwYWdlIjogMn0="
  }
}
```

```json
{
  "jsonrpc": "2.0",
  "id": 2,
  "result": {
    "sessions": [
      {
        "sessionId": "sess_abc123def456",
        "cwd": "/home/user/project",
        "title": "Implement session list API",
        "updatedAt": "2025-10-29T14:22:15Z",
        "_meta": {
          "messageCount": 12,
          "hasErrors": false
        }
      },
      {
        "sessionId": "sess_xyz789ghi012",
        "cwd": "/home/user/project",
        "title": "Debug authentication flow",
        "updatedAt": "2025-10-28T16:45:30Z"
      },
      {
        "sessionId": "sess_uvw345rst678",
        "cwd": "/home/user/project",
        "updatedAt": "2025-10-27T15:30:00Z"
      }
    ],
    "nextCursor": "eyJwYWdlIjogM30="
  }
}
```

```json
{
  "jsonrpc": "2.0",
  "method": "session/update",
  "params": {
    "sessionId": "sess_abc123def456",
    "update": {
      "sessionUpdate": "session_info_update",
      "title": "Implement user authentication",
      "_meta": {
        "tags": ["feature", "auth"],
        "priority": "high"
      }
    }
  }
}
```

## 校注
- 列表项证明 Agent 目前报告了该 ID，不能直接推出可发送 `session/prompt`。活跃会话的条件见[会话设置](session-setup.md)。
- `cursor` 是分页令牌，`sessionId` 是会话定位符，不能混作同一个存储键。

---

[官方原页](https://agentclientprotocol.com/protocol/v1/session-list) · [固定版本原文](https://github.com/agentclientprotocol/agent-client-protocol/blob/927e31867b31b1e3c961c7edee7e3680b90be718/docs/protocol/v1/session-list.mdx) · [返回目录](../README.md)
