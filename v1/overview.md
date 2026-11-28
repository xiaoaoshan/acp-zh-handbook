# 协议总览

Agent 客户端协议通过双方可调用的方法和可发送的事件通知，让 Agent 与客户端通信。规范页和 Schema 中，以全大写出现的 MUST、SHOULD、MAY 及其否定形式按 RFC 2119 与 RFC 8174 解释。本译本分别使用「必须」「应该」「可以」，MUST NOT 译为「不得」。

## 通信模型

ACP 遵循 JSON-RPC 2.0。方法调用由请求及响应组成，响应返回结果或错误。通知单向发出，并无对应响应。请求方向和通知方向由具体方法决定。

## 消息流

1. **初始化。** 客户端先发送 `initialize`。如果 Agent 要求身份验证，完成已公布的流程，例如调用 `authenticate`，或者单独启动登录进程、成功后重连。
2. **设置会话。** 用 `session/new` 开始新会话，或在支持时用 `session/load` 恢复并重放既有会话。
3. **提示回合。** 客户端发送 `session/prompt`。Agent 用 `session/update` 报告进展，可以发出文件操作或权限请求。客户端可发 `session/cancel` 中断。结束时 Agent 响应原始提示请求，并给出停止原因。

## Agent

Agent 使用模型和工具处理开发任务，本地部署时通常是客户端的子进程。基础请求包括 `initialize`、需要身份验证时使用的 `authenticate`、`session/new` 和 `session/prompt`。可选方法受协议各章约束，例如支持 `loadSession` 时的 `session/load`，支持 `agentCapabilities.auth.logout` 时的 `logout`，以及 Agent 提供会话模式时的 `session/set_mode`。`session/cancel` 是 Agent 接收的通知。

## 客户端

客户端连接用户、Agent 和工作环境，常见形式为代码编辑器或其他交互界面。它处理用户交互并控制资源访问。`session/request_permission` 是客户端处理的基础请求。文件访问、终端、信息征询都要求其对应能力。客户端接收 `session/update`，也可能收到外部 URL 流程完成时的 `elicitation/complete` 通知。

## 参数、错误和约定

协议中的文件路径必须为绝对路径，行号从 1 开始。JSON-RPC 错误以 `error` 返回，详见[错误](error.md)。使用方法所属的正文和 Schema 了解哪些字段可省略、可为空或必须填写。扩展方法和元数据有保留命名规则，详见[扩展性](extensibility.md)。

## 校注
- `session/update` 可以独立于正在运行的回合出现，例如会话加载时回放历史。不要把它一律绑定到最近一个请求 ID。
- 例子中「初始化」是协议握手过程，进程启动属于传输层。看到进程已启动仍要等握手完成。
- 同一层的字段有时分别指「支持」「已启用」「已授权」，具体含义逐方法判定。

---

[官方原页](https://agentclientprotocol.com/protocol/v1/overview) · [固定版本原文](https://github.com/agentclientprotocol/agent-client-protocol/blob/927e31867b31b1e3c961c7edee7e3680b90be718/docs/protocol/v1/overview.mdx) · [返回目录](../README.md)
