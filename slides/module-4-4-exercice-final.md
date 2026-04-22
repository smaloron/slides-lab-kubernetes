---
layout: section
---
# Module 4.4
## Exercice final

Formation CDA — Kubernetes avec k3s



---
layout: default
---

# Objectifs de l'exercice

<v-clicks>

- Déployer une orchestration complète **from scratch**
- Combiner **tous les workloads** vus pendant la formation
- Intégrer la **sécurité** (RBAC, NetworkPolicy, Secret)
- Produire un livrable **packagé** (Helm ou Kustomize)
- Passer une **démo** de 10 minutes avec le formateur

</v-clicks>



---
layout: default
---

# Contexte et cadrage

<v-clicks>

- **Namespace** : `final-exam` (à créer)
- **Durée** : 2 h, dont 10 min de démo par étudiant
- **Format** : en binôme ou solo, au choix
- **Livrable** : un dépôt Git avec chart Helm OU structure Kustomize
- **Rendu** : démo live + remise du lien Git

</v-clicks>



---
layout: section
---

# 1. Architecture à déployer



---
layout: default
---

# Vue d'ensemble

```mermaid {scale: 0.8}
flowchart TD
    U[Utilisateur] -->|/| I[Ingress]
    I -->|/| F[Frontend × 2]
    I -->|/api| A[API × 2]
    F -.->|optionnel| A
    A --> C[Cache Redis]
    A --> D[Postgres]
    W[Worker] --> D
    B[Batch CronJob] --> D
```



---
layout: default
---

# Les 6 composants à déployer

| Rôle | Image | Type | Répliques |
|---|---|---|---|
| Frontend | `traefik/whoami:v1.10` | Deployment | 2 |
| API | `kennethreitz/httpbin` | Deployment | 2 |
| Cache | `redis:7-alpine` | Deployment | 1 |
| Base | `postgres:16-alpine` | StatefulSet | 1 |
| Worker | `busybox:1.36` | Deployment | 1 |
| Batch | `busybox:1.36` | CronJob | - |



---
layout: default
---

# Contraintes obligatoires (1/2)

<v-clicks>

- **ConfigMap** : ≥ 1 paramètre de config (ex: log level)
- **Secret** : credentials Postgres (user, password, db)
- **Ingress Traefik** : `/` → frontend, `/api` → API
- **Probes liveness + readiness** sur frontend et API
- **Requests + limits** sur TOUS les conteneurs

</v-clicks>



---
layout: default
---

# Contraintes obligatoires (2/2)

<v-clicks>

- **HPA** sur le frontend : min 2, max 6, cible CPU 70 %
- **NetworkPolicy** : seul le worker peut joindre Postgres
- **ServiceAccount dédié** avec Role minimal sur un composant
- **PVC pour Postgres** : ≥ 1 Gi, via `volumeClaimTemplates`
- **README.md** qui explique le déploiement

</v-clicks>



---
layout: default
---

# Critères d'évaluation

| Critère | Poids |
|---|---|
| Tous les pods `Running` et `Ready` | Essentiel |
| Ingress répond sur `/` et `/api` | Essentiel |
| Données Postgres survivent à `delete pod` | Essentiel |
| Probes, requests/limits, HPA présents | Important |
| RBAC + NetworkPolicy cohérents | Important |
| Panne injectée diagnostiquée < 10 min | Bonus |
| README clair + Git propre | Bonus |



---
layout: section
---

# 2. Stratégie de construction

Dans quel ordre faire les choses



---
layout: default
---

# Ordre recommandé

```mermaid {scale: 0.5}
flowchart TD
    A[1. Namespace + Secret + ConfigMap] --> B[2. StatefulSet Postgres]
    B --> C[3. Cache Redis]
    C --> D[4. API + Frontend]
    D --> E[5. Worker + CronJob]
    E --> F[6. Services + Ingress]
    F --> G[7. HPA + NetworkPolicy + RBAC]
    G --> H[8. Package Helm ou Kustomize]
```



---
layout: default
---

# Stratégie Helm vs Kustomize

<v-clicks>

**Helm**
- `helm create final-exam`
- Modifier `values.yaml` et les templates
- Tester avec `helm template` puis `helm install`
- Justifier si un chart existant est réutilisé

</v-clicks>

<br>

<v-click>

**Kustomize**
- Structure `base/` + `overlays/final/`
- Tout en YAML pur
- `kubectl kustomize` pour vérifier
- `kubectl apply -k overlays/final/`

</v-click>



---
layout: default
---

# Briques à réutiliser

Les TP précédents fournissent déjà 70 % du code :

<v-clicks>

- **3.1** Probes — Deployment httpbin
- **3.2** Ressources/HPA — Deployment php-apache
- **3.3** Jobs/CronJobs — Jobs pi, CronJob heartbeat
- **3.4** RBAC — SA pod-reader + Role + RoleBinding
- **3.5** NetworkPolicies — Policy db-allow-api-only
- **2.3** ConfigMap/Secret — nginx et postgres
- **2.5** StatefulSet — Postgres avec volumeClaimTemplates

</v-clicks>



---
layout: default
---

# Commandes de test utiles

```bash
# Tout ça doit donner du vert
kubectl get all -n final-exam
kubectl get pvc,sa,role,rolebinding,netpol -n final-exam

# Test Ingress depuis l'hôte (après config /etc/hosts)
curl http://final-exam.local/
curl http://final-exam.local/api/get

# Test persistance Postgres
kubectl delete pod postgres-0 -n final-exam
# Attendre la recréation
kubectl exec -it postgres-0 -n final-exam -- psql -U app -d appdb -c "SELECT 1;"
```



---
layout: section
---

# 3. Go — c'est à vous

~1 h 15 de construction



---
layout: default
---

# Pendant la construction

Les réflexes à garder :

<v-clicks>

- Tester **après chaque ressource** ajoutée
- `describe` avant `logs` en cas de souci
- `kubectl kustomize` / `helm template` en preview
- Vérifier `kubectl get endpoints` avant de crier au loup
- Commiter régulièrement (Git history = rollback gratuit)
- Prendre des notes sur ce qui a posé problème (pour la démo)

</v-clicks>



---
layout: default
---

# Quand ça coince

<v-clicks>

- 5 min de blocage : relire le `describe` en entier
- 10 min : demander au binôme / voisin
- 15 min : lever la main, demander au formateur
- Jamais : réécrire from scratch sans avoir diagnostiqué

</v-clicks>

<br>

<v-click>

Le bon debug commence par : *"Qu'est-ce qui a changé depuis que ça marchait ?"*

</v-click>



---
layout: section
---

# 4. Démo et clôture

~10 min par étudiant



---
layout: default
---

# Format de la démo

<v-clicks>

- **Introduction** : votre choix Helm/Kustomize et pourquoi
- **Démonstration** : une commande pour tout déployer
- **Vérification** : `get all`, curl Ingress, test persistance
- **Panne injectée** : le formateur casse, vous diagnostiquez
- **Questions** : rien de piégeux, tout vient des modules

</v-clicks>



---
layout: default
---

# Ce qui sera vérifié

<v-clicks>

- `kubectl get all -n final-exam` → tout en Ready
- `curl http://final-exam.local/` → whoami répond
- `curl http://final-exam.local/api/get` → httpbin répond
- `kubectl delete pod postgres-0` puis données accessibles
- `kubectl get hpa` → TARGETS non-unknown
- `kubectl get netpol` → au moins une présente
- Votre dépôt Git accessible

</v-clicks>



---
layout: default
---

# Exemples de pannes possibles

<v-clicks>

- Suppression du **Secret Postgres** (pods en CreateContainerConfigError)
- **Typo dans un selector** de Service (endpoints vides)
- **Scale à 0** du Deployment worker
- **ConfigMap renommée** (pod qui ne démarre plus)
- **NetworkPolicy** qui bloque l'Ingress
- **Tag d'image** cassé (ImagePullBackOff)
- **Probe port** incorrect (READY 0/1)

</v-clicks>



---
layout: default
---

# Après la formation

<v-clicks>

- **Passer la CKAD** pour valider la maîtrise (recommandée)
- **Explorer GitOps** avec ArgoCD ou Flux
- **Contribuer** à un chart Helm open-source
- **Apprendre Prometheus + Grafana** pour l'observabilité
- **Lire** "Kubernetes Patterns" (Bilgin Ibryam)
- Rejoindre **CNCF Slack** ou **Stack Overflow k8s**

</v-clicks>



---
layout: center
---

# Bilan des 4 jours

Jour 1 — Fondamentaux et workloads

Jour 2 — Réseau, config, stockage

Jour 3 — Résilience et sécurité

Jour 4 — Outillage et synthèse

<br>

Vous êtes opérationnels.



---
layout: default
---

# Pour aller plus loin

- **Certification CKAD**
  `cncf.io/certification/ckad/`
- **ArgoCD** — GitOps Kubernetes
  `argo-cd.readthedocs.io`
- **Prometheus Operator** — monitoring complet
  `prometheus-operator.dev`
- **Kubernetes Patterns** (Ibryam, Huß) — livre de référence
- **CNCF Landscape** — panorama écosystème
  `landscape.cncf.io`
- **Killercoda** — scénarios d'entraînement
  `killercoda.com`



---
layout: end
---

# Merci et bonne suite

Questions libres, échanges, feedback


