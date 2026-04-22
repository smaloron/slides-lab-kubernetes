---
layout: section
---
# Module 1.5

## Namespaces, Labels, Selectors

Organiser et cibler les ressources d'un cluster Kubernetes

<div class="pt-8 text-sm opacity-75">
Formation Kubernetes avec k3s<br>
</div>



---
layout: default
---

# Objectifs pédagogiques

À la fin de ce module, vous saurez :

<v-clicks>

- Créer et utiliser des **namespaces** pour cloisonner un cluster
- Poser des **labels** pertinents sur vos ressources
- Comprendre comment un **selector** cible des Pods
- Filtrer les ressources avec `kubectl get -l`
- Reconnaître le piège du **selector immuable** d'un Deployment
- Appliquer les conventions de labels recommandées par Kubernetes

</v-clicks>



---
layout: default
---

# Prérequis

Vous devez maîtriser (modules 1.1 à 1.4) :

<v-clicks>

- Le cluster k3s à 3 nœuds est démarré et accessible
- `kubectl get`, `describe`, `apply`, `delete` sur les Pods
- Écriture d'un manifest **Deployment** avec `replicas` et `template`
- Le fichier `deploy-whoami.yaml` du module 1.4 est prêt
- La commande `kubectl config set-context --current --namespace=...`

</v-clicks>

<v-click>

<div class="mt-8 p-4 bg-blue-500/10 rounded">
Vérification rapide avant de commencer :
<br>
<code>kubectl get nodes</code> doit afficher 3 nœuds <strong>Ready</strong>.
</div>

</v-click>



---
layout: section
---

# Partie 1 — Les Namespaces

Cloisonner logiquement le cluster



---
layout: two-cols-header
---

# Qu'est-ce qu'un namespace ?

::left::

**Définition simple**

Un namespace est un **dossier virtuel** qui regroupe des ressources
Kubernetes.

Dans un même cluster, on peut avoir plusieurs namespaces étanches.

::right::

**À quoi ça sert ?**

<v-clicks>

- Séparer les **environnements** (dev, staging, prod)
- Séparer les **équipes** sur un cluster partagé
- Appliquer des **quotas** (CPU, mémoire) par zone
- Avoir deux ressources du **même nom** sans conflit

</v-clicks>



---
layout: default
---

# Visualisation d'un cluster avec namespaces

```mermaid
flowchart TB
    Cluster["Cluster k3s (3 nœuds)"]
    subgraph NS1["Namespace : dev"]
        P1["Pod whoami"]
        P2["Pod postgres"]
    end
    subgraph NS2["Namespace : staging"]
        P3["Pod whoami"]
        P4["Pod postgres"]
    end
    subgraph NS3["Namespace : kube-system"]
        P5["Pod coredns"]
        P6["Pod traefik"]
    end
    Cluster --> NS1
    Cluster --> NS2
    Cluster --> NS3
```

<div class="mt-4 text-sm">
Deux Pods nommés <code>whoami</code> peuvent coexister : ils sont dans
des namespaces différents.
</div>



---
layout: default
---

# Les commandes de base

```bash {all|1-2|4-5|7-8|10-11|all}
# Lister tous les namespaces du cluster
kubectl get namespaces         # ou : kubectl get ns

# Créer un namespace
kubectl create namespace dev

# Voir les ressources d'un namespace précis
kubectl get pods -n dev

# Voir les ressources de TOUS les namespaces
kubectl get pods --all-namespaces    # ou : -A
```

<v-click>

<div class="mt-4 p-3 bg-yellow-500/10 rounded text-sm">
Astuce : basculer le namespace par défaut de votre session
<code>kubectl config set-context --current --namespace=dev</code>
</div>

</v-click>



---
layout: default
---

# Démonstration — créer deux environnements

```bash {all|1-3|5-7|9-11|all}
# 1. Créer les deux namespaces
kubectl create namespace dev
kubectl create namespace staging

# 2. Déployer la même app whoami dans les deux
kubectl apply -f deploy-whoami.yaml -n dev
kubectl apply -f deploy-whoami.yaml -n staging

# 3. Vérifier la coexistence
kubectl get pods -n dev
kubectl get pods -n staging
kubectl get pods -A | grep whoami
```

<v-click>

**Résultat** : deux Deployments `whoami` indépendants, isolés, visibles
chacun dans leur namespace.

</v-click>



---
layout: section
---

# Partie 2 — Les Labels

Étiqueter les ressources



---
layout: two-cols-header
---

# Qu'est-ce qu'un label ?

::left::

**Définition**

Un label est une **paire clé/valeur** attachée à une ressource
Kubernetes (Pod, Deployment, Service...).

```yaml
metadata:
  name: whoami
  labels:
    app: whoami
    env: dev
    tier: frontend
```

::right::

**Règles**

<v-clicks>

- Clé et valeur en **chaîne de caractères**
- Une ressource peut avoir **plusieurs labels**
- Les labels sont **requêtables** (`kubectl get -l`)
- Plusieurs ressources peuvent partager les mêmes labels
- Modifiables à chaud (avec des exceptions)

</v-clicks>



---
layout: default
---

# À quoi servent les labels en pratique ?

```mermaid {scale: 0.7}
flowchart LR
    L["Labels<br>app=whoami<br>env=dev"] --> U1["Ciblage par<br>un Service"]
    L --> U2["Sélection par<br>un Deployment"]
    L --> U3["Filtrage kubectl<br>get -l"]
    L --> U4["Règles réseau<br>NetworkPolicy"]
    L --> U5["Groupement pour<br>monitoring"]
```

<div class="mt-6 text-sm">
Les labels sont le <strong>mécanisme universel de ciblage</strong>
dans Kubernetes. Tout ce qui veut "trouver un groupe de pods" passe
par les labels.
</div>



---
layout: default
---

# Poser des labels — manifest et CLI

```yaml {all|4-7|all}
apiVersion: v1
kind: Pod
metadata:
  name: whoami
  labels:
    app: whoami
    env: dev
spec:
  containers:
    - name: whoami
      image: traefik/whoami:v1.10
```

```bash
# Ajouter un label à chaud sur un Pod existant
kubectl label pod whoami tier=frontend

# Modifier la valeur d'un label existant (--overwrite obligatoire)
kubectl label pod whoami env=staging --overwrite

# Retirer un label (le - à la fin)
kubectl label pod whoami tier-
```



---
layout: default
---

# Filtrer avec les labels — les sélecteurs de requête

```bash {all|1-2|4-5|7-8|10-11|13-14|all}
# Tous les pods ayant le label app=whoami
kubectl get pods -l app=whoami

# Tous les pods qui ne sont PAS en env=prod
kubectl get pods -l 'env!=prod'

# Plusieurs conditions (ET logique)
kubectl get pods -l 'app=whoami,env=dev'

# Label présent peu importe sa valeur
kubectl get pods -l tier

# Valeur dans un ensemble (syntaxe "in")
kubectl get pods -l 'env in (dev,staging)'
```

<v-click>

<div class="mt-4 p-3 bg-blue-500/10 rounded text-sm">
Ajoutez <code>--show-labels</code> pour voir les labels directement
dans la liste : <code>kubectl get pods --show-labels</code>
</div>

</v-click>



---
layout: default
---

# Les conventions de labels recommandées

Kubernetes recommande ces clés standard (préfixe `app.kubernetes.io/`) :

| Clé | Exemple | Rôle |
|---|---|---|
| `app.kubernetes.io/name` | `whoami` | Nom de l'application |
| `app.kubernetes.io/instance` | `whoami-prod` | Instance déployée |
| `app.kubernetes.io/version` | `1.10.0` | Version de l'app |
| `app.kubernetes.io/component` | `frontend` | Rôle dans l'architecture |
| `app.kubernetes.io/part-of` | `shopping-cart` | Application globale |
| `app.kubernetes.io/managed-by` | `helm` | Outil de gestion |

<v-click>

<div class="mt-4 text-sm">
<strong>Pourquoi suivre ces conventions ?</strong> Les outils tiers
(Helm, Argo CD, Prometheus, Grafana) les comprennent nativement.
</div>

</v-click>



---
layout: section
---

# Partie 3 — Les Selectors

Comment une ressource en cible une autre



---
layout: default
---

# Le trio gagnant : labels + selector

```mermaid
flowchart LR
    D["Deployment<br>selector:<br>app=whoami"]
    P1["Pod<br>labels: app=whoami"]
    P2["Pod<br>labels: app=whoami"]
    P3["Pod<br>labels: app=whoami"]
    S["Service<br>selector:<br>app=whoami"]
    D -->|maintient| P1
    D -->|maintient| P2
    D -->|maintient| P3
    S -.->|route le trafic vers| P1
    S -.->|route le trafic vers| P2
    S -.->|route le trafic vers| P3
```

<div class="mt-4 text-sm">
Le <strong>Deployment</strong> crée les pods et vérifie qu'ils portent
les bons labels. Le <strong>Service</strong> utilise les <strong>mêmes
labels</strong> pour router le trafic.
</div>



---
layout: default
---

# Syntaxe du selector dans un Deployment

```yaml {all|5-7|11-13|all}
apiVersion: apps/v1
kind: Deployment
metadata:
  name: whoami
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
```

<v-click>

<div class="mt-2 p-3 bg-red-500/10 rounded text-sm">
<strong>Règle d'or</strong> : le <code>selector.matchLabels</code> du
Deployment DOIT matcher les <code>template.metadata.labels</code>.
Sinon, le Deployment est refusé.
</div>

</v-click>



---
layout: default
---

# Syntaxe du selector dans un Service

```yaml {all|6-8|all}
apiVersion: v1
kind: Service
metadata:
  name: whoami-svc
spec:
  selector:
    app: whoami
  ports:
    - port: 80
      targetPort: 80
```

<v-click>

<div class="mt-4 text-sm">
Le Service route le trafic vers <strong>tous</strong> les Pods portant
<code>app=whoami</code>, <strong>dans le même namespace</strong> que
le Service.
</div>

</v-click>

<v-click>

<div class="mt-4 p-3 bg-yellow-500/10 rounded text-sm">
Pas de <code>matchLabels</code> ici : pour le Service, la syntaxe est
directement <code>selector: { cle: valeur }</code>. Historique du projet,
on s'y fait.
</div>

</v-click>



---
layout: default
---

# Le piège — le selector d'un Deployment est IMMUABLE

<v-clicks>

- Une fois un Deployment créé, vous ne pouvez **plus changer** son
  `selector.matchLabels`
- Même chose pour le StatefulSet et le Job
- Seule solution : **supprimer et recréer** le Deployment
- Les labels du template (dans `spec.template.metadata.labels`) sont
  modifiables, eux

</v-clicks>

<v-click>

```bash
# Tentative de modif du selector → erreur
kubectl apply -f deploy-whoami-v2.yaml
# The Deployment "whoami" is invalid: spec.selector: Invalid value:
# field is immutable
```

</v-click>



---
layout: section
---

# TP — Jouer avec namespaces, labels, selectors

20 minutes de pratique guidée



---
layout: default
---

# TP — Étape 1 : les deux environnements

```bash {all|1-3|5-7|9-11|all}
# Créer deux namespaces
kubectl create namespace dev
kubectl create namespace staging

# Déployer la même app dans les deux
kubectl apply -f deploy-whoami.yaml -n dev
kubectl apply -f deploy-whoami.yaml -n staging

# Observer les 6 pods au total
kubectl get pods -A -l app=whoami
kubectl get pods -n dev --show-labels
```

<v-click>

<div class="mt-4 p-3 bg-green-500/10 rounded text-sm">
<strong>Validation</strong> : la commande <code>kubectl get pods -A -l app=whoami</code>
doit afficher 6 pods (3 dev + 3 staging).
</div>

</v-click>



---
layout: default
---

# TP — Étape 2 : manipulation des labels

```bash {all|1-3|5-7|9-12|14-15|all}
# Se positionner dans dev
kubectl config set-context --current --namespace=dev
kubectl get pods

# Récupérer un nom de pod (noter le nom complet)
POD=$(kubectl get pod -l app=whoami -o name | head -1)
echo $POD

# Ajouter, modifier, supprimer des labels
kubectl label $POD tier=frontend
kubectl label $POD env=dev
kubectl get $POD --show-labels

# Essayer de modifier sans --overwrite
kubectl label $POD env=staging
```



---
layout: default
---

# TP — Étape 3 : le test qui casse tout

```bash {all|1-3|5-8|10-13|all}
# Prendre un pod géré par le Deployment whoami
POD=$(kubectl get pod -l app=whoami -o name | head -1)
kubectl get pods   # on a 3 pods

# Changer SON label principal : il devient orphelin
kubectl label $POD app=errant --overwrite
kubectl get pods   # surprise : 4 pods !
kubectl get pods -l app=whoami  # seulement 3 !

# Le Deployment a recréé un pod pour compenser
kubectl get pods -l app=errant  # le pod orphelin est là
# Nettoyer
kubectl delete $POD
```

<v-click>

<div class="mt-2 p-3 bg-red-500/10 rounded text-sm">
<strong>À retenir</strong> : un pod dont le label ne matche plus le
selector du Deployment devient <strong>orphelin</strong>. Le
Deployment en crée un nouveau, et l'orphelin continue à tourner.
</div>

</v-click>



---
layout: default
---

# TP — Étape 4 : nettoyage

```bash {all|1-3|5-7|9-10|all}
# Revenir au namespace training
kubectl config set-context --current --namespace=training
kubectl get pods

# Supprimer les ressources dans dev et staging
kubectl delete namespace dev
kubectl delete namespace staging

# Vérifier
kubectl get namespaces
```

<v-click>

<div class="mt-4 p-3 bg-blue-500/10 rounded text-sm">
Supprimer un namespace supprime <strong>tout ce qu'il contient</strong> :
Pods, Deployments, Services, Secrets... Raccourci puissant mais
<strong>dangereux</strong> en production.
</div>

</v-click>



---
layout: center
---

# Synthèse du module

<div class="grid grid-cols-3 gap-4 mt-6 text-sm">

<div class="p-3 bg-blue-500/10 rounded">
<strong>Namespaces</strong><br><br>
Dossiers virtuels.<br>
Cloisonnement logique.<br>
Même nom possible<br>
dans deux namespaces.<br>
Pas de sécurité réseau par défaut.
</div>

<div class="p-3 bg-green-500/10 rounded">
<strong>Labels</strong><br><br>
Paires clé/valeur.<br>
Plusieurs par ressource.<br>
Modifiables à chaud.<br>
Base de toute recherche<br>
et ciblage.
</div>

<div class="p-3 bg-yellow-500/10 rounded">
<strong>Selectors</strong><br><br>
Requête sur les labels.<br>
Utilisés par Deployment,<br>
Service, NetworkPolicy.<br>
<strong>Immuables</strong> sur<br>
un Deployment créé.
</div>

</div>

<v-click>

<div class="mt-6 text-center text-sm italic">
La règle d'or : labels cohérents entre le selector du Deployment et
le template des Pods.
</div>

</v-click>



---
layout: default
---

# Pour aller plus loin

<v-clicks>

- Documentation officielle sur les namespaces :
  `kubernetes.io/docs/concepts/overview/working-with-objects/namespaces/`
- Documentation officielle sur les labels et selectors :
  `kubernetes.io/docs/concepts/overview/working-with-objects/labels/`
- Labels recommandés par Kubernetes :
  `kubernetes.io/docs/concepts/overview/working-with-objects/common-labels/`
- Commande utile : `kubectl explain pod.metadata.labels`
- Outil TUI : `k9s` (navigation visuelle par namespace)

</v-clicks>

<v-click>

<div class="mt-4 p-3 bg-blue-500/10 rounded text-sm">
<strong>À préparer pour le module suivant</strong> : les Services et
la découverte DNS interne. On va enfin exposer proprement notre
application whoami et voir la magie du DNS Kubernetes.
</div>

</v-click>



---
layout: end
---

# Fin du module 1.5

Questions ?

<div class="mt-8 text-sm opacity-75">
Prochain module : 2.1 — Services et découverte
</div>


