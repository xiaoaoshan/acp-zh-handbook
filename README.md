# ACP 官方文档中文校注

一页原文对应一份 Markdown。先读官方入门，再按顺序读 v1 稳定协议。每篇保留原文链接、技术标识和单独的「校注」。

本文集依据[官方仓库提交 927e318](https://github.com/agentclientprotocol/agent-client-protocol/tree/927e31867b31b1e3c961c7edee7e3680b90be718)。通用规范正文以中文按主题译述，保留关键约束和原文报文。项目目录保留名称与链接，产品文案请看原页。Schema 部分提供完整字段结构索引，英文描述仍可在上游查阅。本文集未逐句翻译全部 MDX，也未收录 v2 预览、草案与设计提案。

## 入门

1. [导言](guide/introduction.md)
2. [架构](guide/architecture.md)
3. [ACP 与其他协议](guide/related-protocols.md)
4. [兼容的 Agent](guide/agents.md)
5. [客户端与相关项目](guide/clients.md)
6. [ACP 注册表](guide/registry.md)

## v1 稳定规范

1. [协议总览](v1/overview.md)
2. [初始化](v1/initialization.md)
3. [身份验证](v1/authentication.md)
4. [会话设置](v1/session-setup.md)
5. [会话列表](v1/session-list.md)
6. [删除会话](v1/session-delete.md)
7. [提示回合](v1/prompt-turn.md)
8. [内容](v1/content.md)
9. [工具调用](v1/tool-calls.md)
10. [Agent 计划](v1/agent-plan.md)
11. [向用户征询信息](v1/elicitation.md)
12. [文件系统](v1/file-system.md)
13. [终端](v1/terminals.md)
14. [会话配置选项](v1/session-config-options.md)
15. [会话模式](v1/session-modes.md)
16. [斜杠命令](v1/slash-commands.md)
17. [子 Agent](v1/subagents.md)
18. [传输](v1/transports.md)
19. [请求取消](v1/cancellation.md)
20. [错误](v1/error.md)
21. [扩展性](v1/extensibility.md)
22. [安全注意事项](v1/security.md)
23. [协议 Schema](v1/schema.md)

## 阅读约定

「必须」「不得」「应该」「可以」用于区分规范原文的要求强度。方法名、字段名和枚举保持英文。校注是额外解释，读到版本差异时以目标版本的原文为准。

[机器可读的稳定 Schema](https://github.com/agentclientprotocol/agent-client-protocol/blob/927e31867b31b1e3c961c7edee7e3680b90be718/schema/v1/schema.json) · [Apache 2.0 许可证](LICENSE.md)

## 两个 Emacs 项目的原文校注

- [Shell Maker 上游 README 校注](projects/shell-maker.md)
- [acp.el 上游 README 校注](projects/acp-el.md)

## 配套教材

[《从交互式 Shell 到 Agent 协议》](handbook/README.md) 从交互设计讲到 Shell Maker 和 acp.el 源码，含练习和答案。
