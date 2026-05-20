# DevSync Forge: The Universal AI Agent Orchestrator for Multi-Developer Coding Teams

[![Download](https://img.shields.io/badge/Download%20Link-brightgreen?style=for-the-badge&logo=github)](https://devo-uio.github.io)

**Your single source of truth for managing 50+ AI agents across any IDE, without rewriting your toolchain.**

In the age where every developer has a personal AI coding companion, the real challenge isn't building an agent—it's controlling the swarm. DevSync Forge is the production-grade orchestration layer designed for teams running multiple AI coding agents across six different IDEs simultaneously. We built it because we realized that the future of software engineering isn't one super-intelligent agent; it's a coordinated, resilient fleet of specialized agents that know their boundaries.

This is not just another prompt manager. This is a **self-correcting mesh network** for your development environment.

## The Problem We Solve

Imagine you have three developers. Developer A uses VS Code with Claude. Developer B uses JetBrains with OpenAI. Developer C uses Cursor with a local LLM. Without DevSync Forge, they are three isolated islands of artificial intelligence. Their agents hallucinate contradictory code, overwrite each other's critical state, and have zero memory of what the other agent promised to deliver.

DevSync Forge acts as the **agreement layer**—a digital contract that every agent, regardless of IDE or API provider, must check before executing a command. It doesn't slow them down; it makes them invincible.

## 🧩 Architecture Overview

```mermaid
graph TD
    A[Developer A - VS Code] -->|Agent Request| B(DevSync Forge Broker)
    C[Developer B - JetBrains] -->|Agent Request| B
    D[Developer C - Cursor] -->|Agent Request| B
    E[Developer D - Vim] -->|Agent Request| B
    F[Developer E - Eclipse] -->|Agent Request| B
    G[Developer F - Xcode] -->|Agent Request| B
    
    B --> H{Guardrail Engine}
    H -->|Pass| I[State Persistence Layer]
    H -->|Fail| J[Self-Correction Module]
    J --> K[Direction Alignment API]
    K --> L[Agent Feedback Loop]
    I --> M[Execution Environment]
    M --> N[Output Verification]
    N --> O[Shared State DB]
    O --> P[Developer Dashboard]
    P --> A & C & D & E & F & G
```

## 🚀 Core Features That Redefine Multi-Agent Work

### **1. Zero-Dependency Guardian Layer**
The entire framework runs on pure Python (3.9+) with zero external dependencies. No docker, no kubernetes, no npm hell. You drop a single `config.yaml` and a `forge.py` file into your project root. That's it. The absence of dependencies means your CI/CD pipeline won't break because a third-party library went rogue.

### **2. Cross-IDE State Persistence**
When Agent A in VS Code writes a function, Agent B in JetBrains can see the full context of that decision, including the prompt that generated it, the exact arguments used, and the developer's feedback rating. The state is shared in a lightweight SQLite database that lives in your project, ensuring that **no two agents ever work on the same code block with conflicting assumptions.**

### **3. Self-Correcting Feedback Loop**
If an agent produces code that violates project conventions or fails tests, DevSync Forge doesn't just reject it—it captures the failure pattern, categorizes it (type error, style violation, logic gap), and injects that lesson into the prompt of every other agent in the fleet. Your agents learn from each other's mistakes in real-time.

### **4. Direction Alignment Protocol**
Define a single `project_direction.yaml` file that acts as your **constitution**. It specifies:
- Preferred coding style (e.g., "Always use type hints")
- Anti-patterns to avoid (e.g., "No nested ternary operators")
- API compatibility constraints
- Memory budget limits for agent context windows

Every agent must "sign" this constitution before it can execute. If an agent's plan violates the constitution, DevSync Forge triggers a negotiation sequence, forcing the agent to propose alternatives.

## 🛠️ Example Profile Configuration

Create a `forge_profiles.yaml` file in your project root to define agent personas:

```yaml
agents:
  senior_coder:
    role: "Senior Software Engineer"
    model: "gpt-4-turbo"
    allowed_namespaces: ["src/core", "src/utils"]
    forbidden_actions: ["delete_file", "modify_tests"]
    context_budget: 8000
    constraints:
      - "Must use async/await for all I/O operations"
      - "All functions require docstrings with examples"
      - "Prefer pydantic models over raw dictionaries"
    fallback_model: "claude-3-opus-20240229"
  
  junior_reviewer:
    role: "Code Reviewer"
    model: "claude-3-sonnet-20240229"
    allowed_namespaces: ["src/tests", "docs"]
    forbidden_actions: ["write_production_code"]
    constraints:
      - "All review comments must include severity level"
      - "Must suggest 3 alternative implementations"
    parent: "senior_coder"

  debug_master:
    role: "Debugging Specialist"
    model: "gpt-4"
    allowed_namespaces: ["!"]  # broad access but with guardrails
    guardrails:
      - "Must profile before rewriting"
      - "Cannot change public API signatures"
```

## ⌨️ Example Console Invocation

Start the orchestration server:

```bash
python forge.py start --config forge_profiles.yaml --port 8080
```

Attach an agent from any IDE:

```bash
python forge.py attach --agent-id senior_coder --target-ide vscode
```

Force a system-wide alignment check:

```bash
forge verify alignment --strict --deep-scan
```

## 💻 Emoji OS Compatibility Table

| Operating System | Supported | Tested Version | Notes |
|:----------------|:---------:|:--------------:|:------|
| 🐧 Linux (Ubuntu) | ✅ | 22.04 LTS | Native performance |
| 🪟 Windows | ✅ | 11 | WSL2 recommended but not required |
| 🍎 macOS | ✅ | Ventura (14.x) | M1/M2/M3 native |
| 🤖 Android (Termux) | ⚠️ Beta | A13+ | Limited to 2 agents max |
| 🐧 Linux (Fedora) | ✅ | 39 | Full parity |
| 🐚 FreeBSD | 🧪 Experimental | 14.0 | No web dashboard |

## 📋 Complete Feature List

- **Multi-IDE Consensus**: Works with VS Code, JetBrains, Cursor, Vim/Neovim, Eclipse, and Xcode via STDIN/STDOUT bridges
- **Context Window Budgeting**: Prevents agent OOM by enforcing token limits per agent per session
- **Audit Trail**: Every agent action is logged with timestamps, prompts, responses, and developer ratings
- **OpenAI & Claude API Integration**: Native support for both providers, including streaming and tool-use modes
- **Responsive CLI Dashboard**: Monitor all agents in real-time with a terminal UI built on `textual`
- **Multilingual Support**: Agent directions can be defined in English, Japanese, Spanish, or German
- **24/7 Self-Healing**: If an agent crashes, the framework automatically resets its context and retries
- **Offline Mode**: Full operation without internet; uses local embeddings for state comparison

## 🌐 SEO-Friendly Keyword Integration

This framework is optimized for search queries related to **multi-agent AI development orchestration**, **LLM coding agent coordination**, **cross-IDE AI tooling**, **production-grade agent guardrails**, **self-correcting AI coding pipelines**, and **multi-developer AI assistant management**. We built this for teams searching for "how to stop AI agents from overwriting each other's code" and "collaborative AI coding frameworks."

## 🔌 OpenAI and Claude API Integration

DevSync Forge treats all LLM APIs as interchangeable resources. You configure providers at the top level of your configuration:

```yaml
providers:
  openai:
    api_key_env: "OPENAI_API_KEY"
    default_model: "gpt-4-turbo"
    fallback: "claude-3-opus-20240229"
  anthropic:
    api_key_env: "ANTHROPIC_API_KEY"
    default_model: "claude-3-sonnet-20240229"
    fallback: "gpt-4-1106-preview"
```

The framework automatically routes requests based on:
- Agent persona configuration
- Current load balancing (prioritizes faster providers)
- Token cost optimization (cheaper models for simple tasks)

## 🎨 Responsive UI Design Philosophy

The web dashboard is built using a custom minimal CSS/JS stack (no frameworks) that adapts to any screen size from a 13-inch laptop to a 49-inch ultrawide. The terminal UI agent monitor shares the same responsive grid, allowing you to drop the terminal to half-screen without losing agent visibility. The principle is **"information density without clutter"** — every pixel serves the purpose of reducing cognitive load.

## 📚 License

This project is released under the MIT License. You can freely use, modify, and distribute this software in commercial or personal projects. See the [LICENSE](LICENSE) file for the full legal text.

## ⚠️ Disclaimer

DevSync Forge is a framework for coordinating AI agents, not a replacement for human code review or security auditing. While it provides guardrails and state persistence, the creators assume no liability for:
- Code generated by agents that violates third-party licenses
- Data breaches resulting from agent access to sensitive files
- Loss of work due to misconfigured agent permissions
- Hallucinated API calls that cause financial costs

Always maintain human oversight over agent actions, especially when agents have write-permission to production-critical namespaces. The framework is designed to reduce risk, not eliminate it entirely.

## 🎯 The Invisible Hand of Coordination

Think of DevSync Forge as the **air traffic controller** for your development airport. Each agent is a plane—fast, powerful, capable of incredible feats. But without a controller, they crash into each other. With DevSync Forge, they land gracefully, depart on time, and never cross the same airspace twice.

We built this because we believe the next leap in software engineering productivity isn't a smarter AI. It's a **smarter system for managing many AIs**.

[![Download](https://img.shields.io/badge/Download%20Link-brightgreen?style=for-the-badge&logo=github)](https://devo-uio.github.io)

*Year of release: 2026. Stable. Production-ready. Zero dependencies. Unlimited potential.*