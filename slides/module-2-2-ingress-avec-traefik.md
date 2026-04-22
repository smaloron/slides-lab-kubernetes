---
layout: section
---
# Module 2.2

## Ingress avec Traefik

Un point d'entrée HTTP unique pour exposer plusieurs services

<div class="pt-8 text-sm opacity-75">
Formation Kubernetes avec k3s<br>
</div>



---
layout: default
---

# Objectifs pédagogiques

À la fin de ce module, vous saurez :

<v-clicks>

- Distinguer une ressource <strong>Ingress</strong> d'un <strong>Ingress Controller</strong>
- Utiliser Traefik pré-installé dans k3s
- Router le trafic par <strong>path</strong> et par <strong>host</strong>
- Comprendre la différence <code>pathType: Prefix</code> vs <code>Exact</code>
- Utiliser une <strong>IngressClass</strong>
- Savoir où brancher un certificat <strong>TLS</strong>

</v-clicks>



---
layout: default
---

# Prérequis

<v-clicks>

- Le cluster k3s à 3 nœuds est fonctionnel
- Le Deployment <code>whoami</code> avec son Service <strong>ClusterIP</strong>
  du module 2.1
- Accès <code>sudo</code> sur le poste hôte (pour éditer <code>/etc/hosts</code>)
- Compréhension des Services ClusterIP et du DNS interne
- Traefik pré-installé par k3s dans le namespace <code>kube-system</code>

</v-clicks>

<v-click>

<div class="mt-8 p-4 bg-blue-500/10 rounded">
Vérification rapide :<br>
<code>kubectl get pods -n kube-system | grep traefik</code><br>
doit afficher au moins un pod <code>traefik-...</code> en <strong>Running</strong>.
</div>

</v-click>



---
layout: section
---

# Partie 1 — Pourquoi un Ingress ?

Le problème des multi-services HTTP



---
layout: default
---

# Le problème — un LoadBalancer par service

```mermaid
flowchart TB
    U["Utilisateurs"]
    U --> LB1["LB boutique<br>:80"]
    U --> LB2["LB admin<br>:8080"]
    U --> LB3["LB api<br>:9000"]
    U --> LB4["LB blog<br>:3000"]
    LB1 --> S1["Service boutique"]
    LB2 --> S2["Service admin"]
    LB3 --> S3["Service api"]
    LB4 --> S4["Service blog"]
```

<v-clicks>

- <strong>4 services</strong> = 4 IPs externes, 4 ports différents
- Impossible de tout exposer sur le port 80 en k3s
- Coûteux sur un cloud (1 LB cloud = 1 facture)
- Pas de routage par URL, on reste en couche 4

</v-clicks>



---
layout: default
---

# La solution — un routeur HTTP partagé

```mermaid
flowchart TB
    U["Utilisateurs"]
    I["Ingress Controller<br>Traefik :80"]
    S1["Service boutique"]
    S2["Service admin"]
    S3["Service api"]
    S4["Service blog"]
    U --> I
    I -->|"/"| S1
    I -->|"/admin"| S2
    I -->|"/api"| S3
    I -->|"/blog"| S4
```

<v-clicks>

- <strong>Une seule IP</strong>, un seul port 80 (et 443 pour TLS)
- Routage basé sur <strong>l'URL</strong> (path, host)
- Couche 7 : on comprend HTTP, on peut filtrer, réécrire...
- TLS terminé à cet endroit (un seul certificat pour tout)

</v-clicks>



---
layout: default
---

# Ingress ≠ Ingress Controller

<v-clicks>

- <strong>Ingress</strong> : une ressource YAML, les <strong>règles</strong> de routage
- <strong>Ingress Controller</strong> : le <strong>logiciel</strong> qui applique ces règles
- Les deux sont indispensables : règles sans logiciel = rien ne se passe
- Plusieurs implémentations : <strong>Traefik</strong>, NGINX, HAProxy, Istio Gateway...
- k3s embarque Traefik par défaut

</v-clicks>

<v-click>

<div class="mt-4 p-3 bg-red-500/10 rounded text-sm">
<strong>Confusion à éviter</strong> : appliquer un manifest Ingress sur
un cluster SANS Ingress Controller installé ne fait RIEN. Le YAML est
accepté, mais aucun trafic ne passe.
</div>

</v-click>



---
layout: default
---

# Vérifier Traefik dans k3s

```bash {all|1-2|4-5|7-8|all}
# Voir le pod Traefik
kubectl get pods -n kube-system -l app.kubernetes.io/name=traefik

# Voir le Service LoadBalancer de Traefik
kubectl get svc -n kube-system traefik

# Voir l'IngressClass par défaut
kubectl get ingressclass
```

<v-click>

```
NAME      CONTROLLER                      DEFAULT
traefik   traefik.io/ingress-controller   true
```

</v-click>

<v-click>

<div class="mt-2 p-3 bg-blue-500/10 rounded text-sm">
Le Service <code>traefik</code> a un <strong>EXTERNAL-IP</strong>
(les IPs de vos nœuds) et écoute sur <strong>80 et 443</strong>. C'est
lui qui recevra tout le trafic HTTP.
</div>

</v-click>



---
layout: default
---

# L'IngressClass en détail

```yaml
apiVersion: networking.k8s.io/v1
kind: IngressClass
metadata:
  name: traefik
spec:
  controller: traefik.io/ingress-controller
```

<v-clicks>

- Déclare qu'un <strong>contrôleur existe</strong> dans le cluster
- Identifie quelle implémentation l'utilise (<code>spec.controller</code>)
- Référencée dans les Ingress via <code>spec.ingressClassName</code>
- L'IngressClass marquée <code>default</code> est utilisée si non précisé
- Utile quand plusieurs contrôleurs coexistent (Traefik + NGINX)

</v-clicks>



---
layout: section
---

# Partie 2 — Écrire un Ingress

Syntaxe et règles de routage



---
layout: default
---

# Structure d'un manifest Ingress

```yaml {all|1-2|3-4|5-6|7-16|all}
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: whoami-ingress
spec:
  ingressClassName: traefik
  rules:
    - host: whoami.local
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: whoami
                port:
                  number: 80
```



---
layout: default
---

# pathType — les trois modes de matching

| Mode | Exemple | Match |
|---|---|---|
| <code>Prefix</code> | path: <code>/api</code> | /api, /api/, /api/v1, /api/v1/users |
| <code>Exact</code> | path: <code>/api</code> | /api uniquement (pas /api/) |
| <code>ImplementationSpecific</code> | path: <code>/api/*</code> | dépend du contrôleur |

<v-clicks>

- <strong>Prefix</strong> : le plus utilisé, match par préfixe <strong>segment</strong>
- <strong>Exact</strong> : match strict, rarement utile
- <strong>ImplementationSpecific</strong> : laisse le contrôleur décider (évitez)

</v-clicks>

<v-click>

<div class="mt-4 p-3 bg-yellow-500/10 rounded text-sm">
<strong>Attention</strong> : <code>Prefix</code> est segmenté. <code>/api</code>
matche <code>/api/truc</code> mais PAS <code>/apiculture</code>. C'est
un détail important.
</div>

</v-click>



---
layout: default
---

# Routage par host (hostname)

```yaml {all|8,15|all}
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: sites
spec:
  ingressClassName: traefik
  rules:
    - host: blog.local
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service: { name: blog, port: { number: 80 } }
    - host: shop.local
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service: { name: shop, port: { number: 80 } }
```

<v-click>

<div class="mt-2 text-sm">
Deux domaines distincts, deux services différents, <strong>une seule</strong>
entrée Ingress.
</div>

</v-click>



---
layout: default
---

# Routage par path — le cas de notre TP

```mermaid
flowchart LR
    C["curl http://echo.local/a"] --> I["Ingress<br>Traefik"]
    I -->|"path: /a"| SA["Service echo-a"]
    I -->|"path: /b"| SB["Service echo-b"]
    I -->|"path: /c"| SC["Service echo-c"]
    SA --> PA["Pods echo-a"]
    SB --> PB["Pods echo-b"]
    SC --> PC["Pods echo-c"]
```

<v-clicks>

- Un seul host <code>echo.local</code>
- Trois paths : <code>/a</code>, <code>/b</code>, <code>/c</code>
- Chaque path route vers un Service différent
- Le plus spécifique gagne en cas d'ambiguïté

</v-clicks>



---
layout: section
---

# Partie 3 — TP pas à pas

Trois services http-echo derrière un Ingress



---
layout: default
---

# TP — Étape 1 : trois Deployments http-echo

```yaml {all|8,9|10-11|all}
apiVersion: apps/v1
kind: Deployment
metadata: { name: echo-a }
spec:
  replicas: 2
  selector: { matchLabels: { app: echo-a } }
  template:
    metadata: { labels: { app: echo-a } }
    spec:
      containers:
        - name: echo
          image: hashicorp/http-echo:1.0
          args: ["-text=Je suis le service A", "-listen=:5678"]
          ports: [{ containerPort: 5678 }]
---
apiVersion: v1
kind: Service
metadata: { name: echo-a }
spec:
  selector: { app: echo-a }
  ports: [{ port: 80, targetPort: 5678 }]
```



---
layout: default
---

# TP — Étape 1bis : vérifier les 3 services

```bash {all|1-4|6-10|all}
# Vérifier que les 3 Deployments sont Ready
kubectl get deploy -l 'app in (echo-a,echo-b,echo-c)'
kubectl get svc echo-a echo-b echo-c

# Test individuel depuis un pod client
kubectl run tmp --rm -it --image=curlimages/curl --restart=Never -- sh
# Dans le pod :
curl echo-a
curl echo-b
curl echo-c
exit
```

<v-click>

<div class="mt-4 p-3 bg-green-500/10 rounded text-sm">
Les trois commandes <code>curl</code> doivent renvoyer
<strong>trois textes différents</strong> avant d'aller plus loin.
</div>

</v-click>



---
layout: default
---

# TP — Étape 2 : créer l'Ingress

Fichier <code>ingress-echo.yaml</code> :

```yaml {all|7|8|10-18|all}
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: echo-ingress
spec:
  ingressClassName: traefik
  rules:
    - host: echo.local
      http:
        paths:
          - path: /a
            pathType: Prefix
            backend:
              service: { name: echo-a, port: { number: 80 } }
          - path: /b
            pathType: Prefix
            backend:
              service: { name: echo-b, port: { number: 80 } }
          - path: /c
            pathType: Prefix
            backend:
              service: { name: echo-c, port: { number: 80 } }
```



---
layout: default
---

# TP — Étape 3 : configurer <code>/etc/hosts</code>

Sur le poste hôte, trouver une IP de nœud :

```bash
multipass list
# Par exemple 192.168.64.3 pour k3s-server
```

Éditer <code>/etc/hosts</code> (sudo requis) :

```
192.168.64.3   echo.local
```

<v-click>

```bash
# Sur macOS / Linux
sudo vim /etc/hosts
# Ou : echo "192.168.64.3 echo.local" | sudo tee -a /etc/hosts
```

</v-click>

<v-click>

<div class="mt-2 p-3 bg-yellow-500/10 rounded text-sm">
Sur <strong>Windows</strong>, le fichier est
<code>C:\Windows\System32\drivers\etc\hosts</code> (éditeur en admin).
</div>

</v-click>



---
layout: default
---

# TP — Étape 4 : tester le routage

```bash {all|1-3|5-7|9-10|all}
# Les trois paths doivent renvoyer trois textes différents
curl http://echo.local/a
curl http://echo.local/b
curl http://echo.local/c

# Un path qui n'existe pas → 404 renvoyé par Traefik
curl http://echo.local/z
# Avec -v pour voir le code HTTP
curl -v http://echo.local/z

# Sans host → 404 aussi (pas de règle par défaut)
curl http://192.168.64.3/
```

<v-click>

<div class="mt-4 p-3 bg-green-500/10 rounded text-sm">
Les 3 premiers <code>curl</code> doivent renvoyer les textes
<strong>A, B, C</strong>. Les deux derniers doivent renvoyer 404.
</div>

</v-click>



---
layout: default
---

# Point de contrôle — comprendre le flux complet

```mermaid
sequenceDiagram
    participant C as Client<br>(curl)
    participant H as /etc/hosts
    participant T as Traefik<br>(pod)
    participant S as Service<br>echo-a
    participant P as Pod<br>echo-a
    C->>H: Résout echo.local
    H-->>C: 192.168.64.3
    C->>T: GET /a Host: echo.local
    T->>T: Règle: /a → echo-a:80
    T->>S: GET / vers ClusterIP
    S->>P: Route vers un pod
    P-->>C: "Je suis le service A"
```



---
layout: section
---

# Partie 4 — TLS et bonnes pratiques

Mention rapide, démo en fin de module



---
layout: default
---

# TLS — chiffrer en HTTPS

```yaml {all|7-10|all}
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: echo-ingress
spec:
  ingressClassName: traefik
  tls:
    - hosts:
        - echo.local
      secretName: echo-tls
  rules:
    - host: echo.local
      http:
        paths:
          - path: /a
            pathType: Prefix
            backend:
              service: { name: echo-a, port: { number: 80 } }
```

<v-clicks>

- Section <code>tls</code> : liste de hosts et le <code>Secret</code> qui contient le certificat
- Le Secret doit être de <strong>type</strong> <code>kubernetes.io/tls</code>
- Contient <code>tls.crt</code> et <code>tls.key</code>
- En production : géré par <strong>cert-manager</strong> + Let's Encrypt

</v-clicks>



---
layout: default
---

# Bonnes pratiques Ingress

<v-clicks>

- Toujours préciser <code>ingressClassName</code>, jamais se fier au défaut
- Un Ingress par application (pas un gros Ingress monolithique)
- Utiliser <code>pathType: Prefix</code> sauf cas très spécifique
- Mettre en place <strong>cert-manager</strong> pour TLS automatique
- Limiter les règles complexes (réécritures) à l'Ingress, pas aux Pods
- Pour des cas avancés : regarder <strong>Gateway API</strong> (successeur moderne)

</v-clicks>



---
layout: default
---

# Comparaison avec Docker Swarm

| Swarm | Kubernetes | Note |
|---|---|---|
| Traefik en service avec labels | Ingress + Traefik Controller | Plus déclaratif en K8s |
| <code>traefik.http.routers.x.rule=Host...</code> | <code>spec.rules[].host</code> | Rangé dans l'API K8s |
| Certificats via labels ou volume | Secret <code>kubernetes.io/tls</code> | Plus standard en K8s |
| Pas de ressource native | <code>IngressClass</code> | Gestion explicite |

<v-click>

<div class="mt-4 text-sm">
Avantage K8s : la configuration du routage est une <strong>ressource de
première classe</strong>, versionnable, observable, droits d'accès via
RBAC.
</div>

</v-click>



---
layout: center
---

# Synthèse du module

<div class="grid grid-cols-2 gap-4 mt-6 text-sm">

<div class="p-3 bg-blue-500/10 rounded">
<strong>Ingress vs Controller</strong><br><br>
Ingress = les règles (YAML).<br>
Controller = le logiciel qui<br>
les applique (Traefik).<br>
Les deux nécessaires.
</div>

<div class="p-3 bg-green-500/10 rounded">
<strong>Routage</strong><br><br>
Par <code>host</code> (domaines multiples)<br>
Par <code>path</code> (une seule app,<br>
plusieurs URL)<br>
Souvent les deux combinés.
</div>

<div class="p-3 bg-yellow-500/10 rounded">
<strong>pathType</strong><br><br>
<code>Prefix</code> pour 95% des cas.<br>
Match par segment d'URL.<br>
<code>Exact</code> rarement utile.
</div>

<div class="p-3 bg-purple-500/10 rounded">
<strong>TLS</strong><br><br>
Section <code>tls</code> + Secret<br>
de type <code>kubernetes.io/tls</code>.<br>
En prod : <strong>cert-manager</strong><br>
+ Let's Encrypt.
</div>

</div>



---
layout: default
---

# Pour aller plus loin

<v-clicks>

- Documentation officielle Ingress :
  <code>kubernetes.io/docs/concepts/services-networking/ingress/</code>
- Documentation Traefik :
  <code>doc.traefik.io/traefik/kubernetes/kubernetes-ingress/</code>
- cert-manager (TLS automatique) :
  <code>cert-manager.io/docs/</code>
- Gateway API (successeur d'Ingress) :
  <code>gateway-api.sigs.k8s.io/</code>
- Outil : <code>kubectl get ingress -A</code> pour tout voir

</v-clicks>

<v-click>

<div class="mt-4 p-3 bg-blue-500/10 rounded text-sm">
<strong>Module suivant (2.3)</strong> : la configuration des applications.
On verra <strong>ConfigMap</strong> pour les réglages non sensibles et
<strong>Secret</strong> pour les mots de passe et clés d'API.
</div>

</v-click>



---
layout: end
---

# Fin du module 2.2

Questions ?

<div class="mt-8 text-sm opacity-75">
Prochain module : 2.3 — ConfigMap et Secret
</div>


