<div align="center">
  <img src="./assets/cover.jpg" width="880" alt="码的挂B · Model-Cheater 封面：让智能眼镜成为 Agent 入口（概念示意）" />
</div>

<h1 align="center">码的挂B · Model-Cheater</h1>

<p align="center"><b>开源系列总入口 · 让碳基生命也能跑 RSI</b></p>

<p align="center">
  在 AI 时代，知识记忆不该再消耗人的精力。<br />
  这个系列把它们搬出去，交给「改进」本身。
</p>

<p align="center">
  <a href="#核心理念">理念</a> ·
  <a href="#体系分层">体系</a> ·
  <a href="#开源项目清单">项目清单</a> ·
  <a href="#学习清单">学习清单</a> ·
  <a href="#路线图">路线图</a> ·
  <a href="#参与">参与</a>
</p>

---

## 这是什么

**码的挂B** 是一个开源系列的**总入口**，不是一个单点工具。

它承载一整套体系：把记忆、知识、经验、流程从人脑里搬进可复利、可验证、可迁移的外部系统，让一个人的成长曲线从线性累积变成 **RSI（Recursive Self-Improvement，递归自我改进）**：每一轮做事都让下一轮更快，而不是重新来过。

名字是个玩笑——给「码」这件事装个**外挂**（Model-Cheater）。外挂不是作弊，是把重复劳动交给机器，把认知和判断留给自己。

体系的核心理念基于 [DeepSeek Harness（DSH）](https://github.com/deepseek-ai/deepseek-harness) 的**万物皆插件（Everything is a Plugin）**：外挂本身也是插件，见[架构基石](#架构基石万物皆插件)。

## 核心理念

| 原则 | 含义 |
| --- | --- |
| **万物皆插件** | 继承 DSH 的架构理念：核心保持最小、稳定，能力以插件形式接入、替换与组合。沉淀下来的经验也是插件——可装载、可替换、可迁移。 |
| **记忆外包，认知和判断不外包** | 记住什么交给系统，怎么理解、做什么决定留给自己。机器负责不忘，人负责想深。 |
| **复利而非积累** | 一条经验沉淀一次，处处复用（Memory / Skill / Preset / 工具），而不是每个项目从零学起。 |
| **带宽还给认知** | 记忆外包省下的精力，不是用来多做事，而是投进理解、建模与复盘——认知随轮次增长，而不是原地空转。 |
| **结论有界，证据分层** | 区分「已验证 / 已失败 / 未验证」。前一关通过不算后一关通过，叙事不能替代证据。 |
| **开源整套体系** | 不是零散脚本合集，而是可以拼起来跑通的方法论 + 实现。 |

### 架构基石：万物皆插件

这一理念来自 [DeepSeek Harness](https://github.com/deepseek-ai/deepseek-harness)（DSH，仓库标语即 *Everything is a Plugin*）。DSH 基于 [Cordis](https://github.com/cordiverse/cordis) 构建，模型、工具、记忆、技能、子代理乃至界面都以插件形式装配。

本系列把同样的思路用在「人的改进回路」上：

- **内核不变，外围可换。** 不变的只有回路本身（做事 → 沉淀 → 复用 → 改进）；模型、工具、记忆后端、入口设备都是可替换的插件。
- **沉淀即插件。** 一条经验沉淀为 Memory、Skill、Preset 或工具后，就能被下一轮直接装载，而不是靠人重新记住。
- **改进落在组件上。** 升级一个插件就升级一类能力，不必推倒重来；换模型、换入口（眼镜、手机、Web），回路照常运转。
- **不做什么比什么都做更重要。** 插件化让核心可以保持克制：能力往外长，核心不膨胀。

### 为什么是 RSI

人类做不到 RSI，不是因为不会改进，而是因为**改进的载体太贵**：经验写在脑里会遗忘，写在文档里会过时，教会别人要重复一遍。

当记忆、知识与流程可以被外部承载、被检索、被复用、被自动执行时，改进的回路才闭合：

```
   ① 做事    Agent 执行，人只做判断和积累认知
        │
   ② 沉淀    记忆 / 知识 / 规则 / 流程落盘
        │
   ③ 复用    Skill · Preset · 工具链，一次沉淀处处生效
        │
   ④ 改进    流程与判断标准升级，认知增长
        │
        └───────► 回到 ①：回路闭合，下一轮更快
```

这条回路上，每样东西都有明确的去处：

| 去处 | 内容 | 原因 |
| --- | --- | --- |
| 交给硅基 | 记忆、知识、流程——存起来就能用的 | 硅基存得准、找得快、执行稳；脑子不该当硬盘用 |
| 留给自己 | 认知与判断——理解为什么、决定做什么 | 内化无法代劳；判断交出去，回路就没有主人 |

所以记忆外包省下的不只是时间，更是**认知带宽**：原本用来记住琐事的那部分精力被释放出来，投进理解、建模与判断——这才是真正让人变强的部分。机器的复利在仓库里，人的复利在脑子里，两个回路互相喂。

人从**执行者**变成**回路的设计者**。这是本系列所有项目共享的同一个目标。

## 体系分层

```
┌───────────────────────────────────────────────┐
│  入口层   码的挂B（本仓库）                   │
│           理念 · 项目索引 · 方法论 · 路线图   │
├───────────────────────────────────────────────┤
│  编排层   Agent 工作流与角色分工              │
│           规范研发 · 状态机 · 可追溯决策      │
├───────────────────────────────────────────────┤
│  记忆层   知识图谱 · 检索 · 上下文策略        │
│           让「记得住」和「找得到」不占脑子    │
├───────────────────────────────────────────────┤
│  执行层   模型路由 · 工具 · 沙箱 · 验收       │
└───────────────────────────────────────────────┘
```

## 开源项目清单

这张表是系列的**总索引**：既收录本系列自己的实现，也收录在用、在研或参考的上游项目。收录不代表已接入或取得使用授权，许可限制以各项目声明为准。新增一行即可纳入管理。

| 项目 | 维护方 | 角色 | 简介 | 方向 | 语言 | 链接 |
| --- | --- | --- | --- | --- | --- | --- |
| **码的挂B** `Model-Cheater` | 本人 | 自研 | 系列总入口：理念、项目索引与方法论 | 体系 / 索引 | Markdown | [本仓库](https://github.com/Fnckerpoi/Model-Cheater) |
| **Cheater-IO** | 本人（fork 自 [Turbo1123/Turbo-IO](https://github.com/Turbo1123/Turbo-IO)） | fork / 在研 | 雷鸟 iO / RayNeo iO 非官方 SDK 与 iOS 客户端：语音 AI、录音、自定义通知、Codex 与 Web 显示预览 | 智能眼镜 / 执行 | Objective-C | [仓库](https://github.com/Fnckerpoi/Cheater-IO) |
| **Cheater-Park** | 本人 | 自研 | 雷鸟 Park **官方** SDK（rapp）起步工程：眼镜应用打包为 `.rpk` 跑在官方 RayNeo AI App 上，免 APK 重打包与定制固件，与 Cheater-IO 走双 SDK 并行 | 智能眼镜 / 执行 | TypeScript | [仓库](https://github.com/Fnckerpoi/Cheater-Park) |
| **openvela BES 芯片支持** `vendor_bes` | 他人（open-vela / 恒玄科技；方案由润欣科技提供） | 参考 | 为 BES2600 等芯片及开发板提供 openvela 适配与硬件驱动，支持可穿戴与 AIoT 设备开发；上游提示包含专有代码，使用前须核对许可 | 嵌入式 / 执行 | C / Linker Script | [仓库](https://github.com/open-vela/vendor_bes) · [中文说明](https://github.com/open-vela/vendor_bes/blob/dev/README_zh-cn.md) |
| **Cortrix** | 本人（fork 自 [cortrix/cortrix](https://github.com/cortrix/cortrix)） | fork / 在研 | 面向 Agent 的语义存储与检索；计划基于 Obsidian 数据源构建支持远程 MCP 的知识库 SaaS，部署与多租户隔离尚待验证 | 记忆 / 知识检索 | C++ | [仓库](https://github.com/Fnckerpoi/cortrix) |
| **DeepSeek Harness** `dsh` | 他人（DeepSeek AI） | 在用 | 开源 Agent Harness，「万物皆插件」架构，本系列核心理念的来源；开发者预览阶段，会有不兼容变更 | 编排 / 执行 | TypeScript | [仓库](https://github.com/deepseek-ai/deepseek-harness) |
| **Awesome DSH Workbench** | 他人（DataElement） | 参考 | DSH Desktop 社区工作台目录与市场索引，提供工作台发现、投稿指南和目录发布流程 | 入口 / 工作台市场 | JavaScript / YAML | [仓库](https://github.com/dataelement/awesome-dsh-workbench) |
| **Agents Anywhere** | 本人（fork 自 [anywhere-labs/Agents-Anywhere](https://github.com/anywhere-labs/Agents-Anywhere)） | fork / 在研 | 跨设备的开源 Agent 工作台：在桌面、手机和 Web 管理工作设备上运行的 Codex、Claude Code 与 DSH 会话；许可声明待补，计划采用 Apache License 2.0（上游为 MIT） | 入口 / 跨设备 | TypeScript | [仓库](https://github.com/Fnckerpoi/Agents-Anywhere/tree/main) |
| **dsh-superagent-prototype** | 本人（fork 自 [deepseek-ai/dsh-superagent-prototype](https://github.com/deepseek-ai/dsh-superagent-prototype)） | fork / 在研 | 基于 DSH 的全功能 Superagent 原型：门禁规则、多项目 Session 路由与 5s 转后台异步交付，用于眼镜端免切换调度多项目 | 编排 / 路由 | TypeScript | [仓库](https://github.com/Fnckerpoi/dsh-superagent-prototype) |
| _待添加_ | _本人 / 他人_ | _自研 / fork / 在用 / 参考_ | _一句话说明它解决什么问题_ | _方向_ | _语言_ | _链接_ |

### 如何新增一行

1. 「维护方」写明**本人 / 他人 / fork 自谁**——自己的项目和在用的他人项目都要标清楚，不冒认来源。
2. 「角色」按实际状态选择：**自研**（本系列产出）、**fork / 在研**（在他人基础上改造）、**在用**（直接使用，注明上游）、**参考**（仅收录，尚未确认使用或接入）。
3. 把仓库按 **入口 → 编排 → 记忆 → 执行** 归到某一层，写进「方向」列。
4. 一句话说明写**它解决什么问题**，不写技术栈清单。
5. 提交 PR，或在 Issue 里给一行表格内容。

## 学习清单

这个系列的理念不是凭空来的。下面这些内容塑造过我的思维方式，按接触顺序记录，并写清楚**它改变了我什么**——推荐要给出理由，而不是罗列链接。

| 来源 | 链接 | 它改变了我什么 |
| --- | --- | --- |
| **于建国**的学习观系列（B 站） | [space.bilibili.com/344849038](https://space.bilibili.com/344849038/upload/video) | 大学二年级接触到的视频。从那时起开始在于老师的影响下，有意识地改造自己大脑的构造——把「如何学习」本身当成一件可以研究、可以改进的事。回头看，这正是本系列「认知带宽」理念的起点：先意识到认知过程可以被审视，才谈得上把它外包与复利。 |
| _待添加_ | _链接_ | _它改变了我什么_ |

### 如何新增一行

1. 写清**接触时点**（什么阶段遇到它）和**它改变了什么**——改变要具体到思维方式，而不是「很有启发」。
2. 推荐理由必须是你自己的经历，不是转述他人的评价。

## 路线图

<div align="center">
  <img src="./assets/roadmap.svg" width="100%" alt="Model-Cheater 开源系列路线图：从系列基础与 Agent 能力建设，延伸到端到端 RSI 示例及 EBC 企业业务能力系统、MOM 制造运营管理系统规划探索" />
</div>

> 路线图表达方向，不承诺日期；EBC / MOM 为规划探索方向，具体状态以各项目仓库 README 与后续实践为准。

## 参与

- 有想法或踩过坑：开 Issue，描述场景比描述结论有用。
- 想加项目进清单：见[如何新增一行](#如何新增一行)。
- 想复用整套体系：欢迎 fork，保留来源与改动说明即可。

## 许可

[Apache License 2.0](./LICENSE)

Copyright © 2026 Fnckerpoi

相比 MIT，Apache 2.0 在授权使用的同时额外给出**专利授权**，并要求再分发时保留版权与许可声明、标注修改过的文件、随附 `NOTICE`（本仓库暂无）。

<div align="center">

**记住的交给硅基，认知和判断留给自己。**

</div>
