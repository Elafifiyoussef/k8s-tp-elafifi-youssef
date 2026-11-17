# k8s-tp-elafifi-youssef

Comptes rendus des TP Kubernetes du module **Virtualisation, Cloud & DevOps**
(Génie Logiciel, ENSAH, année universitaire 2026-2027).

**Auteur :** El Afifi Youssef

## Contenu

| TP | Sujet | Dossier |
|----|-------|---------|
| TP 4 | Cluster multi-nœuds avec kind : Pod, Deployment, Service, rolling update et rollback | [`tp4/`](tp4/) |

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
