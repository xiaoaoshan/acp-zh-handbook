# 身份验证

初始化响应的 `authMethods` 公告可用认证方式。每种方式有一个 ID，由其类型确定客户端的操作流程。若 Agent 支持结束认证状态，也会公告 `agentCapabilities.auth.logout`。

## 公告身份验证

每种认证方式都有 `id`。只有采用协议驱动流程的方式才把该 ID 传给 `authenticate`。未提供 `type` 时按 `agent` 处理，由 Agent 完成认证。`terminal` 方式让客户端交互式启动已配置的 Agent 程序。只有客户端在握手中将 `clientCapabilities.auth.terminal` 设为真时，Agent 才可公告该方式。`logout` 能力省略或为 `null` 时客户端不得调用退出方法，`{}` 表示支持。

## 协议驱动的身份验证

需要认证且用户选择协议驱动方式时，客户端调用 `authenticate` 并将已公告的 ID 放入 `methodId`。不得传入终端方式的 ID。成功时 Agent 返回空结果，之后客户端可创建此前被 `auth_required` 拦下的会话。

## 终端身份验证

1. 以同一个已配置的 Agent 程序和基础启动配置，另外启动一个交互进程。
2. 追加认证方式的 `args` 并应用 `env`，覆盖同名基础环境变量。
3. 向用户展示终端并等待退出，退出状态 0 表示成功，其余退出、终止或取消表示失败。
4. 成功后重新建立 ACP 连接并初始化。

认证描述不能指定可执行程序，客户端从自身配置获取。Agent 应提供完成登录后即退出的参数。ACP 不定义用输出文字判断成功的规则，额外规则只能作为实现扩展。终端认证进程独立于 ACP 连接，不能为同一终端方式再发送 `authenticate`。

### 启动安全

客户端应把参数逐个传给进程，避免构造由 Shell 重解释的命令串；如果启动目标会重新解析参数，宜避免提供此模式。改变程序查找、动态加载、解释器或 Shell 启动、代理及 TLS 信任的环境变量不应在未经批准时应用。应在启动前展示将追加的参数和环境变量，变量值不应包含秘密。

## 退出登录与活跃会话

`logout` 成功返回空结果。此后新建受认证保护的会话须重新登录。现有会话可能由 Agent 终止、保持运行或在后续操作返回认证错误，客户端应能处理这些差异，并在需要时引导重认证。

## 原文示例

以下按原页出现顺序保留报文、命令或流程图，字段和值保持原样。片段需结合该页上下文阅读。

```mermaid
sequenceDiagram
    participant Client
    participant Agent
    participant Login as Interactive login process

    Client->>Agent: initialize
    Agent-->>Client: initialize response (authMethods, auth.logout)

    alt Agent handles login
        Client->>Agent: authenticate (methodId)
        Agent-->>Client: authenticate response
    else Terminal authentication
        Client->>Login: launch configured Agent program
        Login-->>Client: login succeeds
        Client->>Agent: reconnect and initialize
    end

    Note over Client,Agent: Authenticated requests may proceed

    alt User logs out
        Client->>Agent: logout
        Agent-->>Client: logout response
    end

    Note over Client,Agent: New sessions require authentication again
```

```json
{
  "jsonrpc": "2.0",
  "id": 0,
  "result": {
    "protocolVersion": 1,
    "agentCapabilities": {
      "auth": {
        "logout": {}
      }
    },
    "authMethods": [
      {
        "id": "agent-login",
        "name": "Agent login",
        "description": "Sign in using the agent's login flow"
      }
    ]
  }
}
```

```json
{
  "id": "agent-login",
  "name": "Agent login",
  "description": "Sign in using the agent's login flow"
}
```

```json
{
  "id": "terminal-login",
  "name": "Log in from the terminal",
  "type": "terminal",
  "args": ["--login"],
  "env": {
    "ACP_INTERACTIVE_LOGIN": "1"
  }
}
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
      }
    }
  }
}
```

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "method": "authenticate",
  "params": {
    "methodId": "agent-login"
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
  "id": 2,
  "method": "logout",
  "params": {}
}
```

```json
{
  "jsonrpc": "2.0",
  "id": 2,
  "result": {}
}
```

## 校注
- 认证回答「能否进入服务」，`session/request_permission` 回答「是否允许某项具体操作」。
- `auth.terminal` 与提供 `terminal/*` 的 `clientCapabilities.terminal` 分别是登录和工作任务能力。

---

[官方原页](https://agentclientprotocol.com/protocol/v1/authentication) · [固定版本原文](https://github.com/agentclientprotocol/agent-client-protocol/blob/927e31867b31b1e3c961c7edee7e3680b90be718/docs/protocol/v1/authentication.mdx) · [返回目录](../README.md)
