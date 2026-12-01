# snyk-review

An agent skill that runs a Snyk security review on a local or cloned repository. It scans dependencies and source code with the Snyk CLI and returns one consolidated Markdown report.

Works with **Claude Code**, **OpenCode**, and **Codex**. The skill is a single `SKILL.md` file, so the same file installs into each tool.

## Overview

`/snyk-review` does three things:

1. **Dependency scan**: finds known vulnerabilities in your manifests and lockfiles (`snyk test`).
2. **Code scan (SAST)**: finds insecure patterns in your source code (`snyk code test`).
3. **Consolidated report**: merges both results into one summary with severity counts, affected packages and files, upgrade or fix guidance, an overall risk posture, and next steps.

The skill runs the Snyk CLI for you. It installs the CLI if it is missing, checks your organization ID, and authenticates before it scans.

### Scope

- Local directories or cloned source repositories.
- Dependency manifests and source code that the Snyk CLI supports (npm, pip, Maven, Go modules, and others).
- Monorepos with multiple projects (uses `--all-projects`).

Not covered by default: IaC, containers, and unmanaged C/C++. The skill mentions the extra commands for these, but does not run them unless you ask.

## Workflow

| Step | What happens | Command |
|------|--------------|---------|
| 1. Resolve target | Uses the path or URL you passed, or the current directory. Confirms it exists. | — |
| 2. Ensure Snyk CLI | Installs via npm or Homebrew if `snyk` is missing. Stops with install instructions if neither is available. | `npm install -g snyk` or `brew install snyk` |
| 3. Resolve org ID | Uses `SNYK_ORG_ID` if set. Otherwise asks you for it. | `export SNYK_ORG_ID=<value>` |
| 4. Authenticate | Starts Snyk OAuth login. Use `SNYK_TOKEN` in headless environments. | `snyk auth` |
| 5. Dependency scan | Scans dependencies at low severity and up. Uses `--all-projects` for monorepos. | `snyk test --org="$SNYK_ORG_ID" --severity-threshold=low` |
| 6. Code scan | Runs Snyk Code (SAST) on the repository. | `snyk code test --org="$SNYK_ORG_ID"` |
| 7. Report | Writes the consolidated report. States clearly when a scan finds nothing. | — |

If a scan fails, for example on an unsupported language, the report says so and suggests an alternative such as `snyk test --unmanaged`.

## Prerequisites

- A Snyk account and an organization ID (found in the Snyk web app under your organization settings).
- Network access, so the CLI can reach Snyk.
- npm or Homebrew, or the Snyk CLI already installed.
- Authentication: either an interactive `snyk auth` in a browser, or a `SNYK_TOKEN` environment variable for headless use.

## Installation

Copy the skill folder into the location your tool reads from. The folder name must be `snyk-review` and must contain `SKILL.md`.

Clone the repository once:

```bash
git clone https://github.com/<your-org>/snyk-review-skill.git
cd snyk-review-skill
```

### Claude Code

Install for yourself (available in every project):

```bash
mkdir -p ~/.claude/skills/snyk-review
cp snyk-review/SKILL.md ~/.claude/skills/snyk-review/
```

Or install for one project only (commit it to share with the team):

```bash
mkdir -p .claude/skills/snyk-review
cp snyk-review/SKILL.md .claude/skills/snyk-review/
```

Start a new Claude Code session, then run `/snyk-review`.

### OpenCode

OpenCode reads skills from its own skill directory and also from the Claude-compatible `.claude/skills/` locations. Pick one:

```bash
# Global
mkdir -p ~/.config/opencode/skill/snyk-review
cp snyk-review/SKILL.md ~/.config/opencode/skill/snyk-review/

# Or per project
mkdir -p .opencode/skill/snyk-review
cp snyk-review/SKILL.md .opencode/skill/snyk-review/
```

Restart OpenCode so it picks up the new skill. The `opencode/autoinvoke: true` metadata in the skill lets OpenCode load it when you ask for a security scan.

### Codex

Install into Codex's skills directory:

```bash
mkdir -p ~/.codex/skills/snyk-review
cp snyk-review/SKILL.md ~/.codex/skills/snyk-review/
```

Restart Codex. The skill's metadata sets the Codex sandbox to `workspace-write` and enables network access, because the scans need both.

> Skill discovery paths can change between tool versions. If a tool does not list the skill, check that tool's current documentation for its skills directory.

### Verify the install

Ask the agent for a scan, for example "run a Snyk review on this repo", or invoke `/snyk-review` directly. The agent should announce the Snyk CLI version and ask for your org ID if `SNYK_ORG_ID` is not set.

## Example usage

```text
/snyk-review                               # review the current directory
/snyk-review ./my-app                      # review a specific local path
/snyk-review https://github.com/org/repo   # review a GitHub repository
```

Natural-language triggers also work, for example:

- "run snyk on this project"
- "scan the dependencies for vulnerabilities"
- "do a SAST scan of ./services/api"

### Environment setup

```bash
export SNYK_ORG_ID=<your-org-id>

# Headless or CI: authenticate with a token instead of the browser flow
export SNYK_TOKEN=<your-token>
```

### What the report contains

- **Dependency scan**: vulnerability count by severity, top affected packages, and recommended upgrades.
- **Code scan**: issue count by severity, top affected files, and recommended fixes.
- **Overall risk posture** and prioritized next steps.
- Notes on any scan that failed or was skipped.

## Notes

- Snyk respects `.snyk` policy files and `snyk ignore` entries in the repository, so ignored findings do not appear.
- For a repository URL, the example flow clones the repository before scanning. The clone step is not spelled out as a command in `SKILL.md`, so the agent has to choose how to clone it.
- Results are attributed to the organization in `SNYK_ORG_ID`. Scan results go to Snyk's service, as with any `snyk` CLI run.

## License

Apache License 2.0. See [LICENSE](LICENSE).
