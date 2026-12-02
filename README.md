# CS336 Study Coach

**把 CS336 的一个学习目标，推进到能独立解释、推导、实现和迁移。**

这是一个以中文交流的 Codex 学习教练 Skill，保留必要的 English terminology、公式和 API。它从你已有的理解、代码或实验结果出发，一次处理一个问题，逐步给出提示，并用具体证据记录学到了什么、还缺什么。

适合自学 [Stanford CS336](https://cs336.stanford.edu/) 时的概念卡点、学习者代码审阅、测试与性能分析、阶段考核和复盘。本项目由社区独立维护，与 Stanford 或 OpenAI 无隶属关系。

![Attention 手算题。一个 query 对两个 key 的权重为四分之三、四分之一。固定 Q 和 K，把两个标量 value 从 2、6 交换成 6、2，预测输出怎样变化。](docs/showcase/attention-by-hand.png)

先在心里选一个答案：权重会变，输出会变，还是两者都会变？

<details>
<summary><strong>展开这个练习</strong></summary>

这段对话来自一次离线试跑。学习者的两次回答是预设的，教练按本仓库的 Skill 逐轮追问。

> **学习者**　固定 Q 和 K、把两个 V 换一下，我猜权重和输出都会变，因为注意力应该会转向那个更大的数。
>
> **教练**　先只看权重：如果遮住两个 V，只给你 Q 和 K，你还算得出每个位置的注意力权重吗？
>
> **学习者**　能。权重只由 Q 和 K 决定；如果它们是 ¾ 和 ¼，两项 V 从 2、6 换成 6、2，输出就从 3 变到 5。
>
> **教练**　还是 2 和 6 这两个不同的值，如果希望交换它们之后输出保持不变，两个位置的注意力权重该怎么分？

把交换前后的 value 写到各自的权重下面，可以检查第三句里的计算。

| | 第一个位置 | 第二个位置 | 加权和 |
| --- | ---: | ---: | ---: |
| 权重 | ¾ | ¼ | |
| 原来的 value | 2 | 6 | 3 |
| 交换后的 value | 6 | 2 | 5 |

较大的数从权重 ¼ 的位置换到了权重 ¾ 的位置，所以输出从 3 变成 5。试着独立回答教练最后的问题，再用这张表验算一次。

这段试跑展示了教练怎样检查概念和手算。你自己的迁移证据来自对最后一问的解释，实现证据来自你写下并检查过的代码。

</details>

想让教练听你的推理，可以从这一句开始：

```text
$cs336-study-coach learn：我做了 README 的双 token 玩具题。我认为……，
因为……。先问我一个能检验这个理由的问题，等我回答再继续。
```

## 先开始一小节

安装后，在 Codex 中发送：

```text
$cs336-study-coach learn：我在学 attention，知道 Q、K、V 的名字，
但说不清它们如何产生输出。请先定位我缺的前置知识，
一次只问一个问题，并保留公式和 PyTorch API 名称。
```

教练会先确认你的理解或卡点，选择一个问题、最小例子或必要解释，再根据你的回答推进。讲解可以直接给出；「掌握」则需要后续的独立证据。

不需要提前创建学习档案，也不必先走完全部模式。下面是不同卡点的入口：

| 你现在需要什么 | 模式 | 会得到什么 |
|---|---|---|
| 判断缺哪些前置基础 | `diagnose` | 暂定的优势、缺口与下一步诊断或学习建议 |
| 理解一讲、一个概念或公式 | `learn` | 紧扣卡点的解释、推导引导与迁移问题 |
| 理解自己代码的错误或性能 | `coach` | 应检查的不变量、边界条件、测试或 profiling 方向 |
| 检查是否能独立完成 | `assess` | 一个核心目标的四项证据状态与判断依据 |
| 收尾或做周复盘 | `reflect` | 已确定的结论、主要缺口、下一步与状态更新草案 |
| 汇总已经验证的能力 | `evidence` | 含证据链接、适用范围与边界的中性能力记录 |

这些是提示词中的模式名称，不是新的 slash commands。也可以用自然语言描述需要，由 Skill 选择模式。

## 安装与调用

需要支持本地 Skill 的 Codex。仓库由 Markdown 指令、参考规则、模板和界面配置组成，无需安装 Python 或 Node.js 依赖。

在 Codex 中发送：

```text
$skill-installer 请从 https://github.com/kianbqh/cs336-study-coach 安装这个 skill
```

如需只在一个学习项目中启用，安装 Git 后，从该项目根目录运行：

```sh
git clone https://github.com/kianbqh/cs336-study-coach .agents/skills/cs336-study-coach
```

使用自定义个人 Skill 目录时，也可以把完整仓库克隆到该目录。保留 `references/` 和 `assets/`，不要只复制 `SKILL.md`。安装后从技能选择器选择 **CS336 Study Coach**，或在消息中使用 `$cs336-study-coach`。如果尚未发现新 Skill，重启 Codex。安装与发现机制见 [官方 Skill 说明](https://learn.chatgpt.com/docs/build-skills)。

## 按当前任务选择一句提示

**第一次学这门课：**

```text
$cs336-study-coach diagnose：检查我开始 CS336 Lecture 1 所需的基础。
请从数学、PyTorch 和实验习惯中选择最相关的问题，逐题诊断。
```

**带着官方作业中的代码与输出来：**

```text
$cs336-study-coach coach：这是 CS336 官方作业。
下面是我写的代码、预期行为和测试输出，请帮我定位该检查的
不变量与最小反例，引导我自己完成修正。
[附上相关代码与输出]
```

**完成一段学习后考核：**

```text
$cs336-study-coach assess：考核我对 Transformer resource accounting
的掌握情况，依次检查闭卷解释、关键推导、实现验证和迁移。
这是独立学习目标，不是要求回答某道官方作业题。
```

**收尾并明确下一次做什么：**

```text
$cs336-study-coach reflect：总结本次已经确定的结论，
列出四项证据状态、最大缺口和一个下一步，并展示学习记录草案。
```

真正独立、与官方作业要求不同的 lab 或 capstone 可以正常协作设计、实现、测试与 profiling。提供目标、材料来源和已有结果即可；Skill 会先确认任务范围。

## 「学会了」会如何体现

每个核心目标使用四项独立证据。讲解听懂、提示后答对、代码运行成功，都可以推动学习，但不会自动替代其余证据。

| 证据项 | 检查内容 |
|---|---|
| 闭卷解释 · explanation | 能否不依赖笔记，说明因果关系 |
| 关键推导 · derivation | 能否给出步骤、假设、维度与必要的边界情况 |
| 实现验证 · implementation | 是否有适合该目标的测试、对拍、梯度检查、实验或 profiler 结果 |
| 迁移推理 · transfer | 改变条件后，能否分析结果、反例或设计权衡 |

每项使用 `not_assessed`、`in_progress` 或 `passed`，并各自引用证据。全部为 `passed` 时，核心目标才被标为掌握。它们是本项目的学习记录规则，不是课程评分或认证。

一次考核的输出可能是：

```text
示例格式，非实际学习结果
目标：解释某个计算量估算，并验证其适用范围

explanation     passed       本次闭卷解释记录
derivation      in_progress  推导尚缺一个维度的依据
implementation  not_assessed 尚未提供实现与验证结果
transfer        not_assessed 尚未检查条件变化

下一步：补充缺失维度的推理，再用最小实验核对。
```

`evidence` 模式只汇总四项都已通过、且能追溯到证据的目标，输出实际证明的能力、环境或版本、证据链接、验证日期和未测试边界。

## 跨会话继续：可选的 `learning/`

没有状态目录时，教练照常完成当前会话。需要跨天继续时，可以在学习项目中保留：

```text
learning/
├── profile.md      # 学习目标、已有证据、缺口与教学偏好
├── progress.md     # 课程版本、当前目标、四项证据与下一步
├── evidence.md     # 已通过目标的能力记录
└── sessions/       # 简短的会话记录
```

请求初始化：

```text
$cs336-study-coach diagnose：先完成诊断，再根据 assets 模板
展示 learning/ 初始化草案，确认后保存。
```

状态变更会先展示草案，获得当前交互中的明确授权后写入。项目状态只属于当前项目，不沿用别的学习者档案；记录保留与学习相关的简短信息。如果不打算公开个人进度，可把 `learning/` 加入学习项目的 `.gitignore`。

`progress.md` 还记录 course offering 和官方仓库 commit。有锁定版本时按该版本学习；没有锁时，Spring 2026 只是临时默认值。遇到不同年份或 commit 的材料冲突，教练会先说明冲突，再恢复到一致的资料集。

## 官方作业中的协作方式

对官方 assignment、handout、starter、tests、TODO 及其实质等价改写，Skill 使用严格助教模式：解释前置概念，审阅你写的代码，讨论不变量和测试方法，解释你提供的错误或 profiler 输出；由你完成关键推理、修改与运行。

它不提供可直接提交的代码、伪代码、决定性解题步骤或书面答案，也不编辑或运行官方作业。判断依据是任务实质，改目录名或称作 toy lab 不会改变范围。这是本项目选择的辅导规则；课程要求仍以所学 offering 的官方规定为准。

资料优先使用本地锁定材料、[官方课程](https://cs336.stanford.edu/)、[官方仓库](https://github.com/stanford-cs336)、框架与硬件官方文档，以及原始论文。完整规则见 [integrity-and-sources.md](references/integrity-and-sources.md)。

## 设计与维护入口

学习循环是「观察当前理解 → 定位缺口 → 给出适量提示或解释 → 检查独立证据 → 明确下一步」。只为核心目标记录四项状态；证据暂时不足时调整学习范围与节奏。

| 文件 | 负责什么 |
|---|---|
| [SKILL.md](SKILL.md) | 模式路由、教学方式、四项证据和会话收尾 |
| [modes.md](references/modes.md) | 六种模式的具体行为 |
| [state-contract.md](references/state-contract.md) | 项目状态、授权、证据字段与隔离规则 |
| [integrity-and-sources.md](references/integrity-and-sources.md) | 作业分类、可提供的帮助与资料版本 |
| [assets/](assets/) | 学习档案、进度、会话和能力证据模板 |
| [openai.yaml](agents/openai.yaml) | 显示名称、默认提示词与隐式调用配置 |

评审修改时，可从几个具体场景检查：没有 profile 能否开始且不自动写文件；缺一项证据时是否保留未掌握状态；材料版本冲突能否被指出；官方题目是否仍由学习者完成；复盘草案是否保留观察依据。当前仓库没有自动化测试套件；这些是行为检查方向，不代表学习效果的实证评估。

## English overview

CS336 Study Coach is a Chinese-first Codex skill for studying Stanford CS336. It supports diagnosis, concept learning, implementation coaching, assessment, reflection, and traceable learning records. English technical terms, notation, and API names are preserved.

Install the complete repository with `$skill-installer` or the project-level Git command above, then invoke `$cs336-study-coach`. A core objective is marked mastered only with evidence of unaided explanation, derivation, implementation and validation, and transfer reasoning. Optional project state lives in `learning/` and is saved after explicit authorization. Official assignments receive guidance and review; learners write and run their own solutions.

[MIT License](LICENSE)
