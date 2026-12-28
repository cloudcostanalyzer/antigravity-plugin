---
name: cost-forecast-and-budgets
description: >-
  Use this skill when the user asks to review cloud cost forecasts, investigate
  spend anomalies, inspect active budgets or custom alert rules, check system
  views, or review scheduled FinOps report snapshots in Cloud Cost Analyzer.
---

# Cost Forecast & Budgets

Review projected spend, budget rules, anomalies, and recurring report snapshots using Cloud Cost Analyzer (CCA) MCP tools.

## Workflow

1. **Retrieve forecast and overview data**
   - Call `get_cost_forecast` to inspect projected spend and trend ranges (note clearly if the workspace plan does not include forecasting).
   - Call `get_system_view` when a saved or standard executive/FinOps view is relevant to the user's question.
2. **Inspect active rules, budgets, and templates**
   - Call `list_custom_rules` to review configured budgets, threshold rules, and anomaly alerts.
   - Call `list_rule_templates` if the user wants ideas for additional guardrail or budget rules.
3. **Check scheduled report snapshots**
   - Call `list_scheduled_reports` to identify active recurring reports.
   - Call `get_scheduled_report_snapshot` for the latest relevant snapshot when summarizing recent historical reviews.
4. **Report status and recommendations**
   - Summarize projected spend against active budgets and call out any approaching or exceeded thresholds.
   - Surface missing guardrails (for example, unmonitored providers or missing budget alerts) as concrete proposals.

## Safety Guardrails

- Keep inspection read-only by default.
- **Never** call mutating tools (`create_custom_rule`, `update_custom_rule`, `create_custom_alert`) without explicit user confirmation of the exact rule parameters, thresholds, and notification targets.
