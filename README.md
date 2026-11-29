# Vibe Island

**Dynamic Island for your AI agents — a macOS notch panel for 31 AI coding agents: Claude Code, Codex, Gemini CLI, Cursor, and more.**

[![Website](https://img.shields.io/badge/Website-vibeisland.app-blue?style=flat-square&logo=google-chrome&logoColor=white)](https://vibeisland.app)
[![Homebrew](https://img.shields.io/badge/Homebrew-Install-orange?style=flat-square&logo=homebrew&logoColor=white)](https://formulae.brew.sh/cask/vibe-island)
[![Discussions](https://img.shields.io/github/discussions/vibeislandapp/vibe-island?style=flat-square&logo=github)](https://github.com/vibeislandapp/vibe-island/discussions)
[![Stars](https://img.shields.io/github/stars/vibeislandapp/vibe-island?style=flat-square&logo=github)](https://github.com/vibeislandapp/vibe-island/stargazers)
[![Discord](https://img.shields.io/badge/Discord-Join-5865F2?style=flat-square&logo=discord&logoColor=white)](https://discord.gg/2GmjPVtc3d)

[![Vibe Island — macOS notch panel for AI coding agents (video demo)](https://vibeisland.app/images/og.jpg)](https://www.youtube.com/watch?v=_nh_OE5aSwI)

▶ **[Watch the demo on YouTube](https://www.youtube.com/watch?v=_nh_OE5aSwI)** — Vibe Island monitoring Claude Code, Codex & more in the Mac notch

Vibe Island turns the MacBook notch into a real-time control surface for AI coding agents. See what every session is doing at a glance, approve permission requests without switching windows, answer agent questions with one click, and jump straight back to the exact terminal tab or IDE window that needs you.

## Install

Download the latest release from **[vibeisland.app](https://vibeisland.app)**, or install with Homebrew:

```
brew install --cask vibe-island
```

Also on the [Mac App Store](https://apps.apple.com/us/app/id6818366218) as "Vibe Island: AI Agent Monitor". Every edition starts with a free trial; licenses do not carry over between the direct and App Store editions.

---

## Why Vibe Island

- **Live session status** — every running agent visible in the notch: working, waiting for input, needs approval, done
- **Approve from the notch** — permission requests pop up as cards; allow or deny without hunting for the right terminal
- **Answer questions in one click** — when an agent asks you to choose, pick the option right in the panel
- **Precise jump-back** — click a notification and land on the exact terminal tab, split pane, or IDE window that asked
- **Plan review** — read full Markdown plans and send feedback before an agent starts editing
- **Usage limits and alerts** — quota windows for Claude, Codex, Cursor, Grok, Antigravity, Kimi, GLM and MiniMax, with alerts before you run out, plus Claude and Codex reset cards
- **Background tasks** — see the background commands and local ports an agent started, open a port or stop a command in one click
- **Approvals survive restarts** — pending approvals, questions and plan reviews come back after Vibe Island updates or restarts
- **SSH Remote** — monitor agents running on remote servers (and in Docker / Podman for Mistral Vibe) from your Mac's notch
- **Desktop apps too** — Claude Desktop, the Codex app, Antigravity, Kimi Code and other agent apps, not just terminals
- **Custom agents (beta)** — connect your own agent with one command per event ([guide](https://vibeisland.app/docs/custom-agents/))
- **Zero config** — detected CLIs are set up automatically on first launch
- **Native Swift** — under 100 MB RAM, near-zero idle CPU, no Electron; Apple silicon and Intel; your agent conversations and code stay on your Mac

## Supported AI coding agents (31)

Claude Code · Codex · ZCode · Gemini CLI · Antigravity · Cursor · Trae · OpenCode · MiMoCode · Droid · Devin · Qoder · QoderWork · Qwen · QwenWork · Grok Build · Kimi Code · Kimi · DeepSeek (CodeWhale) · DeepSeek Harness · Mistral Vibe · Copilot · CodeBuddy · WorkBuddy · Doubao Work (Beta) · Kiro · Hermes · Amp · Pi Agent · Oh My Pi · Gajae Code

Doubao Work is not available in the Mac App Store edition.

## Supported terminals, IDEs & agent apps

**Terminals:** iTerm2 · Terminal.app · Ghostty · Warp · WezTerm · Kitty · Otty · tmux · Zellij · cmux, with exact tab and split-pane jump  
**IDEs:** VS Code · Cursor · Antigravity · Zed and more  
**Agent apps:** Codex and Claude desktop apps · T3 Code · Orca · Conductor, opened to the exact conversation

---

## This repository

This is the community home for Vibe Island: bug reports, feature requests, and discussions.

### Report a bug

[**Open a Bug Report →**](https://github.com/vibeislandapp/vibe-island/issues/new?template=bug_report.yml)

Include your Vibe Island version, macOS version, and the CLI tool you were using. Attach a diagnostic report if possible (Settings → About → Export Diagnostic Report).

### Request a feature

[**Open a Feature Request →**](https://github.com/vibeislandapp/vibe-island/issues/new?template=feature_request.yml)

Describe the problem you're solving, not just the solution you want.

### Ask a question

[**Start a Discussion →**](https://github.com/vibeislandapp/vibe-island/discussions)

For usage questions, troubleshooting, and general chat. Search existing discussions before posting.

## Community

| Channel | |
|---------|---|
| [Discord](https://discord.gg/2GmjPVtc3d) | Real-time chat, quick help |
| [X / Twitter](https://x.com/edwardluox) | Updates, announcements |
| Email | hi@vibeisland.app |

## FAQ

**How much does Vibe Island cost?**
One-time purchase with a free trial — no subscription. See [pricing](https://vibeisland.app/#pricing).

**Which macOS versions are supported?**
macOS 14 or later, on Apple silicon or Intel.

**Where can I see what changed in each release?**
The [changelog](https://vibeisland.app/changelog/) lists every shipped update.

## Links

- **Website**: [vibeisland.app](https://vibeisland.app)
- **Download**: [Latest release](https://vibeisland.app/#download)
- **Changelog**: [vibeisland.app/changelog](https://vibeisland.app/changelog/)
- **Announcements**: [Discussions → Announcements](https://github.com/vibeislandapp/vibe-island/discussions/categories/announcements)
