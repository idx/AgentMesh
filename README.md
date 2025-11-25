# AgentMesh

**AgentMesh** is an open-source starter template for safely integrating and coordinating multiple AI coding agents (Anthropic Claude, OpenAI Codex/Chat, Google Gemini) in a single project.

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

## 🎯 Goals

- **Safe multi-agent coordination**: Shared execution policies prevent destructive operations
- **Documentation-driven architecture**: Canonical guidance (docs/AI-AGENTS.md) + provider-specific entry points
- **Language-agnostic framework**: Works with any technology stack (Python, Node.js, Go, Rust, Java, etc.)
- **Repeatable workflows**: Examples demonstrate common AI-assisted development patterns

## 🚀 Quickstart

```bash
# Clone the repository
git clone https://github.com/idx/AgentMesh.git
cd AgentMesh

# Read the canonical guidance (start here!)
cat docs/AI-AGENTS.md

# Review execution policy (security-critical)
cat docs/EXEC_POLICY.md

# Review provider-specific entry points
cat CLAUDE.md    # For Anthropic Claude
cat AGENTS.md    # For OpenAI Codex/Chat
cat GEMINI.md    # For Google Gemini
```

## 🤖 Supported AI agents

| Agent | Entry point | Purpose |
|-------|-------------|---------|
| **Anthropic Claude** | [CLAUDE.md](CLAUDE.md) | Claude Code CLI/IDE integration |
| **OpenAI Codex/Chat** | [AGENTS.md](AGENTS.md) | OpenAI-powered coding assistants |
| **Google Gemini** | [GEMINI.md](GEMINI.md) | Google Code Assist & Gemini API |

All agents share the canonical documentation at [docs/AI-AGENTS.md](docs/AI-AGENTS.md).

## 📁 Project structure

```
AgentMesh/
├── docs/
│   ├── AI-AGENTS.md          # 📖 Canonical guide (single source of truth)
│   ├── EXEC_POLICY.md        # 🔒 Execution policy & security rules
│   ├── STYLE_GUIDE.md        # 🎨 Code style references
│   ├── CONTRIBUTE_GUIDE.md   # 🤝 Contribution guidelines
│   └── DETAILED_GUIDE.md     # 📚 In-depth documentation
│
├── CLAUDE.md                 # Claude-specific entry point
├── AGENTS.md                 # OpenAI-specific entry point
├── GEMINI.md                 # Gemini-specific entry point
├── LICENSE                   # MIT License
└── README.md                 # This file
```

### Planned additions

The following directories are planned for future implementation:

- **examples/** — Runnable workflow examples demonstrating multi-agent patterns
- **templates/** — Starter templates for multiple languages (Python, Node.js, Go, Rust, etc.)
- **scripts/** — Utility scripts for doc sync and policy verification

## 🔑 Key concepts

### 1. Multi-agent coordination model

AgentMesh demonstrates a **hub-and-spoke architecture** for AI agent collaboration:

```
                   docs/AI-AGENTS.md
                   (Canonical guide)
                          │
         ┌────────────────┼────────────────┐
         │                │                │
    CLAUDE.md        AGENTS.md        GEMINI.md
    (Claude)         (OpenAI)         (Gemini)
```

- **Canonical documentation**: Detailed guidance shared by all agents
- **Provider entry points**: Short summaries (200-400 words) optimized for each agent's context window
- **Execution policy**: Enforced security rules across all agents

### 2. Safety-first execution policy

All agents must comply with [docs/EXEC_POLICY.md](docs/EXEC_POLICY.md):

✅ **Allowed**:
- Running tests (`pytest`, `npm test`)
- Static analysis (linters, formatters)
- Opening PRs with suggested changes
- Sandboxed/local-only operations

❌ **Prohibited**:
- Destructive commands (`rm -rf`, production DB changes)
- Pushing to protected branches without approval
- Exposing secrets to logs
- Auto-merging without human review

### 3. Documentation-driven development

This project's **primary value is its documentation structure**, not implementation code. Use it as a template to establish AI agent collaboration patterns in your own projects.

## 📖 Documentation hierarchy

1. **Start here**: [docs/AI-AGENTS.md](docs/AI-AGENTS.md) — Canonical guide for all agents
2. **Security**: [docs/EXEC_POLICY.md](docs/EXEC_POLICY.md) — Read before running any agent
3. **Style**: [docs/STYLE_GUIDE.md](docs/STYLE_GUIDE.md) — Code formatting standards
4. **Contributing**: [docs/CONTRIBUTE_GUIDE.md](docs/CONTRIBUTE_GUIDE.md) — How to contribute
5. **Deep dive**: [docs/DETAILED_GUIDE.md](docs/DETAILED_GUIDE.md) — Advanced topics

## 🛠️ Usage patterns

### Pattern 1: Single agent development
Use one AI agent with its corresponding entry point file:

```bash
# Example: Using Claude Code
# Claude automatically reads CLAUDE.md → follows docs/AI-AGENTS.md guidance
# Then performs development tasks within the defined safety boundaries
```

### Pattern 2: Multi-agent collaboration
Coordinate multiple agents for complex workflows:

- **Agent A (Claude)**: Implements core feature logic
- **Agent B (OpenAI)**: Reviews code and suggests improvements
- **Agent C (Gemini)**: Generates comprehensive test cases
- **All agents**: Follow shared `docs/EXEC_POLICY.md` rules

Each agent reads its provider-specific file but adheres to the same canonical guidance.

### Pattern 3: CI/CD integration
Integrate agents into your CI/CD pipeline with proper safeguards:

```yaml
# Example: .github/workflows/ai-code-review.yml
name: AI Code Review

on: [pull_request]

jobs:
  review:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3

      - name: AI code review
        run: |
          # Agent runs with read-only repository access
          # Analyzes code and generates review comments
          # Requires manual approval before any changes
        env:
          # Use short-lived credentials or Workload Identity
          AI_API_KEY: ${{ secrets.AI_API_KEY }}
```

## 🤝 Contributing

We welcome contributions! Please:

1. **Read** [docs/CONTRIBUTE_GUIDE.md](docs/CONTRIBUTE_GUIDE.md)
2. **Fork** this repository
3. **Create** a feature branch
4. **Run** `scripts/verify-exec-policy.sh` (when available)
5. **Submit** a pull request

### Areas where we need contributions

- **Example workflows**: Multi-language examples demonstrating multi-agent patterns (Python, Node.js, Go, Rust, etc.)
- **Starter templates**: Complete project templates for various languages with tests and CI/CD setup
- **Integration examples**: Real-world CI/CD workflows with proper security
- **Documentation**: Improvements to existing docs, new guides, translations
- **Security**: Enhancements to EXEC_POLICY.md, additional safety checks
- **Tooling**: Scripts for policy verification, doc synchronization

## 🔒 Security

### Best practices

- **Never commit secrets**: Use environment variables or secret managers (AWS Secrets Manager, HashiCorp Vault, etc.)
- **Review agent actions**: All production-impacting changes require human approval before execution
- **Least privilege**: Grant agents minimal necessary permissions (read-only in CI, limited scopes in dev)
- **Audit logs**: Track all agent operations in CI/CD pipelines
- **Credential rotation**: Use short-lived credentials (Workload Identity Federation for Google Cloud, OIDC for GitHub Actions)

### Security policy

All agents must follow [docs/EXEC_POLICY.md](docs/EXEC_POLICY.md). Violations should be:
1. Documented as GitHub issues
2. Fixed via pull request
3. Added to automated verification tests

### Reporting vulnerabilities

Found a security issue? Please report it responsibly:
- **Email**: security@example.com (replace with actual contact)
- **GitHub Security Advisories**: Use private vulnerability reporting
- **Do not**: Open public issues for security vulnerabilities

## 📝 License

MIT License — see [LICENSE](LICENSE) for details.

---

## ⚡ Quick reference

| Task | Command | Notes |
|------|---------|-------|
| Read canonical docs | `cat docs/AI-AGENTS.md` | Start here |
| Review security policy | `cat docs/EXEC_POLICY.md` | Before running agents |
| Check style guide | `cat docs/STYLE_GUIDE.md` | Code formatting |
| View Claude guidance | `cat CLAUDE.md` | Claude Code entry point |
| View OpenAI guidance | `cat AGENTS.md` | OpenAI entry point |
| View Gemini guidance | `cat GEMINI.md` | Gemini entry point |

## 🌟 Why AgentMesh?

Traditional development: **1 developer + 1 AI assistant**
AgentMesh approach: **1 developer + multiple coordinated AI agents**

Benefits:
- **Specialization**: Each agent focuses on its strengths (coding, testing, review)
- **Safety**: Shared execution policies prevent accidents
- **Efficiency**: Parallel agent workflows accelerate development
- **Consistency**: Canonical documentation ensures aligned behavior

---

## 📋 Project status

**Current version**: v0.1.0 (Documentation template)

**What's ready**:
- ✅ Core documentation structure (AI-AGENTS.md, EXEC_POLICY.md, STYLE_GUIDE.md)
- ✅ Provider-specific entry points (CLAUDE.md, AGENTS.md, GEMINI.md)
- ✅ Contributing guidelines
- ✅ MIT License

**What's coming**:
- 🚧 Example workflows (multiple languages: Python, Node.js, Go, Rust, etc.)
- 🚧 Starter project templates for various technology stacks
- 🚧 Utility scripts (doc sync, policy verification)
- 🚧 CI/CD integration examples
- 🚧 Multi-agent collaboration demos

**Roadmap**: See [GitHub Issues](https://github.com/idx/AgentMesh/issues) for detailed planning

---

**Made with 💻 by the AI-assisted development community**
