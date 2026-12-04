## Le nœud qui n'existait pas

Imaginez un petit serveur posé dans le local technique d'un hôtel, coincé entre la baie de brassage et le tableau électrique. Une mise à jour planifiée le redémarre à trois heures du matin. Les voyants se rallument, la machine répond au ping. Et pourtant, côté orchestration, rien. Pas d'alerte, pas de statut dégradé, pas de ligne rouge sur le tableau de bord. La machine n'a jamais rejoint son cluster : pour Kubernetes, elle n'existe pas.

Ce scénario n'a rien d'exotique pour qui fait tourner des conteneurs hors du datacenter. Hôtellerie, retail, sites d'entreprise : les flottes en périphérie se comptent en dizaines ou en centaines de petits nœuds, installés à partir d'images figées que personne ne retouche tant que tout fonctionne. Pour ces parcs, un nœud qui ne revient pas, c'est un ticket, parfois un déplacement, toujours de la marge qui s'évapore.

Pourquoi en parler maintenant ? Le 23 novembre, le projet Kubernetes a publié l'avant-première de sa version 1.38, attendue le 16 décembre. On y lit que l'agent installé sur chaque machine (le kubelet) refusera de démarrer si le moteur d'exécution des conteneurs (le runtime) ne sait pas lui dicter un réglage clé. Problème : le code qui implémente ce changement n'est toujours pas fusionné, et une proposition de report à la 1.39 est sur la table.

La direction est certaine. La date ne l'est pas. Mieux vaut s'y préparer maintenant que le soir où la release tombera.

## Deux musiciens, un seul diapason

Pour comprendre l'enjeu, il faut descendre d'un étage, dans le noyau Linux. Chaque conteneur vit dans un groupe de contrôle (cgroup), le mécanisme qui plafonne le CPU et la mémoire qu'un ensemble de processus peut consommer. Ces groupes forment une arborescence, et quelqu'un doit la gérer. Soit systemd, le gestionnaire de démarrage de la plupart des distributions. Soit une écriture directe dans le système de fichiers des cgroups, le mode dit cgroupfs. Ce choix porte un nom : le *cgroup driver*.

Toute la difficulté tient en une phrase. Le kubelet et le runtime doivent faire le même choix, et chacun avait historiquement sa propre ligne de configuration pour le déclarer. Côté kubelet, le champ `cgroupDriver` ou l'option `--cgroup-driver`. Côté containerd, le booléen `SystemdCgroup`. Deux fichiers, parfois deux équipes, une seule vérité attendue.

C'est un duo où le pianiste et le violoniste accordent chacun leur instrument dans leur coin, en espérant tomber sur la même note. Tant que tout va bien, personne ne remarque rien. Le jour où l'un des deux change de diapason, la fausse note devient très difficile à localiser.

La réponse du projet s'appelle KEP-4033, une Kubernetes Enhancement Proposal (le format des propositions d'évolution du projet), intitulée *Discover cgroup driver from CRI*. Le principe : nommer un seul chef d'orchestre, et ce sera le runtime. Le kubelet l'interroge via un nouvel appel de la CRI (Container Runtime Interface, le contrat qui relie les deux), baptisé `RuntimeConfig`, qui répond `SYSTEMD` ou `CGROUPFS`.

Le mécanisme a suivi le parcours classique : alpha en 1.28, beta en 1.31, stable en 1.34, annoncée sur le blog du projet en septembre 2025. Trois règles en découlent, et elles comptent pour l'exploitation. La réponse du runtime prime sur la configuration locale du kubelet. Elle est lue une seule fois, avant l'initialisation du gestionnaire de conteneurs, et jamais rafraîchie ensuite. Enfin, changer de driver impose de vider les pods et de redémarrer le kubelet, ce qui revient en pratique à redémarrer le nœud.

### Ce qui existe déjà, ce qui disparaît

Reste la question du filet de sécurité. Que se passe-t-il quand le runtime est trop ancien pour connaître `RuntimeConfig` ?

Aujourd'hui, le kubelet tente l'appel trois fois. Sur une erreur classique (runtime pas encore démarré, socket absente), il attend deux secondes et réessaie. Au troisième échec, il s'arrête net. Mais si le runtime répond `Unimplemented`, autrement dit qu'il ne connaît pas la question, le kubelet retombe sur sa configuration locale et le signale via une métrique de dépréciation. C'est ce chemin de repli, le *fallback*, que l'avant-première annonce fermer en 1.38.

Une nuance mérite d'être posée, car elle a été vérifiée dans le code des branches `release-1.37` et `master` : l'obligation d'avoir le runtime démarré avant le kubelet est déjà une réalité. La fenêtre de tolérance tient en quelques secondes de retry. L'avant-première de la 1.38 le formule ainsi : "v1.38 nodes will essentially require that your container runtime is running before the kubelet starts [...] if the kubelet can't get the cgroup driver from the runtime even after retrying, it will exit with an error before even registering the node."

La première moitié de cette phrase décrit déjà le présent. La vraie nouveauté, c'est la disparition du repli pour les runtimes anciens.

```mermaid
sequenceDiagram
    autonumber
    participant S as systemd
    participant R as Runtime containerd ou CRI-O
    participant K as kubelet
    participant A as API server
    S->>R: démarrage, socket CRI prête
    S->>K: démarrage, après le runtime
    K->>R: appel RuntimeConfig, 3 essais espacés de 2 s
    alt runtime récent, containerd 2.0+ ou CRI-O 1.28+
        R-->>K: cgroup_driver SYSTEMD ou CGROUPFS
        K->>A: enregistrement du Node
    else runtime ancien, réponse Unimplemented
        R-->>K: Unimplemented
        Note over K: actuellement, repli sur cgroupDriver local<br/>1.38 annoncée, refus sauf gate LegacyCgroupDriverFallback<br/>report en 1.39 en discussion
    else runtime indisponible
        K--xS: arrêt avant enregistrement du Node
    end
```

![Deux engrenages qui s’alignent : le runtime et le kubelet partagent un même cgroup driver](https://storage.googleapis.com/wifirst-tech-blog.firebasestorage.app/images/kubernetes-138-cgroup-driver-runtime-fallback-inline-1.png)
*Le runtime donne la note, le kubelet s'accorde : la fin programmée de la double configuration du cgroup driver.*

## Annoncé pour 1.38, pas encore écrit dans le code

Sur le papier, l'avant-première est limpide. Le champ `cgroupDriver` y est déclaré déprécié, et "the kubelet will actually reject it unless you reactivate the legacy mechanism by enabling the (temporary) LegacyCgroupDriverFallback feature gate". Une feature gate, c'est un interrupteur de fonctionnalité que l'on active dans la configuration du kubelet. Côté installation, kubeadm (l'outil officiel de création de clusters) cesserait de positionner `cgroupDriver: systemd` par défaut, et son contrôle préalable remonterait une erreur si le runtime ne supporte pas l'appel.

Sur le terrain, le tableau est moins net. Le document précise lui-même, pour ses fonctionnalités mises en avant, "This is not a commitment", même si le bloc consacré aux ruptures de compatibilité est présenté comme planifié. Et le code raconte une autre histoire.

La pull request (PR) qui porte le changement, kubernetes/kubernetes#136731, intitulée *kubelet: disable cgroupDriver fallback by default*, a été ouverte le 4 février 2026. Au 4 décembre, elle n'est toujours pas fusionnée. Son jalon v1.38, posé le 17 novembre, a été retiré le 25.

Le lendemain, une PR sœur est apparue : #144484, *Defer removal of cgroupDriver fallback to a future release*. Elle écrit noir sur blanc que #136731 "is postponed to 1.39". Elle décale le label de la métrique de dépréciation de 1.38.0 à 1.39.0 et remplace l'avertissement de kubeadm par un générique "a future release". Elle a reçu un premier feu vert de relecture, mais attend encore l'approbation des responsables du code kubelet. Elle non plus n'est pas fusionnée, bien qu'elle porte le jalon v1.38 depuis le 30 novembre.

Un contrôle direct du code, le 4 décembre au matin sur la branche principale, confirme ce flottement. La gate `LegacyCgroupDriverFallback` n'y existe pas. L'ancienne gate `KubeletCgroupDriverFromCRI` y figure toujours, verrouillée en disponibilité générale (GA). Le repli sur `Unimplemented` est toujours là, avec son label "1.38.0". Le journal des modifications de la 1.38 s'arrête à la beta.0 et ne dit pas un mot du sujet. Le gel du code, lui, était fixé aux 16 et 17 novembre.

Ajoutez à cela une couverture presse (Linuxiac, PerfectScale) qui recopie l'avant-première sans mentionner le report, et vous obtenez la recette classique d'une fausse certitude.

### Une échéance qui glisse depuis plus d'un an

Ce n'est pas la première fois que la date bouge. En septembre 2025, le blog du projet annonçait que la dernière version supportant containerd 1.x serait la 1.35, avec un retrait en 1.36.0. Le KEP, lui, écrit 1.38. Dans le code, le label de la métrique est passé de "1.37.0" sur la branche `release-1.36` à "1.38.0" sur `release-1.37` et `master`. La PR de report propose 1.39. Quatre échéances différentes en un peu plus d'un an.

Ma lecture est simple. La trajectoire est irréversible : la documentation officielle de la 1.37 l'écrit sans détour, "In a future release of Kubernetes, this fallback behavior will be dropped, and older versions of containerd will fail with newer kubelets." Le calendrier, lui, est élastique. Qui planifie sur la date se fera surprendre, dans un sens ou dans l'autre. Qui planifie sur la trajectoire sera prêt quelle que soit l'issue du 16 décembre.

## La vraie exposition : la flotte qui dort en périphérie

Le cluster central, bien outillé, mis à jour par pipeline, n'est probablement pas le sujet. Le risque se loge dans la flotte hétérogène. Nœuds edge, systèmes d'exploitation figés, runtimes installés depuis les paquets de la distribution, image de référence construite il y a dix-huit mois et clonée depuis sur chaque nouveau site.

Prenons un cas concret. Debian 12 (bookworm) livre containerd 1.6.20 dans ses dépôts. Tout nœud installé avec le paquet de la distribution tombe donc dans la population qui répond `Unimplemented`. Côté Ubuntu, les versions varient selon les dépôts activés : à vérifier nœud par nœud, pas à supposer.

Le calendrier de containerd rend la situation encore plus nette. La branche 1.7 est en fin de vie depuis le 30 septembre 2026. La 2.0, branche à support long (LTS, Long Term Support), tient jusqu'en mars 2027, mais en support étendu, centré sur Kubernetes 1.33. La 2.3, autre LTS, court d'avril 2026 à avril 2028 et cible Kubernetes 1.35 à 1.37. La 2.4 est active depuis septembre.

Autrement dit, un nœud encore en containerd 1.x tourne déjà sur un runtime sans support amont. Le kubelet ne crée pas la dette. Il la rend visible.

### Deux populations, deux remèdes

La première population regroupe les runtimes trop anciens, qui répondent `Unimplemented`. Ce sont eux que vise le changement annoncé, et la gate `LegacyCgroupDriverFallback`, si elle sort, leur offrira un répit.

La seconde regroupe les runtimes absents ou lents au démarrage, à cause d'un ordre d'unités systemd mal posé ou d'une socket CRI pas encore prête. Ceux-là sont déjà exposés aujourd'hui. Et la note de version de la PR #136731 est explicite : le contournement par la gate ne couvre pas un runtime indisponible.

### Une panne qui ne fait pas de bruit

Le plus traître, c'est le mode de panne. Le kubelet s'arrête *avant* d'enregistrer le nœud. Il n'y a donc pas d'objet Node en état NotReady à surveiller, pas d'événement dans l'API, rien pour déclencher vos alertes habituelles. Le KEP décrit d'ailleurs le risque comme un "node either entering a NotReady state or failing to register during cluster bootstrap". Le seul témoin se trouve dans `journalctl -u kubelet`, sur la machine elle-même.

Conséquence pratique : une supervision qui compare l'inventaire attendu aux nœuds réellement enregistrés devient indispensable. Surveiller les nœuds malades ne suffit plus, il faut surveiller les absents.

### Le piège de la mise à niveau elle-même

Dernier piège, plus subtil. Dès que containerd passe en 2.x, c'est sa configuration qui devient l'autorité. Or containerd choisit son driver selon une logique précise : il retient le premier profil d'exécution (runtime handler) basé sur runc, l'exécuteur de bas niveau, qui définit `SystemdCgroup`, en commençant par le profil par défaut puis par ordre alphabétique. À défaut, il regarde si systemd tourne.

Le hic : `SystemdCgroup` est un booléen à false par défaut. Résultat, containerd ne peut pas distinguer un choix explicite d'un oubli, du moins selon la description de la PR d'origine en 2023, qui a pu évoluer depuis. Un réglage négligé dans la config containerd peut ainsi se transformer en changement de driver sur un nœud déjà joint. La documentation officielle qualifie ce changement de "a sensitive operation" et recommande de remplacer ou de réinstaller le nœud via l'automatisation.

![Un nœud edge dans le local technique d’un hôtel](https://storage.googleapis.com/wifirst-tech-blog.firebasestorage.app/images/kubernetes-138-cgroup-driver-runtime-fallback-inline-2.png)
*En périphérie, un nœud qui ne rejoint pas son cluster se traduit vite par une intervention sur site.*

## Diagnostiquer le nœud fantôme, puis s'en prémunir

Quand un nœud manque à l'appel après une mise à jour, l'arbre de décision est court. Il commence toujours au même endroit : les journaux du kubelet, sur la machine.

```mermaid
flowchart TD
    A["Node absent après upgrade"] --> B{"journalctl -u kubelet"}
    B -->|"erreur RuntimeConfig ou connexion CRI"| C{"Runtime actif ?"}
    C -->|"non"| D["Corriger l'ordre des unités systemd et attendre la socket CRI"]
    C -->|"oui"| E{"crictl info : RuntimeConfig répond ?"}
    E -->|"Unimplemented"| F["Runtime trop ancien, containerd 1.x"]
    F --> G["Upgrader vers containerd 2.0+ ou CRI-O 1.28+<br/>gate temporaire seulement si elle existe"]
    E -->|"répond"| H["Vérifier le driver du runtime face à l'init systemd"]
    B -->|"cgroupDriver rejeté"| I["Retirer cgroupDriver de la config kubelet"]
    B -->|"autre erreur"| J["Nœud en cgroup v1 : vérifier failCgroupV1"]
    style A fill:#2b3a42,stroke:#00a8cc,stroke-width:2px,color:#fff
    style F fill:#4a2b2b,stroke:#cc0000,stroke-width:2px,color:#fff
```

Mieux vaut évidemment ne jamais avoir à parcourir cet arbre en production. Voici la checklist que je recommande, à adapter à chaque parc.

**Avant de toucher au kubelet**

- **Inventorier les runtimes, nœud par nœud.** `crictl version` et `crictl info` suffisent (le KEP cite `crictl info` pour vérifier le support de l'appel). Cible : containerd 2.0 ou plus, CRI-O 1.28 ou plus.
- **Alerter sur la métrique de perte de support CRI.** Le blog Kubernetes la nomme `kubelet_cri_losing_support`, le KEP `cri_losing_support` : vérifiez le nom réellement exposé chez vous. Ignorez son label de version, il a déjà bougé plusieurs fois. Selon le KEP, son absence signifie que le fallback n'est pas utilisé.
- **Traquer la configuration résiduelle.** `cgroupDriver` et `--cgroup-driver` dans `/var/lib/kubelet/config.yaml`, dans les drop-ins systemd, dans les templates kubeadm ou Ansible. Planifiez leur retrait, et ne comptez plus sur le défaut `systemd` de kubeadm.
- **Aligner le runtime sur l'init.** Sur un nœud systemd en cgroup v2 : `SystemdCgroup = true` dans containerd, en vérifiant l'ordre des runtime handlers, puisque c'est le premier basé sur runc qui fait foi.
- **Verrouiller l'ordre de démarrage.** Une unit kubelet avec `After=` et `Requires=` sur celle du runtime, plus une attente explicite de la socket CRI. Le retry actuel (trois essais, deux secondes d'écart) n'est pas une stratégie. Testez un vrai démarrage à froid.

**Pendant la mise à niveau**

- **Runtime d'abord, kubelet ensuite.** Jamais l'inverse.
- **Pas de changement de driver en place.** On remplace ou on réinstalle le nœud, comme le recommande la documentation.
- **La gate est une dette datée.** Si `LegacyCgroupDriverFallback` sort, elle se trace avec une échéance et un propriétaire. Elle ne sauvera de toute façon pas un runtime absent.
- **Canary par type d'image et par site**, avec un rollback (ancien kubelet, ancienne config) testé avant l'incident, pas pendant.
- **Ne rien conclure de la beta.0** : au 4 décembre, la gate n'existe pas encore dans le code de la branche principale.

**Le 16 décembre**

- **Go ou no-go sur pièces** : release notes 1.38 (entrées marquées *action required*), page des feature gates 1.38, état final des PR #136731 et #144484.

## Dans le même train 1.38

Le cgroup driver n'est pas le seul sujet côté nœuds. Trois points à surveiller, sous réserve des notes de version finales.

Les ressources au niveau du Pod (KEP-2837), qui fixent un budget CPU et mémoire pour le Pod entier plutôt que conteneur par conteneur, sont "expected to graduate to stable in v1.38" selon l'avant-première. Piège à connaître : sur les nœuds cgroup v2 en `LimitedSwap`, le kubelet 1.38 calculera le swap à partir de la mémoire déclarée au niveau du Pod. Un Pod dont la request égale la limit à ce niveau n'aura aucun swap, ni pour lui ni pour ses conteneurs. Et ce, même si l'un d'eux a une request inférieure à sa limit.

L'API EvictionRequest (KEP-4563) arrive en alpha, derrière la gate `EvictionRequestAPI`, sans remplacer les PodDisruptionBudgets (les budgets d'interruption qui protègent la disponibilité d'une application). Alpha signifie hors production.

Enfin, depuis la 1.35, le kubelet refuse de démarrer sur cgroup v1 sauf avec `failCgroupV1: false`. L'option reste en 1.38, son retrait viendra plus tard (KEP-5573). Les nœuds qui vivent sous cette dérogation cumulent deux dettes.

## Le runtime est une dépendance versionnée, pas un détail de nœud

Voici ma position. Pendant des années, on a traité le runtime comme de la plomberie : installé une fois par l'image de base, rarement mis à jour, absent des matrices de compatibilité qu'on présente en comité. Cette époque se termine, et pas seulement à cause de la 1.38.

Le KEP-4033 a fait du runtime la source de vérité unique sur une question structurante. La conséquence logique, c'est que sa version et son ordre de démarrage deviennent des prérequis d'upgrade au même titre que la version du control plane. Ils doivent figurer dans la même matrice, être testés sur les mêmes canaries, passer par la même revue go ou no-go.

![Feuille de route du KEP-4033, dernière étape incertaine](https://storage.googleapis.com/wifirst-tech-blog.firebasestorage.app/images/kubernetes-138-cgroup-driver-runtime-fallback-inline-3.png)
*Alpha en 1.28, beta en 1.31, stable en 1.34, puis fin du repli annoncée en 1.38 ou repoussée en 1.39 : la dernière étape reste floue, pas la destination.*

Que la rupture tombe le 16 décembre ou à la version suivante ne change presque rien au travail à faire. L'inventaire, l'alignement des configurations, l'ordre des unités systemd, la supervision des nœuds absents : tout cela est utile dès aujourd'hui, puisque le retry de quelques secondes existe déjà et que containerd 1.7 n'est plus maintenu depuis fin septembre. Le report éventuel en 1.39 n'est pas un sursis à consommer. C'est une fenêtre pour faire le travail proprement, nœud par nœud, plutôt qu'en urgence sur un parc qui ne répond plus.

Les équipes qui souffriront ne sont pas celles qui liront les release notes le 16 décembre. Ce sont celles qui découvriront le changement au premier redémarrage à froid d'un nœud oublié, dans un local technique, à trois heures du matin.

---

_Vues personnelles, pas position Wifirst._

## Sources

1. Kubernetes Blog, *Kubernetes v1.38 Sneak Peek* (2026-11-23) : https://kubernetes.io/blog/2026/11/23/kubernetes-v1-38-sneak-peek/
2. Linuxiac, *Kubernetes 1.38 Set to Improve Resource Management and Pod Evictions* (2026-11-23) : https://linuxiac.com/?p=223712
3. KEP-4033, *Discover cgroup driver from CRI* : https://www.kubernetes.dev/resources/keps/4033/ et https://raw.githubusercontent.com/kubernetes/enhancements/master/keps/sig-node/4033-group-driver-detection-over-cri/kep.yaml
4. Kubernetes Blog, *v1.34: Autoconfiguration for Node Cgroup Driver Goes GA* (2025-09-12) : https://kubernetes.io/blog/2025/09/12/kubernetes-v1-34-cri-cgroup-driver-lookup-now-GA/
5. kubernetes/kubernetes PR #136731, *kubelet: disable cgroupDriver fallback by default* : https://github.com/kubernetes/kubernetes/pull/136731
6. kubernetes/kubernetes PR #144484, *Defer removal of cgroupDriver fallback to a future release* : https://github.com/kubernetes/kubernetes/pull/144484
7. containerd PR #8722, *Implement RuntimeConfig CRI call* : https://github.com/containerd/containerd/pull/8722
8. containerd, page Releases : https://containerd.io/releases/
9. Kubernetes Docs, *Container Runtimes* (v1.37) : https://kubernetes.io/docs/setup/production-environment/container-runtimes/
10. Code source du kubelet : https://raw.githubusercontent.com/kubernetes/kubernetes/master/cmd/kubelet/app/server.go et https://raw.githubusercontent.com/kubernetes/kubernetes/master/pkg/features/kube_features.go
11. PerfectScale, *Kubernetes 1.38 Preview: Features, Deprecations, and Upgrade Risks* (2026-11-26) : https://www.perfectscale.io/blog/kubernetes-v1-38-sneak-peek
12. sig-release, *Kubernetes v1.38 Release Information* : https://github.com/kubernetes/sig-release/blob/master/releases/release-1.38/README.md
13. CHANGELOG-1.38.md (branche master) : https://raw.githubusercontent.com/kubernetes/kubernetes/master/CHANGELOG/CHANGELOG-1.38.md
14. KEP-2837 (Pod-level resources) : https://raw.githubusercontent.com/kubernetes/enhancements/master/keps/sig-node/2837-pod-level-resource-spec/kep.yaml et issue enhancements #4563 (EvictionRequest) : https://github.com/kubernetes/enhancements/issues/4563
15. Debian, paquet containerd (bookworm) : https://packages.debian.org/bookworm/containerd
