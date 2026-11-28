# 内容

内容块是提示、消息和部分工具结果的共同数据结构。文本和资源链接是 Agent 接收用户提示的基础能力；额外内容类型需要检查初始化响应。以下类型由 `type` 区分。

## 内容类型

| `type` | 载荷与语义 |
| --- | --- |
| `text` | `text` 是字符串，可包含 Markdown |
| `image` | `data` 为 Base64 图像字节，`mimeType` 标识格式，`uri` 可提供关联的原始 URI。提示需 `promptCapabilities.image` |
| `audio` | `data` 为 Base64 音频字节，`mimeType` 标识格式。提示需 `promptCapabilities.audio` |
| `resource` | `resource` 带资源 URI 及内容，文本用 `text`，二进制用 Base64 `blob`。提示需 `promptCapabilities.embeddedContext` |
| `resource_link` | 提供可引用资源的 `uri`、`name` 等描述，内容未随链接一起发送 |

资源链接和嵌入资源借鉴 MCP。客户端和 Agent 依据内容块各自的字段规定处理可选的受众、优先级等标注，以及 URI 与媒体类型。

## 原文示例

以下按原页出现顺序保留报文、命令或流程图，字段和值保持原样。片段需结合该页上下文阅读。

```json
{
  "type": "text",
  "text": "What's the weather like today?"
}
```

```json
{
  "type": "image",
  "mimeType": "image/png",
  "data": "iVBORw0KGgoAAAANSUhEUgAAAAEAAAAB..."
}
```

```json
{
  "type": "audio",
  "mimeType": "audio/wav",
  "data": "UklGRiQAAABXQVZFZm10IBAAAAABAAEAQB8AAAB..."
}
```

```json
{
  "type": "resource",
  "resource": {
    "uri": "file:///home/user/script.py",
    "mimeType": "text/x-python",
    "text": "def hello():\n    print('Hello, world!')"
  }
}
```

```json
{
  "type": "resource_link",
  "uri": "file:///home/user/document.pdf",
  "name": "document.pdf",
  "mimeType": "application/pdf",
  "size": 1024000
}
```

## 校注
- Base64 是字节表示，客户端仍要校验媒体类型和资源大小。
- `resource_link` 中有 URI 不意味着客户端必须访问它。外部请求和本地文件访问须遵循[安全注意事项](security.md)。

---

[官方原页](https://agentclientprotocol.com/protocol/v1/content) · [固定版本原文](https://github.com/agentclientprotocol/agent-client-protocol/blob/927e31867b31b1e3c961c7edee7e3680b90be718/docs/protocol/v1/content.mdx) · [返回目录](../README.md)
