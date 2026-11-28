# 终端

终端方法允许 Agent 请客户端运行和管理命令，从而获取命令输出并控制进程。使用这些方法前，Agent 必须确认 `clientCapabilities.terminal` 为真。

## 执行命令

`terminal/create` 的参数有会话 ID、`command`，可附 `args`、键值形式的 `env`、绝对 `cwd` 和保留输出的字节上限 `outputByteLimit`。输出超限时从最早的一端截断，客户端必须在字符边界截断，即使保留的字节略少于上限。调用创建后立即返回 `terminalId`，命令继续在后台运行。

## 嵌入工具调用

Agent 可以在工具内容里引用 `terminalId`，客户端可呈现实时输出。终端被释放后，客户端应该继续展示此前已经得到的输出。

## 读取输出和等待退出

`terminal/output` 无需等待结束，返回当前输出及是否截断，进程退出后才带 `exitStatus`。其中 `exitCode`、`signal` 按实际退出方式报告，也可以为空。`terminal/wait_for_exit` 则在进程退出后返回退出码或信号。

## 停止和释放

`terminal/kill` 停止命令并保留终端 ID，可继续读取最终输出和退出状态。超时控制可同时等待时钟及退出，若超时先到则停止进程、取最后输出，再释放终端。终端不再需要时 Agent 必须调用 `terminal/release`。释放会停止仍然运行的命令，并释放资源，ID 对其他终端方法失效。

## 安全

客户端应该要求工作目录在会话根范围，并结合完整命令、参数和环境变量进行本地授权。展示输出时应该中和终端控制序列，防止未经用户操作写入剪贴板、触发输入和查询响应或打开链接。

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
      "terminal": true
    }
  }
}
```

```json
{
  "jsonrpc": "2.0",
  "id": 5,
  "method": "terminal/create",
  "params": {
    "sessionId": "sess_abc123def456",
    "command": "npm",
    "args": ["test", "--coverage"],
    "env": [
      {
        "name": "NODE_ENV",
        "value": "test"
      }
    ],
    "cwd": "/home/user/project",
    "outputByteLimit": 1048576
  }
}
```

```json
{
  "jsonrpc": "2.0",
  "id": 5,
  "result": {
    "terminalId": "term_xyz789"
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
      "sessionUpdate": "tool_call",
      "toolCallId": "call_002",
      "title": "Running tests",
      "kind": "execute",
      "status": "in_progress",
      "content": [
        {
          "type": "terminal",
          "terminalId": "term_xyz789"
        }
      ]
    }
  }
}
```

```json
{
  "jsonrpc": "2.0",
  "id": 6,
  "method": "terminal/output",
  "params": {
    "sessionId": "sess_abc123def456",
    "terminalId": "term_xyz789"
  }
}
```

```json
{
  "jsonrpc": "2.0",
  "id": 6,
  "result": {
    "output": "Running tests...\n✓ All tests passed (42 total)\n",
    "truncated": false,
    "exitStatus": {
      "exitCode": 0,
      "signal": null
    }
  }
}
```

```json
{
  "jsonrpc": "2.0",
  "id": 7,
  "method": "terminal/wait_for_exit",
  "params": {
    "sessionId": "sess_abc123def456",
    "terminalId": "term_xyz789"
  }
}
```

```json
{
  "jsonrpc": "2.0",
  "id": 7,
  "result": {
    "exitCode": 0,
    "signal": null
  }
}
```

```json
{
  "jsonrpc": "2.0",
  "id": 8,
  "method": "terminal/kill",
  "params": {
    "sessionId": "sess_abc123def456",
    "terminalId": "term_xyz789"
  }
}
```

```json
{
  "jsonrpc": "2.0",
  "id": 9,
  "method": "terminal/release",
  "params": {
    "sessionId": "sess_abc123def456",
    "terminalId": "term_xyz789"
  }
}
```

## 校注
- `terminal/output` 的结果是快照。输出被截断后，不能假设「拿本次字符串去掉上一次长度」就能安全还原增量。
- 停止进程与释放对象是不同的生命周期事件。这里的终端能力也独立于[终端认证](authentication.md)。

---

[官方原页](https://agentclientprotocol.com/protocol/v1/terminals) · [固定版本原文](https://github.com/agentclientprotocol/agent-client-protocol/blob/927e31867b31b1e3c961c7edee7e3680b90be718/docs/protocol/v1/terminals.mdx) · [返回目录](../README.md)
