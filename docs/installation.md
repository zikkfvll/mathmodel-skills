# 安装与首次使用

这套工作流包含四个配套技能。完整安装时，请保留四个目录及其中的脚本、参考文件和模板。

## 在 Codex 中安装

在 Codex 中发送下面这段话，让内置安装器处理下载与安装：

```text
$skill-installer
请从 https://github.com/zikkfvll/mathmodel-skills 安装以下四个技能：
personal-mathmodel
personal-mathmodel-modeling
personal-mathmodel-coding
author-mathmodel-writing
四个目录放在同一个技能根目录，保留所有引用文件、脚本和模板。
如果已有同名技能，先检查已有版本，再说明更新方式。
```

## 手动安装

下载 [v2 完整技能包](../dist/mathmodel-skills-v2.0.zip) 并解压，将四个技能目录放到以下位置之一：

| 使用范围 | macOS / Linux | Windows |
|---|---|---|
| 个人所有项目 | `~/.agents/skills/` | `%USERPROFILE%\.agents\skills\` |
| 只在某个项目使用 | `项目根目录/.agents/skills/` | `项目根目录\.agents\skills\` |

安装后的目录应类似：

```text
.agents/skills/
├── personal-mathmodel/SKILL.md
├── personal-mathmodel-modeling/SKILL.md
├── personal-mathmodel-coding/SKILL.md
└── author-mathmodel-writing/SKILL.md
```

复制的是整个技能目录，不能只复制 `SKILL.md`，也不要把外层的 `mathmodel-skills` 仓库目录当成一个技能。已有同名目录时先备份，避免把新旧文件混在一起。

这些路径来自 [OpenAI 官方技能文档](https://learn.chatgpt.com/docs/build-skills)。部分较早安装器会使用 `~/.codex/skills/`；已有配置正常工作时可沿用它，四模块仍应放在同一层，避免在多个位置重复安装同名版本。

## 从 v1 更新

先把已有的四个目录完整备份到技能搜索目录以外，核对自己改过的内容。将同一版本的四个目录整体换入，避免只换总入口而继续加载旧的分工说明。保留本地自定义时先逐项合并。压缩包根目录的 `VERSION.json` 列出模块、文件大小和 SHA-256，`NOTICE.md` 保留来源与第三方说明。需要还原时整体恢复备份。

## 开始第一场比赛

把题目和数据放入当前项目，在新对话中输入下面一行即可。如果有多套题，补充相应目录。

```text
$personal-mathmodel
```

第一次应该先看到各问的关联和一个需要你判断的具体案例。说出你的看法，助手会用同一个例子推导、找反例。希望跳过教学时可以直接说“方案已定，按这个方案实现并运行”。需要恢复时给出上次的交接或项目路径。

按需补充截止时间、当届官方格式和 AI 使用规定。学校图书馆有用时只提供公开入口，登录由本人完成，不提交密码。

若选择器中没有出现，检查目录层级和同名旧版本，重开会话，必要时重启应用。详细说明见[快速上手](../personal-mathmodel/references/quick-start.md)。

## 运行条件

阅读和使用工作流本身不要求额外 Python 包。两个随附检查器使用 Python 标准库，要求 Python 3.9 或以上。具体建模所需的计算、检索、绘图和 LaTeX 工具，按当前任务准备。

默认用当前对话即可，不需要配置第二个模型。指定的模型分工仅在实际可用且获准时使用，技能不会替你切换账号、购买服务、自动建对话或启动后台调度。详见[协作说明](../personal-mathmodel/references/collaboration.md)。
