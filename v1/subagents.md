# 子 Agent

Agent 可以公开由自己管理的子会话，供客户端观察委派工作。客户端可以显示父子关系、过程、工具和请求。子会话由 Agent 所有，客户端主要观测并回复它提出的请求。

## 检查支持与公告

只有客户端公告 `subagents: {}` 后，Agent 才能发送 `subagent_update`、`session_message`、`session_message_chunk` 或会话类型的工具内容。子会话在连接上首次出现时，必须先在父会话的 `session/update` 中公告，再发送带子 ID 的请求或通知。公告可更新标签、目录、能力和状态。嵌套关系按实际父子排序，先父后子。子 ID 可跨多次委派继续指向同一个子会话，不可挪给另一会话。父归属不明时不得猜测，可等待或暂不公开。已发出的请求或更新不得改归其他会话。公开的子会话活动必须使用该子 ID。

## 子会话的更新、目录和配置

公告即让客户端可以收到活动，无需 attach 或订阅方法，且不能为此对子会话主动加载或恢复。Agent 决定子会话目录、MCP 和工具，仍受父任务适用的本地访问限制。`cwd` 和附加根是绝对路径，附加根为完整列表，空数组清空。Agent 应尽可能报告最窄范围，依赖不同目录前必须报告差异；无法确认时不应假设共享父工作区。缺少明确 `cwd` 的终端请求使用子会话有效工作目录。子配置用 `config_option_update` 完整通报，未知时不从父推断，不可修改的选项应呈现为只读。

## 会话间消息

父交给子的任务应报告为子记录中的传入 `session_message`，而不是标为人类用户消息。双方都有记录时可用关联 ID 连起两侧。如果来源无法确认，省略来源而不猜测。带 `type: "session"` 的工具内容可帮助用户跳转到已公告的会话。内外层 ID 含义不同，外层 ID 仍表示收到更新的记录。

## 工作状态

Agent 观察到前台工作开始、继续和停止时必须报告 `running` 或 `idle`。等待用户操作时应该报告 `requires_action`，已知停止缘由时应给 `stopReason`。已知中断用 `idle` 及 `cancelled`，已知失败可用 `idle`、`error` 停止原因及相应错误对象。`idle` 不保证成功，也不释放子会话。父回合完成后子工作可继续。失去观察能力须报告 `unknown`，沉默本身不能作为证据。客户端不应继续显示过去的状态是当前确认事实，也不得发明未完成工具的结果。

## 受限方法与取消

客户端不能对子会话直接发送 `session/prompt`，也不能以父会话能力替代子会话允许列表。应继续响应 Agent 代子发来的请求。子会话明确公告 `capabilities.cancel` 才能用其 ID 发 `session/cancel`。不支持的取消被忽略，其他不允许的子请求应返回 `-32602`。

子取消仅直接针对它的前台工作。Agent 在停止并把剩余更新发出后，通过父会话内的 `subagent_update` 报告子 `idle`、`stopReason: "cancelled"`。客户端并无属于子的 `session/prompt` 响应可等待。上游接受停止命令不等于已经停止，无法确认时使用 `unknown`。迟到的取消不改变已结束的结果。取消覆盖被取消任务正在等待的后代，其他后代是否继续由 Agent 决定。界面可预标取消，仍应该接收后续真实更新。

## 待处理请求

请求一直归它原本的子会话，不得移给父或后来任务。取消一个会话时，客户端必须取消该会话的待处理许可，并应该关闭适用的征询、用 `cancel` 响应。直到后代确认其工作已取消，客户端仍可回答它的请求；仍在工作的后代保留请求。确认请求不再适用后应关闭控件并作相应响应。Agent 可用可选的 `$/cancel_request`。迟到响应仍应完成原请求，不能授权后来任务或重新启动已取消任务。每个请求只回应一次。子状态的上报无需等待所有挂起请求结束。

## 关闭父会话与断线

关闭父会话时 Agent 停止所有后代并释放其活跃资源。客户端不得直接关闭子会话，应一并处理相关待处理请求。关闭不擦除历史，Agent 不必逐子发送最终更新。断线后应把最后的运行或等待状态视为未经确认，可以呈现断开或活动未知，不得推导任务已经结束。

## 加载与恢复

客户端通过父会话恢复并丢弃原先持有的子能力与确认状态，可继续显示历史。加载或恢复成功且收到当前取消能力前不得取消子会话；失败时丢弃在本次请求中收到的子状态与能力。

- `session/resume` 不重放，子更新从收到时就是当前信息，可早于成功响应到达。
- `session/load` 成功响应前的子能力、状态和配置是历史，不能据此允许操作；当前能力、状态和配置应在成功响应后发送。
- 每次加载或恢复都要重新按祖先顺序公告，回放中的公告可以计入。Agent 不得为了补齐记录而发明归属、结果或当前参数。目录已不存在时必须通报新值或 `null`。
- 回放保留每个会话原有 ID、已知父关系和原顺序，先公告再送其他历史。已选历史必须在响应前送完。不能重发过去的 Agent 请求。有缺失历史时可以发新通知解释。即便有实时消息并行到达，也不能让旧回放覆盖或重复较新内容。

## 使用量与成本

子会话在自己的 ID 上报告 `usage_update`。上下文使用量属于本会话，不跨会话累加。父的成本已经包含后代，客户端不得再次相加。缺失成本表示未知。

## 原文示例

以下按原页出现顺序保留报文、命令或流程图，字段和值保持原样。片段需结合该页上下文阅读。

```mermaid
sequenceDiagram
    participant Client
    participant Agent

    Note over Client,Agent: Client advertised subagents. Parent session is active

    Agent->>Client: session/update on parent (subagent_update announces child)
    Agent->>Client: session/update on child (session_message from parent)
    Agent->>Client: session/update on parent (subagent_update with state running)

    loop Child works
        Agent->>Client: session/update on child (messages, tool calls, plans)
    end

    Agent->>Client: session/update on parent (subagent_update with state idle)

    Note over Client,Agent: The child stays associated and can get more work
```

```json
{
  "jsonrpc": "2.0",
  "id": 0,
  "method": "initialize",
  "params": {
    "protocolVersion": 1,
    "clientCapabilities": {
      "subagents": {}
    }
  }
}
```

```json
{
  "jsonrpc": "2.0",
  "method": "session/update",
  "params": {
    "sessionId": "sess_parent",
    "update": {
      "sessionUpdate": "subagent_update",
      "sessionId": "sess_child_1",
      "title": "Test investigator",
      "description": "Investigates platform-specific test failures.",
      "capabilities": {
        "cancel": {}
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
    "sessionId": "sess_child_1",
    "update": {
      "sessionUpdate": "tool_call",
      "toolCallId": "call_001",
      "title": "Run the integration tests",
      "kind": "execute",
      "status": "pending"
    }
  }
}
```

```json
{
  "jsonrpc": "2.0",
  "id": 12,
  "method": "session/request_permission",
  "params": {
    "sessionId": "sess_child_1",
    "toolCall": {
      "toolCallId": "call_001"
    },
    "options": [
      {
        "optionId": "allow-once",
        "name": "Allow once",
        "kind": "allow_once"
      },
      {
        "optionId": "reject-once",
        "name": "Reject",
        "kind": "reject_once"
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
    "sessionId": "sess_parent",
    "update": {
      "sessionUpdate": "subagent_update",
      "sessionId": "sess_child_1",
      "title": "Test investigator",
      "cwd": "/home/user/project/.worktrees/test-investigator",
      "additionalDirectories": []
    }
  }
}
```

```json
{
  "jsonrpc": "2.0",
  "method": "session/update",
  "params": {
    "sessionId": "sess_child_1",
    "update": {
      "sessionUpdate": "session_message",
      "messageId": "msg_from_parent_1",
      "senderSessionId": "sess_parent",
      "recipientSessionId": "sess_child_1",
      "senderMessageId": "msg_to_child_1",
      "content": [
        {
          "type": "text",
          "text": "Find out why the integration tests fail on Windows."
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
    "sessionId": "sess_parent",
    "update": {
      "sessionUpdate": "subagent_update",
      "sessionId": "sess_child_1",
      "state": {
        "state": "idle",
        "stopReason": "end_turn"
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
    "sessionId": "sess_parent",
    "update": {
      "sessionUpdate": "subagent_update",
      "sessionId": "sess_child_1",
      "state": {
        "state": "idle",
        "stopReason": "error",
        "error": {
          "code": -32000,
          "message": "Authentication required"
        }
      }
    }
  }
}
```

```json
{
  "jsonrpc": "2.0",
  "method": "session/cancel",
  "params": {
    "sessionId": "sess_child_1"
  }
}
```

## 校注
- 可以用三个独立状态理解子条目：是否有历史记录、当前活动是否确认、当前允许哪些动作。
- 父的 `end_turn` 不能代表所有子工作已结束。断线也不会生成子工作的终态。
- 表示子状态的 `idle` 与工具的 `completed` 作用不同。

---

[官方原页](https://agentclientprotocol.com/protocol/v1/subagents) · [固定版本原文](https://github.com/agentclientprotocol/agent-client-protocol/blob/927e31867b31b1e3c961c7edee7e3680b90be718/docs/protocol/v1/subagents.mdx) · [返回目录](../README.md)
