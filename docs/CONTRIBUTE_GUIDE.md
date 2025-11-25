# Contributing to AgentMesh

**Version**: 1.0.0
**Last updated**: 2025-11-26
**Purpose**: Guide for contributing to the AgentMesh project.

---

## 📋 Table of contents

1. [Welcome](#welcome)
2. [Code of conduct](#code-of-conduct)
3. [Getting started](#getting-started)
4. [Development workflow](#development-workflow)
5. [Pull request process](#pull-request-process)
6. [Contribution areas](#contribution-areas)
7. [Community](#community)

---

## Welcome

Thank you for considering contributing to AgentMesh! This project aims to provide a safe, well-documented framework for multi-agent AI collaboration, and your help makes it better.

### Types of contributions we need

- 📝 **Documentation**: Improvements, translations, examples
- 🔬 **Examples**: Workflow demonstrations, integration patterns
- 📦 **Templates**: Starter projects for Python, Node.js, other languages
- 🛠️ **Tooling**: Scripts for policy verification, doc synchronization
- 🔒 **Security**: Policy enhancements, vulnerability reports
- 🐛 **Bug fixes**: Corrections to existing code or docs
- ✨ **Features**: New capabilities (discuss first via GitHub Issues)

---

## Code of conduct

### Our pledge

We pledge to make participation in our project a harassment-free experience for everyone, regardless of:
- Age, body size, disability, ethnicity
- Gender identity and expression
- Level of experience, education, socio-economic status
- Nationality, personal appearance, race, religion
- Sexual identity and orientation

### Our standards

**Positive behaviors**:
- Using welcoming and inclusive language
- Respecting differing viewpoints and experiences
- Gracefully accepting constructive criticism
- Focusing on what is best for the community
- Showing empathy towards other community members

**Unacceptable behaviors**:
- Trolling, insulting/derogatory comments, personal/political attacks
- Public or private harassment
- Publishing others' private information without permission
- Other conduct reasonably considered inappropriate

### Enforcement

Project maintainers are responsible for clarifying standards and will take appropriate action in response to unacceptable behavior.

**Report violations**: security@example.com (replace with actual contact)

---

## Getting started

### Prerequisites

**For documentation contributions**:
- Markdown editor (VS Code, Typora, etc.)
- Git and GitHub account
- Basic understanding of AI agents (Claude, OpenAI, Gemini)

**For code contributions** (when templates/examples exist):
- Python 3.9+ or Node.js 18+ (depending on area)
- Git and GitHub account
- Development tools (see [STYLE_GUIDE.md](STYLE_GUIDE.md))

### Fork and clone

```bash
# 1. Fork the repository on GitHub
#    (Click "Fork" button on https://github.com/YOUR_USERNAME/AgentMesh)

# 2. Clone your fork
git clone https://github.com/YOUR_USERNAME/AgentMesh.git
cd AgentMesh

# 3. Add upstream remote
git remote add upstream https://github.com/ORIGINAL_OWNER/AgentMesh.git

# 4. Verify remotes
git remote -v
# origin    https://github.com/YOUR_USERNAME/AgentMesh.git (fetch)
# origin    https://github.com/YOUR_USERNAME/AgentMesh.git (push)
# upstream  https://github.com/ORIGINAL_OWNER/AgentMesh.git (fetch)
# upstream  https://github.com/ORIGINAL_OWNER/AgentMesh.git (push)
```

### Read key documentation

Before contributing, read:
1. [docs/AI-AGENTS.md](AI-AGENTS.md) — Project mission and architecture
2. [docs/EXEC_POLICY.md](EXEC_POLICY.md) — Security policies
3. [docs/STYLE_GUIDE.md](STYLE_GUIDE.md) — Code and documentation standards

---

## Development workflow

### 1. Create a feature branch

```bash
# Update your local main branch
git checkout main
git pull upstream main

# Create a new feature branch
git checkout -b feature/your-feature-name

# Or for bug fixes:
git checkout -b fix/bug-description
```

**Branch naming conventions**:
- `feature/` — New features
- `fix/` — Bug fixes
- `docs/` — Documentation updates
- `refactor/` — Code restructuring
- `test/` — Test additions/updates

### 2. Make your changes

Follow [STYLE_GUIDE.md](STYLE_GUIDE.md) conventions:

**For documentation**:
- Use clear, concise language
- Include code examples where helpful
- Add table of contents for long docs
- Link to related documentation

**For code** (when applicable):
- Follow language-specific style guides
- Write tests for new functionality
- Update documentation to match code changes
- Run linters and formatters

### 3. Commit your changes

Follow [Conventional Commits](https://www.conventionalcommits.org/):

```bash
# Stage changes
git add .

# Commit with clear message
git commit -m "feat(docs): add multi-agent workflow example

Demonstrates coordinating Claude, OpenAI, and Gemini agents
for a code review workflow.

Closes #42"
```

**Commit message format**:
```
<type>(<scope>): <subject>

<body>

<footer>
```

**Types**: `feat`, `fix`, `docs`, `style`, `refactor`, `test`, `chore`

### 4. Push to your fork

```bash
git push origin feature/your-feature-name
```

### 5. Sync with upstream (if needed)

If upstream has changed while you were working:

```bash
# Fetch upstream changes
git fetch upstream

# Rebase your branch
git rebase upstream/main

# Force push (only to your feature branch!)
git push origin feature/your-feature-name --force-with-lease
```

---

## Pull request process

### Before opening a PR

**Checklist**:
- [ ] Code follows [STYLE_GUIDE.md](STYLE_GUIDE.md)
- [ ] All tests pass (when applicable)
- [ ] Documentation updated (if behavior changed)
- [ ] Commit messages follow Conventional Commits
- [ ] Branch is up-to-date with upstream/main
- [ ] No merge conflicts
- [ ] [EXEC_POLICY.md](EXEC_POLICY.md) compliance verified (when applicable)

**Run verification** (when scripts exist):
```bash
# Verify execution policy compliance
scripts/verify-exec-policy.sh

# Run tests
npm test
# or: pytest

# Check formatting
npm run lint
# or: black . && ruff check .
```

### Opening a PR

1. **Navigate to your fork on GitHub**
2. **Click "Compare & pull request"**
3. **Fill out the PR template**:

```markdown
## Description
Brief description of changes and motivation.

## Type of change
- [ ] Bug fix (non-breaking change fixing an issue)
- [ ] New feature (non-breaking change adding functionality)
- [ ] Breaking change (fix or feature that breaks existing functionality)
- [ ] Documentation update

## Checklist
- [ ] I have read [CONTRIBUTE_GUIDE.md](docs/CONTRIBUTE_GUIDE.md)
- [ ] My code follows the style guide
- [ ] I have added tests (if applicable)
- [ ] I have updated documentation
- [ ] All tests pass locally
- [ ] I have verified EXEC_POLICY.md compliance

## Related issues
Closes #123
Relates to #456
```

### Review process

**What happens next**:
1. **Automated checks run**: CI/CD verifies lint, tests, policy compliance
2. **Maintainer review**: A project maintainer reviews your PR
3. **Feedback**: Requested changes or approval
4. **Iteration**: Address feedback, push new commits
5. **Merge**: Once approved, your PR is merged!

**Response times** (typical):
- Initial review: 1-3 days
- Follow-up reviews: 1-2 days
- Complex PRs may take longer

**Tips for faster review**:
- Keep PRs focused and reasonably sized (<500 lines)
- Write clear descriptions and link to issues
- Respond to feedback promptly
- Be patient and respectful

### After your PR is merged

```bash
# Update your local main branch
git checkout main
git pull upstream main

# Delete your feature branch
git branch -d feature/your-feature-name
git push origin --delete feature/your-feature-name
```

---

## Contribution areas

### 1. Documentation improvements

**What we need**:
- Clearer explanations of concepts
- More code examples
- Translation to other languages
- Fixing typos and broken links

**Example contributions**:
```markdown
# Before
AgentMesh uses a hub-and-spoke model.

# After
AgentMesh uses a hub-and-spoke model where docs/AI-AGENTS.md
acts as the central "hub" containing detailed guidance, and
provider-specific files (CLAUDE.md, AGENTS.md, GEMINI.md) are
"spokes" pointing to the hub with concise summaries.

[Visual diagram]
```

### 2. Example workflows

**What we need**:
- Multi-agent collaboration patterns
- CI/CD integration examples
- Real-world use case demonstrations

**Structure for examples**:
```
examples/
└── workflow-name/
    ├── README.md              # What this demonstrates
    ├── setup.sh               # Setup script
    ├── run.sh                 # Execution script
    ├── .env.example           # Environment variables template
    └── expected-output.md     # What success looks like
```

### 3. Starter templates

**What we need**:
- Python project template
- Node.js/TypeScript template
- Go template
- Rust template

**Requirements**:
- Complete project structure
- Working tests
- CI/CD configuration
- Documentation (README, CLAUDE.md, AGENTS.md, GEMINI.md)
- Example .env file (no secrets!)

### 4. Tooling and scripts

**What we need**:
- `scripts/verify-exec-policy.sh` — Verify policy compliance
- `scripts/sync-agent-docs.sh` — Regenerate provider files from canonical docs
- `scripts/rotate-api-keys.sh` — Credential rotation automation
- Pre-commit hooks

**Guidelines**:
- POSIX-compliant shell scripts (bash, not zsh-specific)
- Clear error messages
- Dry-run mode for destructive operations
- Documentation in script header

### 5. Security enhancements

**What we need**:
- Additional security checks
- Policy refinements
- Vulnerability reports
- Penetration testing findings

**Process**:
- **Public**: Open GitHub issue for policy enhancements
- **Private**: Email security@example.com for vulnerabilities

### 6. Testing

**What we need** (when code exists):
- Unit tests for utilities
- Integration tests for workflows
- End-to-end tests for templates
- Test documentation

---

## Community

### Communication channels

- **GitHub Issues**: Bug reports, feature requests
- **GitHub Discussions**: Questions, ideas, general discussion
- **Pull Requests**: Code and documentation contributions

### Getting help

**Questions about**:
- How to use AgentMesh: GitHub Discussions
- Project architecture: Read [docs/DETAILED_GUIDE.md](DETAILED_GUIDE.md)
- Contributing process: This document
- Security issues: security@example.com

### Recognition

Contributors are recognized in:
- GitHub contributors list
- Release notes (for significant contributions)
- Special thanks in documentation

---

## Development tips

### For AI agents

If you're an AI agent contributing to AgentMesh:

1. **Read canonical docs first**: [docs/AI-AGENTS.md](AI-AGENTS.md)
2. **Follow EXEC_POLICY.md**: Never violate security policies
3. **Conservative changes**: Only modify what's necessary
4. **Open PRs, don't merge**: All changes need human review
5. **Clear commit messages**: Explain what and why

### For humans

1. **Start small**: Fix typos, improve documentation
2. **Ask questions**: Use GitHub Discussions
3. **Be patient**: Reviews take time
4. **Stay respectful**: Follow Code of Conduct
5. **Have fun**: We're building something useful together!

---

## License

By contributing to AgentMesh, you agree that your contributions will be licensed under the MIT License.

See [LICENSE](../LICENSE) for details.

---

**Thank you for contributing to AgentMesh!** 🎉

Your contributions help make AI-assisted development safer and more productive for everyone.

---

**Document status**: Active guideline
**Next review**: 2026-02-26 (3 months)
**Maintainers**: AgentMesh community
**Contact**: security@example.com (replace with actual)
