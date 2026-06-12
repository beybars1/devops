# DevOps Study Progress

> This file is the source of truth for tracking study progress across chat sessions.
> Update after every completed topic. Claude reads this at the start of each session.

**Started:** 2026-06-13 (plan compressed from the original 2026-03-12 start)
**Target Completion:** 2026-08-15
**Current Week:** Week 1 — Docker Deep + Linux Gaps
**Current Topic:** Multi-stage builds
**Last Session Date:** 2026-04-07

---

## Week 1: Docker Deep + Linux Gaps (~12h)

- [x] Linux recap: cgroups, namespaces theory (carried over from previous plan)
- [ ] Multi-stage builds, layer caching, image optimization
- [ ] Docker Compose for multi-service apps
- [ ] Networking modes, volumes
- [ ] Security: non-root, distroless, Trivy scanning
- [ ] Networking just-in-time: DNS, TLS, reverse proxy (Nginx)
- [ ] Objective: multi-stage non-root Trivy-clean image + Compose stack behind Nginx

## Weeks 2–3: Kubernetes Core (~24h)

- [ ] kind cluster up and running
- [ ] Pods, deployments, services, ingress
- [ ] Configmaps, secrets
- [ ] Probes, resource requests/limits, HPA
- [ ] RBAC basics, namespaces
- [ ] Helm: consume public charts
- [ ] Helm: write a simple chart
- [ ] k9s workflow
- [ ] GPU scheduling (theory only)
- [ ] Objective: Week 1 app on kind via own Helm chart

## Week 4: IaC Light + CI (~12h)

- [ ] Terraform: Docker/kind providers, state, modules, idempotency
- [ ] GitHub Actions: build → test → Trivy scan → push to local registry
- [ ] Objective: terraform apply recreates cluster + registry; pipeline on every push

## Week 5: GitOps with ArgoCD (~12h)

- [ ] ArgoCD on kind: app syncing, sync policies, drift detection
- [ ] Rolling updates hands-on; blue/green and canary concepts
- [ ] (Stretch) Argo Rollouts
- [ ] Objective: Git push → auto-deploy; break and roll back

## Week 6: Observability (~12h)

- [ ] kube-prometheus-stack via Helm
- [ ] PromQL basics
- [ ] Grafana: import dashboards, build one
- [ ] Loki + LogQL basics
- [ ] One real Alertmanager rule
- [ ] SLI/SLO/error budget reading
- [ ] Objective: metrics + logs stack with dashboard and firing alert

## Weeks 7–9: Capstone — LLM/RAG Platform (~35h)

- [ ] Week 7: FastAPI + LangChain RAG app + Qdrant + Ollama in Compose, then on kind
- [ ] Week 8: Helm chart, CI pipeline, ArgoCD delivery, sealed-secrets/SOPS
- [ ] Week 9: Prometheus/Grafana metrics (latency, tokens), Loki logs, MLflow tracking
- [ ] (Stretch) Ragas evaluation
- [ ] Objective: Git push deploys monitored, secret-managed RAG service with zero manual steps

---

## Session Log

| Date | Week | Topics Covered | Notes |
| ---- | ---- | -------------- | ----- |
| 2026-03-12 | pre-plan | Process states, signals, zombies, parent-child killing | Theory + lab in devops-lab container |
| 2026-03-18 | pre-plan | systemd hands-on: systemctl, unit files, enable vs restart, resource limits, journalctl | systemd-lab container, created custom service |
| 2026-04-07 | pre-plan | cgroups & namespaces theory: all 7 namespace types, cgroup v1 vs v2, resource limits, how Docker combines both | Carried into Week 1 as done |
| 2026-06-13 | — | Plan compressed to 9 weeks / ~100h (MLOps-first, local-only) | STUDY_PLAN.md, README.md, PROGRESS.md rewritten |
