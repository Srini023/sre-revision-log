# SRE Revision Log

Spaced revision of my SRE-EURO learning plan, aimed at Senior SRE roles in Germany and the Netherlands.
The project being revised: [Srini023/gke-sre-ml-platform](https://github.com/Srini023/gke-sre-ml-platform).

Each session is logged in detail: what I recalled, what I got wrong, the commands, the lab output,
interview answers with grades, and the model answers I should be able to give next time.

## Layout

| Path | What it holds |
|---|---|
| [`tracker.md`](tracker.md) | Master tracker: session scores, every topic's score and next review date, weak spots |
| [`sessions/`](sessions/) | One file per session, `YYYY-MM-DD-R<n>.md`, with the full review |
| [`templates/session-template.md`](templates/session-template.md) | Blank template for a new session |

## Session format (45–60 min)

| Step | What happens |
|---|---|
| 1. Blind recall | Write everything I remember before looking at anything |
| 2. Correct and fill gaps | Check against the day notes and the repo; mark what was missed or wrong |
| 3. Command recall | Given a task, type the command from memory: right, close or wrong |
| 4. Mini-lab | kind cluster, Python, or `terraform validate`. Paid cloud only with stated cost and teardown |
| 5. Interleaving | One question from an older topic |
| 6. Interview questions | Five questions, graded 1–5 on structure, depth, trade-offs, real examples |
| 7. Self-rating | Score 1–5 and list weak spots |

## Spaced review

| Score | Next reviews (days after the session) |
|---|---|
| 1–2 weak | 1, 3, 7, 14, 30 |
| 3 okay | 7, 14, 30 |
| 4–5 strong | 30, 60 |

## Sessions

| Session | Date | Days | Topic | Overall | Log |
|---|---|---|---|---|---|
| R1 | 2026-11-29 | 1–2 | Setup, GCP budget, Terraform state, first GKE | 3 | [log](sessions/2026-11-29-R1.md) |
| R2 | 2026-12-01 | 3–4 | Pods, probes, rollouts, ConfigMaps, Secrets, Ingress, NetworkPolicy | 3 | [log](sessions/2026-12-01-R2.md) |
| R3 | 2026-12-03 | 5–6 | Dockerfile, Artifact Registry, Helm, gke-guard | 3 | [log](sessions/2026-12-03-R3.md) |
| R4 | 2026-12-05 | 7 + tools | Python SRE tools, pytest, slo-report | 3 | [log](sessions/2026-12-05-R4.md) |
| R5 | 2026-12-06 | 8–9 | Terraform GKE, Workload Identity, Argo CD | 4 | [log](sessions/2026-12-06-R5.md) |
| R6 | 2026-12-07 | 10–11 | AWS IAM, incident stories | | |
| R7 | 2026-12-08 | 12–13 | Prometheus, PromQL, SLOs, burn-rate alerts | | |
| R8 | 2026-12-09 | 14–16 | README, charter, CI, Kubernetes troubleshooting | | |
