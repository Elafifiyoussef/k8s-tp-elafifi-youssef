# k8s-tp-elafifi-youssef

Comptes rendus des TP Kubernetes du module **Virtualisation, Cloud & DevOps**
(Génie Logiciel, ENSAH, année universitaire 2026-2027).

**Auteur :** El Afifi Youssef

## Contenu

| TP | Sujet | Dossier |
|----|-------|---------|
| TP 4 | Cluster multi-nœuds avec kind : Pod, Deployment, Service, rolling update et rollback | [`tp4/`](tp4/) |
| TP 5 | Configuration et données persistantes : Namespaces, ConfigMap, Secret, PVC, StatefulSet | [`tp5/`](tp5/) |
| TP 6 | Application 3-tiers prête pour la production : sondes, ressources, Gateway API, HPA, canary | [`tp6/`](tp6/) |
| TP 7 | Packaging Helm et sécurité : chart par environnement, RBAC, Pod Security, NetworkPolicies | [`tp7/`](tp7/) |
| TP 8 | CI/CD et GitOps : GitHub Actions, GHCR, Argo CD, promotion par pull request | [`tp8/`](tp8/) |

## TP 4 — Cluster kind

Objectifs : créer un cluster multi-nœuds, comprendre son architecture, déployer
une application avec un Deployment, l'exposer avec un Service, la mettre à jour
sans interruption et revenir en arrière.

| Fichier | Description |
|---------|-------------|
| [`kind-config.yaml`](tp4/kind-config.yaml) | Cluster `tp-k8s` : 1 control plane + 2 workers, port 30080 publié sur l'hôte |
| [`pod.yaml`](tp4/pod.yaml) | Pod `web` (nginx:1.27) généré avec `kubectl run --dry-run=client -o yaml` |
| [`whoami.yaml`](tp4/whoami.yaml) | Deployment `whoami` (3 répliques, `traefik/whoami:v1.10`) et Service NodePort 30080 |
| [`rollout-history.txt`](tp4/rollout-history.txt) | Sorties de `kubectl rollout history deployment/whoami` |
| [`El Afifi Youssef - TP4 Kubernetes kind.pdf`](<tp4/El Afifi Youssef - TP4 Kubernetes kind.pdf>) | Compte rendu complet, avec les réponses aux questions et au défi DNS |

### Environnement

Windows 10 Pro 22H2, Docker Desktop 29.9.2 (WSL2), kind v0.33.0,
kubectl v1.37.2, Helm v4.3.2, Kubernetes v1.37.0.

### Reproduire

```bash
cd tp4
kind create cluster --config kind-config.yaml
kubectl apply -f whoami.yaml
curl http://localhost:30080

# mise a jour puis retour arriere
kubectl set image deployment/whoami whoami=traefik/whoami:v1.11
kubectl rollout status deployment/whoami
kubectl rollout history deployment/whoami
kubectl rollout undo deployment/whoami

# nettoyage
kind delete cluster --name tp-k8s
```

## TP 5 — Configuration et données persistantes

Objectifs : isoler des environnements avec les Namespaces, sortir la
configuration de l'image (ConfigMap, Secret), faire survivre les données d'une
base au redémarrage de ses Pods (PVC, StatefulSet).

| Fichier | Description |
|---------|-------------|
| [`web-config.yaml`](tp5/web-config.yaml) | ConfigMap `web-config` de l'environnement dev |
| [`web-config-prod.yaml`](tp5/web-config-prod.yaml) | ConfigMap de même nom pour prod |
| [`nginx.yaml`](tp5/nginx.yaml) | Deployment `web` (nginx) et Service, appliqués dans dev et prod |
| [`postgres.yaml`](tp5/postgres.yaml) | Service headless et StatefulSet PostgreSQL avec PVC de 1 Gi |
| [`quota-dev.yaml`](tp5/quota-dev.yaml) | ResourceQuota : 4 Pods maximum dans dev (défi) |
| [`El Afifi Youssef - TP5 Kubernetes configuration.pdf`](<tp5/El Afifi Youssef - TP5 Kubernetes configuration.pdf>) | Compte rendu : preuve de persistance, réponses aux questions et au défi |

Le Secret `db-cred` n'est pas versionné : il est créé par `kubectl create secret`.

## TP 6 — Application 3-tiers prête pour la production

Application composée d'un frontend NGINX, d'une API Flask et de la base
PostgreSQL du TP 5, avec sondes de santé, requêtes et limites de ressources,
entrée par la Gateway API (Envoy Gateway), autoscaling horizontal (HPA) et
déploiement canary 90/10.

| Fichier | Description |
|---------|-------------|
| [`api/app.py`](tp6/api/app.py) | API Flask : `/api/health`, `/api/visites`, `/api/cpu` |
| [`api/Dockerfile`](tp6/api/Dockerfile) | Image `ensah/api` (python 3.12, gunicorn, utilisateur non root) |
| [`api.yaml`](tp6/api.yaml) | Deployment (2 répliques, sondes, ressources) et Service de l'API |
| [`frontend.yaml`](tp6/frontend.yaml) | ConfigMap HTML, Deployment et Service du frontend |
| [`gateway.yaml`](tp6/gateway.yaml) | GatewayClass, Gateway et HTTPRoute (`/api` vers l'API, `/` vers le frontend) |
| [`api-v2.yaml`](tp6/api-v2.yaml) | Version 2.0 de l'API pour le canary |
| [`gateway-canary.yaml`](tp6/gateway-canary.yaml) | HTTPRoute avec poids 90/10 entre `api` et `api-v2` |
| [`El Afifi Youssef - TP6 Kubernetes application 3-tiers.pdf`](<tp6/El Afifi Youssef - TP6 Kubernetes application 3-tiers.pdf>) | Compte rendu : captures, réponses aux questions et au défi |

La base de données et le Secret `db-cred` viennent du TP 5 (namespace `dev`) ;
aucun Secret n'est versionné.

## TP 7 — Packaging Helm et sécurité

L'application du TP 6 devient un chart Helm installé en `dev` et en `prod`
avec des valeurs différentes, puis elle est sécurisée : compte de service en
lecture seule (RBAC), conteneurs non privilégiés acceptés par Pod Security
Admission `restricted`, et NetworkPolicies qui ne laissent passer que le flux
Gateway → frontend/API → PostgreSQL.

| Fichier | Description |
|---------|-------------|
| [`ensah-app/`](tp7/ensah-app/) | Chart Helm : modèles `api`, `frontend`, `postgres`, `httproute`, `values.yaml` |
| [`ensah-app/values.schema.json`](tp7/ensah-app/values.schema.json) | Défi : refuse `api.replicas` < 1 et un tag d'image vide |
| [`values-dev.yaml`](tp7/values-dev.yaml) | dev : 1 réplique, 1 Gi, `dev.ensah.local` |
| [`values-prod.yaml`](tp7/values-prod.yaml) | prod : 3 répliques API, 5 Gi, limites plus hautes, `prod.ensah.local` |
| [`gateway.yaml`](tp7/gateway.yaml) | GatewayClass et Gateway partagées (routes acceptées depuis tous les namespaces) |
| [`rbac-lecteur.yaml`](tp7/rbac-lecteur.yaml) | ServiceAccount `lecteur`, Role `lecture-pods` et RoleBinding |
| [`netpol-default-deny.yaml`](tp7/netpol-default-deny.yaml) | Refus par défaut du trafic entrant dans `dev` |
| [`netpol-app.yaml`](tp7/netpol-app.yaml) | PostgreSQL ouvert à l'API seulement ; API et frontend ouverts à la Gateway seulement |
| [`El Afifi Youssef - TP7 Kubernetes Helm et securite.pdf`](<tp7/El Afifi Youssef - TP7 Kubernetes Helm et securite.pdf>) | Compte rendu : sorties `auth can-i`, captures, réponses et défi |

Le Secret `db-cred` de chaque namespace est créé à la main et n'est pas versionné.

## TP 8 — CI/CD et GitOps

Un `git push` sur le code de l'API lance GitHub Actions, qui teste l'API,
construit l'image, la publie sur GHCR (`ghcr.io/elafifiyoussef/ensah-api`,
paquet public, tag = SHA du commit) et inscrit le nouveau tag dans
`values-dev.yaml`. Argo CD, installé dans le cluster, synchronise `dev`
automatiquement ; `prod` est synchronisé à la main après une pull request de
promotion.

| Fichier | Description |
|---------|-------------|
| [`.github/workflows/ci-tp8.yaml`](.github/workflows/ci-tp8.yaml) | Workflow `ci-api` : job `test` (pytest), puis `build-push` vers GHCR et mise à jour du tag par le bot |
| [`api/`](tp8/api/) | API Flask du TP 6, test de `/api/health` et Dockerfile |
| [`ensah-app/`](tp8/ensah-app/) | Chart Helm du TP 7 avec `values-dev.yaml` (tag réécrit par la CI) et `values-prod.yaml` (tag promu par pull request) |
| [`argocd/app-dev.yaml`](tp8/argocd/app-dev.yaml) | Application `ensah-app-dev` : synchronisation automatique, `prune` et `selfHeal` |
| [`argocd/app-prod.yaml`](tp8/argocd/app-prod.yaml) | Défi : Application `ensah-app-prod` sans synchronisation automatique |
| [`El Afifi Youssef - TP8 Kubernetes CICD et GitOps.pdf`](<tp8/El Afifi Youssef - TP8 Kubernetes CICD et GitOps.pdf>) | Compte rendu : pipeline, quatre scénarios Argo CD, défi et réponses |

Aucun identifiant du cluster n'est stocké dans GitHub (modèle pull) ; le Secret
`db-cred` est créé à la main et n'est pas versionné.
