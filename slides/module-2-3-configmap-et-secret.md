---
layout: section
---
# Module 2.3

## ConfigMap et Secret

Externaliser la configuration et les mots de passe

<div class="pt-8 text-sm opacity-75">
Formation Kubernetes avec k3s<br>
</div>



---
layout: default
---

# Objectifs pédagogiques

À la fin de ce module, vous saurez :

<v-clicks>

- Créer un <strong>ConfigMap</strong> à partir de littéraux, fichiers ou YAML
- Consommer une config en <strong>variable d'environnement</strong> ou <strong>fichier monté</strong>
- Créer un <strong>Secret</strong> pour des mots de passe
- Comprendre pourquoi un Secret <strong>n'est PAS chiffré</strong> par défaut
- Savoir quand un changement de config est rechargé à chaud
- Citer les outils pour <strong>sécuriser vraiment</strong> les secrets en prod

</v-clicks>



---
layout: default
---

# Prérequis

<v-clicks>

- Le cluster k3s à 3 nœuds est fonctionnel
- Le namespace <code>training</code> comme default context
- Commandes <code>kubectl apply</code>, <code>exec</code>, <code>logs</code> acquises
- Notion de volume Docker : <code>docker run -v</code> (on transpose)
- Base64 : savoir que <code>echo mot | base64</code> encode en texte ASCII

</v-clicks>

<v-click>

<div class="mt-8 p-4 bg-blue-500/10 rounded">
Vérification : <code>kubectl get ns training</code> doit renvoyer
<strong>Active</strong>. Sinon, <code>kubectl create ns training</code>.
</div>

</v-click>



---
layout: section
---

# Partie 1 — Pourquoi externaliser ?

La config dans l'image, ça ne scale pas



---
layout: two-cols-header
---

# Le problème

::left::

**Config hardcodée = enfer**

```yaml
# Deployment prod-fr
args: ["--db=pg-fr.prod", "--lang=fr"]
```

```yaml
# Deployment prod-de
args: ["--db=pg-de.prod", "--lang=de"]
```

```yaml
# Deployment staging
args: ["--db=pg.staging", "--lang=fr"]
```

::right::

**Conséquences**

<v-clicks>

- 3 manifests presque identiques à maintenir
- Changer une valeur = recompiler l'image ?
- Mot de passe en clair dans Git ?
- Impossible de réutiliser une image publique

</v-clicks>



---
layout: default
---

# La solution — externaliser dans Kubernetes

```mermaid
flowchart LR
    subgraph CM["Ressources de config"]
        C["ConfigMap<br>(non sensible)"]
        S["Secret<br>(sensible)"]
    end
    subgraph P["Pod"]
        E["Variable d'env<br>LANG=fr"]
        F["Fichier monté<br>/etc/app/config.yaml"]
    end
    C --> E
    C --> F
    S --> E
    S --> F
```

<v-clicks>

- Une <strong>seule image</strong>, configurée différemment selon l'environnement
- Même mécanisme pour la config normale et les secrets
- Deux modes de consommation : <strong>env var</strong> ou <strong>fichier monté</strong>

</v-clicks>



---
layout: section
---

# Partie 2 — ConfigMap

La configuration non sensible



---
layout: default
---

# Qu'est-ce qu'un ConfigMap ?

<v-clicks>

- Ressource Kubernetes qui stocke des <strong>paires clé/valeur</strong>
- Stocké <strong>en clair</strong> dans etcd (la base du control plane)
- Portée d'un <strong>namespace</strong> (pas partagé entre ns)
- Taille max : <strong>1 Mo</strong> par ConfigMap
- Valeurs : texte ou données binaires
- Pour <strong>toute</strong> configuration non sensible : URL, flags, templates...

</v-clicks>



---
layout: default
---

# Syntaxe d'un ConfigMap — version littéraux

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: app-config
data:
  LOG_LEVEL: "info"
  LANG: "fr"
  MAX_CONNECTIONS: "50"
  API_URL: "https://api.exemple.com/v1"
```

<v-click>

<div class="mt-4 p-3 bg-yellow-500/10 rounded text-sm">
<strong>Attention</strong> : toutes les valeurs sont des <strong>chaînes</strong>.
Même <code>"50"</code> avec des guillemets. Kubernetes refuse les entiers
ou booléens bruts dans <code>data</code>.
</div>

</v-click>



---
layout: default
---

# Syntaxe d'un ConfigMap — version fichier

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: nginx-site
data:
  default.conf: |
    server {
      listen 80;
      location / {
        return 200 "Bonjour depuis la formation k3s !\n";
      }
    }
```

<v-click>

<div class="mt-4 text-sm">
La clé <code>default.conf</code> deviendra un <strong>fichier</strong>
nommé <code>default.conf</code> quand on monte le ConfigMap en volume.
Le <code>|</code> conserve les sauts de ligne.
</div>

</v-click>



---
layout: default
---

# Créer un ConfigMap depuis la CLI

```bash {all|1-2|4-5|7-8|10-11|all}
# À partir de littéraux
kubectl create configmap app-config \
  --from-literal=LANG=fr --from-literal=LOG_LEVEL=info

# À partir d'un fichier
kubectl create configmap nginx-site \
  --from-file=default.conf=./nginx/default.conf

# À partir de tout un répertoire (une clé par fichier)
kubectl create configmap scripts --from-file=./scripts/

# Export en YAML pour archivage
kubectl get cm app-config -o yaml > app-config.yaml
```



---
layout: default
---

# Deux modes de consommation

```mermaid
flowchart LR
    CM["ConfigMap<br>nginx-site"]
    P["Pod nginx"]
    CM -->|Mode 1: env var| E["Processus voit<br>LANG=fr"]
    CM -->|Mode 2: volume| F["Fichier<br>/etc/nginx/<br>default.conf"]
```

<v-clicks>

- <strong>Mode 1 — env var</strong> : l'app lit <code>getenv("LANG")</code>
- <strong>Mode 2 — fichier monté</strong> : l'app lit un fichier de config
- Mode 1 : rechargement <strong>impossible</strong> sans redémarrage
- Mode 2 : rechargement <strong>automatique</strong> (~1 min de délai)

</v-clicks>



---
layout: default
---

# Mode 1 — variables d'environnement

```yaml {all|8-14|16-20|all}
apiVersion: v1
kind: Pod
metadata: { name: app }
spec:
  containers:
    - name: app
      image: busybox
      command: ["sh", "-c", "echo $LANG; echo $LOG_LEVEL; sleep 999"]
      env:
        - name: LANG
          valueFrom:
            configMapKeyRef:
              name: app-config
              key: LANG
      envFrom:
        - configMapRef:
            name: app-config
```



---
layout: default
---

# Mode 2 — fichiers montés (volume)

```yaml {all|9-11|13-17|all}
apiVersion: v1
kind: Pod
metadata: { name: nginx }
spec:
  containers:
    - name: nginx
      image: nginx:1.27-alpine
      ports: [{ containerPort: 80 }]
      volumeMounts:
        - name: site-config
          mountPath: /etc/nginx/conf.d
  volumes:
    - name: site-config
      configMap:
        name: nginx-site
```

<v-click>

<div class="mt-2 text-sm">
Chaque clé du ConfigMap devient un <strong>fichier</strong> dans
<code>/etc/nginx/conf.d/</code>. Le contenu est mis à jour
automatiquement quand le ConfigMap change (délai ~1 min).
</div>

</v-click>



---
layout: default
---

# TP 2.3a — Étape 1 : créer le ConfigMap nginx

Fichier <code>configmap-nginx.yaml</code> :

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: nginx-site
data:
  default.conf: |
    server {
      listen 80;
      location / {
        return 200 "Bonjour depuis la formation k3s !\n";
        add_header Content-Type text/plain;
      }
    }
```

```bash
kubectl apply -f configmap-nginx.yaml
kubectl get cm nginx-site
kubectl describe cm nginx-site
```



---
layout: default
---

# TP 2.3a — Étape 2 : le Deployment configuré

Fichier <code>deploy-nginx-configured.yaml</code> :

```yaml {all|13-15|17-20|all}
apiVersion: apps/v1
kind: Deployment
metadata: { name: nginx-configured }
spec:
  replicas: 2
  selector: { matchLabels: { app: nginx-configured } }
  template:
    metadata: { labels: { app: nginx-configured } }
    spec:
      containers:
        - name: nginx
          image: nginx:1.27-alpine
          ports: [{ containerPort: 80 }]
          volumeMounts:
            - name: site-config
              mountPath: /etc/nginx/conf.d
      volumes:
        - name: site-config
          configMap:
            name: nginx-site
```



---
layout: default
---

# TP 2.3a — Étape 3 : LA démo magique

```bash {all|1-3|5-7|9-11|all}
# Éditer le ConfigMap "à chaud"
kubectl edit cm nginx-site
# Changer le message "Bonjour..." en "Bienvenue !"
# Sauvegarder

# Attendre ~1 min (propagation kubelet)
sleep 60

# Tester à nouveau : le nouveau message apparaît !
kubectl run tmp --rm -it --image=curlimages/curl --restart=Never -- \
  curl nginx-configured
```

<v-click>

<div class="mt-4 p-3 bg-green-500/10 rounded text-sm">
Le message a changé <strong>sans recréer les pods</strong>. Le volume
monté a été mis à jour automatiquement, et nginx recharge sa config
au prochain accès.
</div>

</v-click>

<v-click>

<div class="mt-2 p-3 bg-yellow-500/10 rounded text-sm">
Note : nginx ne relit pas sa config en continu. Ici ça marche parce
que le fichier est lu par nginx au moment du dispatch de la requête
(c'est spécifique à cette image/config simple). Pour vraiment forcer,
<code>kubectl exec</code> puis <code>nginx -s reload</code>.
</div>

</v-click>



---
layout: section
---

# Partie 3 — Secret

Les données sensibles (et leurs limites)



---
layout: default
---

# Secret — jumeau du ConfigMap

<v-clicks>

- Même structure, mêmes modes de consommation
- Valeurs stockées en <strong>base64</strong> dans etcd
- Destiné aux <strong>mots de passe, tokens, certificats</strong>
- Types prédéfinis : <code>Opaque</code>, <code>tls</code>, <code>dockerconfigjson</code>...
- Masqué dans <code>kubectl describe</code> (afficher les valeurs = <code>-o yaml</code>)

</v-clicks>

<v-click>

<div class="mt-4 p-3 bg-red-500/10 rounded text-sm">
<strong>AVERTISSEMENT MAJEUR</strong> : base64 n'est PAS un chiffrement.
C'est un encodage réversible en 2 secondes. Un Secret Kubernetes n'est
<strong>pas sécurisé</strong> par défaut.
</div>

</v-click>



---
layout: default
---

# Types de Secret

| Type | Usage |
|---|---|
| <code>Opaque</code> | Générique, clé/valeur libre (défaut) |
| <code>kubernetes.io/tls</code> | Certificat TLS (<code>tls.crt</code> + <code>tls.key</code>) |
| <code>kubernetes.io/dockerconfigjson</code> | Identifiants registre Docker |
| <code>kubernetes.io/basic-auth</code> | Identifiant + mot de passe HTTP basic |
| <code>kubernetes.io/ssh-auth</code> | Clé privée SSH |
| <code>kubernetes.io/service-account-token</code> | Jeton automatique pour un ServiceAccount |

<v-click>

<div class="mt-4 text-sm">
Les types spéciaux <strong>valident</strong> que les bons champs sont
présents. <code>Opaque</code> pour tout le reste.
</div>

</v-click>



---
layout: default
---

# Syntaxe — stringData vs data

```yaml {all|4-7|9-14|all}
apiVersion: v1
kind: Secret
metadata: { name: postgres-credentials }
type: Opaque
# OPTION 1 : texte clair, K8s encode pour vous
stringData:
  POSTGRES_USER: app
  POSTGRES_PASSWORD: superS3cret
---
# OPTION 2 : vous encodez en base64 à la main
data:
  POSTGRES_USER: YXBw
  POSTGRES_PASSWORD: c3VwZXJTM2NyZXQ=
```

<v-clicks>

- <code>stringData</code> : pour les humains, K8s convertit en base64
- <code>data</code> : pour les données déjà binaires / encodées
- Les deux peuvent coexister (stringData écrase data en cas de conflit)
- <strong>En production</strong> : jamais de mot de passe dans Git !

</v-clicks>



---
layout: default
---

# Consommer un Secret — les mêmes modes

```yaml {all|10-13|15-20|all}
apiVersion: v1
kind: Pod
metadata: { name: app }
spec:
  containers:
    - name: app
      image: postgres:16-alpine
      # Mode 1 : env var depuis UNE clé
      env:
        - name: POSTGRES_PASSWORD
          valueFrom:
            secretKeyRef:
              name: postgres-credentials
              key: POSTGRES_PASSWORD
      # Mode 2 : env vars depuis TOUT le Secret
      envFrom:
        - secretRef:
            name: postgres-credentials
```



---
layout: default
---

# TP 2.3b — Étape 1 : Secret pour Postgres

Fichier <code>secret-postgres.yaml</code> :

```yaml
apiVersion: v1
kind: Secret
metadata: { name: postgres-credentials }
type: Opaque
stringData:
  POSTGRES_USER: app
  POSTGRES_PASSWORD: superS3cret
  POSTGRES_DB: training
```

```bash
kubectl apply -f secret-postgres.yaml
kubectl get secret postgres-credentials

# Voir les valeurs (base64) avec -o yaml
kubectl get secret postgres-credentials -o yaml

# Décoder une valeur
kubectl get secret postgres-credentials \
  -o jsonpath='{.data.POSTGRES_PASSWORD}' | base64 -d
```



---
layout: default
---

# TP 2.3b — Étape 2 : déployer Postgres

Fichier <code>deploy-postgres-simple.yaml</code> :

```yaml {all|14-16|all}
apiVersion: apps/v1
kind: Deployment
metadata: { name: pg }
spec:
  replicas: 1
  selector: { matchLabels: { app: pg } }
  template:
    metadata: { labels: { app: pg } }
    spec:
      containers:
        - name: postgres
          image: postgres:16-alpine
          ports: [{ containerPort: 5432 }]
          envFrom:
            - secretRef:
                name: postgres-credentials
```

```bash
kubectl apply -f deploy-postgres-simple.yaml
kubectl expose deploy pg --port=5432
kubectl exec -it deploy/pg -- psql -U app -d training -c '\l'
```



---
layout: section
---

# Partie 4 — Bonnes pratiques et outils

Aller plus loin que le Secret natif



---
layout: default
---

# Les limites du Secret natif

<v-clicks>

- <strong>Base64 ≠ chiffrement</strong> — c'est juste un encodage
- Stocké en <strong>clair dans etcd</strong> par défaut
- Visible par tout compte ayant droit <code>get secrets</code>
- Difficile à versionner dans Git sans fuite
- Pas de rotation automatique des valeurs
- Pas d'audit intégré (qui a lu quel Secret ?)

</v-clicks>

<v-click>

<div class="mt-4 p-3 bg-yellow-500/10 rounded text-sm">
Des solutions existent pour chacune de ces limites. En prod, on y vient
très vite.
</div>

</v-click>



---
layout: default
---

# Solutions en production

| Outil | Principe | Complexité |
|---|---|---|
| <strong>Encryption at rest</strong> | Chiffre etcd | Faible |
| <strong>Sealed Secrets</strong> | Secret chiffré versionnable | Moyenne |
| <strong>SOPS</strong> | Chiffrement en ligne dans Git | Moyenne |
| <strong>External Secrets</strong> | Sync depuis Vault / AWS / GCP | Moyenne |
| <strong>HashiCorp Vault</strong> | Coffre-fort centralisé | Forte |

<v-click>

<div class="mt-4 text-sm">
<strong>Recommandation</strong> : commencer avec <code>Sealed Secrets</code>
(simple, versionnable) ou <code>External Secrets</code> si vous avez déjà
un Vault / AWS Secrets Manager.
</div>

</v-click>



---
layout: default
---

# Comparaison Swarm vs Kubernetes

| Swarm | Kubernetes | Remarque |
|---|---|---|
| <code>docker config</code> | ConfigMap | Similaire |
| <code>docker secret</code> | Secret | K8s <strong>pas chiffré</strong> par défaut |
| Fichier monté <code>/run/secrets/X</code> | Volume monté | K8s plus flexible |
| Pas de reload auto | Reload auto des volumes | Avantage K8s |
| Chiffrement au repos par défaut | Optionnel | Avantage Swarm ici |

<v-click>

<div class="mt-4 text-sm italic">
Surprise : sur la sécurité des secrets <strong>par défaut</strong>,
Swarm faisait mieux. Kubernetes compense avec l'écosystème (Vault,
Sealed Secrets, etc.).
</div>

</v-click>



---
layout: default
---

# Tableau récapitulatif ConfigMap vs Secret

| Aspect | ConfigMap | Secret |
|---|---|---|
| Usage | Config non sensible | Données sensibles |
| Stockage etcd | Clair | Base64 (pas chiffré) |
| Affichage <code>describe</code> | Valeurs visibles | Valeurs masquées |
| Modes de consommation | env + volume | env + volume |
| Rechargement volume | Auto (~1 min) | Auto (~1 min) |
| Taille max | 1 Mo | 1 Mo |
| Types | N/A | Opaque, tls, docker, ... |
| Clé écriture | <code>data</code> | <code>data</code> + <code>stringData</code> |



---
layout: center
---

# Synthèse du module

<div class="grid grid-cols-2 gap-4 mt-6 text-sm">

<div class="p-3 bg-blue-500/10 rounded">
<strong>ConfigMap</strong><br><br>
Config non sensible.<br>
Clair dans etcd.<br>
Taille max 1 Mo.<br>
Réutilisable entre pods<br>
d'un même namespace.
</div>

<div class="p-3 bg-green-500/10 rounded">
<strong>Secret</strong><br><br>
Données sensibles.<br>
Base64, <strong>pas chiffré</strong>.<br>
Plusieurs types.<br>
Utiliser <code>stringData</code><br>
pour écrire en clair.
</div>

<div class="p-3 bg-yellow-500/10 rounded">
<strong>Deux modes</strong><br><br>
Variables d'environnement<br>
→ figées au démarrage.<br>
Fichiers montés en volume<br>
→ reloadés automatiquement.
</div>

<div class="p-3 bg-red-500/10 rounded">
<strong>Sécurité réelle</strong><br><br>
Encryption at rest d'etcd.<br>
Sealed Secrets ou Vault<br>
pour le versionnement.<br>
RBAC pour les accès.
</div>

</div>



---
layout: default
---

# Pour aller plus loin

<v-clicks>

- Doc officielle ConfigMap :
  <code>kubernetes.io/docs/concepts/configuration/configmap/</code>
- Doc officielle Secret :
  <code>kubernetes.io/docs/concepts/configuration/secret/</code>
- Sealed Secrets (Bitnami) :
  <code>github.com/bitnami-labs/sealed-secrets</code>
- External Secrets Operator :
  <code>external-secrets.io</code>
- Encryption at Rest :
  <code>kubernetes.io/docs/tasks/administer-cluster/encrypt-data/</code>

</v-clicks>

<v-click>

<div class="mt-4 p-3 bg-blue-500/10 rounded text-sm">
<strong>Module suivant (2.4)</strong> : le stockage persistant.
Nos Postgres et apps stateful ont besoin de conserver leurs données
même quand les pods redémarrent. On verra les <strong>PersistentVolume,
PersistentVolumeClaim et StorageClass</strong>.
</div>

</v-click>



---
layout: end
---

# Fin du module 2.3

Questions ?

<div class="mt-8 text-sm opacity-75">
Prochain module : 2.4 — Stockage persistant
</div>


