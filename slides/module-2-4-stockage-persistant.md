---
layout: section
---
# Module 2.4

## Stockage persistant

Garder les données des pods, même quand ils meurent

<div class="pt-8 text-sm opacity-75">
Formation Kubernetes avec k3s<br>
</div>



---
layout: default
---

# Objectifs pédagogiques

À la fin de ce module, vous saurez :

<v-clicks>

- Distinguer un volume <strong>éphémère</strong> d'un volume <strong>persistant</strong>
- Expliquer le trio <strong>PV / PVC / StorageClass</strong>
- Utiliser le <strong>provisionnement dynamique</strong> de k3s
- Choisir un <strong>mode d'accès</strong> (RWO, ROX, RWX)
- Comprendre les <strong>limites de local-path</strong> et quand il ne suffit plus
- Citer les solutions distribuées (Longhorn, Ceph, NFS)

</v-clicks>



---
layout: default
---

# Prérequis

<v-clicks>

- Cluster k3s à 3 nœuds avec <code>local-path-provisioner</code> (inclus par défaut)
- Namespace <code>training</code> actif
- Commande <code>kubectl exec</code> pour inspecter un pod
- Notion Docker : <code>docker run -v nom:/chemin</code> (on transpose)
- Accès SSH aux VMs Multipass (vérification côté nœud)

</v-clicks>

<v-click>

<div class="mt-8 p-4 bg-blue-500/10 rounded">
Vérification : <code>kubectl get pods -n kube-system | grep local-path</code><br>
Doit afficher un pod <code>local-path-provisioner-...</code>
en <strong>Running</strong>.
</div>

</v-click>



---
layout: section
---

# Partie 1 — Éphémère vs persistant

Pourquoi les conteneurs "oublient" tout



---
layout: two-cols-header
---

# Le problème

::left::

**Un pod qui écrit dans <code>/data</code>**

```yaml
containers:
  - name: app
    image: busybox
    command: ["sh", "-c",
      "date >> /data/log.txt; sleep 999"]
```

```bash
kubectl exec app -- cat /data/log.txt
# Lun 15 avr 10:23:45 UTC 2026

kubectl delete pod app
# Puis recréer le pod...
kubectl exec app -- cat /data/log.txt
# cat: /data/log.txt: No such file
```

::right::

**Conséquences**

<v-clicks>

- Rien n'est conservé à la mort d'un pod
- Même un redémarrage perd tout
- Impossible de persister une base de données
- Un rolling update = perte totale

</v-clicks>



---
layout: default
---

# Les volumes éphémères — emptyDir

```yaml {all|9-13|15-18|all}
apiVersion: v1
kind: Pod
metadata: { name: sidecar }
spec:
  containers:
    - name: producer
      image: busybox
      command: ["sh", "-c", "echo hello > /shared/msg; sleep 999"]
      volumeMounts:
        - name: shared
          mountPath: /shared
    - name: consumer
      image: busybox
      command: ["sh", "-c", "sleep 5; cat /shared/msg"]
      volumeMounts:
        - name: shared
          mountPath: /shared
  volumes:
    - name: shared
      emptyDir: {}
```

<v-clicks>

- <code>emptyDir</code> : volume temporaire, vit avec le pod
- Partagé entre les conteneurs du même pod
- Parfait pour un <strong>cache</strong> ou de l'<strong>échange inter-conteneurs</strong>
- Disparaît avec le pod — <strong>pas</strong> de persistance

</v-clicks>



---
layout: section
---

# Partie 2 — Les 3 briques PV / PVC / StorageClass

Le trio qui rend la persistance possible



---
layout: default
---

# Architecture globale

```mermaid {scale: 0.55}
flowchart LR
    U["Utilisateur<br>(développeur)"]
    PVC["PVC<br>'Je veux 1Gi de stockage'"]
    SC["StorageClass<br>(local-path)"]
    PV["PV<br>Volume réel provisionné"]
    D["Disque physique<br>/var/lib/rancher/k3s/..."]
    P["Pod"]
    U -->|crée| PVC
    PVC -->|référence| SC
    SC -->|provisionne automatiquement| PV
    PV --> D
    P -->|monte| PVC
```

<v-clicks>

- <strong>PVC</strong> : la demande (faite par le développeur)
- <strong>StorageClass</strong> : le "comment" provisionner
- <strong>PV</strong> : le volume réel, créé par le provisionneur
- Le pod ne connaît que le <strong>PVC</strong>

</v-clicks>



---
layout: default
---

# StorageClass — le catalogue de stockage

```bash
kubectl get storageclass
# NAME                   PROVISIONER             RECLAIMPOLICY  ...
# local-path (default)   rancher.io/local-path   Delete         ...

kubectl describe sc local-path
```

<v-clicks>

- Déclare un <strong>provisionneur</strong> (le "moteur" qui crée les PV)
- Peut définir des <strong>paramètres</strong> (type de disque, zone, chiffrement...)
- L'une d'elles peut être <strong>default</strong> (utilisée si pas précisée dans le PVC)
- Un cluster peut en avoir plusieurs (ex: <code>ssd</code> et <code>hdd</code>)

</v-clicks>



---
layout: default
---

# Provisionnement statique vs dynamique

| Aspect | Statique | Dynamique |
|---|---|---|
| Qui crée le PV ? | Admin à la main | Provisionneur automatique |
| Déclencheur | Préparé à l'avance | Au moment du PVC |
| Effort | Lourd | Zéro |
| Usage typique | Infra on-premise manuel | Cloud, k3s, modern K8s |
| Exemple | PV qui pointe vers un LUN SAN | local-path, AWS EBS, NFS auto |

<v-click>

<div class="mt-4 text-sm">
En 2026, 95% des clusters utilisent du dynamique. k3s nous donne ça
tout cuit avec <code>local-path-provisioner</code>.
</div>

</v-click>



---
layout: default
---

# PersistentVolumeClaim (PVC) — la demande

```yaml {all|6-7|8-11|12|all}
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: data
spec:
  accessModes:
    - ReadWriteOnce
  resources:
    requests:
      storage: 1Gi
  storageClassName: local-path
```

<v-click>

<div class="mt-4 text-sm">
<code>accessModes</code> : comment le volume sera utilisé.<br>
<code>resources.requests.storage</code> : la taille minimale demandée.<br>
<code>storageClassName</code> : quelle StorageClass utiliser (optionnel si default).
</div>

</v-click>



---
layout: default
---

# Les modes d'accès (accessModes)

| Mode | Abréviation | Description |
|---|---|---|
| ReadWriteOnce | <strong>RWO</strong> | Un seul nœud en lecture/écriture |
| ReadOnlyMany | <strong>ROX</strong> | Plusieurs nœuds en lecture seule |
| ReadWriteMany | <strong>RWX</strong> | Plusieurs nœuds en lecture/écriture |
| ReadWriteOncePod | RWOP | Un seul pod en lecture/écriture (K8s 1.22+) |

<v-clicks>

- <strong>RWO</strong> : 90% des cas, dont toutes les bases de données
- <strong>RWX</strong> : rare, requiert un backend distribué (NFS, CephFS, Longhorn)
- Tous les backends ne supportent <strong>pas</strong> tous les modes
- <code>local-path</code> supporte uniquement RWO

</v-clicks>



---
layout: default
---

# Cycle de vie d'un PVC

```mermaid
stateDiagram-v2
    [*] --> Pending: kubectl apply
    Pending --> Bound: provisionneur lie un PV
    Bound --> Released: PVC supprimé
    Released --> Available: PV recyclé (Retain)
    Released --> [*]: PV supprimé (Delete)
    Available --> Bound: nouveau PVC matchant
```

<v-clicks>

- <strong>Pending</strong> : en attente de provisionnement
- <strong>Bound</strong> : le PVC est lié à un PV concret
- <strong>Released</strong> : le PVC est supprimé, le PV attend son destin
- La <strong>reclaimPolicy</strong> détermine : Delete ou Retain

</v-clicks>



---
layout: section
---

# Partie 3 — TP complet

Persister des données, tester, observer



---
layout: default
---

# TP — Étape 1 : examiner la StorageClass

```bash {all|1-2|4-5|all}
# Lister les StorageClass disponibles
kubectl get storageclass

# Détails de celle par défaut
kubectl describe sc local-path
```

<v-click>

Sortie attendue :
```
NAME                   PROVISIONER             RECLAIMPOLICY  VOLUMEBINDINGMODE      AGE
local-path (default)   rancher.io/local-path   Delete         WaitForFirstConsumer   2d
```

</v-click>

<v-click>

<div class="mt-4 p-3 bg-blue-500/10 rounded text-sm">
Trois infos clés :<br>
- <code>(default)</code> : sera utilisée si pas spécifiée<br>
- <code>Delete</code> : les données sont perdues si le PVC est supprimé<br>
- <code>WaitForFirstConsumer</code> : attend le nom du nœud avant de provisionner
</div>

</v-click>



---
layout: default
---

# TP — Étape 2 : créer le PVC

Fichier <code>pvc-data.yaml</code> :

```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata: { name: data }
spec:
  accessModes: [ReadWriteOnce]
  resources:
    requests:
      storage: 1Gi
  storageClassName: local-path
```

```bash
kubectl apply -f pvc-data.yaml
kubectl get pvc
# NAME  STATUS   VOLUME  CAPACITY  ACCESS MODES  STORAGECLASS  AGE
# data  Pending                                  local-path    5s
```

<v-click>

<div class="mt-4 p-3 bg-yellow-500/10 rounded text-sm">
<strong>Surprise</strong> : le PVC reste <code>Pending</code>. C'est
NORMAL avec <code>WaitForFirstConsumer</code>. Le PV sera créé quand
un pod l'utilisera.
</div>

</v-click>



---
layout: default
---

# TP — Étape 3 : le pod writer

Fichier <code>pod-writer.yaml</code> :

```yaml {all|6-11|12-15|all}
apiVersion: v1
kind: Pod
metadata: { name: writer }
spec:
  containers:
    - name: writer
      image: busybox:1.36
      command: ["sh", "-c",
        "while true; do date >> /data/log.txt; sleep 5; done"]
      volumeMounts:
        - name: data
          mountPath: /data
  volumes:
    - name: data
      persistentVolumeClaim:
        claimName: data
```

```bash
kubectl apply -f pod-writer.yaml
kubectl get pvc   # maintenant Bound !
kubectl exec writer -- tail -f /data/log.txt
# Ctrl+C après quelques itérations
```



---
layout: default
---

# TP — Étape 4 : LA démo de persistance

```bash {all|1-3|5-7|9-11|13|all}
# Voir quelques lignes actuelles
kubectl exec writer -- tail -5 /data/log.txt
# Lun 15 avr 10:23:55 UTC 2026
# ...

# Supprimer le pod
kubectl delete pod writer

# Le PVC reste, les données aussi
kubectl get pvc
# data  Bound  pvc-xxx  1Gi  RWO  local-path

# Recréer le pod avec le même YAML
kubectl apply -f pod-writer.yaml
sleep 10

# Vérifier que les anciennes lignes sont toujours là !
kubectl exec writer -- wc -l /data/log.txt
kubectl exec writer -- head -5 /data/log.txt
```

<v-click>

<div class="mt-4 p-3 bg-green-500/10 rounded text-sm">
Les lignes écrites AVANT la suppression du pod sont <strong>toujours
là</strong>. Les nouvelles sont ajoutées à la suite. Persistance
confirmée.
</div>

</v-click>



---
layout: default
---

# TP — Étape 5 : observer le stockage physique

```bash {all|1-3|5-8|10-12|all}
# Où est hébergé le pod ?
kubectl get pod writer -o wide
# writer  1/1  Running  ...  k3s-agent1  ...

# Se connecter à ce nœud
multipass shell k3s-agent1

# Explorer le répertoire de stockage
sudo ls /var/lib/rancher/k3s/storage/
# pvc-abc123def-...-data/

# Voir les fichiers du volume directement sur le disque
sudo ls /var/lib/rancher/k3s/storage/pvc-*/
sudo cat /var/lib/rancher/k3s/storage/pvc-*/log.txt
```

<v-click>

<div class="mt-4 text-sm">
Les fichiers du volume sont de <strong>vrais fichiers</strong> sur le
disque du nœud. Vous pouvez même les modifier depuis le nœud (mais
c'est une mauvaise idée).
</div>

</v-click>



---
layout: default
---

# Le piège de local-path

```mermaid
flowchart LR
    P["Pod<br>Initialement sur<br>k3s-agent1"]
    V["Volume<br>sur disque<br>k3s-agent1"]
    P -->|Monte| V
    P -.x.->|"Si replanifié sur agent2<br>NE TROUVE PAS le volume"| N2["k3s-agent2<br>(autre nœud)"]
```

<v-clicks>

- Le volume est <strong>physiquement sur un nœud</strong>
- Si le pod est replanifié ailleurs, le volume ne suit <strong>pas</strong>
- Un mode <code>WaitForFirstConsumer</code> attache le pod au nœud du PV
- Pour un nœud qui meurt : le volume est perdu
- <strong>Pas adapté à la production</strong>, mais parfait pour apprendre

</v-clicks>



---
layout: default
---

# Les solutions distribuées

| Solution | Principe | Complexité | Cas d'usage |
|---|---|---|---|
| <strong>NFS</strong> | Serveur de fichiers partagé | Faible | RWX simple, bureautique |
| <strong>Longhorn</strong> | Stockage bloc distribué, Rancher | Moyenne | K3s, RWO en prod |
| <strong>Rook/Ceph</strong> | Storage-as-a-service massif | Forte | Gros clusters, tous modes |
| <strong>OpenEBS</strong> | CSI multi-backend | Moyenne | Flexibilité, cloud-native |
| <strong>Cloud-native</strong> | AWS EBS, GCP PD, Azure Disk | Faible | Clusters cloud |

<v-click>

<div class="mt-4 p-3 bg-blue-500/10 rounded text-sm">
En prod on-premise avec k3s : <strong>Longhorn</strong> est souvent
le meilleur compromis (même équipe que k3s chez Rancher).
</div>

</v-click>



---
layout: section
---

# Partie 4 — Détails pratiques

reclaimPolicy, subPath, comparaison Swarm



---
layout: default
---

# reclaimPolicy — que faire à la mort d'un PVC ?

| Policy | Comportement |
|---|---|
| <strong>Delete</strong> | Supprime le PV ET les données (défaut local-path) |
| <strong>Retain</strong> | Garde le PV en <code>Released</code>, données conservées |

<v-clicks>

- <code>Delete</code> : pratique en dev/test, dangereux en prod
- <code>Retain</code> : sécurité, mais nettoyage manuel requis
- Configuré au niveau de la <strong>StorageClass</strong>
- Peut être surchargé sur un PV existant via <code>kubectl patch pv</code>

</v-clicks>

<v-click>

```bash
# Protéger un PV critique après création
kubectl patch pv <pv-name> -p \
  '{"spec":{"persistentVolumeReclaimPolicy":"Retain"}}'
```

</v-click>



---
layout: default
---

# subPath — monter un sous-élément d'un volume

```yaml
volumeMounts:
  - name: data
    mountPath: /var/lib/postgresql/data
    subPath: pgdata          # <-- monte /data/pgdata, pas /data
volumes:
  - name: data
    persistentVolumeClaim:
      claimName: my-pvc
```

<v-clicks>

- Permet de monter un <strong>sous-répertoire</strong> du volume
- Utile quand l'image refuse un répertoire non vide
- Utile pour <strong>isoler plusieurs apps</strong> dans un même PVC
- <strong>Inconvénient</strong> : pas de mise à jour auto pour ConfigMap

</v-clicks>



---
layout: default
---

# Comparaison avec Docker Swarm

| Swarm | Kubernetes | Remarque |
|---|---|---|
| <code>docker volume create</code> | <code>PVC</code> + StorageClass | Plus abstrait en K8s |
| Volume local par défaut | PV + provisionneur | K8s plus flexible |
| Driver de volume (plugin) | CSI driver | Standards différents |
| Pas de cycle de vie formel | Pending/Bound/Released | K8s plus explicite |
| Pas d'accessModes | RWO / ROX / RWX | K8s précise l'usage |

<v-click>

<div class="mt-4 text-sm italic">
Kubernetes formalise et abstrait beaucoup plus. Plus verbeux, mais
mieux outillé pour le multi-nœuds et le cloud.
</div>

</v-click>



---
layout: center
---

# Synthèse du module

<div class="grid grid-cols-2 gap-4 mt-6 text-sm">

<div class="p-3 bg-blue-500/10 rounded">
<strong>Éphémère vs persistant</strong><br><br>
Le FS d'un conteneur est éphémère.<br>
emptyDir vit avec le pod.<br>
Pour persister, il faut un PVC.
</div>

<div class="p-3 bg-green-500/10 rounded">
<strong>Trio PV / PVC / SC</strong><br><br>
PVC = la demande.<br>
StorageClass = le "comment".<br>
PV = le volume réel.<br>
Le pod ne voit que le PVC.
</div>

<div class="p-3 bg-yellow-500/10 rounded">
<strong>Modes d'accès</strong><br><br>
RWO : 1 nœud, standard.<br>
RWX : plusieurs nœuds,<br>
requiert NFS/Ceph/etc.<br>
ROX : rare.
</div>

<div class="p-3 bg-red-500/10 rounded">
<strong>local-path de k3s</strong><br><br>
Dynamique, pratique.<br>
<strong>Mais</strong> lié au nœud.<br>
Pas de prod sans distribué<br>
(Longhorn, Ceph, NFS).
</div>

</div>



---
layout: default
---

# Pour aller plus loin

<v-clicks>

- Doc PV/PVC :
  <code>kubernetes.io/docs/concepts/storage/persistent-volumes/</code>
- StorageClass :
  <code>kubernetes.io/docs/concepts/storage/storage-classes/</code>
- local-path-provisioner :
  <code>github.com/rancher/local-path-provisioner</code>
- Longhorn :
  <code>longhorn.io</code>
- CSI drivers :
  <code>kubernetes-csi.github.io/docs/drivers.html</code>
- Snapshots & clonage :
  <code>kubernetes.io/docs/concepts/storage/volume-snapshots/</code>

</v-clicks>

<v-click>

<div class="mt-4 p-3 bg-blue-500/10 rounded text-sm">
<strong>Module suivant (2.5)</strong> : le <strong>StatefulSet</strong>.
Pour les vraies bases de données avec plusieurs instances, identité
stable, stockage par réplique. On met tout ce qu'on a vu (PVC + Service)
au service d'un Postgres qui survit aux redémarrages.
</div>

</v-click>



---
layout: end
---

# Fin du module 2.4

Questions ?

<div class="mt-8 text-sm opacity-75">
Prochain module : 2.5 — StatefulSet
</div>


