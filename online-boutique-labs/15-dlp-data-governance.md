# Lab 15 — DLP and Data Governance with Synthetic Data (Standalone Lab)

**Time:** 3–4 hours. **Prerequisites:** A lab GitHub repository; AKS is optional. **Cost:** Prefer free local tools; dedicated DLP services/licenses are optional and must be priced first. Do not use real identities or customer information.

## Scenario

The team stores logs and exports. You need to detect and prevent synthetic sensitive-looking data from entering the repository or logs, and analyze false positives and ways around the controls.

## Requirements

1. Create fully synthetic fixtures: sample data resembling sensitive formats, harmless fields likely to match, and a test string published by the tool. Define classification, approved storage locations, owner, and retention period. Do not use real secrets, ID numbers, or payment card numbers.
2. Choose a suitable licensed local tool and write a rule to detect sample data. Define inputs/outputs, PR-blocking policy, justified allowlists, and limits on log output. Run the rule against fixtures and compare true/false positives and negatives; record tradeoffs when tuning it. If writing a regex, test positive/negative examples and variants.
3. Integrate the check into PRs without cloud credentials. Prove a positive fixture fails the job and a remediated change passes. Do not upload sensitive data to an external scanning service. Review scan output to ensure it does not print raw sample values.
4. Trace data through repository → CI logs/artifacts → cluster logs → backups. Propose controls, access permissions, and retention at each stage. Test redaction in a demo app/synthetic log and prove useful signals remain.
5. State the scope clearly: scanning repositories/logs is only one part of DLP; it does not automatically control email, endpoints, SaaS, or outbound network traffic. Describe a bypass scenario and an additional control.

## Verification and cleanup

Inspect synthetic fixtures, rules, failing/passing CI runs, and detection results; no sensitive value needs to be read. Check job permissions and artifact retention. If real data was accidentally committed, remove it from Git history and handle it as an incident; do not rewrite shared history casually. A paid DLP license is not required.
