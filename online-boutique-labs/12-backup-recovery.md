# Lab 12 — Backup, Restore, and Data Verification

**Time:** 3–5 hours. **Prerequisites:** AKS Lab 05 and GitOps Lab 09; a separate **sample** database workload in the cluster with synthetic data. **Cost:** PVC/disk and backup storage; Azure Backup managed service is not required. Do not use real data or back up to shared resources.

## Scenario

Online Boutique does not currently have a relational database for practicing persistent order data. Run a separate sample PostgreSQL workload to learn about data, backup, and restore, then relate the exercise to Boutique.

## Requirements

1. Design a sample database in namespace `data-lab`: a dedicated PVC, NetworkPolicy, ServiceAccount, and demo secrets. Do not expose the database to the Internet. Choose a trusted image and pin its version/digest; set requests/limits. One instance is for learning and is not HA.
2. Create synthetic tables and at least two timestamped data points. Set RPO/RTO goals for the exercise and record the restore point; a periodic dump is not automatically point-in-time recovery.
3. Back up using a tool compatible with the database version and store it separately from the source PVC. Configure encryption and minimum read/write permissions for the backup location. If using Blob, use Entra/Workload Identity where supported; do not hardcode keys. Record schedule, retention, inventory, and timestamps; consider abuse of permissions to delete/write backups.
4. Restore into a **separate target database**; do not overwrite the source. Compare row counts, sample values, and timestamps. Record elapsed time and data loss based on known data. Test an incomplete/invalid backup and record the failure signal. Do not claim RTO/RPO targets were met without measurement.
5. Write a runbook to recreate the workload with GitOps, restore data from backup, test the app, and clean up the target namespace. Git/Argo CD does not restore runtime data by itself.

## Hints

Use the PostgreSQL `pg_dump`/`pg_restore` documentation for the selected version; logical backups and snapshots have different consistency boundaries. Consider TLS, permissions, storage retention, and credential rotation. If AKS is destroyed, a PVC and its zone/disk may be deleted depending on reclaim policy; check first. Azure Backup is not required if quota/cost is unsuitable.

## Verification and cleanup

Inspect PVC configuration, backup location/permissions, logs for data exposure, and backup/restore times. Compare synthetic data in source and target. The reviewer needs appropriate Kubernetes/data permissions; otherwise mark NOT CHECKED. Evidence must show an actual restore, not just a backup file. Delete the target DB and synthetic backup according to the retention plan; check for leftover PVs/disks and Blob objects.

## Hints by level

- **Start here:** draw two separate databases, `source` and `restore`. Create synthetic data such as `(id, created_at, status)`. Record the PostgreSQL version, DB/user, PVC, times of two writes, and backup location; never record a password.
- **Next hint:** read about the custom format for `pg_dump` and `pg_restore`. Separate backup-creation permissions from backup-read permissions. Use a Kubernetes Secret for the demo with appropriate RBAC, and remember that a Secret is not automatically a vault. Do not put values in Git or shell history. The backup location must survive deletion of the source PVC and meet encryption/permission requirements.
- **Checkpoint:** compare `COUNT(*)` and synthetic data IDs/timestamps between source and target after restore. Record the latest backup time, incident time, and recovery duration. A single logical dump does not provide PITR automatically. If the databases differ in version or permissions are missing, inspect redacted logs; do not overwrite the source.
