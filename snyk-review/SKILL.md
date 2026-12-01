---
name: snyk-review
description: "Use when the user requests a Snyk security review, dependency vulnerability scan, SAST/code scan, repository security assessment, or invokes /snyk-review for a local path or GitHub repository."
allowed-tools: [Read, Glob, Grep, Bash]
license: "UNLICENSED"
metadata:
  author: ddjonline
  triggers:
    - "/snyk-review"
    - "snyk review"
    - "run snyk"
    - "scan dependencies"
    - "dependency vulnerability scan"
    - "code security scan"
    - "SAST scan"
    - "repository security assessment"
  domain: "application-security"
  role: "security-reviewer"
  scope: "local or cloned source repositories; dependency manifests and source code supported by Snyk CLI"
  output-format: "markdown report summarizing dependency vulnerabilities, Snyk Code findings, severity counts, affected packages/files, remediation guidance, overall risk posture, and next steps"
  opencode/autoinvoke: true
  disable-model-invocation: false
  claude/argument-hint: "[path or repo URL]"
  claude/allowed-tools: [Read, Glob, Grep, Bash]
  codex/allowed-tools: [Read, Glob, Grep, Bash]
  codex/network: true
  codex/sandbox: "workspace-write"
  compatibility: "Claude Code, Codex, OpenCode. Requires network access, Snyk CLI or an installer (npm/brew), and a Snyk account."
  argument-hint: "[path or repo URL]"
---

# /snyk-review

Review the dependencies and source code of the target repository using the Snyk CLI.

## What You Must Do When Invoked

### Step 1 - Resolve the target repository

If the user passed a path/URL, use it. Otherwise use the current working directory (`.`). Confirm the directory exists and contains a project (manifest files like package.json, requirements.txt, pom.xml, go.mod, etc. are helpful but not required).

### Step 2 - Ensure Snyk CLI is installed

```bash
if ! command -v snyk >/dev/null 2>&1; then
  echo "Snyk CLI not found. Installing..."
  if command -v npm >/dev/null 2>&1; then
    npm install -g snyk
  elif command -v brew >/dev/null 2>&1; then
    brew tap snyk/tap && brew install snyk
  else
    echo "ERROR: neither npm nor brew available. Install Snyk CLI manually: https://docs.snyk.io/snyk-cli/install-the-snyk-cli"
    exit 1
  fi
fi
snyk --version
```

If installation fails, stop and tell the user how to install manually.

### Step 3 - Resolve the Snyk organization ID

Check the `SNYK_ORG_ID` environment variable:

```bash
echo "SNYK_ORG_ID=${SNYK_ORG_ID:-<unset>}"
```

- If `SNYK_ORG_ID` is set and non-empty, use it.
- If it is unset/empty, **prompt the user** for the Snyk organization ID (ask them to provide it). Do not proceed until a value is provided. Once provided, export it for the session: `export SNYK_ORG_ID=<value>`.

### Step 4 - Authenticate with Snyk (OAuth)

Run the Snyk auth flow to start OAuth login into Snyk:

```bash
snyk auth
```

This opens a browser (or prints a URL) for the user to complete OAuth. Wait for the command to finish successfully before continuing. If auth fails, stop and report the error.

### Step 5 - Dependency scan

Run a dependency vulnerability scan against the target repository using the resolved org ID:

```bash
snyk test --org="$SNYK_ORG_ID" --severity-threshold=low
```

- Run from the target repository directory.
- Capture and summarize the results: number of vulnerabilities found, severities, affected packages, and remediation advice (upgrade paths).
- If no manifest is detected, note that and skip gracefully (or run with `--all-projects`).

For monorepos/multi-project repos, use:

```bash
snyk test --org="$SNYK_ORG_ID" --all-projects
```

### Step 6 - Code scan (SAST)

Run a Snyk Code (SAST) scan against the target repository:

```bash
snyk code test --org="$SNYK_ORG_ID"
```

- Run from the target repository directory.
- Capture and summarize: number of issues, severities, file locations, and remediation guidance.

### Step 7 - Produce a consolidated report

Combine the dependency and code scan results into a single summary for the user:

- **Dependency scan**: vulnerabilities by severity, top affected dependencies, recommended upgrades.
- **Code scan**: issues by severity, top affected files, recommended fixes.
- **Overall risk posture** and next steps.

If either scan found zero issues, state that clearly. If scans failed (e.g., unsupported language), report the failure and suggest alternatives (e.g., `snyk test --unmanaged` for C/C++, `snyk container test` for images).

## Notes & Best Practices

- `snyk auth` requires interactive browser/OAuth; in headless environments use `snyk auth <token>` or set `SNYK_TOKEN`.
- Respect `.snyk` ignore policies and `snyk ignore` entries present in the repo.
- For IaC scanning, additionally run `snyk iac test`.
- For container images, run `snyk container test <image>`.
- Always pass `--org="$SNYK_ORG_ID"` so results are attributed to the correct organization.

## Example invocation

```
/snyk-review                      # review current directory
/snyk-review ./my-app             # review a specific path
/snyk-review https://github.com/org/repo  # clone then review
```
