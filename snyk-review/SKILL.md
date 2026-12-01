---
name: snyk-review
description: "Use when the user requests a Snyk security review, dependency vulnerability scan, SAST/code scan, repository security assessment, or invokes /snyk-review for a local path or GitHub repository."
allowed-tools: [Read, Glob, Grep, Bash, AskUserQuestion]
license: "Apache-2.0"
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
  claude/allowed-tools: [Read, Glob, Grep, Bash, AskUserQuestion]
  codex/allowed-tools: [Read, Glob, Grep, Bash]
  codex/network: true
  codex/sandbox: "workspace-write"
  compatibility: "Claude Code, Codex, OpenCode. Requires network access, Snyk CLI or an installer (npm/brew), and a Snyk account."
  argument-hint: "[path or repo URL]"
---

# /snyk-review

Review the dependencies and source code of the target repository using the Snyk CLI.

## Asking the User for Input

When a step needs a decision, confirmation, or missing value from the user, prefer the agent's interactive prompt/question tool instead of printing a plain-text question and guessing. Use the tool that exists in the current runtime:

- **Claude Code**: use `AskUserQuestion` when available.
- **OpenCode V2**: use the interactive question/prompt tool exposed by the harness when available.
- **Codex**: use Codex's equivalent user-input, prompt, or approval mechanism when available.

Use interactive prompts for choices that affect scope, cost, authentication, installation, or machine state. Do not ask for information that can be safely discovered with available tools.

- **Discrete choices** (for example, which project to scan, whether to install the CLI, or which auth method to use): call the interactive prompt tool with 2-4 labeled options. Put the recommended option first and mark it "(Recommended)".
- **Free-form values** (for example, the Snyk org ID): ask one focused question and allow the user to type the value.
- **Confirmations** (for example, installing the Snyk CLI globally, cloning a remote repo, or running a long scan): ask for explicit approval before continuing.
- **Secrets**: never ask the user to paste a token into the chat. Tell them to set `SNYK_TOKEN` in their environment, then continue once they confirm it is set.
- **Do not ask** for anything you can discover yourself, such as the current directory, whether a manifest exists, or whether `snyk` is installed.
- If no interactive prompt/question tool is available, ask in plain text and stop until the user answers. Do not assume an answer.

## What You Must Do When Invoked

### Step 1 - Resolve the target repository

If the user passed a path/URL, use it. Otherwise use the current working directory (`.`). Confirm the directory exists and contains a project (manifest files like package.json, requirements.txt, pom.xml, go.mod, etc. are helpful but not required).

- If the target is ambiguous, for example the directory holds several unrelated projects or the URL could map to more than one repository, ask the user which one to scan.
- If the target is a URL, confirm the clone location before cloning.

### Step 2 - Ensure Snyk CLI is installed

```bash
if command -v snyk >/dev/null 2>&1; then
  snyk --version
else
  echo "Snyk CLI not found. Ask the user before installing globally."
  if command -v npm >/dev/null 2>&1; then
    echo "Available installer: npm install -g snyk"
  fi
  if command -v brew >/dev/null 2>&1; then
    echo "Available installer: brew tap snyk/tap && brew install snyk"
  fi
  echo "Manual install docs: https://docs.snyk.io/snyk-cli/install-the-snyk-cli"
fi
```

If the CLI is missing, ask the user before installing it. Offer the installer options (npm or brew) and recommend the one that is available. If installation fails, stop and tell the user how to install manually.

### Step 3 - Resolve the Snyk organization ID

Check the `SNYK_ORG_ID` environment variable:

```bash
echo "SNYK_ORG_ID=${SNYK_ORG_ID:-<unset>}"
```

- If `SNYK_ORG_ID` is set and non-empty, use it.
- If it is unset/empty, **ask the user** for the Snyk organization ID with the interactive prompt/question tool (free-form). Do not proceed until a value is provided. Once provided, export it for the session: `export SNYK_ORG_ID=<value>`.

### Step 4 - Authenticate with Snyk (OAuth)

Run the Snyk auth flow to start OAuth login into Snyk:

Skip this step if already authenticated (`SNYK_TOKEN` is set, or `snyk whoami --experimental` succeeds).

On WSL or any headless/remote shell, `snyk auth` often cannot launch a browser, so always capture its output and surface the login URL to the user. Run it in the background, writing output to a log file:

```bash
AUTH_LOG="$(mktemp)"
# On WSL, point BROWSER at wslview (from wslu) if present so the Windows browser opens.
if grep -qi microsoft /proc/version 2>/dev/null && command -v wslview >/dev/null 2>&1; then
  export BROWSER=wslview
fi
snyk auth >"$AUTH_LOG" 2>&1 &
AUTH_PID=$!
sleep 5
# Print the generated login URL so the user can open it manually.
grep -Eo 'https?://[^[:space:]]+' "$AUTH_LOG" | head -n 1
echo "Auth log: $AUTH_LOG (pid $AUTH_PID)"
```

Then:

1. **Print the URL in your reply** (do not rely on the tool output being visible) and tell the user: "If your browser did not open, copy this URL into a browser on your laptop and complete the login."
2. If no URL appears yet, wait a few more seconds and re-read `$AUTH_LOG`.
3. Poll until done: `wait "$AUTH_PID"` (or check `kill -0 "$AUTH_PID"`), then `cat "$AUTH_LOG"` to confirm success. Verify with `snyk whoami --experimental` if available.
4. If auth fails or times out, stop and report the error.

If there is no browser or no interactive terminal, ask the user with the interactive prompt/question tool whether they have a `SNYK_TOKEN` set or can set one, and tell them to export it in their environment. Do not ask them to paste it into the chat.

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

- `snyk auth` requires interactive browser/OAuth; in WSL/headless environments print the login URL for the user to open manually (see Step 4), or set `SNYK_TOKEN`.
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
