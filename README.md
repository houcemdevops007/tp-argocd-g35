# TP Argo CD G35 : application professionnelle + supervision Prometheus & Grafana

Déployer en GitOps (Argo CD, **CLI + console**) l'application « Boutique EFI » (frontend, backend, Redis)
et sa stack de supervision **kube-prometheus-stack** (Prometheus, Alertmanager, Grafana),
puis provoquer et corriger des incidents uniquement par Git.

Énoncé : **`index.html`**

| Dossier / fichier | Rôle |
|---|---|
| `root-app.yaml` | Application racine (App of Apps) |
| `apps/` | Applications Argo CD : `monitoring`, `boutique-backend`, `boutique-frontend`, `boutique-ops` |
| `values/` | Valeurs Helm (kube-prometheus-stack, backend, frontend), utilisées en multi-source `$values` |
| `ops/` | Générateur de trafic, PrometheusRule, ServiceMonitor Argo CD, dashboard Grafana as code |

## Démarrage rapide

```bash
# 1. Forker ce dépôt (public), puis :
grep -rl TON_COMPTE apps root-app.yaml | xargs sed -i 's/TON_COMPTE/ton-compte/g'
git commit -am "dépôt pointé sur mon fork" && git push

# 2. Secret Grafana (hors de Git)
kubectl create namespace monitoring
kubectl -n monitoring create secret generic grafana-admin \
  --from-literal=admin-user=admin --from-literal=admin-password="$(openssl rand -base64 18)"

# 3. Application racine
kubectl apply -f root-app.yaml
```

Prérequis : Ingress NGINX (classe `nginx`), Argo CD + CLI, environ 3 Go de RAM libres sur les workers.

---
Khlifi Houcem · Lead DevSecOps & Cloud
