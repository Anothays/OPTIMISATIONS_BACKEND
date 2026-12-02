# Déploiement Kubernetes de l'application Sakila

## équipe : Tristan Renard & Jérémy Sananikone 

## Objectif du TP : déployer l'application SakilaSpringBootMVC dans un cluster Kubernetes

### Objectifs pédagogiques
- Se familiariser avec l'environnement Kubernetes : comment créer, configurer et requêter un cluster avec le client kubectl
- Se familiariser avec les principales ressources natives de Kubernetes : Deployment, Services, ConfigMaps, Secret
- Obtenir quelques réflexes sur la manière de configurer, de diagnostiquer, de déployer avec Kubernetes

### Le fil conducteur

La démarche a suivi une progression naturelle, que reflète l'ordre des sections :

| Étape | Question | Sections |
|---|---|---|
| 1. Comprendre l'existant | Que fait docker-compose pour nous, souvent sans qu'on le voie ? | [1](#1-le-point-de-départ--létat-de-lapplication-avant-le-déploiement-vers-kubernetes) |
| 2. Comprendre la cible | Comment fonctionne un cluster Kubernetes ? | [2](#2-le-fonctionnement-global-de-kubernetes) |
| 3. Disposer d'un cluster | Comment obtenir un cluster sur son poste ? | [3](#3-choix-de-lenvironnement--kind) |
| 4. Traduire | Quel objet Kubernetes remplace chaque notion de compose ? | [4](#4-les-ressources-kubernetes-utilisées), [5](#5-exposition-des-applicatifs), [6](#6-gestion-de-la-configuration) |
| 5. Organiser | Comment ranger et outiller les manifestes ? | [7](#7-organisation-des-fichiers), [8](#8-kustomize) |
| 6. Rendre reproductible | Comment quelqu'un d'autre peut-il redéployer le projet ? | [9](#9-déployer-en-local), [10](#10-utiliser-ses-propres-images-docker) |
| 7. Prendre du recul | Qu'avons-nous simplifié, et qu'avons-nous appris ? | [11](#11-limites-et-pistes-damélioration), [12](#12-bilan--notions-et-compétences-acquises) |

## Sommaire

1. [Le point de départ : l'état de l'application avant le déploiement vers Kubernetes](#1-le-point-de-départ--létat-de-lapplication-avant-le-déploiement-vers-kubernetes)
2. [Le fonctionnement global de Kubernetes](#2-le-fonctionnement-global-de-kubernetes)
3. [Choix de l'environnement : kind](#3-choix-de-lenvironnement--kind)
4. [Les ressources Kubernetes utilisées](#4-les-ressources-kubernetes-utilisées)
5. [Exposition des applicatifs](#5-exposition-des-applicatifs)
6. [Gestion de la configuration](#6-gestion-de-la-configuration)
7. [Organisation des fichiers](#7-organisation-des-fichiers)
8. [Kustomize](#8-kustomize)
9. [Déployer en local](#9-déployer-en-local)
10. [Utiliser ses propres images Docker](#10-utiliser-ses-propres-images-docker)
11. [Limites et pistes d'amélioration](#11-limites-et-pistes-damélioration)
12. [Bilan : notions et compétences acquises](#12-bilan--notions-et-compétences-acquises)
13. [Usage de l'IA](#13-usage-de-lia)
14. [Références](#14-références)

---

## 1. Le point de départ : l'état de l'application avant le déploiement vers kubernetes

**La question de départ.** Avant de migrer, il faut savoir précisément *ce que l'on migre*. Notre docker-compose décrit 5 services. Chacun d'eux doit être migré au sein d'une/plusieurs ressource(s) dans Kubernetes.

Le projet est initialement lancé avec [`docker-compose.yaml`](docker-compose.yaml) : **5 services** et **2 volumes nommés**.

| Service | Image | Rôle | Port |
|---|---|---|---|
| `db` | construite depuis `dockerfiles/Dockerfile` (MySQL 8.4 + données Sakila) | Base de données | 3306 |
| `api` | construite depuis `dockerfiles/Dockerfile.api` (Spring Boot, Java 21) | API REST, expose `/actuator/prometheus` | 8080 |
| `prometheus` | `prom/prometheus:v2.53.0` | Collecte des métriques de l'API, évaluation des alertes | 9090 |
| `grafana` | `grafana/grafana:11.1.0` | Visualisation (dashboards JVM / KPI) | 3000 |
| `alertmanager` | `prom/alertmanager:v0.28.1` | Routage des alertes vers Discord | 9093 |

| Volume | Utilisé par | Contenu |
|---|---|---|
| `mysql-data` | `db` | Données MySQL (`/var/lib/mysql`) |
| `grafana-data` | `grafana` | Base interne de Grafana (`/var/lib/grafana`) |

En relisant le fichier, on constate que docker-compose ne se contente pas de lancer des conteneurs. Il gère aussi :
- la **construction** des images (`build:`) ;
- l'**ordre de démarrage** et la santé des conteneurs (`depends_on` + `healthcheck`) ;
- la **résolution des noms** : l'API joint la base simplement par le nom `db` ;
- la **configuration** via des variables d'environnement et des fichiers montés depuis le disque (`./prometheus/config.yml`, `./grafana/provisioning`…) ;
- le **stockage persistant** via les volumes nommés ;
- l'**exposition** des ports sur `localhost`.

```mermaid
flowchart LR
    user((Navigateur)) --> api & grafana & prometheus & alertmanager
    api -->|JDBC| db[(db<br/>MySQL)]
    prometheus -->|scrape /actuator/prometheus| api
    prometheus -->|alertes| alertmanager
    alertmanager -->|webhook| discord([Discord])
    grafana -->|PromQL| prometheus
```

L'objectif est de reproduire **le même comportement** sur Kubernetes, en traduisant chacune de ces notions dans son équivalent natif.

> **Ce qu'on retient** : migrer, ce n'est pas « faire tourner les mêmes conteneurs ailleurs ». C'est **retrouver un équivalent à chaque responsabilité** que docker-compose assurait : construction, démarrage, ordre, santé, réseau, configuration, stockage, exposition. Cette liste sert de fil conducteur aux sections suivantes.

---

## 2. Le fonctionnement global de Kubernetes

**La question de départ.** Avec docker-compose, une commande lance directement des conteneurs sur la machine. Avec Kubernetes, `kubectl` ne lance rien lui-même : il envoie des demandes à un cluster. Pour comprendre ce que deviennent nos manifestes une fois envoyés, il faut savoir **qui fait quoi** dans ce cluster.

Un cluster Kubernetes est composé de deux types de machines ([documentation : Cluster Architecture](https://kubernetes.io/docs/concepts/architecture/)).

**Le control plane** est le « cerveau » du cluster. Il prend les décisions et stocke l'état désiré.

| Composant | Rôle |
|---|---|
| `kube-apiserver` | Point d'entrée unique : c'est lui que le client `kubectl` interroge |
| `etcd` | Base clé/valeur qui stocke tout l'état du cluster |
| `kube-scheduler` | Choisit sur quel nœud placer chaque Pod |
| `kube-controller-manager` | Boucles de contrôle qui rapprochent l'état réel de l'état désiré (ex. recréer un Pod disparu) |

**Les nœuds (nodes)** sont les machines qui exécutent les Pods.

| Composant | Rôle |
|---|---|
| `kubelet` | Agent qui démarre les conteneurs des Pods assignés au nœud et surveille leur santé |
| `kube-proxy` | Implémente le réseau des Services (routage vers les Pods) |
| Container runtime | Exécute réellement les conteneurs (containerd) |

```mermaid
flowchart TB
    kubectl([kubectl]) --> api
    subgraph cp[Control plane]
        api[kube-apiserver] <--> etcd[(etcd)]
        sched[kube-scheduler] --> api
        cm[controller-manager] --> api
    end
    subgraph node[Node]
        kubelet --> runtime[containerd] --> pods[Pods]
        proxy[kube-proxy]
    end
    api <--> kubelet
```

### Ce qui se passe quand on applique un manifeste

Suivre le trajet d'une demande permet de voir comment ces composants collaborent. Par exemple, pour « je veux 2 réplicas de l'API » :

1. `kubectl` envoie le Deployment à l'**API server**, qui l'enregistre dans **etcd**.
2. Le **controller-manager** constate qu'il manque 2 Pods et crée leur description (via un ReplicaSet).
3. Le **scheduler** choisit un nœud pour chacun de ces Pods.
4. Le **kubelet** du nœud voit qu'un Pod lui est attribué et demande à **containerd** d'en démarrer les conteneurs.
5. **kube-proxy** met à jour le routage pour que le Service de l'API envoie du trafic vers ces nouveaux Pods.

Aucun de ces composants ne reçoit d'ordre direct : chacun **observe** l'état stocké dans l'API server et agit pour le faire évoluer.

> **Principe fondamental : le modèle déclaratif.** On ne dit pas à Kubernetes *quoi faire* (« démarre ce conteneur »), mais *ce que l'on veut obtenir* (« je veux 2 réplicas de l'API »). Les contrôleurs se chargent ensuite en permanence de converger vers cet état. Voir [Objects In Kubernetes](https://kubernetes.io/docs/concepts/overview/working-with-objects/) et [Declarative Management](https://kubernetes.io/docs/tasks/manage-kubernetes-objects/declarative-config/).

Référence complète : [Kubernetes Components](https://kubernetes.io/docs/concepts/overview/components/).

> **Ce qu'on retient** : on ne dialogue qu'avec l'API server ; on **décrit un état**, et des boucles de contrôle le réalisent puis le maintiennent. Ce principe explique plusieurs comportements rencontrés plus loin : un Pod supprimé est recréé ([section 4](#4-les-ressources-kubernetes-utilisées)), l'ordre des fichiers importe peu ([section 7](#7-organisation-des-fichiers)), et une modification de configuration peut déclencher un redéploiement ([section 8](#8-kustomize)).

---

## 3. Choix de l'environnement : kind

**La question de départ.** Pour expérimenter, il faut un cluster. Comment en obtenir un sur un poste de développeur, sans infrastructure dédiée, et pouvoir le recréer facilement ?

### Ce qu'est kind

[kind](https://kind.sigs.k8s.io/) (*Kubernetes IN Docker*) fait tourner chaque **nœud Kubernetes dans un conteneur Docker**. Un cluster complet (control plane + nœud) démarre en moins d'une minute sur un poste de développeur.

```mermaid
flowchart LR
    subgraph host[Poste Windows - Docker Desktop]
        subgraph kindnode["Conteneur Docker 'sakila-control-plane'"]
            cp[Control plane] --- k[kubelet + containerd]
            k --> p1[Pod api] & p2[Pod db] & p3[Pod grafana] & p4[...]
        end
    end
    browser((Navigateur)) -->|localhost:30030| kindnode
```

On retrouve dans ce conteneur tous les composants vus en [section 2](#2-le-fonctionnement-global-de-kubernetes) : le nœud kind est à la fois control plane et nœud d'exécution.

### Pourquoi kind

| Critère | Justification |
|---|---|
| **Objectif du projet** | Expérimenter le déploiement en local : pas besoin d'un cluster de production |
| **Prérequis minimal** | Docker Desktop seulement, déjà utilisé pour docker-compose |
| **Jetable et reproductible** | `kind delete cluster` puis `kind create cluster` : on repart d'un état propre en quelques secondes |
| **Configuration déclarative** | Le cluster lui-même est décrit dans un fichier versionné ([`kubernetes/clusters/kind.yaml`](kubernetes/clusters/kind.yaml)) |
| **Kubernetes « conforme »** | kind est un projet officiel du SIG Testing. Il utilise **kubeadm** en interne et sert à tester Kubernetes lui-même ([documentation kind](https://kind.sigs.k8s.io/docs/design/initial/)) |

### Alternatives envisagées

Plusieurs outils ont été comparés avant de retenir kind. La page [Install Tools](https://kubernetes.io/docs/tasks/tools/) de la documentation Kubernetes présente notamment kind, minikube et kubeadm.

| Solution | Pourquoi elle n'a pas été retenue |
|---|---|
| **[kubeadm](https://kubernetes.io/docs/setup/production-environment/tools/kubeadm/create-cluster-kubeadm/)** | C'est l'outil officiel pour amorcer un « vrai » cluster sur des machines (VM ou bare-metal). Il impose de préparer plusieurs machines Linux, d'installer un container runtime et un plugin réseau (CNI), et de gérer les certificats et les mises à jour. C'est intéressant pour comprendre la mise en place d'un cluster de production, mais disproportionné pour une expérimentation locale. kind utilise d'ailleurs kubeadm sous le capot, sans cette complexité. |
| **[minikube](https://minikube.sigs.k8s.io/)** | Équivalent fonctionnel, mais plus lourd (souvent une VM) et moins orienté « cluster jetable décrit en fichier ». |
| **Kubernetes de Docker Desktop** | Un seul cluster, non configurable par fichier et difficile à recréer proprement. |
| **[k3d](https://k3d.io/) / k3s** | Distribution allégée (k3s) : très bien, mais elle s'écarte de Kubernetes « vanilla » (composants remplacés). |

### La configuration du cluster

```yaml
# kubernetes/clusters/kind.yaml
kind: Cluster
apiVersion: kind.x-k8s.io/v1alpha4
name: sakila
nodes:
  - role: control-plane
    extraPortMappings:
      - containerPort: 30080 # API Sakila
        hostPort: 30080
      # ... 30030 (Grafana), 30090 (Prometheus), 30093 (Alertmanager)
```

- **Un seul nœud** (`control-plane`), qui exécute aussi les Pods applicatifs : c'est suffisant pour 5 services en local.
- **`extraPortMappings`** : c'est la première particularité de kind que l'on a dû comprendre. Le nœud étant un conteneur Docker, ses ports ne nous sont pas accessibles par défaut. Ce mapping publie les NodePorts sur `localhost` ([documentation : Extra Port Mappings](https://kind.sigs.k8s.io/docs/user/configuration/#extra-port-mappings)). Voir la [section 5](#5-exposition-des-applicatifs).

> Ce fichier est lu par **`kind`**, pas par `kubectl` : ce n'est pas une ressource Kubernetes. Il est donc volontairement exclu de Kustomize.

> **Ce qu'on retient** : kind fournit un **vrai Kubernetes** dans un simple conteneur. Le cluster se décrit lui-même dans un fichier versionné, ce qui le rend jetable et reproductible. Contrepartie : le nœud étant un conteneur, il ajoute une couche réseau entre le poste et le cluster, qu'il faudra traverser pour exposer les applications.

---

## 4. Les ressources Kubernetes utilisées

**La question de départ.** Comment traduire chaque bloc de `docker-compose.yaml` en objets Kubernetes ? On a commencé par dresser une table de correspondance, puis étudié chaque ressource : le **problème** qu'elle résout, puis son **usage** dans le projet.

### Correspondance docker-compose → Kubernetes

| Notion docker-compose | Équivalent Kubernetes |
|---|---|
| `services.<nom>` (le conteneur) | **Deployment** → Pod(s) |
| Nom DNS du service (`db`, `api`) | **Service** |
| `ports: "8080:8080"` | **Service** de type `NodePort` (+ `extraPortMappings` kind) |
| `environment:` | `env` dans le Deployment, ou **Secret** / **ConfigMap** |
| Fichier monté (`./prometheus/config.yml:/etc/...`) | **ConfigMap** (ou **Secret**) monté en volume |
| Volume nommé (`mysql-data`) | **PersistentVolumeClaim** |
| `healthcheck` | `readinessProbe` / `livenessProbe` |
| `depends_on: condition: service_healthy` | Pas d'équivalent direct : **initContainer** + probes |
| `build:` | Image **pré-construite et publiée** sur un registry |
| Isolation du projet compose | **Namespace** `sakila` |

Cette table révèle une première différence de conception : là où compose regroupe tout dans un bloc `services.<nom>`, Kubernetes **découpe les responsabilités** en objets distincts (exécution, réseau, configuration, stockage). Les sous-sections suivantes les parcourent un par un.

### Namespace

**Le problème.** Un cluster est partagé : il contient déjà des composants système, et pourrait héberger d'autres projets. Comment regrouper nos ressources pour les manipuler ensemble ?

Un [Namespace](https://kubernetes.io/docs/concepts/overview/working-with-objects/namespaces/) isole un groupe de ressources dans le cluster.

Toutes les ressources du projet vivent dans le namespace **`sakila`**. On peut ainsi tout lister (`kubectl -n sakila get all`) ou tout supprimer d'un coup, sans interférer avec les composants système (`kube-system`).

### Deployment (et Pod)

**Le problème.** Avec compose, on lance des conteneurs. Mais qui les relance s'ils s'arrêtent, qui en fait tourner plusieurs copies, qui gère le passage à une nouvelle version ?

Le [Pod](https://kubernetes.io/docs/concepts/workloads/pods/) est la plus petite unité déployable : un ou plusieurs conteneurs partageant le réseau et les volumes. On ne crée jamais de Pod directement. On passe par un [Deployment](https://kubernetes.io/docs/concepts/workloads/controllers/deployment/), qui :
- maintient le **nombre de réplicas** demandé (un Pod qui meurt est recréé) ;
- gère les **mises à jour** (nouvelle image, nouvelle config) par rolling update.

C'est le modèle déclaratif de la [section 2](#2-le-fonctionnement-global-de-kubernetes) appliqué : on déclare « 2 réplicas », et le contrôleur maintient cet état.

Les 5 services sont chacun un Deployment. Les choix notables :

| Deployment | Choix | Justification |
|---|---|---|
| `api` | `replicas: 2` | L'API est **sans état** : on peut la multiplier, et le Service répartit la charge entre les réplicas. Cela permet aussi de tester un comportement plus proche de la production. |
| `db`, `grafana` | `strategy: Recreate` | Ces applications écrivent sur un volume persistant. Avec la stratégie par défaut (`RollingUpdate`), l'ancien et le nouveau Pod coexisteraient un instant sur les **mêmes fichiers** (MySQL, base SQLite de Grafana), avec un risque de corruption. `Recreate` arrête l'ancien Pod avant de démarrer le nouveau ([documentation : Strategy](https://kubernetes.io/docs/concepts/workloads/controllers/deployment/#strategy)). |
| `db`, `api` | Images `anothay/sakila-mysql:0.0.1`, `anothay/sakila-api:0.0.2` | Kubernetes ne construit pas d'images (pas d'équivalent à `build:`). Les images construites depuis `dockerfiles/` sont donc **publiées sur Docker Hub** avec un tag versionné, et le cluster les télécharge (voir [section 10](#10-utiliser-ses-propres-images-docker)). |
| Tous | `imagePullPolicy: IfNotPresent` + tag versionné | L'image n'est retéléchargée que si elle est absente du nœud. Un tag figé (pas de `latest`) garantit que l'on déploie toujours la même version ([documentation : Images](https://kubernetes.io/docs/concepts/containers/images/#image-pull-policy)). |
| Tous | `resources.requests` / `limits` | Les `requests` servent au scheduler pour placer le Pod. Les `limits` plafonnent la consommation et empêchent un conteneur d'affamer les autres ([documentation : Resource Management](https://kubernetes.io/docs/concepts/configuration/manage-resources-containers/)). |
| `api` | `JAVA_TOOL_OPTIONS=-XX:MaxRAMPercentage=75` | La JVM dimensionne son heap à 75 % de la **limite mémoire du conteneur** (768 Mi), ce qui évite un arrêt par `OOMKilled`. |

**Remplacer `depends_on` et `healthcheck`**

En cherchant l'équivalent de `depends_on`, on découvre que Kubernetes **n'a pas de notion d'ordre de démarrage** entre Deployments. C'est une vraie différence de philosophie : chaque Pod doit savoir attendre ses dépendances lui-même. On combine deux mécanismes :

- **[initContainer](https://kubernetes.io/docs/concepts/workloads/pods/init-containers/)** `wait-for-db` dans le Pod `api` : un conteneur `busybox` boucle sur `nc -z db 3306` et bloque le démarrage de l'API tant que MySQL n'écoute pas.
- **[Probes](https://kubernetes.io/docs/concepts/configuration/liveness-readiness-startup-probes/)** :
  - `readinessProbe` : le Pod ne reçoit du trafic via le Service que lorsqu'il est prêt (ex. `/actuator/health` pour l'API, une requête SQL pour la DB, reprise du healthcheck compose) ;
  - `livenessProbe` (API) : si l'API ne répond plus, le kubelet redémarre le conteneur.

### Service

**Le problème.** Les Pods sont éphémères : à chaque recréation, leur IP change. Avec 2 réplicas de l'API, il y a en plus deux adresses. Comment les autres composants peuvent-ils les joindre de façon fiable ?

Un [Service](https://kubernetes.io/docs/concepts/services-networking/service/) fournit un **point d'accès stable** (nom DNS + IP virtuelle) et répartit le trafic entre les Pods sélectionnés par **label** (`selector: app: api`). Les labels sont le lien entre objets : le Service ne connaît pas le Deployment, il cible simplement tous les Pods qui portent l'étiquette `app: api`.

Grâce au [DNS interne](https://kubernetes.io/docs/concepts/services-networking/dns-pod-service/), un Pod joint un Service par son nom, exactement comme avec docker-compose :
- l'API se connecte à `jdbc:mysql://db:3306/sakila` ;
- Prometheus scrape `sakila-api:8080`.

| Service | Type | Port | NodePort | Pourquoi ce type |
|---|---|---|---|---|
| `db` | `ClusterIP` | 3306 | — | Accès **interne uniquement** : la base n'a pas à être exposée hors du cluster |
| `sakila-api` | `NodePort` | 8080 | 30080 | Accessible depuis le navigateur |
| `grafana` | `NodePort` | 3000 | 30030 | idem |
| `prometheus` | `NodePort` | 9090 | 30090 | idem |
| `alertmanager` | `NodePort` | 9093 | 30093 | idem |

Le choix du type `NodePort` est détaillé en [section 5](#5-exposition-des-applicatifs).

### ConfigMap

**Le problème.** Avec compose, les fichiers de configuration sont montés depuis le disque du poste. Un Pod, lui, tourne sur un nœud qui n'a pas accès à ce disque. Où stocker la configuration ?

Une [ConfigMap](https://kubernetes.io/docs/concepts/configuration/configmap/) stocke de la **configuration non sensible** sous forme de paires clé/valeur, directement **dans le cluster**. Elle est consommée en variables d'environnement ou, comme ici, **montée en fichiers** dans le conteneur.

| ConfigMap | Contenu | Monté dans |
|---|---|---|
| `prometheus-config` | `prometheus.yml`, `rules.yml` | `/etc/prometheus` |
| `grafana-datasources` | Datasource Prometheus | `/etc/grafana/provisioning/datasources` |
| `grafana-dashboards-provider` | Déclaration du dossier de dashboards | `/etc/grafana/provisioning/dashboards` |
| `grafana-dashboards` | Dashboards JSON (**générée par Kustomize**, voir [section 8](#8-kustomize)) | `/etc/grafana/dashboards` |

### Secret

**Le problème.** Une partie de la configuration est sensible (mots de passe, jetons). Doit-elle être traitée comme le reste ?

Un [Secret](https://kubernetes.io/docs/concepts/configuration/secret/) fonctionne comme une ConfigMap, mais il est destiné aux **données sensibles**. Kubernetes peut le chiffrer au repos dans etcd, en restreindre l'accès via RBAC, et ne le distribue qu'aux nœuds qui en ont besoin.

| Secret | Contenu | Consommation |
|---|---|---|
| `grafana-admin` | Identifiants admin Grafana | Variables d'environnement (`envFrom.secretRef`) |
| `alertmanager-config` | `alertmanager.yml`, qui contient l'URL du webhook Discord (un jeton) | Monté en fichier dans `/etc/alertmanager` |

> La config Alertmanager est un **Secret** et non une ConfigMap, car l'URL du webhook Discord est un identifiant : quiconque la possède peut poster dans le canal.

Attention : un Secret est seulement **encodé** en base64, pas chiffré. Le versionner dans Git expose donc son contenu (voir [section 11](#11-limites-et-pistes-damélioration)).

### PersistentVolumeClaim

**Le problème.** Le système de fichiers d'un conteneur disparaît avec lui. Comment conserver les données MySQL et Grafana quand un Pod est recréé ?

Un [PersistentVolumeClaim](https://kubernetes.io/docs/concepts/storage/persistent-volumes/) (PVC) est une **demande de stockage** (« je veux 2 Gi en lecture/écriture »). Le cluster y répond en provisionnant dynamiquement un PersistentVolume via une [StorageClass](https://kubernetes.io/docs/concepts/storage/storage-classes/). Dans kind, la StorageClass par défaut (`standard`) s'appuie sur *local-path-provisioner* et stocke les données dans le conteneur du nœud.

| PVC | Taille | Mode d'accès | Équivalent compose |
|---|---|---|---|
| `mysql-data` | 2 Gi | `ReadWriteOnce` | volume `mysql-data` |
| `grafana-data` | 1 Gi | `ReadWriteOnce` | volume `grafana-data` |

`ReadWriteOnce` signifie que le volume est monté en écriture par un seul nœud ([documentation : Access Modes](https://kubernetes.io/docs/concepts/storage/persistent-volumes/#access-modes)). Les données survivent à la suppression des Pods, mais **pas** à la suppression du cluster kind.

### Base de données : Deployment + PVC, ou StatefulSet ?

**La question qui s'est posée.** Une base de données a un état. En lisant la documentation sur les workloads, on découvre un objet dédié aux applications avec état : le **StatefulSet**. Fallait-il l'utiliser pour MySQL plutôt qu'un Deployment ?

**Le problème auquel répond le StatefulSet.** Un Deployment considère ses Pods comme **interchangeables** : ils ont des noms aléatoires, sont tous identiques, et partagent le même PVC déclaré à part. C'est parfait pour une API sans état. Ça ne convient plus pour une base **répliquée**, où chaque instance a un rôle (primaire, réplica), ses propres données, et doit pouvoir être jointe individuellement par les autres.

**Ce que le StatefulSet met en place.** Un [StatefulSet](https://kubernetes.io/docs/concepts/workloads/controllers/statefulset/) donne à chaque Pod une **identité stable** :

| Garantie | Deployment | StatefulSet |
|---|---|---|
| **Nom des Pods** | Aléatoire (`db-7f9c-x2k4p`), change à chaque recréation | Stable et ordonné (`db-0`, `db-1`…) |
| **Stockage** | Un PVC déclaré à part, **partagé** par tous les réplicas | Un PVC **par réplica** (`volumeClaimTemplates`), rattaché durablement à son Pod |
| **Adresse réseau** | Seulement via le Service, qui répartit la charge entre les Pods | Un nom DNS par Pod (`db-0.db.sakila.svc`), grâce à un Service *headless* |
| **Ordre** | Tous les Pods démarrent en parallèle | Démarrage et arrêt un par un, dans l'ordre |

Ainsi, si `db-1` est recréé, il retrouve son nom, son adresse et **son** volume : il reprend exactement sa place.

**Pourquoi on est resté sur Deployment + PVC.** Notre configuration ne compte **qu'une seule instance** de MySQL. Dans ce cas, aucune de ces garanties n'apporte quelque chose :
- un seul Pod, donc pas de problème d'identité ni d'ordre ;
- un seul volume, donc un simple PVC suffit ;
- le vrai risque d'un Deployment avec un volume (deux Pods qui écrivent sur les mêmes fichiers) est écarté par `replicas: 1` et `strategy: Recreate`.

C'est d'ailleurs le modèle retenu par la documentation officielle. Le tutoriel [Run a Single-Instance Stateful Application](https://kubernetes.io/docs/tasks/run-application/run-single-instance-stateful-application/) déploie MySQL avec **Deployment + PVC + `Recreate`**. Le StatefulSet n'apparaît que dans le tutoriel suivant, [Run a Replicated Stateful Application](https://kubernetes.io/docs/tasks/run-application/run-replicated-stateful-application/).

**Quand faudrait-il changer ?** Dès que l'on voudra plusieurs instances de MySQL. Le StatefulSet ne suffira pas à lui seul : MySQL ne se réplique pas automatiquement, il faudra configurer la réplication ou passer par un *operator* (MySQL Operator, Percona…). Cette évolution figure en [section 11](#11-limites-et-pistes-damélioration).

> **Ce qu'on retient** : ce qui fait choisir un StatefulSet, ce n'est pas d'« avoir une base de données », c'est d'avoir **plusieurs instances qui ont chacune leur identité et leurs données**. Pour une instance unique, Deployment + PVC + `Recreate` est la solution la plus simple, et celle que recommande la documentation.

### Vue d'ensemble

En assemblant ces briques, on obtient l'architecture suivante :

```mermaid
flowchart TB
    browser((Navigateur<br/>localhost))
    subgraph ns[Namespace sakila]
        svcapi[Service sakila-api<br/>NodePort 30080] --> api1[Pod api] & api2[Pod api]
        api1 & api2 --> svcdb[Service db<br/>ClusterIP] --> db[Pod db] --> pvcdb[(PVC mysql-data)]
        svcprom[Service prometheus<br/>NodePort 30090] --> prom[Pod prometheus]
        prom -->|scrape| svcapi
        prom --> svcam[Service alertmanager<br/>NodePort 30093] --> am[Pod alertmanager]
        svcgraf[Service grafana<br/>NodePort 30030] --> graf[Pod grafana] --> pvcgraf[(PVC grafana-data)]
        graf --> svcprom
        cmprom[/ConfigMap prometheus-config/] -.-> prom
        secam[/Secret alertmanager-config/] -.-> am
        cmgraf[/ConfigMaps grafana-*/] -.-> graf
        secgraf[/Secret grafana-admin/] -.-> graf
    end
    browser --> svcapi & svcgraf & svcprom & svcam
```

> **Ce qu'on retient** : chaque responsabilité de docker-compose a désormais un objet dédié. Le **Deployment** fait tourner, le **Service** rend joignable, la **ConfigMap** et le **Secret** configurent, le **PVC** conserve les données. Ces objets sont reliés entre eux par des **noms** (le Pod référence sa ConfigMap) et des **labels** (le Service sélectionne ses Pods).

---

## 5. Exposition des applicatifs

**La question de départ.** Les Services rendent les applications joignables *à l'intérieur* du cluster. Avec compose, `ports:` suffisait pour les atteindre depuis le navigateur. Quel est l'équivalent ici ?

### Le choix : des Services `NodePort`

Les 4 applicatifs accessibles depuis le navigateur sont exposés par des **Services de type [`NodePort`](https://kubernetes.io/docs/concepts/services-networking/service/#type-nodeport)**. Kubernetes ouvre un port fixe (plage 30000-32767) sur **chaque nœud**, qui redirige vers le Service.

On comprend alors qu'il y a **deux couches** à traverser, à cause de kind ([section 3](#3-choix-de-lenvironnement--kind)). Le NodePort ouvre le port sur le nœud, mais ce nœud est un conteneur Docker : c'est la configuration `extraPortMappings` qui publie ensuite ces ports sur `localhost`.

```
Navigateur ─► localhost:30030 ─► conteneur kind:30030 (NodePort) ─► Service grafana:3000 ─► Pod grafana:3000
```

### Pourquoi pas un Ingress ou une HTTPRoute ?

En cherchant comment exposer une application, on rencontre vite des objets de routage HTTP plus évolués :
- **[Ingress](https://kubernetes.io/docs/concepts/services-networking/ingress/)** : routage HTTP par nom d'hôte ou chemin, terminaison TLS. Son API est aujourd'hui figée, et la documentation recommande la Gateway API ;
- **[Gateway API](https://kubernetes.io/docs/concepts/services-networking/gateway/)** (`Gateway` + `HTTPRoute`) : son successeur, plus expressif.

Ils ont été étudiés, mais **pas** retenus ici :

| Argument | Détail |
|---|---|
| **Composant supplémentaire** | Un Ingress ou une Gateway ne fonctionne qu'avec un **contrôleur** installé dans le cluster (ex. Envoy Gateway, Traefik…), plus les CRD de la Gateway API. C'est une brique de plus à installer, configurer et comprendre. |
| **Pas de besoin fonctionnel** | Pas de nom de domaine, pas de TLS, pas de routage par chemin : on veut seulement atteindre 4 applications depuis le poste local. |
| **Simplicité et lisibilité** | Un Service `NodePort` est un objet natif : l'exposition est directement visible dans le manifest de chaque application. |
| **Contexte d'expérimentation** | Le cluster est local et mono-nœud : le principal intérêt d'un Ingress (un point d'entrée unique devant plusieurs nœuds) ne s'applique pas. |

**Limites assumées** : un port par application (non standard), pas de HTTPS, pas d'URL « propres » (`grafana.sakila.local`). En production, on utiliserait une Gateway/HTTPRoute (ou un Service `LoadBalancer` chez un fournisseur cloud).

### Alternative ponctuelle : `port-forward`

Sans `extraPortMappings`, on peut toujours accéder à un Service par un tunnel temporaire ([documentation](https://kubernetes.io/docs/tasks/access-application-cluster/port-forward-access-application-cluster/)). C'est aussi un outil pratique de diagnostic, pour atteindre un Service `ClusterIP` comme `db` :

```bash
kubectl -n sakila port-forward svc/grafana 3000:3000
```

> **Ce qu'on retient** : le **type** d'un Service définit sa portée. `ClusterIP` reste interne au cluster, `NodePort` ouvre un port sur les nœuds, `LoadBalancer` s'appuie sur un fournisseur cloud. Ingress et Gateway API ajoutent du routage HTTP, au prix d'un contrôleur à installer. Le bon choix dépend du besoin réel, pas de l'outil le plus complet.

---

## 6. Gestion de la configuration

**La question de départ.** Avec compose, la configuration venait de variables d'environnement et de fichiers du disque local. On a vu en [section 4](#4-les-ressources-kubernetes-utilisées) les objets qui la remplacent. Reste à savoir **quel mécanisme choisir** pour chaque donnée, et comment la configuration évolue une fois déployée.

### Principe : séparer la configuration de l'image

Une même image doit pouvoir tourner dans différents environnements. La configuration est donc **injectée au déploiement**, jamais figée dans l'image ([documentation : Configuration Best Practices](https://kubernetes.io/docs/concepts/configuration/overview/)).

### Trois modes d'injection, selon la nature de la donnée

| Nature | Mécanisme | Exemple dans le projet |
|---|---|---|
| Paramètre simple, non sensible | `env` directement dans le Deployment | `SPRING_DATASOURCE_URL`, `JAVA_TOOL_OPTIONS` (API) |
| Fichier de configuration non sensible | **ConfigMap** montée en volume | `prometheus.yml`, provisioning et dashboards Grafana |
| Donnée sensible | **Secret** (en variables d'environnement ou en fichier) | Identifiants Grafana (`envFrom`), config Alertmanager (fichier) |

Les fichiers de configuration sont **montés en volume** plutôt que passés en variables : les applications (Prometheus, Grafana, Alertmanager) attendent des fichiers à un chemin précis, comme avec les bind mounts docker-compose.

### Pourquoi certaines configurations sont dupliquées entre compose et Kubernetes

En portant les fichiers de configuration, on s'est heurté à une difficulté : les noms d'hôtes diffèrent d'un environnement à l'autre. Par exemple, Prometheus scrape `api:8080` sous docker-compose, mais `sakila-api:8080` sous Kubernetes (nom du Service). Les configs Prometheus et Alertmanager sont donc **réécrites** dans les manifests, adaptées à Kubernetes.

En revanche, les **dashboards Grafana** sont identiques dans les deux environnements. Ils ont une **source unique** : `kubernetes/dashboards/*.json` est monté par docker-compose **et** transformé en ConfigMap par Kustomize. Ils ne sont pas recopiés dans un manifest. La [section 8](#8-kustomize) raconte comment on y est arrivé.

### Mise à jour de la configuration

Une question s'est posée en cours de route : que se passe-t-il quand on modifie une ConfigMap déjà déployée ?

- Une ConfigMap montée en volume est **mise à jour automatiquement** dans le Pod après un délai de l'ordre d'une minute ([documentation](https://kubernetes.io/docs/concepts/configuration/configmap/#mounted-configmaps-are-updated-automatically)). Mais beaucoup d'applications ne relisent leur config qu'au démarrage.
- Pour les dashboards, Kustomize ajoute un **hash du contenu** au nom de la ConfigMap. Modifier un dashboard change ce nom, ce qui modifie le Deployment Grafana et déclenche un **redémarrage automatique** de Grafana. Les autres applications ne sont pas touchées.

> **Ce qu'on retient** : dans Kubernetes, la configuration est une **donnée stockée dans le cluster**, séparée de l'image. On choisit le mécanisme selon sa nature (simple, fichier, sensible). Et modifier une configuration ne redémarre pas forcément l'application : il faut savoir comment elle la relit.

---

## 7. Organisation des fichiers

**La question de départ.** Une fois les ressources écrites, comment les ranger ? Deux organisations étaient possibles : un fichier par **type** de ressource, ou un fichier par **composant**.

```
kubernetes/
├── kustomization.yaml          ← point d'entrée (kubectl apply -k)
├── clusters/
│   └── kind.yaml               ← configuration du cluster (lue par kind)
├── dashboards/                 ← dashboards Grafana (partagés avec docker-compose)
│   ├── jvm-micrometer_rev10.json
│   └── spring-boot-kpi.json
└── manifestes/                 ← un fichier par composant applicatif
    ├── 00-namespace.yaml       Namespace
    ├── 10-db.yaml              PVC + Deployment + Service
    ├── 20-api.yaml             Deployment + Service
    ├── 30-prometheus.yaml      ConfigMap + Deployment + Service
    ├── 40-alertmanager.yaml    Secret + Deployment + Service
    └── 50-grafana.yaml         Secret + 2 ConfigMaps + PVC + Deployment + Service
```

### Le choix : regrouper toutes les ressources d'un composant dans un même fichier

Chaque fichier contient **toutes les ressources d'une application**, séparées par `---`. On n'a donc pas un fichier par type de ressource (`deployments.yaml`, `services.yaml`…), ni un fichier par ressource.

C'est la pratique recommandée par la documentation Kubernetes :

> *« Group related objects into a single file whenever it makes sense. One file is often easier to manage than several. »*
> — [Configuration Best Practices](https://kubernetes.io/docs/concepts/configuration/overview/)

Voir aussi [Organizing resource configurations](https://kubernetes.io/docs/concepts/cluster-administration/manage-deployment/#organizing-resource-configurations).

| Avantage | Explication |
|---|---|
| **Cohésion** | Tout ce qui concerne Grafana est au même endroit : sa config, son stockage, son déploiement, son exposition. |
| **Lisibilité** | On lit un fichier comme on lirait le bloc `grafana:` du docker-compose. |
| **Évolutions localisées** | Ajouter ou retirer un composant revient à ajouter ou retirer **un** fichier. |
| **Revue facilitée** | Un changement sur un composant produit un diff dans un seul fichier. |

### Le préfixe numérique : un ordre imposé ou un ordre de lecture ?

**La question de départ.** Avec docker-compose, `depends_on` fixe un ordre de démarrage. On a donc d'abord cherché l'équivalent côté Kubernetes : faut-il appliquer les manifestes dans un ordre précis ?

**Ce que l'on a constaté.** Une seule contrainte est réellement bloquante : une ressource ne peut être créée que dans un Namespace **qui existe déjà**. Sinon l'API server refuse la requête (`namespaces "sakila" not found`).

Pour tout le reste, l'ordre n'a pas d'importance. C'est une conséquence directe du **modèle déclaratif** vu en [section 2](#2-le-fonctionnement-global-de-kubernetes) :
- un Pod qui référence une ConfigMap, un Secret ou un PVC pas encore créé n'échoue pas définitivement. Il reste en attente (`Pending`, `ContainerCreating`), puis démarre dès que la ressource apparaît ;
- l'API a besoin que MySQL réponde, mais c'est une dépendance **à l'exécution**, pas **à la création**. Elle est traitée dans le Pod par l'initContainer `wait-for-db` ([section 4](#4-les-ressources-kubernetes-utilisées)), pas par l'ordre des fichiers.

**Et avec Kustomize ?** Avec `kubectl apply -k`, la méthode utilisée dans ce projet, Kustomize trie lui-même les ressources **par type** avant de les envoyer : Namespace en premier, puis ConfigMaps, Secrets, Services, PVC, Deployments… Le nom des fichiers n'intervient pas.

**Alors, à quoi sert le préfixe ?**

| Rôle | Détail |
|---|---|
| **Lisibilité** | Les fichiers apparaissent dans l'ordre logique de la stack : namespace, base, API, observabilité. Le dossier se lit de haut en bas comme l'architecture. |
| **Repli sans Kustomize** | `kubectl apply -f kubernetes/manifestes/` traite les fichiers par ordre alphabétique : `00-namespace.yaml` est donc appliqué en premier. |
| **Évolutivité** | Les pas de 10 permettent d'insérer un composant (ex. `15-redis.yaml`) sans renommer les autres. |

> **Ce qu'on retient** : Kubernetes ne raisonne pas en *ordre de démarrage* mais en **convergence**. On déclare tout d'un coup, et les contrôleurs attendent que chaque dépendance soit satisfaite. Les vraies dépendances d'exécution se gèrent dans les Pods (initContainers, probes), pas dans l'ordre des fichiers. Quant au rangement, regrouper par composant rend les manifestes aussi lisibles qu'un docker-compose.

---

## 8. Kustomize

### Le problème rencontré

Lors d'une première version, les dashboards Grafana (environ 150 Ko de JSON) étaient **copiés à la main** dans un manifest ConfigMap. Ce JSON imbriqué dans du YAML était difficile à maintenir, et il était **dupliqué** avec les fichiers utilisés par docker-compose. Chaque modification d'un dashboard devait être reportée à deux endroits, puis Grafana redémarré à la main.

**La question** : peut-on générer cette ConfigMap directement à partir des fichiers JSON, sans les recopier ?

### La solution découverte : Kustomize

[Kustomize](https://kubernetes.io/docs/tasks/manage-kubernetes-objects/kustomization/) est un outil de **personnalisation de manifests sans templating** : pas de variables `{{ }}` comme avec Helm. Il part de YAML Kubernetes valides et leur applique des transformations décrites dans un fichier `kustomization.yaml`. Il est **intégré à kubectl** (`kubectl apply -k`, `kubectl kustomize`) : aucun outil supplémentaire à installer.

Il sait notamment :
- **assembler** plusieurs fichiers de manifests (`resources`) ;
- **transformer** : namespace commun, labels, tag d'image, patchs ;
- **générer** des ConfigMaps et Secrets à partir de fichiers (`configMapGenerator`, `secretGenerator`) ;
- gérer des **variantes d'environnement** (overlays `dev`, `prod` au-dessus d'une base commune).

C'est la capacité de **génération** qui répondait directement à notre problème :

```yaml
# kubernetes/kustomization.yaml
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization

namespace: sakila                 # appliqué à toutes les ressources

resources:                        # les manifests à assembler
  - manifestes/00-namespace.yaml
  - manifestes/10-db.yaml
  - manifestes/20-api.yaml
  - manifestes/30-prometheus.yaml
  - manifestes/40-alertmanager.yaml
  - manifestes/50-grafana.yaml

configMapGenerator:               # génère la ConfigMap depuis les fichiers JSON
  - name: grafana-dashboards
    files:
      - dashboards/jvm-micrometer_rev10.json
      - dashboards/spring-boot-kpi.json
```

### Le `configMapGenerator`

Au moment du build, Kustomize lit les fichiers JSON et produit :

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: grafana-dashboards-7t75bhh65g   # ← suffixe = hash du contenu
  namespace: sakila
data:
  jvm-micrometer_rev10.json: |
    { ... }
  spring-boot-kpi.json: |
    { ... }
```

Kustomize **réécrit automatiquement** la référence `grafana-dashboards` dans le Deployment Grafana avec ce nouveau nom. Le suffixe garantit qu'une modification de dashboard déclenche un rollout de Grafana : le Deployment change, donc le contrôleur recrée le Pod. Voir [Generating Resources](https://kubernetes.io/docs/tasks/manage-kubernetes-objects/kustomization/#generating-resources).

### Bénéfices obtenus

| Avant | Après |
|---|---|
| JSON recopié et indenté dans un fichier YAML de 5 000 lignes | Fichiers `.json` natifs, éditables et importables dans Grafana |
| Dashboards dupliqués entre compose et Kubernetes | Source unique partagée |
| Redémarrage manuel de Grafana après modification | Rollout automatique (hash) |
| `namespace: sakila` répété dans chaque ressource | Défini une seule fois (et forcé) dans `kustomization.yaml` |

> Kustomize refuse par sécurité de lire des fichiers **en dehors** du dossier qui contient le `kustomization.yaml`. C'est pourquoi les dashboards sont rangés dans `kubernetes/dashboards/`, et que docker-compose pointe vers ce dossier.

### Voir le résultat sans déployer

Pour comprendre ce que Kustomize produit, le réflexe utile est d'afficher le YAML final avant de l'appliquer :

```bash
kubectl kustomize kubernetes          # affiche le YAML final généré
```

> **Ce qu'on retient** : Kustomize **transforme des YAML valides** au lieu de les templatiser. Le `configMapGenerator` permet de garder les fichiers de configuration dans leur format natif, et son **hash** relie automatiquement une modification de contenu au redéploiement de l'application. C'est aussi la porte d'entrée vers la gestion de plusieurs environnements (overlays).

---

## 9. Déployer en local

**Mise en pratique.** Tout ce qui précède se traduit, pour l'utilisateur, en trois commandes. Cette section est écrite pour quelqu'un qui découvre le projet après un `git clone`.

### Prérequis

| Outil | Rôle | Vérification |
|---|---|---|
| [Docker Desktop](https://docs.docker.com/desktop/) (ou Docker Engine sous Linux) | Runtime qui héberge le nœud kind | `docker --version` |
| [kubectl](https://kubernetes.io/docs/tasks/tools/) (inclut Kustomize) | Client du cluster | `kubectl version --client` |
| [kind](https://kind.sigs.k8s.io/) | Création du cluster | `kind version` |
| [git](https://git-scm.com/) | Récupération du projet | `git --version` |

Prévoir environ **2 Go de mémoire libre** pour un cluster à un nœud, plus la consommation des applicatifs (voir les `resources` des Deployments). Il faut aussi que les ports **30080, 30030, 30090 et 30093** soient libres sur la machine.

### Installer kind

Si `kind version` ne répond pas, il faut installer kind. La méthode recommandée consiste à télécharger le **binaire de release** : on choisit ainsi la version exacte. Les commandes ci-dessous (kind v0.33.0) sont reprises du guide kind de Stéphane Robert (voir les [références](#14-références)).

**Linux**

```bash
# AMD64
[ $(uname -m) = x86_64 ] && curl -Lo ./kind https://kind.sigs.k8s.io/dl/v0.33.0/kind-linux-amd64
# ARM64
[ $(uname -m) = aarch64 ] && curl -Lo ./kind https://kind.sigs.k8s.io/dl/v0.33.0/kind-linux-arm64

chmod +x ./kind
sudo mv ./kind /usr/local/bin/kind
```

**macOS**

```bash
# Intel
[ $(uname -m) = x86_64 ] && curl -Lo ./kind https://kind.sigs.k8s.io/dl/v0.33.0/kind-darwin-amd64
# Apple Silicon
[ $(uname -m) = arm64 ] && curl -Lo ./kind https://kind.sigs.k8s.io/dl/v0.33.0/kind-darwin-arm64

chmod +x ./kind
mv ./kind /usr/local/bin/kind
```

**Windows (PowerShell, en administrateur)**

```powershell
curl.exe -Lo kind-windows-amd64.exe https://kind.sigs.k8s.io/dl/v0.33.0/kind-windows-amd64
Move-Item .\kind-windows-amd64.exe C:\Windows\kind.exe
```

**Via un gestionnaire de paquets** (versions parfois en retard sur les releases officielles) :

```bash
brew install kind                        # macOS / Linux (Homebrew)
choco install kind                       # Windows (Chocolatey)
go install sigs.k8s.io/kind@v0.33.0      # si Go est installé
```

Vérifier ensuite l'installation :

```bash
kind version
# kind version 0.33.0
```

Voir aussi la [documentation officielle d'installation](https://kind.sigs.k8s.io/docs/user/quick-start/#installation).

### Récupérer le projet

```bash
git clone https://github.com/Anothays/OPTIMISATIONS_BACKEND.git
cd OPTIMISATIONS_BACKEND
```

Tout ce qui est nécessaire au déploiement est versionné dans le dossier `kubernetes/`. Aucun build n'est nécessaire : les images de l'API et de la base sont téléchargées depuis Docker Hub (voir la [section 10](#10-utiliser-ses-propres-images-docker) pour utiliser les vôtres).

### Commandes

Depuis la racine du projet :

```bash
# 1. Créer le cluster à partir de sa configuration
kind create cluster --config kubernetes/clusters/kind.yaml

# 2. Déployer l'ensemble des applicatifs
kubectl apply -k kubernetes --server-side

# 3. Attendre que tous les Deployments soient disponibles
#    (3 à 10 min au premier lancement : téléchargement des images)
kubectl -n sakila wait --for=condition=Available deploy --all --timeout=10m
```

| Commande | Explication |
|---|---|
| `kind create cluster --config …` | Crée le conteneur-nœud, amorce Kubernetes (via kubeadm) et configure le contexte `kind-sakila` dans `kubectl` |
| `kubectl apply -k kubernetes` | **`-k`** : exécute d'abord Kustomize sur le dossier, puis applique le résultat. Avec `-f`, le `kustomization.yaml` serait envoyé tel quel au cluster (erreur) et la ConfigMap des dashboards ne serait jamais générée. |
| `--server-side` | [Server-Side Apply](https://kubernetes.io/docs/reference/using-api/server-side-apply/) : c'est l'API server qui calcule les modifications. Le mode client classique stocke une copie complète de chaque objet dans une annotation, limitée à 256 Ko, que la ConfigMap des dashboards (environ 150 Ko) approche déjà. |
| `kubectl wait …` | Bloque jusqu'à ce que les Pods soient prêts (readiness probes OK) ([documentation](https://kubernetes.io/docs/reference/kubectl/generated/kubectl_wait/)) |

### Accès aux applicatifs

| Application | URL |
|---|---|
| API Sakila | http://localhost:30080 |
| Grafana | http://localhost:30030 (`perf` / `perf`) |
| Prometheus | http://localhost:30090 |
| Alertmanager | http://localhost:30093 |

### Commandes utiles et réflexes de diagnostic

```bash
kubectl -n sakila get pods,svc,pvc              # état des ressources
kubectl -n sakila get pods -w                   # suivre les Pods en direct
kubectl -n sakila logs deploy/api -f            # logs de l'API
kubectl -n sakila describe pod <nom-du-pod>     # diagnostic (événements, probes)
kubectl apply -k kubernetes --server-side       # réappliquer après modification

kind delete cluster --name sakila               # tout supprimer (cluster + données)
```

Quand un Pod ne démarre pas, on a pris l'habitude de suivre toujours le même chemin, du plus général au plus précis :

1. **`get`** : dans quel état est le Pod (`Pending`, `CrashLoopBackOff`, `ImagePullBackOff`…) ?
2. **`describe`** : que disent les **Events** en bas de la sortie (image introuvable, volume non monté, probe en échec…) ?
3. **`logs`** : si le conteneur a démarré, que dit l'application elle-même ? (`--previous` pour les logs du conteneur précédent après un redémarrage)

> Supprimer le cluster supprime aussi les images déjà téléchargées, stockées dans le nœud kind. Elles seront retéléchargées au prochain `kind create cluster`.

### Problèmes fréquents

| Symptôme | Cause probable | Solution |
|---|---|---|
| `kind create cluster` échoue sur `port is already allocated` | Un des ports 30080/30030/30090/30093 est déjà utilisé (souvent par une autre instance) | Libérer le port, ou supprimer l'ancien cluster (`kind delete cluster --name sakila`) |
| Pods en `ImagePullBackOff` | Image introuvable ou privée sur le registry | Vérifier le nom de l'image, ou utiliser ses propres images ([section 10](#10-utiliser-ses-propres-images-docker)) |
| `kubectl` agit sur un autre cluster | Mauvais contexte actif | `kubectl config use-context kind-sakila` |
| Pas d'alerte reçue sur Discord | Le webhook versionné appartient au canal d'origine | Remplacer `webhook_url` dans `kubernetes/manifestes/40-alertmanager.yaml` par son propre webhook |

> **Ce qu'on retient** : grâce aux choix précédents (cluster décrit en fichier, manifestes assemblés par Kustomize, images publiées), le déploiement complet est **reproductible en trois commandes**. Et face à un problème, la séquence `get` → `describe` → `logs` permet presque toujours de trouver la cause.

---

## 10. Utiliser ses propres images Docker

**La question de départ.** La table de correspondance ([section 4](#4-les-ressources-kubernetes-utilisées)) l'a montré : Kubernetes n'a pas d'équivalent à `build:`. Le cluster ne fait que **consommer** des images déjà construites. Comment, alors, tester une modification du code ou du schéma ?

Par défaut, le déploiement utilise les images publiées sur Docker Hub (`anothay/sakila-mysql:0.0.1` et `anothay/sakila-api:0.0.2`). Il est possible de **construire ses propres images** depuis le projet, puis de les fournir au cluster de deux manières.

### Construire les images

Depuis la racine du projet (le contexte de build est la racine, comme dans `docker-compose.yaml`) :

```bash
# Base MySQL + données Sakila
docker build -f dockerfiles/Dockerfile -t <utilisateur>/sakila-mysql:0.0.1 .

# API Spring Boot (build Maven multi-stage, aucun JDK requis sur le poste)
docker build -f dockerfiles/Dockerfile.api -t <utilisateur>/sakila-api:0.0.1 .
```

`<utilisateur>` est votre identifiant sur le registry (Docker Hub, GitHub Container Registry…).

### Option A : publier sur un registry

C'est la démarche « normale » : le registry sert d'intermédiaire entre ceux qui construisent les images et les clusters qui les exécutent.

```bash
docker login
docker push <utilisateur>/sakila-mysql:0.0.1
docker push <utilisateur>/sakila-api:0.0.1
```

L'image doit être **publique**, sinon le cluster ne peut pas la télécharger sans un Secret de type [`imagePullSecrets`](https://kubernetes.io/docs/concepts/containers/images/#specifying-imagepullsecrets-on-a-pod).

### Option B : charger directement dans kind (sans registry)

Pour itérer rapidement en local, kind permet de copier une image locale dans le nœud ([documentation : Loading an Image](https://kind.sigs.k8s.io/docs/user/quick-start/#loading-an-image-into-your-cluster)) :

```bash
kind load docker-image <utilisateur>/sakila-mysql:0.0.1 <utilisateur>/sakila-api:0.0.1 --name sakila
```

Grâce à `imagePullPolicy: IfNotPresent`, Kubernetes utilise l'image déjà présente sur le nœud et ne tente pas de la télécharger. Il faut en revanche la recharger après chaque `kind create cluster`.

### Référencer ses images dans le déploiement

Plutôt que de modifier les manifests, on déclare une **substitution d'image** dans `kubernetes/kustomization.yaml` ([documentation : images](https://kubectl.docs.kubernetes.io/references/kustomize/kustomization/images/)). On réutilise ici la capacité de **transformation** de Kustomize vue en [section 8](#8-kustomize) :

```yaml
images:
  - name: anothay/sakila-mysql
    newName: <utilisateur>/sakila-mysql
    newTag: 0.0.1
  - name: anothay/sakila-api
    newName: <utilisateur>/sakila-api
    newTag: 0.0.1
```

Puis réappliquer :

```bash
kubectl apply -k kubernetes --server-side
```

> Changer le tag à chaque nouvelle version (`0.0.2`, `0.0.3`…) plutôt que de réécraser le même : avec `IfNotPresent`, un tag déjà présent sur le nœud ne serait pas retéléchargé, et le Deployment ne détecterait aucun changement.

> **Ce qu'on retient** : Kubernetes sépare **construire** (hors du cluster) et **exécuter** (dans le cluster). Le lien entre les deux est un **tag d'image versionné** : c'est lui qui rend un déploiement reproductible, et c'est son changement qui déclenche une mise à jour.

---

## 11. Limites et pistes d'amélioration

Plusieurs simplifications ont été faites **consciemment**, pour rester dans un cadre d'expérimentation locale. Les identifier fait partie de l'apprentissage : on sait ainsi ce qu'il faudrait changer pour aller vers la production.

| Limite actuelle | Piste |
|---|---|
| **Secrets en clair dans Git** : l'encodage d'un Secret n'est pas un chiffrement, et le versionner expose son contenu ([Good practices for Secrets](https://kubernetes.io/docs/concepts/security/secrets-good-practices/)) | Sealed Secrets, SOPS ou External Secrets Operator, et révoquer/régénérer le webhook Discord |
| Identifiants MySQL définis dans l'image (`Dockerfile`) et dans `application.properties` | Les injecter via un Secret (`MYSQL_PASSWORD`, `SPRING_DATASOURCE_PASSWORD`) |
| MySQL en Deployment avec un seul réplica (choix justifié en [section 4](#4-les-ressources-kubernetes-utilisées)) | [StatefulSet](https://kubernetes.io/docs/concepts/workloads/controllers/statefulset/) avec réplication MySQL (ou operator), ou base managée |
| Prometheus scrape le **Service** `sakila-api` : avec 2 réplicas, chaque scrape tombe sur un Pod différent et les séries sont mélangées | Découverte des Pods (`kubernetes_sd_configs`) ou Prometheus Operator (`ServiceMonitor`) |
| Exposition en NodePort, sans TLS | Gateway API (`Gateway` + `HTTPRoute`) avec un contrôleur et des certificats |
| Un seul environnement | Overlays Kustomize (`overlays/dev`, `overlays/prod`) au-dessus d'une base commune |

---

## 12. Bilan : notions et compétences acquises

### Au regard des objectifs pédagogiques

| Objectif | Ce qui a été acquis | Sections |
|---|---|---|
| **Créer, configurer et requêter un cluster avec kubectl** | Architecture control plane / nœuds ; création d'un cluster kind décrit en fichier ; contextes `kubectl` ; requêtes `get`, `describe`, `logs`, `wait` | [2](#2-le-fonctionnement-global-de-kubernetes), [3](#3-choix-de-lenvironnement--kind), [9](#9-déployer-en-local) |
| **Connaître les ressources natives** | Namespace, Pod, Deployment, Service (`ClusterIP` / `NodePort`), ConfigMap, Secret, PVC ; découverte du StatefulSet, de l'Ingress et de la Gateway API, et des raisons de ne pas les utiliser ici | [4](#4-les-ressources-kubernetes-utilisées), [5](#5-exposition-des-applicatifs) |
| **Réflexes pour configurer, diagnostiquer, déployer** | Séparer configuration et image ; choisir le mécanisme selon la nature de la donnée ; probes et initContainers ; séquence de diagnostic `get` → `describe` → `logs` ; Kustomize et Server-Side Apply ; images versionnées | [6](#6-gestion-de-la-configuration), [8](#8-kustomize), [9](#9-déployer-en-local), [10](#10-utiliser-ses-propres-images-docker) |

### Les changements de point de vue

Au-delà des objets eux-mêmes, le TP a demandé de changer plusieurs habitudes héritées de docker-compose :

| Avec docker-compose, on pensait… | Avec Kubernetes, on a compris que… |
|---|---|
| « Je lance des conteneurs » | On **déclare un état**, et des contrôleurs le réalisent et le maintiennent |
| « Je fixe un ordre de démarrage » | Le cluster **converge** ; chaque Pod gère l'attente de ses dépendances (initContainer, probes) |
| « Un service = un bloc de configuration » | Les responsabilités sont **découpées** en objets reliés par des noms et des labels |
| « Je monte un fichier de mon disque » | La configuration est une **donnée du cluster** (ConfigMap, Secret) |
| « Je build et je lance » | Construire et exécuter sont **séparés** ; le lien est un tag d'image versionné |
| « Une base de données = un cas particulier » | Le bon objet dépend du **nombre d'instances et de leur identité**, pas du type d'application |

### Compétences transverses

- **Comparer des solutions et justifier un choix** : kind face à kubeadm et minikube, NodePort face à Ingress et Gateway API, Deployment face à StatefulSet.
- **S'appuyer sur la documentation officielle** pour valider chaque décision.
- **Identifier les limites** de sa propre solution et les pistes pour aller plus loin.
- **Rendre son travail reproductible** par quelqu'un d'autre.

---

## 13. Usage de l'IA

Un assistant IA (**Claude Code**, d'Anthropic) a été utilisé au cours de ce travail, comme outil d'accompagnement.

### Ce pour quoi l'IA a été utilisée

| Usage | Exemple |
|---|---|
| **Aide à la rédaction, formatage, et syntaxe** | Correction, reformulation, mise en page des schémas, tableaux, sommaire |
| **Traduction compose → Kubernetes** | Proposer un premier jet des manifests à partir de `docker-compose.yaml` |
| **Explication de concepts** | Différences entre `NodePort`, Ingress et Gateway API ; rôle de `Recreate` ; fonctionnement du `configMapGenerator` |
| **Refactoring** | Passage de la ConfigMap des dashboards écrite à la main à une génération par Kustomize |
| **Rédaction et relecture** | Structuration et relecture de ce document |

### Ce qui reste sous contrôle humain

- **Chaque choix a été vérifié** dans la documentation officielle, dont les liens sont donnés tout au long du document.
- **Le déploiement a été testé** sur un cluster kind réel. Une proposition de l'IA n'est conservée que si elle fonctionne.
- **Les décisions d'architecture** (kind, NodePort, organisation des fichiers, Kustomize) ont été prises et argumentées par l'auteur.

### Limites constatées

- L'IA peut proposer des versions, options ou API **obsolètes ou inexistantes**. La vérification dans la documentation reste indispensable.
- Elle ne signale pas toujours d'elle-même les **problèmes de sécurité**, comme un secret versionné dans Git (voir la [section 11](#11-limites-et-pistes-damélioration)).

---

## 14. Références

**Concepts Kubernetes**
- [Cluster Architecture](https://kubernetes.io/docs/concepts/architecture/) · [Kubernetes Components](https://kubernetes.io/docs/concepts/overview/components/)
- [Objects In Kubernetes](https://kubernetes.io/docs/concepts/overview/working-with-objects/) · [Namespaces](https://kubernetes.io/docs/concepts/overview/working-with-objects/namespaces/) · [Labels and Selectors](https://kubernetes.io/docs/concepts/overview/working-with-objects/labels/)

**Workloads**
- [Pods](https://kubernetes.io/docs/concepts/workloads/pods/) · [Deployments](https://kubernetes.io/docs/concepts/workloads/controllers/deployment/) · [StatefulSets](https://kubernetes.io/docs/concepts/workloads/controllers/statefulset/) · [Init Containers](https://kubernetes.io/docs/concepts/workloads/pods/init-containers/)
- [Liveness, Readiness and Startup Probes](https://kubernetes.io/docs/concepts/configuration/liveness-readiness-startup-probes/)
- [Resource Management for Pods and Containers](https://kubernetes.io/docs/concepts/configuration/manage-resources-containers/)
- [Run a Single-Instance Stateful Application](https://kubernetes.io/docs/tasks/run-application/run-single-instance-stateful-application/) · [Run a Replicated Stateful Application](https://kubernetes.io/docs/tasks/run-application/run-replicated-stateful-application/)

**Réseau**
- [Service](https://kubernetes.io/docs/concepts/services-networking/service/) · [DNS for Services and Pods](https://kubernetes.io/docs/concepts/services-networking/dns-pod-service/)
- [Ingress](https://kubernetes.io/docs/concepts/services-networking/ingress/) · [Gateway API](https://kubernetes.io/docs/concepts/services-networking/gateway/)
- [Port Forwarding](https://kubernetes.io/docs/tasks/access-application-cluster/port-forward-access-application-cluster/)

**Configuration et stockage**
- [ConfigMaps](https://kubernetes.io/docs/concepts/configuration/configmap/) · [Secrets](https://kubernetes.io/docs/concepts/configuration/secret/) · [Good practices for Secrets](https://kubernetes.io/docs/concepts/security/secrets-good-practices/)
- [Persistent Volumes](https://kubernetes.io/docs/concepts/storage/persistent-volumes/) · [Storage Classes](https://kubernetes.io/docs/concepts/storage/storage-classes/)

**Blogs et tutoriels**
- Stéphane Robert, [guide kind](https://www.stephane-robert.info/docs/conteneurs/orchestrateurs/kind/) (installation de kind, section 9)

**Outillage**
- [Kustomize (documentation Kubernetes)](https://kubernetes.io/docs/tasks/manage-kubernetes-objects/kustomization/) · [Référence Kustomize](https://kubectl.docs.kubernetes.io/references/kustomize/)
- [Declarative Management of Kubernetes Objects](https://kubernetes.io/docs/tasks/manage-kubernetes-objects/declarative-config/) · [Server-Side Apply](https://kubernetes.io/docs/reference/using-api/server-side-apply/)
- [Managing Workloads (organisation des fichiers)](https://kubernetes.io/docs/concepts/cluster-administration/manage-deployment/)
- [kind](https://kind.sigs.k8s.io/) · [Configuration kind](https://kind.sigs.k8s.io/docs/user/configuration/) · [Loading an Image into your cluster](https://kind.sigs.k8s.io/docs/user/quick-start/#loading-an-image-into-your-cluster) · [kubeadm](https://kubernetes.io/docs/setup/production-environment/tools/kubeadm/create-cluster-kubeadm/) · [Install Tools](https://kubernetes.io/docs/tasks/tools/)
