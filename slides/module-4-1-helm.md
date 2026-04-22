---
layout: section
---
# Module 4.1
## Helm — le gestionnaire de paquets Kubernetes

Formation CDA — Kubernetes avec k3s



---
layout: default
---

# Objectifs pédagogiques

À la fin de ce module, vous saurez :

<v-clicks>

- Distinguer chart, values, release, repository
- Installer et personnaliser un chart public
- Créer votre propre chart Helm
- Utiliser `install`, `upgrade`, `rollback`, `uninstall`
- Déployer la même application en dev et prod

</v-clicks>



---
layout: default
---

# Prérequis

Vérifier que Helm est installé :

```bash
helm version
# version.BuildInfo{Version:"v3.x.x", ...}
```

Sinon, installation rapide :

```bash
# macOS
brew install helm

# Linux
curl -fsSL https://raw.githubusercontent.com/helm/helm/main/scripts/get-helm-3 | bash
```

<v-click>

<br>

Et vérifier l'accès au cluster :

```bash
kubectl get nodes       # 3 nœuds Ready
helm list               # vide ou ancien TP
```

</v-click>



---
layout: section
---

# 1. Concepts

Le vocabulaire Helm



---
layout: default
---

# Le problème sans Helm

<v-clicks>

- Une app Kubernetes = **10 à 50 manifests YAML**
- Multipliés par **3 environnements** (dev, staging, prod)
- Copier-coller avec `sed -i` à chaque variation
- Rien ne valide la cohérence entre fichiers
- Partager son app = partager un dossier entier

</v-clicks>

<br>

<v-click>

Besoin : **packager**, **paramétrer**, **versionner**, **distribuer**.

</v-click>



---
layout: default
---

# Qu'est-ce que Helm ?

<v-clicks>

- **CLI** en ligne de commande (`helm`)
- Gère des **charts** : paquets d'applications K8s
- Applique des **values** pour personnaliser
- Stocke l'**historique** des déploiements dans le cluster
- Permet **rollback** en une commande
- Standard CNCF depuis 2018

</v-clicks>



---
layout: default
---

# Les 5 concepts clés

| Concept | Équivalent apt/brew | Rôle |
|---|---|---|
| **Chart** | Paquet `.deb` | Template packagé |
| **Template** | Fichiers du paquet | YAML avec placeholders |
| **Values** | Config post-install | Variables du template |
| **Release** | Paquet installé | Instance d'un chart |
| **Repository** | Dépôt APT | Catalogue de charts |



---
layout: default
---

# Anatomie d'un template

Fichier `templates/deployment.yaml` :

```yaml {all|6|10|15}
apiVersion: apps/v1
kind: Deployment
metadata:
  name: {{ include "myapp.fullname" . }}
spec:
  replicas: {{ .Values.replicaCount }}
  selector:
    matchLabels: { app: {{ .Chart.Name }} }
  template:
    metadata: { labels: { app: {{ .Chart.Name }} } }
    spec:
      containers:
        - name: {{ .Chart.Name }}
          image: "{{ .Values.image.repo }}:{{ .Values.image.tag }}"
          resources:
            {{- toYaml .Values.resources | nindent 12 }}
```



---
layout: default
---

# Le flux de rendering

```mermaid
flowchart LR
    A[templates/*.yaml] --> C[Moteur Go]
    B[values.yaml + --set] --> C
    C --> D[Manifests K8s<br/>rendus]
    D --> E[kubectl apply<br/>via API]
    E --> F[Release<br/>dans cluster]
```



---
layout: default
---

# Cycle de vie d'une release

| Commande | Action |
|---|---|
| `helm install <release> <chart>` | Créer une nouvelle release |
| `helm upgrade <release> <chart>` | Mettre à jour une release |
| `helm rollback <release> <rev>` | Revenir à une révision antérieure |
| `helm uninstall <release>` | Supprimer une release |
| `helm list` | Lister les releases |
| `helm history <release>` | Historique des révisions |
| `helm get values <release>` | Values actuelles de la release |



---
layout: section
---

# 2. TP 1 — Installer Redis depuis Bitnami

~20 min



---
layout: default
---

# TP 1.1 — Ajouter le repository

```bash
# Ajouter le repository Bitnami
helm repo add bitnami https://charts.bitnami.com/bitnami

# Mettre à jour les index
helm repo update

# Lister ses repos
helm repo list
```

<v-click>

Rechercher un chart :

```bash
helm search repo redis
# NAME                    CHART VERSION  APP VERSION  DESCRIPTION
# bitnami/redis           20.3.0         7.4.1        Redis(R) is an open source...
# bitnami/redis-cluster   11.2.3         7.4.1        Redis(R) is an open source...
```

</v-click>



---
layout: default
---

# TP 1.2 — Lire les values par défaut

```bash
# Voir TOUTES les options configurables
helm show values bitnami/redis | less
```

<v-click>

Exemple de sections vues :

```yaml
architecture: replication     # standalone ou replication
auth:
  enabled: true
  password: ""                # généré si vide
master:
  count: 1
  persistence:
    enabled: true
    size: 8Gi
replica:
  replicaCount: 3
```

</v-click>



---
layout: default
---

# TP 1.3 — Installer Redis

```bash
# Installation minimale
helm install cache bitnami/redis \
  --namespace training \
  --set auth.enabled=false \
  --set architecture=standalone \
  --set master.persistence.size=512Mi
```

<v-click>

```bash
helm list
# NAME   NAMESPACE  REVISION  STATUS    CHART           APP VERSION
# cache  training   1         deployed  redis-20.3.0    7.4.1

kubectl get all -l app.kubernetes.io/instance=cache
```

</v-click>



---
layout: default
---

# TP 1.4 — Tester et exploiter

```bash
# Tester Redis depuis un pod temporaire
kubectl run redis-cli --rm -it \
  --image=redis:7-alpine --restart=Never -- \
  redis-cli -h cache-redis-master ping
```

<v-click>

```
PONG
```

</v-click>

<br>

<v-click>

Voir les values appliquées à cette release :

```bash
helm get values cache -n training
helm status cache -n training
helm history cache -n training
```

</v-click>



---
layout: default
---

# TP 1.5 — Upgrade et uninstall

```bash
# Changer une value (ajouter de la mémoire)
helm upgrade cache bitnami/redis \
  --reuse-values \
  --set master.resources.requests.memory=128Mi \
  -n training
```

<v-click>

```bash
helm history cache -n training
# REVISION  UPDATED  STATUS      DESCRIPTION
# 1         ...      superseded  Install complete
# 2         ...      deployed    Upgrade complete

helm rollback cache 1 -n training     # retour à la rev 1
```

</v-click>

<br>

<v-click>

```bash
# Nettoyage
helm uninstall cache -n training
```

</v-click>



---
layout: section
---

# 3. TP 2 — Créer son propre chart

~40 min



---
layout: default
---

# TP 2.1 — helm create

```bash
helm create demo-stack
tree demo-stack
```

<v-click>

```
demo-stack/
├── Chart.yaml              # Métadonnées du chart
├── values.yaml             # Values par défaut
├── charts/                 # Sous-charts (dépendances)
├── templates/
│   ├── _helpers.tpl        # Fonctions réutilisables
│   ├── deployment.yaml     # Deployment templaté
│   ├── service.yaml
│   ├── ingress.yaml
│   ├── hpa.yaml
│   ├── serviceaccount.yaml
│   ├── NOTES.txt           # Message post-install
│   └── tests/
│       └── test-connection.yaml
└── .helmignore
```

</v-click>



---
layout: default
---

# TP 2.2 — Chart.yaml et values.yaml

`demo-stack/Chart.yaml` :

```yaml
apiVersion: v2
name: demo-stack
description: "Mon premier chart whoami"
type: application
version: 0.1.0           # version DU CHART
appVersion: "v1.10"      # version DE L'APP
```

<v-click>

`demo-stack/values.yaml` (simplifié) :

```yaml
replicaCount: 2
image:
  repository: traefik/whoami
  tag: v1.10
  pullPolicy: IfNotPresent
message: "version par défaut"
service:
  type: ClusterIP
  port: 80
```

</v-click>



---
layout: default
---

# TP 2.3 — templates/deployment.yaml

Remplacer le contenu par :

```yaml {all|7|12|15-17}
apiVersion: apps/v1
kind: Deployment
metadata:
  name: {{ include "demo-stack.fullname" . }}
  labels:
    {{- include "demo-stack.labels" . | nindent 4 }}
spec:
  replicas: {{ .Values.replicaCount }}
  selector:
    matchLabels:
      {{- include "demo-stack.selectorLabels" . | nindent 6 }}
  template:
    metadata:
      labels:
        {{- include "demo-stack.selectorLabels" . | nindent 8 }}
    spec:
      containers:
        - name: whoami
          image: "{{ .Values.image.repository }}:{{ .Values.image.tag }}"
          env:
            - name: MESSAGE
              value: {{ .Values.message | quote }}
          ports:
            - containerPort: 80
```



---
layout: default
---

# TP 2.4 — Installer dev et prod

```bash
# Environnement dev
helm install dev ./demo-stack \
  -n dev --create-namespace \
  --set replicaCount=1 \
  --set message="Salut depuis le dev"
```

<v-click>

```bash
# Environnement prod (plus de répliques)
helm install prod ./demo-stack \
  -n prod --create-namespace \
  --set replicaCount=4 \
  --set message="Bonjour depuis la prod" \
  --set image.tag=v1.10.2
```

</v-click>

<br>

<v-click>

```bash
helm list -A
kubectl get deploy -A -l app.kubernetes.io/name=demo-stack
```

</v-click>



---
layout: default
---

# TP 2.5 — Upgrade et rollback

Modifier `values.yaml` ou utiliser `--set` :

```bash
# Upgrade dev : plus de répliques
helm upgrade dev ./demo-stack \
  -n dev \
  --reuse-values \
  --set replicaCount=3
```

<v-click>

```bash
helm history dev -n dev
# REVISION  STATUS      CHART           APP VERSION
# 1         superseded  demo-stack-0.1.0  v1.10
# 2         deployed    demo-stack-0.1.0  v1.10

kubectl get deploy dev-demo-stack -n dev
# READY = 3/3
```

</v-click>

<br>

<v-click>

```bash
# Rollback à la rev 1
helm rollback dev 1 -n dev
kubectl get deploy dev-demo-stack -n dev
# READY = 1/1
```

</v-click>



---
layout: default
---

# Nettoyage et premier aperçu Kustomize

```bash
helm uninstall dev -n prod --ignore-not-found
helm uninstall dev -n dev
helm uninstall prod -n prod
```

<br>

<v-click>

Helm vs Kustomize (vu au module 4.2) :

| Helm | Kustomize |
|---|---|
| Templating Go (placeholders) | Patchs superposés |
| Versions et distribution | Composition locale |
| Grand catalogue public | Focus sur son code |
| Complexité : courbe initiale | Simple à comprendre |

</v-click>



---
layout: default
---

# Erreurs fréquentes

<v-clicks>

- Oublier `--reuse-values` au `helm upgrade`
- Mettre la version du chart au lieu de la version de l'app
- Selector qui change entre deux rendus (labels trop dynamiques)
- `helm install` sans `--create-namespace` sur un ns absent
- Version de chart non incrémentée au changement
- Values de prod commit par erreur dans Git public

</v-clicks>



---
layout: default
---

# Bonnes pratiques

<v-clicks>

- Lire `helm show values` avant toute installation
- Utiliser `helm upgrade --install` pour l'idempotence
- Séparer values par environnement (`values-prod.yaml`)
- Versionner le chart ET le values séparément
- Tester en local avec `helm template` et `--dry-run`
- Signer les charts en production (Helm sigstore)

</v-clicks>



---
layout: center
---

# Synthèse du module

**Chart** = template packagé
**Values** = configuration
**Release** = instance déployée

<br>

`helm install`, `upgrade`, `rollback`, `uninstall`.

<br>

Même chart → N environnements → N releases.



---
layout: default
---

# Pour aller plus loin

- Documentation officielle Helm
  `helm.sh/docs`
- Artifact Hub — catalogue de charts
  `artifacthub.io`
- Best practices charts
  `helm.sh/docs/chart_best_practices/`
- Guide Go template
  `helm.sh/docs/chart_template_guide/`
- helm-diff : diff entre révisions
  `github.com/databus23/helm-diff`
- ArgoCD / Flux : GitOps basé sur Helm



---
layout: end
---

# Fin du Module 4.1

Pause de 15 min, puis Module 4.2 — Kustomize


