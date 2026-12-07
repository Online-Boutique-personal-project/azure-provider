# Lab 13 — Disaster Recovery, Business Continuity, and Reliability

**Time:** 3–5 hours across multiple sessions. **Prerequisites:** Labs 06, 09, 10, and 12; a verified backup. **Cost:** Cluster runtime, rebuild, and backup; do not keep a second cluster running continuously.

## Scenario

Simulate losing a workload or lab environment. Identify the minimum services needed, restore them, and measure the result within one region.

## Requirements

1. Define a Boutique user journey, availability/latency SLI, SLO target, and measurement method. Record that a short exercise does not prove a long-term SLO. Create a dependency table with degraded modes, RTO/RPO targets, and owners.
2. Run a workload failure exercise in the lab namespace: record a baseline, break readiness or stop a recoverable backend, inspect dashboards/traces/logs, identify impact, and follow the runbook. Record a UTC timeline, hypothesis, evidence, recovery, and improvement.
3. Optional **destructive DR exercise:** after defining scope and verifying backups, review the lab stack's Terraform destroy plan, state/backend, images, and secrets; restore the cluster, bootstrap Argo CD, restore the sample database, and test the user journey. If not ready, write a tabletop runbook and mark the live exercise NOT PERFORMED.
4. Measure recovery from incident start until the journey works; compare data before/after to estimate data loss. Compare results with the RTO/RPO targets and document any gaps. Design cross-region failover on paper, including DNS, data, secrets, quota, and cost; do not claim regional failover was tested.
5. Write a blameless postmortem: impact, detection, timeline, root cause, recovery, two preventive actions with owners/due dates, and how to verify them.

## Verification and cleanup

Use Git commits, Terraform plan/run, Argo status, dashboards, logs/events, and timestamped restore results. Do not infer RTO/RPO from configuration. If data is missing or the exercise was tabletop only, mark actual DR NOT CHECKED. After the exercise, clean up lab resources according to plan and check costs. Do not destroy resources outside the lab.
