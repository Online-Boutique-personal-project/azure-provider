# Lab 08 — Azure Monitor and Troubleshooting

**Time:** 90–150 minutes. **Prerequisites:** Labs 05–06. **Cost:** Log ingestion, retention, alerts, and cluster runtime.

## Scenario

You are on call and need to collect evidence to find a cause instead of simply restarting a workload.

## Requirements

1. Enable Azure Monitor/Container Insights using a supported option. Select a workspace and retention period, and check pricing first. Inspect node/Pod metrics and logs for the lab namespace. Do not log secrets or personal data.
2. Create an alert rule with a clear metric, scope, threshold, and evaluation window. Use CPU or another confirmed available metric. Add your own action group/email if desired; do not send notifications outside the lab. Record how you generated a signal and verify the rule/alert status.
3. In the lab namespace, introduce and recover from these issues one at a time: (a) incorrect image tag, (b) readiness probe on the wrong port, (c) a demo workload missing Blob read permission. Record symptoms, `describe`/events/logs evidence, hypothesis, root cause, fix, and post-recovery result. Use synthetic Blob data and a lab-only role; do not remove permissions from another workload.
4. Verify the application works after recovery, stop any load-generating workload, and record cost/cleanup notes.

## Hints

Use `kubectl describe pod`, `kubectl get events --sort-by=.lastTimestamp`, `kubectl logs`, `kubectl rollout status`, and Azure Monitor metrics. Save events early because they are not retained indefinitely. Distinguish the image-pull identity (kubelet) from the Workload Identity used to read Blob. An alert rule is different from an alert instance that has fired.

## Verification

Inspect the Azure Monitor workspace, connection configuration, alert rule, scope, and condition. Use Kubernetes to check the post-recovery state; inspect logs/events or timestamped reports for each incident. If historical evidence is unavailable, mark that incident NOT CHECKED even if the current state is healthy.

## Questions and cleanup

- Why can a Pod be Running but not Ready?
- Why can a correctly configured alert rule have no alert instance?

Delete the alert, action group, and workspace if created exclusively for this lab and no longer used. Check retention, stored data, and costs. Complete project-wide cleanup according to the README.
