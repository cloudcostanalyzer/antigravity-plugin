---
name: finops-cost-audit
description: >-
  Use this skill when the user asks to audit multi-cloud spend, break down costs
  by provider or cost group, find idle or underutilized resources, check cost
  allocation coverage, or triage savings recommendations and Action Cards in
  Cloud Cost Analyzer.
---

# FinOps Cost Audit

Run a structured, read-only multi-cloud cost audit using Cloud Cost Analyzer (CCA) MCP tools, then present prioritized, resource-level findings.

## Workflow

1. **Discover connected accounts and overview metrics**
   - Call `list_cloud_accounts` to identify connected providers (AWS, GCP, Azure, Cloudflare, OpenRouter) and account statuses.
   - Call `get_dashboard_stats` to capture headline spend, savings opportunities, and active counts.
2. **Break down spend and allocation coverage**
   - Call `get_cost_breakdown` to analyze spend by provider, service, region, or account.
   - Call `get_allocation_coverage` to surface untagged or unallocated spend.
   - Call `get_cost_group_breakdown` when the user asks about product, team, or environment cost attribution.
3. **Collect optimization opportunities and Action Cards**
   - Call `get_recommendations` to list active right-sizing, idle resource, and unused volume findings.
   - Call `get_action_queue` to inspect prioritized Action Cards, and call `get_action_detail` for the top items the user should evaluate first.
4. **Synthesize an actionable summary**
   - Group findings by impact (estimated monthly savings, resource ID, provider, and confidence/risk notes).
   - Highlight quick wins separately from changes requiring engineering coordination.
   - Note any tier-gated or unavailable tools clearly if CCA returns an access error.

## Safety Guardrails

- Keep this workflow strictly read-only by default.
- **Never** call mutating tools (`dismiss_recommendation`, `accept_action`, `reject_action`, `implement_action`, `rollback_action`) without explicit confirmation from the user naming the specific item and action.
