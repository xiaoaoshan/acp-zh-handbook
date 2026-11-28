# acp.el 上游 README 校注

上游把 acp.el 定义为 Emacs 的 ACP 实现，README 依次给出安装、初始化、事件订阅、清理和日志示例。以下按同一顺序解释，接口以固定版本源码为准。 [上游 README](https://github.com/xenodium/acp.el/blob/041470ecff003630e03f061584d41071c36f0124/README.org)

## 安装与初始化

把项目加入 Emacs 的加载路径，并确保已配置可说 ACP 的 Agent 命令。README 示例构造一个客户端，其中包含 Agent 可执行程序、命令行参数以及可选环境变量。然后向客户端传入初始化请求，并为成功和失败分别注册回调。成功响应可包含已协商版本、认证方式与 Agent 能力。

在原文的交互顺序里，先初始化，按需完成认证，再新建会话。拿到会话 ID 后才能发真正的用户提示。

## 订阅、清理与日志

应用可以分别订阅 Agent 请求和 Agent 通知。请求可能要求客户端最终发回响应，通知通常更新本地显示或状态。会话不再使用时，可关闭客户端连接并释放资源。日志适合检查出入方向和报文形状，排错时还可查看有关流量的缓冲区。

## 校注

1. **区分构造与发送。** README 的初始化和提示流程列出的是请求构造函数。仅调用构造函数会得到数据，必须再交给发送函数才能发生 I/O。 [发送入口](https://github.com/xenodium/acp.el/blob/041470ecff003630e03f061584d41071c36f0124/acp.el#L457)
2. **几个 README 片段反映早期 API。** 该源码快照的请求订阅、通知订阅、关闭函数采用具名参数。请求订阅用客户端及请求处理回调，通知订阅用客户端及通知处理回调。关闭调用使用客户端参数。不要直接把文档中位置参数形式的示例当成当前运行指令。 [订阅源码](https://github.com/xenodium/acp.el/blob/041470ecff003630e03f061584d41071c36f0124/acp.el#L349) · [关闭源码](https://github.com/xenodium/acp.el/blob/041470ecff003630e03f061584d41071c36f0124/acp.el#L422)
3. **取消是通知。** README 的 API 表把取消通知构造器的描述写成了 request。线上 v1 的会话取消是 notification，不带 ID，不等待它自己的响应。 [协议取消](../v1/prompt-turn.md#取消) · [构造器源码](https://github.com/xenodium/acp.el/blob/041470ecff003630e03f061584d41071c36f0124/acp.el#L974)
4. **为什么作者提到不用 Emacs 的 jsonrpc.el。** README 记录了作者当时遇到的 Content-Length 分帧问题。JSON-RPC 定义消息结构，ACP stdio 另规定消息用换行分隔。不同调用库即使都说 JSON-RPC，字节流分帧也可能不同。这个解释对应 README 所引用的历史实现。 [传输规范](../v1/transports.md)
5. **诊断与协议分开。** Agent stdout 要能按 ACP 分帧，stderr 是诊断。记录出入流量可定位半包、误写 stdout、未匹配 ID 等问题。实际日志中可能包含用户文本和本地路径。 [默认进程实现](https://github.com/xenodium/acp.el/blob/041470ecff003630e03f061584d41071c36f0124/acp.el#L126)
6. **库的发行版和协议版本不同。** README 的包安装方式和演示启动参数取自示例。能否对接某个 Agent，须看其启动方式和初始化所返回的能力。库提供收发、构造和订阅接口，客户端应用负责按业务实现具体交互。

[返回目录](../README.md)
