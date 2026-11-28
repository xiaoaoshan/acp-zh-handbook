# 文件系统

文件方法让 Agent 在客户端环境中读写文本。读操作可访问编辑器中尚未保存的内容，写操作也让客户端得以跟踪由 Agent 发起的文件变更。

## 检查支持

使用之前，Agent 必须查看初始化里客户端公布的 `fs.readTextFile`、`fs.writeTextFile`。对应值缺失或为假时不得调用相关方法。

## 读文件

`fs/read_text_file` 带 `sessionId` 和绝对 `path`，可以附从 1 开始的 `line` 及最大读取行数 `limit`。会话决定哪些工作区根在范围内。客户端响应 `content`，可包含编辑器中的未保存改动。

## 写文件

`fs/write_text_file` 带 `sessionId`、绝对 `path` 与要写入的全文 `content`。文件不存在时客户端必须创建它。成功返回空结果。

## 安全

客户端实际执行操作，因而负责自身检查。Agent 先前的授权请求不能代替检查。客户端应该在使用时按会话根校验路径，越界则拒绝或询问。对版本控制钩子、编辑器或 Agent 设置、MCP 配置等影响执行和审批的文件，写入前应询问用户。

## 原文示例

以下按原页出现顺序保留报文、命令或流程图，字段和值保持原样。片段需结合该页上下文阅读。

```json
{
  "jsonrpc": "2.0",
  "id": 0,
  "method": "initialize",
  "params": {
    "protocolVersion": 1,
    "clientCapabilities": {
      "fs": {
        "readTextFile": true,
        "writeTextFile": true
      }
    }
  }
}
```

```json
{
  "jsonrpc": "2.0",
  "id": 3,
  "method": "fs/read_text_file",
  "params": {
    "sessionId": "sess_abc123def456",
    "path": "/home/user/project/src/main.py",
    "line": 10,
    "limit": 50
  }
}
```

```json
{
  "jsonrpc": "2.0",
  "id": 3,
  "result": {
    "content": "def hello_world():\n    print('Hello, world!')\n"
  }
}
```

```json
{
  "jsonrpc": "2.0",
  "id": 4,
  "method": "fs/write_text_file",
  "params": {
    "sessionId": "sess_abc123def456",
    "path": "/home/user/project/config.json",
    "content": "{\n  \"debug\": true,\n  \"version\": \"1.0.0\"\n}"
  }
}
```

```json
{
  "jsonrpc": "2.0",
  "id": 4,
  "result": {}
}
```

## 校注
- 读写能力是两个独立开关，客户端可以提供读取而不提供写入。
- 写入参数是目标内容。供人查看的差异是另一种协议结构，见[工具调用](tool-calls.md)。

---

[官方原页](https://agentclientprotocol.com/protocol/v1/file-system) · [固定版本原文](https://github.com/agentclientprotocol/agent-client-protocol/blob/927e31867b31b1e3c961c7edee7e3680b90be718/docs/protocol/v1/file-system.mdx) · [返回目录](../README.md)
