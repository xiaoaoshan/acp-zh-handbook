# 工具调用

工具调用让客户端理解 Agent 正在做什么、状态怎样，以及是否需要授权。

## 创建与更新

模型提出工具调用时，Agent 应发送 `tool_call` 更新，携带 `toolCallId`、`title`，可附工具名称 `name`、类别 `kind`、`status`、内容、位置、原始输入输出。状态默认为 `pending`。类别表达操作性质，标题是面向用户的文字。随后使用 `tool_call_update` 和同一个 ID 更新，除 ID 外只需填写变化字段。`name`、`rawInput`、`rawOutput` 的省略或 `null` 在更新时均保留原值。原始输入或输出可以是任意 JSON 值。

## 请求许可

Agent 可在执行前发送 `session/request_permission`。参数为会话 ID、工具更新明细及候选 `options`。客户端回应同一 RPC 请求，使用 `outcome: "selected"` 加选中的 `optionId`，或使用 `outcome: "cancelled"`。取消当前回合时必须让待处理权限请求得到取消响应。客户端可依用户设置自动允许或拒绝。权限选项 `kind` 包括 `allow_once`、`allow_always`、`reject_once`、`reject_always`，呈现文字在 `name`。

### 安全

客户端应展示完整命令、路径与目标，参考类别、位置和内容描述操作，并标明标题是 Agent 提供的文字。自动批准不应只凭标题或选项文字。选项文字不应和类别矛盾。Agent 不应把未知结果当授权，只应执行得到批准的操作。命令或实际目标变化时应重新请求。记忆型授权或拒绝应有明确作用范围，不应超范围应用，也不应在用户没有操作时降低监督级别。

## 状态、内容与跟随

线上的工具状态包括 `pending`、`in_progress`、`completed` 和 `failed`。工具内容可以包含普通内容块、差异、终端引用；支持子 Agent 时可带会话引用。差异表达文件路径及修改前后文本，终端引用提供 `terminalId`，会话引用定位已经公告的会话。`locations` 可定位涉及的文件和行，客户端可据此提供跟随跳转等体验。

## 原文示例

以下按原页出现顺序保留报文、命令或流程图，字段和值保持原样。片段需结合该页上下文阅读。

```json
{
  "jsonrpc": "2.0",
  "method": "session/update",
  "params": {
    "sessionId": "sess_abc123def456",
    "update": {
      "sessionUpdate": "tool_call",
      "toolCallId": "call_001",
      "title": "Reading configuration file",
      "name": "read_file",
      "kind": "read",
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
      "sessionUpdate": "tool_call_update",
      "toolCallId": "call_001",
      "status": "in_progress",
      "content": [
        {
          "type": "content",
          "content": {
            "type": "text",
            "text": "Found 3 configuration files..."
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
  "id": 5,
  "method": "session/request_permission",
  "params": {
    "sessionId": "sess_abc123def456",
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
  "id": 5,
  "result": {
    "outcome": {
      "outcome": "selected",
      "optionId": "allow-once"
    }
  }
}
```

```json
{
  "jsonrpc": "2.0",
  "id": 5,
  "result": {
    "outcome": {
      "outcome": "cancelled"
    }
  }
}
```

```json
{
  "type": "content",
  "content": {
    "type": "text",
    "text": "Analysis complete. Found 3 issues."
  }
}
```

```json
{
  "type": "diff",
  "path": "/home/user/project/src/config.json",
  "oldText": "{\n  \"debug\": false\n}",
  "newText": "{\n  \"debug\": true\n}"
}
```

```json
{
  "type": "terminal",
  "terminalId": "term_xyz789"
}
```

```json
{
  "type": "session",
  "sessionId": "sess_child_1"
}
```

```json
{
  "path": "/home/user/project/src/main.py",
  "line": 42
}
```

## 校注
- `toolCallId` 表示工具记录，权限 RPC 的 `id` 表示一问一答，不能拿其中一个替代另一个。
- 界面在取消时可显示「已取消」，这不是本页列出的线上工具状态。
- 更新 `null` 是否清空值由各类型定义。工具的 `rawInput` 留旧值，压缩的 `summary` 则会被清空。

---

[官方原页](https://agentclientprotocol.com/protocol/v1/tool-calls) · [固定版本原文](https://github.com/agentclientprotocol/agent-client-protocol/blob/927e31867b31b1e3c961c7edee7e3680b90be718/docs/protocol/v1/tool-calls.mdx) · [返回目录](../README.md)
