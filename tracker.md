# Tracker

Last updated: 2026-12-05 (after R4)

## Session scores

| Session | Date | Days | Recall | Commands | Mini-lab | Interleave | Interview | Self | Overall |
|---|---|---|---|---|---|---|---|---|---|
| R1 | 2026-11-29 | 1–2 | 2 | 4 | 3 | 2 | 3 | 3 | 3 |
| R2 | 2026-12-01 | 3–4 | 3 | 3 | 4 | 5 | 3 | 3 | 3 |
| R3 | 2026-12-03 | 5–6 | 3 | 3 | 4 | 4 | 4 | 2 | 3 |
| R4 | 2026-12-05 | 7 + tools | 4 | 4 | 3 | 5 | 3 | 1 | 3 |

## Due next

| Date | Topics |
|---|---|
| Sun 6 Dec | Warm-up: gke-guard, exit-code conventions, deletion_protection / default pool, repo layout · **R5** (Days 8–9: Terraform GKE, Workload Identity, Argo CD) |
| Tue 8 Dec | Terraform state, probes, core objects, NetworkPolicy + CNI, Secrets in production |

## Topic review schedule

| Topic | Source | Last score | Next review | Then |
|---|---|---|---|---|
| gke-guard: cost guard, warns if a cluster is running; exit 0 clean / 1 found / 2 couldn't check | R3, R4 | 2 | 2026-12-06 | 12-08, 12-12, 12-19, 01-04 |
| Exit-code conventions; gke-guard vs slo-report inconsistency | R4 | 2 | 2026-12-06 | 12-08, 12-12, 12-19, 01-04 |
| Log parser: numbers (91 ms avg vs 1140 ms p99, 3.2% 5xx), streaming, bad lines | R4 | 3 | 2026-12-12 | 12-19, 01-04 |
| slo-report: Prometheus API, allowed = (1−obj)×total, remaining%, exit 0/1/2 | R4 | 3 | 2026-12-12 | 12-19, 01-04 |
| Testing: monkeypatch (gke-guard) vs dependency injection (slo-report) | R4 | 3 | 2026-12-12 | 12-19, 01-04 |
| venv: `source app/.venv/bin/activate`; per-tool tests `(cd tools/x && python -m pytest -q)` | R4 | 3 | 2026-12-12 | 12-19, 01-04 |
| pytest fixtures, `-k`, exit code 5 | R4 | 4 | 2027-01-04 | 2027-02-03 |
| Linter vs tests; ruff E,F,W,I,UP | R4 | 4 | 2027-01-04 | 2027-02-03 |
| Nearest-rank p99 with empty guard | R4 | 4 | 2027-01-04 | 2027-02-03 |
| Budget finding: after credits → ₹0, never alerted; now before credits | R1–R4 | 5 | 2027-01-04 | 2027-02-03 |
| Helm chart structure: version vs appVersion; values; 4 templates | R3, R4 | 4 | 2027-01-04 | 2027-02-03 |
| Model trained in the build (same pinned scikit-learn) | R3, R4 | 4 | 2027-01-04 | 2027-02-03 |
| Zonal vs regional GKE; what stops during a CP upgrade | R1, R4 | 5 | 2027-01-04 | 2027-02-03 |
| Habit: every change gets a check command | R1–R3 | 2 → improving | every session | |
| `deletion_protection`; `remove_default_node_pool` + `initial_node_count` | R1 | 3 | 2026-12-06 | 12-13, 12-29 |
| Repo layout and `.gitignore` | R1 | 3 | 2026-12-06 | 12-13, 12-29 |
| Terraform state: GCS, versioning, locking, outside TF, **secrets** | R1, R2 | 3 | 2026-12-08 | 12-15, 12-31 |
| Probes: readiness = out of endpoints; liveness = restart; startup gates both | R2 | 3 | 2026-12-08 | 12-15, 12-31 |
| Core objects: Deployment → ReplicaSet → Pods; Service by label | R2 | 3 | 2026-12-08 | 12-15, 12-31 |
| NetworkPolicy needs CNI enforcement (Dataplane V2; kindnet didn't) | R2 | 3 | 2026-12-08 | 12-15, 12-31 |
| Secrets in production: base64, KMS, RBAC, Secret Manager | R2 | 3 | 2026-12-08 | 12-15, 12-31 |
| x509: same-name cluster, new CA, stale kubeconfig | R2, R3 | 3 | 2026-12-10 | 12-17, 01-02 |
| Artifact Registry: path with repo `iris`, configure-docker, push, `images list` | R3 | 3 | 2026-12-10 | 12-17, 01-02 |
| Capabilities-gated templates (ServiceMonitor, PrometheusRule) | R3 | 3 | 2026-12-10 | 12-17, 01-02 |
| Terraform workflow; `plan -out` / `apply tfplan` | R1 | 4 | 2026-12-29 | 2027-01-28 |
| OAuth scopes vs IAM; Workload Identity `GKE_METADATA` | R1 | 4 | 2026-12-29 | 2027-01-28 |
| Node service account: default = Editor; 4 roles | R1, R2 | 4 | 2026-12-31 | 2027-01-30 |
| ConfigMap vs Secret; env vs mounted updates | R2 | 4 | 2026-12-31 | 2027-01-30 |
| Service selector mismatch → empty endpoints | R2 | 4 | 2026-12-31 | 2027-01-30 |
| Burn-rate maths: 14.4× = 2%/1 h = 7.2%; 6× = 5%/6 h = 3% | R1, R2 | 5 | 2026-12-31 (and R7) | 2027-01-30 |
| Lock file: 6.50.0 + checksums; per-platform `providers lock` | R1, R2 | 5 | 2026-12-31 | 2027-01-30 |
| Ingress 502: LB health-check ranges, `ipBlock` allow | R2, R3 | 4 | 2027-01-02 | 2027-02-01 |
| Rolling updates: pods, defaults 25% rounding, maxSurge/maxUnavailable | R2, R3 | 4 | 2027-01-02 | 2027-02-01 |
| Dockerfile layer order; retrain-on-code-change fix | R3 | 4 | 2027-01-02 | 2027-02-01 |
| Image tags vs digests; immutable tags | R3 | 4 | 2027-01-02 | 2027-02-01 |
| Non-root containers: UID 10001, runAsNonRoot, PSA restricted | R3 | 4 | 2027-01-02 | 2027-02-01 |
| Helm `--atomic`, rollback, history (rev 1–5 on Day 6) | R3 | 4 | 2027-01-02 | 2027-02-01 |
| `helm rollback` vs `kubectl rollout undo` | R3 | 4 | 2027-01-02 | 2027-02-01 |

## Open weak spots

- Answers drift to bigger-than-real descriptions (gke-guard three times); anchor on what I actually built
- Answering only part of a question (R3 Q3, R4 Q2)
- Own numbers missing from answers
- Answering only half of a two-part question
- Skipping predictions in labs
- Second command: improving (R3 task 4 had both checks unprompted)

## Open actions

- [x] Budget counts spend before credits; thresholds 50/75/100%
- [ ] Confirm budget email recipients
- [ ] Note credit expiry date and account type
- [ ] Start CV metrics list
- [ ] Delete expired `terraform` token, unused `wsl-gke-sre-ml-platform` token, and the unused `wsl-sre-revision-log` token (pushes use the gh token)
- [ ] Repo improvement: split `COPY train.py` / `COPY main.py` in the Dockerfile; use `COPY --chown`
- [ ] Optional: `sudo apt install docker-buildx`
- [ ] Repo improvement: standardise exit codes across gke-guard and slo-report; document them in `--help`

## First-pass schedule

| Session | Days | Date | Overall |
|---|---|---|---|
| R1 | 1–2 | Sun 29 Nov | 3 |
| R2 | 3–4 | Tue 1 Dec | 3 |
| R3 | 5–6 | Thu 3 Dec | 3 |
| R4 | 7 + tools | Sat 5 Dec | 3 |
| R5 | 8–9 | Sun 6 Dec | |
| R6 | 10–11 | Mon 7 Dec | |
| R7 | 12–13 | Tue 8 Dec | |
| R8 | 14–16 | Wed 9 Dec | |

## New topics after Day 16

None yet.
