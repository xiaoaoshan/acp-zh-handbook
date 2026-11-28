# 会话设置

会话是一段有自己上下文、历史和状态的对话。客户端必须先初始化连接。若 Agent 要求认证，`session/new` 可能先返回 `auth_required`，完成认证后再建会话。

## 新建会话

`session/new` 包含会话工作目录 `cwd` 与 Agent 应连接的 `mcpServers`。Agent 必须返回唯一会话 ID。该 ID 由 Agent 提供，用于后续会话操作。

## 加载会话

客户端必须先确认初始化响应中的 `loadSession` 为真。调用 `session/load` 时提供会话 ID、工作目录和 MCP 服务器配置。Agent 必须以 `session/update` 回放完整对话，在全部历史条目送出后再响应加载请求。回放期间，压缩仍遵循接收方能力和实时传输的补丁语义。实时通知通常不回放；如果加载后原情况依旧存在，可以在客户端已公告支持时另发新通知。回放中提供的消息 ID 仍是不透明标识。加载结果还可以给出模式、模型或会话配置状态。

## 恢复会话

先确认 `sessionCapabilities.resume`。`session/resume` 恢复已有上下文并重连所指定的 MCP 服务，在可继续交互时给出响应。Agent 不得在该响应前借这个方法重放历史。调用仍需会话 ID、工作目录与 MCP 配置。

## 关闭活跃会话

先确认 `sessionCapabilities.close`，用 `session/close` 和会话 ID 关闭。Agent 必须按取消回合的语义停止进行中的工作，再释放会话资源。重复关闭未知或已关闭会话应该返回空结果，客户端应把对应 `-32002` 视为关闭成功。退出活跃状态与从列表删除已保存历史各有方法。

## 附加工作区根

支持 `sessionCapabilities.additionalDirectories` 时，客户端可提供 `additionalDirectories`。每一项必须是绝对路径。加载或恢复必须重发完整期望列表，允许与此前的列表不同，但所传 `cwd` 必须匹配会话的 `cwd`。省略或空数组都不会自动恢复旧的附加根。

## 系统提示

在 Agent 公告 `sessionCapabilities.systemPrompt` 后才可传 `systemPrompt`。`append` 追加系统级说明，`override` 替换 Agent 内置的默认说明，并需要单独公告 `mode.override`。只使用 Agent 已公告的模式，内容块只用文本。Agent 可以保留额外提供的工作区和环境说明；替换默认提示不会自动修改工具、权限或会话配置。恢复时省略该字段，Agent 可采用之前保存的提示或自身默认值；当提示发生变化，应应用新值，如果立即应用会影响缓存或已保留推理，可以延后到重建提示时。不支持的模式、内容或大小必须返回错误，不能先创建、恢复或加载会话再忽略问题。推荐无效参数错误 `-32602`。

## 会话 ID、工作目录与安全

会话 ID 是不透明标识，以 Agent 返回值为准。`cwd` 必须为绝对目录，必须作为会话的工作位置、相对路径解析基准和有效根的一员，不随启动 Agent 子进程的目录变化。附加根扩展工作范围。客户端处理文件、终端和 URL 等请求时仍应根据真实路径和本地策略限制范围，不能从字面路径前缀推导访问权。工作区根只有在沙箱执行限制时才真正约束 Shell 命令。

## MCP 服务器

Agent 依客户端给出的列表接入 MCP 服务器。stdio 配置给出进程、参数和环境；HTTP 与 SSE 配置给出服务 URL 与可选认证头等配置。客户端必须按 Agent 公告的 MCP 传输能力选用 HTTP、SSE。stdio 是基本传输配置。Agent 应连接客户端列出的所有服务器。执行 stdio 命令时宜将参数分别传入且不经过 Shell。工作区文件或 Agent 输出提出的服务配置，应先让用户审阅确切命令、参数和环境变量名。环境变量与请求头的值应作为凭据处理，避免进入模型上下文、日志、持久化记录、错误、会话更新和命令行。请求头只应发往配置的源站。客户端若持久化服务器配置，应将凭据存于操作系统的秘密存储。

## 原文示例

以下按原页出现顺序保留报文、命令或流程图，字段和值保持原样。片段需结合该页上下文阅读。

```mermaid
sequenceDiagram
    participant Client
    participant Agent

    Note over Agent,Client: Initialized

    alt
        Client->>Agent: session/new
        Note over Agent: Create session context
        Note over Agent: Connect to MCP servers
        Agent-->>Client: session/new response (sessionId)
    else
        Client->>Agent: session/load (sessionId)
        Note over Agent: Restore session context
        Note over Agent: Connect to MCP servers
        Note over Agent,Client: Replay conversation history...
        Agent->>Client: session/update
        Agent->>Client: session/update
        Note over Agent,Client: All content streamed
        Agent-->>Client: session/load response
    else
        Client->>Agent: session/resume (sessionId)
        Note over Agent: Restore session context
        Note over Agent: Connect to MCP servers
        Agent-->>Client: session/resume response
    end

    Note over Client,Agent: Ready for prompts
```

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "method": "session/new",
  "params": {
    "cwd": "/home/user/project",
    "mcpServers": [
      {
        "name": "filesystem",
        "command": "/path/to/mcp-server",
        "args": ["--stdio"],
        "env": []
      }
    ]
  }
}
```

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "result": {
    "sessionId": "sess_abc123def456"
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
      "loadSession": true
    }
  }
}
```

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "method": "session/load",
  "params": {
    "sessionId": "sess_789xyz",
    "cwd": "/home/user/project",
    "mcpServers": [
      {
        "name": "filesystem",
        "command": "/path/to/mcp-server",
        "args": ["--mode", "filesystem"],
        "env": []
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
    "sessionId": "sess_789xyz",
    "update": {
      "sessionUpdate": "user_message_chunk",
      "messageId": "msg_user_8f7a1",
      "content": {
        "type": "text",
        "text": "What's the capital of France?"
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
    "sessionId": "sess_789xyz",
    "update": {
      "sessionUpdate": "agent_message_chunk",
      "messageId": "msg_agent_c42b9",
      "content": {
        "type": "text",
        "text": "The capital of France is Paris."
      }
    }
  }
}
```

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "result": {}
}
```

```json
{
  "jsonrpc": "2.0",
  "id": 0,
  "result": {
    "protocolVersion": 1,
    "agentCapabilities": {
      "sessionCapabilities": {
        "resume": {}
      }
    }
  }
}
```

```json
{
  "jsonrpc": "2.0",
  "id": 2,
  "method": "session/resume",
  "params": {
    "sessionId": "sess_789xyz",
    "cwd": "/home/user/project",
    "mcpServers": [
      {
        "name": "filesystem",
        "command": "/path/to/mcp-server",
        "args": ["--mode", "filesystem"],
        "env": []
      }
    ]
  }
}
```

```json
{
  "jsonrpc": "2.0",
  "id": 2,
  "result": {}
}
```

```json
{
  "jsonrpc": "2.0",
  "id": 0,
  "result": {
    "protocolVersion": 1,
    "agentCapabilities": {
      "sessionCapabilities": {
        "close": {}
      }
    }
  }
}
```

```json
{
  "jsonrpc": "2.0",
  "id": 2,
  "method": "session/close",
  "params": {
    "sessionId": "sess_789xyz"
  }
}
```

```json
{
  "jsonrpc": "2.0",
  "id": 2,
  "result": {}
}
```

```json
{
  "jsonrpc": "2.0",
  "id": 2,
  "method": "session/load",
  "params": {
    "sessionId": "sess_789xyz",
    "cwd": "/home/user/project",
    "additionalDirectories": [
      "/home/user/shared-lib",
      "/home/user/product-docs"
    ],
    "mcpServers": []
  }
}
```

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "method": "session/new",
  "params": {
    "cwd": "/home/user/project",
    "mcpServers": [],
    "systemPrompt": {
      "mode": "append",
      "content": [
        {
          "type": "text",
          "text": "You are a code review specialist. Focus on security issues."
        }
      ]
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
      "sessionCapabilities": {
        "systemPrompt": {
          "mode": { "override": {} }
        }
      }
    }
  }
}
```

```json
{
  "name": "filesystem",
  "command": "/path/to/mcp-server",
  "args": ["--stdio"],
  "env": [
    {
      "name": "API_KEY",
      "value": "secret123"
    }
  ]
}
```

```json
{
  "type": "http",
  "name": "api-server",
  "url": "https://api.example.com/mcp",
  "headers": [
    {
      "name": "Authorization",
      "value": "Bearer token123"
    },
    {
      "name": "Content-Type",
      "value": "application/json"
    }
  ]
}
```

```json
{
  "type": "sse",
  "name": "event-stream",
  "url": "https://events.example.com/mcp",
  "headers": [
    {
      "name": "X-API-Key",
      "value": "apikey456"
    }
  ]
}
```

```json
{
  "jsonrpc": "2.0",
  "id": 0,
  "result": {
    "protocolVersion": 1,
    "agentCapabilities": {
      "mcpCapabilities": {
        "http": true,
        "sse": true
      }
    }
  }
}
```

## 校注
- 三个近似动词分别记成「新建」「恢复且回放」「恢复但不回放」。持久化的本地界面已有记录时，`resume` 能避免重复渲染历史。
- 这里的 MCP HTTP/SSE 连接发生在 Agent 和 MCP 服务器之间。ACP 客户端到 Agent 的连接见[传输](transports.md)。
- 根目录是客户端判断资源访问的输入之一。Agent 通过 `cwd` 描述的工作范围不能取代客户端的授权。

---

[官方原页](https://agentclientprotocol.com/protocol/v1/session-setup) · [固定版本原文](https://github.com/agentclientprotocol/agent-client-protocol/blob/927e31867b31b1e3c961c7edee7e3680b90be718/docs/protocol/v1/session-setup.mdx) · [返回目录](../README.md)
