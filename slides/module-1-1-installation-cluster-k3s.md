---
layout: section
---
# Module 1.1

## Installation du cluster k3s avec Multipass

<div class="pt-8 text-sm opacity-75">
Formation Kubernetes avec k3s<br>
</div>



---
layout: default
---

# Objectifs pédagogiques

<v-clicks>

- Comprendre ce qu'est un cluster Kubernetes
- Distinguer **control plane** et **nœuds workers**
- Provisionner 3 VMs avec Multipass
- Installer k3s en mode serveur et agent
- Accéder au cluster depuis le poste hôte avec `kubectl`
- Valider la bonne santé du cluster

</v-clicks>



---
layout: default
---

# Prérequis

<v-clicks>

- Multipass installé et fonctionnel
- Docker Swarm compris : services, stacks, overlay
- Un terminal avec `curl`, `ssh`, `sed`
- 6 Go de RAM libres sur le poste hôte
- Connexion Internet pour récupérer les images
- `kubectl` sera installé automatiquement

</v-clicks>



---
layout: section
---

# 1. Pourquoi Kubernetes ?

Et pourquoi ajouter k3s par-dessus



---
layout: two-cols
---

# Swarm vs Kubernetes

**Docker Swarm**

- Simple à installer
- Peu de concepts
- Communauté limitée
- Peu utilisé en entreprise

::right::

<div class="pl-4">

**Kubernetes**

- Plus de concepts à apprendre
- Standard de facto du marché
- Énorme écosystème
- Présent chez AWS, GCP, Azure

</div>



---

# Pourquoi k3s pour apprendre

<v-clicks>

- Installation en **une commande**, vraiment
- Inclut **Traefik**, **metrics-server**, **stockage local**
- 100 % compatible API Kubernetes
- Tourne dans 2 Go de RAM
- Utilisé en production sur l'**edge**
- Transférable sur EKS, GKE, AKS

</v-clicks>



---
layout: section
---

# 2. Architecture du cluster

Ce qu'on va construire dans les 55 prochaines minutes



---

# Le cluster cible

```mermaid
flowchart TB
    Host["Poste hôte<br/>kubectl"]
    Server["k3s-server<br/>Control plane + worker"]
    Agent1["k3s-agent1<br/>Worker"]
    Agent2["k3s-agent2<br/>Worker"]
    Host -->|API HTTPS 6443| Server
    Server -->|tunnel interne| Agent1
    Server -->|tunnel interne| Agent2
```



---

# Ce qui va tourner dès l'installation

<v-clicks>

- **CoreDNS** : résolution DNS interne du cluster
- **Traefik** : reverse-proxy et ingress controller
- **metrics-server** : collecte CPU et RAM des pods
- **local-path-provisioner** : stockage sur disque local
- **klipper-lb** : LoadBalancer intégré de k3s

</v-clicks>



---
layout: section
---

# 3. Étape 1 — Créer les VMs

5 minutes chrono, avec Multipass



---

# Lancer les trois VMs

```bash
# Trois VMs identiques, Ubuntu 22.04, 2 CPU, 2 Go RAM, 10 Go disque
multipass launch --name k3s-server --cpus 2 --memory 2G --disk 10G 22.04
multipass launch --name k3s-agent1 --cpus 2 --memory 2G --disk 10G 22.04
multipass launch --name k3s-agent2 --cpus 2 --memory 2G --disk 10G 22.04
```

<v-click>

Vérifier que les trois VMs sont **Running** :

```bash
multipass list
```

</v-click>



---
layout: section
---

# 4. Étape 2 — Installer le serveur k3s

Le chef d'orchestre du cluster



---

# Se connecter et installer k3s

```bash
# Entrer dans la VM serveur
multipass shell k3s-server

# Installer k3s en une seule commande (mode serveur par défaut)
curl -sfL https://get.k3s.io | sh -
```

<v-click>

Vérifier que le service tourne :

```bash
sudo systemctl status k3s
```

</v-click>



---

# Vérifier et récupérer le token

```bash
# Les nœuds connus du cluster, pour l'instant juste le serveur
sudo k3s kubectl get nodes

# Le token qui va servir à inscrire les agents
sudo cat /var/lib/rancher/k3s/server/node-token

# L'IP de cette VM, à noter précieusement
ip -4 addr show scope global
```

<v-click>

**Copier** le token et l'IP dans un brouillon, puis `exit`

</v-click>



---
layout: section
---

# 5. Étape 3 — Rejoindre les agents

Deux workers, même procédure



---

# Inscrire k3s-agent1

```bash
# Entrer dans la première VM worker
multipass shell k3s-agent1

# Installer k3s en mode agent avec les deux variables clés
curl -sfL https://get.k3s.io | \
  K3S_URL=https://<SERVER_IP>:6443 \
  K3S_TOKEN=<TOKEN> sh -
```

<v-click>

```bash
# Vérifier que le service agent tourne
sudo systemctl status k3s-agent
exit
```

</v-click>



---

# Inscrire k3s-agent2

Même commande, dans l'autre VM :

```bash
multipass shell k3s-agent2

curl -sfL https://get.k3s.io | \
  K3S_URL=https://<SERVER_IP>:6443 \
  K3S_TOKEN=<TOKEN> sh -

sudo systemctl status k3s-agent
exit
```

<v-click>

Sur `k3s-server`, vérifier que les 3 nœuds sont là :

```bash
multipass exec k3s-server -- sudo k3s kubectl get nodes
```

</v-click>



---
layout: section
---

# 6. Étape 4 — kubectl sur le poste hôte

Parler au cluster depuis sa machine



---

# Copier le kubeconfig en local

```bash
# Sur le POSTE HÔTE, pas dans une VM
multipass transfer k3s-server:/etc/rancher/k3s/k3s.yaml ./k3s.yaml
```

<v-click>

Adapter l'adresse du serveur (remplacer `127.0.0.1`) :

```bash
# macOS (BSD sed)
sed -i '' "s/127.0.0.1/<SERVER_IP>/" k3s.yaml

# Linux (GNU sed)
sed -i "s/127.0.0.1/<SERVER_IP>/" k3s.yaml

# Windows Powershell
(Get-Content k3s.yaml) -replace '127\.0\.0\.1', '<SERVER_IP>' | Set-Content k3s.yaml
```

</v-click>



---

# Pointer kubectl vers ce fichier

```bash
# Positionner la variable pour toute la session du terminal
export KUBECONFIG=$PWD/k3s.yaml

# Version Powershell
$env:KUBECONFIG = "$PWD\k3s.yaml"

# Tester la connexion
kubectl get nodes -o wide
```

<v-click>

Résultat attendu : les **3 nœuds en Ready**.

```text
NAME         STATUS   ROLES                  AGE   VERSION
k3s-server   Ready    control-plane,master   8m    v1.31.x
k3s-agent1   Ready    <none>                 4m    v1.31.x
k3s-agent2   Ready    <none>                 2m    v1.31.x
```

</v-click>



---

# Vérifier les pods système

```bash
# -A = tous les namespaces
kubectl get pods -A
```

Sortie attendue dans `kube-system` :

```text
NAMESPACE     NAME                                      STATUS
kube-system   coredns-xxx                               Running
kube-system   traefik-xxx                               Running
kube-system   local-path-provisioner-xxx                Running
kube-system   metrics-server-xxx                        Running
kube-system   svclb-traefik-xxx                         Running
```



---
layout: section
---

# 7. Le point sur ce qu'on a fait

Récap avant de continuer



---

# Correspondance Swarm — Kubernetes

| Notion Swarm | Équivalent Kubernetes | Ce qu'on a fait aujourd'hui |
|---|---|---|
| `docker swarm init` | `k3s server` | Installé sur k3s-server |
| `docker swarm join --token` | `K3S_TOKEN=... sh` | Joué pour les 2 agents |
| Manager | Control plane | Porté par k3s-server |
| Worker | Node (agent) | k3s-agent1 et k3s-agent2 |
| `docker node ls` | `kubectl get nodes` | Commande de validation finale |
| Socket Docker local | API HTTPS 6443 | Parlée via kubeconfig |



---
layout: center
---

# Synthèse

<div class="text-left mx-auto max-w-2xl mt-6">

- Un cluster k3s **3 nœuds** tourne sur vos VMs
- Le **control plane** vit sur `k3s-server`
- Les **workers** sont `k3s-agent1` et `k3s-agent2`
- `kubectl` **sur le poste hôte** parle à l'API
- Les composants système tournent déjà dans `kube-system`
- **Tout est prêt** pour déployer des applications

</div>



---

# Pour aller plus loin

- **Doc k3s officielle** : docs.k3s.io
- **Doc Kubernetes officielle** : kubernetes.io/docs
- **Cheatsheet kubectl** : kubernetes.io/docs/reference/kubectl/quick-reference/
- **Killercoda** : killercoda.com — scénarios en ligne
- **Certifications visées** : CKAD puis CKA
- Dépôt de cours : fourni par le formateur



---
layout: end
---

# Fin du Module 1.1

Pause 10 minutes

Ensuite : Module 1.2 — Architecture et modèle Kubernetes


