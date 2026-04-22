---
layout: section
---
# Module 1.3

## kubectl et premier manifest

<div class="pt-8 text-sm opacity-75">
Formation Kubernetes avec k3s<br>
</div>



---
layout: default
---

# Objectifs pédagogiques

À la fin de ce module, vous saurez :

<v-clicks>

- Utiliser les **verbes essentiels** de `kubectl`
- Lire et écrire un **manifest YAML** Kubernetes
- Distinguer `apiVersion`, `kind`, `metadata`, `spec`
- Cloisonner vos ressources avec les **namespaces**
- Étiqueter vos ressources avec des **labels**
- Déployer et inspecter votre **premier Pod**

</v-clicks>



---
layout: default
---

# Prérequis acquis

Vous maîtrisez déjà :

<v-clicks>

- Les **conteneurs Docker** (images, run, logs, exec)
- **Docker Swarm** (services, stacks, scaling)
- **Multipass** pour créer des VMs
- Le **cluster k3s** à 3 nœuds monté en 1.1
- L'architecture Kubernetes vue en 1.2

</v-clicks>

<br>

<v-click>

**Ce que nous allons ajouter aujourd'hui :** la couche de dialogue.

</v-click>



---
layout: section
---

# Partie 1
## kubectl, le client universel



---
layout: default
---

# Qu'est-ce que kubectl ?

<v-clicks>

- Le **client officiel** en ligne de commande de Kubernetes
- Traduit vos intentions en **requêtes HTTPS** vers l'API server
- Un seul binaire, tourne sur Linux, macOS, Windows
- Configuration dans `~/.kube/config` (le **kubeconfig**)
- Travaille sur **n'importe quel cluster** (k3s, EKS, GKE…)

</v-clicks>



---
layout: default
---

# Comment kubectl parle au cluster

```mermaid
flowchart LR
    U[Vous] -->|commande| K[kubectl]
    K -->|HTTPS + JSON| A[API server]
    A -->|lit / écrit| E[(etcd / SQLite)]
    A -->|notifie| S[Scheduler / Contrôleurs]
    S -->|ordre| N[kubelet sur le nœud]
    N -->|run| P[Conteneur]
```



---
layout: default
---

# Anatomie d'une commande kubectl

```bash
kubectl  get  pods  -n training  -o wide
#   │     │    │        │           │
#   │     │    │        │           └── format de sortie
#   │     │    │        └────────────── namespace ciblé
#   │     │    └─────────────────────── type de ressource
#   │     └──────────────────────────── verbe (action)
#   └────────────────────────────────── le client
```

<v-click>

**Le motif général :**

```bash
kubectl <verbe> <ressource> [nom] [flags]
```

</v-click>



---
layout: default
---

# Les verbes d'inspection

| Verbe | Usage | Exemple |
|---|---|---|
| `get` | Liste ou affiche des ressources | `kubectl get pods` |
| `describe` | Détails complets + événements | `kubectl describe pod whoami` |
| `logs` | Sortie standard du conteneur | `kubectl logs whoami` |
| `top` | Consommation CPU/RAM | `kubectl top pods` |
| `api-resources` | Liste les types disponibles | `kubectl api-resources` |



---
layout: default
---

# Les verbes d'action

| Verbe | Usage | Exemple |
|---|---|---|
| `apply` | Crée ou met à jour depuis un fichier | `kubectl apply -f pod.yaml` |
| `delete` | Supprime une ressource | `kubectl delete pod whoami` |
| `scale` | Change le nombre de répliques | `kubectl scale deploy/x --replicas=5` |
| `exec` | Lance une commande dans un conteneur | `kubectl exec -it whoami -- sh` |
| `port-forward` | Tunnel local vers un pod | `kubectl port-forward pod/x 8080:80` |



---
layout: default
---

# Les verbes pour apprendre et comparer

<v-clicks>

- `kubectl explain pod` — documentation d'une ressource
- `kubectl explain pod.spec.containers` — navigation par champ
- `kubectl diff -f fichier.yaml` — aperçu avant apply
- `kubectl edit pod whoami` — édition à chaud (à éviter en prod)
- `kubectl --help` et `kubectl <verbe> --help`

</v-clicks>



---
layout: section
---

# Partie 2
## YAML, le langage de Kubernetes



---
layout: default
---

# Pourquoi YAML ?

<v-clicks>

- **Lisible** par un humain, contrairement au JSON ou à du binaire
- **Hiérarchique** : indentation = structure
- **Versionnable** dans Git, diffable proprement
- **Universel** : tous les outils K8s le parlent
- Un fichier = un ou plusieurs manifests séparés par `---`

</v-clicks>



---
layout: default
---

# Les 4 blocs sacrés d'un manifest

```yaml {all|1|2|3-5|6-11|all}
apiVersion: v1              # version de l'API
kind: Pod                   # type de ressource
metadata:                   # identité de la ressource
  name: whoami
  labels: { app: whoami }
spec:                       # état désiré
  containers:
    - name: whoami
      image: traefik/whoami:v1.10
      ports:
        - containerPort: 80
```



---
layout: section
---

# Partie 3
## Organiser le cluster



---
layout: default
---

# Les namespaces

<v-clicks>

- Un **cloisonnement logique** des ressources
- Un pod `nginx` dans `dev` ≠ un pod `nginx` dans `prod`
- Base de quotas, de RBAC, de NetworkPolicy
- 4 namespaces par défaut : `default`, `kube-system`, `kube-public`, `kube-node-lease`
- Changer de namespace **courant** :

</v-clicks>

<v-click>

```bash
kubectl config set-context --current --namespace=training
```

</v-click>



---
layout: default
---

# Les labels

<v-clicks>

- Des **paires clé/valeur** attachées à n'importe quelle ressource
- Usage : **identifier**, **grouper**, **filtrer**
- Conventions Kubernetes :
  - `app.kubernetes.io/name`
  - `app.kubernetes.io/instance`
  - `app.kubernetes.io/part-of`
- Modifiables à chaud : `kubectl label pod whoami env=dev`
- Consultables : `kubectl get pods --show-labels`

</v-clicks>



---
layout: default
---

# Les selectors

<v-clicks>

- Un **filtre** basé sur les labels
- Utilisé par les Services pour trouver les Pods à router
- Utilisé par les Deployments pour gérer leurs Pods
- Syntaxe :

</v-clicks>

<v-click>

```yaml
selector:
  matchLabels:
    app: whoami
    tier: frontend
```

</v-click>

<v-click>

Et en ligne de commande :

```bash
kubectl get pods -l app=whoami
kubectl get pods -l 'app in (whoami, nginx)'
kubectl get pods -l 'env!=prod'
```

</v-click>



---
layout: section
---

# Partie 4
## TP 1.3 — Votre premier Pod



---
layout: default
---

# Étape 1 — Créer le namespace de travail

```bash
# Créer le namespace dédié à la formation
kubectl create namespace training

# Le définir comme namespace par défaut dans le contexte actuel
kubectl config set-context --current --namespace=training

# Vérifier
kubectl config view --minify | grep namespace
kubectl get ns
```

<v-click>

**Vérification attendue :** la sortie de `grep namespace` affiche `namespace: training`.

</v-click>



---
layout: default
---

# Étape 2 — Écrire `pod-whoami.yaml`

```yaml {all|1-2|3-6|7-12}
apiVersion: v1
kind: Pod
metadata:
  name: whoami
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
layout: default
---

# Étape 3 — Déployer et inspecter

```bash
# Déployer le pod
kubectl apply -f pod-whoami.yaml

# Lister les pods (avec nœud d'exécution)
kubectl get pods -o wide

# Détails complets et événements
kubectl describe pod whoami

# Logs du conteneur
kubectl logs whoami
```

<v-click>

**À observer dans la sortie de `get pods -o wide` :** la colonne `NODE`
indique sur quel agent k3s le pod tourne.

</v-click>



---
layout: default
---

# Étape 4 — Interagir avec le pod

```bash
# Entrer dans le conteneur
kubectl exec -it whoami -- /bin/sh

# Dans le shell du conteneur :
# wget -qO- localhost
# exit

# Tunnel vers le pod depuis le poste hôte
kubectl port-forward pod/whoami 8080:80

# Dans un autre terminal :
# curl localhost:8080
```



---
layout: default
---

# Validation du TP

Vous devez être capable de :

<v-clicks>

- Identifier **sur quel nœud** tourne votre pod
- Accéder au pod via `port-forward` et obtenir la page whoami
- Expliquer ce que contient chaque section du manifest
- Relire votre fichier YAML dans 3 mois et tout comprendre
- Supprimer proprement : `kubectl delete -f pod-whoami.yaml`

</v-clicks>



---
layout: default
---

# Pièges classiques

<v-clicks>

- **Indentation YAML** : toujours des espaces, jamais de tabs
- **Namespace oublié** : pod invisible car dans un autre ns
- **Tag `latest`** : imprévisible, toujours figer une version
- **`kubectl edit` en prod** : la modif disparaît de votre Git
- **`containerPort` oublié** : non bloquant mais à documenter
- **Supprimer par nom** : préférer `delete -f` pour la symétrie

</v-clicks>



---
layout: center
---

# Synthèse

<div class="text-left max-w-3xl mx-auto">

- `kubectl` parle **HTTPS** à l'**API server**
- Un manifest = 4 blocs : **apiVersion**, **kind**, **metadata**, **spec**
- **Namespaces** pour cloisonner, **labels** pour identifier
- Les **selectors** relient dynamiquement les ressources
- `describe` **avant** `logs`, toujours
- `apply -f fichier.yaml` **toujours**, jamais de commandes impératives en prod

</div>



---
layout: default
---

# Pour aller plus loin

<v-clicks>

- **Cheat sheet officiel kubectl**
  `kubernetes.io/docs/reference/kubectl/quick-reference/`
- **Explication interactive d'un manifest**
  `kubectl explain pod.spec.containers --recursive`
- **Schéma YAML pour VS Code**
  Extension « Kubernetes » par Microsoft + YAML par RedHat
- **Killercoda** : scénarios pratiques en ligne, gratuits
- **Documentation k3s** : `docs.k3s.io`
- **Préparation certif CKAD** : `killer.sh`

</v-clicks>



---
layout: end
class: text-center
---

# Module 1.3 terminé

## Questions ?

Prochain module : **1.4 — Deployments et ReplicaSets**


