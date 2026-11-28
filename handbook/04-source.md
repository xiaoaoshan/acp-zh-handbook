# 第 4 章　源码阅读课

现在再打开源码。先找一条事件从入口走到出口的路径，遇到不懂的宏，可以先在旁边记下「这里保护了哪个状态」。本章的链接固定到目录页列出的版本。

## 1. 读 Emacs Lisp 只需要先认识四件事

| 术语 | 在本章怎么理解 |
| --- | --- |
| 缓冲区（buffer） | Emacs 中的一份可编辑文档和它的上下文。交互记录会写入缓冲区。 |
| 缓冲区局部变量 | 每个缓冲区可以有自己的值，适合存当前 shell 的忙闲状态。 |
| 进程过滤器（process filter） | 子进程产生输出时收到文本块的回调。调用边界由 I/O 决定。 |
| 进程哨兵（sentinel） | 子进程状态变化时触发的回调，适合处理退出与清理。 |

看到 `cl-defun` 可以先读成函数定义。名字里的 `--` 通常标记内部函数。`:input` 这类是具名参数。`alist` 是键值对列表，可以理解成这里的字典表示。`with-current-buffer` 暂时切换「以下代码使用哪一个缓冲区」的上下文。

## 2. Shell Maker：追踪从提交到结束

先把应用提供的问候执行器想成只做两件事：写「你好」，然后报告成功。打开下面四个位置，沿表格从上往下读。

| 源码入口 | 读代码时找什么 |
| --- | --- |
| [`shell-maker--initialize`](https://github.com/xenodium/shell-maker/blob/6745635b4f5e62c3fe07a0f09b8dd4d92b79839d/shell-maker.el#L285) | 找配置、提示符、Comint 的输入出口，辨认框架怎样接上 Emacs。 |
| [`shell-maker-submit`](https://github.com/xenodium/shell-maker/blob/6745635b4f5e62c3fe07a0f09b8dd4d92b79839d/shell-maker.el#L394) | 找 `comint-send-input`、冻结已提交输入及提交前的判断。 |
| [`shell-maker--clear-input-for-execution`](https://github.com/xenodium/shell-maker/blob/6745635b4f5e62c3fe07a0f09b8dd4d92b79839d/shell-maker.el#L772) | 跟踪忙闲标志、内置命令、校验和空输入的分支。 |
| [`shell-maker--eval-input-on-buffer-v2`](https://github.com/xenodium/shell-maker/blob/6745635b4f5e62c3fe07a0f09b8dd4d92b79839d/shell-maker.el#L2311) | 找应用执行器收到的输入、历史和两个回调，辨认哪些值被闭包记住。 |
| [`shell-maker-finish-output`](https://github.com/xenodium/shell-maker/blob/6745635b4f5e62c3fe07a0f09b8dd4d92b79839d/shell-maker.el#L1432) | 看完成时如何恢复提示符和忙闲状态。 |
| [`shell-maker-interrupt`](https://github.com/xenodium/shell-maker/blob/6745635b4f5e62c3fe07a0f09b8dd4d92b79839d/shell-maker.el#L745) | 看请求编号何时变化，活动子进程如何停止。 |

### 第一次读，跟踪输出写到哪里

配置里保存着 `execute-command`。框架调用它时传入本轮输入与一个上下文字典，其中的 `:write-output` 和 `:finish-output` 是为当前请求建的函数。写出回调闭包知道哪一个缓冲区、哪一个请求编号与它对应。普通写出会先检查请求是否仍活跃再更新界面。完成回调也针对活跃请求做界面收尾。读到这里停一下，试着回答：**回调已经拿到请求编号，为什么仍然要去看当前编号？**

因为取消会让当前编号前进，旧回调只拿着原编号。注意「不再写界面」和「所有外部观察者只通知一次」是两个条件。该快照里，完成回调外部通知的路径和界面活跃检查分开，且没有统一的一次性终态闸门。移植时，适合把「只完成一次、完成后丢弃迟到写出」写成可验证的规则。[执行器回调源码](https://github.com/xenodium/shell-maker/blob/6745635b4f5e62c3fe07a0f09b8dd4d92b79839d/shell-maker.el#L2311)

### 第二次读，观察隐藏的边界

打开 `shell-maker--extract-history`。先找如何定位**带属性的提示符**，再找一次交互内 `end-of-prompt` 标记的位置。它按边界切输入和输出，并用失败、中断标记决定是否保留记录。`shell-maker--read-input-ring-history` 则属于另一条路径，服务于命令回忆。拿一条回复故意包含提示符字样，就能看见为什么要区分这两种历史。[交互历史提取](https://github.com/xenodium/shell-maker/blob/6745635b4f5e62c3fe07a0f09b8dd4d92b79839d/shell-maker.el#L1772) · [输入历史](https://github.com/xenodium/shell-maker/blob/6745635b4f5e62c3fe07a0f09b8dd4d92b79839d/shell-maker.el#L484)

提交前还有一个适合初学者做的源码检查。校验分支通过调用校验器判断是否失败，进入分支后又调用它取错误文本。如果校验器顺手记了次数，拒绝一次可能记两次。可以在纸上改写成「先求值一次、根据同一结果判断和显示」，再决定怎样测试。这个问题与 Emacs 的界面机制无关。[校验分支](https://github.com/xenodium/shell-maker/blob/6745635b4f5e62c3fe07a0f09b8dd4d92b79839d/shell-maker.el#L772)

## 3. acp.el：追踪问答如何跨进程

acp.el 中的 client 是一份可变关联列表，会保存进程、请求编号、待处理请求、订阅者和可替换的发送函数。默认实现负责本地进程通信。应用可以订阅 Agent 的通知和请求，再决定如何呈现用户交互或回复它。[客户端创建](https://github.com/xenodium/acp.el/blob/041470ecff003630e03f061584d41071c36f0124/acp.el#L75)

### 发出请求

1. `acp-make-session-prompt-request` 构造方法名及参数。构造对象本身不会发消息。
2. `acp-send-request` 交给客户端的发送函数。默认的 `acp--request-sender` 必要时启动进程，生成新的请求 ID。
3. 先把 ID 和后续回调放进 `:pending-requests`，再序列化、补换行、发给子进程。先登记使尽快返回的响应也能找到接收者。
4. 收到匹配结果后移除记录，再调用成功或失败回调。若子进程退出，未完成请求需要失败收尾，否则调用方可能一直等待。

[请求构造](https://github.com/xenodium/acp.el/blob/041470ecff003630e03f061584d41071c36f0124/acp.el#L707) · [默认发送器](https://github.com/xenodium/acp.el/blob/041470ecff003630e03f061584d41071c36f0124/acp.el#L494) · [退出时收尾](https://github.com/xenodium/acp.el/blob/041470ecff003630e03f061584d41071c36f0124/acp.el#L318)

### 收到半条消息

Agent 分两次送来下面的内容，第二份末尾有换行：

```text
第一次：{"jsonrpc":"2.0","id":3,
第二次："result":{"stopReason":"end_turn"}}\n
```

第一次收到时，过滤器只把内容留在 `pending-input`。第二次拼上去、找到换行，才能解析完整 JSON。完整消息进入队列，剩余尾巴继续留在 `pending-input`。stderr 有自己的尾巴和处理路径，进程结束时最后一段非完整 stderr 行仍可用于诊断。看见换行先想到**传输边界**，看见 `stopReason` 再想到**业务边界**。[进程过滤器与队列](https://github.com/xenodium/acp.el/blob/041470ecff003630e03f061584d41071c36f0124/acp.el#L126)

### 同一条连接里的四个出口

在 `acp--route-incoming-message` 找这四条路径：

| 收到 | 默认分派 |
| --- | --- |
| 能匹配待处理 ID，带 `result` | 移除待处理项并调用成功回调 |
| 能匹配待处理 ID，带 `error` | 移除待处理项并调用失败回调 |
| 带 `method` 和 ID | Agent 发来请求，交给请求订阅者处理 |
| 通知路径 | 交给通知订阅者处理 |

判断成功响应时要看 `result` **这个键是否存在**。底层解析会将 JSON 的 `null` 和 `false` 映射为 Lisp 的 `nil`，仅用值的真假会漏掉合法结果。此处讲的是 acp.el 默认路由的实现。协议层应按 Schema 校验；不能倒过来根据库里能走哪条分支推导合法报文。队列用定时器和时间预算分批处理，保护清理逻辑让某个回调异常时队列仍能继续。这部分有明显的 Emacs 事件循环背景。[路由实现](https://github.com/xenodium/acp.el/blob/041470ecff003630e03f061584d41071c36f0124/acp.el#L996) · [队列回归测试](https://github.com/xenodium/acp.el/blob/041470ecff003630e03f061584d41071c36f0124/tests/acp-test.el#L391)

## 4. 放到一张图里

```mermaid
sequenceDiagram
    participant U as 用户
    participant S as 交互框架
    participant A as 客户端应用
    participant C as ACP 连接库
    participant G as Agent
    U->>S: 提交 README 请求
    S->>A: 调用应用提供的执行器
    A->>C: 发送 session/prompt
    C->>G: JSON-RPC 请求
    G-->>C: session/update 通知
    C-->>A: 通知订阅回调
    A-->>S: 写入这次交互的输出
    G-->>C: 原请求的响应
    C-->>A: 请求完成回调
    A-->>S: 收尾
```

这是概念路径，真实应用还会维护权限、工具和会话状态。应用可以把工具调用更新变成界面卡片，也可以给纯文本界面显示一行摘要。两种视图可以共享同一层协议实现。

## 5. 给无状态 TypeScript 设计画边界

「无状态」在这里可以指核心计算不持有跨调用的可变隐式状态。先前的记录和当前事件显式传入，算出的结果显式返回。一个纯函数可以判断「这条输出是否属于当前交互」，实际写入界面由外层做。

| 谁持有 | 持有什么 | 为什么 |
| --- | --- | --- |
| 交互应用 | 窗口选择、历史、会话映射 | 这些要跨多轮存在，并由应用决定如何存储 |
| 单次执行 | 本轮输出、取消信号、终态 | 这些只在这次调用有效 |
| ACP 连接实例 | 未读完的输入、待处理请求及订阅、进程或连接 | 前半条消息和请求应答都跨 I/O 回调 |
| Agent | 模型上下文与持久化会话 | 它决定怎样恢复上下文 |
| 纯处理函数 | 显式入参和计算产生的下一状态 | 相同输入可以在测试中重复演算 |

先用内存里的假执行器和假字节流测试这些边界，再接真实进程。四个适合先测试的观察点是：取消后迟到输出、校验器调用次数、交互内容中出现类似提示符的文本、连接退出时未完成请求能否结束。

[下一章　练习与答案](05-exercises.md)
