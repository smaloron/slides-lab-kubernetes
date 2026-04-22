---
layout: section
---
# Module 4.3
## Debug et outillage

Formation CDA — Kubernetes avec k3s



---
layout: default
---

# Objectifs pédagogiques

À la fin de ce module, vous saurez :

<v-clicks>

- Appliquer la méthode `describe → logs → events`
- Identifier les 5 erreurs classiques par leur STATUS
- Utiliser `kubectl debug` pour un pod qui ne démarre pas
- Exploiter `stern` et `k9s` en complément
- Diagnostiquer 7 pannes en < 10 min chacune

</v-clicks>



---
layout: default
---

# Prérequis

Vous maîtrisez déjà :

<v-clicks>

- Tous les modules précédents (pods, services, probes, RBAC...)
- Les commandes `kubectl get`, `apply`, `describe`
- La lecture d'un manifest YAML

</v-clicks>

<br>

<v-click>

Outils à installer avant le module :

```bash
# stern — agrégateur de logs
brew install stern                  # macOS
# ou : go install github.com/stern/stern@latest

# k9s — TUI pour Kubernetes
brew install k9s
# ou : curl -sS https://webi.sh/k9s | sh
```

</v-click>



---
layout: section
---

# 1. Méthodologie

describe → logs → events



---
layout: default
---

# La méthode universelle

```mermaid {scale: 0.55}
flowchart LR
    A[Problème<br/>signalé] --> B[kubectl get pods]
    B --> C{STATUS anormal ?}
    C -->|Oui| D[kubectl describe pod]
    D --> E[Section<br/>Events<br/>en bas]
    E --> F{Message<br/>clair ?}
    F -->|Oui| G[Diagnostic]
    F -->|Non| H[kubectl logs<br/>+ logs --previous]
    H --> G
```



---
layout: default
---

# Les 5 STATUS qui posent problème

| STATUS | Cause probable | Où chercher |
|---|---|---|
| **Pending** | Pas de nœud dispo | `describe` → FailedScheduling |
| **ImagePullBackOff** | Image introuvable | `describe` → ErrImagePull |
| **CrashLoopBackOff** | App plante | `logs --previous` |
| **CreateContainerConfigError** | Secret/CM absent | `describe` → events |
| **OOMKilled** | Mémoire dépassée | `describe` → Last State |



---
layout: default
---

# La commande magique : describe

```bash
kubectl describe pod mon-pod
```

<v-clicks>

Ce qu'elle affiche :
- Labels, annotations, owner (Deployment parent)
- Node où le pod tourne
- Containers : image, ports, env, volumeMounts
- Conditions : Ready, ContainersReady, PodScheduled
- **Events** : historique chronologique (section clé)

</v-clicks>



---
layout: default
---

# Les logs

```bash
# Logs d'un pod
kubectl logs mon-pod

# Logs du CONTENEUR précédent (après restart)
kubectl logs mon-pod --previous

# Logs en suivi temps réel
kubectl logs mon-pod -f

# Logs des 100 dernières lignes
kubectl logs mon-pod --tail=100
```

<v-click>

```bash
# Logs de TOUS les pods d'un Deployment
kubectl logs -l app=monapp --tail=20

# Logs d'un conteneur spécifique dans un pod multi-conteneurs
kubectl logs mon-pod -c nom-conteneur
```

</v-click>



---
layout: default
---

# Exec et debug

```bash
# Shell interactif dans un pod
kubectl exec -it mon-pod -- sh

# Commande one-shot
kubectl exec mon-pod -- env
kubectl exec mon-pod -- cat /etc/nginx/nginx.conf
```

<v-click>

```bash
# kubectl debug : créer un conteneur éphémère
kubectl debug mon-pod -it --image=busybox --target=nom-conteneur

# Créer un pod qui partage l'espace réseau d'un nœud
kubectl debug node/mon-node -it --image=busybox
```

</v-click>



---
layout: default
---

# stern — les logs en multi-pods

```bash
# Logs de tous les pods d'un label
stern -l app=monapp

# Logs d'un Deployment entier
stern deployment/monapp

# Avec filtre sur le contenu
stern -l app=monapp --include "error|warn"

# Coloration par conteneur
stern pod/nom-pod
```

<v-click>

Avantage principal : **vue agrégée, colorée, avec le nom du pod**.

</v-click>



---
layout: default
---

# k9s — la TUI complète

<v-clicks>

- Interface texte pour naviguer dans le cluster
- Lancement : `k9s`
- Navigation au clavier (vim-like)
- Commandes principales :
  - `:pods` / `:deploy` / `:svc` / `:ns` : changer de vue
  - `l` : voir les logs d'un pod
  - `s` : shell dans un pod
  - `d` : describe
  - `y` : voir le YAML
  - `Ctrl+d` : delete

</v-clicks>



---
layout: section
---

# 2. TP — 7 pannes à diagnostiquer

~35 min, < 5 min par panne



---
layout: default
---

# Panne 1 — ImagePullBackOff

`panne1.yaml` :

```yaml
apiVersion: v1
kind: Pod
metadata: { name: panne1 }
spec:
  containers:
    - name: web
      image: traefik/whoiamiii:v99
```

<v-click>

Diagnostic :

```bash
kubectl describe pod panne1 | tail -15
# Events:
#   Warning  Failed  Failed to pull image "traefik/whoiamiii:v99":
#   rpc error: code = NotFound desc = manifest unknown
```

</v-click>

<v-click>

Correction : typo dans le nom + tag inexistant → `traefik/whoami:v1.10`.

</v-click>



---
layout: default
---

# Panne 2 — CrashLoopBackOff

`panne2.yaml` :

```yaml
apiVersion: v1
kind: Pod
metadata: { name: panne2 }
spec:
  containers:
    - name: fail
      image: busybox:1.36
      command: ["sh", "-c", "exit 1"]
```

<v-click>

```bash
kubectl get pod panne2
# STATUS = CrashLoopBackOff, RESTARTS = 3 → 4 → ...

kubectl logs panne2
# (vide, car exit immédiat sans output)

kubectl logs panne2 --previous
# (vide aussi dans ce cas)

kubectl describe pod panne2 | tail -20
# Last State: Terminated
#   Reason: Error
#   Exit Code: 1
```

</v-click>



---
layout: default
---

# Panne 3 — Pending par ressources

`panne3.yaml` :

```yaml
apiVersion: v1
kind: Pod
metadata: { name: panne3 }
spec:
  containers:
    - name: big
      image: nginx:alpine
      resources:
        requests:
          memory: "32Gi"
```

<v-click>

```bash
kubectl get pod panne3
# STATUS = Pending, RESTARTS = 0, AGE monte

kubectl describe pod panne3 | tail -15
# Events:
#   Warning  FailedScheduling  0/3 nodes are available:
#   3 Insufficient memory.
```

</v-click>



---
layout: default
---

# Panne 4 — CreateContainerConfigError

`panne4.yaml` :

```yaml
apiVersion: v1
kind: Pod
metadata: { name: panne4 }
spec:
  containers:
    - name: app
      image: nginx:alpine
      envFrom:
        - secretRef:
            name: secret-qui-nexiste-pas
```

<v-click>

```bash
kubectl get pod panne4
# STATUS = CreateContainerConfigError

kubectl describe pod panne4 | tail -10
# Events:
#   Warning  Failed  Error: secret "secret-qui-nexiste-pas" not found
```

</v-click>



---
layout: default
---

# Panne 5 — OOMKilled

`panne5.yaml` :

```yaml
apiVersion: v1
kind: Pod
metadata: { name: panne5 }
spec:
  containers:
    - name: stress
      image: polinux/stress
      args: ["--vm", "1", "--vm-bytes", "256M", "--timeout", "60s"]
      resources:
        limits: { memory: "64Mi" }
```

<v-click>

```bash
kubectl get pod panne5
# STATUS = OOMKilled (ou CrashLoopBackOff après plusieurs cycles)

kubectl describe pod panne5 | tail -15
# Last State:
#   Terminated
#   Reason: OOMKilled
#   Exit Code: 137
```

</v-click>



---
layout: default
---

# Panne 6 — Service sans endpoints

`panne6.yaml` :

```yaml
apiVersion: apps/v1
kind: Deployment
metadata: { name: mauvais-selector }
spec:
  replicas: 2
  selector: { matchLabels: { app: frontend } }
  template:
    metadata: { labels: { app: frontend } }
    spec:
      containers:
        - { name: web, image: nginx:alpine, ports: [{ containerPort: 80 }] }
---
apiVersion: v1
kind: Service
metadata: { name: mauvais-svc }
spec:
  selector: { app: front }    # manque "end"
  ports: [{ port: 80 }]
```

<v-click>

```bash
kubectl get endpoints mauvais-svc
# ENDPOINTS = <none>   → problème !
```

</v-click>



---
layout: default
---

# Panne 7 — Probe mal configurée

`panne7.yaml` (extrait) :

```yaml
          readinessProbe:
            httpGet:
              path: /
              port: 8080        # nginx écoute sur 80, pas 8080
```

<v-click>

```bash
kubectl get pods
# STATUS = Running, READY = 0/1   ← suspect !

kubectl describe pod <pod> | tail -15
# Warning  Unhealthy  Readiness probe failed: Get "http://10.x.x.x:8080/":
#   dial tcp ... connect: connection refused
```

</v-click>



---
layout: default
---

# Erreurs fréquentes en debug

<v-clicks>

- Taper `kubectl logs` avant `kubectl describe`
- Oublier `--previous` sur un pod qui a redémarré
- Ne pas regarder la section Events en entier
- Confondre STATUS Pending et ContainerCreating
- Partir sur une piste sans vérifier `get pods -o wide`
- Supprimer un pod "zombie" sans chercher la cause

</v-clicks>



---
layout: default
---

# Bonnes pratiques en debug

<v-clicks>

- Alias `k=kubectl` dans votre shell
- Habitude : `describe` en premier réflexe
- `watch kubectl get pods` dans un terminal annexe
- `kubectl get events --sort-by='.lastTimestamp'`
- Garder un script avec les commandes courantes
- Documenter les incidents : runbook interne

</v-clicks>



---
layout: center
---

# Synthèse du module

**describe → logs → events**

<br>

5 STATUS à reconnaître :
Pending · ImagePullBackOff · CrashLoopBackOff · CreateContainerConfigError · OOMKilled

<br>

Boîte à outils : `kubectl` + `stern` + `k9s`.



---
layout: default
---

# Pour aller plus loin

- Documentation officielle — Debug Running Pods
  `kubernetes.io/docs/tasks/debug/debug-application/debug-running-pod/`
- Cheat sheet kubectl
  `kubernetes.io/docs/reference/kubectl/quick-reference/`
- Stern GitHub
  `github.com/stern/stern`
- k9s
  `k9scli.io`
- Killercoda — scénarios de debug en ligne
  `killercoda.com`
- Certifications CKA / CKAD : debug est un domaine majeur



---
layout: end
---

# Fin du Module 4.3

Pause de 15 min, puis Module 4.4 — Exercice final


