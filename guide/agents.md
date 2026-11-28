# 兼容的 Agent

原文列出可与 ACP 客户端配合使用的 Agent。其中有原生实现，也有通过适配器或包装层接入的实现。项目和接入链接按原文顺序列在下方。

## 项目索引

- [acp-llm-adapter](https://github.com/euri10/acp-llm-adapter) (DeepSeek, GLM, Groq)
- [AgentPool](https://phil65.github.io/agentpool/advanced/acp-integration/)
- [Augment Code](https://docs.augmentcode.com/cli/acp)
- [AutoDev](https://github.com/phodal/auto-dev)
- [Blackbox AI](https://docs.blackbox.ai/features/blackbox-cli/introduction)
- [Bub](https://github.com/bubbuild/bub) （通过 [bub-acp-server](https://github.com/bubbuild/bub-contrib/tree/main/packages/bub-acp-server)）
- [Claude Agent](https://platform.claude.com/docs/en/agent-sdk/overview) （通过 [Zed's SDK adapter](https://github.com/zed-industries/claude-agent-acp)）
- [Claw Orchestrator](https://github.com/Enderfga/claw-orchestrator/blob/main/skills/references/acp.md)
- [Cline](https://cline.bot/)
- [Codex CLI](https://developers.openai.com/codex/cli) （通过 [ACP's adapter](https://github.com/agentclientprotocol/codex-acp)）
- [Code Assistant](https://github.com/stippi/code-assistant?tab=readme-ov-file#configuration)
- [Command Code](https://commandcode.ai/docs/acp)
- [Construct](https://github.com/construct-worlds/construct#acp-agent-client-protocol-server)
- [crow-cli](https://crow-ai.dev)
- [CUGA](https://github.com/cuga-project/cuga-agent/tree/main/docs/examples/acp_stdio) (`cuga-acp`)
- [Cursor](https://cursor.com/docs/cli/acp) ([Grok Build](https://grok.com/build))
- [Docker's cagent](https://github.com/docker/cagent)
- [fast-agent](https://fast-agent.ai/acp)
- [Factory Droid](https://factory.ai/)
- [fount](https://github.com/steve02081504/fount)
- [Gemini CLI](https://github.com/google-gemini/gemini-cli)
- [GitHub Copilot](https://github.com/features/copilot) (in [public preview](https://github.blog/changelog/2026-01-28-acp-support-in-copilot-cli-is-now-in-public-preview/))
- [Goose](https://block.github.io/goose/docs/guides/acp-clients)
- [Hermes Agent](https://hermes-agent.nousresearch.com/docs/user-guide/features/acp)
- [Imagera Code](https://imagera.ai/code) (`imagera-code acp`)
- [Inferpal](https://github.com/EstaxNet/Inferpal/blob/master/docs/acp.md) (`Inferpal.Host --acp`)
- [Junie by JetBrains](https://junie.jetbrains.com)
- [Kaagum](https://git.systemreboot.net/kaagum/about/)
- [Kimi CLI](https://github.com/MoonshotAI/kimi-cli)
- [Kiro CLI](https://kiro.dev/docs/cli/acp/)
- [localharness](https://github.com/compusophy/localharness#quickstart)
- [Mercury CLI](https://github.com/Whq02/MercuryCLI/blob/main/docs/AUTOMATION.md) (`mercury acp`)
- [Minion Code](https://github.com/femto/minion-code)
- [Mistral Vibe](https://github.com/mistralai/mistral-vibe)
- [Muse Spark Code](https://github.com/RandyNorthrup/muse-spark-code/blob/main/docs/acp.md) (unofficial agent for Meta's Muse Spark)
- [Octomind](https://github.com/muvon/octomind/blob/master/doc/integration/02-acp-protocol.md) (`octomind acp`)
- [OpenClaw](https://docs.openclaw.ai/cli/acp)
- [OpenCode](https://github.com/sst/opencode)
- [OpenHands](https://docs.openhands.dev/openhands/usage/run-openhands/acp)
- [Pi](https://github.com/badlogic/pi-mono/tree/main/packages/coding-agent) （通过 [pi-acp adapter](https://github.com/svkozak/pi-acp)）
- [Poolside](https://github.com/poolsideai/pool)
- [Qoder CLI](https://docs.qoder.com/cli/acp)
- [Qwen Code](https://github.com/QwenLM/qwen-code)
- [Raven](https://evermind-ai.github.io/Raven/agent-protocols/) (`raven acp`)
- [Raxol](https://github.com/DROOdotFOO/raxol/blob/master/docs/features/CODING_AGENT.md) (`raxol acp`)
- [siGit Code](https://github.com/getsigit/sigit)
- [Stakpak](https://github.com/stakpak/agent?tab=readme-ov-file#agent-client-protocol-acp)
- [stdio Bus](https://github.com/stdiobus/stdiobus)
- [VT Code](https://github.com/vinhnx/vtcode/blob/main/README.md#zed-ide-integration-agent-client-protocol)
- [WrongStack](https://github.com/WrongStack/WrongStack/blob/main/docs/acp-editor-integration.md) (`wstack acp`)
- [ZenCODE](https://github.com/gerardogrisolini/ZenCODE/blob/main/Docs/xcode.md) (`zen --acp`)
- [zycode](https://zycode.dev) (`pi-agent-cli-lc`)

## 校注
- 兼容列表是所固定提交的快照。它不代表每个 Agent 都实现了 v1 的所有可选能力，也不替代运行时握手。
- 使用适配器时，检查原生程序、适配器以及客户端三者各自支持的版本。

---

[官方原页](https://agentclientprotocol.com/get-started/agents) · [固定版本原文](https://github.com/agentclientprotocol/agent-client-protocol/blob/927e31867b31b1e3c961c7edee7e3680b90be718/docs/get-started/agents.mdx) · [返回目录](../README.md)
