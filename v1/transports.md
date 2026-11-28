# 传输

ACP 使用 JSON-RPC 对消息编码，消息必须为 UTF-8。规范目前定义的 Agent 与客户端传输方式是 stdio，即通过标准输入、标准输出通信。基于 Streamable HTTP 的远程传输在提案中定义。客户端与 Agent 在可行时应该支持 stdio，也可以实现自定义传输。

## 标准输入与输出

客户端启动 Agent 子进程。Agent 从 stdin 读取请求、响应和通知，通过 stdout 发送同样三类消息。每条消息用实际换行分隔，单条消息中不得含未转义的换行。Agent 可以把 UTF-8 日志写到 stderr，客户端可收集、转发或忽略。Agent 的 stdout 和客户端写入 Agent 的 stdin 都只能承载有效协议消息。

## 自定义传输

任意可双向交换消息的通信通道均可承载 ACP，自定义实现必须保留 JSON-RPC 的消息形态和 ACP 生命周期，并应该说明如何建连、交换消息。

## 原文示例

以下按原页出现顺序保留报文、命令或流程图，字段和值保持原样。片段需结合该页上下文阅读。

```mermaid
sequenceDiagram
    participant Client
    participant Agent Process

    Client->>+Agent Process: Launch subprocess
    loop Message Exchange
        Client->>Agent Process: Write to stdin
        Agent Process->>Client: Write to stdout
        Agent Process--)Client: Optional logs on stderr
    end
    Client->>Agent Process: Close stdin, terminate subprocess
    deactivate Agent Process
```

## 校注
- [导言](../guide/introduction.md)讲远程使用方向，本页描述 v1 稳定规范的互操作边界。MCP 的 HTTP 或 SSE 能力也不能推导 ACP 已协商同类传输。
- I/O 回调一次可能收到半行或多行。应先切出完整消息，再解析。JSON 字符串中的转义换行是正常数据，普通文本日志写入 stdout 则可能破坏分帧。

---

[官方原页](https://agentclientprotocol.com/protocol/v1/transports) · [固定版本原文](https://github.com/agentclientprotocol/agent-client-protocol/blob/927e31867b31b1e3c961c7edee7e3680b90be718/docs/protocol/v1/transports.mdx) · [返回目录](../README.md)
