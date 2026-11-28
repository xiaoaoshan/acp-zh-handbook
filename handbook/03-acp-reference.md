# 第 3 章　ACP v1 中文功能参考

上章走完了最小回合。本章按用途解释其余规范。**必须**表示合规要求，**应该**表示有充分理由才偏离的建议，**可以**表示允许选择。字段名保持英文，方便抓到报文时直接搜索。

## 1. 会话的生命周期

假设你昨天和 Agent 讨论过 README。今天有人只想接着问，有人还想在界面里看到之前的整段对话。ACP 让这两种需求各有一个动作。

| 方法 | 中文语义 | 能力和边界 |
| --- | --- | --- |
| `session/new` | 创建会话并返回 ID | 初始化后可调用，传项目 `cwd` 和 MCP 配置 |
| `session/load` | 加载会话并回放历史 | 先检查 `loadSession`，Agent 必须用 `session/update` 回放历史，随后回应加载请求 |
| `session/resume` | 恢复会话以继续工作 | 先检查 `sessionCapabilities.resume`，Agent 必须避免回放历史，恢复就绪后响应 |
| `session/list` | 获取会话列表 | 先检查 `sessionCapabilities.list`，可传 `cwd` 过滤，也可用 `cursor` 分页 |
| `session/close` | 结束连接上的活跃会话、停止活动并释放资源 | 先检查 `sessionCapabilities.close`，已保存历史是否存在是另一件事 |
| `session/delete` | 从会话列表删除会话，可软删或硬删 | 先检查 `sessionCapabilities.delete`，重复删除应静默成功 |

分页的 `nextCursor` 是不透明值。客户端必须原样使用、不解析或持久化，缺失意味着已经到末页。Agent 还可以用 `session_info_update` 报送会话元数据。打开另一个窗口或结束进程之后，旧 `sessionId` 是否可用取决于它是否在当前连接上处于活跃状态以及 Agent 的恢复能力。[会话设置](https://agentclientprotocol.com/protocol/v1/session-setup) · [会话列表](https://agentclientprotocol.com/protocol/v1/session-list) · [会话删除](https://agentclientprotocol.com/protocol/v1/session-delete)

工作区通常由绝对路径 `cwd` 和协商支持后发送的 `additionalDirectories` 组成。加载或恢复时客户端必须重发所需的完整附加目录列表，省略表示没有附加目录。Agent 明确声明支持后才可传 `systemPrompt`，`append` 增补说明，`override` 需要单独能力。新增说明不自动改变文件权限或工具范围。`mcpServers` 描述 Agent 可连接的 MCP 服务，stdio、HTTP、SSE 各有各的配置和适用条件。它与第 2 章讲的 **ACP 连接本身**是两条不同的通信路径。[会话工作区、系统提示与 MCP](https://agentclientprotocol.com/protocol/v1/session-setup)

## 2. 内容、工具与权限

文本块用 `type: "text"` 表示，可用 Markdown。`resource_link` 表示可引用的资源地址。`image`、`audio`、`resource` 分别表示图像、音频及嵌入资源，作为提示内容时要根据 Agent 声明的能力选用。把图像变成一串任意文本并不能保留其协议语义。[内容](https://agentclientprotocol.com/protocol/v1/content) · [提示能力](https://agentclientprotocol.com/protocol/v1/initialization#prompt-capabilities)

设想 Agent 准备编辑 `README.md`。它先发 `tool_call` 通知，引入一个 `toolCallId`，后续用 `tool_call_update` 更新同一条记录。通常可见 `pending`、`in_progress`、`completed`、`failed`。客户端发出回合取消时，还可把未完成的条目显示为已取消。更新可携带普通内容、差异、终端引用，或在协商支持时携带会话引用。界面应按工具 ID 更新，标题相同的两个工具仍可能是两条记录。

若需要用户授权，Agent 向客户端发 `session/request_permission` 请求，带候选选项。客户端回应原请求 ID，按用户选择返回 `{"outcome":{"outcome":"selected","optionId":"allow-once"}}` 这样的结果。若回合被取消，响应结果为 `{"outcome":{"outcome":"cancelled"}}`。`optionId` 来自请求中给定的选项。可以存在仅本次允许、始终允许、仅本次拒绝、始终拒绝等语义。界面应准确展示将操作的文件、命令和权限范围。工具的标题只是 Agent 提供的描述，自动决策不能只凭标题。[工具调用与权限](https://agentclientprotocol.com/protocol/v1/tool-calls)

## 3. Agent 请客户端执行操作

如果 Agent 在另一个环境运行，客户端可能是唯一能读到本地未保存内容的一方。ACP 允许客户端按能力提供操作，由客户端处理访问判断。

| 方法 | 请求方向 | 实际作用 |
| --- | --- | --- |
| `fs/read_text_file` | Agent → 客户端 | 根据绝对路径读取文本，可带起始行和行数限制，行号从 1 开始 |
| `fs/write_text_file` | Agent → 客户端 | 根据绝对路径写入指定文本 |
| `terminal/create` | Agent → 客户端 | 用命令及参数启动操作，返回终端 ID |
| `terminal/output` | Agent → 客户端 | 读取当前输出快照、截断标志和可用的退出信息 |
| `terminal/wait_for_exit` | Agent → 客户端 | 等待命令结束并获得退出信息 |
| `terminal/kill` | Agent → 客户端 | 停止命令，仍可使用终端 ID |
| `terminal/release` | Agent → 客户端 | 释放终端资源，必要时停止运行中的命令 |

读写能力分开声明。客户端可在读取时提供编辑器缓冲区里的未保存内容。终端能力缺失时，Agent 不得调用这些终端方法。终端输出按约定可设字节上限，截断必须保留字符边界。`kill` 后仍需要 `release`，如同停下工作和归还设备是两个动作。文档推荐按真实工作区根和实际参数实施本地权限，不能仅相信看上去位于某个目录下的路径。[文件系统](https://agentclientprotocol.com/protocol/v1/file-system) · [终端](https://agentclientprotocol.com/protocol/v1/terminals) · [工作区根安全](https://agentclientprotocol.com/protocol/v1/session-setup#workspace-root-security)

## 4. 认证、授权和向用户提问

| 场景 | 适用机制 |
| --- | --- |
| Agent 要用户先登录 | `initialize` 公告的 `authMethods` |
| Agent 想改一个文件，需要用户同意 | `session/request_permission` |
| Agent 想问文档应面向哪个读者群 | `elicitation/create` 的表单模式 |
| Agent 要用户在外部页面完成敏感交互 | 协商支持后的 URL 模式 |

认证方式由 Agent 公告。协议式认证用 `authenticate`，终端式认证按公告单独启动终端流程，不能把终端方式当成 `authenticate` 参数。`logout` 依赖 Agent 声明退出登录能力，既有会话可能受影响。认证成功表示身份条件满足，是否允许本次文件操作由授权流程决定。[认证](https://agentclientprotocol.com/protocol/v1/authentication)

信息征询必须使用客户端已声明的模式，界面要告诉用户是谁在问，以及将发送什么，并让用户审核修改。表单不得索取可用于访问资源的秘密凭据。URL 模式需要显示目标主机，跳转前征得用户同意。回答可以是 `accept`、`decline` 或 `cancel`。外部交互完成后，Agent 可能用 `elicitation/complete` 通知，客户端使用不透明的 `elicitationId` 关联。接受打开页面与页面上的任务完成是不同的事件。[信息征询](https://agentclientprotocol.com/protocol/v1/elicitation)

## 5. 计划、设置与会话中的事件

- **计划。** 基础 `plan` 更新携带完整的条目列表。使用增强计划能力时，`plan_update` 按 `planId` 替换整份计划，可表示清单或 Markdown，`plan_removed` 移除指定计划。把完整清单当增量追加会显示重复条目。[Agent 计划](https://agentclientprotocol.com/protocol/v1/agent-plan)
- **设置。** Agent 可以返回 `configOptions`，客户端用 `session/set_config_option` 请求更新，Agent 应答完整设置列表，也可以主动用 `config_option_update` 更新。选择值必须来自选项列表，布尔配置需要相应能力，界面应能跳过不认识的设置类型。Agent 也可公布旧式模式、接受 `session/set_mode`，并用 `current_mode_update` 通报变化。优先使用 Agent 提供的统一配置项。[配置选项](https://agentclientprotocol.com/protocol/v1/session-config-options) · [会话模式](https://agentclientprotocol.com/protocol/v1/session-modes)
- **斜杠命令。** `available_commands_update` 告知客户端可以补全哪些命令。用户选择后，客户端按规范通过 `session/prompt` 送出相应文本，Agent 决定执行含义。[斜杠命令](https://agentclientprotocol.com/protocol/v1/slash-commands)
- **实时通知、压缩与用量。** `notice` 是面向当下用户的通知，应与会话历史区分。能力协商后可报告压缩生命周期及摘要。`usage_update` 可报告用量或成本。各更新的字段和能力条件看对应小节。[回合更新](https://agentclientprotocol.com/protocol/v1/prompt-turn)
- **子 Agent。** 客户端声明 `subagents` 后，Agent 必须先用 `subagent_update` 公告子会话，再发送带其 ID 的消息。客户端由此知道子会话归哪个父会话。子会话可以有自己的工作目录和状态，仍受资源访问限制。客户端不能给它直接提交工作，取消需要该子会话明确支持。父回合结束后仍可能收到子会话更新，等待关系不能只靠父回合的完成事件判断。[子 Agent](https://agentclientprotocol.com/protocol/v1/subagents)

## 6. 错误、扩展与安全边界

| 错误码 | 中文含义 |
| --- | --- |
| `-32700` | JSON 解析失败 |
| `-32600` | 请求对象不合法，或请求早于初始化 |
| `-32601` | 未实现该方法，或未声明对应能力 |
| `-32602` | 参数无效或取值不受支持 |
| `-32603` | 接收方发生内部错误 |
| `-32800` | 请求取消 |
| `-32000` | 需要身份验证 |
| `-32002` | 找不到会话、文件、终端等资源 |

错误响应带原请求 ID 和 `error` 对象。对象包含整数 `code`、说明 `message` 和可选的 `data`。未知错误码必须按一般失败处理。Agent 正常停止返回的 `stopReason` 位于 `result`，与 JSON-RPC 错误分属不同层。[错误规范](https://agentclientprotocol.com/protocol/v1/error)

`_meta` 可以承载扩展数据，自定义方法按规范使用带下划线的自定义命名并为自定义能力选择命名空间。设计扩展时应明确对端忽略扩展时的行为。Agent 内容、URI、远程资源和工具输出需要按不可信数据处理。客户端负责本地授权，连接可用并不等于对默认目录中的所有文件都有读写权。保持凭据与通信日志分开，在访问链接、展示差异和处理终端输出时分别做安全判断。[扩展机制](https://agentclientprotocol.com/protocol/v1/extensibility) · [安全考虑](https://agentclientprotocol.com/protocol/v1/security)

## 怎样查 Schema

想实现权限响应，可以先找 `session/request_permission`，再顺着类型追到 `RequestPermissionResponse` 和 `RequestPermissionOutcome`。每一次都检查四项：发送方向、字段类型、必填项、启用条件。前两项通常在 Schema 就能找到，启用条件和顺序需要同章节正文一起看。[官方 v1 Schema](https://agentclientprotocol.com/protocol/v1/schema)

[下一章　源码阅读课](04-source.md)
