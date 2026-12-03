<p align="center">
  <img src="assets/readme/hero.gif" alt="readmex：创建、审阅和美化 README" width="100%">
</p>

<h1 align="center">readmex</h1>

<p align="center">从仓库出发，创建、审阅和美化 README。</p>

<p align="center">
  <strong>简体中文</strong> | <a href="README.en.md">English</a>
</p>

<p align="center">
  <a href="https://github.com/aibox22/readmeX/stargazers"><img src="https://img.shields.io/github/stars/aibox22/readmeX?style=flat&amp;logo=github" alt="GitHub 星标数" height="20"></a>
  <a href="https://github.com/aibox22/readmeX/forks"><img src="https://img.shields.io/github/forks/aibox22/readmeX?style=flat&amp;logo=github" alt="GitHub 分叉数" height="20"></a>
  <a href="https://github.com/aibox22/readmeX/issues"><img src="https://img.shields.io/github/issues/aibox22/readmeX?style=flat&amp;logo=github" alt="GitHub 未关闭议题数" height="20"></a>
  <br>
  <a href="https://github.com/aibox22/readmeX/pulls"><img src="https://img.shields.io/github/issues-pr/aibox22/readmeX?style=flat&amp;logo=github" alt="GitHub 未关闭拉取请求数" height="20"></a>
</p>

<p align="center">
  <a href="#showcase">项目展示</a> •
  <a href="#capabilities">功能一览</a> •
  <a href="#getting-started">快速开始</a> •
  <a href="#documentation">文档与反馈</a>
</p>

<a name="about"></a>

## 项目介绍

readmex 是一个用于创建、审阅和美化 README 的 Agent Skill。它让智能体先读仓库，再写出有据可查的项目说明；审阅已有 README 时，会先给出记分卡，而不是直接覆盖正文。

**维护中。** 当前 `skill` 分支提供的是 Agent Skill，不是独立的 README 生成 CLI。

<a name="showcase"></a>

## 项目展示

| README 概览 | 创建 → 审阅 → 优化 |
| --- | --- |
| [![readmex 静态预览](assets/readme/hero.png)](assets/readme/hero.png) | [![readmex 工作流动图](assets/readme/workflow.gif)](assets/readme/workflow.gif) |
| [静态头图](assets/readme/hero.svg) · [合成头图](assets/readme/hero.png) | [静态流程图](assets/readme/workflow.svg) |

<a name="capabilities"></a>

## 功能一览

| 目标 | 给智能体的指令 | 结果 |
| --- | --- | --- |
| 创建 | `/readmex 快速写一份中文 README` | 在没有 README 的项目中写入初稿。 |
| 审阅 | `/readmex 审阅 README，先给记分卡` | 对照仓库核查命令和主张，列出问题与修复顺序。 |
| 美化 | `/readmex 美化 README，只制作流程图` | 只做所需素材；也可以明确要求整页优化。 |
| 完整改写 | `/readmex 完整改写 README，执行全流程` | 按创建、审阅、优化执行；已有 README 时跳过创建。 |

静态 SVG 是视觉优化的默认输出。只有明确同意，才调用生图工具或制作 GIF。

<a name="getting-started"></a>

## 快速开始

### 前提条件

需要能加载 [Agent Skills](https://agentskills.io/) 的工具。

- 扫描仓库和运行机械检查需要 Python 3。
- 渲染架构图和流程图需要 Node.js 18+，无需运行 `npm install`。
- GIF 是可选产物，另需 Pillow、ffmpeg，以及 `rsvg-convert` 或 macOS 的 `sips`。

### 安装

在本仓库的 `skill` 分支根目录，将整个 [技能目录](skills/readmex/SKILL.md)复制到宿主的技能目录。以 Cursor 的用户级首次安装为例：

```bash
mkdir -p "$HOME/.cursor/skills"
cp -R skills/readmex "$HOME/.cursor/skills/"
```

如果已安装，先确认宿主使用的实际目录，再替换整套技能，避免只更新入口而留下旧脚本。安装后回到**目标项目**，开始新对话。

<a name="usage"></a>

## 使用方法

安装技能后，打开一个还没有 README 的项目，在支持技能的对话中发送：

```text
/readmex 快速写一份中文 README
```

预期结果：项目根目录出现 `README.md`，说明项目用途、前提条件和第一个可操作的用例。这条指令发给智能体，不是在终端运行。若宿主不提供斜杠命令，可用自然语言请它使用 `readmex` 技能。

> [!NOTE]
> 如果项目已有 README，快速创建会转入审阅。单独审阅先交记分卡，等你确认后才改正文。

<a name="documentation"></a>

## 文档与反馈

[技能说明](skills/readmex/SKILL.md) · [审阅标准](skills/readmex/references/review-scorecard.md) · [图表编写指南](skills/readmex/references/renderer-authoring.md)

<a name="contributing"></a>

## 参与贡献

欢迎从 [GitHub Issues](https://github.com/aibox22/readmeX/issues) 报告问题或提出改进建议。技能问题请注明 `skill` 分支、宿主、使用的提示和复现步骤。

<a name="license"></a>

## 许可

[MIT 许可证](LICENSE.txt) · [第三方许可通知](skills/readmex/THIRD_PARTY_NOTICES)

<a name="acknowledgments"></a>

## 致谢

章节结构参考 [Best-README-Template](https://github.com/othneildrew/Best-README-Template)，页首布局参考 [GitHub Readme Stats](https://github.com/anuraghazra/github-readme-stats)。实时徽章由 [Shields.io](https://shields.io/) 提供。

## Star 曲线

[![readmeX 的 GitHub Star 增长曲线](https://api.star-history.com/svg?repos=aibox22/readmeX&type=Date)](https://www.star-history.com/#aibox22/readmeX&Date)
