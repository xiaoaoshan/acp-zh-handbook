# 协议 Schema

Schema 精确描述线上消息和数据类型。以下按原文的 Agent、客户端、协议级以及公共类型整理索引，保留方法及字段原名。机器可读定义中的字段名、枚举值、必填集合、空值许可和变体均可按名称打开核对。

## 怎样使用

1. 判断消息方向及形态。客户端发往 Agent 的 `session/prompt` 属于 Agent 接收的方法，Agent 发往客户端的权限请求属于客户端接收的方法。
2. 从方法找到它的请求参数与响应类型。例如 `PromptRequest` 定义输入，`PromptResponse` 定义停止原因。
3. 顺着字段类型查公共数据。`ContentBlock` 是多种内容的联合，以 `type` 区分。`SessionUpdate` 以 `sessionUpdate` 区分。
4. 查必填与空值。属性没有出现在必填数组里表示可以省略。是否接受显式 `null` 要另查类型，两者有时语义不同。
5. 回到正文确认版本、能力、作用域和消息顺序。形状合法的消息也可能因当前会话状态而不可发送。

## 方法与类型

### 发往 Agent

**`authenticate`**

- [AuthenticateRequest](#authenticaterequest)

- [AuthenticateResponse](#authenticateresponse)

**`initialize`**

- [InitializeRequest](#initializerequest)

- [InitializeResponse](#initializeresponse)

**`logout`**

- [LogoutRequest](#logoutrequest)

- [LogoutResponse](#logoutresponse)

**`session/cancel`**

- [CancelNotification](#cancelnotification)

**`session/close`**

- [CloseSessionRequest](#closesessionrequest)

- [CloseSessionResponse](#closesessionresponse)

**`session/delete`**

- [DeleteSessionRequest](#deletesessionrequest)

- [DeleteSessionResponse](#deletesessionresponse)

**`session/list`**

- [ListSessionsRequest](#listsessionsrequest)

- [ListSessionsResponse](#listsessionsresponse)

**`session/load`**

- [LoadSessionRequest](#loadsessionrequest)

- [LoadSessionResponse](#loadsessionresponse)

**`session/new`**

- [NewSessionRequest](#newsessionrequest)

- [NewSessionResponse](#newsessionresponse)

**`session/prompt`**

- [PromptRequest](#promptrequest)

- [PromptResponse](#promptresponse)

**`session/resume`**

- [ResumeSessionRequest](#resumesessionrequest)

- [ResumeSessionResponse](#resumesessionresponse)

**`session/set_config_option`**

- [SetSessionConfigOptionRequest](#setsessionconfigoptionrequest)

- [SetSessionConfigOptionResponse](#setsessionconfigoptionresponse)

**`session/set_mode`**

- [SetSessionModeRequest](#setsessionmoderequest)

- [SetSessionModeResponse](#setsessionmoderesponse)

### 发往客户端

**`elicitation/complete`**

- [CompleteElicitationNotification](#completeelicitationnotification)

**`elicitation/create`**

- [CreateElicitationRequest](#createelicitationrequest)

- [CreateElicitationResponse](#createelicitationresponse)

**`fs/read_text_file`**

- [ReadTextFileRequest](#readtextfilerequest)

- [ReadTextFileResponse](#readtextfileresponse)

**`fs/write_text_file`**

- [WriteTextFileRequest](#writetextfilerequest)

- [WriteTextFileResponse](#writetextfileresponse)

**`session/request_permission`**

- [RequestPermissionRequest](#requestpermissionrequest)

- [RequestPermissionResponse](#requestpermissionresponse)

**`session/update`**

- [SessionNotification](#sessionnotification)

**`terminal/create`**

- [CreateTerminalRequest](#createterminalrequest)

- [CreateTerminalResponse](#createterminalresponse)

**`terminal/kill`**

- [KillTerminalRequest](#killterminalrequest)

- [KillTerminalResponse](#killterminalresponse)

**`terminal/output`**

- [TerminalOutputRequest](#terminaloutputrequest)

- [TerminalOutputResponse](#terminaloutputresponse)

**`terminal/release`**

- [ReleaseTerminalRequest](#releaseterminalrequest)

- [ReleaseTerminalResponse](#releaseterminalresponse)

**`terminal/wait_for_exit`**

- [WaitForTerminalExitRequest](#waitforterminalexitrequest)

- [WaitForTerminalExitResponse](#waitforterminalexitresponse)

### 协议级

**`$/cancel_request`**

- [CancelRequestNotification](#cancelrequestnotification)

## 数据定义

### AgentRequest

类型：对象。

| 字段 | 必须出现 | 形状 |
| --- | --- | --- |
| `id` | 是 | [RequestId](#requestid) |
| `method` | 是 | 字符串 |
| `params` | 否 | [WriteTextFileRequest](#writetextfilerequest) 或 [ReadTextFileRequest](#readtextfilerequest) 或 [RequestPermissionRequest](#requestpermissionrequest) 或 [CreateTerminalRequest](#createterminalrequest) 或 [TerminalOutputRequest](#terminaloutputrequest) 或 [ReleaseTerminalRequest](#releaseterminalrequest) 或 [WaitForTerminalExitRequest](#waitforterminalexitrequest) 或 [KillTerminalRequest](#killterminalrequest) 或 [CreateElicitationRequest](#createelicitationrequest) 或 [ExtRequest](#extrequest) 或 null |

[官方说明](https://agentclientprotocol.com/protocol/v1/schema#agentrequest)

### RequestId

类型：null 或 整数 或 字符串。

[官方说明](https://agentclientprotocol.com/protocol/v1/schema#requestid)

### WriteTextFileRequest

类型：对象。

| 字段 | 必须出现 | 形状 |
| --- | --- | --- |
| `sessionId` | 是 | [SessionId](#sessionid) |
| `path` | 是 | 字符串 |
| `content` | 是 | 字符串 |
| `_meta` | 否 | 对象 或 null |

[官方说明](https://agentclientprotocol.com/protocol/v1/schema#writetextfilerequest)

### SessionId

类型：字符串。

[官方说明](https://agentclientprotocol.com/protocol/v1/schema#sessionid)

### ReadTextFileRequest

类型：对象。

| 字段 | 必须出现 | 形状 |
| --- | --- | --- |
| `sessionId` | 是 | [SessionId](#sessionid) |
| `path` | 是 | 字符串 |
| `line` | 否 | 整数 或 null |
| `limit` | 否 | 整数 或 null |
| `_meta` | 否 | 对象 或 null |

[官方说明](https://agentclientprotocol.com/protocol/v1/schema#readtextfilerequest)

### RequestPermissionRequest

类型：对象。

| 字段 | 必须出现 | 形状 |
| --- | --- | --- |
| `sessionId` | 是 | [SessionId](#sessionid) |
| `toolCall` | 是 | [ToolCallUpdate](#toolcallupdate) |
| `options` | 是 | 数组，元素为 [PermissionOption](#permissionoption) |
| `_meta` | 否 | 对象 或 null |

[官方说明](https://agentclientprotocol.com/protocol/v1/schema#requestpermissionrequest)

### ToolCallUpdate

类型：对象。

| 字段 | 必须出现 | 形状 |
| --- | --- | --- |
| `toolCallId` | 是 | [ToolCallId](#toolcallid) |
| `kind` | 否 | [ToolKind](#toolkind) 或 null |
| `status` | 否 | [ToolCallStatus](#toolcallstatus) 或 null |
| `title` | 否 | 字符串 或 null |
| `name` | 否 | 字符串 或 null |
| `content` | 否 | 数组 或 null |
| `locations` | 否 | 数组 或 null |
| `rawInput` | 否 | 任意 JSON |
| `rawOutput` | 否 | 任意 JSON |
| `_meta` | 否 | 对象 或 null |

[官方说明](https://agentclientprotocol.com/protocol/v1/schema#toolcallupdate)

### ToolCallId

类型：字符串。

[官方说明](https://agentclientprotocol.com/protocol/v1/schema#toolcallid)

### ToolKind

类型：`"read"` 或 `"edit"` 或 `"delete"` 或 `"move"` 或 `"search"` 或 `"execute"` 或 `"think"` 或 `"fetch"` 或 `"switch_mode"` 或 `"other"`。

[官方说明](https://agentclientprotocol.com/protocol/v1/schema#toolkind)

### ToolCallStatus

类型：`"pending"` 或 `"in_progress"` 或 `"completed"` 或 `"failed"`。

[官方说明](https://agentclientprotocol.com/protocol/v1/schema#toolcallstatus)

### ToolCallContent

类型：[Content](#content) 或 [Diff](#diff) 或 [Terminal](#terminal) 或 [SessionReference](#sessionreference)。

**变体 1**

| 字段 | 必须出现 | 形状 |
| --- | --- | --- |
| `type` | 是 | `"content"` |

**变体 2**

| 字段 | 必须出现 | 形状 |
| --- | --- | --- |
| `type` | 是 | `"diff"` |

**变体 3**

| 字段 | 必须出现 | 形状 |
| --- | --- | --- |
| `type` | 是 | `"terminal"` |

**变体 4**

| 字段 | 必须出现 | 形状 |
| --- | --- | --- |
| `type` | 是 | `"session"` |

[官方说明](https://agentclientprotocol.com/protocol/v1/schema#toolcallcontent)

### ContentBlock

类型：[TextContent](#textcontent) 或 [ImageContent](#imagecontent) 或 [AudioContent](#audiocontent) 或 [ResourceLink](#resourcelink) 或 [EmbeddedResource](#embeddedresource)。

**变体 1**

| 字段 | 必须出现 | 形状 |
| --- | --- | --- |
| `type` | 是 | `"text"` |

**变体 2**

| 字段 | 必须出现 | 形状 |
| --- | --- | --- |
| `type` | 是 | `"image"` |

**变体 3**

| 字段 | 必须出现 | 形状 |
| --- | --- | --- |
| `type` | 是 | `"audio"` |

**变体 4**

| 字段 | 必须出现 | 形状 |
| --- | --- | --- |
| `type` | 是 | `"resource_link"` |

**变体 5**

| 字段 | 必须出现 | 形状 |
| --- | --- | --- |
| `type` | 是 | `"resource"` |

[官方说明](https://agentclientprotocol.com/protocol/v1/schema#contentblock)

### Annotations

类型：对象。

| 字段 | 必须出现 | 形状 |
| --- | --- | --- |
| `audience` | 否 | 数组 或 null |
| `lastModified` | 否 | 字符串 或 null |
| `priority` | 否 | 数值 或 null |
| `_meta` | 否 | 对象 或 null |

[官方说明](https://agentclientprotocol.com/protocol/v1/schema#annotations)

### Role

类型：`"assistant"` 或 `"user"`。

[官方说明](https://agentclientprotocol.com/protocol/v1/schema#role)

### TextContent

类型：对象。

| 字段 | 必须出现 | 形状 |
| --- | --- | --- |
| `annotations` | 否 | [Annotations](#annotations) 或 null |
| `text` | 是 | 字符串 |
| `_meta` | 否 | 对象 或 null |

[官方说明](https://agentclientprotocol.com/protocol/v1/schema#textcontent)

### ImageContent

类型：对象。

| 字段 | 必须出现 | 形状 |
| --- | --- | --- |
| `annotations` | 否 | [Annotations](#annotations) 或 null |
| `data` | 是 | 字符串 |
| `mimeType` | 是 | 字符串 |
| `uri` | 否 | 字符串 或 null |
| `_meta` | 否 | 对象 或 null |

[官方说明](https://agentclientprotocol.com/protocol/v1/schema#imagecontent)

### AudioContent

类型：对象。

| 字段 | 必须出现 | 形状 |
| --- | --- | --- |
| `annotations` | 否 | [Annotations](#annotations) 或 null |
| `data` | 是 | 字符串 |
| `mimeType` | 是 | 字符串 |
| `_meta` | 否 | 对象 或 null |

[官方说明](https://agentclientprotocol.com/protocol/v1/schema#audiocontent)

### ResourceLink

类型：对象。

| 字段 | 必须出现 | 形状 |
| --- | --- | --- |
| `annotations` | 否 | [Annotations](#annotations) 或 null |
| `description` | 否 | 字符串 或 null |
| `mimeType` | 否 | 字符串 或 null |
| `name` | 是 | 字符串 |
| `size` | 否 | 整数 或 null |
| `title` | 否 | 字符串 或 null |
| `uri` | 是 | 字符串 |
| `_meta` | 否 | 对象 或 null |

[官方说明](https://agentclientprotocol.com/protocol/v1/schema#resourcelink)

### EmbeddedResourceResource

类型：[TextResourceContents](#textresourcecontents) 或 [BlobResourceContents](#blobresourcecontents)。

[官方说明](https://agentclientprotocol.com/protocol/v1/schema#embeddedresourceresource)

### TextResourceContents

类型：对象。

| 字段 | 必须出现 | 形状 |
| --- | --- | --- |
| `mimeType` | 否 | 字符串 或 null |
| `text` | 是 | 字符串 |
| `uri` | 是 | 字符串 |
| `_meta` | 否 | 对象 或 null |

[官方说明](https://agentclientprotocol.com/protocol/v1/schema#textresourcecontents)

### BlobResourceContents

类型：对象。

| 字段 | 必须出现 | 形状 |
| --- | --- | --- |
| `blob` | 是 | 字符串 |
| `mimeType` | 否 | 字符串 或 null |
| `uri` | 是 | 字符串 |
| `_meta` | 否 | 对象 或 null |

[官方说明](https://agentclientprotocol.com/protocol/v1/schema#blobresourcecontents)

### EmbeddedResource

类型：对象。

| 字段 | 必须出现 | 形状 |
| --- | --- | --- |
| `annotations` | 否 | [Annotations](#annotations) 或 null |
| `resource` | 是 | [EmbeddedResourceResource](#embeddedresourceresource) |
| `_meta` | 否 | 对象 或 null |

[官方说明](https://agentclientprotocol.com/protocol/v1/schema#embeddedresource)

### Content

类型：对象。

| 字段 | 必须出现 | 形状 |
| --- | --- | --- |
| `content` | 是 | [ContentBlock](#contentblock) |
| `_meta` | 否 | 对象 或 null |

[官方说明](https://agentclientprotocol.com/protocol/v1/schema#content)

### Diff

类型：对象。

| 字段 | 必须出现 | 形状 |
| --- | --- | --- |
| `path` | 是 | 字符串 |
| `oldText` | 否 | 字符串 或 null |
| `newText` | 是 | 字符串 |
| `_meta` | 否 | 对象 或 null |

[官方说明](https://agentclientprotocol.com/protocol/v1/schema#diff)

### TerminalId

类型：字符串。

[官方说明](https://agentclientprotocol.com/protocol/v1/schema#terminalid)

### Terminal

类型：对象。

| 字段 | 必须出现 | 形状 |
| --- | --- | --- |
| `terminalId` | 是 | [TerminalId](#terminalid) |
| `_meta` | 否 | 对象 或 null |

[官方说明](https://agentclientprotocol.com/protocol/v1/schema#terminal)

### SessionReference

类型：对象。

| 字段 | 必须出现 | 形状 |
| --- | --- | --- |
| `sessionId` | 是 | [SessionId](#sessionid) |
| `_meta` | 否 | 对象 或 null |

[官方说明](https://agentclientprotocol.com/protocol/v1/schema#sessionreference)

### ToolCallLocation

类型：对象。

| 字段 | 必须出现 | 形状 |
| --- | --- | --- |
| `path` | 是 | 字符串 |
| `line` | 否 | 整数 或 null |
| `_meta` | 否 | 对象 或 null |

[官方说明](https://agentclientprotocol.com/protocol/v1/schema#toolcalllocation)

### PermissionOption

类型：对象。

| 字段 | 必须出现 | 形状 |
| --- | --- | --- |
| `optionId` | 是 | [PermissionOptionId](#permissionoptionid) |
| `name` | 是 | 字符串 |
| `kind` | 是 | [PermissionOptionKind](#permissionoptionkind) |
| `_meta` | 否 | 对象 或 null |

[官方说明](https://agentclientprotocol.com/protocol/v1/schema#permissionoption)

### PermissionOptionId

类型：字符串。

[官方说明](https://agentclientprotocol.com/protocol/v1/schema#permissionoptionid)

### PermissionOptionKind

类型：`"allow_once"` 或 `"allow_always"` 或 `"reject_once"` 或 `"reject_always"`。

[官方说明](https://agentclientprotocol.com/protocol/v1/schema#permissionoptionkind)

### CreateTerminalRequest

类型：对象。

| 字段 | 必须出现 | 形状 |
| --- | --- | --- |
| `sessionId` | 是 | [SessionId](#sessionid) |
| `command` | 是 | 字符串 |
| `args` | 否 | 数组，元素为 字符串 |
| `env` | 否 | 数组，元素为 [EnvVariable](#envvariable) |
| `cwd` | 否 | 字符串 或 null |
| `outputByteLimit` | 否 | 整数 或 null |
| `_meta` | 否 | 对象 或 null |

[官方说明](https://agentclientprotocol.com/protocol/v1/schema#createterminalrequest)

### EnvVariable

类型：对象。

| 字段 | 必须出现 | 形状 |
| --- | --- | --- |
| `name` | 是 | 字符串 |
| `value` | 是 | 字符串 |
| `_meta` | 否 | 对象 或 null |

[官方说明](https://agentclientprotocol.com/protocol/v1/schema#envvariable)

### TerminalOutputRequest

类型：对象。

| 字段 | 必须出现 | 形状 |
| --- | --- | --- |
| `sessionId` | 是 | [SessionId](#sessionid) |
| `terminalId` | 是 | [TerminalId](#terminalid) |
| `_meta` | 否 | 对象 或 null |

[官方说明](https://agentclientprotocol.com/protocol/v1/schema#terminaloutputrequest)

### ReleaseTerminalRequest

类型：对象。

| 字段 | 必须出现 | 形状 |
| --- | --- | --- |
| `sessionId` | 是 | [SessionId](#sessionid) |
| `terminalId` | 是 | [TerminalId](#terminalid) |
| `_meta` | 否 | 对象 或 null |

[官方说明](https://agentclientprotocol.com/protocol/v1/schema#releaseterminalrequest)

### WaitForTerminalExitRequest

类型：对象。

| 字段 | 必须出现 | 形状 |
| --- | --- | --- |
| `sessionId` | 是 | [SessionId](#sessionid) |
| `terminalId` | 是 | [TerminalId](#terminalid) |
| `_meta` | 否 | 对象 或 null |

[官方说明](https://agentclientprotocol.com/protocol/v1/schema#waitforterminalexitrequest)

### KillTerminalRequest

类型：对象。

| 字段 | 必须出现 | 形状 |
| --- | --- | --- |
| `sessionId` | 是 | [SessionId](#sessionid) |
| `terminalId` | 是 | [TerminalId](#terminalid) |
| `_meta` | 否 | 对象 或 null |

[官方说明](https://agentclientprotocol.com/protocol/v1/schema#killterminalrequest)

### CreateElicitationRequest

类型：[ElicitationFormMode](#elicitationformmode) 或 [ElicitationUrlMode](#elicitationurlmode) 或 [ElicitationSessionScope](#elicitationsessionscope) 或 [ElicitationRequestScope](#elicitationrequestscope)。

| 字段 | 必须出现 | 形状 |
| --- | --- | --- |
| `message` | 是 | 字符串 |
| `_meta` | 否 | 对象 或 null |

**变体 1**

| 字段 | 必须出现 | 形状 |
| --- | --- | --- |
| `mode` | 是 | `"form"` |

**变体 2**

| 字段 | 必须出现 | 形状 |
| --- | --- | --- |
| `mode` | 是 | `"url"` |

**变体 3**

| 字段 | 必须出现 | 形状 |
| --- | --- | --- |
| `mode` | 是 | 字符串 |

[官方说明](https://agentclientprotocol.com/protocol/v1/schema#createelicitationrequest)

### ElicitationSessionScope

类型：对象。

| 字段 | 必须出现 | 形状 |
| --- | --- | --- |
| `sessionId` | 是 | [SessionId](#sessionid) |
| `toolCallId` | 否 | [ToolCallId](#toolcallid) 或 null |

[官方说明](https://agentclientprotocol.com/protocol/v1/schema#elicitationsessionscope)

### ElicitationRequestScope

类型：对象。

| 字段 | 必须出现 | 形状 |
| --- | --- | --- |
| `requestId` | 是 | [RequestId](#requestid) |

[官方说明](https://agentclientprotocol.com/protocol/v1/schema#elicitationrequestscope)

### ElicitationSchema

类型：对象。

| 字段 | 必须出现 | 形状 |
| --- | --- | --- |
| `type` | 否 | [ElicitationSchemaType](#elicitationschematype) |
| `title` | 否 | 字符串 或 null |
| `properties` | 否 | 对象 |
| `required` | 否 | 数组 或 null |
| `description` | 否 | 字符串 或 null |
| `_meta` | 否 | 对象 或 null |

[官方说明](https://agentclientprotocol.com/protocol/v1/schema#elicitationschema)

### ElicitationSchemaType

类型：`"object"`。

[官方说明](https://agentclientprotocol.com/protocol/v1/schema#elicitationschematype)

### ElicitationPropertySchema

类型：[StringPropertySchema](#stringpropertyschema) 或 [NumberPropertySchema](#numberpropertyschema) 或 [IntegerPropertySchema](#integerpropertyschema) 或 [BooleanPropertySchema](#booleanpropertyschema) 或 [MultiSelectPropertySchema](#multiselectpropertyschema) 或 对象。

**变体 1**

| 字段 | 必须出现 | 形状 |
| --- | --- | --- |
| `type` | 是 | `"string"` |

**变体 2**

| 字段 | 必须出现 | 形状 |
| --- | --- | --- |
| `type` | 是 | `"number"` |

**变体 3**

| 字段 | 必须出现 | 形状 |
| --- | --- | --- |
| `type` | 是 | `"integer"` |

**变体 4**

| 字段 | 必须出现 | 形状 |
| --- | --- | --- |
| `type` | 是 | `"boolean"` |

**变体 5**

| 字段 | 必须出现 | 形状 |
| --- | --- | --- |
| `type` | 是 | `"array"` |

**变体 6**

| 字段 | 必须出现 | 形状 |
| --- | --- | --- |
| `type` | 是 | 字符串 |

[官方说明](https://agentclientprotocol.com/protocol/v1/schema#elicitationpropertyschema)

### StringFormat

类型：`"email"` 或 `"uri"` 或 `"date"` 或 `"date-time"`。

[官方说明](https://agentclientprotocol.com/protocol/v1/schema#stringformat)

### EnumOption

类型：对象。

| 字段 | 必须出现 | 形状 |
| --- | --- | --- |
| `const` | 是 | 字符串 |
| `title` | 是 | 字符串 |
| `description` | 否 | 字符串 或 null |
| `_meta` | 否 | 对象 或 null |

[官方说明](https://agentclientprotocol.com/protocol/v1/schema#enumoption)

### StringPropertySchema

类型：对象。

| 字段 | 必须出现 | 形状 |
| --- | --- | --- |
| `title` | 否 | 字符串 或 null |
| `description` | 否 | 字符串 或 null |
| `minLength` | 否 | 整数 或 null |
| `maxLength` | 否 | 整数 或 null |
| `pattern` | 否 | 字符串 或 null |
| `format` | 否 | [StringFormat](#stringformat) 或 null |
| `default` | 否 | 字符串 或 null |
| `enum` | 否 | 数组 或 null |
| `oneOf` | 否 | 数组 或 null |
| `_meta` | 否 | 对象 或 null |

[官方说明](https://agentclientprotocol.com/protocol/v1/schema#stringpropertyschema)

### NumberPropertySchema

类型：对象。

| 字段 | 必须出现 | 形状 |
| --- | --- | --- |
| `title` | 否 | 字符串 或 null |
| `description` | 否 | 字符串 或 null |
| `minimum` | 否 | 数值 或 null |
| `maximum` | 否 | 数值 或 null |
| `default` | 否 | 数值 或 null |
| `_meta` | 否 | 对象 或 null |

[官方说明](https://agentclientprotocol.com/protocol/v1/schema#numberpropertyschema)

### IntegerPropertySchema

类型：对象。

| 字段 | 必须出现 | 形状 |
| --- | --- | --- |
| `title` | 否 | 字符串 或 null |
| `description` | 否 | 字符串 或 null |
| `minimum` | 否 | 整数 或 null |
| `maximum` | 否 | 整数 或 null |
| `default` | 否 | 整数 或 null |
| `_meta` | 否 | 对象 或 null |

[官方说明](https://agentclientprotocol.com/protocol/v1/schema#integerpropertyschema)

### BooleanPropertySchema

类型：对象。

| 字段 | 必须出现 | 形状 |
| --- | --- | --- |
| `title` | 否 | 字符串 或 null |
| `description` | 否 | 字符串 或 null |
| `default` | 否 | 布尔值 或 null |
| `_meta` | 否 | 对象 或 null |

[官方说明](https://agentclientprotocol.com/protocol/v1/schema#booleanpropertyschema)

### MultiSelectItems

类型：[StringMultiSelectItems](#stringmultiselectitems) 或 对象 或 [TitledMultiSelectItems](#titledmultiselectitems)。

**变体 1**

| 字段 | 必须出现 | 形状 |
| --- | --- | --- |
| `type` | 是 | `"string"` |

**变体 2**

| 字段 | 必须出现 | 形状 |
| --- | --- | --- |
| `type` | 是 | 字符串 |

[官方说明](https://agentclientprotocol.com/protocol/v1/schema#multiselectitems)

### StringMultiSelectItems

类型：对象。

| 字段 | 必须出现 | 形状 |
| --- | --- | --- |
| `enum` | 是 | 数组，元素为 字符串 |
| `_meta` | 否 | 对象 或 null |

[官方说明](https://agentclientprotocol.com/protocol/v1/schema#stringmultiselectitems)

### TitledMultiSelectItems

类型：对象。

| 字段 | 必须出现 | 形状 |
| --- | --- | --- |
| `anyOf` | 是 | 数组，元素为 [EnumOption](#enumoption) |
| `_meta` | 否 | 对象 或 null |

[官方说明](https://agentclientprotocol.com/protocol/v1/schema#titledmultiselectitems)

### MultiSelectPropertySchema

类型：对象。

| 字段 | 必须出现 | 形状 |
| --- | --- | --- |
| `title` | 否 | 字符串 或 null |
| `description` | 否 | 字符串 或 null |
| `minItems` | 否 | 整数 或 null |
| `maxItems` | 否 | 整数 或 null |
| `items` | 是 | [MultiSelectItems](#multiselectitems) |
| `default` | 否 | 数组 或 null |
| `_meta` | 否 | 对象 或 null |

[官方说明](https://agentclientprotocol.com/protocol/v1/schema#multiselectpropertyschema)

### ElicitationFormMode

类型：[ElicitationSessionScope](#elicitationsessionscope) 或 [ElicitationRequestScope](#elicitationrequestscope)。

| 字段 | 必须出现 | 形状 |
| --- | --- | --- |
| `requestedSchema` | 是 | [ElicitationSchema](#elicitationschema) |

[官方说明](https://agentclientprotocol.com/protocol/v1/schema#elicitationformmode)

### ElicitationId

类型：字符串。

[官方说明](https://agentclientprotocol.com/protocol/v1/schema#elicitationid)

### ElicitationUrlMode

类型：[ElicitationSessionScope](#elicitationsessionscope) 或 [ElicitationRequestScope](#elicitationrequestscope)。

| 字段 | 必须出现 | 形状 |
| --- | --- | --- |
| `elicitationId` | 是 | [ElicitationId](#elicitationid) |
| `url` | 是 | 字符串 |

[官方说明](https://agentclientprotocol.com/protocol/v1/schema#elicitationurlmode)

### ExtRequest

类型：任意 JSON。

[官方说明](https://agentclientprotocol.com/protocol/v1/schema#extrequest)

### AgentResponse

类型：对象 或 对象。

**变体 1**

| 字段 | 必须出现 | 形状 |
| --- | --- | --- |
| `id` | 是 | [RequestId](#requestid) |
| `result` | 是 | [InitializeResponse](#initializeresponse) 或 [AuthenticateResponse](#authenticateresponse) 或 [LogoutResponse](#logoutresponse) 或 [NewSessionResponse](#newsessionresponse) 或 [LoadSessionResponse](#loadsessionresponse) 或 [ListSessionsResponse](#listsessionsresponse) 或 [DeleteSessionResponse](#deletesessionresponse) 或 [ResumeSessionResponse](#resumesessionresponse) 或 [CloseSessionResponse](#closesessionresponse) 或 [SetSessionModeResponse](#setsessionmoderesponse) 或 [SetSessionConfigOptionResponse](#setsessionconfigoptionresponse) 或 [PromptResponse](#promptresponse) 或 [ExtResponse](#extresponse) |

**变体 2**

| 字段 | 必须出现 | 形状 |
| --- | --- | --- |
| `id` | 是 | [RequestId](#requestid) |
| `error` | 是 | [Error](#error) |

[官方说明](https://agentclientprotocol.com/protocol/v1/schema#agentresponse)

### InitializeResponse

类型：对象。

| 字段 | 必须出现 | 形状 |
| --- | --- | --- |
| `protocolVersion` | 是 | [ProtocolVersion](#protocolversion) |
| `agentCapabilities` | 否 | [AgentCapabilities](#agentcapabilities) |
| `authMethods` | 否 | 数组，元素为 [AuthMethod](#authmethod) |
| `agentInfo` | 否 | [Implementation](#implementation) 或 null |
| `_meta` | 否 | 对象 或 null |

[官方说明](https://agentclientprotocol.com/protocol/v1/schema#initializeresponse)

### ProtocolVersion

类型：整数。

[官方说明](https://agentclientprotocol.com/protocol/v1/schema#protocolversion)

### AgentCapabilities

类型：对象。

| 字段 | 必须出现 | 形状 |
| --- | --- | --- |
| `loadSession` | 否 | 布尔值 |
| `promptCapabilities` | 否 | [PromptCapabilities](#promptcapabilities) |
| `mcpCapabilities` | 否 | [McpCapabilities](#mcpcapabilities) |
| `sessionCapabilities` | 否 | [SessionCapabilities](#sessioncapabilities) |
| `auth` | 否 | [AgentAuthCapabilities](#agentauthcapabilities) |
| `_meta` | 否 | 对象 或 null |

[官方说明](https://agentclientprotocol.com/protocol/v1/schema#agentcapabilities)

### PromptCapabilities

类型：对象。

| 字段 | 必须出现 | 形状 |
| --- | --- | --- |
| `image` | 否 | 布尔值 |
| `audio` | 否 | 布尔值 |
| `embeddedContext` | 否 | 布尔值 |
| `_meta` | 否 | 对象 或 null |

[官方说明](https://agentclientprotocol.com/protocol/v1/schema#promptcapabilities)

### McpCapabilities

类型：对象。

| 字段 | 必须出现 | 形状 |
| --- | --- | --- |
| `http` | 否 | 布尔值 |
| `sse` | 否 | 布尔值 |
| `_meta` | 否 | 对象 或 null |

[官方说明](https://agentclientprotocol.com/protocol/v1/schema#mcpcapabilities)

### SessionCapabilities

类型：对象。

| 字段 | 必须出现 | 形状 |
| --- | --- | --- |
| `list` | 否 | [SessionListCapabilities](#sessionlistcapabilities) 或 null |
| `delete` | 否 | [SessionDeleteCapabilities](#sessiondeletecapabilities) 或 null |
| `additionalDirectories` | 否 | [SessionAdditionalDirectoriesCapabilities](#sessionadditionaldirectoriescapabilities) 或 null |
| `systemPrompt` | 否 | [SessionSystemPromptCapabilities](#sessionsystempromptcapabilities) 或 null |
| `resume` | 否 | [SessionResumeCapabilities](#sessionresumecapabilities) 或 null |
| `close` | 否 | [SessionCloseCapabilities](#sessionclosecapabilities) 或 null |
| `_meta` | 否 | 对象 或 null |

[官方说明](https://agentclientprotocol.com/protocol/v1/schema#sessioncapabilities)

### SessionListCapabilities

类型：对象。

| 字段 | 必须出现 | 形状 |
| --- | --- | --- |
| `_meta` | 否 | 对象 或 null |

[官方说明](https://agentclientprotocol.com/protocol/v1/schema#sessionlistcapabilities)

### SessionDeleteCapabilities

类型：对象。

| 字段 | 必须出现 | 形状 |
| --- | --- | --- |
| `_meta` | 否 | 对象 或 null |

[官方说明](https://agentclientprotocol.com/protocol/v1/schema#sessiondeletecapabilities)

### SessionAdditionalDirectoriesCapabilities

类型：对象。

| 字段 | 必须出现 | 形状 |
| --- | --- | --- |
| `_meta` | 否 | 对象 或 null |

[官方说明](https://agentclientprotocol.com/protocol/v1/schema#sessionadditionaldirectoriescapabilities)

### SessionSystemPromptCapabilities

类型：对象。

| 字段 | 必须出现 | 形状 |
| --- | --- | --- |
| `mode` | 否 | [SessionSystemPromptModeCapabilities](#sessionsystempromptmodecapabilities) 或 null |
| `_meta` | 否 | 对象 或 null |

[官方说明](https://agentclientprotocol.com/protocol/v1/schema#sessionsystempromptcapabilities)

### SessionSystemPromptModeCapabilities

类型：对象。

| 字段 | 必须出现 | 形状 |
| --- | --- | --- |
| `override` | 否 | [SessionSystemPromptOverrideCapabilities](#sessionsystempromptoverridecapabilities) 或 null |
| `_meta` | 否 | 对象 或 null |

[官方说明](https://agentclientprotocol.com/protocol/v1/schema#sessionsystempromptmodecapabilities)

### SessionSystemPromptOverrideCapabilities

类型：对象。

| 字段 | 必须出现 | 形状 |
| --- | --- | --- |
| `_meta` | 否 | 对象 或 null |

[官方说明](https://agentclientprotocol.com/protocol/v1/schema#sessionsystempromptoverridecapabilities)

### SessionResumeCapabilities

类型：对象。

| 字段 | 必须出现 | 形状 |
| --- | --- | --- |
| `_meta` | 否 | 对象 或 null |

[官方说明](https://agentclientprotocol.com/protocol/v1/schema#sessionresumecapabilities)

### SessionCloseCapabilities

类型：对象。

| 字段 | 必须出现 | 形状 |
| --- | --- | --- |
| `_meta` | 否 | 对象 或 null |

[官方说明](https://agentclientprotocol.com/protocol/v1/schema#sessionclosecapabilities)

### AgentAuthCapabilities

类型：对象。

| 字段 | 必须出现 | 形状 |
| --- | --- | --- |
| `logout` | 否 | [LogoutCapabilities](#logoutcapabilities) 或 null |
| `_meta` | 否 | 对象 或 null |

[官方说明](https://agentclientprotocol.com/protocol/v1/schema#agentauthcapabilities)

### LogoutCapabilities

类型：对象。

| 字段 | 必须出现 | 形状 |
| --- | --- | --- |
| `_meta` | 否 | 对象 或 null |

[官方说明](https://agentclientprotocol.com/protocol/v1/schema#logoutcapabilities)

### AuthMethod

类型：[AuthMethodTerminal](#authmethodterminal) 或 [AuthMethodAgent](#authmethodagent)。

**变体 1**

| 字段 | 必须出现 | 形状 |
| --- | --- | --- |
| `type` | 是 | `"terminal"` |

[官方说明](https://agentclientprotocol.com/protocol/v1/schema#authmethod)

### AuthMethodId

类型：字符串。

[官方说明](https://agentclientprotocol.com/protocol/v1/schema#authmethodid)

### AuthMethodTerminal

类型：对象。

| 字段 | 必须出现 | 形状 |
| --- | --- | --- |
| `id` | 是 | [AuthMethodId](#authmethodid) |
| `name` | 是 | 字符串 |
| `description` | 否 | 字符串 或 null |
| `args` | 否 | 数组，元素为 字符串 |
| `env` | 否 | 对象 |
| `_meta` | 否 | 对象 或 null |

[官方说明](https://agentclientprotocol.com/protocol/v1/schema#authmethodterminal)

### AuthMethodAgent

类型：对象。

| 字段 | 必须出现 | 形状 |
| --- | --- | --- |
| `id` | 是 | [AuthMethodId](#authmethodid) |
| `name` | 是 | 字符串 |
| `description` | 否 | 字符串 或 null |
| `_meta` | 否 | 对象 或 null |

[官方说明](https://agentclientprotocol.com/protocol/v1/schema#authmethodagent)

### Implementation

类型：对象。

| 字段 | 必须出现 | 形状 |
| --- | --- | --- |
| `name` | 是 | 字符串 |
| `title` | 否 | 字符串 或 null |
| `version` | 是 | 字符串 |
| `_meta` | 否 | 对象 或 null |

[官方说明](https://agentclientprotocol.com/protocol/v1/schema#implementation)

### AuthenticateResponse

类型：对象。

| 字段 | 必须出现 | 形状 |
| --- | --- | --- |
| `_meta` | 否 | 对象 或 null |

[官方说明](https://agentclientprotocol.com/protocol/v1/schema#authenticateresponse)

### LogoutResponse

类型：对象。

| 字段 | 必须出现 | 形状 |
| --- | --- | --- |
| `_meta` | 否 | 对象 或 null |

[官方说明](https://agentclientprotocol.com/protocol/v1/schema#logoutresponse)

### NewSessionResponse

类型：对象。

| 字段 | 必须出现 | 形状 |
| --- | --- | --- |
| `sessionId` | 是 | [SessionId](#sessionid) |
| `modes` | 否 | [SessionModeState](#sessionmodestate) 或 null |
| `configOptions` | 否 | 数组 或 null |
| `_meta` | 否 | 对象 或 null |

[官方说明](https://agentclientprotocol.com/protocol/v1/schema#newsessionresponse)

### SessionModeState

类型：对象。

| 字段 | 必须出现 | 形状 |
| --- | --- | --- |
| `currentModeId` | 是 | [SessionModeId](#sessionmodeid) |
| `availableModes` | 是 | 数组，元素为 [SessionMode](#sessionmode) |
| `_meta` | 否 | 对象 或 null |

[官方说明](https://agentclientprotocol.com/protocol/v1/schema#sessionmodestate)

### SessionModeId

类型：字符串。

[官方说明](https://agentclientprotocol.com/protocol/v1/schema#sessionmodeid)

### SessionMode

类型：对象。

| 字段 | 必须出现 | 形状 |
| --- | --- | --- |
| `id` | 是 | [SessionModeId](#sessionmodeid) |
| `name` | 是 | 字符串 |
| `description` | 否 | 字符串 或 null |
| `_meta` | 否 | 对象 或 null |

[官方说明](https://agentclientprotocol.com/protocol/v1/schema#sessionmode)

### SessionConfigOption

类型：[SessionConfigSelect](#sessionconfigselect) 或 [SessionConfigBoolean](#sessionconfigboolean)。

| 字段 | 必须出现 | 形状 |
| --- | --- | --- |
| `id` | 是 | [SessionConfigId](#sessionconfigid) |
| `name` | 是 | 字符串 |
| `description` | 否 | 字符串 或 null |
| `category` | 否 | [SessionConfigOptionCategory](#sessionconfigoptioncategory) 或 null |
| `_meta` | 否 | 对象 或 null |

**变体 1**

| 字段 | 必须出现 | 形状 |
| --- | --- | --- |
| `type` | 是 | `"select"` |

**变体 2**

| 字段 | 必须出现 | 形状 |
| --- | --- | --- |
| `type` | 是 | `"boolean"` |

[官方说明](https://agentclientprotocol.com/protocol/v1/schema#sessionconfigoption)

### SessionConfigId

类型：字符串。

[官方说明](https://agentclientprotocol.com/protocol/v1/schema#sessionconfigid)

### SessionConfigOptionCategory

类型：`"mode"` 或 `"model"` 或 `"model_config"` 或 `"speed"` 或 `"thought_level"` 或 字符串。

[官方说明](https://agentclientprotocol.com/protocol/v1/schema#sessionconfigoptioncategory)

### SessionConfigValueId

类型：字符串。

[官方说明](https://agentclientprotocol.com/protocol/v1/schema#sessionconfigvalueid)

### SessionConfigSelectOptions

类型：数组，元素为 [SessionConfigSelectOption](#sessionconfigselectoption) 或 数组，元素为 [SessionConfigSelectGroup](#sessionconfigselectgroup)。

[官方说明](https://agentclientprotocol.com/protocol/v1/schema#sessionconfigselectoptions)

### SessionConfigSelectOption

类型：对象。

| 字段 | 必须出现 | 形状 |
| --- | --- | --- |
| `value` | 是 | [SessionConfigValueId](#sessionconfigvalueid) |
| `name` | 是 | 字符串 |
| `description` | 否 | 字符串 或 null |
| `_meta` | 否 | 对象 或 null |

[官方说明](https://agentclientprotocol.com/protocol/v1/schema#sessionconfigselectoption)

### SessionConfigSelectGroup

类型：对象。

| 字段 | 必须出现 | 形状 |
| --- | --- | --- |
| `group` | 是 | [SessionConfigGroupId](#sessionconfiggroupid) |
| `name` | 是 | 字符串 |
| `options` | 是 | 数组，元素为 [SessionConfigSelectOption](#sessionconfigselectoption) |
| `_meta` | 否 | 对象 或 null |

[官方说明](https://agentclientprotocol.com/protocol/v1/schema#sessionconfigselectgroup)

### SessionConfigGroupId

类型：字符串。

[官方说明](https://agentclientprotocol.com/protocol/v1/schema#sessionconfiggroupid)

### SessionConfigSelect

类型：对象。

| 字段 | 必须出现 | 形状 |
| --- | --- | --- |
| `currentValue` | 是 | [SessionConfigValueId](#sessionconfigvalueid) |
| `options` | 是 | [SessionConfigSelectOptions](#sessionconfigselectoptions) |

[官方说明](https://agentclientprotocol.com/protocol/v1/schema#sessionconfigselect)

### SessionConfigBoolean

类型：对象。

| 字段 | 必须出现 | 形状 |
| --- | --- | --- |
| `currentValue` | 是 | 布尔值 |

[官方说明](https://agentclientprotocol.com/protocol/v1/schema#sessionconfigboolean)

### LoadSessionResponse

类型：对象。

| 字段 | 必须出现 | 形状 |
| --- | --- | --- |
| `modes` | 否 | [SessionModeState](#sessionmodestate) 或 null |
| `configOptions` | 否 | 数组 或 null |
| `_meta` | 否 | 对象 或 null |

[官方说明](https://agentclientprotocol.com/protocol/v1/schema#loadsessionresponse)

### ListSessionsResponse

类型：对象。

| 字段 | 必须出现 | 形状 |
| --- | --- | --- |
| `sessions` | 是 | 数组，元素为 [SessionInfo](#sessioninfo) |
| `nextCursor` | 否 | 字符串 或 null |
| `_meta` | 否 | 对象 或 null |

[官方说明](https://agentclientprotocol.com/protocol/v1/schema#listsessionsresponse)

### SessionInfo

类型：对象。

| 字段 | 必须出现 | 形状 |
| --- | --- | --- |
| `sessionId` | 是 | [SessionId](#sessionid) |
| `cwd` | 是 | 字符串 |
| `additionalDirectories` | 否 | 数组，元素为 字符串 |
| `title` | 否 | 字符串 或 null |
| `updatedAt` | 否 | 字符串 或 null |
| `_meta` | 否 | 对象 或 null |

[官方说明](https://agentclientprotocol.com/protocol/v1/schema#sessioninfo)

### DeleteSessionResponse

类型：对象。

| 字段 | 必须出现 | 形状 |
| --- | --- | --- |
| `_meta` | 否 | 对象 或 null |

[官方说明](https://agentclientprotocol.com/protocol/v1/schema#deletesessionresponse)

### ResumeSessionResponse

类型：对象。

| 字段 | 必须出现 | 形状 |
| --- | --- | --- |
| `modes` | 否 | [SessionModeState](#sessionmodestate) 或 null |
| `configOptions` | 否 | 数组 或 null |
| `_meta` | 否 | 对象 或 null |

[官方说明](https://agentclientprotocol.com/protocol/v1/schema#resumesessionresponse)

### CloseSessionResponse

类型：对象。

| 字段 | 必须出现 | 形状 |
| --- | --- | --- |
| `_meta` | 否 | 对象 或 null |

[官方说明](https://agentclientprotocol.com/protocol/v1/schema#closesessionresponse)

### SetSessionModeResponse

类型：对象。

| 字段 | 必须出现 | 形状 |
| --- | --- | --- |
| `_meta` | 否 | 对象 或 null |

[官方说明](https://agentclientprotocol.com/protocol/v1/schema#setsessionmoderesponse)

### SetSessionConfigOptionResponse

类型：对象。

| 字段 | 必须出现 | 形状 |
| --- | --- | --- |
| `configOptions` | 是 | 数组，元素为 [SessionConfigOption](#sessionconfigoption) |
| `_meta` | 否 | 对象 或 null |

[官方说明](https://agentclientprotocol.com/protocol/v1/schema#setsessionconfigoptionresponse)

### PromptResponse

类型：对象。

| 字段 | 必须出现 | 形状 |
| --- | --- | --- |
| `stopReason` | 是 | [StopReason](#stopreason) |
| `_meta` | 否 | 对象 或 null |

[官方说明](https://agentclientprotocol.com/protocol/v1/schema#promptresponse)

### StopReason

类型：`"end_turn"` 或 `"max_tokens"` 或 `"max_turn_requests"` 或 `"refusal"` 或 `"cancelled"`。

[官方说明](https://agentclientprotocol.com/protocol/v1/schema#stopreason)

### ExtResponse

类型：任意 JSON。

[官方说明](https://agentclientprotocol.com/protocol/v1/schema#extresponse)

### Error

类型：对象。

| 字段 | 必须出现 | 形状 |
| --- | --- | --- |
| `code` | 是 | [ErrorCode](#errorcode) |
| `message` | 是 | 字符串 |
| `data` | 否 | 任意 JSON |

[官方说明](https://agentclientprotocol.com/protocol/v1/schema#error)

### ErrorCode

类型：`-32700` 或 `-32600` 或 `-32601` 或 `-32602` 或 `-32603` 或 `-32800` 或 `-32000` 或 `-32002` 或 整数。

[官方说明](https://agentclientprotocol.com/protocol/v1/schema#errorcode)

### AgentNotification

类型：对象。

| 字段 | 必须出现 | 形状 |
| --- | --- | --- |
| `method` | 是 | 字符串 |
| `params` | 否 | [SessionNotification](#sessionnotification) 或 [CompleteElicitationNotification](#completeelicitationnotification) 或 [ExtNotification](#extnotification) 或 null |

[官方说明](https://agentclientprotocol.com/protocol/v1/schema#agentnotification)

### SessionNotification

类型：对象。

| 字段 | 必须出现 | 形状 |
| --- | --- | --- |
| `sessionId` | 是 | [SessionId](#sessionid) |
| `update` | 是 | [SessionUpdate](#sessionupdate) |
| `_meta` | 否 | 对象 或 null |

[官方说明](https://agentclientprotocol.com/protocol/v1/schema#sessionnotification)

### SessionUpdate

类型：[ContentChunk](#contentchunk) 或 [ContentChunk](#contentchunk) 或 [ContentChunk](#contentchunk) 或 [ToolCall](#toolcall) 或 [ToolCallUpdate](#toolcallupdate) 或 [Plan](#plan) 或 [PlanUpdate](#planupdate) 或 [PlanRemoved](#planremoved) 或 [AvailableCommandsUpdate](#availablecommandsupdate) 或 [CurrentModeUpdate](#currentmodeupdate) 或 [ConfigOptionUpdate](#configoptionupdate) 或 [SessionInfoUpdate](#sessioninfoupdate) 或 [UsageUpdate](#usageupdate) 或 [Notice](#notice) 或 [CompactionUpdate](#compactionupdate) 或 [CompactionSummaryChunk](#compactionsummarychunk) 或 [SubagentUpdate](#subagentupdate) 或 [SessionMessage](#sessionmessage) 或 [SessionMessageChunk](#sessionmessagechunk)。

**变体 1**

| 字段 | 必须出现 | 形状 |
| --- | --- | --- |
| `sessionUpdate` | 是 | `"user_message_chunk"` |

**变体 2**

| 字段 | 必须出现 | 形状 |
| --- | --- | --- |
| `sessionUpdate` | 是 | `"agent_message_chunk"` |

**变体 3**

| 字段 | 必须出现 | 形状 |
| --- | --- | --- |
| `sessionUpdate` | 是 | `"agent_thought_chunk"` |

**变体 4**

| 字段 | 必须出现 | 形状 |
| --- | --- | --- |
| `sessionUpdate` | 是 | `"tool_call"` |

**变体 5**

| 字段 | 必须出现 | 形状 |
| --- | --- | --- |
| `sessionUpdate` | 是 | `"tool_call_update"` |

**变体 6**

| 字段 | 必须出现 | 形状 |
| --- | --- | --- |
| `sessionUpdate` | 是 | `"plan"` |

**变体 7**

| 字段 | 必须出现 | 形状 |
| --- | --- | --- |
| `sessionUpdate` | 是 | `"plan_update"` |

**变体 8**

| 字段 | 必须出现 | 形状 |
| --- | --- | --- |
| `sessionUpdate` | 是 | `"plan_removed"` |

**变体 9**

| 字段 | 必须出现 | 形状 |
| --- | --- | --- |
| `sessionUpdate` | 是 | `"available_commands_update"` |

**变体 10**

| 字段 | 必须出现 | 形状 |
| --- | --- | --- |
| `sessionUpdate` | 是 | `"current_mode_update"` |

**变体 11**

| 字段 | 必须出现 | 形状 |
| --- | --- | --- |
| `sessionUpdate` | 是 | `"config_option_update"` |

**变体 12**

| 字段 | 必须出现 | 形状 |
| --- | --- | --- |
| `sessionUpdate` | 是 | `"session_info_update"` |

**变体 13**

| 字段 | 必须出现 | 形状 |
| --- | --- | --- |
| `sessionUpdate` | 是 | `"usage_update"` |

**变体 14**

| 字段 | 必须出现 | 形状 |
| --- | --- | --- |
| `sessionUpdate` | 是 | `"notice"` |

**变体 15**

| 字段 | 必须出现 | 形状 |
| --- | --- | --- |
| `sessionUpdate` | 是 | `"compaction_update"` |

**变体 16**

| 字段 | 必须出现 | 形状 |
| --- | --- | --- |
| `sessionUpdate` | 是 | `"compaction_summary_chunk"` |

**变体 17**

| 字段 | 必须出现 | 形状 |
| --- | --- | --- |
| `sessionUpdate` | 是 | `"subagent_update"` |

**变体 18**

| 字段 | 必须出现 | 形状 |
| --- | --- | --- |
| `sessionUpdate` | 是 | `"session_message"` |

**变体 19**

| 字段 | 必须出现 | 形状 |
| --- | --- | --- |
| `sessionUpdate` | 是 | `"session_message_chunk"` |

[官方说明](https://agentclientprotocol.com/protocol/v1/schema#sessionupdate)

### MessageId

类型：字符串。

[官方说明](https://agentclientprotocol.com/protocol/v1/schema#messageid)

### ContentChunk

类型：对象。

| 字段 | 必须出现 | 形状 |
| --- | --- | --- |
| `content` | 是 | [ContentBlock](#contentblock) |
| `messageId` | 否 | [MessageId](#messageid) 或 null |
| `_meta` | 否 | 对象 或 null |

[官方说明](https://agentclientprotocol.com/protocol/v1/schema#contentchunk)

### ToolCall

类型：对象。

| 字段 | 必须出现 | 形状 |
| --- | --- | --- |
| `toolCallId` | 是 | [ToolCallId](#toolcallid) |
| `title` | 是 | 字符串 |
| `name` | 否 | 字符串 或 null |
| `kind` | 否 | [ToolKind](#toolkind) |
| `status` | 否 | [ToolCallStatus](#toolcallstatus) |
| `content` | 否 | 数组，元素为 [ToolCallContent](#toolcallcontent) |
| `locations` | 否 | 数组，元素为 [ToolCallLocation](#toolcalllocation) |
| `rawInput` | 否 | 任意 JSON |
| `rawOutput` | 否 | 任意 JSON |
| `_meta` | 否 | 对象 或 null |

[官方说明](https://agentclientprotocol.com/protocol/v1/schema#toolcall)

### PlanEntry

类型：对象。

| 字段 | 必须出现 | 形状 |
| --- | --- | --- |
| `content` | 是 | 字符串 |
| `priority` | 是 | [PlanEntryPriority](#planentrypriority) |
| `status` | 是 | [PlanEntryStatus](#planentrystatus) |
| `_meta` | 否 | 对象 或 null |

[官方说明](https://agentclientprotocol.com/protocol/v1/schema#planentry)

### PlanEntryPriority

类型：`"high"` 或 `"medium"` 或 `"low"`。

[官方说明](https://agentclientprotocol.com/protocol/v1/schema#planentrypriority)

### PlanEntryStatus

类型：`"pending"` 或 `"in_progress"` 或 `"completed"`。

[官方说明](https://agentclientprotocol.com/protocol/v1/schema#planentrystatus)

### Plan

类型：对象。

| 字段 | 必须出现 | 形状 |
| --- | --- | --- |
| `entries` | 是 | 数组，元素为 [PlanEntry](#planentry) |
| `_meta` | 否 | 对象 或 null |

[官方说明](https://agentclientprotocol.com/protocol/v1/schema#plan)

### PlanUpdateContent

类型：[PlanItems](#planitems) 或 [PlanMarkdown](#planmarkdown)。

**变体 1**

| 字段 | 必须出现 | 形状 |
| --- | --- | --- |
| `type` | 是 | `"items"` |

**变体 2**

| 字段 | 必须出现 | 形状 |
| --- | --- | --- |
| `type` | 是 | `"markdown"` |

[官方说明](https://agentclientprotocol.com/protocol/v1/schema#planupdatecontent)

### PlanId

类型：字符串。

[官方说明](https://agentclientprotocol.com/protocol/v1/schema#planid)

### PlanItems

类型：对象。

| 字段 | 必须出现 | 形状 |
| --- | --- | --- |
| `planId` | 是 | [PlanId](#planid) |
| `entries` | 是 | 数组，元素为 [PlanEntry](#planentry) |
| `_meta` | 否 | 对象 或 null |

[官方说明](https://agentclientprotocol.com/protocol/v1/schema#planitems)

### PlanMarkdown

类型：对象。

| 字段 | 必须出现 | 形状 |
| --- | --- | --- |
| `planId` | 是 | [PlanId](#planid) |
| `content` | 是 | 字符串 |
| `path` | 否 | 字符串 或 null |
| `_meta` | 否 | 对象 或 null |

[官方说明](https://agentclientprotocol.com/protocol/v1/schema#planmarkdown)

### PlanUpdate

类型：对象。

| 字段 | 必须出现 | 形状 |
| --- | --- | --- |
| `plan` | 是 | [PlanUpdateContent](#planupdatecontent) |
| `_meta` | 否 | 对象 或 null |

[官方说明](https://agentclientprotocol.com/protocol/v1/schema#planupdate)

### PlanRemoved

类型：对象。

| 字段 | 必须出现 | 形状 |
| --- | --- | --- |
| `planId` | 是 | [PlanId](#planid) |
| `_meta` | 否 | 对象 或 null |

[官方说明](https://agentclientprotocol.com/protocol/v1/schema#planremoved)

### AvailableCommand

类型：对象。

| 字段 | 必须出现 | 形状 |
| --- | --- | --- |
| `name` | 是 | 字符串 |
| `description` | 是 | 字符串 |
| `input` | 否 | [AvailableCommandInput](#availablecommandinput) 或 null |
| `_meta` | 否 | 对象 或 null |

[官方说明](https://agentclientprotocol.com/protocol/v1/schema#availablecommand)

### AvailableCommandInput

类型：[UnstructuredCommandInput](#unstructuredcommandinput)。

[官方说明](https://agentclientprotocol.com/protocol/v1/schema#availablecommandinput)

### UnstructuredCommandInput

类型：对象。

| 字段 | 必须出现 | 形状 |
| --- | --- | --- |
| `hint` | 是 | 字符串 |
| `_meta` | 否 | 对象 或 null |

[官方说明](https://agentclientprotocol.com/protocol/v1/schema#unstructuredcommandinput)

### AvailableCommandsUpdate

类型：对象。

| 字段 | 必须出现 | 形状 |
| --- | --- | --- |
| `availableCommands` | 是 | 数组，元素为 [AvailableCommand](#availablecommand) |
| `_meta` | 否 | 对象 或 null |

[官方说明](https://agentclientprotocol.com/protocol/v1/schema#availablecommandsupdate)

### CurrentModeUpdate

类型：对象。

| 字段 | 必须出现 | 形状 |
| --- | --- | --- |
| `currentModeId` | 是 | [SessionModeId](#sessionmodeid) |
| `_meta` | 否 | 对象 或 null |

[官方说明](https://agentclientprotocol.com/protocol/v1/schema#currentmodeupdate)

### ConfigOptionUpdate

类型：对象。

| 字段 | 必须出现 | 形状 |
| --- | --- | --- |
| `configOptions` | 是 | 数组，元素为 [SessionConfigOption](#sessionconfigoption) |
| `_meta` | 否 | 对象 或 null |

[官方说明](https://agentclientprotocol.com/protocol/v1/schema#configoptionupdate)

### SessionInfoUpdate

类型：对象。

| 字段 | 必须出现 | 形状 |
| --- | --- | --- |
| `title` | 否 | 字符串 或 null |
| `updatedAt` | 否 | 字符串 或 null |
| `_meta` | 否 | 对象 或 null |

[官方说明](https://agentclientprotocol.com/protocol/v1/schema#sessioninfoupdate)

### Cost

类型：对象。

| 字段 | 必须出现 | 形状 |
| --- | --- | --- |
| `amount` | 是 | 数值 |
| `currency` | 是 | 字符串 |
| `_meta` | 否 | 对象 或 null |

[官方说明](https://agentclientprotocol.com/protocol/v1/schema#cost)

### UsageUpdate

类型：对象。

| 字段 | 必须出现 | 形状 |
| --- | --- | --- |
| `used` | 是 | 整数 |
| `size` | 是 | 整数 |
| `cost` | 否 | [Cost](#cost) 或 null |
| `_meta` | 否 | 对象 或 null |

[官方说明](https://agentclientprotocol.com/protocol/v1/schema#usageupdate)

### NoticeSeverity

类型：`"info"` 或 `"warning"` 或 `"error"` 或 字符串。

[官方说明](https://agentclientprotocol.com/protocol/v1/schema#noticeseverity)

### Notice

类型：对象。

| 字段 | 必须出现 | 形状 |
| --- | --- | --- |
| `severity` | 是 | [NoticeSeverity](#noticeseverity) |
| `title` | 是 | 字符串 |
| `description` | 否 | 字符串 或 null |
| `_meta` | 否 | 对象 或 null |

[官方说明](https://agentclientprotocol.com/protocol/v1/schema#notice)

### CompactionId

类型：字符串。

[官方说明](https://agentclientprotocol.com/protocol/v1/schema#compactionid)

### CompactionStatus

类型：`"in_progress"` 或 `"completed"` 或 `"failed"` 或 `"cancelled"` 或 字符串。

[官方说明](https://agentclientprotocol.com/protocol/v1/schema#compactionstatus)

### CompactionUpdate

类型：对象。

| 字段 | 必须出现 | 形状 |
| --- | --- | --- |
| `compactionId` | 是 | [CompactionId](#compactionid) |
| `status` | 是 | [CompactionStatus](#compactionstatus) |
| `summary` | 否 | 数组 或 null |
| `error` | 否 | 字符串 或 null |
| `_meta` | 否 | 对象 或 null |

[官方说明](https://agentclientprotocol.com/protocol/v1/schema#compactionupdate)

### CompactionSummaryChunk

类型：对象。

| 字段 | 必须出现 | 形状 |
| --- | --- | --- |
| `compactionId` | 是 | [CompactionId](#compactionid) |
| `content` | 是 | [ContentBlock](#contentblock) |
| `_meta` | 否 | 对象 或 null |

[官方说明](https://agentclientprotocol.com/protocol/v1/schema#compactionsummarychunk)

### SubagentSessionCapabilities

类型：对象。

| 字段 | 必须出现 | 形状 |
| --- | --- | --- |
| `cancel` | 否 | [SessionCancelCapabilities](#sessioncancelcapabilities) 或 null |
| `_meta` | 否 | 对象 或 null |

[官方说明](https://agentclientprotocol.com/protocol/v1/schema#subagentsessioncapabilities)

### SessionCancelCapabilities

类型：对象。

| 字段 | 必须出现 | 形状 |
| --- | --- | --- |
| `_meta` | 否 | 对象 或 null |

[官方说明](https://agentclientprotocol.com/protocol/v1/schema#sessioncancelcapabilities)

### StateUpdate

类型：[RunningStateUpdate](#runningstateupdate) 或 [IdleStateUpdate](#idlestateupdate) 或 [RequiresActionStateUpdate](#requiresactionstateupdate) 或 [UnknownStateUpdate](#unknownstateupdate) 或 对象。

**变体 1**

| 字段 | 必须出现 | 形状 |
| --- | --- | --- |
| `state` | 是 | `"running"` |

**变体 2**

| 字段 | 必须出现 | 形状 |
| --- | --- | --- |
| `state` | 是 | `"idle"` |

**变体 3**

| 字段 | 必须出现 | 形状 |
| --- | --- | --- |
| `state` | 是 | `"requires_action"` |

**变体 4**

| 字段 | 必须出现 | 形状 |
| --- | --- | --- |
| `state` | 是 | `"unknown"` |

**变体 5**

| 字段 | 必须出现 | 形状 |
| --- | --- | --- |
| `state` | 是 | 字符串 |

[官方说明](https://agentclientprotocol.com/protocol/v1/schema#stateupdate)

### RunningStateUpdate

类型：对象。

| 字段 | 必须出现 | 形状 |
| --- | --- | --- |
| `_meta` | 否 | 对象 或 null |

[官方说明](https://agentclientprotocol.com/protocol/v1/schema#runningstateupdate)

### ErrorStopReason

类型：对象。

| 字段 | 必须出现 | 形状 |
| --- | --- | --- |
| `error` | 否 | [Error](#error) 或 null |

[官方说明](https://agentclientprotocol.com/protocol/v1/schema#errorstopreason)

### IdleStateUpdate

类型：对象 或 对象 或 对象 或 对象 或 对象 或 [ErrorStopReason](#errorstopreason) 或 对象 或 对象。

| 字段 | 必须出现 | 形状 |
| --- | --- | --- |
| `_meta` | 否 | 对象 或 null |
| `stopReason` | 否 | 字符串 或 null |

**变体 1**

| 字段 | 必须出现 | 形状 |
| --- | --- | --- |
| `stopReason` | 是 | `"end_turn"` |

**变体 2**

| 字段 | 必须出现 | 形状 |
| --- | --- | --- |
| `stopReason` | 是 | `"max_tokens"` |

**变体 3**

| 字段 | 必须出现 | 形状 |
| --- | --- | --- |
| `stopReason` | 是 | `"max_turn_requests"` |

**变体 4**

| 字段 | 必须出现 | 形状 |
| --- | --- | --- |
| `stopReason` | 是 | `"refusal"` |

**变体 5**

| 字段 | 必须出现 | 形状 |
| --- | --- | --- |
| `stopReason` | 是 | `"cancelled"` |

**变体 6**

| 字段 | 必须出现 | 形状 |
| --- | --- | --- |
| `stopReason` | 是 | `"error"` |

**变体 7**

| 字段 | 必须出现 | 形状 |
| --- | --- | --- |
| `stopReason` | 是 | 字符串 |

**变体 8**

| 字段 | 必须出现 | 形状 |
| --- | --- | --- |
| `stopReason` | 否 | null |

[官方说明](https://agentclientprotocol.com/protocol/v1/schema#idlestateupdate)

### RequiresActionStateUpdate

类型：对象。

| 字段 | 必须出现 | 形状 |
| --- | --- | --- |
| `_meta` | 否 | 对象 或 null |

[官方说明](https://agentclientprotocol.com/protocol/v1/schema#requiresactionstateupdate)

### UnknownStateUpdate

类型：对象。

| 字段 | 必须出现 | 形状 |
| --- | --- | --- |
| `_meta` | 否 | 对象 或 null |

[官方说明](https://agentclientprotocol.com/protocol/v1/schema#unknownstateupdate)

### SubagentUpdate

类型：对象。

| 字段 | 必须出现 | 形状 |
| --- | --- | --- |
| `sessionId` | 是 | [SessionId](#sessionid) |
| `title` | 否 | 字符串 或 null |
| `description` | 否 | 字符串 或 null |
| `capabilities` | 否 | [SubagentSessionCapabilities](#subagentsessioncapabilities) 或 null |
| `state` | 否 | [StateUpdate](#stateupdate) 或 null |
| `cwd` | 否 | 字符串 或 null |
| `additionalDirectories` | 否 | 数组 或 null |
| `_meta` | 否 | 对象 或 null |

[官方说明](https://agentclientprotocol.com/protocol/v1/schema#subagentupdate)

### SessionMessage

类型：对象。

| 字段 | 必须出现 | 形状 |
| --- | --- | --- |
| `messageId` | 是 | [MessageId](#messageid) |
| `senderSessionId` | 否 | [SessionId](#sessionid) 或 null |
| `recipientSessionId` | 否 | [SessionId](#sessionid) 或 null |
| `senderMessageId` | 否 | [MessageId](#messageid) 或 null |
| `recipientMessageId` | 否 | [MessageId](#messageid) 或 null |
| `content` | 否 | 数组 或 null |
| `_meta` | 否 | 对象 或 null |

[官方说明](https://agentclientprotocol.com/protocol/v1/schema#sessionmessage)

### SessionMessageChunk

类型：对象。

| 字段 | 必须出现 | 形状 |
| --- | --- | --- |
| `messageId` | 是 | [MessageId](#messageid) |
| `content` | 是 | [ContentBlock](#contentblock) |
| `_meta` | 否 | 对象 或 null |

[官方说明](https://agentclientprotocol.com/protocol/v1/schema#sessionmessagechunk)

### CompleteElicitationNotification

类型：对象。

| 字段 | 必须出现 | 形状 |
| --- | --- | --- |
| `elicitationId` | 是 | [ElicitationId](#elicitationid) |
| `_meta` | 否 | 对象 或 null |

[官方说明](https://agentclientprotocol.com/protocol/v1/schema#completeelicitationnotification)

### ExtNotification

类型：任意 JSON。

[官方说明](https://agentclientprotocol.com/protocol/v1/schema#extnotification)

### ClientRequest

类型：对象。

| 字段 | 必须出现 | 形状 |
| --- | --- | --- |
| `id` | 是 | [RequestId](#requestid) |
| `method` | 是 | 字符串 |
| `params` | 否 | [InitializeRequest](#initializerequest) 或 [AuthenticateRequest](#authenticaterequest) 或 [LogoutRequest](#logoutrequest) 或 [NewSessionRequest](#newsessionrequest) 或 [LoadSessionRequest](#loadsessionrequest) 或 [ListSessionsRequest](#listsessionsrequest) 或 [DeleteSessionRequest](#deletesessionrequest) 或 [ResumeSessionRequest](#resumesessionrequest) 或 [CloseSessionRequest](#closesessionrequest) 或 [SetSessionModeRequest](#setsessionmoderequest) 或 [SetSessionConfigOptionRequest](#setsessionconfigoptionrequest) 或 [PromptRequest](#promptrequest) 或 [ExtRequest](#extrequest) 或 null |

[官方说明](https://agentclientprotocol.com/protocol/v1/schema#clientrequest)

### InitializeRequest

类型：对象。

| 字段 | 必须出现 | 形状 |
| --- | --- | --- |
| `protocolVersion` | 是 | [ProtocolVersion](#protocolversion) |
| `clientCapabilities` | 否 | [ClientCapabilities](#clientcapabilities) |
| `clientInfo` | 否 | [Implementation](#implementation) 或 null |
| `_meta` | 否 | 对象 或 null |

[官方说明](https://agentclientprotocol.com/protocol/v1/schema#initializerequest)

### ClientCapabilities

类型：对象。

| 字段 | 必须出现 | 形状 |
| --- | --- | --- |
| `fs` | 否 | [FileSystemCapabilities](#filesystemcapabilities) |
| `terminal` | 否 | 布尔值 |
| `session` | 否 | [ClientSessionCapabilities](#clientsessioncapabilities) 或 null |
| `subagents` | 否 | [SubagentCapabilities](#subagentcapabilities) 或 null |
| `plan` | 否 | [PlanCapabilities](#plancapabilities) 或 null |
| `auth` | 否 | [AuthCapabilities](#authcapabilities) |
| `elicitation` | 否 | [ElicitationCapabilities](#elicitationcapabilities) 或 null |
| `_meta` | 否 | 对象 或 null |

[官方说明](https://agentclientprotocol.com/protocol/v1/schema#clientcapabilities)

### FileSystemCapabilities

类型：对象。

| 字段 | 必须出现 | 形状 |
| --- | --- | --- |
| `readTextFile` | 否 | 布尔值 |
| `writeTextFile` | 否 | 布尔值 |
| `_meta` | 否 | 对象 或 null |

[官方说明](https://agentclientprotocol.com/protocol/v1/schema#filesystemcapabilities)

### ClientSessionCapabilities

类型：对象。

| 字段 | 必须出现 | 形状 |
| --- | --- | --- |
| `compaction` | 否 | [CompactionCapabilities](#compactioncapabilities) 或 null |
| `configOptions` | 否 | [SessionConfigOptionsCapabilities](#sessionconfigoptionscapabilities) 或 null |
| `notices` | 否 | [NoticeCapabilities](#noticecapabilities) 或 null |
| `_meta` | 否 | 对象 或 null |

[官方说明](https://agentclientprotocol.com/protocol/v1/schema#clientsessioncapabilities)

### CompactionCapabilities

类型：对象。

[官方说明](https://agentclientprotocol.com/protocol/v1/schema#compactioncapabilities)

### SessionConfigOptionsCapabilities

类型：对象。

| 字段 | 必须出现 | 形状 |
| --- | --- | --- |
| `boolean` | 否 | [BooleanConfigOptionCapabilities](#booleanconfigoptioncapabilities) 或 null |
| `_meta` | 否 | 对象 或 null |

[官方说明](https://agentclientprotocol.com/protocol/v1/schema#sessionconfigoptionscapabilities)

### BooleanConfigOptionCapabilities

类型：对象。

| 字段 | 必须出现 | 形状 |
| --- | --- | --- |
| `_meta` | 否 | 对象 或 null |

[官方说明](https://agentclientprotocol.com/protocol/v1/schema#booleanconfigoptioncapabilities)

### NoticeCapabilities

类型：对象。

[官方说明](https://agentclientprotocol.com/protocol/v1/schema#noticecapabilities)

### SubagentCapabilities

类型：对象。

| 字段 | 必须出现 | 形状 |
| --- | --- | --- |
| `_meta` | 否 | 对象 或 null |

[官方说明](https://agentclientprotocol.com/protocol/v1/schema#subagentcapabilities)

### PlanCapabilities

类型：对象。

| 字段 | 必须出现 | 形状 |
| --- | --- | --- |
| `_meta` | 否 | 对象 或 null |

[官方说明](https://agentclientprotocol.com/protocol/v1/schema#plancapabilities)

### AuthCapabilities

类型：对象。

| 字段 | 必须出现 | 形状 |
| --- | --- | --- |
| `terminal` | 否 | 布尔值 |
| `_meta` | 否 | 对象 或 null |

[官方说明](https://agentclientprotocol.com/protocol/v1/schema#authcapabilities)

### ElicitationCapabilities

类型：对象。

| 字段 | 必须出现 | 形状 |
| --- | --- | --- |
| `form` | 否 | [ElicitationFormCapabilities](#elicitationformcapabilities) 或 null |
| `url` | 否 | [ElicitationUrlCapabilities](#elicitationurlcapabilities) 或 null |
| `_meta` | 否 | 对象 或 null |

[官方说明](https://agentclientprotocol.com/protocol/v1/schema#elicitationcapabilities)

### ElicitationFormCapabilities

类型：对象。

| 字段 | 必须出现 | 形状 |
| --- | --- | --- |
| `_meta` | 否 | 对象 或 null |

[官方说明](https://agentclientprotocol.com/protocol/v1/schema#elicitationformcapabilities)

### ElicitationUrlCapabilities

类型：对象。

| 字段 | 必须出现 | 形状 |
| --- | --- | --- |
| `_meta` | 否 | 对象 或 null |

[官方说明](https://agentclientprotocol.com/protocol/v1/schema#elicitationurlcapabilities)

### AuthenticateRequest

类型：对象。

| 字段 | 必须出现 | 形状 |
| --- | --- | --- |
| `methodId` | 是 | [AuthMethodId](#authmethodid) |
| `_meta` | 否 | 对象 或 null |

[官方说明](https://agentclientprotocol.com/protocol/v1/schema#authenticaterequest)

### LogoutRequest

类型：对象。

| 字段 | 必须出现 | 形状 |
| --- | --- | --- |
| `_meta` | 否 | 对象 或 null |

[官方说明](https://agentclientprotocol.com/protocol/v1/schema#logoutrequest)

### NewSessionRequest

类型：对象。

| 字段 | 必须出现 | 形状 |
| --- | --- | --- |
| `cwd` | 是 | 字符串 |
| `additionalDirectories` | 否 | 数组，元素为 字符串 |
| `mcpServers` | 是 | 数组，元素为 [McpServer](#mcpserver) |
| `systemPrompt` | 否 | [SystemPrompt](#systemprompt) 或 null |
| `_meta` | 否 | 对象 或 null |

[官方说明](https://agentclientprotocol.com/protocol/v1/schema#newsessionrequest)

### McpServer

类型：[McpServerHttp](#mcpserverhttp) 或 [McpServerSse](#mcpserversse) 或 [McpServerStdio](#mcpserverstdio)。

**变体 1**

| 字段 | 必须出现 | 形状 |
| --- | --- | --- |
| `type` | 是 | `"http"` |

**变体 2**

| 字段 | 必须出现 | 形状 |
| --- | --- | --- |
| `type` | 是 | `"sse"` |

[官方说明](https://agentclientprotocol.com/protocol/v1/schema#mcpserver)

### HttpHeader

类型：对象。

| 字段 | 必须出现 | 形状 |
| --- | --- | --- |
| `name` | 是 | 字符串 |
| `value` | 是 | 字符串 |
| `_meta` | 否 | 对象 或 null |

[官方说明](https://agentclientprotocol.com/protocol/v1/schema#httpheader)

### McpServerHttp

类型：对象。

| 字段 | 必须出现 | 形状 |
| --- | --- | --- |
| `name` | 是 | 字符串 |
| `url` | 是 | 字符串 |
| `headers` | 是 | 数组，元素为 [HttpHeader](#httpheader) |
| `_meta` | 否 | 对象 或 null |

[官方说明](https://agentclientprotocol.com/protocol/v1/schema#mcpserverhttp)

### McpServerSse

类型：对象。

| 字段 | 必须出现 | 形状 |
| --- | --- | --- |
| `name` | 是 | 字符串 |
| `url` | 是 | 字符串 |
| `headers` | 是 | 数组，元素为 [HttpHeader](#httpheader) |
| `_meta` | 否 | 对象 或 null |

[官方说明](https://agentclientprotocol.com/protocol/v1/schema#mcpserversse)

### McpServerStdio

类型：对象。

| 字段 | 必须出现 | 形状 |
| --- | --- | --- |
| `name` | 是 | 字符串 |
| `command` | 是 | 字符串 |
| `args` | 是 | 数组，元素为 字符串 |
| `env` | 是 | 数组，元素为 [EnvVariable](#envvariable) |
| `_meta` | 否 | 对象 或 null |

[官方说明](https://agentclientprotocol.com/protocol/v1/schema#mcpserverstdio)

### SystemPrompt

类型：对象。

| 字段 | 必须出现 | 形状 |
| --- | --- | --- |
| `mode` | 是 | [SystemPromptMode](#systempromptmode) |
| `content` | 是 | 数组，元素为 [ContentBlock](#contentblock) |
| `_meta` | 否 | 对象 或 null |

[官方说明](https://agentclientprotocol.com/protocol/v1/schema#systemprompt)

### SystemPromptMode

类型：`"append"` 或 `"override"` 或 字符串。

[官方说明](https://agentclientprotocol.com/protocol/v1/schema#systempromptmode)

### LoadSessionRequest

类型：对象。

| 字段 | 必须出现 | 形状 |
| --- | --- | --- |
| `mcpServers` | 是 | 数组，元素为 [McpServer](#mcpserver) |
| `cwd` | 是 | 字符串 |
| `additionalDirectories` | 否 | 数组，元素为 字符串 |
| `sessionId` | 是 | [SessionId](#sessionid) |
| `systemPrompt` | 否 | [SystemPrompt](#systemprompt) 或 null |
| `_meta` | 否 | 对象 或 null |

[官方说明](https://agentclientprotocol.com/protocol/v1/schema#loadsessionrequest)

### ListSessionsRequest

类型：对象。

| 字段 | 必须出现 | 形状 |
| --- | --- | --- |
| `cwd` | 否 | 字符串 或 null |
| `cursor` | 否 | 字符串 或 null |
| `_meta` | 否 | 对象 或 null |

[官方说明](https://agentclientprotocol.com/protocol/v1/schema#listsessionsrequest)

### DeleteSessionRequest

类型：对象。

| 字段 | 必须出现 | 形状 |
| --- | --- | --- |
| `sessionId` | 是 | [SessionId](#sessionid) |
| `_meta` | 否 | 对象 或 null |

[官方说明](https://agentclientprotocol.com/protocol/v1/schema#deletesessionrequest)

### ResumeSessionRequest

类型：对象。

| 字段 | 必须出现 | 形状 |
| --- | --- | --- |
| `sessionId` | 是 | [SessionId](#sessionid) |
| `cwd` | 是 | 字符串 |
| `additionalDirectories` | 否 | 数组，元素为 字符串 |
| `mcpServers` | 否 | 数组，元素为 [McpServer](#mcpserver) |
| `systemPrompt` | 否 | [SystemPrompt](#systemprompt) 或 null |
| `_meta` | 否 | 对象 或 null |

[官方说明](https://agentclientprotocol.com/protocol/v1/schema#resumesessionrequest)

### CloseSessionRequest

类型：对象。

| 字段 | 必须出现 | 形状 |
| --- | --- | --- |
| `sessionId` | 是 | [SessionId](#sessionid) |
| `_meta` | 否 | 对象 或 null |

[官方说明](https://agentclientprotocol.com/protocol/v1/schema#closesessionrequest)

### SetSessionModeRequest

类型：对象。

| 字段 | 必须出现 | 形状 |
| --- | --- | --- |
| `sessionId` | 是 | [SessionId](#sessionid) |
| `modeId` | 是 | [SessionModeId](#sessionmodeid) |
| `_meta` | 否 | 对象 或 null |

[官方说明](https://agentclientprotocol.com/protocol/v1/schema#setsessionmoderequest)

### SetSessionConfigOptionRequest

类型：对象 或 对象。

| 字段 | 必须出现 | 形状 |
| --- | --- | --- |
| `sessionId` | 是 | [SessionId](#sessionid) |
| `configId` | 是 | [SessionConfigId](#sessionconfigid) |
| `_meta` | 否 | 对象 或 null |

**变体 1**

| 字段 | 必须出现 | 形状 |
| --- | --- | --- |
| `type` | 是 | `"boolean"` |
| `value` | 是 | 布尔值 |

**变体 2**

| 字段 | 必须出现 | 形状 |
| --- | --- | --- |
| `value` | 是 | [SessionConfigValueId](#sessionconfigvalueid) |

[官方说明](https://agentclientprotocol.com/protocol/v1/schema#setsessionconfigoptionrequest)

### PromptRequest

类型：对象。

| 字段 | 必须出现 | 形状 |
| --- | --- | --- |
| `sessionId` | 是 | [SessionId](#sessionid) |
| `prompt` | 是 | 数组，元素为 [ContentBlock](#contentblock) |
| `_meta` | 否 | 对象 或 null |

[官方说明](https://agentclientprotocol.com/protocol/v1/schema#promptrequest)

### ClientResponse

类型：对象 或 对象。

**变体 1**

| 字段 | 必须出现 | 形状 |
| --- | --- | --- |
| `id` | 是 | [RequestId](#requestid) |
| `result` | 是 | [WriteTextFileResponse](#writetextfileresponse) 或 [ReadTextFileResponse](#readtextfileresponse) 或 [RequestPermissionResponse](#requestpermissionresponse) 或 [CreateTerminalResponse](#createterminalresponse) 或 [TerminalOutputResponse](#terminaloutputresponse) 或 [ReleaseTerminalResponse](#releaseterminalresponse) 或 [WaitForTerminalExitResponse](#waitforterminalexitresponse) 或 [KillTerminalResponse](#killterminalresponse) 或 [CreateElicitationResponse](#createelicitationresponse) 或 [ExtResponse](#extresponse) |

**变体 2**

| 字段 | 必须出现 | 形状 |
| --- | --- | --- |
| `id` | 是 | [RequestId](#requestid) |
| `error` | 是 | [Error](#error) |

[官方说明](https://agentclientprotocol.com/protocol/v1/schema#clientresponse)

### WriteTextFileResponse

类型：对象。

| 字段 | 必须出现 | 形状 |
| --- | --- | --- |
| `_meta` | 否 | 对象 或 null |

[官方说明](https://agentclientprotocol.com/protocol/v1/schema#writetextfileresponse)

### ReadTextFileResponse

类型：对象。

| 字段 | 必须出现 | 形状 |
| --- | --- | --- |
| `content` | 是 | 字符串 |
| `_meta` | 否 | 对象 或 null |

[官方说明](https://agentclientprotocol.com/protocol/v1/schema#readtextfileresponse)

### RequestPermissionResponse

类型：对象。

| 字段 | 必须出现 | 形状 |
| --- | --- | --- |
| `outcome` | 是 | [RequestPermissionOutcome](#requestpermissionoutcome) |
| `_meta` | 否 | 对象 或 null |

[官方说明](https://agentclientprotocol.com/protocol/v1/schema#requestpermissionresponse)

### RequestPermissionOutcome

类型：对象 或 [SelectedPermissionOutcome](#selectedpermissionoutcome)。

**变体 1**

| 字段 | 必须出现 | 形状 |
| --- | --- | --- |
| `outcome` | 是 | `"cancelled"` |

**变体 2**

| 字段 | 必须出现 | 形状 |
| --- | --- | --- |
| `outcome` | 是 | `"selected"` |

[官方说明](https://agentclientprotocol.com/protocol/v1/schema#requestpermissionoutcome)

### SelectedPermissionOutcome

类型：对象。

| 字段 | 必须出现 | 形状 |
| --- | --- | --- |
| `optionId` | 是 | [PermissionOptionId](#permissionoptionid) |
| `_meta` | 否 | 对象 或 null |

[官方说明](https://agentclientprotocol.com/protocol/v1/schema#selectedpermissionoutcome)

### CreateTerminalResponse

类型：对象。

| 字段 | 必须出现 | 形状 |
| --- | --- | --- |
| `terminalId` | 是 | [TerminalId](#terminalid) |
| `_meta` | 否 | 对象 或 null |

[官方说明](https://agentclientprotocol.com/protocol/v1/schema#createterminalresponse)

### TerminalOutputResponse

类型：对象。

| 字段 | 必须出现 | 形状 |
| --- | --- | --- |
| `output` | 是 | 字符串 |
| `truncated` | 是 | 布尔值 |
| `exitStatus` | 否 | [TerminalExitStatus](#terminalexitstatus) 或 null |
| `_meta` | 否 | 对象 或 null |

[官方说明](https://agentclientprotocol.com/protocol/v1/schema#terminaloutputresponse)

### TerminalExitStatus

类型：对象。

| 字段 | 必须出现 | 形状 |
| --- | --- | --- |
| `exitCode` | 否 | 整数 或 null |
| `signal` | 否 | 字符串 或 null |
| `_meta` | 否 | 对象 或 null |

[官方说明](https://agentclientprotocol.com/protocol/v1/schema#terminalexitstatus)

### ReleaseTerminalResponse

类型：对象。

| 字段 | 必须出现 | 形状 |
| --- | --- | --- |
| `_meta` | 否 | 对象 或 null |

[官方说明](https://agentclientprotocol.com/protocol/v1/schema#releaseterminalresponse)

### WaitForTerminalExitResponse

类型：对象。

| 字段 | 必须出现 | 形状 |
| --- | --- | --- |
| `exitCode` | 否 | 整数 或 null |
| `signal` | 否 | 字符串 或 null |
| `_meta` | 否 | 对象 或 null |

[官方说明](https://agentclientprotocol.com/protocol/v1/schema#waitforterminalexitresponse)

### KillTerminalResponse

类型：对象。

| 字段 | 必须出现 | 形状 |
| --- | --- | --- |
| `_meta` | 否 | 对象 或 null |

[官方说明](https://agentclientprotocol.com/protocol/v1/schema#killterminalresponse)

### CreateElicitationResponse

类型：[ElicitationAcceptAction](#elicitationacceptaction) 或 对象 或 对象 或 对象。

| 字段 | 必须出现 | 形状 |
| --- | --- | --- |
| `_meta` | 否 | 对象 或 null |

**变体 1**

| 字段 | 必须出现 | 形状 |
| --- | --- | --- |
| `action` | 是 | `"accept"` |

**变体 2**

| 字段 | 必须出现 | 形状 |
| --- | --- | --- |
| `action` | 是 | `"decline"` |

**变体 3**

| 字段 | 必须出现 | 形状 |
| --- | --- | --- |
| `action` | 是 | `"cancel"` |

**变体 4**

| 字段 | 必须出现 | 形状 |
| --- | --- | --- |
| `action` | 是 | 字符串 |

[官方说明](https://agentclientprotocol.com/protocol/v1/schema#createelicitationresponse)

### ElicitationContentValue

类型：字符串 或 整数 或 数值 或 布尔值 或 数组，元素为 字符串。

[官方说明](https://agentclientprotocol.com/protocol/v1/schema#elicitationcontentvalue)

### ElicitationAcceptAction

类型：对象。

| 字段 | 必须出现 | 形状 |
| --- | --- | --- |
| `content` | 否 | 对象 或 null |

[官方说明](https://agentclientprotocol.com/protocol/v1/schema#elicitationacceptaction)

### ClientNotification

类型：对象。

| 字段 | 必须出现 | 形状 |
| --- | --- | --- |
| `method` | 是 | 字符串 |
| `params` | 否 | [CancelNotification](#cancelnotification) 或 [ExtNotification](#extnotification) 或 null |

[官方说明](https://agentclientprotocol.com/protocol/v1/schema#clientnotification)

### CancelNotification

类型：对象。

| 字段 | 必须出现 | 形状 |
| --- | --- | --- |
| `sessionId` | 是 | [SessionId](#sessionid) |
| `_meta` | 否 | 对象 或 null |

[官方说明](https://agentclientprotocol.com/protocol/v1/schema#cancelnotification)

### CancelRequestNotification

类型：对象。

| 字段 | 必须出现 | 形状 |
| --- | --- | --- |
| `requestId` | 是 | [RequestId](#requestid) |
| `_meta` | 否 | 对象 或 null |

[官方说明](https://agentclientprotocol.com/protocol/v1/schema#cancelrequestnotification)

## 校注
- 字段列表机械生成自固定提交的稳定 JSON Schema。说明字段保留了官方英文链接与原始定义入口，未被逐字段逐句译成中文。
- 官方在线 Schema 和固定快照可能随版本分流。实现或读测试前应核对目标版本。

---

[官方原页](https://agentclientprotocol.com/protocol/v1/schema) · [固定版本原文](https://github.com/agentclientprotocol/agent-client-protocol/blob/927e31867b31b1e3c961c7edee7e3680b90be718/docs/protocol/v1/schema.mdx) · [返回目录](../README.md)
