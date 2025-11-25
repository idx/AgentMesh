# AgentMesh — Style Guide

**Version**: 1.0.0
**Last updated**: 2025-11-26
**Purpose**: Code formatting and style conventions for AI agents and human developers.

---

## 📋 Table of contents

1. [Philosophy](#philosophy)
2. [General principles](#general-principles)
3. [Language-specific guides](#language-specific-guides)
4. [Documentation standards](#documentation-standards)
5. [Git commit conventions](#git-commit-conventions)
6. [File organization](#file-organization)
7. [Tooling](#tooling)

---

## Philosophy

### Guiding principles

1. **Consistency over perfection**: Follow existing patterns in the codebase
2. **Readability over cleverness**: Code is read more than written
3. **Automation over manual checking**: Use formatters and linters
4. **Explicit over implicit**: Clear intent beats brevity
5. **Convention over configuration**: Prefer community standards

### Code as communication

Code communicates intent to:
- **Future maintainers** (including yourself in 6 months)
- **AI agents** that assist with development
- **Code reviewers** evaluating changes
- **Runtime systems** executing the logic

Write code that serves all these audiences.

---

## General principles

### Naming conventions

**Variables and functions**: Descriptive and pronounceable
```javascript
// ❌ Bad
const d = new Date();
const yyyymmdstr = dateFormat(d, "yyyy-MM-dd");

// ✅ Good
const currentDate = new Date();
const formattedDate = formatDate(currentDate, "yyyy-MM-dd");
```

**Classes and types**: Nouns describing concepts
```typescript
// ❌ Bad
class DataHandler { }
class Manager { }

// ✅ Good
class UserRepository { }
class AuthenticationService { }
```

**Constants**: ALL_CAPS for true constants
```python
# ❌ Bad
max_items = 100

# ✅ Good
MAX_ITEMS_PER_PAGE = 100
```

### Function guidelines

**Single responsibility**: Functions do one thing well
```python
# ❌ Bad
def process_user_and_send_email(user):
    validate_user(user)
    save_to_database(user)
    send_welcome_email(user)
    log_registration(user)

# ✅ Good
def register_user(user):
    validate_user(user)
    save_to_database(user)

def onboard_new_user(user):
    register_user(user)
    send_welcome_email(user)
    log_registration(user)
```

**Parameter limits**: Prefer 3 or fewer parameters
```typescript
// ❌ Bad
function createUser(
  name: string,
  email: string,
  age: number,
  address: string,
  phone: string
) { }

// ✅ Good
interface UserData {
  name: string;
  email: string;
  age: number;
  address: string;
  phone: string;
}

function createUser(userData: UserData) { }
```

**Return early**: Reduce nesting with guard clauses
```javascript
// ❌ Bad
function processPayment(payment) {
  if (payment) {
    if (payment.amount > 0) {
      if (payment.isValid()) {
        return executePayment(payment);
      }
    }
  }
  return null;
}

// ✅ Good
function processPayment(payment) {
  if (!payment) return null;
  if (payment.amount <= 0) return null;
  if (!payment.isValid()) return null;

  return executePayment(payment);
}
```

### Error handling

**Explicit errors over silent failures**:
```python
# ❌ Bad
def parse_config(filename):
    try:
        return json.load(open(filename))
    except:
        return {}  # Silent failure

# ✅ Good
def parse_config(filename):
    try:
        with open(filename, 'r') as f:
            return json.load(f)
    except FileNotFoundError:
        raise ConfigurationError(f"Config file not found: {filename}")
    except json.JSONDecodeError as e:
        raise ConfigurationError(f"Invalid JSON in {filename}: {e}")
```

---

## Language-specific guides

### JavaScript / TypeScript

**Formatter**: Prettier (mandatory)
```json
// .prettierrc
{
  "semi": true,
  "trailingComma": "es5",
  "singleQuote": true,
  "printWidth": 100,
  "tabWidth": 2
}
```

**Linter**: ESLint with recommended rules
```json
// .eslintrc.json
{
  "extends": [
    "eslint:recommended",
    "plugin:@typescript-script/recommended"
  ],
  "rules": {
    "no-console": "warn",
    "no-unused-vars": "error",
    "@typescript-eslint/no-explicit-any": "error"
  }
}
```

**Naming**:
- Variables/functions: `camelCase`
- Classes/interfaces: `PascalCase`
- Constants: `UPPER_SNAKE_CASE`
- Private members: `_prefixedCamelCase`

**Example**:
```typescript
const MAX_RETRIES = 3;

interface UserProfile {
  userId: string;
  displayName: string;
}

class AuthenticationService {
  private _apiKey: string;

  async authenticateUser(profile: UserProfile): Promise<boolean> {
    // Implementation
  }
}
```

**Commands**:
```bash
# Format
npx prettier --write "src/**/*.{js,ts,json}"

# Lint
npx eslint src/

# Type check
npx tsc --noEmit
```

---

### Python

**Formatter**: Black (mandatory)
```toml
# pyproject.toml
[tool.black]
line-length = 100
target-version = ['py39', 'py310', 'py311']
```

**Linter**: Ruff or Flake8
```toml
# pyproject.toml
[tool.ruff]
line-length = 100
select = ["E", "F", "I", "N", "W"]
ignore = ["E501"]  # Black handles line length
```

**Type hints**: Required for all public functions
```python
from typing import Optional, List, Dict

def fetch_users(
    limit: int,
    offset: int = 0,
    filters: Optional[Dict[str, str]] = None
) -> List[UserModel]:
    """
    Fetch users from the database with pagination.

    Args:
        limit: Maximum number of users to return
        offset: Number of users to skip
        filters: Optional filtering criteria

    Returns:
        List of user model instances

    Raises:
        DatabaseError: If database connection fails
    """
    # Implementation
```

**Naming**:
- Variables/functions: `snake_case`
- Classes: `PascalCase`
- Constants: `UPPER_SNAKE_CASE`
- Private members: `_prefixed_snake_case`

**Docstrings**: Google style
```python
class DataProcessor:
    """Processes raw data for analysis.

    This class handles data validation, transformation, and aggregation
    for analytical pipelines.

    Attributes:
        config: Processing configuration
        cache: Optional result cache
    """

    def process_batch(self, items: List[Item]) -> ProcessResult:
        """Process a batch of items.

        Args:
            items: List of items to process

        Returns:
            Processing result with statistics

        Raises:
            ValidationError: If items contain invalid data
        """
        pass
```

**Commands**:
```bash
# Format
black .

# Lint
ruff check .
# or: flake8

# Type check
mypy --strict src/

# All together
black . && ruff check . && mypy src/
```

---

### Go

**Formatter**: gofmt (built-in)
```bash
gofmt -w .
```

**Linter**: golangci-lint
```yaml
# .golangci.yml
linters:
  enable:
    - gofmt
    - govet
    - staticcheck
    - errcheck
```

**Naming**: Follow Go conventions
- Exported: `PascalCase`
- Unexported: `camelCase`
- Acronyms: `HTTP`, `ID`, `URL`

**Example**:
```go
package service

// UserID represents a unique user identifier.
type UserID string

// HTTPClient handles HTTP requests.
type HTTPClient struct {
    baseURL string
    timeout time.Duration
}

// FetchUser retrieves a user by ID.
func (c *HTTPClient) FetchUser(id UserID) (*User, error) {
    // Implementation
}
```

---

### Rust

**Formatter**: rustfmt
```toml
# rustfmt.toml
max_width = 100
edition = "2021"
```

**Linter**: clippy
```bash
cargo clippy -- -D warnings
```

**Naming**: Follow Rust conventions
- Types/traits: `PascalCase`
- Functions/variables: `snake_case`
- Constants: `SCREAMING_SNAKE_CASE`
- Lifetimes: `'short`

**Example**:
```rust
const MAX_BUFFER_SIZE: usize = 1024;

pub struct UserRepository {
    db_pool: Pool,
}

impl UserRepository {
    pub fn new(db_pool: Pool) -> Self {
        Self { db_pool }
    }

    pub async fn find_by_id(&self, user_id: &str) -> Result<Option<User>> {
        // Implementation
    }
}
```

---

## Documentation standards

### Code comments

**When to comment**:
- Why, not what: Explain rationale, not obvious behavior
- Complex algorithms: Describe approach at high level
- Workarounds: Explain why and link to issue
- TODOs: Include assignee and issue number

```typescript
// ❌ Bad: States the obvious
// Increment counter by 1
counter++;

// ✅ Good: Explains why
// Use exponential backoff to avoid overwhelming the API
// during high-traffic periods (see issue #234)
const delay = Math.pow(2, retryCount) * 1000;
```

### README files

Every module/package should have a README with:

1. **Purpose**: What does this module do?
2. **Usage**: Quick start example
3. **API**: Key functions/classes
4. **Dependencies**: External requirements
5. **Testing**: How to run tests

**Template**:
```markdown
# Module Name

Brief one-line description.

## Purpose

Detailed explanation of what this module does and why it exists.

## Usage

\`\`\`python
from module import Component

component = Component(config)
result = component.process(data)
\`\`\`

## API

### `Component`

Main component for processing data.

**Methods**:
- `process(data)`: Processes input data
- `validate(data)`: Validates input format

## Dependencies

- `requests >= 2.28.0`
- `pydantic >= 2.0.0`

## Testing

\`\`\`bash
pytest tests/module_tests/
\`\`\`
```

---

## Git commit conventions

### Conventional Commits

Follow the [Conventional Commits](https://www.conventionalcommits.org/) specification:

```
<type>[optional scope]: <description>

[optional body]

[optional footer(s)]
```

### Commit types

| Type | Description | Example |
|------|-------------|---------|
| `feat` | New feature | `feat(auth): add OAuth2 login` |
| `fix` | Bug fix | `fix(api): handle null user error` |
| `docs` | Documentation | `docs(readme): update install steps` |
| `style` | Code style changes | `style(lint): fix formatting issues` |
| `refactor` | Code restructuring | `refactor(db): simplify query logic` |
| `perf` | Performance improvement | `perf(parser): optimize regex patterns` |
| `test` | Add/update tests | `test(auth): add login edge cases` |
| `chore` | Build/tooling changes | `chore(deps): update dependencies` |

### Good commit examples

```bash
# ✅ Clear and specific
feat(user-service): add email verification endpoint

Implements email verification with time-limited tokens.
Tokens expire after 24 hours.

Closes #123

# ✅ Breaking change marker
feat(api)!: change authentication to OAuth2

BREAKING CHANGE: Basic auth is no longer supported.
All clients must migrate to OAuth2.

Migration guide: docs/oauth-migration.md
```

### Bad commit examples

```bash
# ❌ Vague
fix: fixed bug

# ❌ Too broad
chore: various updates

# ❌ Missing type
updated readme file
```

---

## File organization

### Project structure

```
project/
├── src/                    # Source code
│   ├── components/        # Reusable components
│   ├── services/          # Business logic services
│   ├── utils/             # Utility functions
│   ├── types/             # Type definitions (TS)
│   └── main.ts            # Entry point
├── tests/                 # Test files
│   ├── unit/              # Unit tests
│   ├── integration/       # Integration tests
│   └── fixtures/          # Test data
├── docs/                  # Documentation
├── scripts/               # Utility scripts
└── config/                # Configuration files
```

### File naming

**Consistency**:
- Use same convention throughout project
- Match language conventions (Python: `snake_case.py`, JS: `camelCase.ts`)

**Descriptive names**:
```
# ❌ Bad
utils.py
stuff.ts
handler.go

# ✅ Good
date_formatter.py
userAuthentication.ts
httpRequestHandler.go
```

---

## Tooling

### Required tools by language

| Language | Formatter | Linter | Type checker |
|----------|-----------|--------|--------------|
| JavaScript/TypeScript | Prettier | ESLint | TypeScript |
| Python | Black | Ruff/Flake8 | mypy |
| Go | gofmt | golangci-lint | built-in |
| Rust | rustfmt | clippy | built-in |

### Pre-commit hooks

**Setup** (using pre-commit framework):
```yaml
# .pre-commit-config.yaml
repos:
  - repo: https://github.com/pre-commit/pre-commit-hooks
    rev: v4.5.0
    hooks:
      - id: trailing-whitespace
      - id: end-of-file-fixer
      - id: check-yaml
      - id: check-added-large-files

  - repo: https://github.com/psf/black
    rev: 23.12.0
    hooks:
      - id: black

  - repo: https://github.com/charliermarsh/ruff-pre-commit
    rev: v0.1.8
    hooks:
      - id: ruff
```

**Install**:
```bash
pip install pre-commit
pre-commit install
```

### Editor configuration

**EditorConfig** (works across editors):
```ini
# .editorconfig
root = true

[*]
charset = utf-8
end_of_line = lf
insert_final_newline = true
trim_trailing_whitespace = true

[*.{js,ts,json}]
indent_style = space
indent_size = 2

[*.{py,go,rs}]
indent_style = space
indent_size = 4

[*.md]
trim_trailing_whitespace = false
```

---

## Enforcement

### CI checks

All PRs must pass:
```yaml
# .github/workflows/code-quality.yml
name: Code Quality

on: [pull_request]

jobs:
  lint:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - name: Run linters
        run: |
          npm run lint
          black --check .

  type-check:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - name: Type checking
        run: |
          npx tsc --noEmit
          mypy src/
```

### Code review checklist

Reviewers should verify:
- [ ] Code follows style guide
- [ ] Formatters have been run
- [ ] No linter warnings
- [ ] Type checking passes
- [ ] Commit messages follow convention
- [ ] New code has tests
- [ ] Documentation updated if needed

---

**Document status**: Enforced standard
**Next review**: 2026-02-26 (3 months)
**Maintainers**: AgentMesh community
