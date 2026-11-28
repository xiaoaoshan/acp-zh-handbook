# 会话模式

Agent 可以公告多种运行模式。模式可能影响系统提示、可用工具或何时要求授权。专用会话模式接口将在未来版本移除，迁移期间可以同时支持它和配置选项。

## 初始状态

会话设置时 Agent 可返回 `modes`。模式状态包括 `currentModeId` 与 `availableModes`。每个模式有唯一 ID、可读的名称和可选说明。

## 设置当前模式

模式可以在会话空闲或生成中改变。客户端调用 `session/set_mode`，传 `sessionId` 与 `modeId`，模式必须在已公布列表。Agent 主动切换则用 `current_mode_update` 通知客户端。例如计划模式的结束工具可请求许可，获准后改变模式并发送更新。

## 原文示例

以下按原页出现顺序保留报文、命令或流程图，字段和值保持原样。片段需结合该页上下文阅读。

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "result": {
    "sessionId": "sess_abc123def456",
    "modes": {
      "currentModeId": "ask",
      "availableModes": [
        {
          "id": "ask",
          "name": "Ask",
          "description": "Request permission before making any changes"
        },
        {
          "id": "architect",
          "name": "Architect",
          "description": "Design and plan software systems without implementation"
        },
        {
          "id": "code",
          "name": "Code",
          "description": "Write and modify code with full tool access"
        }
      ]
    }
  }
}
```

```json
{
  "jsonrpc": "2.0",
  "id": 2,
  "method": "session/set_mode",
  "params": {
    "sessionId": "sess_abc123def456",
    "modeId": "code"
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
      "sessionUpdate": "current_mode_update",
      "currentModeId": "code"
    }
  }
}
```

```json
{
  "jsonrpc": "2.0",
  "id": 3,
  "method": "session/request_permission",
  "params": {
    "sessionId": "sess_abc123def456",
    "toolCall": {
      "toolCallId": "call_switch_mode_001",
      "title": "Ready for implementation",
      "kind": "switch_mode",
      "status": "pending",
      "content": [
        {
          "type": "content",
          "content": {
            "type": "text",
            "text": "## Implementation Plan..."
          }
        }
      ]
    },
    "options": [
      {
        "optionId": "code",
        "name": "Yes, and auto-accept all actions",
        "kind": "allow_always"
      },
      {
        "optionId": "ask",
        "name": "Yes, and manually accept actions",
        "kind": "allow_once"
      },
      {
        "optionId": "reject",
        "name": "No, stay in architect mode",
        "kind": "reject_once"
      }
    ]
  }
}
```

## 校注
- 模式状态来自 Agent。仅切换界面按钮不能推导 Agent 已完成切换。
- 新实现优先支持[会话配置选项](session-config-options.md)。

---

[官方原页](https://agentclientprotocol.com/protocol/v1/session-modes) · [固定版本原文](https://github.com/agentclientprotocol/agent-client-protocol/blob/927e31867b31b1e3c961c7edee7e3680b90be718/docs/protocol/v1/session-modes.mdx) · [返回目录](../README.md)
