# Enclave Skills

Open, portable [Agent Skills](https://agentskills.io) and Claude Code plugin marketplace by [Enclave](https://enclave.ai).

## Install

### Portable Agent Skills (`npx skills`)

Install all skills:

```bash
npx skills add enclave-ai/skills
```

Install a specific skill:

```bash
npx skills add enclave-ai/skills --skill security-context
```

### Claude Code Plugin Marketplace

Installs the Enclave skills together with the hosted Enclave MCP server (`https://mcp.enclave.ai/`):

```bash
claude plugin marketplace add enclave-ai/skills
claude plugin install enclave@enclave-skills
```

### Direct MCP (Claude Code)

Connect to the hosted Enclave MCP server directly over Streamable HTTP:

```bash
claude mcp add --transport http enclave https://mcp.enclave.ai/
```

See the [Enclave MCP documentation](https://docs.enclave.ai/integrations/mcp) for OAuth sign-in, API key authentication, permissions, and setup instructions for Cursor, Codex, VS Code, and other clients.

### Quickstart Install Guide

Point your agent directly to [`https://enclave.ai/install.md`](https://enclave.ai/install.md) for guided setup instructions.

## Available Skills

### `security-context`

Generates and maintains a concise, repo-specific `SECURITY_CONTEXT.md` at the repository root along with a lightweight `AGENTS.md` pointer so coding agents catch more real vulnerabilities and respect security boundaries when writing code.

- **`init`** — Audits the repo and generates `SECURITY_CONTEXT.md` + `AGENTS.md` pointer.
- **`sync`** — Updates `SECURITY_CONTEXT.md` when security-relevant code drifts.
- **`check`** — Verifies freshness and schema compliance in CI or locally via [`scripts/detect-drift.mjs`](./skills/security-context/scripts/detect-drift.mjs).

### `enclave-setup`

Onboards your user and organization with Enclave over MCP—checks account, integrations, and billing status, guides connecting repositories/cloud/Slack, enables automatic PR reviews, launches an initial scan or workflow, and generates a Stripe Checkout top-up link when credits are low.

### `enclave-security-overview`

Summarizes your organization's security posture from Enclave, covering connected integrations, repositories, PR scan coverage, open verified findings by severity, and billing/credit status.

### `enclave-fix-finding`

Reads a verified Enclave security finding's summary, impact, and proof of concept, patches the root cause in your codebase, adds a regression test, and marks the finding resolved after your confirmation.

### `enclave-pr-security`

Resolves the repository slug and reads Enclave's security analysis for a pull request or merge request—reporting scan status, gate verdict, and flagged concerns with file/line references—and offers to fix them.

### `enclave-triage-findings`

Lists Enclave findings, inspects the referenced code to determine whether each issue is real, already fixed, or a false positive, and updates statuses (`verified`, `resolved`, `discarded`) only after your confirmation.

## Repository Layout

- [`.claude-plugin/marketplace.json`](./.claude-plugin/marketplace.json) — Claude Code plugin marketplace manifest (`enclave-skills`)
- [`.claude-plugin/plugin.json`](./.claude-plugin/plugin.json) — Claude Code plugin manifest (`enclave`)
- [`.mcp.json`](./.mcp.json) — Hosted Enclave MCP server configuration (`https://mcp.enclave.ai/`)
- [`skills/security-context/`](./skills/security-context/SKILL.md) — Portable Agent Skill (`SKILL.md`, [`references/schema.md`](./skills/security-context/references/schema.md), [`scripts/detect-drift.mjs`](./skills/security-context/scripts/detect-drift.mjs))
- [`skills/enclave-setup/`](./skills/enclave-setup/SKILL.md) — Enclave onboarding & initial scan skill
- [`skills/enclave-security-overview/`](./skills/enclave-security-overview/SKILL.md) — Organization security posture overview skill
- [`skills/enclave-fix-finding/`](./skills/enclave-fix-finding/SKILL.md) — Verified finding remediation skill
- [`skills/enclave-pr-security/`](./skills/enclave-pr-security/SKILL.md) — Pull request security scan review skill
- [`skills/enclave-triage-findings/`](./skills/enclave-triage-findings/SKILL.md) — Finding triage skill
- [`SPEC.md`](./SPEC.md) — `SECURITY_CONTEXT.md` specification and design rationale

## License

[MIT](./LICENSE)
