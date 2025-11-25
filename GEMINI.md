# AgentMesh — Gemini brief

See [docs/AI-AGENTS.md](docs/AI-AGENTS.md) for full guidance.

## Project overview
**AgentMesh** is a documentation-driven template for safely coordinating multiple AI coding agents in a single project. This framework is language-agnostic and works with any technology stack.

## Critical policies
1. **Read [docs/EXEC_POLICY.md](docs/EXEC_POLICY.md) first** — Understand prohibited operations
2. **Conservative changes only** — Make only explicitly requested modifications
3. **API changes require PR** — Human review mandatory for interface changes
4. **Never commit secrets** — Use environment variables

## Essential commands

**Testing** (language-specific examples):
```bash
# Python
pytest

# Node.js/TypeScript
npm test

# Go
go test ./...

# Rust
cargo test

# Java
mvn test
```

**Linting** (language-specific examples):
```bash
# Python
black . && ruff check .

# JavaScript/TypeScript
npm run lint

# Go
golangci-lint run

# Rust
cargo clippy
```

## Security notes
- **Sandbox mode**: Use sandbox/simulated runs where supported
- **CI credentials**: Use short-lived credentials or Workload Identity Federation
- **Never**: Commit API keys, tokens, or secrets to repository

## Multi-agent coordination
This project follows shared canonical documentation at [docs/AI-AGENTS.md](docs/AI-AGENTS.md). All agents (Claude, OpenAI, Gemini) adhere to the same security policies and workflows.

## Getting started
1. Read [docs/AI-AGENTS.md](docs/AI-AGENTS.md) for complete guidance
2. Review [docs/EXEC_POLICY.md](docs/EXEC_POLICY.md) for security rules
3. Check [docs/STYLE_GUIDE.md](docs/STYLE_GUIDE.md) for code conventions
4. Follow language-specific patterns in existing codebase
