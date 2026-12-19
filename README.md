# webapp-gitops

GitOps repository for the `webapp-stack` (FastAPI + MySQL write/read) used in the MLOps MENA Kubernetes course, Task Session 5.

Argo CD watches this repo and keeps the `webapp-stack` namespace in sync with it.

```
charts/webapp-stack/          Helm chart (probes, rolling update, preStop, PDB)
environments/dev/values.yaml  Per-environment values (image tag, readiness path)
argocd/application.yaml       Argo CD Application (automated sync, prune, selfHeal)
```

## Release flow
1. Edit `environments/dev/values.yaml` (`app.image.tag`, `app.readinessPath`).
2. `git commit` and `git push`.
3. Argo CD syncs and Kubernetes performs a zero-downtime rolling update.

## Rollback
`git revert --no-edit HEAD && git push`

> Test passwords in the chart are course-only values. Never commit real credentials, `*.pem` or `*.key` files.
