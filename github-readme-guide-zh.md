# GitHub README.md 书写规范 —— 开源项目门面工程实战指南

> **本文定位**：把「如何写出专业、牛逼的开源 README」系统化为一套可复用的规范
>
> - 核心来源：拆解 farion1231/cc-switch 仓库 README（现象级开源项目的门面）＋ 本机实战 vision-mcp 开源全过程
> - 适用范围：任何要开源到 GitHub 的项目（工具、库、CLI、MCP Server 等）
> - 核心观点：README 是开源项目的「首页」，访客 10 秒内决定 star 还是离开
> - 记录时间：2026-08-10

## 目录

- [1. 先想清楚：README 到底在卖什么](#1-先想清楚readme-到底在卖什么)
- [2. 专业 README 的标准结构模板（cc-switch 拆解）](#2-专业-readme-的标准结构模板cc-switch-拆解)
- [3. shields.io 徽章工程](#3-shieldsio-徽章工程)
- [4. 多语言支持](#4-多语言支持)
- [5. 写作细节与风格](#5-写作细节与风格)
- [6. 开源配套文件](#6-开源配套文件)
- [7. 发布前自查清单](#7-发布前自查清单)
- [8. 实战案例：vision-mcp](#8-实战案例vision-mcp)
- [9. 附：常用徽章 URL 速查表](#9-附常用徽章-url-速查表)

---

## 1. 先想清楚：README 到底在卖什么

README 是访客看到的第一个页面。它只回答 4 个问题，按顺序：

1. **这是什么？**（一句话定位，10 秒内看懂）
2. **它牛在哪？**（核心卖点，凭什么用你不用别人）
3. **我怎么用？**（快速开始，最好 3 步内跑通）
4. **它靠谱吗？**（活的版本号、License、维护迹象）

写之前先自问：如果我是陌生人，30 秒后会不会想点 star？

## 2. 专业 README 的标准结构模板（cc-switch 拆解）

以 cc-switch 为范本，结构从上到下：

```text
┌─────────────────────────────────────────────────┐
│ ① 居中 Header：标题 + 一句话定位 + 徽章行 + 语言切换   │
│ ② 特性分区（✨ Highlights）—— 7 个以内卖点           │
│ ③ 架构图 / 截图（可视化的信任感）                    │
│ ④ 快速开始（Quick Start）—— 3~4 步，命令可直接复制    │
│ ⑤ 配置说明（表格 > 段落）                          │
│ ⑥ FAQ（折叠式，回答真实问题）                       │
│ ⑦ 开发指南（build / test / 命令）                  │
│ ⑧ 项目结构（目录树）                               │
│ ⑨ 贡献指南 + License                              │
└─────────────────────────────────────────────────┘
```

### ① Header（门面中的门面）

```markdown
<div align="center">

# 项目名

### 一句话定位语（The All-in-One ... / The Universal ...）

[徽章行，见第 3 节]

English | [中文](README_ZH.md) | [日本語](README_JA.md) | [Deutsch](README_DE.md) | [Changelog](CHANGELOG.md)

</div>
```

要点：
- **`<div align="center">` 包裹**：标题、徽章、语言切换全部居中，视觉聚焦
- **一句话定位语**：用"形容词 + 名词 + for 谁"句式，如 cc-switch 的 *"The All-in-One Manager for Claude Code, ..."*、vision-mcp 的 *"The Universal Vision-Language Model MCP Server"*
- **语言切换行放在 Header 内**：多语言是标配（见第 4 节）

### ② 特性分区

用 emoji + 粗体标题 + 一句话解释，每条讲清**好处**不是功能：

```markdown
## ✨ Highlights

- **🧠 模型无关** — 支持任意 OpenAI 兼容视觉模型，不绑定厂商
- **📦 零环境分发** — 单文件 exe，对方不需要装任何运行时
- **🔒 隐私优先** — 100% 本地推理，数据不出机器
```

要点：3~7 条为宜；每条 = 卖点名 + 破折号 + 用户能得到什么。

### ③ 架构图 / 截图

- 有截图放截图（两张并排表格对比最佳）；没有截图用 ASCII 架构图

```text
┌──────────────┐   MCP stdio    ┌────────────────────┐   HTTP   ┌───────────────────────┐
│ 任意 MCP     │ ─────────────→ │  vision-mcp server │ ──────→ │  视觉模型后端          │
│ 客户端        │ ←───────────── │  (Node/TS 或 exe)  │ ←────── │  Ollama | vLLM | ...  │
└──────────────┘   文字结果      └────────────────────┘          └───────────────────────┘
```

### ④ 快速开始

**3~4 步**，每步一个命令块，命令可原样复制：

```markdown
### 1. 启动后端

```bash
ollama pull qwen2.5vl:3b
ollama serve
```

### 2. 注册到客户端

```json
{
  "mcpServers": {
    "vision-mcp": { "command": "/path/to/vision-mcp.exe", "args": [] }
  }
}
```

### 3. 使用

```
「用 vision-mcp 看一下 ./screenshot.png」
```
```

### ⑤ 配置说明

**用表格**，不用长段落：`变量 | 默认值 | 说明` 三列。

### ⑥ FAQ

用 `<details>` 折叠，**只放真实遇到的问题**（从开发过程、Issue 里收集），这是"活"的信号：

```markdown
<details>
<summary><strong>为什么客户端显示"2 个工具"？</strong></summary>

因为 Server 刻意只暴露两个工具：`describe_image` 和 `ocr_image`。旁边显示的 exe 路径是程序本身，不是第三个工具。

</details>
```

### ⑦⑧⑨ 开发 / 结构 / 贡献 / License

标准骨架，命令要真实可跑（读者真的会试）。

## 3. shields.io 徽章工程

### 3.1 本质

shields.io 是免费徽章服务：`img.shields.io` 收到 URL 实时生成 SVG。无需注册。

### 3.2 两类徽章

| 类型 | 写法 | 信号 |
|---|---|---|
| **动态**（实时读数据源） | `https://img.shields.io/github/v/release/owner/repo` | 项目是活的：版本、下载量自动更新 |
| **静态**（写死） | `https://img.shields.io/badge/license-MIT-blue.svg` | 项目属性：License、Platform、Built with |

**行家判断**：好的徽章行里至少要有 1~2 个动态徽章（版本 / 下载量 / stars / CI），证明项目在维护。

### 3.3 颜色语义

| 颜色 | 含义 | 用途 |
|---|---|---|
| `brightgreen` 绿 | 通过 / 健康 / 可用 | Downloads、CI passing |
| `blue` 蓝 | 信息 | Version、License |
| `orange` 橙 | 技术框架 | Built with TypeScript |
| `red` 红 | 失败 | CI failed（不要故意放） |
| `lightgrey` 灰 | 中性 / 通用 | Platform |

### 3.4 URL 编码（最容易翻车）

```text
空格        → %20
竖线 |      → %7C
其余字符尽量保持 ASCII
```

示例（Windows | macOS | Linux）：

```text
https://img.shields.io/badge/platform-Windows%20%7C%20macOS%20%7C%20Linux-lightgrey.svg
```

### 3.5 用 Markdown 链接包裹

徽章永远包在链接里，点击跳转对应页面：

```markdown
[![Version](https://img.shields.io/github/v/release/Amengclass/vision-mcp?color=blue&label=version)](https://github.com/Amengclass/vision-mcp/releases)
[![Downloads](https://img.shields.io/github/downloads/Amengclass/vision-mcp/total?color=green)](https://github.com/Amengclass/vision-mcp/releases/latest)
[![License](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](https://github.com/Amengclass/vision-mcp/pulls)
```

### 3.6 三条忌讳

1. **堆太多**：5~8 个封顶，超过就杂乱（cc-switch 用 4 个 + 趋势图）
2. **静态冒充动态**：版本徽章必须用 `github/v/release`，手动写死 `v1.0.0` 一更新就假了
3. **无数据源硬放**：仓库没有 CI 就别放 CI 徽章，灰色/红色很掉价

## 4. 多语言支持

### 4.1 文件与互链

```text
README.md        # 英文（默认主版，GitHub 自动渲染）
README_ZH.md     # 中文
README_JA.md     # 日语
README_DE.md     # 德语
CHANGELOG.md     # 更新日志（不是语言，是独立文档，一并列出）
```

每个文件头部语言切换行互相链接（cc-switch 格式）：

```markdown
English | [中文](README_ZH.md) | [日本語](README_JA.md) | [Deutsch](README_DE.md) | [Changelog](CHANGELOG.md)
```

### 4.2 翻译原则

- **完整翻译**，不是机翻缩水版：所有章节都要有
- **技术术语不翻译**：MCP、OCR、exe、`VLM_API_MODE` 等保持原文
- 代码块、徽章 URL、JSON 配置全语言共享，不重复翻译
- 徽章行里的链接锚点（如 `#download--installation`）按语言各自调整

## 5. 写作细节与风格

| 原则 | 说明 |
|---|---|
| 动词开头 | "点 star"、"跑 npm install"，直接命令式 |
| 具体 > 抽象 | 说"89 MB 单文件"比说"轻量"有说服力 |
| 表格优先 | 配置、工具列表、环境变量用表格 |
| 真实 FAQ | 问题来自真实使用（冷启动慢、杀软误报、连接失败），别编 |
| 标题带 emoji | `✨` `🚀` `⚙️` `❓` 增强扫读 |
| 不自吹 | 特性要能兑现，撒谎的 README 信用崩塌 |

## 6. 开源配套文件

| 文件 | 要求 |
|---|---|
| `LICENSE` | 必须（MIT/Apache/GPL 选一个），和徽章一致 |
| `CHANGELOG.md` | 每个版本记录 Added/Changed/Fixed，vX.Y.Z 格式 |
| `.gitignore` | **构建产物不入库**（如 `dist/`、`node_modules/`）；大文件走 Releases 分发 |
| `README_*.md` | 多语言版 |
| （可选）`CONTRIBUTING.md`、GitHub Actions | 更完整的信号 |

## 7. 发布前自查清单

- [ ] 10 秒内能说清"这是什么 + 牛在哪"
- [ ] 快速开始的命令全部真实跑过
- [ ] 徽章：1+ 动态徽章，颜色语义正确，URL 编码正确，数量 ≤ 8
- [ ] License 文件存在且与徽章一致
- [ ] 多语言互链正确，无死链
- [ ] `.gitignore` 排除了构建产物
- [ ] Release 已发布（README 里的下载链接不是 404）
- [ ] 截图/架构图存在（或至少 ASCII 图）

## 8. 实战案例：vision-mcp

本规范的直接产物：<https://github.com/Amengclass/vision-mcp>

- 4 语言 README + Changelog + MIT License
- 6 徽章（Version 动态 / Downloads 动态 / License / Platform / Built with / PRs Welcome）
- Release v1.1.0 含 89MB 免安装 exe 直链
- 全部实测跑通后写成文档，再反哺为本规范

## 9. 附：常用徽章 URL 速查表

```text
# 动态（把 owner/repo 换成你的）
版本：      https://img.shields.io/github/v/release/owner/repo?color=blue&label=version
总下载量：  https://img.shields.io/github/downloads/owner/repo/total?color=green
Stars：     https://img.shields.io/github/stars/owner/repo?style=social
License：   https://img.shields.io/github/license/owner/repo
CI 状态：   https://img.shields.io/github/actions/workflow/status/owner/repo/workflow-name.yml

# 静态（label-value-color 三段式）
License：   https://img.shields.io/badge/license-MIT-blue.svg
Platform：  https://img.shields.io/badge/platform-Windows%20%7C%20macOS%20%7C%20Linux-lightgrey.svg
Built with：https://img.shields.io/badge/built%20with-TypeScript-orange.svg
PRs：       https://img.shields.io/badge/PRs-welcome-brightgreen.svg
Node 版本： https://img.shields.io/badge/node-%3E%3D18-green.svg
```

---

*本文档由 vision-mcp 开源实战沉淀而来，配套 skill：`github-readme`（Reasonix 技能，后续写 README 可直接调用）。*
