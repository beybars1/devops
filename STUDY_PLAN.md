# DevOps in 2 Months — Study Plan

> For an ML engineer who needs working DevOps skills now: deploy/serve ML & LLM models, own CI/CD + K8s deployments, provision infra, monitor production. Local, open-source, universal.

**Duration:** 9 weeks, 1–2 hrs/day (~100–110 total hours)
**Started:** 2026-06-13 | **Target finish:** 2026-08-15

**Strategy:** working-knowledge breadth across Kubernetes, CI/CD, IaC, and observability — with depth concentrated in a single 3-week LLM-platform capstone that exercises everything together. Cut topics are preserved in [Deferred Topics](#deferred-topics-post-deadline) at the bottom.

---

## Schedule at a Glance

| Week | Topic | ~Hours |
| ---- | ----- | ------ |
| 1 | Docker deep + Linux gaps | 12 |
| 2–3 | Kubernetes core | 24 |
| 4 | Terraform (light) + GitHub Actions CI | 12 |
| 5 | GitOps with ArgoCD + deployment strategies | 12 |
| 6 | Observability stack | 12 |
| 7–9 | Capstone: LLM/RAG platform on local K8s | 35 |

---

## Week 1: Docker Deep + Linux Gaps (~12h)

> You know Docker as a developer. Learn it as an operator.

- Multi-stage builds, layer caching, image size optimization
- Docker Compose for multi-service apps
- Networking modes (bridge, host, none), volumes and bind mounts
- Security: non-root containers, distroless images, scanning with **Trivy**
- Linux recap: cgroups, namespaces — the "why" behind containers (partially done)
- Networking just-in-time: DNS resolution, TLS handshake, reverse proxy concept (Nginx) — enough to debug; no standalone networking phase

**Objective:** build a small multi-stage, non-root, Trivy-clean image and run a 2–3 service Compose stack behind Nginx.

---

## Weeks 2–3: Kubernetes Core (~24h)

> The universal orchestrator. The most important two weeks of the plan.

- **kind** — local cluster (lighter than Minikube, CI-friendly)
- Core: pods, deployments, services, ingress, configmaps, secrets
- Probes (liveness/readiness), resource requests/limits, HPA
- RBAC basics, namespaces
- **Helm** — consume public charts, then write one simple chart yourself
- **k9s** — terminal UI for cluster management
- GPU scheduling — theory only (device plugins, `nvidia.com/gpu` requests)

**Objective:** deploy the Week 1 app to kind with a Helm chart you wrote — ingress, probes, limits, HPA all configured; navigate and debug it with k9s.

---

## Week 4: IaC Light + CI (~12h)

> Reproducible infra, automated path from code to artifact.

- **Terraform** (~2 sessions) — Docker and kind providers, state, modules, idempotency. Note: Terraform is BSL-licensed since 2023; **OpenTofu** is the drop-in open-source fork — concepts are identical
- **GitHub Actions** — pipeline: build → test → Trivy scan → push to a local container registry

**Objective:** `terraform apply` recreates your kind cluster + registry from scratch; every push runs the full pipeline.

---

## Week 5: GitOps with ArgoCD (~12h)

> Git as the source of truth for what runs.

- **ArgoCD** on kind — app syncing from a Git repo, sync policies, drift detection
- Deployment strategies: rolling updates hands-on; blue/green and canary as concepts
- **Argo Rollouts** — optional stretch if time allows

**Objective:** push a manifest change to Git → ArgoCD deploys it automatically; break it on purpose and roll back.

---

## Week 6: Observability (~12h)

> If you can't see it, you can't run it.

- **kube-prometheus-stack** (Helm) — Prometheus + Grafana + Alertmanager in one install
- PromQL basics: rate, histogram_quantile, common queries
- Grafana — import dashboards, build one of your own
- **Loki** — log aggregation, LogQL basics
- One real Alertmanager rule (e.g., pod crash-looping)
- SLIs, SLOs, error budgets — Google SRE methodology (reading)
- OpenTelemetry and distributed tracing — reading only

**Objective:** full metrics + logs stack on kind; a dashboard and one firing alert for your own app.

---

## Weeks 7–9: Capstone — LLM/RAG Platform on Local K8s (~35h)

> Everything above, combined, on a project shaped like your actual job.

Build and operate a RAG service end-to-end:

- **App:** FastAPI + LangChain RAG service
- **Vector DB:** Qdrant on K8s
- **LLM serving:** **Ollama** (local, runs on macOS). vLLM is theory-only — it needs CUDA GPUs; study its batching/KV-cache/quantization concepts for work, run Ollama at home
- **Tracking:** MLflow — experiment and prompt tracking, model/prompt versioning
- **Delivery:** packaged with your own Helm chart, deployed via ArgoCD, CI via GitHub Actions (build → test → scan → push)
- **Observability:** request latency + token-count metrics in Prometheus/Grafana, logs in Loki
- **Secrets:** sealed-secrets or SOPS — covers the security essentials
- **Eval (stretch):** Ragas for faithfulness/relevance on a small eval set

**Suggested split:**

- Week 7 — app + Qdrant + Ollama working in Compose, then on kind
- Week 8 — Helm chart, CI pipeline, ArgoCD delivery, secrets
- Week 9 — metrics, dashboards, alerts, MLflow tracking, (stretch) Ragas

**Objective:** a Git push deploys a monitored, secret-managed RAG service to your cluster with zero manual steps.

---

## Tool Stack

| Layer | Tools |
| ----- | ----- |
| Containers | Docker, Docker Compose, Trivy |
| Orchestration | Kubernetes (kind), Helm, k9s |
| IaC | Terraform/OpenTofu |
| CI/CD | GitHub Actions, ArgoCD |
| Observability | Prometheus, Grafana, Loki, Alertmanager |
| Secrets | sealed-secrets or SOPS |
| MLOps/LLMOps | MLflow, Ollama, Qdrant, LangChain, Ragas |

---

## Deferred Topics (post-deadline)

Cut to fit 2 months — revisit after, roughly in this order of value:

1. **vLLM hands-on** (needs CUDA hardware), KServe, model CI/CD, drift monitoring with Evidently
2. **Cloud** — managed K8s (EKS/GKE), IAM, cloud networking; the biggest gap vs. job-market expectations
3. **Highload patterns** — Kafka, Redis caching, k6 load testing, database scaling
4. Fine-tuning pipeline (LoRA → eval → versioned deploy), guardrails (Guardrails AI / NeMo Guardrails)
5. Pipeline orchestration — Airflow or Argo Workflows; DVC, Feast
6. Vault, OPA/Gatekeeper, service mesh/mTLS, image signing, SBOM
7. Distributed tracing hands-on — Tempo/Jaeger + OpenTelemetry instrumentation
8. Ansible; self-hosted CI (Gitea + Woodpecker)
9. Platform engineering — Backstage, Litmus chaos testing, KEDA, FinOps
