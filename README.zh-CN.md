<a name="top"></a>

<p align="center">
  <img src="assets/readme/hero.gif" alt="readmex：创建、审阅和美化 README" width="100%">
</p>

<h1 align="center">readmex</h1>

<p align="center">从创建到优化，readmex满足你对制作完美README的所有要求！</p>

<p align="center">
  <strong>简体中文</strong> | <a href="README.md">English</a>
</p>

<p align="center">
  <a href="https://github.com/aibox22/readmeX/stargazers"><img src="https://img.shields.io/github/stars/aibox22/readmeX?style=flat&amp;logo=github" alt="GitHub 星标数" height="20"></a>
  <a href="https://github.com/aibox22/readmeX/forks"><img src="https://img.shields.io/github/forks/aibox22/readmeX?style=flat&amp;logo=github" alt="GitHub 分叉数" height="20"></a>
  <a href="https://github.com/aibox22/readmeX/issues"><img src="https://img.shields.io/github/issues/aibox22/readmeX?style=flat&amp;logo=github" alt="GitHub 未关闭议题数" height="20"></a>
  <a href="https://github.com/aibox22/readmeX/pulls"><img src="https://img.shields.io/github/issues-pr/aibox22/readmeX?style=flat&amp;logo=github" alt="GitHub 未关闭拉取请求数" height="20"></a>
  <a href="LICENSE.txt"><img src="https://img.shields.io/badge/license-MIT-blue?style=flat" alt="MIT 许可证" height="20"></a>
  <a href="#getting-started"><img src="https://img.shields.io/badge/python-3-blue?style=flat" alt="Python 3" height="20"></a>
  <a href="#getting-started"><img src="https://img.shields.io/badge/Node.js-18%2B-brightgreen?style=flat" alt="Node.js 18+" height="20"></a>
</p>

<p align="center">
  <a href="#about">📖 项目介绍</a> •
  <a href="#showcase">🖼️ 项目展示</a> •
  <a href="#capabilities">✨ 功能一览</a> •
  <a href="#getting-started">🚀 快速开始</a> •
  <a href="#usage">🛠️ 使用方法</a> •
  <a href="#architecture-and-directory-structure">🏗️ 架构与目录结构</a> •
  <a href="#documentation">💬 文档与反馈</a> •
  <a href="#contributing">🤝 参与贡献</a> •
  <a href="#star-history">⭐ Star 曲线</a> •
  <a href="#license">📄 许可</a>
</p>

<a name="about"></a>

## 项目介绍

readmex 是一个用于创建、审阅和美化 README 的 Agent Skill。它让智能体先读仓库，再写出有据可查的项目说明；审阅已有 README 时，会先给出记分卡，而不是直接覆盖正文。

**维护中。** 当前 `main` 分支提供的是 Agent Skill，不是独立的 README 生成 CLI。

本仓库与 `readmex.com` 由不同团队维护。[PyPI 上的包](https://pypi.org/project/readmex/0.3.0/)是旧版 Python CLI，不再发布新版本。当前的 Agent Skill 请从 [GitHub Releases](https://github.com/aibox22/readmeX/releases) 获取。

<p align="right">(<a href="#top">back to top</a>)</p>

<a name="showcase"></a>

## 项目展示

以下 README 由 readmex 生成：

| Query&nbsp;需求⁠挖掘 | dsh-rollback | CEOS | xskill |
| :---: | :---: | :---: | :---: |
| [![用 readmex 生成的 Query 需求挖掘 README](assets/readme/showcase/query-mining.webp)](assets/readme/showcase/query-mining.webp) | [![用 readmex 生成的 dsh-rollback README](assets/readme/showcase/dsh-rollback.webp)](assets/readme/showcase/dsh-rollback.webp) | [![用 readmex 生成的 CEOS README](assets/readme/showcase/ceos.webp)](assets/readme/showcase/ceos.webp) | [![xskill README 截图](assets/readme/showcase/xskill.webp)](assets/readme/showcase/xskill.webp) |

<a name="capabilities"></a>

## 功能一览

[![创建 README、对照仓库审阅、优化配图的三步流程](assets/readme/workflow.gif)](assets/readme/workflow.gif)

[静态流程图](assets/readme/workflow.svg)

| 目标 | 给智能体的指令 | 结果 |
| --- | --- | --- |
| 创建 | `/readmex 快速写一份中文 README` | 在没有 README 的项目中写入初稿。 |
| 审阅 | `/readmex 审阅 README，先给记分卡` | 对照仓库核查命令和主张，列出问题与修复顺序。 |
| 美化 | `/readmex 美化 README，只制作流程图` | 只做所需素材；也可以明确要求整页优化。 |
| 完整改写 | `/readmex 完整改写 README，执行全流程` | 按创建、审阅、优化执行；已有 README 时跳过创建。 |

静态 SVG 是视觉优化的默认输出。只有明确同意，才调用生图工具或制作 GIF。

<p align="right">(<a href="#top">back to top</a>)</p>

<a name="getting-started"></a>

## 快速开始

### 前提条件

需要能加载 [Agent Skills](https://agentskills.io/) 的工具。

- 扫描仓库和运行机械检查需要 Python 3。
- 渲染架构图和流程图需要 Node.js 18+，无需运行 `npm install`。
- GIF 是可选产物，另需 Pillow、ffmpeg，以及 `rsvg-convert` 或 macOS 的 `sips`。

### 安装

在本仓库的 `main` 分支根目录，将整个 [技能目录](skills/readmex/SKILL.md)复制到宿主的技能目录。以 Cursor 的用户级首次安装为例：

```bash
mkdir -p "$HOME/.cursor/skills"
cp -R skills/readmex "$HOME/.cursor/skills/"
```

如果已安装，先确认宿主使用的实际目录，再替换整套技能，避免只更新入口而留下旧脚本。安装后回到**目标项目**，开始新对话。

<p align="right">(<a href="#top">back to top</a>)</p>

<a name="usage"></a>

## 使用方法

安装技能后，打开一个还没有 README 的项目，在支持技能的对话中发送：

```text
/readmex 快速写一份中文 README
```

预期结果：项目根目录出现 `README.md`，说明项目用途、前提条件和第一个可操作的用例。这条指令发给智能体，不是在终端运行。若宿主不提供斜杠命令，可用自然语言请它使用 `readmex` 技能。

> [!NOTE]
> 如果项目已有 README，快速创建会转入审阅。单独审阅先交记分卡，等你确认后才改正文。

<p align="right">(<a href="#top">back to top</a>)</p>

<a name="architecture-and-directory-structure"></a>

## 架构与目录结构

<a name="architecture"></a>

### 架构

readmex 运行在支持 Agent Skills 的宿主中，不是独立的 README 生成程序。宿主智能体读取[技能入口](skills/readmex/SKILL.md)，按请求选择工作流，并在目标仓库中写入结果。

- **工作流：** [创建](skills/readmex/pipelines/quick-create.md)直接读取仓库文件来起稿；[审阅](skills/readmex/pipelines/review.md)结合仓库清单、机械检查和源码证据给出记分卡；[优化](skills/readmex/pipelines/optimize.md)负责制作视觉素材。
- **辅助工具：** Python 脚本负责仓库扫描、README 检查和可选的 GIF 渲染。[Node.js 图表入口](skills/readmex/bin/render-diagram.mjs)根据 JSON 输入将任务交给架构图或流程图渲染器，生成 SVG。
- **输出：** README 和它引用的素材写入目标仓库，扫描结果、记分卡和预览保存在该仓库的本地 `.readmex/` 目录。

<a name="directory-structure"></a>

### 目录结构

本仓库的主要路径：

```text
.
├── README.md                  # 默认英文 README
├── README.zh-CN.md            # 简体中文 README
├── assets/readme/             # README 图片与动画
└── skills/readmex/
    ├── SKILL.md               # 技能入口与路由规则
    ├── pipelines/             # 创建、审阅和优化指引
    ├── references/            # 写作与渲染参考
    ├── scripts/               # 仓库扫描、检查和 GIF 渲染
    ├── bin/render-diagram.mjs # 图表命令入口
    ├── renderers/             # 架构图、流程图与共享渲染逻辑
    ├── schemas/               # 图表 JSON 模式
    └── examples/              # 图表输入示例
```

<p align="right">(<a href="#top">back to top</a>)</p>

<a name="documentation"></a>

## 文档与反馈

[技能说明](skills/readmex/SKILL.md) · [审阅标准](skills/readmex/references/review-scorecard.md) · [图表编写指南](skills/readmex/references/renderer-authoring.md)

<p align="right">(<a href="#top">back to top</a>)</p>

<a name="contributing"></a>

## 参与贡献

欢迎从 [GitHub Issues](https://github.com/aibox22/readmeX/issues) 报告问题或提出改进建议。技能问题请注明技能版本或提交号、宿主、使用的提示和复现步骤。

<p align="right">(<a href="#top">back to top</a>)</p>

<a name="star-history"></a>

## Star 曲线

[![readmeX 的 GitHub Star 增长曲线](https://api.star-history.com/svg?repos=aibox22/readmeX&type=Date)](https://www.star-history.com/#aibox22/readmeX&Date)

<p align="right">(<a href="#top">back to top</a>)</p>

<a name="license"></a>

## 许可

[MIT 许可证](LICENSE.txt) · [第三方许可通知](skills/readmex/THIRD_PARTY_NOTICES)

<p align="right">(<a href="#top">back to top</a>)</p>
