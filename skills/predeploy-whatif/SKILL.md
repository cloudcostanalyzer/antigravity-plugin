---
name: predeploy-whatif
description: >-
  Use this skill when the user asks to estimate the cost impact of Terraform,
  CloudFormation, Kubernetes/Helm manifests, or planned infrastructure changes
  before deploying, or wants to model Kubernetes namespace removal savings using
  Cloud Cost Analyzer.
---

# Pre-Deploy What-If Cost Check

Evaluate projected infrastructure cost deltas before deployment using Cloud Cost Analyzer (CCA) MCP tools.

## Workflow

1. **Inspect the planned change**
   - Read the relevant IaC files, diffs, Terraform plans, CloudFormation templates, or Kubernetes/Helm manifests in the workspace.
   - Extract concrete resource types, instance/SKU families, counts, regions, storage sizes, and workload requests.
2. **Establish the current baseline**
   - Call `get_cost_breakdown` to capture relevant baseline spend for the affected provider, service, or region.
   - When evaluating Kubernetes changes, call `get_kubernetes_workload_costs` to inspect current cluster and namespace costs.
3. **Run cost simulations**
   - Call `what_if_simulate` with the proposed resource changes to estimate monthly cost impact.
   - When evaluating cluster cleanup or retiring a workload, call `estimate_namespace_removal_savings` for the target namespace.
4. **Compare alternatives and report**
   - Present the baseline spend, projected delta, and total post-change estimate side by side.
   - When appropriate, run an additional `what_if_simulate` comparison for a smaller instance family, right-sized storage, or alternative region.
   - Clearly distinguish modeled estimates returned by CCA from actual billed spend, and avoid inventing prices or benchmarks not returned by tools.

## Safety Guardrails

- This skill is strictly read-only and analytical. Do not apply infrastructure changes or modify cloud resources as part of the estimate.
