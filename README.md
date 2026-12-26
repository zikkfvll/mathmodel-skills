# 个人数学建模工作流 Skills v2

把题面和附件放进项目，发送一句话就能开始。

```text
$personal-mathmodel
```

[下载 v2 完整技能包](dist/mathmodel-skills-v2.0.zip) · [安装与更新](docs/installation.md) · [使用指南](personal-mathmodel/references/quick-start.md)

默认在一个对话里逐小问讨论。你负责建模和编程，两位论文手从开局参与。助手先串起各问，拿一条数据问你一个会改变答案的问题，停下来听你说。再一起手算、推导、找反例。你可以随时打断，或让助手直接完成已明确的任务。

## 讨论怎样改变方案

例如两家诊所各记录十次等待。甲有九次无需等待，一次等了 60 分钟。乙每次都等 7 分钟。现在只能加派一名护士，你会优先派到哪里？

等你表达直觉，再计算平均等待、长时间等待的代价和结论翻转的条件。还要区分两件事，哪家现状更糟，以及增派护士能让哪家改善更多。两组记录能直接回答的范围不同。把这种分歧转成可检验的问题，比先挑算法更有用。

- **先形成自己的解释。** 从题意、数据生成过程和真实决策找突破口，提出一个能推翻首选的样本。再按需读科研原文和高奖论文，最后对照其他 Agent 的解答。
- **验证新机制值不值得保留。** 与能解决同一任务的简单方法公平比较，去掉新增环节，检查建议是否改变。对关键争议最多讨论五轮，有证据即可提前收口。
- **分数异常时先诊断。** 核标签、分母、实际可用信息、验证划分、实现和假设。下一次实验前说明预期改善哪组、可能伤害哪组、什么结果会让我们停止或换方向。
- **把结论讲给队友听。** 用同一例子核对各问。论文手甲跟题意、原文与统稿，乙独立核数据、图注和易误读之处。建模者尝试用三分钟讲清核心选择和反证。

## 四个模块

| 模块 | 适合处理的任务 |
|---|---|
| [personal-mathmodel](personal-mathmodel/SKILL.md) | 比赛开局、逐问讨论、恢复和跨问衔接。一般只调用这个入口 |
| [personal-mathmodel-modeling](personal-mathmodel-modeling/SKILL.md) | 共同推导、原文学习、比较机制、检验和[停止条件](personal-mathmodel-modeling/references/decision-tests.md) |
| [personal-mathmodel-coding](personal-mathmodel-coding/SKILL.md) | 算法讲解、实现与运行、小规模对拍、独立重绘与复算 |
| [author-mathmodel-writing](author-mathmodel-writing/SKILL.md) | 作者文风、正文与图注、两位论文手交接、LaTeX 排版与审稿 |

可直接说“开 Q2，沿用上一问确认的输入”“我看不懂这个公式”“按定好的方法直接跑”或“只核图和摘要”。普通讨论不逐轮建文件。跨会话时复用[共享资料与进度](personal-mathmodel/references/shared-context.md)。

## 协作与资料

默认偏好 GPT-6.3 Astra 陪同讨论、推导、编程和验证，Gemini 4 Neon 提供独立解释与反例。技能不会自行切换模型或创建对话。独立调用取决于宿主能力和本次授权，单助手也能完成讨论和自检。详见[三人协作与可选评审](personal-mathmodel/references/collaboration.md)。

文献围绕具体争议选取，保留科研和竞赛原文的六类[来源与核验要求](personal-mathmodel-modeling/references/research-literature.md)，不默认给每问设篇数。已取得全文、实际阅读和方法适用性分别记录。必要时查[检索与获取渠道](personal-mathmodel-modeling/references/channels.md)。

## 配套资源

- [通用方法短卡](personal-mathmodel-modeling/references/method-reference.md)和[按题型检查](personal-mathmodel-modeling/references/scientific-checks.md)
- [论文写作案例](author-mathmodel-writing/references/writing-examples/index.md)、[个人 LaTeX 模板](author-mathmodel-writing/assets/current-paper-latex/使用说明.md)和[七页样张](author-mathmodel-writing/assets/current-paper-latex/模板样张.pdf)
- [任务环境检查](personal-mathmodel/references/task-environment.md)与[稿件静态检查](author-mathmodel-writing/references/low-level-checks.md)，仅检查器要求 Python 3.9 及以上的标准库
- 比赛案例、学习笔记和独立模板见 [mathmodel-learning](https://github.com/zikkfvll/mathmodel-learning)

按当届比赛规则使用工具和模板，如实披露 AI 用途。程序运行、预测验收、独立复核与上传提交分别确认。静态检查无法替代数学核验和实际页面审阅。来源与第三方材料见 [NOTICE](NOTICE.md)。
