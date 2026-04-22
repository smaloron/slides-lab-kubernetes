---
layout: section
---
# Module 3.4
## RBAC et ServiceAccounts

Formation CDA — Kubernetes avec k3s



---
layout: default
---

# Objectifs pédagogiques

À la fin de ce module, vous saurez :

<v-clicks>

- Expliquer le modèle **Sujet × Verbe × Ressource**
- Créer un `ServiceAccount` pour un pod
- Écrire un `Role` minimal pour une tâche précise
- Lier un sujet à un rôle via `RoleBinding`
- Vérifier des droits avec `kubectl auth can-i`

</v-clicks>



---
layout: default
---

# Prérequis

Vous maîtrisez déjà :

<v-clicks>

- Les **Pods** et les **Deployments**
- Les **Namespaces** (Module 1.5)
- La syntaxe YAML d'un manifest
- La commande `kubectl apply`

</v-clicks>

<br>

<v-click>

Vérification :

```bash
kubectl config view --minify -o jsonpath='{..namespace}'
# → training

kubectl auth can-i '*' '*' --all-namespaces
# → yes  (vous êtes admin sur le cluster k3s)
```

</v-click>



---
layout: section
---

# 1. Le modèle RBAC

Qui peut faire quoi, sur quoi



---
layout: default
---

# Le problème sans RBAC

<v-clicks>

- Chaque pod a une **identité** vis-à-vis de l'API K8s
- Par défaut : ServiceAccount `default` du namespace
- Historiquement, ce SA avait **trop de droits**
- Aujourd'hui : presque aucun droit, mais **pas zéro**
- Un pod compromis = attaquant avec ces droits

</v-clicks>

<br>

<v-click>

Règle : un pod doit avoir exactement ce dont il a besoin. **Ni plus, ni moins.**

</v-click>



---
layout: default
---

# Modèle conceptuel

Chaque requête à l'API K8s est analysée selon 3 dimensions :

| Dimension | Exemple | Question |
|---|---|---|
| **Sujet** | `SA training/worker` | Qui ? |
| **Verbe** | `get`, `list`, `create` | Quelle action ? |
| **Ressource** | `pods`, `secrets`, `deployments` | Sur quoi ? |

<br>

<v-click>

Une règle RBAC combine ces 3 dimensions :
**Sujet S peut faire Verbe V sur Ressource R**

</v-click>



---
layout: default
---

# Les 4 briques RBAC

<v-clicks>

- **ServiceAccount** : identité d'un pod (le "qui")
- **Role** : ensemble de permissions dans un namespace
- **ClusterRole** : ensemble de permissions au niveau cluster
- **RoleBinding** / **ClusterRoleBinding** : lien Sujet ↔ Rôle

</v-clicks>

<br>

<v-click>

```mermaid
flowchart LR
    A[Pod] -->|utilise| B[ServiceAccount]
    B -->|lié par| C[RoleBinding]
    C -->|référence| D[Role]
    D -->|définit verbes| E[Ressources API]
```

</v-click>



---
layout: default
---

# ServiceAccount

```yaml
apiVersion: v1
kind: ServiceAccount
metadata:
  name: worker
  namespace: training
```

<v-clicks>

- Stockée dans un namespace
- Un token JWT est généré automatiquement
- Monté dans le pod à `/var/run/secrets/kubernetes.io/serviceaccount/`
- Utilisé automatiquement par les clients K8s dans le pod

</v-clicks>



---
layout: default
---

# Attention au SA `default`

<v-clicks>

- **Créé automatiquement** dans chaque namespace
- Utilisé si aucun `serviceAccountName` n'est précisé
- A des droits résiduels (lire sa propre API) selon la version
- Tout pod qui ne précise rien = `default`
- **Jamais** en production

</v-clicks>

<br>

<v-click>

Bonne pratique :

```yaml
spec:
  serviceAccountName: mon-app-dediee
  automountServiceAccountToken: false
```

</v-click>



---
layout: default
---

# Role vs ClusterRole

| Aspect | Role | ClusterRole |
|---|---|---|
| **Portée** | Un namespace | Cluster entier |
| **Cible** | Ressources namespacées | Ressources cluster + namespacées |
| **Exemples** | pods, configmaps, secrets | nodes, PVs, namespaces |
| **Binding** | RoleBinding | ClusterRoleBinding ou RoleBinding |
| **Usage courant** | App métier | Opérateur, admin, controller |



---
layout: default
---

# Anatomie d'un Role

```yaml {all|5-7|8}
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  name: pod-reader
  namespace: training
rules:
  - apiGroups: [""]
    resources: ["pods", "pods/log"]
    verbs: ["get", "list", "watch"]
```

<v-clicks>

- `apiGroups: [""]` : groupe "core" (pods, services, configmaps...)
- `apiGroups: ["apps"]` : Deployments, StatefulSets, DaemonSets
- `apiGroups: ["batch"]` : Jobs, CronJobs
- `apiGroups: ["networking.k8s.io"]` : Ingresses, NetworkPolicies

</v-clicks>



---
layout: default
---

# Les verbes courants

| Verbe | Description |
|---|---|
| `get` | Lire un objet précis par nom |
| `list` | Lister tous les objets d'un type |
| `watch` | Flux d'événements en temps réel |
| `create` | Créer un objet |
| `update` | Modifier entièrement un objet |
| `patch` | Modifier partiellement un objet |
| `delete` | Supprimer un objet |
| `*` | Tous les verbes (à éviter) |



---
layout: default
---

# RoleBinding

```yaml {all|6-10|11-14}
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: worker-can-read-pods
  namespace: training
subjects:
  - kind: ServiceAccount
    name: worker
    namespace: training
roleRef:
  kind: Role
  name: pod-reader
  apiGroup: rbac.authorization.k8s.io
```



---
layout: default
---

# ClusterRoleBinding

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRoleBinding
metadata:
  name: prometheus-cluster-reader
subjects:
  - kind: ServiceAccount
    name: prometheus
    namespace: monitoring
roleRef:
  kind: ClusterRole
  name: view
  apiGroup: rbac.authorization.k8s.io
```

<v-clicks>

- Pas de champ `namespace` dans metadata
- Cible un `ClusterRole`
- Droits appliqués sur **tout le cluster**

</v-clicks>



---
layout: default
---

# Le flux complet de contrôle

```mermaid {scale: 0.6}
flowchart LR
    A[Pod avec SA worker] --> B[Requête API<br/>avec token JWT]
    B --> C{API server<br/>authentifie}
    C -->|OK| D{RoleBindings<br/>du SA ?}
    D -->|Role trouvé| E{Verbe autorisé<br/>sur la ressource ?}
    E -->|Oui| F[Action permise]
    E -->|Non| G[403 Forbidden]
    D -->|Aucun| G
```



---
layout: section
---

# 2. TP — Un pod lecteur limité

~30 min



---
layout: default
---

# TP 1 — SA + Role + RoleBinding

`rbac-reader.yaml` :

```yaml
apiVersion: v1
kind: ServiceAccount
metadata: { name: pod-reader, namespace: training }
---
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata: { name: pod-reader, namespace: training }
rules:
  - apiGroups: [""]
    resources: [pods, pods/log]
    verbs: [get, list, watch]
---
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata: { name: pod-reader, namespace: training }
subjects:
  - kind: ServiceAccount
    name: pod-reader
    namespace: training
roleRef:
  kind: Role
  name: pod-reader
  apiGroup: rbac.authorization.k8s.io
```



---
layout: default
---

# TP 2 — Un pod qui utilise le SA

`pod-kubectl.yaml` :

```yaml {all|6}
apiVersion: v1
kind: Pod
metadata:
  name: kubectl-client
  namespace: training
spec:
  serviceAccountName: pod-reader
  containers:
    - name: kubectl
      image: bitnami/kubectl:1.31
      command: ["sleep", "infinity"]
```

```bash
kubectl apply -f pod-kubectl.yaml
kubectl get pod kubectl-client
```



---
layout: default
---

# TP 3 — Tester les permissions autorisées

```bash
# Entrer dans le pod
kubectl exec -it kubectl-client -- sh

# Dans le pod, tester ce qui est autorisé :
kubectl auth can-i get pods
kubectl auth can-i list pods
kubectl auth can-i watch pods
```

<v-click>

Sortie attendue :

```
yes
yes
yes
```

</v-click>

<br>

<v-click>

```bash
# Preuve directe :
kubectl get pods
kubectl logs kubectl-client    # accès aux logs d'un autre pod
```

</v-click>



---
layout: default
---

# TP 4 — Tester les actions refusées

Dans le pod, essayer :

```bash
kubectl auth can-i get secrets
kubectl auth can-i create deployments
kubectl auth can-i delete pods
```

<v-click>

Sortie :

```
no
no
no
```

</v-click>

<br>

<v-click>

Tentative en direct :

```bash
kubectl get secrets
# Error from server (Forbidden): secrets is forbidden:
# User "system:serviceaccount:training:pod-reader"
# cannot list resource "secrets" in ... namespace "training"
```

</v-click>



---
layout: default
---

# kubectl auth can-i : aller plus loin

```bash
# Tester un verbe précis
kubectl auth can-i create deployments --namespace=training

# Tester en se faisant passer pour un autre SA
kubectl auth can-i get secrets \
  --as=system:serviceaccount:training:pod-reader

# Tester en tant qu'utilisateur humain
kubectl auth can-i '*' '*' --as=alice@example.com

# Lister TOUTES les permissions d'un SA
kubectl auth can-i --list \
  --as=system:serviceaccount:training:pod-reader
```



---
layout: default
---

# Erreurs fréquentes

<v-clicks>

- Oublier `apiGroup` dans `roleRef` du binding
- Se tromper d'apiGroup dans les rules (core vs apps vs batch)
- Oublier `namespace` dans le `subject` du binding
- Utiliser un ClusterRole avec un RoleBinding par erreur
- Garder le SA `default` en prod
- Donner `verbs: ["*"]` par facilité

</v-clicks>



---
layout: default
---

# Bonnes pratiques

<v-clicks>

- Un SA **dédié** par application
- **Principe de moindre privilège** strict
- `automountServiceAccountToken: false` si pas d'appel API
- Réutiliser les ClusterRoles prédéfinis (`view`, `edit`)
- Auditer avec `kubectl auth can-i --list` régulièrement
- Versionner les manifests RBAC dans Git comme le reste

</v-clicks>



---
layout: center
---

# Synthèse du module

**Sujet** × **Verbe** × **Ressource**

<br>

Un SA existe, un Role définit, un Binding relie.

<br>

`kubectl auth can-i` répond à toutes les questions.



---
layout: default
---

# Pour aller plus loin

- Documentation officielle — RBAC Authorization
  `kubernetes.io/docs/reference/access-authn-authz/rbac/`
- ClusterRoles prédéfinis
  `kubernetes.io/docs/reference/access-authn-authz/rbac/#default-roles-and-role-bindings`
- Outil `rbac-tool` — audit des permissions
  `github.com/alcideio/rbac-tool`
- Outil `rakkess` — matrice des permissions
  `github.com/corneliusweig/rakkess`
- Certification CKS (Certified Kubernetes Security Specialist)



---
layout: end
---

# Fin du Module 3.4

Pause de 10 min, puis Module 3.5 — NetworkPolicies


