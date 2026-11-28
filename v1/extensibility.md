# 扩展性

ACP 预留 `_meta` 和带下划线前缀的方法名，以支持实现扩展。双方可以添加扩展数据和独有请求、通知，同时保留基础协议的兼容性。

## `_meta` 字段

许多请求、响应、通知及数据对象预留 `_meta`。实现不得对未知键的值做假设。为避免碰撞，可以用自己控制的反向域名加斜杠命名，如 `com.example/feature`。扩展能力也可在初始化能力对象的 `_meta` 中公告。

## 扩展方法

公开自定义请求时方法名必须以下划线开头，例如 `_com.example/feature`。自定义请求带 ID 并按 JSON-RPC 得到结果或错误；通知则不带 ID。使用能力或文档明确扩展如何协商与降级。

## 原文示例

以下按原页出现顺序保留报文、命令或流程图，字段和值保持原样。片段需结合该页上下文阅读。

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "method": "session/prompt",
  "params": {
    "sessionId": "sess_abc123def456",
    "prompt": [
      {
        "type": "text",
        "text": "Hello, world!"
      }
    ],
    "_meta": {
      "traceparent": "00-80e1afed08e019fc1110464cfa66635c-7a085853722dc6d2-01",
      "com.example/debugMode": true
    }
  }
}
```

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "method": "_com.example/workspace/buffers",
  "params": {
    "language": "rust"
  }
}
```

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "result": {
    "buffers": [
      { "id": 0, "path": "/home/user/project/src/main.rs" },
      { "id": 1, "path": "/home/user/project/src/editor.rs" }
    ]
  }
}
```

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "error": {
    "code": -32601,
    "message": "Method not found"
  }
}
```

```json
{
  "jsonrpc": "2.0",
  "method": "_com.example/file_opened",
  "params": {
    "path": "/home/user/project/src/editor.rs"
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
      "loadSession": true,
      "_meta": {
        "com.example/workspace": true,
        "com.example/fileNotifications": true
      }
    }
  }
}
```

## 校注
- 下划线是线上方法名的一部分，反向域名是防冲突的命名约定。
- `_meta` 不是秘密存储区，凭据不应放进去，见[安全注意事项](security.md)。

---

[官方原页](https://agentclientprotocol.com/protocol/v1/extensibility) · [固定版本原文](https://github.com/agentclientprotocol/agent-client-protocol/blob/927e31867b31b1e3c961c7edee7e3680b90be718/docs/protocol/v1/extensibility.mdx) · [返回目录](../README.md)
