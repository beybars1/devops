# DevOps in 2 Months

Personal study project for an ML engineer who needs working DevOps skills now — deploy/serve ML & LLM models, own CI/CD + K8s deployments, provision infra, monitor production. Local, open-source, universal.

**Duration:** 9 weeks, 1–2 hrs/day (~100–110 hours)
**Stack:** 100% open-source, runs entirely on a local machine
**Started:** 2026-06-13 | **Target finish:** 2026-08-15

---

## Goal

Working-knowledge breadth across Kubernetes, CI/CD, IaC, and observability, with depth concentrated in a 3-week LLM-platform capstone that combines everything. Topics cut to fit the deadline are listed under Deferred Topics in [STUDY_PLAN.md](STUDY_PLAN.md).

---

## Structure

```text
devops/
├── STUDY_PLAN.md               # 9-week curriculum with objectives per week
├── PROGRESS.md                 # Session-by-session progress tracker
├── week-1-docker/              # Docker deep + Linux gaps
├── week-2-3-kubernetes/        # K8s core, Helm, k9s
├── week-4-iac-ci/              # Terraform + GitHub Actions
├── week-5-gitops/              # ArgoCD, deployment strategies
├── week-6-observability/       # Prometheus, Grafana, Loki
└── week-7-9-capstone/          # LLM/RAG platform on local K8s
```

Week folders are created as they're studied, each with the same layout:

- `configs/` — Dockerfiles, manifests, charts, and other config files used in labs
- `notes/` — Markdown notes covering theory, commands, and DevOps-relevance of each topic

---

## Lab Environment

Topics that don't run natively on macOS (systemd, cgroups, namespaces, iptables) run inside a privileged Linux container (Ubuntu 24.04 with process tools, networking utilities, editors, Python, and common DevOps CLI tools):

```bash
cd week-1-docker/configs
docker build -t devops-lab -f Dockerfile.lab .
docker run --rm -it --privileged --name lab devops-lab
```

Kubernetes runs locally via **kind**.

---

## Schedule

| Week | Topic | ~Hours |
| ---- | ----- | ------ |
| 1 | Docker deep + Linux gaps | 12 |
| 2–3 | Kubernetes core | 24 |
| 4 | Terraform (light) + GitHub Actions CI | 12 |
| 5 | GitOps with ArgoCD | 12 |
| 6 | Observability stack | 12 |
| 7–9 | Capstone: LLM/RAG platform on local K8s | 35 |

---

## Capstone

One end-to-end project instead of many: a RAG service (FastAPI + LangChain + Qdrant + Ollama) on local K8s — packaged with Helm, deployed via ArgoCD, CI with GitHub Actions, tracked with MLflow, monitored with Prometheus/Grafana/Loki, secrets via sealed-secrets/SOPS. Details in [STUDY_PLAN.md](STUDY_PLAN.md).

---

## Tracking Progress

[PROGRESS.md](PROGRESS.md) is the source of truth. It tracks:

- Completed and pending topics per week
- A session log (date, week, topics covered)

[STUDY_PLAN.md](STUDY_PLAN.md) contains the full curriculum with tool recommendations and objectives per week.
