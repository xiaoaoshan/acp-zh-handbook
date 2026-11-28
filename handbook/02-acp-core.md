# 第 2 章　ACP v1 核心协议

## 想象双方各有一叠编号便签

编辑器写一张 7 号便签，请 Agent 补 README。Agent 可以先发几条进度，再拿自己的 7 号便签问「可以写文件吗？」。编辑器的请求和 Agent 的请求方向相反，编号相同也不会混淆。重要的是知道便签来自谁、有没有要求答复。

| 消息 | 特征 | 例子 |
| --- | --- | --- |
| 请求 | 有方法名和请求 ID，期待响应 | 客户端发 `session/prompt` |
| 通知 | 有方法名，无请求 ID，无响应 | Agent 发 `session/update` |
| 响应 | 使用原请求的 ID，有 `result` 或 `error` | Agent 回应原来的 `session/prompt` |

JSON-RPC 版本字段 `jsonrpc` 是字符串 `"2.0"`，ACP 协议版本 `protocolVersion` 是握手中的数字。请求 ID 管请求和响应，`sessionId` 管会话归属，`toolCallId` 管工具条目的后续更新。三个编号各有用途。[ACP 总览](https://agentclientprotocol.com/protocol/v1/overview) · [JSON-RPC 2.0](https://www.jsonrpc.org/specification)

## 从连接到第一轮结束

下面是独立编写的最小教学报文。每行都是一条消息，箭头方向以分组标题为准。示例目录是绝对路径。实现时应以生产版本 Schema 校验消息。

### 1. 客户端与 Agent 协商

客户端 → Agent

```json
{"jsonrpc":"2.0","id":1,"method":"initialize","params":{"protocolVersion":1,"clientCapabilities":{},"clientInfo":{"name":"readme-demo","version":"0.1.0"}}}
```

Agent → 客户端

```json
{"jsonrpc":"2.0","id":1,"result":{"protocolVersion":1,"agentCapabilities":{},"authMethods":[]}}
```

初始化必须先于创建会话。客户端提交它支持的最新版本。Agent 必须优先返回请求值（若支持），否则返回它支持的最新版本。客户端若不支持对方返回的版本，应该关闭连接并告诉用户。能力字段可选，缺省能力按不支持处理。能力说明实现能做什么，用户是否准许某项具体操作需要另行判断。[初始化规范](https://agentclientprotocol.com/protocol/v1/initialization)

Agent 若要求身份验证，客户端按其广告的方式处理。有些方式用 `authenticate` 请求，有些通过单独启动终端完成。示例里没有认证步骤。[认证规范](https://agentclientprotocol.com/protocol/v1/authentication)

### 2. 客户端创建会话

客户端 → Agent

```json
{"jsonrpc":"2.0","id":2,"method":"session/new","params":{"cwd":"/workspace/demo","mcpServers":[]}}
```

Agent → 客户端

```json
{"jsonrpc":"2.0","id":2,"result":{"sessionId":"demo-session"}}
```

把 `cwd` 想成这一轮工作所处的项目目录。`mcpServers` 用于向 Agent 提供该会话可接入的 MCP 服务器配置。后续使用 Agent 返回的 `sessionId`，客户端不需要自己推导它。[会话设置规范](https://agentclientprotocol.com/protocol/v1/session-setup)

### 3. 客户端提交问题，Agent 更新进度

客户端 → Agent

```json
{"jsonrpc":"2.0","id":3,"method":"session/prompt","params":{"sessionId":"demo-session","prompt":[{"type":"text","text":"请建议怎样给 README 增加启动说明。"}]}}
```

Agent → 客户端，可以发送多条更新

```json
{"jsonrpc":"2.0","method":"session/update","params":{"sessionId":"demo-session","update":{"sessionUpdate":"agent_message_chunk","content":{"type":"text","text":"建议增加一个「启动」小节。"}}}}
```

这里使用内容块数组，未来同一条消息可以有多种内容。Agent 必须支持提示里的文本和资源链接。图片、音频和嵌入资源需要检查相应能力。更新还可以表达工具、计划等结构化信息，界面按类型显示。可选的 `messageId` 用于把多个消息块组成同一条消息。[内容规范](https://agentclientprotocol.com/protocol/v1/content) · [提示回合规范](https://agentclientprotocol.com/protocol/v1/prompt-turn)

### 4. Agent 完成回合

Agent → 客户端

```json
{"jsonrpc":"2.0","id":3,"result":{"stopReason":"end_turn"}}
```

流式文字已经在之前的通知中发送。到达这个响应，客户端才知道编号 3 的请求结束。如果 Agent 在中途发出权限请求，客户端需要在等待编号 3 的同时，正常回答 Agent 的请求。双向通信允许两边同时有各自未完成的请求。

| `stopReason` | 中文含义 |
| --- | --- |
| `end_turn` | 模型自然停止，未继续请求工具 |
| `max_tokens` | 达到 token 上限 |
| `max_turn_requests` | 达到本回合的模型请求次数上限 |
| `refusal` | Agent 拒绝继续 |
| `cancelled` | 客户端取消本回合 |

## 取消回合和取消一条 RPC

点击界面「停止」时，客户端可以发 `session/cancel` 通知，带 `sessionId`，没有请求 ID。客户端必须用 `cancelled` 结果回复待处理的权限请求，应该预先把本轮未完成的工具调用标为取消，并继续接收有关工具的后续更新。Agent 应尽快停止活动，可发送剩余更新，随后必须回复原来的 `session/prompt`，其 `stopReason` 为 `cancelled`。末尾收到的是**原提交的响应**。[回合取消规范](https://agentclientprotocol.com/protocol/v1/prompt-turn#cancellation)

`$/cancel_request` 则指向一个 RPC 请求 ID，支持它是可选的。支持方对原来的请求仍须给出合适的结果或 `-32800` 错误。本地连接断开、Agent 确认取消、用户点了取消，是三种可以单独记录的事件。[请求取消规范](https://agentclientprotocol.com/protocol/v1/cancellation)

## 一次授权如何插进正在运行的回合

为了观察双向请求，假设同一轮还允许 Agent 提出编辑。它先发工具通知，然后向客户端提出授权请求。下面两行都是 Agent → 客户端。

```json
{"jsonrpc":"2.0","method":"session/update","params":{"sessionId":"demo-session","update":{"sessionUpdate":"tool_call","toolCallId":"edit-readme","title":"编辑 README","kind":"edit","status":"pending"}}}
{"jsonrpc":"2.0","id":3,"method":"session/request_permission","params":{"sessionId":"demo-session","toolCall":{"toolCallId":"edit-readme","locations":[{"path":"/workspace/demo/README.md"}]},"options":[{"optionId":"ok","name":"仅允许本次","kind":"allow_once"},{"optionId":"no","name":"拒绝本次","kind":"reject_once"}]}}
```

用户点允许。客户端 → Agent：

```json
{"jsonrpc":"2.0","id":3,"result":{"outcome":{"outcome":"selected","optionId":"ok"}}}
```

此处的 `3` 回答的是 **Agent 发来的授权请求**。Agent 处理完工具后，仍需从另一方向回答 **客户端发出的提示请求**。上面的「回合结束」示例放在这一段之后读即可。用于展示的 `name` 能翻译成中文，协议枚举 `kind` 和选项的 `optionId` 要按原值处理。

若用户没有点允许而是按了停止，可以沿另一条路径走。客户端发取消通知并回应悬挂的授权请求，这两行都是客户端 → Agent：

```json
{"jsonrpc":"2.0","method":"session/cancel","params":{"sessionId":"demo-session"}}
{"jsonrpc":"2.0","id":3,"result":{"outcome":{"outcome":"cancelled"}}}
```

Agent 完成取消后 → 客户端：

```json
{"jsonrpc":"2.0","id":3,"result":{"stopReason":"cancelled"}}
```

两条带 `3` 的响应各归各的请求。试着在纸上画两个「等待中」清单，各由最初发出请求的一方持有，再把对应条目划掉。[工具授权](https://agentclientprotocol.com/protocol/v1/tool-calls#requesting-permission) · [回合取消](https://agentclientprotocol.com/protocol/v1/prompt-turn#cancellation)

## stdio 如何分出一条条消息

客户端启动 Agent 子进程，发出的消息写进子进程 stdin，从 stdout 收回消息。UTF-8 编码，每条 JSON-RPC 消息以换行分隔，消息内部不能出现未转义的实际换行。字符串里的转义序列 `\n` 可以表达文本换行。stdout 保持为协议流，诊断日志可以写到 stderr。

一次操作系统读取可能拿到半条消息，也可能一次收到三条半。所以接收端先保留残片，按换行提取完整行，再解析 JSON。浏览器或网络环境可通过自定义双向传输实现同样的消息与生命周期。远程传输的标准化进展请看官方传输页，不能从自定义传输的存在推断任意两端天然互通。[传输规范](https://agentclientprotocol.com/protocol/v1/transports)

[下一章　ACP v1 中文功能参考](03-acp-reference.md)
