# 🤖 AI Tools for Coding

A comprehensive reference guide for AI-powered coding assistants and tools.

---

## Table of Contents

- [Claude Code](#claude-code)
- [GitHub Copilot](#github-copilot)
- [Antigravity](#antigravity)
- [Gemini CLI](#gemini-cli)
- [OpenCode](#opencode)
- [Cursor](#cursor)
- [Aider](#aider)
- [Windsurf](#windsurf)
- [OpenClaw](#openclaw)
- [Qwen Code](#qwen-code)
- [Quick Comparison](#quick-comparison)

---

## Claude Code

**Developer:** Anthropic  
**Type:** CLI / Agentic Coding Tool  
**Website:** [claude.ai/code](https://claude.ai/code)

### Overview
Claude Code is Anthropic's official command-line tool for agentic coding. It integrates directly into your terminal and can read, write, and execute code across your entire codebase.

### Key Features
- Full codebase context awareness
- Terminal-native — works inside your existing workflow
- Supports MCP (Model Context Protocol) for tool integrations
- Can run shell commands, edit files, and execute tests
- Multi-file edits in a single session

### Best For
- Large-scale refactoring
- Debugging complex issues
- Writing boilerplate and scaffolding
- Automated code review

### Installation
```bash
npm install -g @anthropic-ai/claude-code
claude-code
```

---

## GitHub Copilot

**Developer:** GitHub / Microsoft (powered by OpenAI)  
**Type:** IDE Extension  
**Website:** [github.com/features/copilot](https://github.com/features/copilot)

### Overview
GitHub Copilot is one of the most widely used AI coding assistants, integrated directly into editors like VS Code, JetBrains IDEs, Neovim, and more.

### Key Features
- Real-time inline code suggestions
- Copilot Chat for conversational help
- Context-aware completions based on open files
- Supports 40+ programming languages
- GitHub CLI integration

### Best For
- Day-to-day autocomplete
- Writing tests and documentation
- Learning new frameworks
- Quick snippets and boilerplate

### Installation
Install via your editor's extension marketplace (e.g., VS Code Extensions panel — search "GitHub Copilot").

---

## Antigravity

**Developer:** Antigravity AI  
**Type:** AI Coding Assistant / IDE Tool  
**Website:** [antigravity.dev](https://antigravity.dev)

### Overview
Antigravity is an AI-powered coding tool focused on helping developers build, debug, and ship code faster with an intelligent agent experience.

### Key Features
- Conversational coding agent
- Code generation and explanation
- Debugging assistance
- Context-aware suggestions

### Best For
- Exploratory coding
- Getting unstuck on bugs
- Rapid prototyping

---

## Gemini CLI

**Developer:** Google  
**Type:** CLI Tool  
**Website:** [ai.google.dev](https://ai.google.dev)

### Overview
Gemini CLI is Google's command-line interface for interacting with Gemini models. It allows developers to run AI prompts, generate code, and automate workflows from the terminal.

### Key Features
- Terminal-based Gemini access
- Code generation and explanation
- Supports Gemini 1.5 Pro / Flash models
- Multimodal input (text + images)
- Scriptable for automation

### Best For
- CLI-first developers
- Scripting and automation tasks
- Quick queries without opening an IDE

### Installation
```bash
pip install google-generativeai
# or use the official gcloud CLI
gcloud components install gemini
```

---

## OpenCode

**Developer:** Open Source Community  
**Type:** CLI / Agentic Coding Tool  
**Website:** [github.com/opencode-ai/opencode](https://github.com/opencode-ai/opencode)

### Overview
OpenCode is an open-source, terminal-based AI coding agent inspired by tools like Claude Code. It supports multiple LLM backends and is fully customizable.

### Key Features
- Open-source and self-hostable
- Supports multiple LLM providers (OpenAI, Anthropic, Ollama, etc.)
- TUI (Terminal User Interface) with a clean interactive experience
- File reading, editing, and command execution

### Best For
- Developers who want full control over their AI stack
- Self-hosted or offline setups
- Power users who want to customize behavior

### Installation
```bash
npm install -g opencode-ai
opencode
```

---

## Cursor

**Developer:** Anysphere  
**Type:** AI-First IDE  
**Website:** [cursor.com](https://cursor.com)

### Overview
Cursor is a fork of VS Code built ground-up with AI at its core. It goes beyond autocomplete — the entire editor is designed around AI-assisted development.

### Key Features
- AI-powered inline edits (`Ctrl+K`)
- Composer: multi-file AI editing agent
- Codebase chat with `@codebase` context
- `.cursorrules` for project-specific instructions
- Supports GPT-4, Claude, and other models
- VS Code extension compatibility

### Best For
- Developers wanting an AI-native full IDE
- Complex multi-file refactoring
- Teams with large codebases

### Installation
Download from [cursor.com](https://cursor.com) — available for macOS, Windows, and Linux.

---

## Aider

**Developer:** Paul Gauthier (Open Source)  
**Type:** CLI / Pair Programmer  
**Website:** [aider.chat](https://aider.chat)

### Overview
Aider is an open-source AI pair programmer that runs in the terminal. It connects to your Git repo and lets you chat with an AI to make changes directly to your code.

### Key Features
- Works with your existing Git repository
- Auto-commits changes with meaningful messages
- Supports GPT-4, Claude, Gemini, and local models (Ollama)
- Multi-file context and editing
- Voice mode support
- Linter and test integration

### Best For
- Git-first workflows
- Developers who love the terminal
- Open-source / self-hosted setups
- Complex refactors with full repo context

### Installation
```bash
pip install aider-chat
aider --model claude-3-5-sonnet-20241022
```

---

## Windsurf

**Developer:** Codeium  
**Type:** AI-First IDE  
**Website:** [codeium.com/windsurf](https://codeium.com/windsurf)

### Overview
Windsurf is an AI-first IDE by Codeium, featuring their "Cascade" agentic AI system. It combines deep codebase understanding with agentic workflows.

### Key Features
- Cascade: agentic AI that plans and executes multi-step tasks
- Real-time codebase indexing
- Inline completions and chat
- VS Code-compatible (familiar UI)
- Supports multiple LLM providers
- MCP tool integrations

### Best For
- Full IDE users who want powerful AI agents
- Multi-step coding tasks (build → debug → test)
- Developers migrating from VS Code

### Installation
Download from [codeium.com/windsurf](https://codeium.com/windsurf) — available for macOS, Windows, and Linux.

---

## OpenClaw

**Developer:** Open Source Community  
**Type:** AI Coding Agent / CLI  

### Overview
OpenClaw is an open-source AI coding agent focused on task automation and code generation, designed to integrate with various LLM backends.

### Key Features
- Open-source and extensible
- LLM-agnostic architecture
- CLI-based interaction
- Code generation and editing

### Best For
- Developers wanting a customizable open-source agent
- Experimentation and research
- Custom LLM integrations

---

## Qwen Code

**Developer:** Alibaba Cloud  
**Type:** CLI / Agentic Coding Tool  
**Website:** [qwen.aliyun.com](https://qwen.aliyun.com)

### Overview
Qwen Code is an AI coding tool powered by Alibaba's Qwen models. It is designed for coding tasks including generation, debugging, and explanation, and is particularly strong in multilingual support and Asian language codebases.

### Key Features
- Powered by Qwen 2.5 / Qwen-Coder models
- Strong multilingual code support
- CLI and API access
- Code generation, review, and explanation
- Optimized for both English and Chinese workflows

### Best For
- Developers working in multilingual environments
- Teams using Alibaba Cloud infrastructure
- Exploring non-OpenAI model alternatives

---

## Quick Comparison

| Tool | Type | Open Source | Offline/Self-host | Best Feature |
|---|---|---|---|---|
| **Claude Code** | CLI Agent | ❌ | ❌ | Deep agentic reasoning |
| **GitHub Copilot** | IDE Extension | ❌ | ❌ | Ubiquitous IDE integration |
| **Antigravity** | IDE Tool | ❌ | ❌ | Developer productivity focus |
| **Gemini CLI** | CLI | ❌ | ❌ | Google ecosystem + multimodal |
| **OpenCode** | CLI Agent | ✅ | ✅ | Multi-LLM, self-hostable |
| **Cursor** | Full IDE | ❌ | ❌ | AI-native IDE experience |
| **Aider** | CLI Agent | ✅ | ✅ | Git-native pair programming |
| **Windsurf** | Full IDE | ❌ | ❌ | Cascade multi-step agent |
| **OpenClaw** | CLI Agent | ✅ | ✅ | Open-source extensibility |
| **Qwen Code** | CLI/API | ✅ | ✅ | Multilingual & CJK support |

---

## Choosing the Right Tool

```
Are you looking for a full IDE?
├── Yes → Cursor or Windsurf
└── No
    ├── Do you prefer the terminal?
    │   ├── Yes → Claude Code, Aider, or OpenCode
    │   └── No → GitHub Copilot (extension)
    ├── Do you need open-source / self-hosted?
    │   ├── Yes → Aider, OpenCode, or Qwen Code
    │   └── No → Claude Code or GitHub Copilot
    └── Working in multilingual environments?
        └── Yes → Qwen Code
```

---

> **Tip:** Many developers use multiple tools together — for example, **Cursor** as their daily IDE and **Aider** or **Claude Code** in the terminal for larger refactoring tasks.

---

*Last updated: March 2026*