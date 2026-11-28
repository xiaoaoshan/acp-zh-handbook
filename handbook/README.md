# 从交互式 Shell 到 Agent 协议

一本写给初学者的中文教材。跟着「给项目 README 增加启动说明」这个例子，理解 Shell Maker 怎样组织交互，ACP 怎样让编辑器和 Agent 协作，以及 acp.el 怎样在 Emacs 中实现通信。

| 阅读顺序 | 读完能回答的问题 |
| --- | --- |
| [第 1 章　从按下回车说起](01-interaction.md) | 终端、交互框架、协议库和 Agent 客户端有什么区别？ |
| [第 2 章　ACP v1 核心协议](02-acp-core.md) | 一次对话在线上怎样开始、更新、结束？ |
| [第 3 章　ACP v1 中文功能参考](03-acp-reference.md) | 权限、文件、终端、恢复、子 Agent 怎样约定？ |
| [第 4 章　源码阅读课](04-source.md) | 怎样沿关键入口读懂 Shell Maker 和 acp.el？ |
| [附录　练习与答案](05-exercises.md) | 能否自己追踪一轮交互并判断状态该放哪里？ |

第一次读可以顺着第 1、2 章读，跳过第 3 章的高级功能。第二次读从第 4 章进源码，遇到方法或字段再回查协议。无需提前会 Emacs Lisp。

本书以 **ACP v1 稳定版**为基线。协议两章是按教学顺序组织的中文译解，覆盖 v1 的规范主题和关键要求，保留英文方法名及字段名。完整的字段类型、必填项及版本变化请查官方 Schema。v2 为预览版，本书的报文按 v1 阅读。规范定义和具体库的实现覆盖范围需要分别核对。[官方导言](https://agentclientprotocol.com/get-started/introduction) · [官方 v1 Schema](https://agentclientprotocol.com/protocol/v1/schema) · [v2 预览](https://agentclientprotocol.com/protocol/v2/overview)

## 对照版本

| 项目 | 本书使用的快照 |
| --- | --- |
| Shell Maker 0.98.5 | [6745635](https://github.com/xenodium/shell-maker/tree/6745635b4f5e62c3fe07a0f09b8dd4d92b79839d) |
| acp.el 0.20.3 | [041470e](https://github.com/xenodium/acp.el/tree/041470ecff003630e03f061584d41071c36f0124) |
| ACP v1 | [927e318 的规范文档](https://github.com/agentclientprotocol/agent-client-protocol/tree/927e31867b31b1e3c961c7edee7e3680b90be718/docs/protocol/v1) · [同一提交的机器可读 Schema](https://github.com/agentclientprotocol/agent-client-protocol/tree/927e31867b31b1e3c961c7edee7e3680b90be718/schema/v1) |
