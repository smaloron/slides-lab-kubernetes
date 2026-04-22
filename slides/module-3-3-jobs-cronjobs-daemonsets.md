---
layout: section
---
# Module 3.3
## Jobs, CronJobs et DaemonSets

Formation CDA — Kubernetes avec k3s



---
layout: default
---

# Objectifs pédagogiques

À la fin de ce module, vous saurez :

<v-clicks>

- Distinguer Job, CronJob et DaemonSet d'un Deployment
- Écrire un Job qui exécute une tâche ponctuelle
- Planifier un CronJob avec une expression cron
- Déployer un agent sur chaque nœud via DaemonSet
- Diagnostiquer un Job en échec

</v-clicks>



---
layout: default
---

# Prérequis

Vous maîtrisez déjà :

<v-clicks>

- Les **Pods** et les **Deployments**
- Les **labels** et **selectors**
- La commande `kubectl logs`
- La notion d'image Docker publique

</v-clicks>

<br>

<v-click>

Vérification rapide :

```bash
kubectl get nodes       # 3 nœuds Ready
kubectl get pods -A     # pas de pod en erreur
```

</v-click>



---
layout: default
---

# Quatre types de workloads

| Workload | Cas d'usage | Nombre de pods |
|---|---|---|
| **Deployment** | Service web, API | N répliques stateless |
| **StatefulSet** | BDD, Kafka | N répliques avec identité |
| **Job** | Migration, calcul batch | 1 ou N, tâche qui finit |
| **CronJob** | Tâche planifiée | Job créé à intervalles |
| **DaemonSet** | Agent par nœud | Un par nœud |



---
layout: section
---

# 1. Les Jobs

Tâches qui ont un début et une fin



---
layout: default
---

# Qu'est-ce qu'un Job ?

<v-clicks>

- Contrôleur qui lance **un ou plusieurs Pods**
- Pods qui **s'exécutent jusqu'à completion** (exit code 0)
- Retry automatique en cas d'échec (`backoffLimit`)
- Support du **parallélisme** (`parallelism`, `completions`)
- Le Job reste en base même après complétion (historique)

</v-clicks>



---
layout: default
---

# Paramètres clés d'un Job

| Champ | Rôle | Valeur typique |
|---|---|---|
| `completions` | Nombre de succès attendus | 1 |
| `parallelism` | Pods en parallèle max | 1 |
| `backoffLimit` | Nombre de retries | 6 |
| `restartPolicy` | Politique du conteneur | `OnFailure` ou `Never` |
| `activeDeadlineSeconds` | Durée max totale du Job | 600 |
| `ttlSecondsAfterFinished` | Auto-suppression après fin | 3600 |



---
layout: default
---

# TP — Job qui calcule π

Fichier `job-pi.yaml` :

```yaml {all|6-7|10-13}
apiVersion: batch/v1
kind: Job
metadata: { name: pi }
spec:
  completions: 1
  backoffLimit: 3
  ttlSecondsAfterFinished: 600
  template:
    spec:
      restartPolicy: Never
      containers:
        - name: pi
          image: perl:5.38
          command: ["perl", "-Mbignum=bpi", "-wle", "print bpi(500)"]
```

```bash
kubectl apply -f job-pi.yaml
kubectl get jobs,pods
kubectl logs job/pi
```



---
layout: default
---

# TP — Observer un Job en échec

`job-bad.yaml` :

```yaml
apiVersion: batch/v1
kind: Job
metadata: { name: boom }
spec:
  backoffLimit: 2
  template:
    spec:
      restartPolicy: Never
      containers:
        - name: fail
          image: busybox:1.36
          command: ["sh", "-c", "echo bye; exit 1"]
```

```bash
kubectl apply -f job-bad.yaml
kubectl get pods -l job-name=boom -w
```



---
layout: section
---

# 2. Les CronJobs

Planifier des Jobs dans le temps



---
layout: default
---

# Hiérarchie CronJob → Job → Pod

```mermaid
flowchart TD
    A[CronJob] -->|crée toutes les N min| B[Job #1]
    A -->|crée| C[Job #2]
    A -->|crée| D[Job #N]
    B --> E[Pod]
    C --> F[Pod]
    D --> G[Pod]
```

<br>

<v-click>

Chaque exécution du calendrier crée un nouveau Job, qui crée son Pod.

</v-click>



---
layout: default
---

# Syntaxe cron

```
┌───────────── minute (0 - 59)
│ ┌───────────── heure (0 - 23)
│ │ ┌───────────── jour du mois (1 - 31)
│ │ │ ┌───────────── mois (1 - 12)
│ │ │ │ ┌───────────── jour semaine (0 - 6, dim=0)
│ │ │ │ │
* * * * *
```

<br>

| Expression | Signification |
|---|---|
| `*/5 * * * *` | Toutes les 5 minutes |
| `0 3 * * *` | Tous les jours à 3h00 |
| `0 0 * * 0` | Tous les dimanches à minuit |
| `30 8 1 * *` | Le 1er du mois à 8h30 |



---
layout: default
---

# Paramètres CronJob

| Champ | Rôle |
|---|---|
| `schedule` | Expression cron |
| `timeZone` | Fuseau (K8s 1.27+) |
| `concurrencyPolicy` | `Allow`, `Forbid`, `Replace` |
| `startingDeadlineSeconds` | Fenêtre max de démarrage |
| `successfulJobsHistoryLimit` | Jobs réussis gardés |
| `failedJobsHistoryLimit` | Jobs échoués gardés |



---
layout: default
---

# TP — CronJob toutes les minutes

`cronjob-heartbeat.yaml` :

```yaml {all|5-6|9-11}
apiVersion: batch/v1
kind: CronJob
metadata: { name: heartbeat }
spec:
  schedule: "*/1 * * * *"
  successfulJobsHistoryLimit: 3
  failedJobsHistoryLimit: 1
  jobTemplate:
    spec:
      template:
        spec:
          restartPolicy: OnFailure
          containers:
            - name: beat
              image: busybox:1.36
              command: ["sh", "-c", "echo tick from $(hostname) at $(date)"]
```

```bash
kubectl apply -f cronjob-heartbeat.yaml
kubectl get cronjobs
```



---
layout: default
---

# TP — Observer les exécutions

Attendre 2-3 minutes puis :

```bash
kubectl get jobs
kubectl get pods
kubectl logs -l job-name=heartbeat-xxxx
```

<v-click>

Sortie attendue :

```
NAME                   COMPLETIONS   DURATION
heartbeat-29324940     1/1           2s
heartbeat-29324941     1/1           2s
heartbeat-29324942     1/1           2s
```

</v-click>

<br>

<v-click>

Nettoyage :

```bash
kubectl delete cronjob heartbeat
```

</v-click>



---
layout: section
---

# 3. Les DaemonSets

Un pod par nœud, automatiquement



---
layout: default
---

# Qu'est-ce qu'un DaemonSet ?

<v-clicks>

- Exactement **un pod par nœud éligible**
- Nouveau nœud rejoint le cluster → pod automatiquement déployé
- Nœud supprimé → pod nettoyé
- Pas de `replicas` (dicté par le nombre de nœuds)
- Ciblage possible par `nodeSelector` ou `tolerations`

</v-clicks>



---
layout: default
---

# TP — DaemonSet de log local

`ds-nodelogger.yaml` :

```yaml {all|13-17}
apiVersion: apps/v1
kind: DaemonSet
metadata: { name: node-logger }
spec:
  selector: { matchLabels: { app: node-logger } }
  template:
    metadata: { labels: { app: node-logger } }
    spec:
      containers:
        - name: logger
          image: busybox:1.36
          command:
            - sh
            - -c
            - while true; do echo "[$(date)] hello from $HOSTNAME"; sleep 30; done
          resources:
            requests: { cpu: "10m", memory: "16Mi" }
            limits:   { cpu: "50m", memory: "32Mi" }
```

```bash
kubectl apply -f ds-nodelogger.yaml
kubectl get ds
```



---
layout: default
---

# Vérifier la répartition

```bash
# Un pod par nœud
kubectl get pods -l app=node-logger -o wide

# Logs agrégés des 3 pods
kubectl logs -l app=node-logger --tail=3 --prefix=true
```

<v-click>

```
[pod/node-logger-abc12/logger] [Tue Apr 21 14:10:01 UTC 2026] hello from k3s-server
[pod/node-logger-def34/logger] [Tue Apr 21 14:10:03 UTC 2026] hello from k3s-agent1
[pod/node-logger-ghi56/logger] [Tue Apr 21 14:10:02 UTC 2026] hello from k3s-agent2
```

</v-click>

<br>

<v-click>

```bash
# Simuler une "disparition" de nœud
multipass stop k3s-agent2
kubectl get pods -l app=node-logger -o wide
```

</v-click>



---
layout: default
---

# Erreurs fréquentes

<v-clicks>

- Mettre `restartPolicy: Always` dans un Job → rejeté
- Oublier `ttlSecondsAfterFinished` → Jobs qui s'accumulent
- CronJob en UTC alors qu'on pense en heure locale
- Schedule `* * * * *` oublié → Jobs créés chaque minute
- DaemonSet avec `replicas:` → rejeté
- DaemonSet trop gourmand → sature les petits nœuds

</v-clicks>



---
layout: center
---

# Synthèse du module

**Job** = tâche qui finit
**CronJob** = planificateur de Jobs
**DaemonSet** = un pod par nœud

<br>

Jobs et CronJobs : `restartPolicy` jamais `Always`.

<br>

DaemonSets : pas de `replicas`, pas de `scale`.



---
layout: default
---

# Pour aller plus loin

- Documentation officielle — Jobs
  `kubernetes.io/docs/concepts/workloads/controllers/job/`
- CronJob
  `kubernetes.io/docs/concepts/workloads/controllers/cron-jobs/`
- DaemonSet
  `kubernetes.io/docs/concepts/workloads/controllers/daemonset/`
- Outil crontab.guru pour valider ses expressions
  `crontab.guru`
- Exemple production : Fluent Bit en DaemonSet
  `docs.fluentbit.io/manual/installation/kubernetes`



---
layout: end
---

# Fin du Module 3.3

Pause de 10 min, puis Module 3.4 — RBAC et ServiceAccounts


