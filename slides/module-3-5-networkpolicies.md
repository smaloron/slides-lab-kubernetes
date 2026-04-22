---
layout: section
---
# Module 3.5
## NetworkPolicies

Formation CDA — Kubernetes avec k3s



---
layout: default
---

# Objectifs pédagogiques

À la fin de ce module, vous saurez :

<v-clicks>

- Expliquer le modèle réseau par défaut de Kubernetes
- Écrire une `NetworkPolicy` ingress simple
- Combiner sélecteurs `podSelector` et `namespaceSelector`
- Appliquer un pattern **default deny** par namespace
- Distinguer NetworkPolicy et RBAC

</v-clicks>



---
layout: default
---

# Prérequis

Vous maîtrisez déjà :

<v-clicks>

- Les **Pods**, **Deployments** et **Services**
- Les **labels** et **selectors**
- La syntaxe YAML et l'application via `kubectl apply`

</v-clicks>

<br>

<v-click>

Vérifier que le cluster **applique** les NetworkPolicies :

```bash
# k3s >= 1.25 inclut kube-router, qui applique les NetworkPolicies
kubectl get pods -n kube-system | grep -E 'kube-router|calico'

# Test rapide : si aucun contrôleur, le TP fera "à sec"
```

</v-click>



---
layout: section
---

# 1. Le modèle réseau

Par défaut : tout est ouvert



---
layout: default
---

# Modèle K8s par défaut

<v-clicks>

- **Chaque pod** a une IP routable dans le cluster
- **Tous les pods** peuvent communiquer entre eux
- Peu importe le **namespace**, peu importe le **nœud**
- Pas de NAT interne, pas de firewall par défaut
- Une NetworkPolicy restreint ce qui est **entrant** ou **sortant**

</v-clicks>

<br>

<v-click>

```mermaid
flowchart LR
    A[frontend] <-->|ouvert| B[api]
    A <-->|ouvert| C[base de données]
    B <-->|ouvert| C
    D[autre namespace] <-->|ouvert| C
```

</v-click>



---
layout: default
---

# Qu'est-ce qu'une NetworkPolicy ?

<v-clicks>

- Une ressource K8s de type `NetworkPolicy`
- S'applique à un ensemble de pods (`podSelector`)
- Définit des règles **Ingress** (entrées) et **Egress** (sorties)
- Appliquée par le CNI (kube-router, Calico, Cilium...)
- Modèle **additif** : plusieurs policies se cumulent

</v-clicks>



---
layout: default
---

# Anatomie d'une NetworkPolicy

```yaml {all|5-7|8|9-15}
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: db-allow-api-only
  namespace: training
spec:
  podSelector:
    matchLabels: { role: db }
  policyTypes: [Ingress]
  ingress:
    - from:
        - podSelector:
            matchLabels: { role: api }
      ports:
        - protocol: TCP
          port: 5432
```



---
layout: default
---

# Types de sélecteurs dans les règles

| Sélecteur | Usage |
|---|---|
| `podSelector` | Pods avec tel label, dans le **même** namespace |
| `namespaceSelector` | Pods dans tel namespace |
| `podSelector` + `namespaceSelector` | Croisement strict |
| `ipBlock` | Plage d'IP (hors cluster) |

<br>

<v-click>

Exemple avec `ipBlock` :

```yaml
- from:
    - ipBlock:
        cidr: 10.0.0.0/16
        except:
          - 10.0.5.0/24
```

</v-click>



---
layout: default
---

# Le modèle additif

```mermaid {scale: 0.55}
flowchart TD
    A[Paquet réseau<br/>destination: pod P] --> B{P est ciblé par<br/>au moins une policy ?}
    B -->|Non| C[Paquet autorisé]
    B -->|Oui| D{Une policy autorise<br/>cette source ?}
    D -->|Oui| E[Paquet autorisé]
    D -->|Non| F[Paquet bloqué]
```



---
layout: section
---

# 2. TP — Protéger une base de données

~30 min



---
layout: default
---

# TP — Scénario

```mermaid
flowchart LR
    A[api] -->|autorisé| B[db]
    C[stranger] -.->|à bloquer| B
```

<br>

<v-clicks>

- Trois Deployments, chacun avec son label
  - `role: db` — la "base de données" (simulée avec `traefik/whoami`)
  - `role: api` — le client légitime
  - `role: stranger` — un pod tiers qui n'a rien à faire là
- Objectif : `api` peut joindre `db`, `stranger` est bloqué

</v-clicks>



---
layout: default
---

# TP 1 — Déployer les 3 Deployments

`app-net.yaml` :

```yaml
apiVersion: apps/v1
kind: Deployment
metadata: { name: db }
spec:
  replicas: 1
  selector: { matchLabels: { role: db } }
  template:
    metadata: { labels: { role: db } }
    spec:
      containers:
        - name: db
          image: traefik/whoami:v1.10
---
apiVersion: v1
kind: Service
metadata: { name: db }
spec:
  selector: { role: db }
  ports: [{ port: 80 }]
```



---
layout: default
---

# TP 2 — Tester AVANT la policy

```bash
# Depuis api vers db — doit passer
kubectl exec -it deploy/api -- curl -sS --max-time 3 db
```

<v-click>

```
Hostname: db-<pod-id>
IP: 10.42.1.15
...
```

</v-click>

<br>

<v-click>

```bash
# Depuis stranger vers db — passe AUSSI (pas de policy encore)
kubectl exec -it deploy/stranger -- curl -sS --max-time 3 db
```

</v-click>

<v-click>

```
Hostname: db-<pod-id>
...
```

Les deux passent : aucune restriction en place.

</v-click>



---
layout: default
---

# TP 3 — Écrire la policy

`netpol-db.yaml` :

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: db-allow-api-only
  namespace: training
spec:
  podSelector:
    matchLabels: { role: db }
  policyTypes: [Ingress]
  ingress:
    - from:
        - podSelector:
            matchLabels: { role: api }
      ports:
        - protocol: TCP
          port: 80
```

```bash
kubectl apply -f netpol-db.yaml
kubectl get netpol
```



---
layout: default
---

# TP 4 — Tester APRÈS la policy

```bash
# api → db : autorisé
kubectl exec -it deploy/api -- curl -sS --max-time 3 db
```

<v-click>

```
Hostname: db-<pod-id>
...
```

</v-click>

<br>

<v-click>

```bash
# stranger → db : bloqué
kubectl exec -it deploy/stranger -- curl -sS --max-time 3 db
```

</v-click>

<v-click>

```
curl: (28) Connection timed out after 3001 milliseconds
command terminated with exit code 28
```

</v-click>



---
layout: default
---

# Bonus — Contrôler l'Egress

Les NetworkPolicies peuvent aussi limiter les **sorties** :

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata: { name: api-egress-strict }
spec:
  podSelector:
    matchLabels: { role: api }
  policyTypes: [Egress]
  egress:
    - to:
        - podSelector: { matchLabels: { role: db } }
      ports:
        - protocol: TCP
          port: 80
    - to:    # DNS nécessaire
        - namespaceSelector: {}
          podSelector:
            matchLabels: { k8s-app: kube-dns }
      ports:
        - protocol: UDP
          port: 53
```



---
layout: default
---

# Bonus — Pattern "default deny"

Par namespace, bloquer TOUT par défaut :

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: default-deny-all
  namespace: training
spec:
  podSelector: {}
  policyTypes: [Ingress, Egress]
```

<v-clicks>

- `podSelector: {}` = tous les pods du namespace
- Pas de règles = aucune autorisation
- Effet : isolement total du namespace
- À compléter avec des policies d'autorisation ciblées

</v-clicks>



---
layout: default
---

# NetworkPolicy vs RBAC

| Aspect | RBAC | NetworkPolicy |
|---|---|---|
| **Contrôle** | Accès à l'API K8s | Trafic réseau entre pods |
| **Couche** | Logique (HTTP vers API server) | Réseau (IP/TCP/UDP) |
| **Sujet** | Users, SAs, Groups | Pods (via labels) |
| **Exemple** | Créer un Deployment | Joindre le port 5432 |
| **Défense contre** | Actions non autorisées | Mouvement latéral |

<br>

<v-click>

Les deux sont **complémentaires**, pas alternatifs.

</v-click>



---
layout: default
---

# Erreurs fréquentes

<v-clicks>

- Oublier que le CNI doit **appliquer** les policies (Flannel seul ne fait rien)
- Confondre "ingress" (trafic entrant) et ressource Ingress (module 2.2)
- `namespaceSelector` qui cible le mauvais label
- Bloquer l'egress sans autoriser le DNS → tout casse
- Mettre le port du Service au lieu du port du pod
- Cibler les pods par le mauvais label

</v-clicks>



---
layout: default
---

# Bonnes pratiques

<v-clicks>

- Commencer par `default-deny-all` sur les namespaces sensibles
- Autoriser explicitement le DNS (souvent oublié)
- Nommer clairement les policies (verbiage métier)
- Labelliser les namespaces pour les sélecteurs
- Documenter qui-parle-à-qui dans le README
- Tester chaque policy avant et après apply

</v-clicks>



---
layout: center
---

# Synthèse du module

Modèle K8s par défaut : **tout est ouvert**.

<br>

Dès qu'une policy cible un pod : **tout est fermé sauf l'autorisé**.

<br>

Additif : **plusieurs policies cumulent leurs autorisations**.



---
layout: default
---

# Pour aller plus loin

- Documentation officielle — Network Policies
  `kubernetes.io/docs/concepts/services-networking/network-policies/`
- Recettes courantes
  `github.com/ahmetb/kubernetes-network-policy-recipes`
- Calico Documentation (NetworkPolicies avancées)
  `docs.tigera.io/calico/latest/network-policy`
- Cilium (CNI avec policies L7)
  `docs.cilium.io/en/stable/security/policy/`
- Certification CKS — domaine Cluster Hardening & System Hardening



---
layout: end
---

# Fin du Module 3.5 — fin du Jour 3

Demain : Jour 4 — Outillage, debug et exercice final


