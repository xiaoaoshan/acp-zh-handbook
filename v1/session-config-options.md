# 会话配置选项

配置选项是 Agent 向客户端公开可改变设置的通用方式。会话设置时 Agent 可以返回 `configOptions`。这份列表反映当前值和可选范围，也表达呈现优先级。

## 初始状态与选项类型

每个选项有 ID、名称、当前值及用于呈现的描述和类别等。`select` 提供可选值及面向用户的标签，可按组呈现。`boolean` 需要客户端在初始化公告 `session.configOptions.boolean: {}`。没有该能力，Agent 不得发送布尔类型选项。

类别表达模型、推理程度、速度、模式等界面语义，不能作为正确性要求。客户端必须妥善处理缺失或未知类别。模型辅助设置宜靠近模型选择器，`speed` 选择项宜从慢到快排列，其主要用途应是速度控制。即使模型或模式间存在速度差异，也用各自的类别。列表顺序表达 Agent 的优先级，处理相同类别或快捷入口时应参考该顺序。

## 默认值与降级

在客户端改变前，Agent 使用 `currentValue`。若客户端不展示或不认识一个选项，Agent 必须仍能按当前值工作。客户端应忽略未知 `type`。

## 改变配置

客户端调用 `session/set_config_option`，提供会话 ID、`configId` 和新值。选择型值必须来自公布的选项，布尔型发送布尔值。Agent 必须响应整份选项及当前值，因为改动一个选项可能改变其他项。Agent 自行调整时经 `config_option_update` 发送完整列表，客户端更新本地面板。

## 与会话模式的关系

配置选项取代旧的模式 API。过渡期间，提供模式类设置的 Agent 应同时发 `configOptions` 与 `modes` 并保持同步。支持配置项的客户端应采用 `configOptions`，旧客户端可使用 `modes`。

## 原文示例

以下按原页出现顺序保留报文、命令或流程图，字段和值保持原样。片段需结合该页上下文阅读。

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "result": {
    "sessionId": "sess_abc123def456",
    "configOptions": [
      {
        "id": "mode",
        "name": "Session Mode",
        "description": "Controls how the agent requests permission",
        "category": "mode",
        "type": "select",
        "currentValue": "ask",
        "options": [
          {
            "value": "ask",
            "name": "Ask",
            "description": "Request permission before making any changes"
          },
          {
            "value": "code",
            "name": "Code",
            "description": "Write and modify code with full tool access"
          }
        ]
      },
      {
        "id": "model",
        "name": "Model",
        "category": "model",
        "type": "select",
        "currentValue": "model-1",
        "options": [
          {
            "value": "model-1",
            "name": "Model 1",
            "description": "The fastest model"
          },
          {
            "value": "model-2",
            "name": "Model 2",
            "description": "The most powerful model"
          }
        ]
      },
      {
        "id": "context_size",
        "name": "Context Size",
        "category": "model_config",
        "type": "select",
        "currentValue": "200k",
        "options": [
          {
            "value": "200k",
            "name": "200K"
          },
          {
            "value": "1m",
            "name": "1M"
          }
        ]
      }
    ]
  }
}
```

```json
{
  "options": [
    {
      "group": "recommended",
      "name": "Recommended",
      "options": [
        {
          "value": "model-1",
          "name": "Model 1",
          "description": "Fast for everyday tasks"
        }
      ]
    }
  ]
}
```

```json
{
  "clientCapabilities": {
    "session": {
      "configOptions": {
        "boolean": {}
      }
    }
  }
}
```

```json
{
  "id": "brave_mode",
  "name": "Brave Mode",
  "description": "Skip confirmation prompts and act autonomously",
  "type": "boolean",
  "currentValue": true
}
```

```json
{
  "jsonrpc": "2.0",
  "id": 2,
  "method": "session/set_config_option",
  "params": {
    "sessionId": "sess_abc123def456",
    "configId": "mode",
    "value": "code"
  }
}
```

```json
{
  "jsonrpc": "2.0",
  "id": 3,
  "method": "session/set_config_option",
  "params": {
    "sessionId": "sess_abc123def456",
    "configId": "brave_mode",
    "type": "boolean",
    "value": true
  }
}
```

```json
{
  "jsonrpc": "2.0",
  "id": 2,
  "result": {
    "configOptions": [
      {
        "id": "mode",
        "name": "Session Mode",
        "description": "Controls how the agent requests permission",
        "category": "mode",
        "type": "select",
        "currentValue": "code",
        "options": [
          {
            "value": "ask",
            "name": "Ask",
            "description": "Request permission before making any changes"
          },
          {
            "value": "code",
            "name": "Code",
            "description": "Write and modify code with full tool access"
          }
        ]
      },
      {
        "id": "model",
        "name": "Model",
        "category": "model",
        "type": "select",
        "currentValue": "model-1",
        "options": [
          {
            "value": "model-1",
            "name": "Model 1",
            "description": "The fastest model"
          },
          {
            "value": "model-2",
            "name": "Model 2",
            "description": "The most powerful model"
          }
        ]
      },
      {
        "id": "context_size",
        "name": "Context Size",
        "category": "model_config",
        "type": "select",
        "currentValue": "200k",
        "options": [
          {
            "value": "200k",
            "name": "200K"
          },
          {
            "value": "1m",
            "name": "1M"
          }
        ]
      }
    ]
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
      "sessionUpdate": "config_option_update",
      "configOptions": [
        {
          "id": "mode",
          "name": "Session Mode",
          "description": "Controls how the agent requests permission",
          "category": "mode",
          "type": "select",
          "currentValue": "code",
          "options": [
            {
              "value": "ask",
              "name": "Ask",
              "description": "Request permission before making any changes"
            },
            {
              "value": "code",
              "name": "Code",
              "description": "Write and modify code with full tool access"
            }
          ]
        },
        {
          "id": "model",
          "name": "Model",
          "category": "model",
          "type": "select",
          "currentValue": "model-2",
          "options": [
            {
              "value": "model-1",
              "name": "Model 1",
              "description": "The fastest model"
            },
            {
              "value": "model-2",
              "name": "Model 2",
              "description": "The most powerful model"
            }
          ]
        },
        {
          "id": "context_size",
          "name": "Context Size",
          "category": "model_config",
          "type": "select",
          "currentValue": "200k",
          "options": [
            {
              "value": "200k",
              "name": "200K"
            },
            {
              "value": "1m",
              "name": "1M"
            }
          ]
        }
      ]
    }
  }
}
```

## 校注
- 客户端不能依据自己的旧选项列表确定新配置已经生效。设置成功后的完整响应是界面同步依据。
- `configId` 用于发报文，`name` 用于显示。重排选项或本地化名称无需改变 ID。

---

[官方原页](https://agentclientprotocol.com/protocol/v1/session-config-options) · [固定版本原文](https://github.com/agentclientprotocol/agent-client-protocol/blob/927e31867b31b1e3c961c7edee7e3680b90be718/docs/protocol/v1/session-config-options.mdx) · [返回目录](../README.md)
