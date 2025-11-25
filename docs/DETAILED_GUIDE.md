# AgentMesh — Detailed Guide

**Version**: 1.0.0
**Last updated**: 2025-11-26
**Purpose**: In-depth explanations, architectural decisions, workflows, and rationale for AgentMesh design.

---

## 📋 Table of contents

1. [Overview](#overview)
2. [Architecture deep dive](#architecture-deep-dive)
3. [Multi-agent coordination patterns](#multi-agent-coordination-patterns)
4. [Decision log](#decision-log)
5. [Workflow examples](#workflow-examples)
6. [Integration strategies](#integration-strategies)
7. [Troubleshooting](#troubleshooting)
8. [Advanced topics](#advanced-topics)

---

## Overview

### What is AgentMesh?

AgentMesh is a **documentation-driven framework** for coordinating multiple AI coding agents (Anthropic Claude, OpenAI Codex/Chat, Google Gemini) in a single project safely and productively.

**Key characteristics**:
- **Template repository**: Provides structure, not implementation
- **Documentation-first**: Primary value is in the doc architecture
- **Security-focused**: Execution policies prevent destructive operations
- **Provider-agnostic**: Works with multiple AI agent platforms

### What AgentMesh is NOT

- ❌ Not a code execution framework
- ❌ Not an agent orchestration runtime
- ❌ Not a production deployment tool
- ❌ Not a replacement for human judgment

### Target audience

1. **Development teams** adopting AI-assisted workflows
2. **Open source projects** integrating multiple AI agents
3. **Enterprise organizations** needing safe AI agent policies
4. **Researchers** studying multi-agent collaboration patterns

---

## Architecture deep dive

### Hub-and-spoke documentation model

```
                    docs/AI-AGENTS.md
                  (Canonical guidance)
                          │
                          │ References
                          ↓
        ┌─────────────────┼─────────────────┐
        │                 │                 │
   CLAUDE.md         AGENTS.md         GEMINI.md
   (200-400 words)   (200-400 words)   (200-400 words)
        │                 │                 │
        ↓                 ↓                 ↓
   Anthropic         OpenAI            Google
   Claude            Codex/Chat        Gemini
```

**Why this architecture?**

1. **Single source of truth**: Reduces documentation drift
2. **Context optimization**: Provider files stay concise to preserve agent context budgets
3. **Maintainability**: Update canonical docs once, not 3+ times
4. **Scalability**: Easy to add new AI providers
5. **Consistency**: All agents follow same core guidance

### Documentation layers explained

#### Layer 1: Canonical documentation (docs/AI-AGENTS.md)

**Purpose**: Comprehensive guidance for all agents

**Contents**:
- Project mission and principles
- Detailed workflow instructions
- Provider-specific characteristics
- Best practices for agents and humans
- Secret management guidelines
- Maintenance procedures

**Audience**: All AI agents + human developers

**Update frequency**: As needed, comprehensive reviews quarterly

#### Layer 2: Provider entry points (CLAUDE.md, AGENTS.md, GEMINI.md)

**Purpose**: Concise summaries optimized for each agent's initial context

**Contents**:
- 3-5 sentence project summary
- Essential commands (test, lint, deploy)
- Link to canonical documentation
- Critical security policies

**Audience**: Specific AI agent platform

**Update frequency**: Whenever canonical docs change significantly

**Why separate files?**
- Different agents have different context loading mechanisms
- Provider-specific optimizations (e.g., Claude prefers CLAUDE.md)
- Allows customization without duplicating shared guidance

#### Layer 3: Execution policy (docs/EXEC_POLICY.md)

**Purpose**: Security rules enforced across all agents

**Contents**:
- Allowed operations (tests, linting, PRs)
- Prohibited operations (destructive commands, force pushes)
- CI/CD rules
- Credential management
- Incident response procedures

**Audience**: All agents + security reviewers

**Update frequency**: After security incidents, quarterly reviews

#### Layer 4: Style guide (docs/STYLE_GUIDE.md)

**Purpose**: Code formatting and conventions

**Contents**:
- Language-specific formatting rules
- Naming conventions
- Git commit standards
- Documentation templates

**Audience**: All agents + developers

**Update frequency**: When adding new languages or updating standards

#### Layer 5: Detailed guide (this file)

**Purpose**: Deep dives, architecture decisions, workflows

**Contents**:
- Architectural rationale
- Multi-agent coordination patterns
- Workflow examples
- Troubleshooting guides

**Audience**: Maintainers + advanced users

**Update frequency**: As needed for significant architectural changes

---

## Multi-agent coordination patterns

### Pattern 1: Sequential workflow

**Use case**: Complex feature requiring multiple specialized agents

```
Feature Request
      ↓
  [Claude]
  Implements core logic
  Opens PR #123
      ↓
  [OpenAI]
  Reviews PR #123
  Suggests improvements
      ↓
  [Gemini]
  Generates test cases
  Adds to PR #123
      ↓
  Human Review
  Merges PR #123
```

**Implementation**:
```bash
# Step 1: Claude implements feature
export ANTHROPIC_API_KEY=sk-ant-...
claude-code --task="Implement user authentication"

# Step 2: OpenAI reviews
export OPENAI_API_KEY=sk-...
openai-agent --task="Review PR #123 for security issues"

# Step 3: Gemini generates tests
export GOOGLE_API_KEY=...
gemini-code --task="Generate comprehensive tests for PR #123"

# Step 4: Human reviews and merges
gh pr review 123
gh pr merge 123
```

**Benefits**:
- Each agent focuses on its strengths
- Clear handoff points
- Human maintains control

**Challenges**:
- Requires coordination between tools
- May be slower than single-agent approach
- Risk of conflicting suggestions

### Pattern 2: Parallel execution

**Use case**: Independent tasks that can run simultaneously

```
Feature Request
      ↓
      ├─→ [Claude] Implements backend API
      ├─→ [OpenAI] Implements frontend UI
      └─→ [Gemini] Writes documentation
      ↓
Human integrates all contributions
```

**Implementation**:
```bash
# Run agents in parallel (separate terminals or CI jobs)
claude-code --task="Implement REST API endpoints" &
openai-agent --task="Create React components" &
gemini-code --task="Generate API documentation" &

wait  # Wait for all to complete

# Human reviews and integrates
git fetch --all
git merge --no-ff origin/feature/api origin/feature/ui origin/feature/docs
```

**Benefits**:
- Faster overall completion
- Parallelizes independent work
- Maximizes agent utilization

**Challenges**:
- Requires careful task decomposition
- Risk of integration conflicts
- Higher complexity in coordination

### Pattern 3: Iterative refinement

**Use case**: Improving existing code through multiple passes

```
Initial Code
      ↓
  [Claude] First pass: Refactor for readability
      ↓
  [OpenAI] Second pass: Optimize performance
      ↓
  [Gemini] Third pass: Add comprehensive documentation
      ↓
  Final refined code
```

**Implementation**:
```bash
# Iteration 1: Readability
claude-code --task="Refactor user_service.py for clarity"
git commit -m "refactor: improve user service readability"

# Iteration 2: Performance
openai-agent --task="Optimize database queries in user_service.py"
git commit -m "perf: optimize user service queries"

# Iteration 3: Documentation
gemini-code --task="Add docstrings to user_service.py"
git commit -m "docs: document user service API"

# Review final result
git diff HEAD~3
```

**Benefits**:
- Incremental improvements
- Each agent sees previous agent's work
- Natural progression from structure → performance → docs

**Challenges**:
- Slower than parallel execution
- Agents may undo each other's changes
- Requires clear stopping criteria

### Pattern 4: Consensus-based decision

**Use case**: Important architectural decisions requiring multiple perspectives

```
Architectural Question
      ↓
      ├─→ [Claude] Proposes solution A
      ├─→ [OpenAI] Proposes solution B
      └─→ [Gemini] Proposes solution C
      ↓
Human evaluates all proposals
      ↓
Selected solution implemented
```

**Implementation**:
```bash
# Collect proposals
claude-code --task="Propose database schema for user system" > claude-proposal.md
openai-agent --task="Propose database schema for user system" > openai-proposal.md
gemini-code --task="Propose database schema for user system" > gemini-proposal.md

# Human reviews and chooses
diff claude-proposal.md openai-proposal.md
diff openai-proposal.md gemini-proposal.md

# Implement chosen solution
implement-solution.sh --based-on=claude-proposal.md
```

**Benefits**:
- Multiple perspectives on complex problems
- Reduces blind spots
- Human makes final call with full context

**Challenges**:
- Time-consuming
- May produce conflicting recommendations
- Requires human expertise to evaluate

---

## Decision log

### Why documentation-driven?

**Decision**: Make AgentMesh a documentation template, not a code framework

**Rationale**:
1. **Flexibility**: Teams can adapt patterns to their stack
2. **Low overhead**: No runtime dependencies or framework lock-in
3. **Educational value**: Demonstrates principles, not prescriptive implementation
4. **Maintainability**: Documentation is easier to keep current than code

**Trade-offs**:
- Less "turnkey" than a full framework
- Requires teams to implement patterns themselves
- No automated orchestration layer

**Date**: 2025-11-26
**Status**: Committed

### Why separate provider files?

**Decision**: Use CLAUDE.md, AGENTS.md, GEMINI.md instead of single AGENTS.md

**Rationale**:
1. **Provider preferences**: Claude Code specifically looks for CLAUDE.md
2. **Context optimization**: Each file can be tailored to agent's context window
3. **Clarity**: Explicit about which agent should read which file
4. **Future-proofing**: Easy to add more providers

**Alternatives considered**:
- Single AGENTS.md with sections → Rejected (less clear, not optimized per-agent)
- No provider files, only canonical docs → Rejected (too verbose for agent entry point)

**Date**: 2025-11-26
**Status**: Committed

### Why EXEC_POLICY.md mandatory?

**Decision**: Require all AgentMesh projects to have EXEC_POLICY.md

**Rationale**:
1. **Safety-critical**: AI agents can execute destructive commands
2. **Compliance**: Many orgs need documented AI policies
3. **Consistency**: Ensures all agents follow same security rules
4. **Auditability**: Clear record of what agents may/may not do

**Enforcement**:
- Pre-commit hooks check for EXEC_POLICY.md
- CI fails if policy compliance script errors
- Human review required for policy changes

**Date**: 2025-11-26
**Status**: Committed

### Why not a Python/Node package?

**Decision**: Distribute as Git template, not PyPI/npm package

**Rationale**:
1. **Cross-language**: Works for Python, Node, Go, Rust, etc.
2. **Customization**: Teams fork and adapt to needs
3. **No dependencies**: No package to maintain or version
4. **Git-native**: Leverages GitHub's template repository feature

**Alternatives considered**:
- Cookiecutter template → Considered for future
- npm/PyPI package → Rejected (language-specific)
- GitHub Action → Considered for CI integration

**Date**: 2025-11-26
**Status**: Committed

---

## Workflow examples

### Example 1: Adding a new feature with tests

**Scenario**: Add email verification to user registration

**Agents involved**: Claude (implementation), Gemini (tests)

**Workflow**:

```bash
# 1. Human creates issue
gh issue create --title "Add email verification" --body "Users should verify email before account activation"

# 2. Claude implements feature
claude-code
> "Implement email verification for user registration.
>  Use time-limited tokens (24h expiry).
>  Reference EXEC_POLICY.md for security requirements."

# Claude creates:
# - src/auth/email_verification.py
# - src/auth/token_generator.py
# - database migration
# - Opens PR #145

# 3. Gemini writes tests
gemini-code
> "Generate comprehensive tests for PR #145 email verification feature.
>  Include edge cases: expired tokens, invalid emails, replay attacks."

# Gemini adds:
# - tests/auth/test_email_verification.py
# - tests/auth/test_token_generator.py
# - Updates PR #145

# 4. Human reviews
gh pr view 145
gh pr checks 145  # Verify CI passes
gh pr review 145 --approve

# 5. Merge
gh pr merge 145 --squash
```

**Outcome**: Feature implemented with tests, human verified, merged safely

### Example 2: Code review with multiple agents

**Scenario**: Security review of authentication module

**Agents involved**: Claude (architecture review), OpenAI (security scan), Gemini (documentation review)

**Workflow**:

```bash
# 1. Trigger reviews in parallel
claude-code --task="Review src/auth/ architecture for SOLID principles" > review-architecture.md &
openai-agent --task="Security audit src/auth/ for OWASP Top 10" > review-security.md &
gemini-code --task="Review src/auth/ documentation completeness" > review-docs.md &

wait

# 2. Consolidate findings
cat review-*.md > consolidated-review.md

# 3. Human prioritizes issues
grep "CRITICAL\|HIGH" consolidated-review.md > priority-issues.md

# 4. Create issues for findings
while read issue; do
  gh issue create --title "$issue" --label security
done < priority-issues.md

# 5. Agents fix issues (supervised)
for issue in $(gh issue list --label security --json number --jq '.[].number'); do
  claude-code --task="Fix security issue #$issue per EXEC_POLICY.md"
done
```

**Outcome**: Comprehensive review from multiple angles, prioritized fixes, tracked in issues

### Example 3: Documentation generation

**Scenario**: Generate comprehensive API documentation for microservice

**Agents involved**: Gemini (primary), Claude (review)

**Workflow**:

```bash
# 1. Gemini generates initial docs
gemini-code
> "Generate complete API documentation for src/api/
>  Include: OpenAPI spec, usage examples, error codes, rate limits"

# Gemini creates:
# - docs/api/openapi.yaml
# - docs/api/README.md
# - docs/api/examples/
# - Opens PR #200

# 2. Claude reviews for accuracy
claude-code
> "Review PR #200 documentation for technical accuracy.
>  Verify all endpoints exist and parameter types match implementation."

# Claude adds review comments to PR #200

# 3. Gemini addresses feedback
gemini-code
> "Address review comments on PR #200"

# 4. Human final review and merge
gh pr view 200
gh pr merge 200
```

**Outcome**: Accurate, comprehensive documentation with multi-agent verification

---

## Integration strategies

### GitHub Actions integration

**Goal**: Run agents in CI/CD with proper security guardrails

**Example workflow**:

```yaml
# .github/workflows/ai-code-review.yml
name: AI Code Review

on:
  pull_request:
    types: [opened, synchronize]

permissions:
  contents: read
  pull-requests: write

jobs:
  claude-review:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3

      - name: Claude architectural review
        env:
          ANTHROPIC_API_KEY: ${{ secrets.ANTHROPIC_API_KEY }}
        run: |
          # Agent runs with read-only access
          claude-code --task="Review PR for architectural issues" \
            --output=review.md

      - name: Post review as comment
        uses: actions/github-script@v6
        with:
          script: |
            const fs = require('fs');
            const review = fs.readFileSync('review.md', 'utf8');
            github.rest.issues.createComment({
              issue_number: context.issue.number,
              owner: context.repo.owner,
              repo: context.repo.repo,
              body: `## 🤖 Claude Code Review\n\n${review}`
            });

  security-scan:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3

      - name: OpenAI security scan
        env:
          OPENAI_API_KEY: ${{ secrets.OPENAI_API_KEY }}
        run: |
          openai-agent --task="Security audit this PR for OWASP Top 10" \
            --output=security.md

      - name: Post security findings
        uses: actions/github-script@v6
        with:
          script: |
            const fs = require('fs');
            const findings = fs.readFileSync('security.md', 'utf8');
            github.rest.issues.createComment({
              issue_number: context.issue.number,
              owner: context.repo.owner,
              repo: context.repo.repo,
              body: `## 🔒 Security Findings\n\n${findings}`
            });
```

**Key points**:
- Agents run on PR events only, not on main branch
- Read-only repository access
- Use GitHub secrets for API keys (short-lived recommended)
- Post results as comments, don't auto-merge

### GitLab CI integration

```yaml
# .gitlab-ci.yml
stages:
  - review

ai-code-review:
  stage: review
  rules:
    - if: '$CI_PIPELINE_SOURCE == "merge_request_event"'
  script:
    - claude-code --task="Review MR for code quality" > review.txt
    - |
      curl --request POST --header "PRIVATE-TOKEN: $GITLAB_TOKEN" \
        --data-urlencode "body=$(cat review.txt)" \
        "$CI_API_V4_URL/projects/$CI_PROJECT_ID/merge_requests/$CI_MERGE_REQUEST_IID/notes"
  when: manual  # Requires human trigger
```

---

## Troubleshooting

### Issue: Agent violates EXEC_POLICY.md

**Symptoms**: Agent attempts destructive command, receives error

**Diagnosis**:
```bash
# Check if policy file exists and is readable
cat docs/EXEC_POLICY.md

# Verify agent has read the policy
grep "EXEC_POLICY" agent-logs.txt
```

**Solutions**:
1. Ensure EXEC_POLICY.md is in docs/ directory
2. Update agent instructions to reference policy explicitly
3. Add pre-commit hook to block prohibited commands:

```bash
# .git/hooks/pre-commit
#!/bin/bash
if git diff --cached | grep -E '(rm -rf|DROP DATABASE)'; then
  echo "ERROR: Prohibited command detected!"
  exit 1
fi
```

### Issue: Agents produce conflicting changes

**Symptoms**: Multiple agents modify same file, merge conflicts

**Diagnosis**:
```bash
# Check which files are contested
git log --all --oneline --graph --decorate

# See conflicting changes
git diff branch1...branch2
```

**Solutions**:
1. **Sequential workflow**: Use Pattern 1 (sequential) instead of Pattern 2 (parallel)
2. **Clear boundaries**: Assign non-overlapping files to each agent
3. **Human integration**: Have human reconcile conflicts before merge

### Issue: Agent context window exceeded

**Symptoms**: Agent fails to process large codebase, incomplete responses

**Diagnosis**:
```bash
# Check codebase size
cloc src/

# Estimate token count (rough)
wc -w src/**/*.py | tail -1
```

**Solutions**:
1. **Scope reduction**: Point agent to specific files/modules
2. **Summary docs**: Create architecture.md summarizing key patterns
3. **Chunking**: Break task into smaller sub-tasks

---

## Advanced topics

### Custom agent implementations

AgentMesh is provider-agnostic. To add a custom agent:

1. **Create provider file**: `MY_AGENT.md`
2. **Follow template**:
```markdown
# ProjectName — MyAgent brief

See docs/AI-AGENTS.md for full guidance.

## Quick summary
[3-5 sentences]

## Essential commands
- Tests: `npm test`
- Lint: `npm run lint`

## Critical policies
- Read docs/EXEC_POLICY.md before any operations
```

3. **Update canonical docs**: Add provider section to docs/AI-AGENTS.md
4. **Test integration**: Verify agent reads file and follows policies

### Measuring agent effectiveness

Track these metrics:

```python
# metrics.py
class AgentMetrics:
    def __init__(self):
        self.pr_count = 0
        self.pr_merged = 0
        self.pr_rejected = 0
        self.avg_review_time = 0
        self.security_issues_found = 0
        self.test_coverage_delta = 0

    def effectiveness_score(self):
        merge_rate = self.pr_merged / self.pr_count if self.pr_count > 0 else 0
        return merge_rate * 100  # % of PRs successfully merged
```

**Target metrics**:
- PR merge rate: >70%
- Average review time: <2 days
- Security issues detected: Track trend
- Test coverage: Should increase over time

---

**Document status**: Living document
**Next review**: 2026-02-26 (3 months)
**Maintainers**: AgentMesh core team
