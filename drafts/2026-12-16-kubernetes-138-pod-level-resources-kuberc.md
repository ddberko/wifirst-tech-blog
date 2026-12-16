## Aucune application ne voyage seule

Prenez le portail qui accueille un client sur le Wi-Fi d'un hôtel, la borne qui encaisse en magasin, l'application qui gère les badges d'une résidence étudiante. Aucune ne tourne seule. Autour de chacune gravite une escorte de logiciels compagnons : un proxy qui chiffre et route le trafic, un agent qui remonte les métriques, un agent de sécurité, un expéditeur de journaux. Le métier les appelle des *sidecars*, comme le panier accroché au flanc d'une moto.

Chacun de ces passagers réserve sa part de processeur et de mémoire. Et chacun la réserve pour son pire jour. Le proxy pour le pic de trafic du samedi soir, l'agent de télémétrie pour la rafale de métriques qui suit un incident, l'application pour la clôture de caisse. Ces pires jours tombent rarement au même moment. La réservation, elle, les additionne.

Pour une flotte de dizaines ou de centaines de sites, l'addition se paie deux fois. Sur les petits serveurs des locaux techniques, c'est de la densité perdue : moins d'applications par machine, donc plus de machines à maintenir. Dans le cloud, c'est une ligne de facture sans usage réel en face.

La version 1.38 de Kubernetes, annoncée pour ce 16 décembre, s'attaque à ce gaspillage. Elle fait du Pod, l'enveloppe qui regroupe une application et ses compagnons, la véritable unité de budget. Bonne nouvelle, avec une condition que beaucoup vont rater : le même changement modifie la façon dont le système choisit qui sacrifier quand la mémoire manque. Cette montée de version ne se fait pas en pilote automatique.

## La somme des pics, ou l'abonnement électrique appareil par appareil

> **Note de méthode.** Au moment où j'écris, la page d'annonce officielle de la 1.38 sur le blog Kubernetes renvoie une erreur 404. Ce qui suit s'appuie sur trois sources du projet : le journal des modifications (CHANGELOG) de la 1.38, lu jusqu'à la version candidate rc.1 ; les KEP (Kubernetes Enhancement Proposals, les fiches de conception du projet) ; l'avant-première (*Sneak Peek*) publiée le 23 novembre. La liste finale des release notes peut différer. Je signale à chaque fois d'où vient l'information.

Imaginez un fournisseur d'électricité qui vous imposerait un abonnement par appareil, chacun calibré sur sa puissance maximale. Un pour le four, un pour le lave-linge, un pour la bouilloire, un pour le radiateur. Vous paieriez la somme de toutes les puissances de pointe, comme si la maison tournait à fond en permanence. Personne n'accepterait ça. On souscrit une puissance pour le logement entier, parce que le four et le lave-linge tournent rarement à plein au même moment.

Jusqu'ici, Kubernetes ressemblait à ce fournisseur absurde. Chaque conteneur déclare deux valeurs. La *request* est la part garantie : l'ordonnanceur (le *scheduler*) la réserve sur une machine avant d'y placer le Pod. La *limit* est le plafond : au-delà, le conteneur est freiné s'il s'agit de processeur, tué s'il s'agit de mémoire. Le besoin d'un Pod n'était que la somme de ces déclarations.

Le KEP-2837, qui porte la fonctionnalité *Pod-level resources*, pose le diagnostic sans détour. Chaque conteneur est dimensionné sur son propre pic. Comme ces pics ne coïncident pas, leur somme dépasse largement ce que le Pod consomme réellement. La réponse : déclarer une request et une limit pour le Pod entier, et dimensionner sur la demande agrégée plutôt que sur l'addition des pires cas.

Côté statut, deux sources concordent. Le fichier de suivi du KEP place la fonctionnalité en beta en 1.34 et en stable en 1.38, après une phase alpha. Le CHANGELOG, dans sa section rc.0, l'écrit en toutes lettres : "The PodLevelResources feature is now Generally Available (GA) in Kubernetes 1.38." Reste à le voir confirmé dans les release notes finales.

### Quatre règles à retenir

Le budget Pod complète les déclarations par conteneur, il ne les remplace pas. Vous pouvez fixer une enveloppe globale, laisser les compagnons se la partager, et garder une limite individuelle sur celui que vous voulez tenir en laisse. Typiquement, l'expéditeur de journaux un peu trop bavard. Pour le reste, le KEP pose quatre règles :

- **Tout le monde sous le même toit.** Conteneurs d'initialisation, sidecars et conteneurs applicatifs sont tous plafonnés par la limite du Pod.
- **Le scheduler lit d'abord le Pod.** Quand une request existe au niveau du Pod, c'est elle qui sert au placement.
- **Trois ressources couvertes** : processeur, mémoire et *hugepages*, les pages mémoire de grande taille qu'affectionnent certaines charges réseau et bases de données.
- **Linux uniquement, cgroup v2 obligatoire.** Les cgroups sont le mécanisme du noyau Linux qui plafonne CPU et mémoire. Un nœud resté sur l'ancienne version v1 ne peut pas admettre ces Pods.

```mermaid
flowchart LR
    subgraph "Avant : budget par conteneur (illustratif)"
        A1["Application : 512 Mi"]
        A2["Proxy : 256 Mi"]
        A3["Agent télémétrie : 256 Mi"]
        A4["Agent sécurité : 128 Mi"]
        A5["Expéditeur de journaux : 128 Mi"]
        S1["Réservé sur le nœud : somme des pics, 1 280 Mi"]
        A1 --> S1
        A2 --> S1
        A3 --> S1
        A4 --> S1
        A5 --> S1
    end
    subgraph "Version 1.38 : budget Pod (illustratif)"
        P["Budget Pod : request 768 Mi, limit 1 Gi"]
        B1["Application"]
        B2["Proxy"]
        B3["Agent télémétrie"]
        B4["Agent sécurité"]
        B5["Expéditeur de journaux, garde-fou 128 Mi"]
        P --> B1
        P --> B2
        P --> B3
        P --> B4
        P --> B5
    end
    style S1 fill:#4a2b2b,stroke:#cc0000,stroke-width:2px,color:#fff
    style P fill:#2a503a,stroke:#33cc33,stroke-width:2px,color:#fff
```

Mettons des chiffres, en précisant qu'ils sont **illustratifs, pas une mesure** : je n'ai trouvé aucun retour d'exploitation chiffré publié sur le sujet. Une application dimensionnée à 512 Mi (mébioctets, l'unité de Kubernetes), un proxy et un agent de télémétrie à 256 chacun, un agent de sécurité et un expéditeur de journaux à 128 chacun. Réservé conteneur par conteneur : 1 280 Mi. Si l'observation montre que le Pod entier ne dépasse jamais 900 Mi, un budget de 768 Mi en request et 1 Gi en limit peut suffire. Sur un nœud offrant 16 Gi allouables, on passe alors de 12 à 21 Pods. Sur le papier. Seule votre mesure dira si l'écart existe chez vous.

Dans un manifest, cela ressemble à ceci (exemple illustratif, à valider contre la documentation 1.38) :

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: portail-accueil
spec:
  resources:              # budget du Pod entier
    requests:
      cpu: "1"
      memory: 768Mi
    limits:
      cpu: "2"
      memory: 1Gi
  containers:
  - name: app
    image: registry.example.org/portail:2.4
  - name: proxy
    image: registry.example.org/proxy:1.22
  - name: log-shipper
    image: registry.example.org/shipper:3.1
    resources:
      limits:
        memory: 128Mi     # garde-fou sur le compagnon bavard
```

![Budget par conteneur contre budget Pod partagé](https://storage.googleapis.com/wifirst-tech-blog.firebasestorage.app/images/kubernetes-138-pod-level-resources-kuberc-inline-1.png)
*Quatre réservations calibrées chacune sur leur pic d'un côté, une enveloppe partagée de l'autre : tout le principe du budget Pod.*

## Le disjoncteur général : QoS, OOM et swap

Revenons à la maison. Mutualiser la puissance a une contrepartie que chacun connaît : quand tout démarre en même temps, c'est le disjoncteur général qui saute, pas celui de l'appareil fautif. Un budget partagé, c'est un risque partagé. Dans Kubernetes, la question de savoir qui paie quand la mémoire manque obéit à des règles précises. La 1.38 en modifie plusieurs.

Chaque Pod est rangé dans une classe de qualité de service, ou QoS (Quality of Service). *Guaranteed* quand request et limit sont égales, pour le processeur comme pour la mémoire. *Burstable* quand la garantie est partielle, *BestEffort* quand rien n'est déclaré. Ces étiquettes ne sont pas décoratives. Quand un nœud manque de mémoire, elles pèsent lourd dans l'ordre des sacrifices : schématiquement, les BestEffort d'abord, les Guaranteed en dernier.

Première règle modifiée, selon le KEP : la classe QoS est désormais calculée d'abord à partir des valeurs déclarées au niveau du Pod. Seconde règle : pour les Pods Burstable, l'*OOM score* tient compte de la request du Pod. C'est la note que le noyau attribue à chaque processus pour désigner sa victime quand la mémoire est épuisée (OOM, pour Out Of Memory).

Montrons ce que ça donne. Une équipe prudente avait fixé, pour chaque conteneur, une request égale à la limit : son Pod était Guaranteed, protégé jusqu'au bout. Elle adopte le budget Pod de l'exemple, 768 Mi de request pour 1 Gi de limit. Son Pod devient Burstable. À la prochaine pression mémoire sur le nœud, il devient candidat au sacrifice avant ses voisins Guaranteed. Personne n'a touché au code applicatif, aucune alerte ne s'est déclenchée : la classe a simplement changé.

Ce n'est pas un défaut. C'est le prix de la mutualisation. Mais c'est un prix qui se décide, pas qui se découvre en post-mortem.

### Le swap change de règles

Second effet, plus discret : sur certains nœuds, un Pod qui swappait hier peut ne plus swapper du tout demain. Le swap, c'est cette zone de disque que le système utilise comme débordement de la mémoire vive. Le changement est confirmé par trois sources : l'avant-première dans sa section consacrée aux ruptures de compatibilité, le CHANGELOG rc.0 et le KEP.

Kubernetes propose un mode `LimitedSwap`, dans lequel seuls les Pods Burstable ont droit au swap, proportionnellement à leur request mémoire. En 1.38, sur les nœuds cgroup v2 ainsi configurés, le kubelet (l'agent Kubernetes présent sur chaque machine) calcule ce droit à partir de la mémoire déclarée au niveau du Pod. Il écrit ensuite les plafonds correspondants, pour le Pod comme pour chacun de ses conteneurs.

La conséquence la plus contre-intuitive tient en une phrase. Un Pod dont la request mémoire égale la limit au niveau Pod n'a plus aucun swap, conteneurs compris, même si l'un d'eux déclare une request inférieure à sa limit. Le KEP détaille le reste de la mécanique :

- **Pod éligible** : Burstable, request mémoire non nulle, request différente de la limit. Son plafond de swap est proportionnel à sa request mémoire.
- **Conteneur sans request ni limit** : plafond ouvert si le Pod porte une request, zéro sinon.
- **Conteneur dont la request est inférieure à la limit** : swap proportionnel à sa propre request.
- **Conteneur dont la request égale la limit, ou conteneur éphémère** (celui qu'on injecte pour déboguer) : zéro.

```mermaid
flowchart TD
    A{"Nœud cgroup v2 en mode LimitedSwap ?"}
    A -->|"non"| Z["Pas de swap : le changement ne s'applique pas"]
    A -->|"oui"| B{"Pod de classe Burstable ?"}
    B -->|"non"| N["Aucun swap pour le Pod ni pour ses conteneurs"]
    B -->|"oui"| C{"Request mémoire du Pod non nulle ?"}
    C -->|"non"| N
    C -->|"oui"| D{"Request différente de la limit au niveau Pod ?"}
    D -->|"non, request égale limit"| N
    D -->|"oui"| E["Swap du Pod proportionnel à sa request mémoire"]
    E --> F{"Règle appliquée à chaque conteneur"}
    F -->|"ni request ni limit"| G["Plafond ouvert, max"]
    F -->|"request inférieure à la limit"| H["Proportionnel à sa propre request"]
    F -->|"request égale limit, ou conteneur éphémère"| I["Zéro swap"]
    style N fill:#4a2b2b,stroke:#cc0000,stroke-width:2px,color:#fff
    style I fill:#4a2b2b,stroke:#cc0000,stroke-width:2px,color:#fff
    style E fill:#2a503a,stroke:#33cc33,stroke-width:2px,color:#fff
```

Le KEP présente ce comportement comme une correction de bug. Pour l'exploitant, c'est surtout un changement par rapport à la beta, qui a couru de la 1.34 à la 1.37. Un conteneur privé de swap peut heurter son plafond mémoire là où, hier, il se contentait de ralentir.

Qui est exposé ? Uniquement les nœuds qui activent réellement `LimitedSwap`. Sans swap configuré, rien ne change. Mais où active-t-on le swap, le plus souvent ? Sur les petits serveurs en périphérie, à mémoire contrainte. Précisément là où le budget Pod est le plus tentant. Vérifiez nœud par nœud, ne supposez rien.

![Nœud avec swap et Pod à zéro swap](https://storage.googleapis.com/wifirst-tech-blog.firebasestorage.app/images/kubernetes-138-pod-level-resources-kuberc-inline-2.png)
*Sur un nœud à mémoire contrainte, le swap se répartit désormais à partir du budget Pod : certains conteneurs n'y ont plus droit du tout.*

## kuberc : le poste d'admin fait enfin son ménage

Changement de décor : on quitte le nœud pour le poste de l'administrateur. kubectl, l'outil en ligne de commande de Kubernetes, s'appuie depuis toujours sur le kubeconfig. Ce format de fichier mélange deux choses très différentes. D'un côté, où sont les clusters et comment s'y authentifier. De l'autre, les préférences de l'humain au clavier. Résultat, chacun bricole ses alias dans son shell, et les bonnes pratiques d'une équipe vivent dans des scripts que personne ne relit.

kuberc sépare enfin les deux. Un fichier dédié porte les alias, les options par défaut de certaines commandes et, surtout, une politique : la liste des *credential plugins* autorisés. Ces plugins sont les exécutables que kubectl lance pour obtenir un jeton d'accès. Restreindre ceux qui ont le droit de tourner sur un poste d'admin, c'est fermer une porte que beaucoup ignorent avoir laissée ouverte.

Côté statut, le KEP-3104 affiche alpha en 1.33, beta en 1.34, stable en 1.38. Le CHANGELOG de l'alpha.3 est sans ambiguïté : "Kubectl: graduated `kuberc` support to stable." L'avant-première, elle, le donne attendu en stable.

L'avant-première annonce aussi deux points de rupture :

- **Le champ `name` disparaît** des entrées de la liste d'autorisation, dans la nouvelle API `kubectl.config.k8s.io/v1`. Remplacez-le par `command` dès maintenant : `name` est déprécié depuis la 1.36.
- **Deux variables d'environnement sont supprimées** : `KUBECTL_REMOTE_COMMAND_WEBSOCKETS` et `KUBECTL_PORT_FORWARD_WEBSOCKETS`. kubectl passe par WebSocket d'abord, avec repli sur SPDY, l'ancien protocole de streaming (KEP-4006). Les pipelines d'intégration continue qui les positionnent encore méritent un coup de balai.

Petite incohérence relevée par PerfectScale : l'exemple de l'avant-première utilise encore la version `v1beta1` de l'API. Fiez-vous à la documentation finale.

C'est la nouveauté la moins spectaculaire de la release. C'est aussi celle dont le rapport effort/bénéfice est le meilleur : elle se déploie sans toucher à un seul nœud.

## En marge : le gang scheduling n'est pas de ce voyage

> **Encadré : pas une nouveauté de la 1.38.**
>
> Certaines charges n'ont de sens que si tous leurs Pods démarrent ensemble. Un entraînement de modèle réparti sur huit machines ne fait rien avec cinq. Le *gang scheduling*, c'est la règle du restaurant qui ne vous installe que lorsque la table de huit est entièrement libre, plutôt que de laisser cinq convives occuper des chaises en attendant les trois autres. Tout ou rien.
>
> Ce mécanisme n'arrive pas avec la 1.38. Porté par le KEP-4671, il est passé en alpha en 1.35, en beta en 1.37, et vise le stable en 1.39. Il repose sur une feature gate (l'interrupteur qui active une fonctionnalité) nommée `GenericWorkload`, désactivée par défaut, et sur l'API `scheduling.k8s.io/v1beta1`. L'avant-première de la 1.38 n'en parle pas.
>
> Ce que la 1.38 apporte, d'après le CHANGELOG des versions candidates, tient surtout à l'intégration avec les Jobs, ces tâches qui s'exécutent puis se terminent. Le pont avec le contrôleur de Job, `WorkloadWithJob`, passe en beta, lui aussi désactivé par défaut. Suspendre un Job supprime désormais son groupe de Pods (le PodGroup) mais conserve l'objet Workload qui le décrit.
>
> En périphérie de ce chantier, un support alpha apparaît pour les Deployments, et la profondeur maximale des hiérarchies de groupes passe de 4 à 5 niveaux.
>
> Ma lecture : laboratoire oui, production non. Fairwinds jugeait déjà la beta de la 1.37 pas prête pour la production, et deux interrupteurs désactivés par défaut ne changent pas ce diagnostic. Si des manifestes en `v1alpha2` traînent depuis vos premiers essais, purgez-les : l'API a été refondue en 1.37.

Le calendrier des trois sujets, en un coup d'œil :

| Fonctionnalité | Alpha | Beta | Stable |
|---|---|---|---|
| Pod-level resources (KEP-2837) | avant 1.34 | 1.34 | 1.38 |
| kuberc (KEP-3104) | 1.33 | 1.34 | 1.38 |
| Gang scheduling (KEP-4671) | 1.35 | 1.37 | visé en 1.39 |

![Feuille de route des trois fonctionnalités](https://storage.googleapis.com/wifirst-tech-blog.firebasestorage.app/images/kubernetes-138-pod-level-resources-kuberc-inline-3.png)
*Trois trajectoires, trois rythmes : budget Pod et kuberc atteignent le stable en 1.38, le gang scheduling vise la version suivante.*

## Piloter la 1.38 comme un changement de politique, pas comme une mise à jour

Une précision de périmètre d'abord : le versant nœud et runtime de cette release, à commencer par le cgroup driver, a été traité dans l'article du 4 décembre, et je n'y reviens pas ici. Ce qui suit concerne le budget Pod. C'est un chantier de gouvernance autant que de technique, et voici la démarche que je recommande.

**1. Vérifier les prérequis, composant par composant.** Des nœuds Linux en cgroup v2, d'abord. Ensuite, la feature gate `PodLevelResources` concerne trois composants : le kubelet, le scheduler et l'API server doivent tous être en 1.38. Un cluster à moitié migré est un cluster incohérent.

Côté mise à l'échelle automatique, le KEP signale que le Cluster Autoscaler (qui ajoute ou retire des nœuds) et le HPA (Horizontal Pod Autoscaler, qui ajuste le nombre de Pods) doivent évoluer pour raisonner en budget Pod. Vérifiez ce que fait réellement la version que vous déployez.

**2. Prendre la photo de départ.** Listez les Pods qui embarquent des sidecars et leur classe QoS actuelle. Une commande suffit :

```bash
kubectl get pods -A -o custom-columns=NS:.metadata.namespace,POD:.metadata.name,QOS:.status.qosClass
```

Ajoutez-y la liste des nœuds qui activent le swap. Sans cette photo, impossible de savoir après coup ce qui a bougé.

**3. Écrire le contrat de budget.** C'est le point que tout le monde va sous-estimer. Dans beaucoup d'organisations, l'application appartient à une équipe produit, tandis que le proxy et l'agent de sécurité sont injectés automatiquement par les équipes plateforme et sécurité. Cette injection passe par des webhooks d'admission, ces crochets qui modifient un Pod à la volée au moment de sa création.

Avec un budget partagé, un sidecar gourmand consomme désormais la marge de l'application. Qui possède la limite du Pod ? Qui répond quand un compagnon la dévore ? Écrivez-le avant d'activer quoi que ce soit, puis testez vos webhooks d'injection sur des Pods qui portent un budget global.

**4. Canary par type de nœud.** Un pool en périphérie avec swap, un pool en périphérie sans swap, un pool cloud : trois comportements, trois canaries. Mesurez avant et après : requests agrégées face à l'usage réel, expulsions, OOMKills (les arrêts forcés pour mémoire épuisée), swap consommé. N'étendez que si les chiffres tiennent.

**5. Décider sur pièces.** Le go ou no-go se prend sur les release notes finales, en commençant par les entrées marquées *action required*. Deux autres annonces de l'avant-première méritent une ligne dans votre checklist.

La première : le partitionnement des équipements gérés par DRA (Dynamic Resource Allocation, l'API d'allocation des GPU et matériels spécialisés) est attendu en stable (KEP-4815).

La seconde : depuis la 1.37, les webhooks d'admission ne reçoivent plus les écritures virtuelles de TokenReview, SubjectAccessReview et objets voisins (gate `ExcludeAdmissionWebhookVirtualResources`, activée par défaut ; l'avant-première la rattache au KEP-5793). Ces objets servent aux vérifications d'identité et de droits. Si un moteur de politiques s'appuyait sur ce flux, il faut le savoir avant, pas après.

## Le Pod est le bon contrat, encore faut-il le signer

Ma position est nette. Le Pod est la bonne unité de budget. C'est ce qu'une équipe produit livre, ce qu'un site consomme, ce qu'on finit par refacturer. Pendant plus de dix ans, Kubernetes nous a fait budgéter des pièces détachées et payer l'addition de leurs pires jours. La 1.38 corrige ce contresens, et pour quiconque exploite des parcs denses en sidecars, c'est l'une des évolutions les plus utiles du projet depuis longtemps.

Mais il faut voir ce que la mutualisation déplace. Avant, le risque s'appelait gaspillage : invisible, coûteux, mais confortable. Après, il s'appelle contention. Plus de densité, mais un disjoncteur partagé, des classes QoS qui bougent et un swap qui obéit à de nouvelles règles. On échange une perte certaine contre un risque maîtrisable. C'est un bon échange, à condition de le maîtriser vraiment.

Voici l'ordre que je retiens. kuberc d'abord : remplacer `name` par `command` et nettoyer les variables WebSocket, c'est faisable dès cette semaine, sans risque pour les nœuds. Le budget Pod ensuite, en canary, en commençant par les Pods les plus chargés en sidecars sur des nœuds sans swap. Les nœuds en `LimitedSwap` en dernier, une fois les mesures en main. Le gang scheduling, enfin, reste au laboratoire.

Je préfère un parc qui reste un mois de plus en 1.37 avec un inventaire propre qu'un parc passé en 1.38 dont personne ne sait plus quelle classe QoS portent ses Pods. La 1.38 ne vous fera pas économiser un seul mébioctet. Elle vous donne le droit d'arrêter d'en gaspiller. Entre les deux, il y a une mesure, avant et après.

---

_Vues personnelles, pas position Wifirst._

## Sources

1. Kubernetes Blog, *Kubernetes v1.38 Sneak Peek* (2026-11-23) : https://kubernetes.io/blog/2026/11/23/kubernetes-v1-38-sneak-peek/
2. CHANGELOG-1.38.md (branche master, sections jusqu'à v1.38.0-rc.1) : https://raw.githubusercontent.com/kubernetes/kubernetes/master/CHANGELOG/CHANGELOG-1.38.md
3. KEP-2837, *Pod Level Resource Specifications* (README et kep.yaml) : https://raw.githubusercontent.com/kubernetes/enhancements/master/keps/sig-node/2837-pod-level-resource-spec/README.md et https://raw.githubusercontent.com/kubernetes/enhancements/master/keps/sig-node/2837-pod-level-resource-spec/kep.yaml
4. KEP-3104, *Introduce kuberc* (kep.yaml) : https://raw.githubusercontent.com/kubernetes/enhancements/master/keps/sig-cli/3104-introduce-kuberc/kep.yaml
5. KEP-4671, *Gang Scheduling* (kep.yaml) : https://raw.githubusercontent.com/kubernetes/enhancements/master/keps/sig-scheduling/4671-gang-scheduling/kep.yaml
6. Kubernetes Docs, *PodGroup API* : https://kubernetes.io/docs/concepts/workloads/podgroup-api/
7. Kubernetes Blog, *Kubernetes v1.37: Advancing Workload-Aware Scheduling* (2026-09-08) : https://kubernetes.io/blog/2026/09/08/kubernetes-v1-37-advancing-workload-aware-scheduling/
8. Kubernetes Blog, *Kubernetes v1.34: Pod Level Resources Graduated to Beta* (2025-09-22) : https://kubernetes.io/blog/2025/09/22/kubernetes-v1-34-pod-level-resources/
9. PerfectScale, *Kubernetes 1.38 Preview: Features, Deprecations, and Upgrade Risks* (2026-11-26) : https://www.perfectscale.io/blog/kubernetes-v1-38-sneak-peek
10. Linuxiac, *Kubernetes 1.38 Set to Improve Resource Management and Pod Evictions* (2026-11-23) : https://linuxiac.com/kubernetes-1-38-set-to-improve-resource-management-and-pod-evictions/
11. Fairwinds, *Kubernetes 1.37 is here: pod rightsizing, DRA and gang scheduling* : https://www.fairwinds.com/blog/kubernetes-1.37-is-here-pod-rightsizing-dra-and-gang-scheduling
