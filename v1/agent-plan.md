# Agent 计划

当模型拟定执行计划时，Agent 应向客户端报告。基础形式 `plan` 包含步骤数组，便于用户了解尚待处理、正在处理和已完成的工作。

## 计划操作

客户端公告 `plan: {}` 时，Agent 应优先使用 `plan_update`，也可用 `plan_removed`。未公告不得发送这两种更新，此时结构化清单走 `plan`。一份增强计划有会话内唯一的 `planId` 与 `type`。`items` 形式携带条目，`markdown` 形式携带可显示文字及可选的绝对 `path`，即使客户端无法打开该路径仍可显示正文。更新替换指定 ID 的整份计划，不影响其他计划；可更改类型。计划取消或放弃时应发送移除，已完成的计划可继续显示。客户端必须忽略未知计划的移除。

## 条目和动态更新

条目含说明、优先级和状态。常见优先级为 `high`、`medium`、`low`，状态为 `pending`、`in_progress`、`completed`。随着工作推进，Agent 应继续报告计划变化。无论基础 `plan` 还是 `items`，每次都必须发送完整条目及其当前状态，客户端必须替换旧列表。空列表清空计划，可隐藏。工作中发现新信息，可以调整步骤并更新计划。

## 原文示例

以下按原页出现顺序保留报文、命令或流程图，字段和值保持原样。片段需结合该页上下文阅读。

```json
{
  "jsonrpc": "2.0",
  "method": "session/update",
  "params": {
    "sessionId": "sess_abc123def456",
    "update": {
      "sessionUpdate": "plan",
      "entries": [
        {
          "content": "Analyze the existing codebase structure",
          "priority": "high",
          "status": "pending"
        },
        {
          "content": "Identify components that need refactoring",
          "priority": "high",
          "status": "pending"
        },
        {
          "content": "Create unit tests for critical functions",
          "priority": "medium",
          "status": "pending"
        }
      ]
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
      "sessionUpdate": "plan_update",
      "plan": {
        "type": "items",
        "planId": "plan-1",
        "entries": [
          {
            "content": "Analyze the existing codebase structure",
            "priority": "high",
            "status": "pending"
          }
        ]
      }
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
      "sessionUpdate": "plan_update",
      "plan": {
        "type": "markdown",
        "planId": "implementation-plan",
        "content": "## Steps\n- [ ] Refactor module\n- [ ] Add tests",
        "path": "/home/user/project/PLAN.md"
      }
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
      "sessionUpdate": "plan_removed",
      "planId": "plan-1"
    }
  }
}
```

## 校注
- `plan_update` 是按 ID 的整体替换，不能按数组增量追加。
- 计划是向用户表达进度与意图的结构，工具实际是否获准仍由权限流程决定。

---

[官方原页](https://agentclientprotocol.com/protocol/v1/agent-plan) · [固定版本原文](https://github.com/agentclientprotocol/agent-client-protocol/blob/927e31867b31b1e3c961c7edee7e3680b90be718/docs/protocol/v1/agent-plan.mdx) · [返回目录](../README.md)
