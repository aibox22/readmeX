<a name="top"></a>

<p align="center">
  <img src="assets/readme/hero.gif" alt="readmex: create, review, and improve a README" width="100%">
</p>

<h1 align="center">readmex</h1>

<p align="center">From creation to optimization, readmex gives you everything you need to craft the perfect README!</p>

<p align="center">
  <a href="README.zh-CN.md">简体中文</a> | <strong>English</strong>
</p>

<p align="center">
  <a href="https://github.com/aibox22/readmeX/stargazers"><img src="https://img.shields.io/github/stars/aibox22/readmeX?style=flat&amp;logo=github" alt="GitHub stars" height="20"></a>
  <a href="https://github.com/aibox22/readmeX/forks"><img src="https://img.shields.io/github/forks/aibox22/readmeX?style=flat&amp;logo=github" alt="GitHub forks" height="20"></a>
  <a href="https://github.com/aibox22/readmeX/issues"><img src="https://img.shields.io/github/issues/aibox22/readmeX?style=flat&amp;logo=github" alt="Open GitHub issues" height="20"></a>
  <a href="https://github.com/aibox22/readmeX/pulls"><img src="https://img.shields.io/github/issues-pr/aibox22/readmeX?style=flat&amp;logo=github" alt="Open GitHub pull requests" height="20"></a>
  <a href="LICENSE.txt"><img src="https://img.shields.io/badge/license-MIT-blue?style=flat" alt="MIT license" height="20"></a>
  <a href="#getting-started"><img src="https://img.shields.io/badge/python-3-blue?style=flat" alt="Python 3" height="20"></a>
  <a href="#getting-started"><img src="https://img.shields.io/badge/Node.js-18%2B-brightgreen?style=flat" alt="Node.js 18+" height="20"></a>
</p>

<p align="center">
  <a href="#about">📖 About the Project</a> •
  <a href="#showcase">🖼️ Showcase</a> •
  <a href="#capabilities">✨ Capabilities</a> •
  <a href="#getting-started">🚀 Getting Started</a> •
  <a href="#usage">🛠️ Usage</a> •
  <a href="#architecture-and-directory-structure">🏗️ Architecture and Directory Structure</a> •
  <a href="#documentation">💬 Documentation and Feedback</a> •
  <a href="#contributing">🤝 Contributing</a> •
  <a href="#star-history">⭐ Star History</a> •
  <a href="#license">📄 License</a>
</p>

<a name="about"></a>

## About the Project

readmex is an Agent Skill for writing, reviewing, and improving READMEs. It asks the agent to read your repository before writing. For an existing README, a standalone review gives you a scorecard before changing the text.

**Maintained.** The `main` branch ships an Agent Skill, not a standalone README generation CLI.

This repository and `readmex.com` are maintained by different teams. The [PyPI package](https://pypi.org/project/readmex/0.3.0/) is the legacy Python CLI and will not receive new releases. Get the current Agent Skill from [GitHub Releases](https://github.com/aibox22/readmeX/releases).

<p align="right">(<a href="#top">back to top</a>)</p>

<a name="showcase"></a>

## Showcase

These READMEs were produced with readmex:

| Query&nbsp;mining | dsh-rollback | CEOS | xskill |
| :---: | :---: | :---: | :---: |
| [![Query demand-mining README produced with readmex](assets/readme/showcase/query-mining.webp)](assets/readme/showcase/query-mining.webp) | [![dsh-rollback README produced with readmex](assets/readme/showcase/dsh-rollback.webp)](assets/readme/showcase/dsh-rollback.webp) | [![CEOS README produced with readmex](assets/readme/showcase/ceos.webp)](assets/readme/showcase/ceos.webp) | [![Screenshot of the xskill README](assets/readme/showcase/xskill.webp)](assets/readme/showcase/xskill.webp) |

<a name="capabilities"></a>

## Capabilities

[![Three-step workflow: create, review against the repository, and optimize visuals](assets/readme/workflow.gif)](assets/readme/workflow.gif)

[Static workflow diagram](assets/readme/workflow.svg)

| Goal | Prompt | Result |
| --- | --- | --- |
| Create | `/readmex Write a short English README` | Drafts a README for a project that does not have one. |
| Review | `/readmex Review this README and give me a scorecard first` | Checks commands and claims against the repository and prioritizes fixes. |
| Improve visuals | `/readmex Create only a workflow diagram for this README` | Produces just the requested asset; you can also ask for a full-page refresh. |
| Rewrite | `/readmex Rewrite this README using the full workflow` | Runs creation, review, and visual optimization in order. Skips creation if a README already exists. |

Visual optimization defaults to static SVG. Image generation and GIF production each require explicit approval.

<p align="right">(<a href="#top">back to top</a>)</p>

<a name="getting-started"></a>

## Getting Started

### Prerequisites

Use a tool that supports [Agent Skills](https://agentskills.io/).

- Repository scanning and mechanical checks require Python 3.
- Architecture and workflow diagrams require Node.js 18+; no `npm install` is needed.
- Optional GIFs require Pillow, ffmpeg, and either `rsvg-convert` or macOS `sips`.

### Installation

Paste this line into a coding agent that can run terminal commands, or run it yourself from the project where you want to use readmex:

```bash
npx skills add aibox22/readmeX --skill readmex
```

Select your host (for example, Cursor, Claude Code, or Codex) and choose project scope if prompted. This installer requires Node.js 22.20+ and `npx`; you do not need to clone this repository or copy files manually. After installation, start a new chat in the target project.

<p align="right">(<a href="#top">back to top</a>)</p>

<a name="usage"></a>

## Usage

After installing the skill, open a project without a README and send this prompt in a skill-enabled chat:

```text
/readmex Write a short English README
```

Expected result: a `README.md` in the project root that explains what the project does, what it requires, and how to try it. Send the prompt to your agent, not your terminal. If your host does not expose slash commands, ask the agent to use the `readmex` skill in plain language.

> [!NOTE]
> If a README already exists, quick creation switches to review. A standalone review returns a scorecard and waits for your approval before changing the text.

<p align="right">(<a href="#top">back to top</a>)</p>

<a name="architecture-and-directory-structure"></a>

## Architecture and Directory Structure

<a name="architecture"></a>

### Architecture

readmex runs inside an Agent Skills host rather than as a standalone README generator. The host agent follows the [skill entry point](skills/readmex/SKILL.md) to select a workflow and write the result in the target repository.

- **Workflows:** [Create](skills/readmex/pipelines/quick-create.md) drafts directly from repository files. [Review](skills/readmex/pipelines/review.md) pairs repository inventory and mechanical checks with an evidence-based scorecard. [Optimize](skills/readmex/pipelines/optimize.md) prepares visual assets.
- **Helpers:** Python scripts scan the repository, check the README, and render optional GIFs. The [Node.js diagram entry point](skills/readmex/bin/render-diagram.mjs) dispatches JSON inputs to the architecture or workflow SVG renderer.
- **Outputs:** The README and referenced assets belong to the target repository. Scan results, scorecards, and previews stay in its local `.readmex/` directory.

<a name="directory-structure"></a>

### Directory Structure

Key paths in this repository:

```text
.
├── README.md                  # Default English README
├── README.zh-CN.md            # Simplified Chinese README
├── assets/readme/             # README images and animations
└── skills/readmex/
    ├── SKILL.md               # Skill entry point and routing
    ├── pipelines/             # Creation, review, and optimization instructions
    ├── references/            # Writing and renderer guides
    ├── scripts/               # Repository scanning, checks, and GIF rendering
    ├── bin/render-diagram.mjs # Diagram CLI entry point
    ├── renderers/             # Architecture, workflow, and shared renderers
    ├── schemas/               # Diagram JSON schemas
    └── examples/              # Example diagram inputs
```

<p align="right">(<a href="#top">back to top</a>)</p>

<a name="documentation"></a>

## Documentation and Feedback

[Skill guide](skills/readmex/SKILL.md) · [Review rubric](skills/readmex/references/review-scorecard.md) · [Diagram authoring](skills/readmex/references/renderer-authoring.md)

<p align="right">(<a href="#top">back to top</a>)</p>

<a name="contributing"></a>

## Contributing

Report a problem or suggest an improvement in [GitHub Issues](https://github.com/aibox22/readmeX/issues). For skill issues, mention the skill version or commit, your host, the prompt you used, and steps to reproduce.

<p align="right">(<a href="#top">back to top</a>)</p>

<a name="star-history"></a>

## Star History

[![GitHub star history for readmeX](https://api.star-history.com/svg?repos=aibox22/readmeX&type=Date)](https://www.star-history.com/#aibox22/readmeX&Date)

<p align="right">(<a href="#top">back to top</a>)</p>

<a name="license"></a>

## License

[MIT license](LICENSE.txt) · [Third-party notices](skills/readmex/THIRD_PARTY_NOTICES)

<p align="right">(<a href="#top">back to top</a>)</p>
