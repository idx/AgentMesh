# AgentMesh — AI Agents Canonical Guide

**Version**: 1.0.0
**Last updated**: 2025-11-26
**Purpose**: This document is the single canonical source for how AgentMesh projects interact with coding agents (Claude, OpenAI, Gemini).

---

## 📋 Table of contents

1. [Project mission](#project-mission)
2. [Quick start checklist](#quick-start-checklist)
3. [Architecture principles](#architecture-principles)
4. [File organization](#file-organization)
5. [Provider-specific notes](#provider-specific-notes)
6. [Authoring guidelines](#authoring-guidelines)
7. [Secrets & credentials](#secrets--credentials)
8. [Best practices](#best-practices)
9. [Maintenance](#maintenance)

---

## Project mission

**AgentMesh maintains a secure, reviewable, and testable codebase with AI-assisted workflows designed for productivity enhancement, not full automation.**

### Core principles

1. **Safety first**: Prevent data loss, credential exposure, and destructive operations
2. **Human-in-the-loop**: All production-impacting changes require human review
3. **Least privilege**: Agent credentials have minimal necessary scopes
4. **Documentation-driven**: Single source of truth for all agents
5. **Conservative changes**: Prefer incremental, well-tested modifications

---

## Quick start checklist

Before working with AI agents in an AgentMesh project:

- [ ] **Read** [EXEC_POLICY.md](EXEC_POLICY.md) — Understand prohibited operations
- [ ] **Configure** API keys via environment variables or secret manager (never commit)
- [ ] **Verify** provider-specific entry point exists (CLAUDE.md, AGENTS.md, or GEMINI.md)
- [ ] **Review** [STYLE_GUIDE.md](STYLE_GUIDE.md) — Code formatting standards
- [ ] **Test** your setup with a simple read-only operation

---

## Architecture principles

### Hub-and-spoke model

AgentMesh uses a centralized documentation approach:

```
                docs/AI-AGENTS.md
                (Canonical guide)
                       │
        ┌──────────────┼──────────────┐
        │              │              │
   CLAUDE.md      AGENTS.md      GEMINI.md
   (Claude)       (OpenAI)       (Gemini)
```

**Benefits**:
- Single source of truth reduces documentation drift
- Provider-specific files stay concise (200-400 words)
- Easy to add new AI providers without duplicating guidance
- Consistent behavior across all agents

### Documentation layers

1. **Canonical docs** (this file): Detailed guidance for all agents
2. **Provider entry points**: Short summaries optimized for each agent's context
3. **Execution policy**: Security rules enforced across all agents
4. **Style guide**: Code formatting and conventions
5. **Detailed guide**: Architecture diagrams, workflows, decision logs

---

## File organization

### Recommended structure

```
project-root/
├── docs/
│   ├── AI-AGENTS.md          # This file (canonical guidance)
│   ├── EXEC_POLICY.md        # Security & execution policy
│   ├── STYLE_GUIDE.md        # Code style standards
│   ├── CONTRIBUTE_GUIDE.md   # Contribution workflow
│   └── DETAILED_GUIDE.md     # Architecture & deep dives
│
├── CLAUDE.md                 # Anthropic Claude entry point
├── AGENTS.md                 # OpenAI Codex/Chat entry point
├── GEMINI.md                 # Google Gemini entry point
│
├── .gitignore                # Must include .env, secrets/
└── README.md                 # Project overview
```

### File roles

| File | Purpose | Audience |
|------|---------|----------|
| `AI-AGENTS.md` | Canonical guidance for all agents | AI agents + humans |
| `EXEC_POLICY.md` | Security rules & prohibited operations | AI agents + security reviewers |
| `STYLE_GUIDE.md` | Code formatting conventions | AI agents + developers |
| `CLAUDE.md` | Claude-specific entry point (<400 words) | Anthropic Claude |
| `AGENTS.md` | OpenAI-specific entry point (<400 words) | OpenAI Codex/Chat |
| `GEMINI.md` | Gemini-specific entry point (<400 words) | Google Gemini |

---

## Provider-specific notes

### Anthropic Claude

**Entry point**: `CLAUDE.md` in repository root

**Characteristics**:
- Prefers conservative, well-tested changes
- Excels at understanding complex codebases
- Strong safety consciousness
- Requires PR for API surface changes

**Best practices**:
- Provide clear, specific requirements
- Reference existing code patterns
- Request explanations for complex changes
- Use iterative refinement

**Example workflow**:
```bash
# Claude reads CLAUDE.md → follows AI-AGENTS.md guidance
# Implements feature with tests
# Opens PR for human review
```

---

### OpenAI Codex/Chat

**Entry point**: `AGENTS.md` in repository root

**Characteristics**:
- Fast at generating boilerplate code
- Strong completion capabilities
- Broad language support
- May need more explicit safety constraints

**Best practices**:
- Be explicit about not allowing destructive commands
- Provide clear acceptance criteria
- Request code with inline documentation
- Verify generated code thoroughly

**Example workflow**:
```bash
# OpenAI reads AGENTS.md → follows AI-AGENTS.md guidance
# Generates implementation
# Human reviews before execution
```

---

### Google Gemini

**Entry point**: `GEMINI.md` in repository root

**Characteristics**:
- Strong multimodal capabilities
- Good at documentation generation
- Supports long context windows
- Integrates with Google Cloud

**Best practices**:
- Use sandbox mode when available
- Leverage Workload Identity Federation in CI
- Provide structured prompts
- Review outputs for hallucinations

**Example workflow**:
```bash
# Gemini reads GEMINI.md → follows AI-AGENTS.md guidance
# Uses short-lived credentials
# Operates in sandboxed environment
```

---

## Authoring guidelines

### Writing provider entry points

Provider-specific files (CLAUDE.md, AGENTS.md, GEMINI.md) should:

1. **Start with a 3-5 sentence summary**
   - State the project name and purpose
   - Reference this canonical guide
   - Highlight critical policies

2. **Include essential commands**
   - How to run tests
   - How to run linters
   - How to verify policy compliance

3. **Link to detailed docs**
   - Point to `docs/AI-AGENTS.md` for full guidance
   - Reference `docs/EXEC_POLICY.md` for security rules

4. **Stay concise**
   - Target 200-400 words
   - Preserve agent's context budget
   - Avoid duplicating canonical docs

### Example structure

```markdown
# ProjectName — [Provider] brief

See docs/AI-AGENTS.md for full guidance.

## Quick summary
[3-5 sentences about project and key policies]

## Essential commands
- Tests: `npm test` or `pytest`
- Lint: `npm run lint` or `black .`
- Policy check: `scripts/verify-policy.sh`

## Critical policies
- Read docs/EXEC_POLICY.md before any operations
- Never commit secrets or API keys
- Require PR for API surface changes
```

---

## Secrets & credentials

### Never commit secrets

**Prohibited**:
- API keys in code or config files
- Database passwords
- OAuth tokens
- Private keys
- Environment files (`.env`)

**Required**:
- Add `.env` to `.gitignore`
- Use environment variables or secret managers
- Rotate credentials regularly
- Use short-lived tokens when possible

### Secret management approaches

#### Local development
```bash
# .env file (never commit!)
OPENAI_API_KEY=sk-...
ANTHROPIC_API_KEY=sk-ant-...
GOOGLE_API_KEY=...
```

#### CI/CD
```yaml
# GitHub Actions example
env:
  API_KEY: ${{ secrets.API_KEY }}
```

#### Production
- **AWS**: AWS Secrets Manager, Systems Manager Parameter Store
- **Google Cloud**: Secret Manager, Workload Identity Federation
- **Azure**: Key Vault
- **HashiCorp**: Vault

### Best practices

1. **Use environment variables** for local development
2. **Use secret managers** for production
3. **Use Workload Identity** for CI/CD (no long-lived keys)
4. **Rotate credentials** every 90 days minimum
5. **Audit secret access** regularly

---

## Best practices

### For developers

1. **Review agent changes**: Never blindly accept generated code
2. **Test thoroughly**: Agents can introduce subtle bugs
3. **Verify security**: Check for OWASP Top 10 vulnerabilities
4. **Document intent**: Explain why, not just what
5. **Iterate**: Use agents for refinement, not just initial implementation

### For agents

1. **Read before writing**: Always read existing code before modifications
2. **Preserve patterns**: Follow existing architectural patterns
3. **Minimal changes**: Only modify what's necessary
4. **Include tests**: Every feature needs test coverage
5. **Respect policies**: Never violate EXEC_POLICY.md

### For teams

1. **Code review required**: All agent-generated code needs human review
2. **PR templates**: Include checklist for agent-generated changes
3. **Security audits**: Regular reviews of agent permissions
4. **Documentation sync**: Keep canonical docs and entry points aligned
5. **Feedback loop**: Update docs based on agent interaction patterns

---

## Maintenance

### Documentation updates

**When to update**:
- Adding new AI provider
- Changing execution policies
- Updating security requirements
- Discovering new best practices
- After security incidents

**Update workflow**:
1. Edit `docs/AI-AGENTS.md` (canonical source)
2. Regenerate provider entry points with `scripts/sync-agent-docs.sh` (when available)
3. Update `CLAUDE.md`, `AGENTS.md`, `GEMINI.md` to stay consistent
4. Open PR for review
5. Document changes in commit message

### Review schedule

- **Monthly**: Quick review for outdated information
- **Quarterly**: Comprehensive review of all policies
- **After incidents**: Immediate update and lessons learned
- **New features**: Update docs when adding agent capabilities

### Metrics to track

- Agent-generated code review rejection rate
- Security policy violations
- Average time to merge agent PRs
- Test coverage of agent-generated code
- Incident rate (bugs, security issues)

---

## Getting help

### Documentation

- This file: Canonical guidance
- [EXEC_POLICY.md](EXEC_POLICY.md): Security rules
- [STYLE_GUIDE.md](STYLE_GUIDE.md): Code style
- [CONTRIBUTE_GUIDE.md](CONTRIBUTE_GUIDE.md): How to contribute
- [DETAILED_GUIDE.md](DETAILED_GUIDE.md): Architecture deep dives

### Community

- GitHub Issues: Bug reports and feature requests
- Pull Requests: Code contributions
- Discussions: Questions and ideas

### Support

For security issues, see [EXEC_POLICY.md](EXEC_POLICY.md) reporting section.

---

**Document status**: Living document, updated regularly
**Next review**: 2026-02-26 (3 months)
**Maintainers**: AgentMesh community
