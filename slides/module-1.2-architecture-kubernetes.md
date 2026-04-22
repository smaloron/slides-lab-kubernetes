---
layout: section
---
# Module 1.2

## Architecture et modèle Kubernetes

<div class="pt-8 text-sm opacity-75">
Formation Kubernetes avec k3s<br>
</div>



---
layout: default
---

# Objectifs pédagogiques

À la fin de ce module, vous saurez :

<v-clicks>

- Nommer les 4 composants du Control Plane
- Décrire le rôle du kubelet sur un node
- Expliquer le modèle déclaratif de Kubernetes
- Distinguer ce qui est spécifique à k3s
- Lire la sortie de `kubectl get pods -n kube-system`

</v-clicks>



---
layout: default
---

# Prérequis

Ce que vous maîtrisez déjà :

- Docker : conteneurs, images, réseaux
- Docker Swarm : services, managers, workers
- Multipass : création et gestion de VMs
- Cluster k3s installé (Module 1.1)

<br>

Ce que vous allez découvrir :

- Les composants internes de Kubernetes
- Le vocabulaire officiel (Pod, Node, Control Plane)



---
layout: section
---

# Vue d'ensemble
## Deux zones, un cerveau, des bras



---
layout: default
---

# Architecture globale du cluster

```mermaid
flowchart TB
    subgraph CP[Control Plane - le siege]
        API[API Server]
        ETCD[(etcd)]
        SCH[Scheduler]
        CM[Controller Manager]
    end
    subgraph WK[Workers - les usines]
        N1[Node 1 - kubelet]
        N2[Node 2 - kubelet]
    end
    API --- ETCD
    SCH --> API
    CM --> API
    N1 --> API
    N2 --> API
```



---
layout: section
---

# Le Control Plane
## Les quatre piliers du siège



---
layout: two-cols
---

# API Server

Le standard téléphonique du cluster

<v-clicks>

- Seule porte d'entrée du cluster
- Expose une API REST en HTTPS
- Authentifie chaque requête
- Valide avant d'écrire dans etcd
- Parle avec `kubectl`, `kubelet`, contrôleurs

</v-clicks>

::right::

<div class="pl-4">

```bash
# L'API Server répond sur le port 6443
curl -k https://192.168.64.2:6443/healthz
# ok

# Lister les ressources disponibles
kubectl api-resources | head -5
```

</div>



---
layout: two-cols
---

# etcd

La mémoire du cluster

<v-clicks>

- Base de données clé-valeur distribuée
- Stocke TOUT l'état du cluster
- Basée sur l'algorithme Raft
- Un quorum impose 3 ou 5 nœuds en prod
- Point de sauvegarde critique

</v-clicks>

::right::

<div class="pl-4">

```bash
# Dans k3s, SQLite remplace etcd par defaut
# Fichier unique, pratique pour apprendre
sudo ls -lh \
  /var/lib/rancher/k3s/server/db/

# Sauvegarde rapide (a planifier en prod)
sudo cp /var/lib/rancher/k3s/server/db/state.db \
   /tmp/backup-$(date +%F).db
```

</div>



---
layout: two-cols
---

# Scheduler

Le dispatcher des tâches

<v-clicks>

- Décide sur quel node placer un pod
- Surveille les pods sans node assigné
- Applique filtres puis scoring
- Ne touche JAMAIS aux conteneurs
- Ignore ce qui est déjà placé

</v-clicks>

::right::

<div class="pl-4">

```bash
# Voir les decisions du Scheduler
# Colonne NODE de get pods -o wide
kubectl get pods -n kube-system -o wide

# Events d'un pod : filtrage, scoring
kubectl describe pod <pod-name> \
  | grep -A3 Events
```

</div>



---
layout: two-cols
---

# Controller Manager

Le gardien de l'état désiré

<v-clicks>

- Exécute des boucles de réconciliation
- Compare état désiré et état réel
- Agit pour faire converger les deux
- Regroupe plusieurs contrôleurs
- Un contrôleur par ressource clé

</v-clicks>

::right::

<div class="pl-4">

```bash
# Voir les controleurs en action
# (dans k3s, tout est dans le meme pod)
kubectl get pods -n kube-system \
  -l component=kube-controller-manager

# Logs du Controller Manager
kubectl logs -n kube-system \
  -l component=kube-controller-manager \
  --tail=20
```

</div>



---
layout: section
---

# Les Nodes
## Là où tournent vraiment les conteneurs



---
layout: default
---

# Ce qui tourne sur chaque node

<v-clicks>

- **kubelet** : agent K8s, exécute les pods demandés
- **kube-proxy** : règles réseau pour les Services
- **Container runtime** : exécute les conteneurs (containerd)

</v-clicks>

```mermaid
flowchart LR
    API[API Server] -->|instructions| KL[kubelet]
    KL -->|demarre| CR[containerd]
    CR --> P1[Pod A]
    CR --> P2[Pod B]
    KP[kube-proxy] -.->|regles iptables| P1
```



---
layout: section
---

# Le modèle déclaratif
## Le cœur de Kubernetes



---
layout: default
---

# Impératif vs Déclaratif

| Impératif (Docker) | Déclaratif (K8s) |
|---|---|
| `docker run nginx` | `kind: Pod` dans un YAML |
| On dit COMMENT faire | On dit QUOI obtenir |
| Étape par étape | État cible final |
| Difficile à versionner | YAML dans Git |
| Pas de rattrapage | Réconciliation permanente |

<v-click>

<br>

En K8s : on écrit un fichier, on l'applique, on oublie.
Le cluster s'arrange pour que la réalité colle au fichier.

</v-click>



---
layout: default
---

# La boucle de réconciliation

```mermaid
flowchart LR
    A[Vous ecrivez<br>un YAML] --> B[kubectl apply]
    B --> C[API Server<br>stocke dans etcd]
    C --> D[Controller lit<br>l'etat desire]
    D --> E{Realite<br>= desire ?}
    E -->|Non| F[Agir<br>creer/supprimer]
    F --> D
    E -->|Oui| G[Attendre]
    G --> D
```



---
layout: default
---

# Spécificités k3s

Ce qui change par rapport à un K8s standard :

<v-clicks>

- Un binaire unique au lieu de 5+ processus
- SQLite par défaut, etcd en option
- containerd intégré, pas besoin de Docker
- Traefik, ServiceLB, metrics-server pré-installés
- 100% conforme à l'API Kubernetes

</v-clicks>

<v-click>

<br>

**Conséquence** : tout ce qu'on apprend ici fonctionne sur EKS, GKE, AKS.

</v-click>



---
layout: section
---

# Démonstration live
## Ouvrir le capot



---
layout: default
---

# Démo 1 : les pods système

```bash
# Voir tous les pods internes du Control Plane
kubectl get pods -n kube-system
```

<v-click>

```bash
# Exemple de sortie attendue :
# NAME                                  READY   STATUS    AGE
# coredns-xxx                           1/1     Running   5m
# local-path-provisioner-xxx            1/1     Running   5m
# metrics-server-xxx                    1/1     Running   5m
# helm-install-traefik-xxx              0/1     Completed 5m
# svclb-traefik-xxx                     2/2     Running   4m
# traefik-xxx                           1/1     Running   4m
```

</v-click>



---
layout: default
---

# Démo 2 : décrire un node

```bash
# Tout savoir sur un node
kubectl describe node k3s-server
```

Informations à repérer dans la sortie :

- **Labels** : `kubernetes.io/hostname`, `node-role...`
- **Conditions** : `Ready`, `MemoryPressure`, `DiskPressure`
- **Capacity** / **Allocatable** : ressources disponibles
- **Pods** : liste des pods hébergés sur ce node



---
layout: default
---

# Démo 3 : explorer l'API

```bash
# Lister toutes les ressources connues
kubectl api-resources | head -20

# Documentation interactive d'une ressource
kubectl explain pod.spec.containers | head -20

# Voir les versions d'API disponibles
kubectl api-versions | head -10
```



---
layout: default
---

# Mini-exercice (5 min)

Ouvrez votre terminal. Trouvez les réponses avec `kubectl` :

<v-clicks>

1. Combien de pods tournent dans `kube-system` ?
2. Sur quel node tourne le pod `coredns` ?
3. Quelle est la version de kubelet de `k3s-agent1` ?
4. Quel est le CIDR des pods sur `k3s-server` ?

</v-clicks>

<v-click>

<br>

Indices : `get pods -o wide`, `describe node`, `get nodes -o wide`.

</v-click>



---
layout: default
---

# Tableau de correspondance Swarm vers K8s

| Docker Swarm | Kubernetes |
|---|---|
| Manager | Control Plane (server k3s) |
| Worker | Node (agent k3s) |
| Service | Deployment + Service |
| Task | Pod |
| Overlay network | Service + CNI |
| Routing mesh | Service ClusterIP/LoadBalancer |
| `docker service scale` | `kubectl scale` |



---
layout: center
class: text-center
---

# Synthèse

<div class="text-left max-w-2xl mx-auto">

- Control Plane = 4 composants, tous parlent à l'API Server
- Nodes = kubelet + kube-proxy + container runtime
- etcd stocke tout, backup obligatoire en prod
- Modèle **déclaratif** : YAML + réconciliation permanente
- k3s = K8s simplifié, 100 % compatible

</div>

<br>

<v-click>

On peut maintenant écrire notre premier manifest.

</v-click>



---
layout: default
---

# Pour aller plus loin

Documentation officielle (en anglais, claire) :

- `kubernetes.io/docs/concepts/architecture/`
- `kubernetes.io/docs/concepts/overview/components/`
- `docs.k3s.io` pour les spécificités k3s
- `etcd.io` pour comprendre la base de données

<br>

Pour manipuler sans risque :

- `killercoda.com` : scénarios interactifs gratuits
- `play-with-k8s.com` : cluster K8s éphémère en ligne



---
layout: end
class: text-center
---

# Des questions ?

Module 1.3 : kubectl et premier manifest


