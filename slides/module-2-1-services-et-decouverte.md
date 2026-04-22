---
layout: section
---
# Module 2.1

## Services et découverte

Donner une adresse stable à des Pods éphémères

<div class="pt-8 text-sm opacity-75">
Formation Kubernetes avec k3s<br>
</div>



---
layout: default
---

# Objectifs pédagogiques

À la fin de ce module, vous saurez :

<v-clicks>

- Expliquer pourquoi une IP de Pod n'est pas utilisable directement
- Créer un Service de type **ClusterIP** et comprendre son rôle
- Utiliser le **DNS interne** pour résoudre un nom de Service
- Exposer un Service à l'extérieur avec **NodePort** et **LoadBalancer**
- Différencier `port`, `targetPort` et `nodePort`
- Savoir ce que fait **ServiceLB** (klipper-lb) dans k3s

</v-clicks>



---
layout: default
---

# Prérequis

Vous devez avoir :

<v-clicks>

- Un cluster k3s à 3 nœuds opérationnel
- Le Deployment <code>whoami</code> du module 1.4 avec 3 répliques
- Un namespace de travail <code>training</code> configuré comme défaut
- Les acquis du module 1.5 : namespaces, labels, selectors
- L'image <code>curlimages/curl</code> accessible (test depuis un pod client)

</v-clicks>

<v-click>

<div class="mt-8 p-4 bg-blue-500/10 rounded">
Vérification avant de commencer :
<br>
<code>kubectl get deploy whoami</code> doit afficher <strong>3/3</strong>
pods prêts.
</div>

</v-click>



---
layout: section
---

# Partie 1 — Pourquoi des Services ?

Le problème des IPs de Pods



---
layout: two-cols-header
---

# Le problème — les Pods sont jetables

::left::

**Un Pod reçoit une IP à sa création**

```bash
kubectl get pods -o wide
# NAME        IP           NODE
# whoami-a    10.42.0.15   k3s-agent1
# whoami-b    10.42.1.23   k3s-agent2
# whoami-c    10.42.2.7    k3s-server
```

::right::

**Mais cette IP est éphémère**

<v-clicks>

- Un Pod qui plante est remplacé → nouvelle IP
- Un scale up/down change la liste des IPs
- Un rolling update recrée tous les Pods
- On ne peut pas câbler une app sur une IP de Pod

</v-clicks>



---
layout: default
---

# La solution — l'abstraction Service

```mermaid
flowchart LR
    C["Client<br>(autre Pod)"] --> S["Service whoami<br>IP: 10.43.1.5<br>stable"]
    S --> P1["Pod whoami-a<br>10.42.0.15"]
    S --> P2["Pod whoami-b<br>10.42.1.23"]
    S --> P3["Pod whoami-c<br>10.42.2.7"]
```

<v-clicks>

- Le Service a une **IP virtuelle fixe** (ClusterIP)
- Il est aussi joignable par un **nom DNS** stable
- Il **sélectionne** les Pods cibles par leurs labels
- Il **répartit la charge** entre les Pods prêts

</v-clicks>



---
layout: default
---

# Les 4 types de Services

| Type | Accessibilité | Cas d'usage |
|---|---|---|
| **ClusterIP** | Interne au cluster | Communication entre Pods (défaut) |
| **NodePort** | Port fixe sur chaque nœud | Accès externe simple (dev/test) |
| **LoadBalancer** | IP externe dédiée | Exposition production |
| **ExternalName** | Alias DNS vers service externe | Abstraction d'un service tiers |

<v-click>

<div class="mt-6 p-3 bg-blue-500/10 rounded text-sm">
Par défaut, un Service est de type <strong>ClusterIP</strong>. Il faut
demander explicitement les autres types via <code>spec.type</code>.
</div>

</v-click>

<v-click>

<div class="mt-2 text-sm italic">
Les 3 premiers sont couramment utilisés. ExternalName est un cas à part
qu'on verra brièvement en fin de module.
</div>

</v-click>



---
layout: section
---

# Partie 2 — ClusterIP

Le Service par défaut, pour les communications internes



---
layout: two-cols-header
---

# ClusterIP en image

::left::

```mermaid
flowchart TB
    subgraph Cluster["Cluster k3s"]
        PC["Pod client"]
        S["Service ClusterIP<br>10.43.1.5"]
        P1["Pod whoami-a"]
        P2["Pod whoami-b"]
        P3["Pod whoami-c"]
    end
    Ext["Utilisateur<br>externe"]
    PC --> S
    S --> P1
    S --> P2
    S --> P3
    Ext -.x.- S
```

::right::

<v-clicks>

- Le Service a une **IP virtuelle** dans le réseau du cluster
- Cette IP n'est **pas routable depuis l'extérieur**
- Seuls les Pods **à l'intérieur** du cluster peuvent l'atteindre
- C'est le **type par défaut** si on ne précise rien

</v-clicks>



---
layout: default
---

# Syntaxe d'un Service ClusterIP

```yaml {all|1-4|5-7|8-11|all}
apiVersion: v1
kind: Service
metadata:
  name: whoami
spec:
  selector:
    app: whoami
  ports:
    - port: 80
      targetPort: 80
```

<v-click>

<div class="mt-4 p-3 bg-yellow-500/10 rounded text-sm">
Aucun <code>type:</code> précisé → ClusterIP par défaut.
Aucun <code>clusterIP:</code> précisé → Kubernetes en attribue un
automatiquement.
</div>

</v-click>



---
layout: default
---

# port vs targetPort — le piège classique

```mermaid
flowchart LR
    C["Client<br>curl whoami:8080"] -->|port: 8080| S["Service whoami"]
    S -->|targetPort: 80| P["Pod<br>écoute sur :80"]
```

<v-clicks>

- <code>port</code> : le port **exposé par le Service**
- <code>targetPort</code> : le port où **le container écoute**
- Le Service fait la **translation** entre les deux
- Pratique pour exposer un service sur un port "propre" (8080, 443...)

</v-clicks>

<v-click>

```yaml
ports:
  - port: 8080        # ce qu'on tape dans curl
    targetPort: 80    # ce que le conteneur whoami écoute
```

</v-click>



---
layout: default
---

# Le DNS interne — CoreDNS

<v-clicks>

- Chaque Service reçoit automatiquement un **nom DNS**
- Format complet (<strong>FQDN</strong>) :
  <code>&lt;service&gt;.&lt;namespace&gt;.svc.cluster.local</code>
- Résolu par <strong>CoreDNS</strong>, installé dans <code>kube-system</code>
- Forme raccourcie utilisable dans le même namespace : juste <code>&lt;service&gt;</code>

</v-clicks>

<v-click>

```bash
# Exemples de noms résolvables depuis un pod
whoami                              # même namespace
whoami.training                     # namespace explicite
whoami.training.svc.cluster.local   # FQDN complet
```

</v-click>

<v-click>

<div class="mt-4 p-3 bg-blue-500/10 rounded text-sm">
<strong>Conséquence pratique</strong> : dans votre code, vous connectez
votre backend à <code>postgres</code> (juste le nom du Service). Pas
d'IP à mettre en config.
</div>

</v-click>



---
layout: default
---

# TP — Étape 1 : créer le Service ClusterIP

Créer le fichier <code>svc-whoami-clusterip.yaml</code> :

```yaml
apiVersion: v1
kind: Service
metadata:
  name: whoami
spec:
  selector:
    app: whoami
  ports:
    - port: 80
      targetPort: 80
```

```bash
kubectl apply -f svc-whoami-clusterip.yaml
kubectl get svc
kubectl get endpoints whoami
kubectl describe svc whoami
```



---
layout: default
---

# TP — Étape 2 : tester depuis un Pod client

```bash {all|1-3|5-9|all}
# Lancer un Pod éphémère avec curl installé
kubectl run tmp --rm -it --image=curlimages/curl \
  --restart=Never -- sh

# Dans le pod (prompt /$)
curl whoami
curl whoami.training
curl whoami.training.svc.cluster.local
# Répéter plusieurs fois : voir le Hostname changer !
exit
```

<v-click>

<div class="mt-4 p-3 bg-green-500/10 rounded text-sm">
À chaque appel, on voit le champ <code>Hostname</code> de la réponse
whoami <strong>changer</strong>. C'est la preuve que le Service répartit
la charge entre les 3 Pods.
</div>

</v-click>



---
layout: default
---

# Endpoints — ce qui se passe sous le capot

```bash
kubectl get endpoints whoami
# NAME     ENDPOINTS                                   AGE
# whoami   10.42.0.15:80,10.42.1.23:80,10.42.2.7:80   5m
```

<v-clicks>

- Les <code>Endpoints</code> sont la liste des <strong>Pods prêts</strong>
- Mis à jour en continu par le contrôleur d'Endpoints
- Un Pod en <code>Not Ready</code> est <strong>retiré</strong> automatiquement
- Depuis K8s 1.21 : <code>EndpointSlices</code> (plus scalable)

</v-clicks>

<v-click>

```bash
# Voir le nouveau format scalable
kubectl get endpointslices -l kubernetes.io/service-name=whoami
```

</v-click>



---
layout: section
---

# Partie 3 — NodePort

Exposer un Service à l'extérieur (simple mais limité)



---
layout: default
---

# NodePort — principe

```mermaid
flowchart TB
    Ext["Client externe<br>(votre poste)"]
    N1["k3s-server<br>:30080"]
    N2["k3s-agent1<br>:30080"]
    N3["k3s-agent2<br>:30080"]
    S["Service NodePort<br>(cluster-wide)"]
    P1["Pod whoami-a"]
    P2["Pod whoami-b"]
    P3["Pod whoami-c"]
    Ext --> N1
    Ext --> N2
    Ext --> N3
    N1 --> S
    N2 --> S
    N3 --> S
    S --> P1
    S --> P2
    S --> P3
```



---
layout: default
---

# Syntaxe NodePort

```yaml {all|6-7|11-12|all}
apiVersion: v1
kind: Service
metadata:
  name: whoami-np
spec:
  type: NodePort
  selector:
    app: whoami
  ports:
    - port: 80
      targetPort: 80
      nodePort: 30080
```

<v-click>

<div class="mt-2 p-3 bg-yellow-500/10 rounded text-sm">
Trois notions de port maintenant :
<br>
<strong>nodePort</strong> (externe, 30000-32767) → <strong>port</strong>
(Service interne) → <strong>targetPort</strong> (Pod)
</div>

</v-click>

<v-click>

<div class="mt-2 text-sm">
Si <code>nodePort</code> est omis, Kubernetes en alloue un
automatiquement dans la plage 30000-32767.
</div>

</v-click>



---
layout: default
---

# TP — Étape 3 : exposer whoami en NodePort

```bash {all|1-4|6-9|11-13|all}
# Créer svc-whoami-nodeport.yaml (voir slide précédente)
kubectl apply -f svc-whoami-nodeport.yaml
kubectl get svc whoami-np
# Voir la colonne PORT(S) : 80:30080/TCP

# Récupérer une IP de nœud depuis le poste hôte
multipass list
# Par exemple IP de k3s-agent1 : 192.168.64.5

# Tester depuis le poste hôte
curl http://192.168.64.5:30080
curl http://<IP_k3s_server>:30080
curl http://<IP_k3s_agent2>:30080
```

<v-click>

<div class="mt-4 p-3 bg-green-500/10 rounded text-sm">
Les trois commandes doivent <strong>toutes</strong> fonctionner, même
sur des nœuds qui n'hébergent pas de pod whoami.
</div>

</v-click>



---
layout: section
---

# Partie 4 — LoadBalancer

L'exposition propre pour la production



---
layout: default
---

# LoadBalancer classique — le modèle cloud

```mermaid
flowchart TB
    U["Utilisateurs<br>Internet"]
    LB["LoadBalancer externe<br>IP publique 52.10.4.1"]
    N1["Nœud 1"]
    N2["Nœud 2"]
    N3["Nœud 3"]
    P["Pods whoami"]
    U --> LB
    LB --> N1
    LB --> N2
    LB --> N3
    N1 --> P
    N2 --> P
    N3 --> P
```

<v-click>

- Sur AWS, GCP, Azure : un vrai load balancer cloud est provisionné
- Sur un cluster on-premise : il faut fournir soi-même cette couche
- En k3s : <strong>ServiceLB (klipper-lb)</strong> fait le job pour nous

</v-click>



---
layout: default
---

# ServiceLB (klipper-lb) — la magie de k3s

<v-clicks>

- Installé <strong>par défaut</strong> dans k3s
- Pour chaque Service <code>LoadBalancer</code>, lance un DaemonSet caché
- Ce DaemonSet écoute le port demandé sur <strong>tous les nœuds</strong>
- L'<code>EXTERNAL-IP</code> du Service liste les IPs des nœuds
- Similaire à NodePort en pratique, mais sur le port de votre choix

</v-clicks>

<v-click>

```bash
# Sous le capot
kubectl get pods -n kube-system -l svccontroller.k3s.cattle.io/svcname=<votre-service>
```

</v-click>

<v-click>

<div class="mt-2 p-3 bg-yellow-500/10 rounded text-sm">
<strong>Limite</strong> : deux Services LoadBalancer ne peuvent pas
écouter sur le même port (80 par exemple), car les nœuds n'ont qu'une
IP chacun. On y revient avec Ingress au module 2.2.
</div>

</v-click>



---
layout: default
---

# TP — Étape 4 : exposer whoami en LoadBalancer

Créer <code>svc-whoami-lb.yaml</code> :

```yaml
apiVersion: v1
kind: Service
metadata:
  name: whoami-lb
spec:
  type: LoadBalancer
  selector:
    app: whoami
  ports:
    - port: 8080
      targetPort: 80
```

```bash
kubectl apply -f svc-whoami-lb.yaml
kubectl get svc whoami-lb
# EXTERNAL-IP doit lister les IPs des nœuds

# Depuis le poste hôte (port 8080 !)
curl http://<IP_NODE>:8080
```



---
layout: section
---

# Partie 5 — ExternalName et récap

Le dernier type, puis vue d'ensemble



---
layout: default
---

# ExternalName — un alias DNS

```yaml
apiVersion: v1
kind: Service
metadata:
  name: db-externe
spec:
  type: ExternalName
  externalName: db.prod.monentreprise.com
```

<v-clicks>

- Ne cible <strong>aucun Pod</strong>
- Pas de selector, pas de ports
- CoreDNS renvoie un <code>CNAME</code> vers l'adresse externe
- Utile pour <strong>abstraire</strong> une dépendance hors cluster
- Permet de changer la cible sans toucher au code des apps

</v-clicks>



---
layout: default
---

# Tableau récapitulatif des 4 types

| Type | Accès | IP virtuelle | Port | Cas d'usage |
|---|---|---|---|---|
| **ClusterIP** | Interne | Oui | Libre | Défaut, communication intra-cluster |
| **NodePort** | Interne + externe | Oui | 30000-32767 | Dev, tests rapides |
| **LoadBalancer** | Interne + externe | Oui | Libre | Production, exposition publique |
| **ExternalName** | N/A | Non | N/A | Alias vers service externe |

<v-click>

<div class="mt-6 text-sm italic text-center">
En k3s, <code>LoadBalancer</code> reste utilisable même sans cloud,
grâce à ServiceLB.
</div>

</v-click>



---
layout: default
---

# Comparaison avec Docker Swarm

| Swarm | Kubernetes | Note |
|---|---|---|
| Nom de service dans overlay | ClusterIP + DNS interne | Plus explicite en K8s |
| Routing mesh (tous ports sur tous nœuds) | NodePort / LoadBalancer | Doit être demandé explicitement |
| <code>docker service ls</code> | <code>kubectl get svc</code> | Syntaxe similaire |
| Pas d'équivalent direct | ExternalName | Spécifique à K8s |
| Load-balancing L4 automatique | Load-balancing L4 par kube-proxy | Similaire |

<v-click>

<div class="mt-4 text-sm">
La grande différence : en Kubernetes, l'exposition est <strong>une
décision explicite</strong>. Pas de routing mesh qui ouvre tout par
défaut.
</div>

</v-click>



---
layout: center
---

# Synthèse du module

<div class="grid grid-cols-2 gap-4 mt-6 text-sm">

<div class="p-3 bg-blue-500/10 rounded">
<strong>Problème résolu</strong><br><br>
Les IPs de Pods sont éphémères.<br>
Le Service donne une IP stable et<br>
un nom DNS qui ne changent pas.
</div>

<div class="p-3 bg-green-500/10 rounded">
<strong>Ciblage</strong><br><br>
Le Service trouve ses Pods via<br>
les labels (selector).<br>
La liste est tenue à jour dans<br>
les Endpoints.
</div>

<div class="p-3 bg-yellow-500/10 rounded">
<strong>Trois ports à ne pas confondre</strong><br><br>
<code>port</code> : exposé par le Service<br>
<code>targetPort</code> : du conteneur<br>
<code>nodePort</code> : sur les nœuds (NodePort/LB)
</div>

<div class="p-3 bg-purple-500/10 rounded">
<strong>Quatre types de Services</strong><br><br>
ClusterIP (défaut), NodePort,<br>
LoadBalancer, ExternalName.<br>
En k3s, ServiceLB rend<br>
LoadBalancer utilisable en local.
</div>

</div>



---
layout: default
---

# Pour aller plus loin

<v-clicks>

- Documentation officielle des Services :
  <code>kubernetes.io/docs/concepts/services-networking/service/</code>
- DNS interne Kubernetes :
  <code>kubernetes.io/docs/concepts/services-networking/dns-pod-service/</code>
- k3s ServiceLB :
  <code>docs.k3s.io/networking/networking-services</code>
- Exercices Killercoda sur les Services :
  <code>killercoda.com/</code> (chercher "Kubernetes Services")
- Commande utile : <code>kubectl explain service.spec</code>

</v-clicks>

<v-click>

<div class="mt-4 p-3 bg-blue-500/10 rounded text-sm">
<strong>Au module suivant (2.2)</strong> : on va router plusieurs services
derrière une <strong>seule URL</strong> avec Ingress. Fini les IPs à
retenir, on travaille avec des vrais noms de domaine.
</div>

</v-click>



---
layout: end
---

# Fin du module 2.1

Questions ?

<div class="mt-8 text-sm opacity-75">
Prochain module : 2.2 — Ingress avec Traefik
</div>


