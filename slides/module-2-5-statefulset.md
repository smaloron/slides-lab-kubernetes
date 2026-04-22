---
layout: section
---
# Module 2.5

## StatefulSet

Déployer des bases de données et applications avec état

<div class="pt-8 text-sm opacity-75">
Formation Kubernetes avec k3s<br>
</div>



---
layout: default
---

# Objectifs pédagogiques

À la fin de ce module, vous saurez :

<v-clicks>

- Distinguer un <strong>Deployment</strong> d'un <strong>StatefulSet</strong>
- Expliquer l'<strong>identité stable</strong> des pods (<code>pod-0, pod-1</code>)
- Utiliser <code>volumeClaimTemplates</code> pour un PVC par réplique
- Configurer un <strong>Service headless</strong> pour la découverte DNS individuelle
- Migrer un Postgres d'un Deployment vers un StatefulSet
- Reconnaître les limites d'un StatefulSet "nu" (Operators en prod)

</v-clicks>



---
layout: default
---

# Prérequis

<v-clicks>

- Cluster k3s à 3 nœuds avec <code>local-path-provisioner</code>
- Namespace <code>training</code> actif
- Le <code>Secret</code> <code>postgres-credentials</code> du module 2.3 (on va le recréer)
- Notions acquises : Deployment, Service, PVC
- Familier avec <code>psql</code> (le client Postgres en ligne de commande)

</v-clicks>

<v-click>

<div class="mt-8 p-4 bg-blue-500/10 rounded">
Si le Secret a été supprimé :<br>
<code>kubectl apply -f secret-postgres.yaml</code>
<br>
(celui du TP 2.3b)
</div>

</v-click>



---
layout: section
---

# Partie 1 — Pourquoi un StatefulSet ?

Ce que Deployment ne sait pas faire



---
layout: default
---

# Le problème avec Deployment pour une DB

<v-clicks>

- Pods avec des noms <strong>aléatoires</strong> : <code>pg-5d89-xt2qz</code>
- Tous partageraient le <strong>même PVC</strong> en RWO → crash
- Si on scale à 3 répliques, <strong>3 pods essaient d'écrire</strong> dans le même dossier
- Pas d'ordre de démarrage : pod-1 peut démarrer avant pod-0
- Pas moyen de dire "joins-toi au pod-0 comme secondaire"

</v-clicks>

<v-click>

<div class="mt-4 p-3 bg-red-500/10 rounded text-sm">
<strong>Résultat</strong> : un Deployment à 1 réplique + PVC peut marcher
pour apprendre. Mais c'est un miroir aux alouettes : dès qu'on veut
monter en charge, ça casse.
</div>

</v-click>



---
layout: default
---

# Les 3 promesses d'un StatefulSet

```mermaid
flowchart LR
    S["StatefulSet<br>postgres"] --> P0["Pod<br>postgres-0"]
    S --> P1["Pod<br>postgres-1"]
    S --> P2["Pod<br>postgres-2"]
    P0 --> V0["PVC<br>pgdata-postgres-0"]
    P1 --> V1["PVC<br>pgdata-postgres-1"]
    P2 --> V2["PVC<br>pgdata-postgres-2"]
```

<v-clicks>

- <strong>Identité stable</strong> : nom prévisible et constant
- <strong>Stockage dédié</strong> : un PVC par réplique, conservé
- <strong>Ordre déterministe</strong> : démarrage séquentiel (0, puis 1, puis 2)

</v-clicks>



---
layout: section
---

# Partie 2 — Anatomie d'un StatefulSet

Service headless, volumeClaimTemplates, syntaxe



---
layout: default
---

# Le Service headless

```yaml
apiVersion: v1
kind: Service
metadata:
  name: postgres
spec:
  clusterIP: None      # <-- c'est ÇA qui rend le Service "headless"
  selector: { app: postgres }
  ports: [{ port: 5432 }]
```

<v-clicks>

- Un Service "<strong>headless</strong>" n'a pas d'IP virtuelle
- DNS retourne <strong>les IPs des pods</strong> directement
- Permet le nom DNS <strong>individuel</strong> : <code>postgres-0.postgres</code>
- Obligatoire pour un StatefulSet (<code>serviceName:</code>)

</v-clicks>



---
layout: default
---

# volumeClaimTemplates — un PVC par réplique

```yaml {all|15-20|all}
apiVersion: apps/v1
kind: StatefulSet
metadata: { name: postgres }
spec:
  serviceName: postgres
  replicas: 3
  selector: { matchLabels: { app: postgres } }
  template:
    metadata: { labels: { app: postgres } }
    spec:
      containers:
        - name: postgres
          image: postgres:16-alpine
          volumeMounts:
            - { name: pgdata, mountPath: /var/lib/postgresql/data }
  volumeClaimTemplates:
    - metadata: { name: pgdata }
      spec:
        accessModes: [ReadWriteOnce]
        resources: { requests: { storage: 1Gi } }
```



---
layout: default
---

# Identité stable et DNS individuel

```mermaid {scale: 0.6}
flowchart LR
    subgraph STS["StatefulSet postgres"]
        P0["postgres-0"]
        P1["postgres-1"]
        P2["postgres-2"]
    end
    subgraph DNS["Entrées DNS CoreDNS"]
        D0["postgres-0.postgres<br>→ IP du pod"]
        D1["postgres-1.postgres<br>→ IP du pod"]
        D2["postgres-2.postgres<br>→ IP du pod"]
        DALL["postgres.training<br>→ toutes les IPs"]
    end
    P0 -.-> D0
    P1 -.-> D1
    P2 -.-> D2
```

<v-clicks>

- Nom complet : <code>&lt;pod&gt;.&lt;service&gt;.&lt;ns&gt;.svc.cluster.local</code>
- Court : <code>postgres-0.postgres</code> (dans le même namespace)
- Utile pour dire à pod-1 : "connecte-toi à postgres-0 comme master"

</v-clicks>



---
layout: section
---

# Partie 3 — TP : Postgres en StatefulSet

Migrer et tester la persistance d'identité



---
layout: default
---

# TP — Étape 1 : nettoyer l'ancien Postgres

Si le Deployment Postgres du module 2.3 est encore là :

```bash
kubectl get deploy,svc | grep pg

# Supprimer le Deployment et son Service
kubectl delete deploy pg
kubectl delete svc pg
```

<v-click>

Vérifier que le Secret est toujours là :

```bash
kubectl get secret postgres-credentials
# Si absent, le recréer depuis secret-postgres.yaml
```

</v-click>



---
layout: default
---

# TP — Étape 2 : le manifest StatefulSet

Fichier <code>sts-postgres.yaml</code> (partie 1, Service headless) :

```yaml
apiVersion: v1
kind: Service
metadata: { name: postgres }
spec:
  clusterIP: None
  selector: { app: postgres }
  ports: [{ port: 5432 }]
---
# ... suite sur la slide suivante ...
```

<v-click>

<div class="mt-4 text-sm">
Deux ressources dans un même fichier séparées par <code>---</code>. Le
Service headless vient AVANT le StatefulSet : bon réflexe pour que
CoreDNS connaisse déjà le nom au démarrage des pods.
</div>

</v-click>



---
layout: default
---

# TP — Étape 2 (suite) : le StatefulSet

```yaml {all|5|14-18|19-24|all}
apiVersion: apps/v1
kind: StatefulSet
metadata: { name: postgres }
spec:
  serviceName: postgres
  replicas: 1
  selector: { matchLabels: { app: postgres } }
  template:
    metadata: { labels: { app: postgres } }
    spec:
      containers:
        - name: postgres
          image: postgres:16-alpine
          envFrom:
            - secretRef: { name: postgres-credentials }
          ports: [{ containerPort: 5432 }]
          volumeMounts:
            - { name: pgdata, mountPath: /var/lib/postgresql/data, subPath: pgdata }
  volumeClaimTemplates:
    - metadata: { name: pgdata }
      spec:
        accessModes: [ReadWriteOnce]
        resources: { requests: { storage: 1Gi } }
```



---
layout: default
---

# TP — Étape 3 : insérer des données

```bash {all|1-3|5-10|all}
# Vérifier que le pod est Running
kubectl get pod postgres-0

# Entrer dans psql et créer une table
kubectl exec -it postgres-0 -- psql -U app -d training
```

```sql
CREATE TABLE t(n int);
INSERT INTO t VALUES (42), (1789), (2026);
SELECT * FROM t;
-- n
-- ----
-- 42
-- 1789
-- 2026
\q
```



---
layout: default
---

# TP — Étape 4 : LA démo d'identité stable

```bash {all|1-2|4-6|8-10|12-13|all}
# Voir le pod et le nœud où il tourne
kubectl get pod postgres-0 -o wide

# Détruire le pod
kubectl delete pod postgres-0

# Observer la recréation — MÊME NOM
kubectl get pods -w
# Ctrl+C quand on voit postgres-0 Running à nouveau

# Vérifier que les données sont toujours là
kubectl exec postgres-0 -- psql -U app -d training -c "SELECT * FROM t;"
```

<v-click>

<div class="mt-4 p-3 bg-green-500/10 rounded text-sm">
Les données sont <strong>toujours là</strong>. Le pod a été recréé
avec le même nom <code>postgres-0</code>, et a re-monté le même PVC
<code>pgdata-postgres-0</code>. Magie du StatefulSet.
</div>

</v-click>



---
layout: default
---

# TP — Étape 5 : résolution DNS individuelle

```bash {all|1-3|5-7|all}
# Lancer un pod temporaire avec outils DNS
kubectl run tmp --rm -it --image=busybox:1.36 --restart=Never -- sh

# Dans le pod :
nslookup postgres-0.postgres.training.svc.cluster.local
# Server: 10.43.0.10 (CoreDNS)
# Name:   postgres-0.postgres.training.svc.cluster.local
# Address: 10.42.0.42 (IP du pod postgres-0)

nslookup postgres.training.svc.cluster.local
# Renvoie aussi l'IP du pod (1 seule ici car 1 réplique)
```

<v-click>

<div class="mt-4 p-3 bg-blue-500/10 rounded text-sm">
Le nom court <code>postgres-0.postgres</code> fonctionne depuis n'importe
quel pod du namespace <code>training</code>. Indispensable pour les
clusters multi-réplique.
</div>

</v-click>



---
layout: default
---

# Suppression — protection des données

```bash {all|1-3|5-7|9-11|all}
# Supprimer le StatefulSet
kubectl delete sts postgres

# Les pods disparaissent, mais les PVCs restent !
kubectl get pvc
# NAME                STATUS   VOLUME    CAPACITY   AGE
# pgdata-postgres-0   Bound    pvc-...   1Gi        10m

# Si on recrée le StatefulSet à l'identique
kubectl apply -f sts-postgres.yaml
kubectl exec postgres-0 -- psql -U app -d training -c "SELECT * FROM t;"
# Les données reviennent !

# Pour TOUT supprimer, il faut aussi les PVCs
kubectl delete pvc -l app=postgres
```



---
layout: section
---

# Partie 4 — Limites et Operators

Quand StatefulSet ne suffit plus



---
layout: default
---

# Les limites du StatefulSet "nu"

<v-clicks>

- Ne sait PAS configurer la <strong>réplication</strong> interne de l'app
- Postgres-0 et postgres-1 sont juste <strong>deux DB isolées</strong>
- Pas de bascule automatique en cas de panne
- Pas de backup / restore intégré
- Pas de gestion des <strong>migrations de version</strong> complexes

</v-clicks>

<v-click>

<div class="mt-4 p-3 bg-red-500/10 rounded text-sm">
<strong>Conséquence</strong> : un STS scalé à 3 pour Postgres donne
3 bases INDÉPENDANTES. Pas un cluster. Pour du vrai HA/réplication,
il faut un <strong>Operator</strong>.
</div>

</v-click>



---
layout: default
---

# Les Operators — StatefulSet intelligent

| Operator | Gère |
|---|---|
| <strong>CloudNativePG</strong> | Postgres HA, backups, failover |
| <strong>Zalando PG Operator</strong> | Postgres à l'échelle (Zalando) |
| <strong>Strimzi</strong> | Kafka, Zookeeper, schemas, connectors |
| <strong>ECK</strong> | ElasticSearch, Kibana, Beats |
| <strong>Percona Operator</strong> | MySQL, MongoDB en HA |

<v-clicks>

- Un Operator = un <strong>controller custom</strong> + des <strong>CRD</strong>
- On écrit un YAML de haut niveau : <code>Kind: Cluster</code>
- L'Operator crée et gère le StatefulSet dessous
- Connaît le métier : réplication, backup, upgrade, recovery

</v-clicks>



---
layout: default
---

# Comparaison avec Docker Swarm

| Swarm | Kubernetes | Remarque |
|---|---|---|
| <code>docker service create</code> replicated | Deployment | Pods interchangeables |
| Pas d'équivalent identité stable | StatefulSet | Atout majeur K8s |
| Pas de volumeClaimTemplates | <code>volumeClaimTemplates</code> | Automatisation plus fine |
| Pas d'Operators | Operators + CRD | K8s extensible |

<v-click>

<div class="mt-4 text-sm italic">
Sur le stateful, K8s est <strong>nettement</strong> plus riche que
Swarm. C'est souvent LE déclencheur de migration vers K8s.
</div>

</v-click>



---
layout: center
---

# Synthèse du module

<div class="grid grid-cols-2 gap-4 mt-6 text-sm">

<div class="p-3 bg-blue-500/10 rounded">
<strong>StatefulSet vs Deployment</strong><br><br>
STS pour les apps avec état.<br>
Identité stable (pod-0...).<br>
Un PVC par réplique.<br>
Ordre de démarrage garanti.
</div>

<div class="p-3 bg-green-500/10 rounded">
<strong>Service headless</strong><br><br>
<code>clusterIP: None</code><br>
DNS pour chaque pod<br>
individuellement.<br>
Obligatoire avec STS.
</div>

<div class="p-3 bg-yellow-500/10 rounded">
<strong>Protection</strong><br><br>
<code>delete sts</code> ne supprime<br>
PAS les PVCs.<br>
Pour tout nettoyer :<br>
<code>delete pvc -l ...</code>
</div>

<div class="p-3 bg-red-500/10 rounded">
<strong>Limites</strong><br><br>
N'automatise pas la réplication<br>
ni le failover métier.<br>
Pour de la vraie HA :<br>
passer par un <strong>Operator</strong>.
</div>

</div>



---
layout: default
---

# Pour aller plus loin

<v-clicks>

- Doc officielle StatefulSet :
  <code>kubernetes.io/docs/concepts/workloads/controllers/statefulset/</code>
- Tutoriel bases de données :
  <code>kubernetes.io/docs/tutorials/stateful-application/</code>
- CloudNativePG :
  <code>cloudnative-pg.io</code>
- Strimzi (Kafka) :
  <code>strimzi.io</code>
- Operator SDK :
  <code>sdk.operatorframework.io</code>

</v-clicks>

<v-click>

<div class="mt-4 p-3 bg-blue-500/10 rounded text-sm">
<strong>Demain (Jour 3)</strong> : on passe à la résilience et à la
sécurité. Probes, ressources, RBAC, NetworkPolicies. On va apprendre
à rendre nos déploiements robustes et sécurisés.
</div>

</v-click>



---
layout: end
---

# Fin du module 2.5

Questions ?

<div class="mt-8 text-sm opacity-75">
Fin du Jour 2 — Rendez-vous demain pour le Jour 3<br>
Prochain module : 3.1 — Probes et cycle de vie
</div>


