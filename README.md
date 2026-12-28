# Cloud Cost Analyzer for Google Antigravity

Official Google Antigravity plugin for [Cloud Cost Analyzer (CCA)](https://cloudcostanalyzer.app) — a multi-tenant FinOps & cloud cost intelligence platform for **AWS, GCP, Azure, Cloudflare, and OpenRouter** (with **Kubernetes** cost visibility and feature-flagged DigitalOcean and Hetzner support).

CCA analyzes data directly from cloud providers using short-lived or encrypted credentials — no long-lived plaintext cloud keys are stored.

## What's Included

### Remote MCP Server (`cca`)

Connects via **Streamable HTTP** to `https://cloudcostanalyzer.app/mcp` with automatic **OAuth 2.1 (CIMD)** sign-in on Antigravity App, CLI, and IDE.

### Bundled Skills

| Skill | Command | Purpose |
| --- | --- | --- |
| **FinOps Cost Audit** | `/finops-cost-audit` | Multi-cloud spend breakdown, allocation coverage, idle resource discovery, and Action Card triage |
| **Pre-Deploy What-If** | `/predeploy-whatif` | Estimate monthly cost deltas for Terraform, CloudFormation, and Kubernetes/Helm changes before deploying |
| **Cost Forecast & Budgets** | `/cost-forecast-and-budgets` | Review spend forecasts, active budget/alert rules, system views, and scheduled report snapshots |

## Installation

Install directly from GitHub with the Antigravity CLI:

```bash
agy plugin install https://github.com/cloudcostanalyzer/antigravity-plugin
```

## Authentication

On **Antigravity App, Antigravity CLI, and Antigravity IDE**, authentication uses OAuth 2.1 with Client ID Metadata Documents (CIMD) via `https://cloudcostanalyzer.app/.well-known/oauth-protected-resource/mcp`.

1. Install the plugin.
2. Run any CCA prompt or skill — Antigravity prompts you to sign in to your Cloud Cost Analyzer account in the browser.
3. Authorize access and start querying your connected cloud accounts.

> **Note:** Cloud Cost Analyzer enforces tenant isolation, workspace plan tier gates, and user role checks on every MCP tool call. Some tools (such as `get_cost_forecast` or mutating Action Card/rule operations) depend on your workspace plan and role.

## Example Prompts

- *"Audit my multi-cloud spend and surface the top savings recommendations"*
- *"Run a pre-deploy What-If cost estimate for my current infrastructure changes"*
- *"Review my cloud cost forecast, active budgets, and Kubernetes workload spend"*

## Read/Write Safety

All bundled skills run read-only workflows by default and require explicit user confirmation before invoking mutating MCP tools (such as dismissing recommendations, triaging or implementing Action Cards, or creating/updating budget rules and alerts).

## Links

- Website: https://cloudcostanalyzer.app
- Repository: https://github.com/cloudcostanalyzer/antigravity-plugin
- License: [MIT](LICENSE)
