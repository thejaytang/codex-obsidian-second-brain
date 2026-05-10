# Codex + Obsidian 第二大脑

这是一个双语模板，用来把 Obsidian vault 变成由 Codex 协同管理的第二大脑。

它不是普通的笔记目录模板。它更像一个面向 AI 时代的个人知识操作系统：Obsidian 负责让知识保持本地、长期、可链接；Codex 负责帮助你接收、整理、关联、重组、回顾和复用这些知识。

目标很简单：不要把 AI 只当成一个会遗忘的聊天窗口，而是给它一个可以持续使用和维护的外接知识库。

[English README](README.md)

## 你会得到什么

- 一套适合人工写作和 AI 维护的 Obsidian vault 结构。
- 一个位于 vault 根目录的 `AGENTS.md`，用于告诉 Codex 如何在知识库中工作。
- 来源笔记、长期记忆、项目空间、原生写作和附件边界。
- 不含隐私内容的虚构样例笔记。
- 同一个仓库内同时提供英文版和中文版 vault 模板。

## 仓库结构

```text
.
├── en/       # 英文独立 Obsidian vault
└── zh-CN/    # 中文独立 Obsidian vault
```

每个 vault 都包含：

```text
00 Inbox     # 未整理输入和临时捕获
10 Projects  # 有明确交付目标的项目
20 Sources   # 外部来源笔记
30 Memory    # 可长期复用的知识节点
40 Authored  # 原生写作、反思、草稿和个人声音
90 Assets    # 附件和本地文件
```

## 快速开始

克隆仓库：

```bash
git clone https://github.com/thejaytang/codex-obsidian-second-brain.git
```

选择一个语言版本：

```bash
cp -R codex-obsidian-second-brain/en ~/SecondBrain
```

或者：

```bash
cp -R codex-obsidian-second-brain/zh-CN ~/SecondBrain
```

然后在 Obsidian 中打开 `~/SecondBrain`。

接着让 Codex 以 vault 根目录作为工作目录：

```bash
codex -C ~/SecondBrain
```

如果使用 Codex Desktop，就把这个 vault 文件夹作为 workspace root 打开。关键是让 Codex 从包含 `AGENTS.md` 的 vault 根目录开始工作。

## 如何通过 Codex 连接一个外接知识库

外接知识库不一定需要数据库、插件或在线服务。一个本地 Markdown 文件夹就可以成为 Codex 可读、可整理、可调用的知识层。

只要满足三点，Codex 就可以把它当作外接知识库使用：

1. vault 文件夹是 workspace root。
2. `AGENTS.md` 放在 vault 根目录。
3. 笔记使用稳定结构、来源信息和双链。

`AGENTS.md` 相当于持续生效的操作说明。它会告诉 Codex 如何分类笔记、什么时候保留原文、如何创建长期记忆、哪些内容不能随意改动。Codex 支持通过 `AGENTS.md` 提供项目级说明，官方说明见：<https://developers.openai.com/codex/guides/agents-md>。

这样，vault 就不只是存储空间，而会变成 AI 可以读取、维护和复用的上下文层。

## 如何用 Codex 管理这个第二大脑

用于输入：

```text
把这篇文章加入 20 Sources。保留原始链接，总结核心观点，并指出哪些内容值得沉淀成 30 Memory。
```

用于沉淀：

```text
回顾最近的来源笔记，把可跨项目复用的想法整理成稳定的 30 Memory 笔记。
```

用于关联：

```text
找出与这个项目相关的笔记，只添加有意义的双链，不要制造弱关联。
```

用于项目：

```text
为这个目标创建一个新的项目文件夹。添加项目总览、成功标准、未决问题，以及相关来源和记忆链接。
```

用于写作：

```text
以我的 40 Authored 草稿为声音来源。优化结构和清晰度，但不要替换我的立场和语气。
```

用于回顾：

```text
做一次 weekly review。找出未处理的 inbox、应该沉淀为 memory 的 source、停滞项目，以及值得继续推进的写作草稿。
```

## 工作流

这套系统围绕一个简单循环：

1. 有价值的输入先进入 `00 Inbox`。
2. 外部材料保存在 `20 Sources`。
3. 稳定可复用的理解沉淀到 `30 Memory`。
4. 有交付目标的工作放入 `10 Projects`。
5. 个人原生表达保存在 `40 Authored`。
6. 文件和媒体进入 `90 Assets`。

原则是：先接住内容，再保留来源，最后再沉淀。

## 为什么现在值得做

AI 改变了个人知识的价值。杂乱的笔记文件夹仍然只是杂乱的文件夹。但一个结构稳定、来源清楚、AI 可读的 vault，可以成为个人上下文引擎。

当第二大脑能被 agent 读取，它就不只是记忆仓库。它可以帮助你发现模式、找回旧想法、延续过去的工作，并把分散输入逐渐转化成会自我增强的系统。

这就是 AI 时代下的自我进化：让你的知识库成为你和 AI 共同积累判断力的地方。

## 隐私

这个仓库是脱敏模板，不包含私人笔记、真实来源集合、下载资产、workspace 历史或第三方主题源码。

发布你自己的 vault 前，建议始终检查：

```bash
git status --short
git diff --cached --stat
```

## License

MIT
