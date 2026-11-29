# Tracker

Last updated: 2026-11-29 (after R1)

## Session scores

| Session | Date | Days | Recall | Commands | Mini-lab | Interleave | Interview | Self | Overall |
|---|---|---|---|---|---|---|---|---|---|
| R1 | 2026-11-29 | 1–2 | 2 | 4 | 3 | 2 | 3 | 3 | 3 |

## Topic review schedule

| Topic | Source | Score | Next review | Then |
|---|---|---|---|---|
| Terraform state: GCS bucket, versioning, locking, bucket outside TF, secrets in state | R1 | 2 | 2026-11-30 | 12-02, 12-06, 12-13, 12-29 |
| Node service account: default has Editor, 4 roles, least privilege | R1 | 2 | 2026-11-30 | 12-02, 12-06, 12-13, 12-29 |
| Budget alerts: counted spend after credits (Day 1 finding); alerts don't cap spend | R1 | 2 | 2026-11-30 | 12-02, 12-06, 12-13, 12-29 |
| SLO burn rate: 99.5% → 0.5% budget; 14.4× = 2% in 1 h = 7.2% errors; 6× = 5% in 6 h | Interleave (Day 13) | 2 | 2026-11-30 | 12-02, 12-05 (R7), 12-13, 12-29 |
| Lock file: pins google 6.50.0 + checksums; commit it; `init -upgrade`; per-platform hashes | R1 | 3 | 2026-12-06 | 12-13, 12-29 |
| Zonal vs regional GKE; `node_count` is per zone | R1 | 3 | 2026-12-06 | 12-13, 12-29 |
| `deletion_protection`; `remove_default_node_pool` + `initial_node_count` | R1 | 3 | 2026-12-06 | 12-13, 12-29 |
| Repo layout and `.gitignore` | R1 | 3 | 2026-12-06 | 12-13, 12-29 |
| Terraform workflow; `plan -out` / `apply tfplan`; destroy + verify | R1 | 4 | 2026-12-29 | 2027-01-28 |
| OAuth scopes vs IAM roles; Workload Identity `GKE_METADATA` | R1 | 4 | 2026-12-29 | 2027-01-28 |

## Open weak spots

- Drops the second half of multi-step tasks (bucket versioning, verify after destroy)
- State protection: said DynamoDB and "corruption"; real answer is versioning, GCS locking, bucket outside Terraform, secrets in plain text
- Default node service account has Editor, and every pod on the node can use it
- Missed the real Day 1 budget finding
- Burn-rate maths needed two hints
- Interview answers need repo evidence: bucket name, versions, region, node type, numbers

## New topics after Day 16

None yet.
