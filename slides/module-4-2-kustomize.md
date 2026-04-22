---
layout: section
---
# Module 4.2
## Kustomize — composition par patchs

Formation CDA — Kubernetes avec k3s



---
layout: default
---

# Objectifs pédagogiques

À la fin de ce module, vous saurez :

<v-clicks>

- Distinguer la philosophie **patch** de la philosophie **template**
- Structurer un projet en `base/` et `overlays/`
- Écrire un `kustomization.yaml` fonctionnel
- Prévisualiser avec `kubectl kustomize`
- Déployer avec `kubectl apply -k`

</v-clicks>



---
layout: default
---

# Prérequis

Vous maîtrisez déjà :

<v-clicks>

- Les **manifests YAML** de Deployment et Service
- La structure d'un projet en dossiers Git
- Le module **Helm** qu'on vient de voir

</v-clicks>

<br>

<v-click>

Vérifier que Kustomize est inclus dans kubectl :

```bash
kubectl kustomize --help | head -3
# Build a set of KRM resources using a 'kustomization.yaml' file.
```

</v-click>



---
layout: section
---

# 1. Philosophie et concepts

Des Lego, pas des moules



---
layout: default
---

# La philosophie sans templating

<v-clicks>

- Le YAML reste du YAML, valide et lisible
- Pas de `{{ }}`, pas de placeholders
- On compose : une **base** + des **overlays**
- Chaque overlay est un ensemble de **patchs**
- Résultat : YAML pur rendu par Kustomize

</v-clicks>

<br>

<v-click>

Principe : *"Configuration as data, not as code"*

</v-click>



---
layout: default
---

# Les 3 concepts clés

| Concept | Rôle |
|---|---|
| **Base** | Manifests YAML valides et complets |
| **Overlay** | Modifications par-dessus une base |
| **kustomization.yaml** | Fichier qui orchestre le tout |

<br>

<v-clicks>

- Une base doit être **déployable telle quelle**
- Un overlay référence une base et applique des patchs
- Le `kustomization.yaml` est OBLIGATOIRE dans chaque dossier Kustomize

</v-clicks>



---
layout: default
---

# Le flux Kustomize

```mermaid
flowchart LR
    A[base/<br/>YAML complets] --> C[Moteur Kustomize]
    B[overlay/<br/>patchs] --> C
    C --> D[YAML final]
    D --> E[kubectl apply]
    E --> F[Cluster K8s]
```



---
layout: default
---

# Anatomie d'un kustomization.yaml

Dans une **base** :

```yaml
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization
resources:
  - deployment.yaml
  - service.yaml
commonLabels:
  app.kubernetes.io/name: whoami
```

<v-click>

Dans un **overlay** :

```yaml
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization
namespace: prod
resources:
  - ../../base
patches:
  - path: replicas-patch.yaml
namePrefix: prod-
```

</v-click>



---
layout: default
---

# Les patches

**Strategic Merge Patch** (défaut) :

```yaml
# replicas-patch.yaml
apiVersion: apps/v1
kind: Deployment
metadata: { name: whoami }
spec:
  replicas: 5
```

<v-click>

**JSON Patch (RFC 6902)** pour cas précis :

```yaml
patches:
  - target: { kind: Deployment, name: whoami }
    patch: |
      - op: replace
        path: /spec/replicas
        value: 5
      - op: add
        path: /spec/template/spec/containers/0/env/-
        value: { name: DEBUG, value: "true" }
```

</v-click>



---
layout: section
---

# 2. TP — base + overlays

~35 min



---
layout: default
---

# TP — Structure du lab

```
kustomize-lab/
├── base/
│   ├── kustomization.yaml
│   ├── deployment.yaml
│   └── service.yaml
└── overlays/
    ├── dev/
    │   ├── kustomization.yaml
    │   └── replicas-patch.yaml
    └── prod/
        ├── kustomization.yaml
        ├── replicas-patch.yaml
        └── resources-patch.yaml
```

```bash
mkdir -p kustomize-lab/{base,overlays/{dev,prod}}
cd kustomize-lab
```



---
layout: default
---

# TP — base/deployment.yaml et service.yaml

`base/deployment.yaml` :

```yaml
apiVersion: apps/v1
kind: Deployment
metadata: { name: whoami }
spec:
  replicas: 1
  selector:
    matchLabels: { app: whoami }
  template:
    metadata: { labels: { app: whoami } }
    spec:
      containers:
        - name: whoami
          image: traefik/whoami:v1.10
          ports: [{ containerPort: 80 }]
```

<v-click>

`base/service.yaml` :

```yaml
apiVersion: v1
kind: Service
metadata: { name: whoami }
spec:
  selector: { app: whoami }
  ports: [{ port: 80, targetPort: 80 }]
```

</v-click>



---
layout: default
---

# TP — base/kustomization.yaml

```yaml
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization
resources:
  - deployment.yaml
  - service.yaml
commonLabels:
  app.kubernetes.io/name: whoami
  app.kubernetes.io/part-of: demo-app
```

```bash
# Rendu de la base sans overlay
kubectl kustomize base/
```



---
layout: default
---

# TP — overlay dev

`overlays/dev/kustomization.yaml` :

```yaml
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization
namespace: dev
namePrefix: dev-
resources:
  - ../../base
commonLabels:
  environment: dev
```

```bash
kubectl kustomize overlays/dev/
```



---
layout: default
---

# TP — overlay prod : patches

`overlays/prod/replicas-patch.yaml` :

```yaml
apiVersion: apps/v1
kind: Deployment
metadata: { name: whoami }
spec:
  replicas: 4
```

<v-click>

`overlays/prod/resources-patch.yaml` :

```yaml
apiVersion: apps/v1
kind: Deployment
metadata: { name: whoami }
spec:
  template:
    spec:
      containers:
        - name: whoami
          resources:
            requests: { cpu: "100m", memory: "64Mi" }
            limits:   { cpu: "500m", memory: "256Mi" }
```

</v-click>



---
layout: default
---

# TP — overlay prod : kustomization.yaml

```yaml
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization
namespace: prod
namePrefix: prod-
resources:
  - ../../base
patches:
  - path: replicas-patch.yaml
  - path: resources-patch.yaml
commonLabels:
  environment: prod
```

```bash
# Visualiser AVANT d'appliquer
kubectl kustomize overlays/prod/
```



---
layout: default
---

# TP — Déployer

```bash
# Créer les namespaces
kubectl create namespace dev
kubectl create namespace prod

# Déployer dev
kubectl apply -k overlays/dev/
```

<v-click>

```bash
# Déployer prod
kubectl apply -k overlays/prod/
```

</v-click>

<br>

<v-click>

```bash
kubectl get deploy -A -l app.kubernetes.io/name=whoami
# NAMESPACE  NAME          READY
# dev        dev-whoami    1/1
# prod       prod-whoami   4/4
```

</v-click>



---
layout: default
---

# Helm vs Kustomize — bilan

| Critère | Helm | Kustomize |
|---|---|---|
| Approche | Templating | Patch |
| Courbe | Plus raide | Plus douce |
| Distribution | Forte (repos) | Faible (Git) |
| État | En cluster | Aucune |
| Rollback | Natif | Via Git |
| Complexité max | Très élevée | Moyenne |
| Intégration kubectl | Séparé | Intégré `-k` |
| Standard | CNCF | SIG Kubernetes |



---
layout: default
---

# Erreurs fréquentes

<v-clicks>

- Oublier le `kustomization.yaml` dans un dossier
- `commonLabels` changés après déploiement → selector casse
- Patch sans `name` → fusion échoue
- Chemin `resources` relatif incorrect
- Oublier de créer le namespace avant `apply -k`
- Confondre `patches` et l'ancien `patchesStrategicMerge`

</v-clicks>



---
layout: default
---

# Bonnes pratiques

<v-clicks>

- Une **base** volontairement minimale, pas "prod"
- Un overlay par environnement clairement nommé
- Toujours `kubectl kustomize` avant `apply -k`
- Utiliser `images:` pour les tags, pas des patchs
- Versionner TOUT dans Git, même les overlays
- Documenter le `kubectl apply -k overlays/<env>/` dans README

</v-clicks>



---
layout: center
---

# Synthèse du module

**Base** = YAML minimal valide

**Overlay** = patchs par environnement

**kustomization.yaml** = le chef d'orchestre

<br>

`kubectl kustomize` pour voir, `kubectl apply -k` pour déployer.



---
layout: default
---

# Pour aller plus loin

- Documentation Kustomize
  `kustomize.io`
- Spec officielle du kustomization.yaml
  `kubectl.docs.kubernetes.io/references/kustomize/kustomization/`
- JSON Patch RFC 6902
  `datatracker.ietf.org/doc/html/rfc6902`
- Comparaison visuelle Helm vs Kustomize
  `kubectl.docs.kubernetes.io/guides/introduction/kustomize/`
- GitOps avec Kustomize (ArgoCD natif)
  `argo-cd.readthedocs.io`



---
layout: end
---

# Fin du Module 4.2

Pause de 10 min, puis Module 4.3 — Debug et outillage


