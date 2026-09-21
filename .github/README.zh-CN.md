<p align="center"><img src="assets/cover.zh-CN.svg" alt="让 Codex 在保留来源的 Obsidian 知识库中整理笔记，并将知识复用于项目。" width="100%"></p>

<p align="center"><a href="README.md"><img src="assets/lang-en.svg" alt="Read in English" width="132" height="40"></a> <a href="README.zh-CN.md"><img src="assets/lang-zh.svg" alt="切换到简体中文" width="132" height="40"></a></p>

# Codex + Obsidian Second Brain

**让 Codex 在保留来源的 Obsidian 知识库中整理笔记，并将知识复用于项目。**

[项目使用与维护入口](../README.md) · [报告问题](https://github.com/thejaytang/codex-obsidian-second-brain/issues)

## 1. 能完成什么

- 从独立的英文或中文知识库模板及虚构示例笔记开始。
- 通过明确编辑规则区分外部来源、长期知识与个人原创。


### 跟着已有虚构笔记走一遍

| 阶段 | 已有示例 | 观察重点 |
|---|---|---|
| 保留来源 | [来源笔记](../en/20%20Sources/Example%20-%20Building%20A%20Personal%20Knowledge%20Flywheel.md) | 标记虚构来源、有效主张与局限 |
| 提炼知识 | [长期知识笔记](../en/30%20Memory/Second%20Brain%20As%20Active%20Context.md) | 提取可复用概念，并链接回来源 |
| 用于项目 | [知识冲刺项目](../en/10%20Projects/Example%20Knowledge%20Sprint/Example%20Knowledge%20Sprint%20Overview.md) | 把相关笔记用于具体目标与行动 |

## 2. 从这里开始

克隆仓库，将所需语言模板复制到新目录，用 Obsidian 打开，并在 Codex 中选择同一工作目录。

```bash
git clone https://github.com/thejaytang/codex-obsidian-second-brain.git
cp -R codex-obsidian-second-brain/en ./MySecondBrain
# Use zh-CN instead of en for the Chinese vault
```

## 3. 使用场景

以下为说明性场景；只有明确链接的运行产物才代表本次检查结果。

| 输入或请求 | 预期结果 |
|---|---|
| 文章摘录 | 保留链接与摘要边界的来源笔记 |
| 几篇相关来源笔记 | 链接回证据的可复用知识笔记 |
| 进行中的项目 | 相关已有笔记及有来源依据的写作提纲 |

```mermaid
flowchart TD
  N0["收件箱收集"]
  N1["保存来源笔记"]
  N2["可复用知识笔记"]
  N3["项目与原创写作"]
  N0 --> N1
  N1 --> N2
  N2 --> N3
```

## 4. 使用条件与当前边界

需要 Obsidian，以及获准访问所复制目录的 Codex 环境。指令用于指导 Agent，不会自动运行后台整理，也不授予删除或发布笔记的权限。模板包含虚构示例。私人知识库内容应保留在公开仓库之外。

## 5. 资料与来源

下面链接指向实现、操作说明或相关项目，便于进一步判断适用性。

- [项目指南](../README.md)
- [英文示例知识库](../en)
- [中文示例知识库](../zh-CN)

## 6. 许可与维护

许可与归属以根目录 [LICENSE](../LICENSE) 为准；第三方材料保留其原有条款。

本页为对外介绍。具体操作、约束和维护说明以链接的项目文档为准。展示页更新：2026-09-22。
