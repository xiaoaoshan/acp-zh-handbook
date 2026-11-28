# 请求取消

JSON-RPC 2.0 规定请求与响应，但没有定义标准取消机制。ACP 因此定义可选的取消通知。

## `$/cancel_request` 通知

发出方以原请求 ID 指定取消目标。支持方可以取消相应活动及其子活动，也可以先发完待发通知。收到通知的支持方必须以适当结果或 `-32800` 错误响应原请求。例如回合可以返回 `stopReason: "cancelled"`，权限请求可以返回取消结果。调用方可以等待该响应，以便完成有确认的取消处理。有些实现无法处理通用取消，协议也允许特定功能通过自己的方法取消。

## 内部取消

执行方也可能因超时、资源不足、用户关闭编辑器等原因自行终止请求。规范建议发与取消一致的 `-32800` 错误，并保持取消语义一致。

## 级联取消

Agent 可以把取消传播到未完成的终端请求，但这种传播不是自动保证。客户端主动取消回合时，仍必须按提示回合规则取消未结的权限请求，无需等待通用取消通知。

## 原文示例

以下按原页出现顺序保留报文、命令或流程图，字段和值保持原样。片段需结合该页上下文阅读。

```mermaid
sequenceDiagram
    participant Client
    participant Agent

    Note over Client,Agent: 1. Session prompt in progress
    Client->>Agent: session/prompt (id=1, "Analyze file X")
    Agent-->>Client: session/update (agent started processing)

    Note over Client,Agent: 2. Agent makes concurrent requests
    Agent->>Client: terminal/create (id=2, "grep pattern file.txt")
    Agent->>Client: session/request_permission (id=3, "read sensitive file")

    Note over Client,Agent: 3. Client cancels the prompt turn
    Client->>Agent: session/cancel (sessionId)
    Client->>Agent: response to id=3 (outcome: cancelled)

    opt 4. Agent propagates cancellation to the terminal request
        Agent->>Client: $/cancel_request (requestId=2)
    end

    Note over Client,Agent: 5. Terminal request is cancelled in this example
    Client->>Agent: response to id=2 (error -32800 "Cancelled")

    Note over Client,Agent: 6. Agent completes prompt cancellation
    Agent->>Client: response to id=1 (stopReason: "cancelled")
```

## 校注
- `$/cancel_request` 指向 RPC 的 `id`。`session/cancel` 指向 `sessionId`。二者通知本身都没有响应，等待的是原请求的结果。
- 特定方法已经定义取消结果时，以该方法的语义为准，例如提示回合返回 `stopReason`。

---

[官方原页](https://agentclientprotocol.com/protocol/v1/cancellation) · [固定版本原文](https://github.com/agentclientprotocol/agent-client-protocol/blob/927e31867b31b1e3c961c7edee7e3680b90be718/docs/protocol/v1/cancellation.mdx) · [返回目录](../README.md)
