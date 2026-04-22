---
layout: section
---
# Module 3.2
## Ressources, QoS et autoscaling

Formation CDA — Kubernetes avec k3s



---
layout: default
---

# Objectifs pédagogiques

À la fin de ce module, vous saurez :

<v-clicks>

- Distinguer `requests` et `limits`
- Calculer les unités CPU (millicores) et mémoire (Mi, Gi)
- Identifier la classe de QoS d'un pod
- Configurer un HPA sur la base du CPU
- Déclencher un scale-up/scale-down et l'observer

</v-clicks>



---
layout: default
---

# Prérequis

Vous maîtrisez déjà :

<v-clicks>

- Les **Deployments** et la gestion des répliques (Module 1.4)
- Les **Services** (Module 2.1)
- Les **probes** (Module 3.1, juste avant)
- La commande `kubectl scale`

</v-clicks>

<br>

<v-click>

Vérifiez `metrics-server` (fourni par k3s) :

```bash
# Doit lister des pods metrics-server-xxx en Running
kubectl get pods -n kube-system | grep metrics-server

# Doit afficher la consommation des nœuds
kubectl top nodes
```

</v-click>



---
layout: section
---

# 1. Ressources et QoS

Comment réserver et limiter CPU et RAM



---
layout: default
---

# Le problème du « noisy neighbor »

<v-clicks>

- Sans limite, un pod peut consommer **toute** la RAM du nœud
- Les autres pods du même nœud sont **évincés** ou **OOM-killed**
- Le scheduler ne sait pas **combien** un pod va consommer
- Résultat sans `requests` : sur-réservation ou sous-utilisation
- Résultat sans `limits` : instabilité en production

</v-clicks>



---
layout: default
---

# Requests vs Limits

<v-clicks>

- **requests** : ce que le pod **réserve**
  - Utilisé par le **scheduler** pour placer le pod
  - Garantie minimale au runtime
- **limits** : ce que le pod ne peut **pas dépasser**
  - Appliqué par le **kubelet** et le kernel (cgroups)
  - CPU au-delà → throttling
  - RAM au-delà → OOMKilled

</v-clicks>



---
layout: default
---

# Décision du scheduler

```mermaid {scale: 0.45}
flowchart TD
    A[Nouveau pod à planifier] --> B{CPU libre ≥ requests.cpu ?}
    B -->|Non| C[Pod reste Pending]
    B -->|Oui| D{RAM libre ≥ requests.memory ?}
    D -->|Non| C
    D -->|Oui| E[Pod planifié sur ce nœud]
    E --> F[Au runtime : limits appliquées]
```



---
layout: default
---

# Syntaxe YAML

```yaml {all|5-10}
apiVersion: v1
kind: Pod
metadata: { name: demo }
spec:
  containers:
    - name: app
      image: nginx:alpine
      resources:
        requests:
          cpu: "100m"
          memory: "64Mi"
        limits:
          cpu: "500m"
          memory: "256Mi"
```



---
layout: two-cols
---

# Unités CPU

**Millicores (m)** :

```yaml
cpu: "100m"   # 0,1 cœur
cpu: "500m"   # 0,5 cœur
cpu: "1"      # 1 cœur complet
cpu: "2"      # 2 cœurs
```

- 1 cœur = 1000m
- Partage équitable sous la charge
- Throttling si dépassement

::right::

# Unités mémoire

**Mebibytes / Gibibytes** :

```yaml
memory: "64Mi"    # 64 × 2²⁰ octets
memory: "512Mi"   # 512 × 2²⁰ octets
memory: "1Gi"     # 1 × 2³⁰ octets
memory: "2Gi"     # 2 Gi
```

- `Mi` / `Gi` : base 2 (recommandé)
- `M` / `G` : base 10 (déconseillé)
- Dépassement → OOMKilled



---
layout: default
---

# Dépassement : les deux régimes

| Si ... | CPU | Mémoire |
|---|---|---|
| **Dépasse les limits** | Throttling (ralentit) | OOMKilled (tué) |
| **Effet sur le pod** | Pas de redémarrage | Redémarrage du conteneur |
| **Visible dans** | `kubectl top pods` (latence) | `kubectl describe` (Last State) |
| **Signal** | Aucun, process continue | SIGKILL immédiat |

<br>

<v-click>

En mémoire, il n'y a **pas** de "ralentir" possible. Le kernel tue.

</v-click>



---
layout: default
---

# Les 3 classes de QoS

<v-clicks>

- **Guaranteed** : requests **==** limits sur toutes ressources
  - Protégé en dernier en cas de pression mémoire
- **Burstable** : requests **<** limits (au moins une ressource)
  - Peut emprunter des ressources si disponibles
- **BestEffort** : aucun requests/limits
  - Premier à être évincé sous pression

</v-clicks>



---
layout: default
---

# Comment K8s décide de la QoS

```mermaid {scale: 0.45}
flowchart TD
    A[Pod créé] --> B{requests ou limits<br/>définis ?}
    B -->|Aucun| C[BestEffort]
    B -->|Oui| D{requests == limits<br/>sur CPU ET mémoire ?}
    D -->|Oui| E[Guaranteed]
    D -->|Non| F[Burstable]
```

<br>

```bash
kubectl describe pod <pod> | grep "QoS Class"
```



---
layout: section
---

# 2. TP — Ressources sur whoami

~15 min



---
layout: default
---

# TP 1 — Ajouter des ressources

Éditer `deploy-whoami.yaml`, ajouter dans le conteneur :

```yaml {6-12}
      containers:
        - name: whoami
          image: traefik/whoami:v1.10
          ports:
            - containerPort: 80
          resources:
            requests:
              cpu: "50m"
              memory: "32Mi"
            limits:
              cpu: "200m"
              memory: "128Mi"
```

```bash
kubectl apply -f deploy-whoami.yaml
kubectl get pods -l app=whoami
```



---
layout: default
---

# TP 2 — Vérifier QoS et conso

```bash
# Classe QoS du pod
kubectl describe pod -l app=whoami | grep "QoS Class"

# Consommation réelle (après quelques secondes)
kubectl top pods -l app=whoami
kubectl top nodes
```

<v-click>

Sortie attendue :

```
QoS Class:  Burstable

NAME                      CPU(cores)   MEMORY(bytes)
whoami-5d7c8f9-abcde      1m           4Mi
whoami-5d7c8f9-fghij      1m           4Mi
whoami-5d7c8f9-klmno      1m           5Mi
```

</v-click>



---
layout: section
---

# 3. Autoscaling horizontal (HPA)

~40 min dont TP de 20 min



---
layout: default
---

# Qu'est-ce qu'un HPA ?

<v-clicks>

- Contrôleur qui ajuste `replicas` d'un Deployment/StatefulSet
- Se base sur une **métrique cible** (CPU en général)
- Paramètres clés : `minReplicas`, `maxReplicas`, `target`
- Boucle de contrôle toutes les **15 s**
- Besoin de **requests** définies (obligatoire pour CPU)

</v-clicks>



---
layout: default
---

# Comment fonctionne l'HPA

```mermaid {scale: 0.75}
sequenceDiagram
    participant K as kubelet
    participant M as metrics-server
    participant H as HPA controller
    participant D as Deployment
    loop toutes les 15 s
        K->>M: CPU/RAM des pods
        H->>M: lire métriques cibles
        H->>H: calcul utilisation %
        alt utilisation > cible
            H->>D: augmenter replicas
        else utilisation < cible
            H->>D: diminuer replicas
        end
    end
```



---
layout: default
---

# TP 3 — Déployer php-apache

Fichier `deploy-php-apache.yaml` :

```yaml
apiVersion: apps/v1
kind: Deployment
metadata: { name: php-apache }
spec:
  replicas: 1
  selector: { matchLabels: { app: php-apache } }
  template:
    metadata: { labels: { app: php-apache } }
    spec:
      containers:
        - name: php-apache
          image: registry.k8s.io/hpa-example
          ports: [{ containerPort: 80 }]
          resources:
            requests: { cpu: "100m" }
            limits:   { cpu: "500m" }
---
apiVersion: v1
kind: Service
metadata: { name: php-apache }
spec:
  selector: { app: php-apache }
  ports: [{ port: 80 }]
```



---
layout: default
---

# TP 4 — Créer l'HPA

Fichier `hpa-php-apache.yaml` :

```yaml
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata: { name: php-apache }
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: php-apache
  minReplicas: 1
  maxReplicas: 10
  metrics:
    - type: Resource
      resource:
        name: cpu
        target:
          type: Utilization
          averageUtilization: 50
```

```bash
kubectl apply -f hpa-php-apache.yaml
kubectl get hpa
```



---
layout: default
---

# TP 5 — Générer de la charge

Dans un terminal à part :

```bash
kubectl run load --rm -it --image=busybox:1.36 --restart=Never -- \
  sh -c "while true; do wget -q -O- http://php-apache; done"
```

Dans un autre terminal, observer :

```bash
kubectl get hpa -w
kubectl get pods -l app=php-apache -w
kubectl top pod -l app=php-apache
```



---
layout: default
---

# TP 6 — Observer le scale-down

Dans le terminal du pod `load`, faire **Ctrl+C**.

```bash
kubectl get hpa -w
```

<v-click>

- À T+0 : charge arrêtée, utilisation CPU chute
- À T+30 s : HPA détecte, mais attend la stabilization window
- À T+5 min : REPLICAS redescend vers 1

</v-click>

<br>

<v-click>

```
NAME         TARGETS   REPLICAS
php-apache   2%/50%    10     ← encore 10 pods, charge tombée
php-apache   2%/50%    10     ← HPA attend
php-apache   2%/50%    8      ← descente progressive
php-apache   2%/50%    3
php-apache   2%/50%    1      ← retour au min après ~5 min
```

</v-click>



---
layout: default
---

# Erreurs fréquentes

<v-clicks>

- Oublier `requests.cpu` → HPA reste `<unknown>/50%`
- `maxReplicas` trop bas → pods saturés, scale bloqué
- Cible trop haute (90 %) → aucune marge sur les pics
- Scaler une appli **stateful** sans précaution
- Oublier `kubectl top nodes` pour vérifier la capacité cluster
- Scaling CPU sur une app **I/O-bound**

</v-clicks>



---
layout: default
---

# Bonnes pratiques

<v-clicks>

- Toujours déclarer `requests` en production
- `limits` ≥ 2-3 × `requests` pour absorber les pics
- Mesurer avant de chiffrer : `kubectl top` sous charge
- HPA cible 50-70 % pour garder de la marge
- Associer HPA + probes : les deux sont complémentaires
- Documenter les valeurs dans le README du projet

</v-clicks>



---
layout: center
---

# Synthèse du module

**requests** = ce que je réserve
**limits** = ce que je ne peux pas dépasser

<br>

QoS découle automatiquement de requests/limits.

<br>

HPA = thermostat à pods, besoin de requests et metrics-server.



---
layout: default
---

# Pour aller plus loin

- Documentation officielle — Managing Resources for Containers
  `kubernetes.io/docs/concepts/configuration/manage-resources-containers/`
- Documentation HPA
  `kubernetes.io/docs/tasks/run-application/horizontal-pod-autoscale/`
- Quality of Service for Pods
  `kubernetes.io/docs/concepts/workloads/pods/pod-qos/`
- Vertical Pod Autoscaler (recommandations de sizing)
  `github.com/kubernetes/autoscaler/tree/master/vertical-pod-autoscaler`
- Certification CKAD — domaine Application Deployment



---
layout: end
---

# Fin du Module 3.2

Pause de 15 min, puis Module 3.3 — Jobs, CronJobs, DaemonSets


