---
title: Super-Agent
slug: superagent-17o7vu
date: '2026-11-16T10:10:40+08:00'
lastmod: '2026-11-29T16:28:10+08:00'
toc: true
isCJKLanguage: true
---



# Super-Agent

### /Super-Agent

以 Coding Agent 为代表的单任务 Agent 已经证明，模型能够使用工具解决复杂问题，且越来越少需要人类持续监控和逐步干预。模型的多 Agent 协同能力也在提升，使跨会话的组织与调度变得可行，人的角色正逐步上移到更高层的**决策与验收**。

然而，现有的主流 Agent 设计还难以在多任务和团队协作的规模上支撑这一模式。Agent 的工作模式仍然以单一 Session 为基本单位，不同 Session 之间彼此独立。当用户并行推进多项工作时，必须手动切换并记住各个 Session 的上下文。在这种设计下，<u>单任务的上限取决于模型能力，多任务的上限取决于人的注意力。</u>

DeepSeek Harness 团队提出了一种 **Super-agent** 架构，一个能跨会话保持上下文、同时推进多项复杂任务且互不干扰的连续实体。具体而言，需具备以下4个特征：连续、高效、主动、持久。

![image](/images/image-20261116112449-6oig0wf.png)

![super-agent-architecture、](/images/349EBD50-1587-47E6-B84F-7682304D9851-20261116112206-1arsq17.png "Super-agent 的整体系统架构")

### 双层架构

由常驻的 **Router 层** 统一承接人类交互与全局协调，由上下文隔离的 **Worker 层** 并发执行具体任务

在 Router 和 Worker 的双层架构里，系统会**在底层上接管上下文管理和并发**，从而从用户侧淡化Session，让用户始终看到的是一个 Super-agent。

![image](/images/image-20261116112719-jmxkfh9.png)

<u>Router 层</u>是常驻的全局路由层，所有跨任务信息和决策都在这一层汇总；这一层并不执行具体的任务，**使用轻量级模型就能兼顾速度和效果。**

 Agent Teams 中的 Team Lead 要管具体任务细节，而 Super-Agent 架构中的 Router 只负责做分发。

<u>Worker 层</u>负责执行具体的任务，各个 Worker 彼此上下文隔离，挂载完整的执行工具，在独立上下文中专注完成单一任务。通常需要配置能力最强的模型。

Worker 内部可以再创建 Subagent，也可以本身就是一个 Agent Team。

![image](/images/image-20261116150946-xtu3qez.png)

### 事件驱动

在 Super-agent 中，群聊消息、邮件与日程提醒、代码审查评论、CI 运行结果等环境事件被称为 **Trigger**，相当于是触发器的角色。

围绕一条任务从发现到处理，会经过一条完整的生命周期流程。包括**事件过滤**、**事件路由**、**上下文组织**、**提前行动**。

![trigger_fastslow_path](/images/trigger_fast_slow_path-20261116151435-zrox7nm.gif "fast/slow path")

实际工作流中，同一个 GitHub Pull Request、同一个 IM 话题或同一封往来邮件串下的连续事件构成一条事件流，即 **Thread**

![image](/images/image-20261116151625-r0qmcgi.png "Thread")

![image](/images/image-20261116151924-j4jwgpt.png "Inline/Spill方式组织上下文")

### 面向人的交互

**全双工通信、异步 ReAct Loop** 消除消除后台耗时操作对前台对话的阻塞，使会话无需等待上一个命令或任务完成即可随时接受新指令。

### 存算分离

![image](/images/image-20261116152250-hvw23n2.png "存算分离")

### Watchdog

![image](/images/image-20261116152416-0onghzy.png)

‍

### Links

1. [Super-agent 设计探索：迈向更自主的 Agent 系统 - 知乎](https://zhuanlan.zhihu.com/p/2099987320443237060)

2. [通了个宵，终于把 Super-Agent 架构玩明白了。 - 开发调优 - LINUX DO](https://linux.do/t/topic/3109398/20)

‍
