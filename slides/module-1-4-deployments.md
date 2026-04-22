---
layout: section
---
# Module 1.4 — Deployments et ReplicaSets

<div class="pt-8 text-sm opacity-75">
Formation Kubernetes avec k3s<br>
</div>



---

# Objectifs pédagogiques

À la fin de ce module, l'apprenant sera capable de :

<v-clicks>

- Expliquer pourquoi on ne déploie jamais un Pod seul
- Écrire un manifest Deployment complet en YAML
- Scaler horizontalement une application avec `kubectl scale`
- Dérouler une mise à jour sans interruption de service
- Revenir à une version antérieure via `kubectl rollout undo`
- Diagnostiquer un rollout bloqué

</v-clicks>



---

# Prérequis

Acquis nécessaires avant ce module :

<v-clicks>

- Cluster k3s 3 nœuds fonctionnel (Module 1.1 validé)
- Notion de Pod et de manifest YAML (Module 1.3)
- Commandes kubectl : `apply`, `get`, `describe`, `logs`
- Expérience Docker Swarm : `service`, `scale`, `update`
- Namespace `training` positionné par défaut
- Un éditeur avec coloration YAML (VS Code recommandé)

</v-clicks>



---
layout: section
---

# 1. Pourquoi pas un Pod seul ?



---

# Le Pod nu : ce qui pose problème

Un Pod créé directement est **orphelin** :

<v-clicks>

- Si le nœud tombe, le Pod disparaît définitivement
- Pas de réplication : une seule instance possible
- Pas de stratégie de mise à jour intégrée
- Pas d'historique pour revenir en arrière
- Aucun mécanisme de healing automatique
- En pratique : réservé au debug et aux tests éphémères

</v-clicks>



---

# La hiérarchie des contrôleurs

```mermaid
flowchart TB
    D[Deployment<br/>whoami]
    D --> RS[ReplicaSet<br/>whoami-7f9c4]
    RS --> P1[Pod<br/>whoami-7f9c4-abc]
    RS --> P2[Pod<br/>whoami-7f9c4-def]
    RS --> P3[Pod<br/>whoami-7f9c4-ghi]

    style D fill:#3b82f6,stroke:#1e40af,color:#fff
    style RS fill:#60a5fa,stroke:#1e40af,color:#fff
```

Le **Deployment** pilote le **ReplicaSet** qui maintient N **Pods**.



---

# Le ReplicaSet en détail

Le **ReplicaSet** (RS) est un contrôleur simple :

<v-clicks>

- Une seule mission : maintenir **N pods identiques**
- Il surveille en boucle l'état réel vs désiré
- Si un Pod meurt, il en recrée un immédiatement
- Si on a N+1 pods, il en supprime un
- Version de l'application **figée** dans son template
- On ne l'écrit jamais à la main en pratique

</v-clicks>



---

# Le Deployment : la couche utile

Le **Deployment** orchestre les ReplicaSets :

<v-clicks>

- Génère et gère les ReplicaSets automatiquement
- Implémente les stratégies de mise à jour
- Conserve l'historique des révisions
- Permet `rollout`, `undo`, `pause`, `resume`
- C'est l'objet qu'on écrit, qu'on versionne en Git
- 95 % des workloads stateless passent par lui

</v-clicks>



---

# Manifest Deployment annoté

```yaml {all|1-2|3-6|7-9|10-13|14-24}
apiVersion: apps/v1
kind: Deployment
metadata:
  name: whoami
  labels:
    app: whoami
spec:
  replicas: 3
  selector:
    matchLabels:
      app: whoami
  template:
    metadata:
      labels:
        app: whoami
    spec:
      containers:
        - name: whoami
          image: traefik/whoami:v1.10
          ports:
            - containerPort: 80
```



---

# TP : déployer et observer

```bash
# Nettoyer le Pod nu du module précédent
kubectl delete pod whoami --ignore-not-found

# Appliquer le Deployment
kubectl apply -f deploy-whoami.yaml

# Observer la hiérarchie générée
kubectl get deploy,rs,pods

# Répartition sur les nœuds du cluster
kubectl get pods -o wide
```

Observer :

- 1 Deployment + 1 ReplicaSet + 3 Pods
- Les Pods sont répartis sur les 3 nœuds par le scheduler



---
layout: section
---

# 2. Les stratégies de mise à jour



---

# RollingUpdate vs Recreate

| Critère | RollingUpdate (défaut) | Recreate |
|---|---|---|
| Interruption de service | Aucune | Totale pendant le switch |
| Pics de consommation | Légers (N+maxSurge) | Aucun |
| Vitesse | Progressive | Rapide |
| Usage typique | Services web sans état | Apps avec incompatibilité de versions |
| Deux versions simultanées | Oui, brièvement | Non |
| Paramètres clés | `maxSurge`, `maxUnavailable` | — |



---

# Anatomie d'un RollingUpdate

```mermaid {scale: 0.8}
sequenceDiagram
    autonumber
    participant U as kubectl
    participant D as Deployment
    participant R1 as RS v1 (3)
    participant R2 as RS v2 (0)
    U->>D: set image whoami=v1.9
    D->>R2: créer et scaler à 1
    D->>R1: scaler à 2
    D->>R2: scaler à 2
    D->>R1: scaler à 1
    D->>R2: scaler à 3
    D->>R1: scaler à 0
```

Progressivement : l'ancien ReplicaSet décroît, le nouveau croît.



---

# TP : scaler horizontalement

```bash
# Méthode impérative (rapide, à éviter en prod)
kubectl scale deploy/whoami --replicas=6
kubectl get pods -o wide -w
# Ctrl+C après observation

# Méthode déclarative (à privilégier)
# Éditer deploy-whoami.yaml : replicas: 4
kubectl diff -f deploy-whoami.yaml
kubectl apply -f deploy-whoami.yaml
```

Bonne pratique : toujours passer par le fichier versionné en Git.



---

# TP : mettre à jour l'image

```bash
# Déclencher un rollout
kubectl set image deploy/whoami whoami=traefik/whoami:v1.9

# Suivre en temps réel
kubectl rollout status deploy/whoami

# Voir les deux ReplicaSets cohabiter
kubectl get rs
```

Observation clé : deux ReplicaSets, l'un actif, l'autre à 0 répliques mais **conservé**.



---

# Historique des révisions

```bash
# Lister les révisions connues
kubectl rollout history deploy/whoami

# Détails d'une révision précise
kubectl rollout history deploy/whoami --revision=2
```

Exemple de sortie :

```
REVISION  CHANGE-CAUSE
1         <none>
2         <none>
```

Astuce : ajouter l'annotation `kubernetes.io/change-cause` pour documenter.



---

# TP : rollback en une commande

```bash
# Rollback à la révision précédente
kubectl rollout undo deploy/whoami

# Rollback à une révision précise
kubectl rollout undo deploy/whoami --to-revision=1

# Vérifier
kubectl rollout status deploy/whoami
kubectl get pods
```

En production : le rollback est votre premier réflexe en cas de régression.



---

# Exercice : rollout cassé volontairement

```bash
# Déployer une image inexistante
kubectl set image deploy/whoami whoami=traefik/whoami:versioninexistante

# Observer : le rollout bloque
kubectl rollout status deploy/whoami --timeout=30s

# Diagnostiquer
kubectl get pods
kubectl describe pod <pod-en-erreur>
```

À constater :

- Statut `ImagePullBackOff` sur les nouveaux pods
- Les anciens pods continuent de servir le trafic
- Le rollout ne progresse pas tout seul



---

# Comparaison Swarm ↔ Kubernetes

| Opération | Docker Swarm | Kubernetes |
|---|---|---|
| Créer un service répliqué | `docker service create --replicas 3` | `kubectl apply -f deploy.yaml` |
| Scaler | `docker service scale web=5` | `kubectl scale deploy/web --replicas=5` |
| Mettre à jour l'image | `docker service update --image` | `kubectl set image` |
| Revenir en arrière | `docker service rollback` | `kubectl rollout undo` |
| Historique complet | Version précédente seule | 10 révisions par défaut |
| Stratégie par défaut | Mise à jour séquentielle | RollingUpdate (surge + unavailable) |



---

# Mini-exercice : récapitulatif

Réaliser sans aide, en 10 minutes :

<v-clicks>

1. Créer un Deployment `nginx` avec 4 répliques (image `nginx:1.27`)
2. L'exposer via `kubectl expose` en ClusterIP
3. Scaler à 2 répliques via `apply -f`
4. Mettre à jour vers `nginx:1.28`
5. Consulter l'historique des révisions
6. Faire un rollback vers la 1.27

</v-clicks>



---
layout: center
---

# Synthèse du module

<v-clicks>

- **Pod nu** = à proscrire, sauf debug éphémère
- **ReplicaSet** = maintient N pods, jamais écrit à la main
- **Deployment** = l'objet à écrire, versionner, déployer
- **RollingUpdate** = stratégie par défaut, zero downtime
- **Historique + rollback** = filet de sécurité natif K8s
- **Déclaratif > impératif** en GitOps

</v-clicks>



---

# Pour aller plus loin

Ressources officielles :

- `kubernetes.io/docs/concepts/workloads/controllers/deployment`
- `kubernetes.io/docs/concepts/workloads/controllers/replicaset`
- `docs.k3s.io` pour les spécificités k3s
- Cheat sheet kubectl : `kubernetes.io/docs/reference/kubectl/quick-reference`

Préparation CKAD :

- Killercoda scénarios « Deployments » (gratuit)
- Livre *Kubernetes Up and Running* (Burns, Beda, Hightower)

Prochaine étape : **Module 1.5 — Namespaces, labels et selectors**.



---
layout: end
---

# Questions ?

Module suivant : **1.5 — Namespaces, labels, selectors**


