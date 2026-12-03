<p align="center">
  <img src="assets/readme/hero.gif" alt="readmex: create, review, and improve a README" width="100%">
</p>

<h1 align="center">readmex</h1>

<p align="center">Create, review, and improve READMEs from repository evidence.</p>

<p align="center">
  <a href="README.md">简体中文</a> | <strong>English</strong>
</p>

<p align="center">
  <a href="https://github.com/aibox22/readmeX/stargazers"><img src="https://img.shields.io/github/stars/aibox22/readmeX?style=flat&amp;logo=github" alt="GitHub stars" height="20"></a>
  <a href="https://github.com/aibox22/readmeX/forks"><img src="https://img.shields.io/github/forks/aibox22/readmeX?style=flat&amp;logo=github" alt="GitHub forks" height="20"></a>
  <a href="https://github.com/aibox22/readmeX/issues"><img src="https://img.shields.io/github/issues/aibox22/readmeX?style=flat&amp;logo=github" alt="Open GitHub issues" height="20"></a>
  <br>
  <a href="https://github.com/aibox22/readmeX/pulls"><img src="https://img.shields.io/github/issues-pr/aibox22/readmeX?style=flat&amp;logo=github" alt="Open GitHub pull requests" height="20"></a>
</p>

<p align="center">
  <a href="#showcase">Showcase</a> •
  <a href="#capabilities">Capabilities</a> •
  <a href="#getting-started">Quick Start</a> •
  <a href="#documentation">Documentation and Feedback</a>
</p>

<a name="about"></a>

## About the Project

readmex is an Agent Skill for writing, reviewing, and improving READMEs. It asks the agent to read your repository before writing. For an existing README, a standalone review gives you a scorecard before changing the text.

**Maintained.** The `skill` branch ships an Agent Skill, not a standalone README generation CLI.

<a name="showcase"></a>

## Showcase

| README overview | Create → Review → Optimize |
| --- | --- |
| [![Static readmex preview](assets/readme/hero.png)](assets/readme/hero.png) | [![Animated readmex workflow](assets/readme/workflow.gif)](assets/readme/workflow.gif) |
| [Static hero](assets/readme/hero.svg) · [Composited hero](assets/readme/hero.png) | [Static workflow diagram](assets/readme/workflow.svg) |

<a name="capabilities"></a>

## Capabilities

| Goal | Prompt | Result |
| --- | --- | --- |
| Create | `/readmex Write a short English README` | Drafts a README for a project that does not have one. |
| Review | `/readmex Review this README and give me a scorecard first` | Checks commands and claims against the repository and prioritizes fixes. |
| Improve visuals | `/readmex Create only a workflow diagram for this README` | Produces just the requested asset; you can also ask for a full-page refresh. |
| Rewrite | `/readmex Rewrite this README using the full workflow` | Runs creation, review, and visual optimization in order. Skips creation if a README already exists. |

Visual optimization defaults to static SVG. Image generation and GIF production each require explicit approval.

<a name="getting-started"></a>

## Getting Started

### Prerequisites

Use a tool that supports [Agent Skills](https://agentskills.io/).

- Repository scanning and mechanical checks require Python 3.
- Architecture and workflow diagrams require Node.js 18+; no `npm install` is needed.
- Optional GIFs require Pillow, ffmpeg, and either `rsvg-convert` or macOS `sips`.

### Installation

From the root of this repository’s `skill` branch, copy the entire [skill directory](skills/readmex/SKILL.md) into your host’s skills directory. For a first-time user-level install in Cursor:

```bash
mkdir -p "$HOME/.cursor/skills"
cp -R skills/readmex "$HOME/.cursor/skills/"
```

When upgrading, check which directory your host actually loads and replace the whole skill rather than updating just its entry file. Then open your **target project** and start a new chat.

<a name="usage"></a>

## Usage

After installing the skill, open a project without a README and send this prompt in a skill-enabled chat:

```text
/readmex Write a short English README
```

Expected result: a `README.md` in the project root that explains what the project does, what it requires, and how to try it. Send the prompt to your agent, not your terminal. If your host does not expose slash commands, ask the agent to use the `readmex` skill in plain language.

> [!NOTE]
> If a README already exists, quick creation switches to review. A standalone review returns a scorecard and waits for your approval before changing the text.

<a name="documentation"></a>

## Documentation and Feedback

[Skill guide](skills/readmex/SKILL.md) · [Review rubric](skills/readmex/references/review-scorecard.md) · [Diagram authoring](skills/readmex/references/renderer-authoring.md)

<a name="contributing"></a>

## Contributing

Report a problem or suggest an improvement in [GitHub Issues](https://github.com/aibox22/readmeX/issues). For skill issues, mention the `skill` branch, your host, the prompt you used, and steps to reproduce.

<a name="license"></a>

## License

[MIT license](LICENSE.txt) · [Third-party notices](skills/readmex/THIRD_PARTY_NOTICES)

<a name="acknowledgments"></a>

## Acknowledgments

The section structure follows [Best-README-Template](https://github.com/othneildrew/Best-README-Template). The header layout follows [GitHub Readme Stats](https://github.com/anuraghazra/github-readme-stats), with live badges from [Shields.io](https://shields.io/).

## Star History

[![GitHub star history for readmeX](https://api.star-history.com/svg?repos=aibox22/readmeX&type=Date)](https://www.star-history.com/#aibox22/readmeX&Date)
