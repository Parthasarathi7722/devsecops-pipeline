# DevSecOps Pipeline

A comprehensive, production-ready DevSecOps pipeline that integrates multiple security scanning tools into a unified GitHub Actions workflow. This pipeline automates security checks across the entire development lifecycle, from code commit to container deployment.

![MIT License](https://img.shields.io/badge/License-MIT-blue.svg)
[![GitHub](https://img.shields.io/badge/GitHub-Parthasarathi7722-black?logo=github)](https://github.com/Parthasarathi7722)

## Overview

This project provides an enterprise-grade DevSecOps pipeline that implements a "security as code" approach. It combines seven distinct security scanning stages to catch vulnerabilities early, prevent secrets from being committed, and enforce security gates before deployment.

### Key Features

- **Automated Secret Detection** - Prevents hardcoded credentials from reaching the repository
- **Static Application Security Testing (SAST)** - Identifies code vulnerabilities and patterns
- **Software Composition Analysis (SCA)** - Detects vulnerable dependencies
- **Container Image Scanning** - Identifies vulnerabilities in Docker images
- **Dynamic Application Security Testing (DAST)** - Tests running applications for web vulnerabilities
- **Deployment Gate** - Enforces security standards before production release
- **Pre-commit Integration** - Catches issues before they're committed

## Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                    Git Push / Pull Request                   │
└────────────────────────────┬────────────────────────────────┘
                             │
         ┌───────────────────┼───────────────────┐
         │                   │                   │
         v                   v                   v
    ┌────────┐          ┌────────┐          ┌────────┐
    │Gitleaks│          │Semgrep │          │  Trivy │
    │(Secrets)         │(SAST)   │          │  (SCA) │
    └────────┘          └────────┘          └────────┘
         │                   │                   │
         └───────────────────┼───────────────────┘
                             │
                    ✓ All checks pass
                             │
                             v
                        ┌──────────┐
                        │   Build   │
                        │  Docker   │
                        │   Image   │
                        └──────────┘
                             │
              ┌──────────────┬┴──────────────┐
              │              │               │
              v              v               v
         ┌────────┐      ┌────────┐     ┌────────┐
         │  Trivy │      │ OWASP  │     │ Deploy │
         │ Image  │      │  ZAP   │     │ Gate   │
         │ Scan   │      │(DAST)  │     │        │
         └────────┘      └────────┘     └────────┘
              │              │               │
              └──────────────┬┴──────────────┘
                             │
                   ✓ All scans complete
                             │
                             v
                      ┌────────────┐
                      │ Production │
                      │  Deploy    │
                      │  Ready     │
                      └────────────┘
```

## Quick Start

### Prerequisites

- GitHub repository with GitHub Actions enabled
- Docker installed (for local testing)
- Node.js 20+ (for example application)

### Installation

1. **Clone the repository**

```bash
git clone https://github.com/Parthasarathi7722/devsecops-pipeline.git
cd devsecops-pipeline
```

2. **Copy workflow file**

```bash
mkdir -p .github/workflows
cp .github/workflows/devsecops-pipeline.yml .github/workflows/
```

3. **Install pre-commit hooks**

```bash
pip install pre-commit
pre-commit install
```

4. **Copy configuration files**

```bash
cp .gitleaks.toml .
cp .zap-rules.tsv .
cp .trivyignore .
```

5. **Push to GitHub**

```bash
git add .
git commit -m "feat: add devSecOps pipeline"
git push
```

The pipeline will automatically run on:
- Push to `main` or `develop` branches
- Pull requests to `main` or `develop` branches

> **Note:** Stages 1-3 (Gitleaks, Semgrep, Trivy SCA) and the Deploy Gate are active by default. Stages 4-6 (Build, Container Scan, ZAP DAST) are commented out and require a real application — see [Enabling Build, Container Scan & ZAP DAST](#enabling-build-container-scan--zap-dast) below.

## Pipeline Stages

### 1. Secret Scanning (Gitleaks)

**Tool:** [Gitleaks](https://github.com/gitleaks/gitleaks)

Detects hardcoded secrets, API keys, credentials, and other sensitive information in your codebase.

**Configuration:** `.gitleaks.toml`

**Features:**
- Detects AWS credentials, tokens, private keys
- Database connection strings
- Custom regex patterns
- Allowlist for test fixtures

**Example detection:**
```bash
# This would be flagged
password = "my-secret-password"
aws_access_key_id = "AKIAIOSFODNN7EXAMPLE"
```

### 2. SAST Analysis (Semgrep)

**Tool:** [Semgrep](https://semgrep.dev/)

Performs static application security testing to identify code vulnerabilities, insecure patterns, and policy violations.

**Configuration:** `.semgrep/custom-rules.yml`

**Rule Sets:**
- OWASP Top 10
- Security audit policies
- Custom application rules
- Language: Python, JavaScript, TypeScript, Go, Java

**Example detection:**
```javascript
// SQL Injection - would be flagged
const query = "SELECT * FROM users WHERE id = " + userId;

// Hardcoded credentials - would be flagged
const apiKey = "sk_live_abc123def456";
```

### 3. SCA Analysis (Trivy)

**Tool:** [Trivy](https://github.com/aquasecurity/trivy)

Scans project dependencies for known vulnerabilities in package managers.

**Supported Package Managers:**
- npm / yarn (JavaScript)
- pip / poetry (Python)
- Maven / Gradle (Java)
- Go modules
- Rust cargo
- Ruby gems

**Severity Levels:** CRITICAL, HIGH (configurable)

### 4. Docker Build

**Tool:** Docker Buildx

Builds a Docker image with caching for efficiency.

**Features:**
- Multi-stage builds supported
- GitHub Actions cache integration
- Image saved as artifact for scanning

**Example Dockerfile:** `examples/Dockerfile`

### 5. Container Image Scanning (Trivy)

**Tool:** Trivy

Scans the built Docker image for vulnerabilities in:
- Base OS packages
- Application dependencies
- Configuration issues

**Output:** SARIF format for GitHub Security tab

### 6. Dynamic Testing (OWASP ZAP)

**Tool:** [OWASP ZAP](https://www.zaproxy.org/)

Tests a running instance of your application for web vulnerabilities.

**Configuration:** `.zap-rules.tsv`

**Detected Vulnerabilities:**
- Cross-Site Scripting (XSS)
- SQL Injection
- Missing security headers
- CSRF, XXE, and more

**Baseline Scan:** `-a` flag for standard web app scanning

### 7. Deploy Gate

**Condition:** Only on main branch, on push events

Approves or rejects deployment based on all security checks passing.

**Current Implementation:** Requires all previous jobs to succeed

**Customization:** Add additional approval gates, notifications, or automated deployment

## Enabling Build, Container Scan & ZAP DAST

Stages 4 (Build), 5 (Container Scan), and 6 (ZAP DAST) are commented out in the pipeline because they require a deployable application. Once your application code is in place, follow these steps to enable them.

### Prerequisites

- A `Dockerfile` at the repository root (see `examples/Dockerfile` for a hardened template)
- Application source code (e.g., `package.json`, `src/`, etc.)
- A health endpoint accessible at the port your app exposes (default: `8080`)

### Steps to Enable

1. **Add your application code** to the repository with a root-level `Dockerfile`.

2. **Uncomment the three jobs** in `.github/workflows/devsecops-pipeline.yml`:
   - `build` (Stage 4) — builds and saves the Docker image
   - `trivy-image` (Stage 5) — scans the built image for CVEs
   - `zap-baseline` (Stage 6) — runs OWASP ZAP against the running container

3. **Update the deploy-gate dependencies** to include the new jobs:

```yaml
deploy-gate:
  needs: [ gitleaks, semgrep, trivy-sca, trivy-image, zap-baseline ]
```

4. **Configure ZAP for your application:**
   - Edit `.zap-rules.tsv` to set FAIL/WARN/PASS per alert rule for your app
   - If your app runs on a port other than `8080`, update both the `docker run -p` mapping and the ZAP `target` URL in the `zap-baseline` job
   - Set the `ZAP_GATE` repository variable to `warn` during initial rollout, then switch to `block` once you've triaged baseline findings

5. **Push and verify** — the full 7-stage pipeline will now run on your next push or PR.

### ZAP Scan Modes

| Mode | Use Case |
|------|----------|
| Baseline (`-a` flag) | Fast passive scan — ideal for CI pipelines, catches missing headers, information leaks, and common misconfigurations |
| Full scan | Active scan with attack payloads — use in staging environments only, not recommended for CI due to run time |
| API scan | For REST/GraphQL APIs — pass an OpenAPI spec via `cmd_options: '-a -f openapi -O <spec-url>'` |

To switch from baseline to full scan, replace `zaproxy/action-baseline` with `zaproxy/action-full-scan` in the workflow.

## Configuration Files

### .gitleaks.toml

Configures secret detection patterns and allowlists.

**Key Sections:**
- `[[rules]]` - Custom detection patterns
- `[allowlist]` - Patterns to exclude (test files, docs)
- `[source]` - Scan depth and timeout settings

**Example Configuration:**
```toml
[[rules]]
id = "aws-access-key"
description = "AWS Access Key"
regex = '''(?i)aws_access_key_id\s*=\s*[A-Za-z0-9/+=]+'''
keywords = ["aws_access_key"]
entropy = 3.0

[allowlist]
paths = ["(?i).*test.*", "(?i).*example.*"]
```

### .semgrep/custom-rules.yml

Defines custom SAST rules for your application patterns.

**Rule Structure:**
```yaml
rules:
  - id: rule-id
    pattern-either: [patterns...]
    message: "Error message"
    languages: [python, javascript]
    severity: CRITICAL
    metadata:
      category: security
```

### .zap-rules.tsv

Controls OWASP ZAP alert levels.

**Format:** `RuleID    RuleName    NewAction`

**Actions:**
- `PASS` - Allow
- `WARN` - Warning level
- `FAIL` - Fail pipeline

**Example:**
```
10034    Cross-Site Scripting (Reflected)    FAIL
10037    SQL Injection                        FAIL
10052    X-Frame-Options Header Missing       WARN
```

### .trivyignore

Allows acknowledging and tracking known vulnerabilities.

**Format:**
```
CVE-2021-12345
exp: 2025-12-31
rego: Patched in next release
```

**Best Practices:**
- Always set expiry dates
- Document business justification
- Never ignore CRITICAL severities without approval

## Gating Configuration

Every security stage supports two modes: **block** (fail the pipeline on findings) or **warn** (report findings but allow the pipeline to continue). By default, all gates are set to **block**.

### How Gating Works

Each tool runs in two steps:

1. **Report** — always runs, generates SARIF, uploads to GitHub Security tab regardless of gate mode.
2. **Enforce** — only blocks the pipeline when the gate is set to `block`. When set to `warn`, findings are visible in logs and GitHub Security tab but the pipeline continues.

```
┌──────────┐     ┌───────────────┐     ┌─────────────────────────────┐
│  Scanner │────▶│ Upload SARIF  │────▶│ Gate Mode?                  │
│  runs    │     │ (always)      │     │  block → exit 1 on findings │
└──────────┘     └───────────────┘     │  warn  → log and continue   │
                                       └─────────────────────────────┘
```

### Configuring Gate Modes

Set gate modes via **GitHub Repository Variables** (Settings → Secrets and Variables → Actions → Variables):

| Variable | Default | Options | Effect |
|----------|---------|---------|--------|
| `GITLEAKS_GATE` | `block` | `block` / `warn` | Secrets in git history |
| `SEMGREP_GATE` | `block` | `block` / `warn` | Code vulnerabilities (SAST) |
| `TRIVY_SCA_GATE` | `block` | `block` / `warn` | Vulnerable dependencies |
| `TRIVY_IMAGE_GATE` | `block` | `block` / `warn` | Container image vulnerabilities |
| `ZAP_GATE` | `block` | `block` / `warn` | Runtime vulnerabilities (DAST) |
| `TRIVY_SEVERITY` | `CRITICAL,HIGH` | Any combo of `CRITICAL,HIGH,MEDIUM,LOW` | Severity threshold for Trivy |
| `SEMGREP_SEVERITY` | `ERROR` | `ERROR` / `WARNING` / `INFO` | Severity threshold for Semgrep |

**Example: Start with warn mode during rollout, then tighten:**

```
Week 1:  All gates = warn          (observe findings, triage backlog)
Week 2:  GITLEAKS_GATE = block     (secrets should always block)
Week 3:  SEMGREP_GATE = block      (code vulns now block)
Week 4:  TRIVY_SCA_GATE = block    (dependency vulns now block)
Week 5:  All gates = block         (full enforcement)
```

### Recommended Gating Strategy

| Stage | PR Gate | Deploy Gate | Rationale |
|-------|:---:|:---:|-----------|
| Gitleaks (secrets) | **Block** | **Block** | No acceptable risk for leaked credentials |
| Semgrep CRITICAL | **Block** | **Block** | Exploitable code vulnerabilities |
| Semgrep HIGH | Block | Block | Likely exploitable |
| Semgrep MEDIUM | Warn | Warn | Track but don't block velocity |
| Trivy CRITICAL (fixable) | **Block** | **Block** | Patch available — no excuse |
| Trivy HIGH (fixable) | Warn | Block | Block deploys, not developer PRs |
| ZAP HIGH | **Block** | **Block** | Runtime-exploitable vulnerabilities |
| ZAP MEDIUM | Warn | Warn | Track in weekly review |

### Enforcing Gates via Rulesets (Required Status Checks)

The pipeline alone doesn't prevent force-merging. To make gates truly mandatory, configure **GitHub Rulesets**:

1. Go to **Settings → Rules → Rulesets → New ruleset → New branch ruleset**
2. Set **Ruleset name**: `Security Gates`
3. Set **Enforcement status**: `Evaluate` (to test without blocking) → switch to `Active` when confident
4. **Target branches**: Add `main`
5. Enable the following **Branch rules**:

| Setting | Value | Why |
|---------|-------|-----|
| **Require a pull request before merging** | Min. 1 approval | No direct pushes to main |
| **Dismiss stale pull request approvals** | ✅ | New pushes require re-approval |
| **Require status checks to pass** | `1: Secrets (Gitleaks)`, `2: SAST (Semgrep)`, `3: SCA (Trivy)`, `5: Container Scan (Trivy)`, `6: DAST (OWASP ZAP)` | Pipeline must pass before merge |
| **Require branches to be up to date** | ✅ | Prevents stale branch merges |
| **Block force pushes** | ✅ | Protect branch history |
| **Do not allow bypassing** | ✅ | Even admins can't skip |

> **Note:** GitHub's Rulesets (Settings → Rules) replace the older Branch Protection Rules (Settings → Branches). Rulesets support `Evaluate` mode for safe testing, multiple rules per branch, code scanning alert blocking, and org-wide policies. Use Rulesets for new setups.

This means: **no code reaches main without passing all security gates AND getting human approval.**

### Deploy Gate with Environment Protection

The deploy-gate job uses GitHub Environments for an additional approval layer:

1. Go to **Settings → Environments → New environment** → name it `production`
2. Enable **Required reviewers** → add team leads / security reviewers
3. Optionally add **Wait timer** (e.g., 5 minutes for a cooling-off period)
4. Optionally restrict to specific branches (`main` only)

Now the deploy-gate job will **pause and wait for manual approval** from a designated reviewer before proceeding.

---

## Whitelisting & Exception Handling

Every tool supports whitelisting accepted risks. This is critical — false positives and accepted risks should not block the pipeline permanently.

### Gitleaks Whitelist (`.gitleaks.toml`)

```toml
# Allowlist specific paths (test fixtures, examples, docs)
[allowlist]
paths = [
  '''test/fixtures/.*''',
  '''examples/.*\.example''',
  '''docs/.*'''
]

# Allowlist specific commits (one-time exceptions)
commits = [
  "abc123def456..."
]

# Allowlist specific regex patterns
regexes = [
  '''EXAMPLE_KEY_[A-Za-z0-9]+'''
]
```

### Trivy Whitelist (`.trivyignore`)

```
# Format: CVE-ID
# Always include: justification, expiry date, approver

# CVE-2024-1234: Not exploitable in our usage — reviewed by @security-lead
# Expires: 2026-06-30
CVE-2024-1234

# CVE-2024-5678: No fix available yet — tracking upstream
# Expires: 2026-03-31
CVE-2024-5678
```

**Best practices for `.trivyignore`:**
- Always set an expiry date (review quarterly)
- Document the business justification in a comment
- Require approval from a security reviewer for CRITICAL CVEs
- Commit the file to git so exceptions are auditable

### Semgrep Whitelist (inline `nosemgrep`)

```python
# Suppress a specific rule on a single line
password = os.environ["DB_PASSWORD"]  # nosemgrep: no-hardcoded-credentials

# Suppress all rules on a line
eval(trusted_input)  # nosemgrep
```

For broader exclusions, add to `.semgrep/custom-rules.yml`:

```yaml
rules:
  - id: my-rule
    paths:
      exclude:
        - tests/
        - migrations/
        - generated/
```

### ZAP Whitelist (`.zap-rules.tsv`)

```tsv
# Set specific rules to IGNORE (accepted risk) or WARN (report only)
# Format: RuleID\tAction

10021	IGNORE	# X-Content-Type-Options — handled by CDN
10036	WARN	# Server Leaks Version Information
```

---

## Custom Rule Creation

### Writing Custom Semgrep Rules

Create rules in `.semgrep/custom-rules.yml` for patterns specific to your codebase:

```yaml
rules:
  # Prevent direct database queries (must use ORM)
  - id: no-raw-sql-queries
    patterns:
      - pattern-either:
          - pattern: connection.execute($QUERY)
          - pattern: cursor.execute($QUERY)
          - pattern: db.raw($QUERY)
    message: "Use the ORM instead of raw SQL to prevent injection"
    languages: [python, javascript, typescript]
    severity: ERROR
    metadata:
      category: security
      cwe: "CWE-89: SQL Injection"

  # Enforce environment variable usage for config
  - id: no-hardcoded-urls
    patterns:
      - pattern: |
          $URL = "https://..."
      - metavariable-regex:
          metavariable: $URL
          regex: ".*(api|database|redis|kafka|queue).*"
    message: "Use environment variables for service URLs"
    languages: [python, javascript, typescript, go]
    severity: WARNING

  # Prevent logging sensitive data
  - id: no-logging-sensitive-data
    patterns:
      - pattern-either:
          - pattern: logger.info(..., password=..., ...)
          - pattern: console.log(..., $SENSITIVE, ...)
      - metavariable-regex:
          metavariable: $SENSITIVE
          regex: ".*(password|secret|token|key|credential).*"
    message: "Never log sensitive data — mask or remove before logging"
    languages: [python, javascript]
    severity: ERROR
```

### Writing Custom Gitleaks Rules

Add to `.gitleaks.toml`:

```toml
# Detect internal API tokens
[[rules]]
id = "internal-api-token"
description = "Internal API Token"
regex = '''MYCOMPANY_TOKEN_[A-Za-z0-9]{32,}'''
tags = ["internal", "api"]
keywords = ["MYCOMPANY_TOKEN"]

# Detect Terraform state files (should never be committed)
[[rules]]
id = "terraform-state"
description = "Terraform State File"
path = '''.*\.tfstate$'''
tags = ["terraform", "infrastructure"]
```

### Customizing ZAP Rules

Edit `.zap-rules.tsv` to control which findings block vs warn:

```tsv
# FAIL — these must be fixed before merge
40012	FAIL	# Cross Site Scripting (Reflected)
40014	FAIL	# Cross Site Scripting (Persistent)
40018	FAIL	# SQL Injection
40019	FAIL	# SQL Injection (MySQL)
90021	FAIL	# XPath Injection

# WARN — report but don't block
10010	WARN	# Cookie Without Secure Flag
10015	WARN	# Incomplete Cache-control Header
10037	WARN	# Server Leaks Version Info

# IGNORE — accepted risks
10050	IGNORE	# Retrieved from Cache (informational)
```

---

## Customization

### Adding Custom Semgrep Rules

Edit `.semgrep/custom-rules.yml`:

```yaml
- id: no-hardcoded-db-password
  pattern: password = "..."
  message: Hardcoded database password detected
  severity: CRITICAL
  languages: [python, javascript, typescript]
```

### Adjusting Severity Thresholds

Edit `.github/workflows/devsecops-pipeline.yml`:

```yaml
- name: Run Trivy SCA scan
  with:
    severity: CRITICAL,HIGH,MEDIUM  # Add MEDIUM
```

### Enabling ZAP Advanced Scanning

Modify the ZAP baseline action:

```yaml
- name: Run OWASP ZAP baseline scan
  with:
    cmd_options: '-a -n rules.tsv -c .zap-rules.tsv'
```

### Modifying Deploy Gate Conditions

Edit the `deploy-gate` job:

```yaml
deploy-gate:
  if: github.ref == 'refs/heads/main' && github.event_name == 'push'
  # Add custom approval logic, Slack notifications, etc.
```

## Pre-commit Hooks

Use local pre-commit hooks to catch issues before pushing:

```bash
# Install
pip install pre-commit
pre-commit install

# Run all hooks
pre-commit run --all-files

# Run specific hook
pre-commit run gitleaks --all-files
```

**Included Hooks:**
- Gitleaks (secret detection)
- Semgrep (SAST)
- Trailing whitespace
- JSON/YAML validation
- Private key detection
- Dockerfile linting
- Markdown linting

## Example Dockerfile

A production-ready example is provided in `examples/Dockerfile` demonstrating:

- Multi-stage build optimization
- Non-root user execution
- Alpine base image for minimal attack surface
- Health checks
- Metadata labels
- Security best practices

```dockerfile
FROM node:20-alpine AS builder
# ... build stage
FROM node:20-alpine
RUN addgroup -g 1001 -S nodejs && \
    adduser -S nodejs -u 1001
USER nodejs
EXPOSE 8080
CMD ["node", "dist/index.js"]
```

## Interpreting Results

### GitHub Security Tab

All SARIF reports are uploaded to GitHub's Security tab:

1. Navigate to **Security** → **Code scanning alerts**
2. Review findings by severity
3. Dismiss false positives with explanation
4. Track remediation over time

### Workflow Artifacts

Artifacts are retained for 1 day:

- `docker-image` - Built Docker image TAR
- `zap-report` - OWASP ZAP findings

Download via **Actions** → workflow run → **Artifacts**

### Failure Analysis

If pipeline fails:

1. Check which job failed (Gitleaks, Semgrep, Trivy, ZAP)
2. Click job to see detailed logs
3. Review specific vulnerability details
4. Either fix the issue or update configuration
5. Use `.trivyignore` or `.gitleaks.toml` for accepted risks

## Troubleshooting

### Gitleaks False Positives

Update `.gitleaks.toml` allowlist:

```toml
[allowlist]
paths = [
  "(?i).*test.*",
  "(?i).*mock.*",
  "(?i).*example.*"
]
```

### Docker Build Fails

- Check `Dockerfile` syntax
- Ensure all COPY paths exist
- Review buildx cache settings
- Check Docker registry credentials

### Trivy Timeout

Increase timeout in workflow:

```yaml
- name: Run Trivy SCA scan
  with:
    timeout: 10m
```

### ZAP Scan Issues

- Ensure application starts correctly
- Check port is accessible
- Verify health check endpoint
- Review ZAP rules configuration

## Related Projects

- **[aws-security-notification](https://github.com/Parthasarathi7722/aws-security-notification)** - Automated security alerts for AWS environments
- **[aws-iam-least-privilege](https://github.com/Parthasarathi7722/aws-iam-least-privilege)** - IAM policy generator for least privilege access

## Further Reading

- [DevSecOps Pipeline Blog Post](https://chaostocontrol.ghost.io/) - Detailed walkthrough and concepts
- [OWASP Top 10](https://owasp.org/www-project-top-ten/) - Web application security risks
- [CIS Docker Benchmark](https://www.cisecurity.org/cis-docker-benchmark) - Container hardening
- [GitHub Code Scanning](https://docs.github.com/en/code-security/code-scanning) - Integration guide

## Contributing

Contributions are welcome! Areas for improvement:

- Additional scanning tools integration
- Enhanced reporting
- Custom rule templates
- Infrastructure-as-Code scanning
- Supply chain security enhancements

Please feel free to open issues or submit pull requests.

## License

This project is licensed under the MIT License - see [LICENSE](LICENSE) file for details.

---

**Built with security-first mindset** 🔒

For questions or feedback, visit the [blog post](https://chaostocontrol.ghost.io/) or check out related security projects.
