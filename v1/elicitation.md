# 向用户征询信息

Agent 可在需要补充信息时调用客户端的 `elicitation/create`。客户端必须向用户明确是谁在请求，尊重其决定，允许提交前查看和修改。URL 模式必须先给出目标主机并征得同意。客户端应展示 Agent 提供的问题说明。

## 检查支持并创建请求

客户端在 `clientCapabilities.elicitation` 中分别以非空的 `form`、`url` 字段公告支持。Agent 不得请求未声明的模式，应该适当降级。请求可以作用于特定会话或限定的请求范围，Agent 必须把状态绑定到接收请求的连接和适用范围。

### 表单模式

传入 `message` 与 `requestedSchema`，通过受限的 JSON Schema 描述字段。支持的字段类型与默认值细节见 Schema。客户端应验证输入，Agent 应再次验证。支持默认值的客户端应预填相应值。表单不能收集授权资源访问的秘密；敏感交互必须走 URL 模式。客户端不支持时，应另用安全流程或让操作失败，不能退回表单索取凭据。

### URL 模式

URL 指向供用户在外部完成的交互，使用不透明 `elicitationId` 关联。原始请求的 `accept` 表示用户同意这次交互，Agent 不得把所取得的凭据或令牌通过 ACP 回传。Agent 可以在外部流程结束时发送 `elicitation/complete`，带原 ID，只发给有关连接。客户端必须忽略无法关联的完成通知。Agent 不得把凭据、个人资料或预认证访问材料写进 URL，开发场景之外应使用 HTTPS。Agent 应避免在表单请求中提供意图点击的 URL。客户端不得预取目标，也不得未经明确同意打开它，询问前必须显示完整 URL。打开时必须使用安全上下文，防止客户端或 Agent 的模型检查页面或用户输入。宜突出域名，提示可疑或歧义链接，包括 Punycode 域名。除 URL 模式的 `url` 字段外，其他征询字段中的链接不应渲染为可点击。Agent 必须验证发起征询与结束外部交互的已认证用户是同一人。

## 响应

客户端可回答 `accept`、`decline`、`cancel`。表单接受时应附 `content`，其他结果仍要得到处理。用户可以拒绝或关闭，Agent 不得推定操作一定成功。

## 原文示例

以下按原页出现顺序保留报文、命令或流程图，字段和值保持原样。片段需结合该页上下文阅读。

```json
{
  "clientCapabilities": {
    "elicitation": {
      "form": {},
      "url": {}
    }
  }
}
```

```json
{
  "jsonrpc": "2.0",
  "id": 43,
  "method": "elicitation/create",
  "params": {
    "sessionId": "sess_abc123",
    "mode": "form",
    "message": "How should I approach this refactoring?",
    "requestedSchema": {
      "type": "object",
      "properties": {
        "strategy": {
          "type": "string",
          "enum": ["conservative", "balanced", "aggressive"]
        }
      },
      "required": ["strategy"]
    }
  }
}
```

```json
{
  "jsonrpc": "2.0",
  "id": 44,
  "method": "elicitation/create",
  "params": {
    "requestId": 12,
    "mode": "url",
    "elicitationId": "github-oauth-001",
    "url": "https://agent.example.com/connect?elicitationId=github-oauth-001",
    "message": "Please authorize access to your repositories."
  }
}
```

## 校注
- 表单的「接受」与授权请求的 `selected` 分属不同方法。字段名字相近时，应先用原请求查响应类型。
- URL 模式中「同意打开」和「外部操作完成」是不同事件。

---

[官方原页](https://agentclientprotocol.com/protocol/v1/elicitation) · [固定版本原文](https://github.com/agentclientprotocol/agent-client-protocol/blob/927e31867b31b1e3c961c7edee7e3680b90be718/docs/protocol/v1/elicitation.mdx) · [返回目录](../README.md)
