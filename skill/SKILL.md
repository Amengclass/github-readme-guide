---
name: github-readme
description: 写/评审 GitHub 开源仓库 README 的规范手册：结构模板、shields.io 徽章（动态/静态/颜色/编码）、多语言、配套文件、发布前检查清单
---

# GitHub README 书写规范（开源项目门面工程）

写或评审任何要开源到 GitHub 项目的 README.md 时使用。README 是开源项目的"首页"，访客 10 秒内决定 star 还是离开。目标：**专业、可信、能兑现**。

## 核心原则

1. README 只回答 4 个问题，按顺序：这是什么（一句话定位）→ 它牛在哪（卖点）→ 我怎么用（3 步跑通）→ 它靠谱吗（活版本号/License/维护迹象）
2. **不自吹**：所有特性、命令、徽章必须真实可兑现，撒谎的 README 信用崩塌
3. 命令块全部要真实跑过，读者真的会复制执行

## 标准结构（cc-switch 范本）

```text
① 居中 Header：<div align="center"> 包裹 标题 + 一句话定位语 + 徽章行 + 语言切换行
② ✨ Highlights 特性分区（3~7 条：卖点名 — 用户能得到什么）
③ 架构图（ASCII）或截图（两张并排表格）
④ 快速开始：3~4 步，每步一个可复制命令块
⑤ 配置说明：表格（变量 | 默认值 | 说明）> 段落
⑥ FAQ：<details> 折叠，只放真实问题（冷启动慢/杀软误报/连接失败）
⑦ 开发指南：build/test/package 命令
⑧ 项目结构：目录树 ```text
⑨ 贡献指南 + License
```

一句话定位语句式："形容词 + 名词 + for 谁"，如 *The Universal Vision-Language Model MCP Server*。

## shields.io 徽章工程

- **两类徽章**：动态（实时读数据源：`github/v/release` 版本、`github/downloads` 总下载量、`github/stars`、CI 状态）= 项目是活的；静态（`badge/label-value-color`：License/Platform/Built with/PRs Welcome）= 项目属性
- **徽章行至少 1~2 个动态徽章**，证明在维护
- **颜色语义**：brightgreen=健康(Downloads/CI passing)、blue=信息(Version/License)、orange=框架(Built with)、red=失败(别故意放)、lightgrey=中性(Platform)
- **URL 编码坑**：空格 → `%20`，竖线 → `%7C`（如 `Windows%20%7C%20macOS%20%7C%20Linux`）
- **永远用 Markdown 链接包裹徽章**：`[![Version](img.shields...)](跳转目标)`
- **三条忌讳**：堆太多（≤8 个）、静态冒充动态（版本徽章必须用 `github/v/release` 不能写死）、无数据源硬放（没 CI 别放 CI 徽章）

常用 URL 速查（owner/repo 替换）：

```text
https://img.shields.io/github/v/release/owner/repo?color=blue&label=version
https://img.shields.io/github/downloads/owner/repo/total?color=green
https://img.shields.io/github/stars/owner/repo?style=social
https://img.shields.io/badge/license-MIT-blue.svg
https://img.shields.io/badge/platform-Windows%20%7C%20macOS%20%7C%20Linux-lightgrey.svg
https://img.shields.io/badge/built%20with-TypeScript-orange.svg
https://img.shields.io/badge/PRs-welcome-brightgreen.svg
```

## 多语言（标配）

```text
README.md  # 英文主版（GitHub 默认渲染）
README_ZH.md / README_JA.md / README_DE.md  # 完整翻译，不是机翻缩水
CHANGELOG.md  # 更新日志，一并列在切换行
```

- 每文件头部互链：`English | [中文](README_ZH.md) | [日本語](README_JA.md) | [Deutsch](README_DE.md) | [Changelog](CHANGELOG.md)`
- **技术术语不翻译**（MCP/OCR/exe/变量名保持原文）；代码块、徽章 URL、JSON 全语言共享
- 徽章行的锚点链接（`#download--installation`）按语言调整

## 开源配套文件

| 文件 | 要求 |
|---|---|
| LICENSE | 必须，与徽章一致（MIT/Apache/GPL） |
| CHANGELOG.md | vX.Y.Z 格式，Added/Changed/Fixed |
| .gitignore | 构建产物不入库（dist/、node_modules/）；大文件走 Releases |
| README_*.md | 多语言版 |

## 发布前自查清单

- [ ] 10 秒内能说清"这是什么 + 牛在哪"
- [ ] 快速开始命令全部真实跑过
- [ ] 徽章：1+ 动态、颜色语义对、URL 编码对、≤8 个
- [ ] License 存在且与徽章一致
- [ ] 多语言互链无死链
- [ ] .gitignore 排除构建产物
- [ ] Release 已发布，README 下载链接不是 404
- [ ] 有截图或 ASCII 架构图

## 参考

- 范本：https://github.com/farion1231/cc-switch
- 本规范沉淀文档：`C:\Users\Ameng\Desktop\claude_woker\输出文档\GitHub开源规范\GitHub README.md 书写规范.md`
- 实战产物：https://github.com/Amengclass/vision-mcp（4 语言 + 6 徽章 + Release）
