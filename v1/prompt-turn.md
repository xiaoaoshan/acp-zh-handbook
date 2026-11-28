# 提示回合

客户端必须先初始化并准备会话，才可发送提示。回合通过一次请求和一系列可能发生在响应之前的事件表达。

## 会话更新

Agent 用 `session/update` 通知报告事件。外层 `sessionId` 指向被更新的会话。`update.sessionUpdate` 区分消息块（用户、Agent、思考文字）、工具及其更新、计划、可用命令、模式和选项变更、元数据、使用量、实时通知、上下文压缩与子会话相关事件。请查 `SessionUpdate` 的完整分支。会话设置及历史回放期间也会收到更新，故客户端通常按会话分派，再按更新类型处理。

### 发给其他会话的消息

客户端公告 `subagents: {}` 后，Agent 可以报告会话之间的发送和接收视图。外层 `sessionId` 指正在更新的记录，`messageId` 在这份记录内唯一。`session_message` 创建或修订一条消息，可附发送者、接收者及两侧消息的关联 ID。流式场景应先提供已知参与者，再用 `session_message_chunk` 逐块追加。有完整 `content` 数组时可替换累积内容。补丁字段省略即保留，`null` 清除，`content: []` 也清除内容。块级 `_meta` 只属于该块。

两个视图各有 ID。用接收侧的 `senderMessageId` 或发送侧的 `recipientMessageId` 建立关联，不能因 ID 相同就连起来，客户端也不得替对端合成或转发记录。父给子的消息应显示为父会话发来的消息；来源未知则省略，不能猜为父会话或人类用户。从接收视图不能推出接收方已完成处理。

## 提示回合的生命周期

1. 客户端向目标会话调用 `session/prompt`。`sessionId` 和 `prompt` 都需要提供。内容块类型必须符合已协商的提示能力。
2. Agent 将输入交给模型，模型可能生成文本、工具调用或两者。
3. Agent 通过更新报告模型输出，可先报告计划，后发送文本块及工具调用。同一个可选 `messageId` 下的文本块属于同一消息。ID 改变表示新消息。
4. 没有后续工具调用时，Agent 必须用停止原因响应原请求。它也可以中途返回适用的停止原因。
5. 需要工具时，Agent 可先请求权限。如获必要权限，应调用工具并用 `in_progress` 报告启动。运行中可继续发送进度；工具可以使用已公告的客户端能力。结束时报告终态和结果。
6. 工具结果回到模型，重复处理，直到模型自然结束、Agent 停止或客户端取消。

### 实时通知

只有客户端公告 `session.notices: {}` 后才能发送 `notice`。没有能力时可用普通 Agent 消息给出同类信息，该消息按普通历史规则保存。`severity`、`title` 必填且非空值，标题是简短且非空的纯文本。`description` 为可选纯文本，`_meta` 只属于本事件。严重程度可以是 `info`、`warning`、`error`；未知值保留并用通用样式呈现。通知无 ID、无确认或移除机制，可出现在回合之外，通常不回放。通知不得承载协议正确性、授权、必须完成的用户操作或致命错误所需的信息。`error` 级提示也不代表提示请求失败，关闭通知只是本地 UI 动作。

### 会话压缩

只有公告 `session.compaction: {}` 的客户端才接收 `compaction_update` 和 `compaction_summary_chunk`，实时及回放均如此。若不支持，可在普通消息里说明。压缩是带不透明 `compactionId` 的持续实体，ID 不得在会话内用于另一项压缩。第一次到达时确定时间线位置，后续更新原地修订。可以只发送一条 `completed`；若已报告的压缩结束则必须报告终态。已知状态为 `in_progress`、`completed`、`failed`、`cancelled`。未知状态保留并通用呈现。

每个更新要带 ID 和状态，`summary`、`error`、`_meta` 是可空补丁。省略保留，`null` 清除，具体值替换。`summary: []` 也清除摘要。摘要块按接收顺序追加；完整摘要可替换此前累积的内容，后续块从替换后的版本继续追加。摘要块必须带 ID 和内容，块的 `_meta` 无补丁语义。Agent 应提供可见且忠实的保留摘要，省略内部指令和未公开上下文。在回放中仍使用相同的替换与清除规则。收到压缩不要求客户端丢弃更早的对话，也不是用量上报。

### 用量更新

`usage_update` 可报告当前上下文的 `used`、`size` token 数。可选 `cost` 若存在必须提供金额和单位，如 `USD` 或 `credits`。父会话成本已经包含后代，客户端不得再叠加后代成本。

## 停止原因

| 字段 | 意义 |
| --- | --- |
| `end_turn` | 模型完成回复，没有更多工具调用 |
| `max_tokens` | 达到 token 上限 |
| `max_turn_requests` | 达到单回合模型请求次数上限 |
| `refusal` | Agent 拒绝继续 |
| `cancelled` | 客户端取消了回合 |

## 取消

客户端可以在进行中发送 `session/cancel` 通知。应该在界面预先标记未结束工具，并必须以 `cancelled` 结果响应待处理的权限请求。Agent 应尽快停止模型请求和工具，并在清理和剩余更新送出后，以 `stopReason: "cancelled"` 回应原 `session/prompt`。Agent 必须将底层中断异常转换为该语义结果。通知与部分内容可以在取消后、原响应前到达，客户端应该继续接收工具更新。一轮结束后可继续同一会话。

## 原文示例

以下按原页出现顺序保留报文、命令或流程图，字段和值保持原样。片段需结合该页上下文阅读。

```json
{
  "jsonrpc": "2.0",
  "method": "session/update",
  "params": {
    "sessionId": "child_session",
    "update": {
      "sessionUpdate": "session_message",
      "messageId": "received_message_1",
      "senderSessionId": "parent_session",
      "recipientSessionId": "child_session"
    }
  }
}
```

```json
{
  "jsonrpc": "2.0",
  "method": "session/update",
  "params": {
    "sessionId": "child_session",
    "update": {
      "sessionUpdate": "session_message_chunk",
      "messageId": "received_message_1",
      "content": { "type": "text", "text": "Please investigate " }
    }
  }
}
```

```mermaid
sequenceDiagram
    participant Client
    participant Agent

    Note over Agent,Client: Session ready

    Note left of Client: User sends message
    Client->>Agent: session/prompt (user message)
    Note right of Agent: Process with LLM

    loop Until completion
        Note right of Agent: LLM responds with<br/>content/tool calls
        Agent->>Client: session/update (plan)
        Agent->>Client: session/update (agent_message_chunk)

        opt Tool calls requested
            Agent->>Client: session/update (tool_call)
            opt Permission required
                Agent->>Client: session/request_permission
                Note left of Client: User grants/denies
                Client-->>Agent: Permission response
            end
            Agent->>Client: session/update (tool_call status: in_progress)
            Note right of Agent: Execute tool
            Agent->>Client: session/update (tool_call status: completed)
            Note right of Agent: Send tool results<br/>back to LLM
        end

      opt User cancelled during execution
          Note left of Client: User cancels prompt
          Client->>Agent: session/cancel
          Note right of Agent: Abort operations
          Agent-->>Client: session/prompt response (cancelled)
      end
    end

    Agent-->>Client: session/prompt response (stopReason)
```

```json
{
  "jsonrpc": "2.0",
  "id": 2,
  "method": "session/prompt",
  "params": {
    "sessionId": "sess_abc123def456",
    "prompt": [
      {
        "type": "text",
        "text": "Can you analyze this code for potential issues?"
      },
      {
        "type": "resource",
        "resource": {
          "uri": "file:///home/user/project/main.py",
          "mimeType": "text/x-python",
          "text": "def process_data(items):\n    for item in items:\n        print(item)"
        }
      }
    ]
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
      "sessionUpdate": "plan",
      "entries": [
        {
          "content": "Check for syntax errors",
          "priority": "high",
          "status": "pending"
        },
        {
          "content": "Identify potential type issues",
          "priority": "medium",
          "status": "pending"
        },
        {
          "content": "Review error handling patterns",
          "priority": "medium",
          "status": "pending"
        },
        {
          "content": "Suggest improvements",
          "priority": "low",
          "status": "pending"
        }
      ]
    }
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
      "sessionUpdate": "agent_message_chunk",
      "messageId": "msg_agent_c42b9",
      "content": {
        "type": "text",
        "text": "I'll analyze your code for potential issues. Let me examine it..."
      }
    }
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
      "sessionUpdate": "tool_call",
      "toolCallId": "call_001",
      "title": "Analyzing Python code",
      "kind": "other",
      "status": "pending"
    }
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
      "sessionUpdate": "notice",
      "severity": "warning",
      "title": "MCP server unavailable",
      "description": "Continuing without it."
    }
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
      "sessionUpdate": "compaction_update",
      "compactionId": "cmp_001",
      "status": "in_progress"
    }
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
      "sessionUpdate": "compaction_summary_chunk",
      "compactionId": "cmp_001",
      "content": {
        "type": "text",
        "text": "## Retained context\n\n"
      }
    }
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
      "sessionUpdate": "compaction_update",
      "compactionId": "cmp_001",
      "status": "completed",
      "summary": [
        {
          "type": "text",
          "text": "## Retained context\n\nThe user is updating the ACP schema."
        }
      ]
    }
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
      "sessionUpdate": "usage_update",
      "used": 53000,
      "size": 200000,
      "cost": {
        "amount": 0.045,
        "currency": "USD"
      }
    }
  }
}
```

```json
{
  "jsonrpc": "2.0",
  "id": 2,
  "result": {
    "stopReason": "end_turn"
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
      "sessionUpdate": "tool_call_update",
      "toolCallId": "call_001",
      "status": "in_progress"
    }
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
      "sessionUpdate": "tool_call_update",
      "toolCallId": "call_001",
      "status": "completed",
      "content": [
        {
          "type": "content",
          "content": {
            "type": "text",
            "text": "Analysis complete:\n- No syntax errors found\n- Consider adding type hints for better clarity\n- The function could benefit from error handling for empty lists"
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
  "method": "session/cancel",
  "params": {
    "sessionId": "sess_abc123def456"
  }
}
```

## 校注
- 更新的收件箱按会话划分，响应的待处理表按连接上的请求 ID 划分。
- 「取消按钮已按下」「给权限请求答复取消」「Agent 确认回合取消」是三个可分别记录的时点。
- 压缩的 `summary: null` 只清掉这个压缩实体的摘要，不是删除会话历史。

---

[官方原页](https://agentclientprotocol.com/protocol/v1/prompt-turn) · [固定版本原文](https://github.com/agentclientprotocol/agent-client-protocol/blob/927e31867b31b1e3c961c7edee7e3680b90be718/docs/protocol/v1/prompt-turn.mdx) · [返回目录](../README.md)
