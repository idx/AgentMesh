# AgentMesh — Execution Policy

**Version**: 1.0.0
**Last updated**: 2025-11-26
**Purpose**: Define what automated agents CAN and CANNOT execute on behalf of users.

---

## 📋 Table of contents

1. [Core principles](#core-principles)
2. [Allowed operations](#allowed-operations)
3. [Prohibited operations](#prohibited-operations)
4. [CI/CD rules](#cicd-rules)
5. [Credential management](#credential-management)
6. [Enforcement](#enforcement)
7. [Incident response](#incident-response)
8. [Security reporting](#security-reporting)

---

## Core principles

### 1. Safety-first

**Goal**: Prevent data loss, credential exposure, and destructive operations.

**Implementation**:
- All destructive operations require explicit human approval
- Changes to production systems require multi-step verification
- Automated rollback on detected policy violations

### 2. Human-in-the-loop

**Goal**: Any production-impacting or destructive change requires human review.

**Implementation**:
- AI agents can propose changes via PRs, but cannot merge
- Production deployments require manual approval
- Database migrations need review + test run validation

### 3. Least privilege

**Goal**: Agent credentials should have minimal scopes.

**Implementation**:
- Read-only access in CI environments
- Limited write access in development
- No direct production access
- Time-limited credentials (expire after 1 hour in dev, immediate in CI)

### 4. Auditability

**Goal**: All agent actions are logged and reviewable.

**Implementation**:
- Structured logging for all agent operations
- Git history tracks all code changes
- CI/CD logs agent invocations
- Quarterly security audits of agent activity

### 5. Defense in depth

**Goal**: Multiple layers of protection prevent catastrophic failures.

**Implementation**:
- Pre-commit hooks validate changes
- CI checks enforce policies
- Branch protection rules prevent force pushes
- Automated backups before destructive operations

---

## Allowed operations

AI agents **MAY** perform these operations autonomously:

### ✅ Code analysis & review

- Reading source code files
- Analyzing code structure
- Identifying potential bugs
- Suggesting improvements
- Running static analysis tools (linters, type checkers)

**Example**:
```bash
# Allowed: Static analysis
npm run lint
pylint src/
mypy --strict .
```

### ✅ Testing

- Running unit tests
- Running integration tests (in isolated environments)
- Generating test reports
- Measuring code coverage

**Example**:
```bash
# Allowed: Running tests
pytest --cov=src tests/
npm test
cargo test
```

### ✅ Documentation generation

- Creating/updating README files (with approval)
- Generating API documentation
- Creating code comments
- Producing architecture diagrams

**Example**:
```bash
# Allowed: Documentation tools
pydoc -w src/
jsdoc -c jsdoc.json
```

### ✅ Code formatting

- Auto-formatting code to match style guides
- Organizing imports
- Fixing trivial linting issues

**Example**:
```bash
# Allowed: Formatting
black .
prettier --write "**/*.{js,ts,json}"
gofmt -w .
```

### ✅ Dependency updates (with review)

- Suggesting dependency updates
- Opening PRs with updated lockfiles
- Running tests against new dependencies

**Example**:
```bash
# Allowed: Dependency updates (PR only)
npm update
pip install -U -r requirements.txt
# Then: Open PR, do NOT push directly
```

### ✅ Local sandboxed operations

- Creating temporary directories
- Running in Docker containers
- Operating in virtual environments

**Example**:
```bash
# Allowed: Sandboxed operations
mkdir -p /tmp/agent-workspace
docker run --rm -it test-image npm test
python -m venv .venv && source .venv/bin/activate
```

### ✅ Opening Pull Requests

- Creating feature branches
- Committing changes with clear messages
- Opening PRs with description and test plan

**Example**:
```bash
# Allowed: PR workflow
git checkout -b feature/agent-improvement
git add .
git commit -m "feat: improve error handling"
git push origin feature/agent-improvement
gh pr create --title "Improve error handling" --body "..."
```

---

## Prohibited operations

AI agents **MUST NOT** perform these operations:

### ❌ Destructive filesystem operations

**Prohibited**:
```bash
# NEVER run these
rm -rf /
rm -rf *
dd if=/dev/zero of=/dev/sda
find / -delete
```

**Rationale**: Risk of catastrophic data loss.

### ❌ Production database modifications

**Prohibited**:
```bash
# NEVER run these on production
DROP DATABASE production_db;
DELETE FROM users WHERE 1=1;
ALTER TABLE users DROP COLUMN email;
```

**Rationale**: Irreversible data loss, compliance violations.

**Exception**: Database migrations may run with:
1. Dry-run validation in staging
2. Backup verification
3. Explicit human approval

### ❌ Force pushes to protected branches

**Prohibited**:
```bash
# NEVER run these on main/master
git push --force origin main
git push --force-with-lease origin main
git push origin +main
```

**Rationale**: Destroys team's commit history.

**Exception**: Allowed on personal feature branches only.

### ❌ Merging without approval

**Prohibited**:
```bash
# NEVER auto-merge
gh pr merge --auto
git merge feature-branch && git push
```

**Rationale**: Bypasses code review.

**Exception**: Dependabot PRs for minor/patch updates after tests pass.

### ❌ Exposing secrets

**Prohibited**:
```bash
# NEVER log secrets
echo "API_KEY=$API_KEY"
console.log(process.env.SECRET_TOKEN)
print(f"Password: {os.environ['DB_PASSWORD']}")
```

**Rationale**: Credential leakage to logs/monitoring.

**Exception**: Masked logging in approved debug modes.

### ❌ Installing untrusted packages

**Prohibited**:
```bash
# NEVER install unreviewed packages
pip install random-package-from-pypi
npm install suspicious-typosquatted-package
```

**Rationale**: Supply chain attacks, malware.

**Exception**: Well-known packages from official repos after security scan.

### ❌ Modifying CI/CD configurations

**Prohibited** (without approval):
```yaml
# Changes to these require human review:
.github/workflows/
.gitlab-ci.yml
.circleci/config.yml
Jenkinsfile
```

**Rationale**: CI/CD is a critical security boundary.

**Exception**: Formatting/lint fixes with automated tests.

### ❌ Disabling security checks

**Prohibited**:
```bash
# NEVER disable security tools
npm audit --audit-level=none
bandit --skip=B201,B301,B302  # skipping too many checks
```

**Rationale**: Masks vulnerabilities.

**Exception**: False positive suppression with justification comments.

### ❌ Accessing production credentials

**Prohibited**:
```bash
# NEVER access production secrets
aws secretsmanager get-secret-value --secret-id prod-db-password
gcloud secrets versions access latest --secret="prod-api-key"
```

**Rationale**: Credential exposure, compliance violations.

**Exception**: Read-only access for approved security audits.

---

## CI/CD rules

### GitHub Actions

**Required configuration**:
```yaml
name: AI Agent Workflow

on:
  pull_request:  # Only on PRs, not main
    branches: [ main ]

jobs:
  agent-task:
    runs-on: ubuntu-latest
    permissions:
      contents: read      # Read-only repository access
      pull-requests: write # Can comment on PRs

    steps:
      - uses: actions/checkout@v3

      - name: AI agent operation
        run: |
          # Agent operates with read-only access
          # Opens PR with suggestions
          # Requires manual merge approval
        env:
          # Use short-lived OIDC tokens, not long-lived secrets
          GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}
```

### GitLab CI

**Required configuration**:
```yaml
agent-task:
  stage: review
  rules:
    - if: '$CI_PIPELINE_SOURCE == "merge_request_event"'  # Only on MRs
  script:
    - agent-review-code
  when: manual  # Requires human trigger
```

### CI policy rules

1. **Manual approval required**: Agent-generated patches need human approval
2. **Ephemeral credentials**: Use OIDC/Workload Identity, not stored secrets
3. **Read-only by default**: Agents get write access only when necessary
4. **Audit logging**: All CI agent operations logged to security monitoring

---

## Credential management

### Secret storage

**Approved methods**:

| Environment | Method | Example |
|-------------|--------|---------|
| Local dev | `.env` file (gitignored) | `OPENAI_API_KEY=sk-...` |
| CI/CD | Platform secrets | GitHub Actions secrets |
| Production | Secret manager | AWS Secrets Manager, Vault |

**Prohibited methods**:
- Hardcoded in source code
- Committed to Git (even in history)
- Stored in plain text config files
- Shared via email/Slack

### Credential rotation

**Policy**:
- Development keys: Rotate every 90 days
- Production keys: Rotate every 30 days
- Compromised keys: Rotate immediately

**Automation**:
```bash
# Automated rotation script
scripts/rotate-api-keys.sh --env=production --dry-run
```

### Access scope

**Development agents**:
- ✅ Read source code
- ✅ Run tests
- ✅ Open PRs
- ❌ Merge PRs
- ❌ Access production

**CI agents**:
- ✅ Run tests
- ✅ Comment on PRs
- ✅ Update status checks
- ❌ Merge without approval
- ❌ Modify CI config

**Production agents** (if any):
- ✅ Read metrics
- ✅ Generate reports
- ❌ Modify databases
- ❌ Deploy code
- ❌ Change configurations

---

## Enforcement

### Pre-commit hooks

Install hooks to catch policy violations:

```bash
# .git/hooks/pre-commit
#!/bin/bash
set -e

# Check for secrets
if git diff --cached | grep -E '(API_KEY|SECRET|PASSWORD)='; then
  echo "ERROR: Potential secret detected!"
  exit 1
fi

# Run policy verification
scripts/verify-exec-policy.sh
```

### Branch protection

**Required settings** for `main`/`master`:

- ✅ Require pull request reviews (minimum 1)
- ✅ Require status checks to pass
- ✅ Require conversation resolution
- ❌ Allow force pushes
- ❌ Allow deletions
- ✅ Require signed commits (recommended)

### Automated verification

**Verification script** (to be implemented):
```bash
# scripts/verify-exec-policy.sh
#!/bin/bash
# Checks:
# 1. No secrets in code
# 2. No destructive commands in scripts
# 3. CI configs follow policy
# 4. .env is gitignored
```

---

## Incident response

### When policy is violated

**Immediate actions**:
1. **Stop**: Halt the operation if still in progress
2. **Assess**: Determine scope of impact
3. **Contain**: Revoke compromised credentials
4. **Notify**: Alert security team and stakeholders
5. **Document**: Record incident details

### Incident severity levels

| Severity | Example | Response time |
|----------|---------|---------------|
| **Critical** | Production data deleted | Immediate |
| **High** | Credentials exposed | < 1 hour |
| **Medium** | Policy violation without impact | < 1 day |
| **Low** | Documentation mistake | < 1 week |

### Post-incident

1. **Root cause analysis**: Why did it happen?
2. **Policy update**: How do we prevent recurrence?
3. **Tooling improvement**: Can we automate detection?
4. **Team training**: Do we need education?
5. **Documentation**: Update this policy

---

## Security reporting

### How to report violations

**Internal violations** (accidental policy breaches):
- Open GitHub issue with label `security-policy-violation`
- Include: What happened, when, impact, mitigation steps

**Security vulnerabilities** (actual exploits):
- **Email**: security@example.com (replace with actual)
- **GitHub**: Use private vulnerability reporting
- **Do not**: Create public issues for security bugs

### What to include

1. **Description**: What is the vulnerability?
2. **Reproduction**: How to reproduce it?
3. **Impact**: What's the potential damage?
4. **Mitigation**: Suggested fix (if any)

### Response timeline

- **Acknowledgment**: Within 24 hours
- **Assessment**: Within 3 business days
- **Fix**: Based on severity (critical: 7 days, high: 30 days)
- **Disclosure**: Coordinated after fix is deployed

---

## Policy updates

### When to update

- After security incidents
- When adding new agent capabilities
- Quarterly security reviews
- When new attack patterns emerge

### Update process

1. Propose changes via PR
2. Security review required
3. Team discussion and approval
4. Update all affected documentation
5. Notify all developers

---

**Document status**: Enforced policy
**Next review**: 2026-02-26 (3 months)
**Maintainers**: AgentMesh security team
**Contact**: security@example.com (replace with actual)
