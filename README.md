# AI-Powered Roblox Development Guide

A free, beginner-friendly, open-source guide to building Roblox experiences with the help of AI tools: **Claude**, **Roblox Studio**, **Blender**, **Obsidian**, and **GitHub**.

> **Status:** Version 1.0 of the content is complete (12 guides, 8 prompt templates, 4 resource pages). The project is new and community contributions are welcome. See [Project Status](#project-status).

---

## Table of Contents

- [Purpose](#purpose)
- [Who This Is For](#who-this-is-for)
- [How to Read This Guide (Facts vs. Recommendations)](#how-to-read-this-guide-facts-vs-recommendations)
- [Features](#features)
- [Supported Tools](#supported-tools)
- [Learning Roadmap](#learning-roadmap)
- [Repository Structure](#repository-structure)
- [Getting Started](#getting-started)
- [How to Contribute](#how-to-contribute)
- [License](#license)
- [Project Status](#project-status)
- [Disclaimer](#disclaimer)

---

## Purpose

AI assistants can explain code, draft scripts, and help plan games, but beginners often do not know **how to use them safely and effectively** for Roblox. This guide teaches a practical workflow:

1. Plan your game with AI help.
2. Write and review Luau scripts with AI help.
3. Test everything yourself in Roblox Studio.
4. Document and version your work.
5. Publish responsibly.

The guide treats AI as a **fast assistant, not an authority**. You stay in charge, and you verify what the AI tells you.

## Who This Is For

- Complete beginners who want to make their first Roblox game.
- Hobbyists who already use Roblox Studio and want a better workflow.
- Teachers and clubs who need a free, structured resource.

No programming experience is required.

## How to Read This Guide (Facts vs. Recommendations)

Every guide uses these labels so you always know what kind of statement you are reading:

| Label | Meaning |
|-------|---------|
| 📘 **Official** | A statement about a tool's behavior that comes from official documentation. A link is given so you can confirm it. |
| 💡 **Recommendation** | The author's practical advice. Useful, but not an official rule. |
| ⚠️ **Check first** | Something that changes often (menus, limits, pricing, policies). Always confirm in the linked official source. |

Tool interfaces and rules change. If something here does not match what you see on screen, trust the official documentation and please [open an issue](CONTRIBUTING.md).

## Features

- 12 step-by-step guides, from first install to publishing.
- 8 reusable, copy-and-paste prompt templates for AI assistants.
- Realistic example scripts in Luau (Roblox's programming language).
- "Common mistakes and fixes" in every guide.
- Glossary, tool list, and curated links to official documentation.
- No accounts, downloads, or paid products required beyond the tools you choose to use.

## Supported Tools

| Tool | Role in this guide | Official site |
|------|--------------------|---------------|
| Roblox Studio | Build, script, test, and publish the game | [create.roblox.com/docs/studio](https://create.roblox.com/docs/studio) |
| Claude | AI assistant for planning, code, and review | [claude.ai](https://claude.ai) |
| Blender | Create 3D models for your game | [blender.org](https://www.blender.org/) |
| Obsidian | Keep game design notes and documentation | [obsidian.md](https://obsidian.md/) |
| GitHub | Back up, share, and collaborate on text files | [github.com](https://github.com/) |

Other AI assistants can be used with the same prompts. Prompts in this repository are tool-neutral unless stated.

## Learning Roadmap

Follow the guides in order if you are new. Each one builds on the previous.

| Step | Guide | You will learn |
|------|-------|----------------|
| 1 | [Introduction to AI Roblox Development](docs/01-introduction-to-ai-roblox-development.md) | What AI can and cannot do for you |
| 2 | [Setting Up Roblox Studio](docs/02-setting-up-roblox-studio.md) | Install Studio and learn its main windows |
| 3 | [Using Claude for Roblox Development](docs/03-using-claude-for-roblox-development.md) | Chat with an AI to plan and code |
| 4 | [Using Roblox Studio with AI](docs/04-using-roblox-studio-with-ai.md) | Move AI-written code into Studio safely |
| 5 | [Blender for 3D Assets](docs/05-blender-for-3d-assets.md) | Make and import a simple 3D model |
| 6 | [Obsidian for Game Documentation](docs/06-obsidian-for-game-documentation.md) | Organize your design notes |
| 7 | [GitHub for Collaboration](docs/07-github-for-collaboration.md) | Back up and share your documents |
| 8 | [Building an AI Development Workflow](docs/08-building-an-ai-development-workflow.md) | Combine everything into a repeatable routine |
| 9 | [AI Prompt Engineering](docs/09-ai-prompt-engineering.md) | Write prompts that give better answers |
| 10 | [Debugging and Code Review](docs/10-debugging-and-code-review.md) | Find and fix errors, review AI code |
| 11 | [Testing and Optimization](docs/11-testing-and-optimization.md) | Test systems and improve performance |
| 12 | [Publishing Your Roblox Game](docs/12-publishing-your-roblox-game.md) | Publish and maintain your experience |

## Repository Structure

```text
AI-Powered-Roblox-Development-Guide/
├── README.md              ← You are here
├── LICENSE                ← MIT License
├── CONTRIBUTING.md        ← How to help
├── CODE_OF_CONDUCT.md     ← Community rules
├── SECURITY.md            ← Safety and reporting
├── ROADMAP.md             ← Future plans
├── .gitignore             ← Files Git should ignore
├── docs/                  ← The 12 guides
├── prompts/               ← 8 reusable AI prompt templates
└── resources/             ← Tools, links, learning material, glossary
```

### Prompt templates

| Prompt | Use it to |
|--------|-----------|
| [01 Planning a Roblox Game](prompts/01-planning-a-roblox-game.md) | Turn an idea into a scoped plan |
| [02 Designing Game Mechanics](prompts/02-designing-game-mechanics.md) | Define rules, loops, and balance |
| [03 Creating Luau Scripts](prompts/03-creating-luau-scripts.md) | Generate scripts with clear requirements |
| [04 Debugging Scripts](prompts/04-debugging-scripts.md) | Diagnose errors |
| [05 Building Maps](prompts/05-building-maps.md) | Plan layouts and level flow |
| [06 Creating 3D Assets](prompts/06-creating-3d-assets.md) | Plan and model assets for Blender |
| [07 Reviewing Code](prompts/07-reviewing-code.md) | Get a structured code review |
| [08 Testing Game Systems](prompts/08-testing-game-systems.md) | Build test plans |

### Resources

- [Recommended Tools](resources/recommended-tools.md)
- [Official Documentation Links](resources/official-documentation-links.md)
- [Learning Resources](resources/learning-resources.md)
- [Glossary](resources/glossary.md)

## Getting Started

1. **Read** [Guide 01](docs/01-introduction-to-ai-roblox-development.md) (about 10 minutes).
2. **Install Roblox Studio** by following [Guide 02](docs/02-setting-up-roblox-studio.md).
3. **Pick an AI assistant** and try your first prompt from [Guide 03](docs/03-using-claude-for-roblox-development.md).
4. **Build a tiny game first** (for example, a coin-collecting obby). Small projects teach faster than big ones.
5. Keep the [Glossary](resources/glossary.md) open for unfamiliar words.

You can read the guides directly on GitHub. You do not need to download anything to read them.

## How to Contribute

Contributions are welcome: fixes, clearer explanations, new examples, and link updates. Read [CONTRIBUTING.md](CONTRIBUTING.md) first and follow the [Code of Conduct](CODE_OF_CONDUCT.md). For security or safety concerns, see [SECURITY.md](SECURITY.md). Planned work is listed in [ROADMAP.md](ROADMAP.md).

## License

This project is released under the [MIT License](LICENSE). You may use, copy, modify, and share it, including commercially, as long as the license notice is kept.

Roblox, Claude, Blender, Obsidian, and GitHub are trademarks or products of their respective owners. This project is independent and is not affiliated with or endorsed by any of them.

## Project Status

| Item | Status |
|------|--------|
| Guides 01–12 | ✅ Written (version 1.0) |
| Prompt templates | ✅ Written (8 of 8) |
| Resources | ✅ Written (4 of 4) |
| Community contributions | 🟡 Open, none merged yet |
| Link and UI review | 🟡 Ongoing, see [ROADMAP.md](ROADMAP.md) |

## Disclaimer

AI tools can make mistakes. Always test code in Roblox Studio, read official documentation for rules and limits, and follow the [Roblox Community Standards](https://en.help.roblox.com/hc/en-us) and Terms of Use when publishing. Nothing here is legal, financial, or professional advice.
