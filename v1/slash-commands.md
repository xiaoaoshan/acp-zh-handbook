# 斜杠命令

Agent 可向客户端公布斜杠命令，供用户快捷调用某种流程或能力。命令以普通提示内容提交。

## 公布命令

建立会话后 Agent 可以发送 `available_commands_update`，含该会话当前可用的命令。每个命令有 `name`、`description` 与可选 `input`。当前输入规格支持无结构文本，`hint` 提示用户应填什么。

## 动态更新与运行

Agent 可在会话任意时点发送新列表，改变命令集合和描述。客户端把命令文字作为 `session/prompt` 中的用户文本，Agent 识别前缀并处理。同一提示数组还可包括其他已协商支持的内容。

## 原文示例

以下按原页出现顺序保留报文、命令或流程图，字段和值保持原样。片段需结合该页上下文阅读。

```json
{
  "jsonrpc": "2.0",
  "method": "session/update",
  "params": {
    "sessionId": "sess_abc123def456",
    "update": {
      "sessionUpdate": "available_commands_update",
      "availableCommands": [
        {
          "name": "web",
          "description": "Search the web for information",
          "input": {
            "hint": "query to search for"
          }
        },
        {
          "name": "test",
          "description": "Run tests for the current project"
        },
        {
          "name": "plan",
          "description": "Create a detailed implementation plan",
          "input": {
            "hint": "description of what to plan"
          }
        }
      ]
    }
  }
}
```

```json
{
  "jsonrpc": "2.0",
  "id": 3,
  "method": "session/prompt",
  "params": {
    "sessionId": "sess_abc123def456",
    "prompt": [
      {
        "type": "text",
        "text": "/web agent client protocol"
      }
    ]
  }
}
```

## 校注
- Agent 提供的斜杠命令和客户端自身的本地命令应可区分。
- 这里没有一个单独的 `slash/run` RPC。

---

[官方原页](https://agentclientprotocol.com/protocol/v1/slash-commands) · [固定版本原文](https://github.com/agentclientprotocol/agent-client-protocol/blob/927e31867b31b1e3c961c7edee7e3680b90be718/docs/protocol/v1/slash-commands.mdx) · [返回目录](../README.md)
