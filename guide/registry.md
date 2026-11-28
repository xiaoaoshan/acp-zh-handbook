# ACP 注册表

注册表帮助开发者将兼容 Agent 分发给支持 ACP 的客户端，也帮助用户发现和安装它们。它是精选目录，收录符合条件且支持身份验证的 Agent。各条目的名称及主页见下方快照。

## 使用注册表

客户端可编程读取注册表 JSON。该文件含 Agent 元数据和自动安装所需的分发信息。原文给出的请求示例见下方。

## 提交 Agent

1. 派生[注册表仓库](https://github.com/agentclientprotocol/registry)。
2. 用 Agent ID 建目录，小写，允许短横线。
3. 按[注册表 Schema](https://github.com/agentclientprotocol/registry/blob/main/agent.schema.json)填写 `agent.json`。
4. 可选提供 `icon.svg`，建议 16×16。
5. 提交拉取请求。详细要求请见[贡献指南](https://github.com/agentclientprotocol/registry/blob/main/CONTRIBUTING.md)。

## 项目索引

- [Agoragentic](https://agoragentic.com)
- [Amp](https://github.com/tao12345666333/amp-acp)
- [Auggie CLI](https://www.augmentcode.com/)
- [Autohand Code](https://github.com/autohandai/code-cli/blob/main/docs/guides/ACP.md)
- [Bob](https://bob.ibm.com)
- [Claude Agent](https://github.com/agentclientprotocol/claude-agent-acp)
- [Cline](https://cline.bot/cli)
- [Codebuddy Code](https://www.codebuddy.cn/cli/)
- [Codex](https://github.com/agentclientprotocol/codex-acp)
- [Cortex Code](https://docs.snowflake.com/en/user-guide/cortex-code/cortex-code)
- [Corust Agent](https://corust.ai/)
- [crow-cli](https://crow-ai.dev)
- [Cursor](https://cursor.com/docs/cli/acp)
- [DeepAgents](https://docs.langchain.com/oss/javascript/deepagents/overview)
- [Devin](https://docs.devin.ai/cli)
- [DimCode](https://dimagent.cn/)
- [Dirac](https://dirac.run)
- [Factory Droid](https://factory.ai/product/cli)
- [fast-agent](https://fast-agent.ai)
- [Gemini CLI](https://geminicli.com)
- [GitHub Copilot](https://github.com/features/copilot/cli/)
- [GLM Agent](https://github.com/stefandevo/glm-acp-agent)
- [Google Antigravity](https://antigravity.google/docs/ide/extensions)
- [goose](https://block.github.io/goose/)
- [Grok Build](https://x.ai/cli)
- [Harn](https://harnlang.com)
- [Junie](https://junie.jetbrains.com)
- [Kilo](https://kilo.ai/)
- [Kimchi](https://kimchi.dev)
- [Kimi CLI (Legacy)](https://moonshotai.github.io/kimi-cli/)
- [Kimi Code](https://moonshotai.github.io/kimi-code/)
- [Kiro CLI](https://kiro.dev/docs/cli/acp/)
- [MiniMax Code](https://agent.minimax.io)
- [Minion Code](https://github.com/femto/minion-code)
- [Mistral Vibe](https://mistral.ai/products/vibe)
- [Muse Code](https://dev.meta.ai/docs/muse-code)
- [Nova](https://www.compassap.ai/portfolio/nova.html)
- [OpenCode](https://opencode.ai)
- [OpenCode (legacy ID)](https://opencode.ai)
- [pi ACP](https://github.com/svkozak/pi-acp)
- [Poolside](https://poolside.ai)
- [Qoder CLI](https://qoder.com)
- [Qwen Code](https://qwenlm.github.io/qwen-code-docs/en/users/overview)
- [siGit Code](https://github.com/getsigit/sigit)
- [Stakpak](https://stakpak.dev)
- [VT Code](https://github.com/vinhnx/VTCode/blob/main/docs/guides/zed-acp.md)

## 原文示例

以下按原页出现顺序保留报文、命令或流程图，字段和值保持原样。片段需结合该页上下文阅读。

```bash
curl https://cdn.agentclientprotocol.com/registry/v1/latest/registry.json
```

## 校注
- 注册表是分发与发现渠道；加入注册表不改变握手、认证及能力的协议规则。
- 固定版本收录的项目可能与实时注册表不同。安装与启动参数请看实际分发元数据。

---

[官方原页](https://agentclientprotocol.com/get-started/registry) · [固定版本原文](https://github.com/agentclientprotocol/agent-client-protocol/blob/927e31867b31b1e3c961c7edee7e3680b90be718/docs/get-started/registry.mdx) · [返回目录](../README.md)
