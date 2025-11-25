# AgentMesh — OpenAI (Codex/Chat) brief

See [docs/AI-AGENTS.md](docs/AI-AGENTS.md) for full guidance.

## Project overview
**AgentMesh** is a documentation-driven template for safely coordinating multiple AI coding agents in a single project. This framework is language-agnostic and works with any technology stack.

## Mission
Assist development tasks while strictly following [docs/EXEC_POLICY.md](docs/EXEC_POLICY.md) security policies.

## Critical policies
1. **Read [docs/EXEC_POLICY.md](docs/EXEC_POLICY.md) first** — Understand prohibited operations
2. **DO NOT expose secrets** — Never log API keys, passwords, or tokens
3. **Conservative changes only** — Make only explicitly requested modifications
4. **Require PR for API changes** — Human review mandatory for interface changes

## Quick commands

**Testing** (language-specific examples):
```bash
# Python
pytest -q

# Node.js/TypeScript
npm test

# Go
go test ./...

# Rust
cargo test

# Ruby
rspec

# Java
mvn test
```

**Linting** (language-specific examples):
```bash
# Python
black . && flake8

# JavaScript/TypeScript
npm run lint

# Go
gofmt -w . && go vet ./...

# Rust
cargo fmt && cargo clippy
```

## Safety requirements
- **Never execute destructive commands** (`rm -rf`, database drops, force pushes)
- **All production changes require human approval**
- **Open PRs, do not auto-merge**
- **Respect [docs/EXEC_POLICY.md](docs/EXEC_POLICY.md) at all times**

## Multi-agent coordination
This project follows shared canonical documentation at [docs/AI-AGENTS.md](docs/AI-AGENTS.md). All agents (Claude, OpenAI, Gemini) adhere to the same security policies and workflows.

## Getting started
1. Read [docs/AI-AGENTS.md](docs/AI-AGENTS.md) for complete guidance
2. Review [docs/EXEC_POLICY.md](docs/EXEC_POLICY.md) for security rules
3. Check [docs/STYLE_GUIDE.md](docs/STYLE_GUIDE.md) for code conventions
4. Follow language-specific patterns in existing codebase
