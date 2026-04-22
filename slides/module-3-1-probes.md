---
layout: section
---
# Module 3.1
## Probes et cycle de vie d'un pod

Formation CDA — Kubernetes avec k3s



---
layout: default
---

# Objectifs pédagogiques

À la fin de ce module, vous saurez :

<v-clicks>

- Distinguer un pod qui **tourne** d'un pod qui **fonctionne**
- Déclarer les 3 types de probes en YAML
- Choisir le bon type de check selon l'application
- Lire les événements produits par une probe qui échoue
- Diagnostiquer une probe mal configurée

</v-clicks>



---
layout: default
---

# Prérequis

Vous maîtrisez déjà :

<v-clicks>

- Les **Pods** et les **Deployments** (Module 1.4)
- Les **Services** ClusterIP et le routage interne (Module 2.1)
- La lecture d'un manifest YAML
- Les commandes `kubectl get`, `describe`, `logs`, `apply`

</v-clicks>

<br>

<v-click>

Vérifiez votre cluster :

```bash
# Doit retourner 3 nœuds en Ready
kubectl get nodes

# Doit afficher le namespace de travail
kubectl config view --minify -o jsonpath='{..namespace}'
# → training
```

</v-click>



---
layout: section
---

# 1. Pourquoi des probes ?

Le problème du « ça tourne, donc ça marche »



---
layout: default
---

# Le piège : Running ≠ fonctionnel

<v-clicks>

- Un processus **démarré** n'est pas un service **opérationnel**
- Exemples de pods « zombies » :
  - App Java qui charge 45 s avant d'être prête
  - Pool de connexions BDD saturé
  - Deadlock interne, processus bloqué
  - Thread principal OK, workers morts

</v-clicks>

<v-click>

<br>

Sans probe, Kubernetes envoie du trafic vers ces pods cassés.

</v-click>



---
layout: default
---

# Les 3 types de probes

<v-clicks>

- **livenessProbe** — « Es-tu encore **en vie** ? »
  - Si NON → Kubernetes tue et redémarre le conteneur
- **readinessProbe** — « Es-tu **prêt** à recevoir du trafic ? »
  - Si NON → le pod est retiré des Endpoints du Service
- **startupProbe** — « As-tu **fini de démarrer** ? »
  - Tant que NON → les autres probes sont suspendues

</v-clicks>



---
layout: default
---

# Cycle de vie d'un pod avec probes

```mermaid {scale: 0.8}
stateDiagram-v2
    [*] --> Pending: création
    Pending --> Starting: image pullée
    Starting --> Starting: startupProbe KO
    Starting --> Running: startupProbe OK
    Running --> NotReady: readinessProbe KO
    NotReady --> Running: readinessProbe OK
    Running --> Restarting: livenessProbe KO
    Restarting --> Starting: nouveau conteneur
```



---
layout: two-cols
---

# Types de checks

**httpGet** — requête HTTP
```yaml
httpGet:
  path: /health
  port: 8080
```

**tcpSocket** — ouverture TCP
```yaml
tcpSocket:
  port: 5432
```

**exec** — commande dans le conteneur
```yaml
exec:
  command:
    - cat
    - /tmp/ready
```

::right::

# Quand utiliser quoi ?

<v-clicks>

- **httpGet** : 90 % des cas
  - apps web, API REST
  - code de retour 2xx ou 3xx = OK
- **tcpSocket** : bases de données, MQ
  - juste "le port est ouvert"
- **exec** : logique métier custom
  - le plus coûteux (fork d'un process)

</v-clicks>



---
layout: default
---

# Paramètres temporels essentiels

| Paramètre | Rôle | Défaut |
|---|---|---|
| `initialDelaySeconds` | Attente avant 1ère sonde | 0 |
| `periodSeconds` | Fréquence des sondes | 10 |
| `timeoutSeconds` | Délai max d'une sonde | 1 |
| `successThreshold` | Succès consécutifs pour OK | 1 |
| `failureThreshold` | Échecs consécutifs pour KO | 3 |

<br>

<v-click>

Règle empirique : `initialDelaySeconds` ≥ temps de démarrage de l'app.

</v-click>



---
layout: section
---

# 2. TP — Mettre en pratique

30 min de manipulation



---
layout: default
---

# TP — Étape 1 : déployer httpbin avec probes

Fichier `deploy-httpbin.yaml` :

```yaml {all|6-7|11-15|16-20}
apiVersion: apps/v1
kind: Deployment
metadata: { name: httpbin }
spec:
  replicas: 3
  selector: { matchLabels: { app: httpbin } }
  template:
    metadata: { labels: { app: httpbin } }
    spec:
      containers:
        - name: httpbin
          image: kennethreitz/httpbin
          ports: [{ containerPort: 80 }]
          readinessProbe:
            httpGet: { path: /status/200, port: 80 }
            initialDelaySeconds: 2
            periodSeconds: 5
          livenessProbe:
            httpGet: { path: /status/200, port: 80 }
            initialDelaySeconds: 10
            periodSeconds: 10
            failureThreshold: 3
```



---
layout: default
---

# TP — Étape 1 : compléter avec un Service

Ajouter en bas du fichier, séparé par `---` :

```yaml
apiVersion: v1
kind: Service
metadata: { name: httpbin }
spec:
  selector: { app: httpbin }
  ports: [{ port: 80 }]
```

Puis :

```bash
kubectl apply -f deploy-httpbin.yaml
kubectl get pods -o wide
kubectl get endpoints httpbin
```



---
layout: default
---

# TP — Étape 2 : casser la readiness

Modifier la `readinessProbe` :

```yaml {5}
          readinessProbe:
            httpGet:
              path: /status/503
              port: 80
            initialDelaySeconds: 2
            periodSeconds: 5
```

```bash
kubectl apply -f deploy-httpbin.yaml
kubectl get pods
```

<v-click>

Observation attendue :

```
NAME                      READY   STATUS    RESTARTS
httpbin-7c4b9d5f6-abcde   0/1     Running   0
httpbin-7c4b9d5f6-fghij   0/1     Running   0
httpbin-7c4b9d5f6-klmno   0/1     Running   0
```

</v-click>



---
layout: default
---

# TP — Étape 3 : casser la liveness

Remettre readiness sur `/status/200`, casser la liveness :

```yaml {3}
          livenessProbe:
            httpGet:
              path: /status/500
              port: 80
            initialDelaySeconds: 10
            periodSeconds: 10
            failureThreshold: 3
```

```bash
kubectl apply -f deploy-httpbin.yaml
kubectl get pods -w
```

<v-click>

Observation après ~40 s :

```
NAME                      READY   STATUS             RESTARTS
httpbin-9d8e7f6-xyz       0/1     CrashLoopBackOff   3
```

</v-click>



---
layout: default
---

# Synthèse : liveness vs readiness

```mermaid
flowchart LR
    A[Sonde échoue] --> B{Quelle probe ?}
    B -->|readiness| C[Retiré du Service]
    C --> D[Running, aucun RESTART]
    B -->|liveness| E[Conteneur tué]
    E --> F[RESTART incrémenté]
    F --> G[Risque CrashLoopBackOff]
```



---
layout: default
---

# Hooks de cycle de vie

```yaml
lifecycle:
  postStart:
    exec:
      command: ["sh", "-c", "echo démarré >> /tmp/boot.log"]
  preStop:
    exec:
      command: ["sh", "-c", "nginx -s quit; sleep 5"]
```

<v-clicks>

- **postStart** : exécuté juste après le démarrage du conteneur
- **preStop** : exécuté avant l'arrêt, bloque jusqu'à fin ou timeout
- Couplé à `terminationGracePeriodSeconds` (30 s par défaut)
- Usage clé : **arrêt propre** (drainer connexions, flush buffers)

</v-clicks>



---
layout: default
---

# Erreurs fréquentes à éviter

<v-clicks>

- Probes **identiques** pour liveness et readiness
- `initialDelaySeconds` **trop court** pour apps Java / .NET
- Endpoint de probe qui **appelle la base** de données
- `timeoutSeconds: 1` sur une app sujette aux pics de latence
- Pas de **startupProbe** sur app à démarrage lent
- Probe qui **renvoie du contenu lourd** (non nécessaire)

</v-clicks>



---
layout: default
---

# Bonnes pratiques

<v-clicks>

- Toujours séparer `/health` (simple) de `/ready` (profond)
- `readinessProbe` d'abord, `livenessProbe` seulement si justifiée
- `startupProbe` pour toute app > 10 s de démarrage
- Tester ses probes en local avant déploiement
- Logger les échecs de probe côté application
- Versionner les valeurs de timing dans Git

</v-clicks>



---
layout: center
---

# Synthèse du module

Les 3 probes couvrent 3 questions distinctes :
**vivant** / **prêt** / **démarré**

<br>

`Running` ne signifie **pas** `Ready`.

<br>

La probe est un contrat : application → Kubernetes.



---
layout: default
---

# Pour aller plus loin

- Documentation officielle — Configure Liveness, Readiness and Startup Probes
  `kubernetes.io/docs/tasks/configure-pod-container/configure-liveness-readiness-startup-probes/`
- Documentation k3s
  `docs.k3s.io`
- Image de test utilisée — httpbin
  `hub.docker.com/r/kennethreitz/httpbin`
- Best practices Google Cloud — Health checks
  `cloud.google.com/architecture/best-practices-for-operating-containers`
- Certification CKAD — domaines Observability & Application Lifecycle



---
layout: end
---

# Fin du Module 3.1

Pause de 10 min, puis Module 3.2 — Ressources, QoS et HPA


