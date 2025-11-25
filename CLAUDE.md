# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project overview
**AgentMesh** is a documentation-driven template repository for integrating multiple AI coding agents (Claude, OpenAI, Gemini) into a single project safely and repeatably. This is a starter template, not a production framework, and is **language-agnostic** — it works with any technology stack (Python, Node.js, Go, Rust, Java, etc.).

**Architecture principle**: Multi-agent coordination through shared canonical documentation ([docs/AI-AGENTS.md](docs/AI-AGENTS.md)) with provider-specific entry points (CLAUDE.md, AGENTS.md, GEMINI.md).

## Critical policies
1. **Read [docs/EXEC_POLICY.md](docs/EXEC_POLICY.md) first** — defines prohibited operations (destructive commands, production DB changes, secret exposure)
2. **Conservative changes only** — this is a template; avoid adding features not explicitly requested
3. **API surface changes require PR** — any modification to public interfaces must go through pull request review
4. **Never commit secrets** — use environment variables; ensure `.env` is in `.gitignore`

## Project structure
```
AgentMesh/
├── docs/
│   ├── AI-AGENTS.md      # Canonical guide for all agents (single source of truth)
│   ├── EXEC_POLICY.md    # Execution policy (safety rules)
│   ├── STYLE_GUIDE.md    # Code style references
│   └── CONTRIBUTE_GUIDE.md
├── CLAUDE.md             # This file (Claude-specific entry point)
├── AGENTS.md             # OpenAI Codex/Chat entry point
├── GEMINI.md             # Google Gemini entry point
├── examples/             # (Planned) Runnable workflow examples
├── templates/            # (Planned) Starter templates for Python/Node
└── scripts/              # (Planned) Utility scripts
```

## Development commands
**Note**: This repository is language-agnostic. Use commands appropriate for your technology stack.

### Testing (language-specific examples)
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

### Linting (language-specific examples)
```bash
# Python
black . && ruff check .

# JavaScript/TypeScript
npm run lint

# Go
golangci-lint run

# Rust
cargo clippy

# Ruby
rubocop

# Java
mvn checkstyle:check
```

### Verify execution policy compliance
```bash
# Before submitting PR (when script exists)
scripts/verify-exec-policy.sh
```

## Workflow guidelines for Claude
1. **Before editing**: Read existing docs/AI-AGENTS.md to understand project mission
2. **Code changes**: Keep minimal; this is a template repository
3. **Documentation changes**:
   - Edit [docs/AI-AGENTS.md](docs/AI-AGENTS.md) as canonical source
   - Update provider-specific files (CLAUDE.md, AGENTS.md, GEMINI.md) to stay consistent
4. **New examples/templates**: Follow existing structure; include README and test commands
5. **Security**: Never execute or suggest commands that violate [docs/EXEC_POLICY.md](docs/EXEC_POLICY.md)

## Multi-agent coordination model
This project demonstrates how to coordinate multiple AI agents:
- **Canonical docs** ([docs/AI-AGENTS.md](docs/AI-AGENTS.md)): Shared guidance for all agents
- **Provider entry points**: Short summaries (200-400 words) pointing to canonical docs
- **Execution policy** ([docs/EXEC_POLICY.md](docs/EXEC_POLICY.md)): Enforced across all agents

When adding features, maintain this separation: detailed guidance in docs/, concise pointers in root files.

## Contributing
See [docs/CONTRIBUTE_GUIDE.md](docs/CONTRIBUTE_GUIDE.md). Summary:
- Fork → branch → PR workflow
- Add tests for behavior changes
- Run verification scripts before submitting

## Key principles to remember
- **Safety-first**: Human-in-the-loop for production-impacting changes
- **Documentation-driven**: This project's value is in its doc structure, not code
- **Least privilege**: Agent credentials should have minimal scopes
- **Conservative edits**: Only make changes explicitly requested by users
