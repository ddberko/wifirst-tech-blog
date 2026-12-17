## La panne que personne ne doit voir

Un soir de séminaire, dans un hôtel de 300 chambres, la passerelle Internet du site tombe en panne. Si l'architecture est bien faite, personne ne le remarque. Un second routeur reprend l'adresse du premier en quelques secondes, les visioconférences continuent et le terminal de paiement du bar ne perd pas sa transaction. Cette bascule invisible repose depuis plus de vingt ans sur un protocole discret, VRRP (Virtual Router Redundancy Protocol). On le retrouve dans les magasins, les campus, les résidences étudiantes et les entrepôts : partout où un site ne peut pas se contenter d'une seule porte de sortie.

Quand on gère des centaines ou des milliers de sites, cette redondance ne se surveille plus à la main. Des outils d'automatisation interrogent les équipements, identifient le routeur actif, comptent les bascules et réveillent l'astreinte quand un site change de maître un peu trop souvent.

Le 9 décembre 2026, l'IETF (l'organisme qui normalise les protocoles d'Internet) a publié un nouveau standard, le RFC 10096. Il réécrit le modèle de données standard qui décrit cette bascule pour les machines : le mot « master » y disparaît au profit de « active ». Simple toilettage ? Pas tout à fait. Le texte assume de rompre la compatibilité, sans période de transition. Et ce qui m'intéresse, ce n'est pas tant le mot qui change que ce que ce changement révèle de notre façon de versionner les modèles de données réseau.

## Un routeur virtuel, deux machines et un formulaire

Le principe de VRRP tient en une image. Deux routeurs physiques se partagent une adresse IP virtuelle, celle que les terminaux du site utilisent comme passerelle. L'un des deux détient l'adresse et achemine le trafic, l'autre écoute. Le premier émet à intervalle régulier une annonce qui dit, en substance, « je suis toujours là ». Si ces annonces cessent pendant un délai donné, le second conclut que son partenaire est tombé et prend sa place.

Pendant longtemps, la documentation appelait le premier routeur « master » et le second « backup ». La version 3 du protocole, révisée en avril 2024 par le RFC 9568, parle désormais d'« Active Router » et de « Backup Router », dans le cadre de l'effort de l'IETF en faveur d'un langage inclusif. Sur le fil, le protocole n'a pas changé : seuls les mots ont changé.

Reste à décrire tout cela pour les machines. Si VRRP est le mécanisme, YANG est le formulaire : un langage qui définit la liste des cases qu'un équipement remplit quand on lui demande sa configuration ou son état. Quels champs existent, de quel type, rangés dans quelle arborescence. Ces formulaires circulent ensuite via NETCONF ou RESTCONF, deux protocoles de gestion standardisés qui permettent à un logiciel de lire et de modifier un routeur sans passer par sa ligne de commande.

Le premier modèle YANG standard pour VRRP date de mars 2018. C'est le RFC 8347, qui définit un module baptisé `ietf-vrrp`, couvrant les versions 2 et 3 du protocole. Son intérêt est d'être neutre : un formulaire unique, quel que soit le constructeur. Le RFC 10096 remplace ce module. Il en garde le nom, mais pas tout à fait le contenu.

## Onze renommages, un compteur élargi, une structure aplatie

Prenons une règle d'alerte banale. Elle s'abonne à la notification qui signale qu'un nouveau routeur a pris la main sur un groupe VRRP, et ouvre un ticket quand un site bascule plus de trois fois dans l'heure. Si elle a été écrite contre le modèle de 2018, elle écoute un événement nommé `vrrp-new-master-event`. Dans la révision 2026, cet événement s'appelle `vrrp-new-active-event`. La règle ne plantera pas. Elle se taira.

C'est ce genre de silence qu'il faut anticiper. La section 1.1 du RFC 10096 liste onze renommages, tous liés au mot « master ». Comme le leaf d'état et le leaf de notification portent le même nom, `new-master-reason`, cela donne dix identifiants distincts :

| Élément YANG | RFC 8347 (révision 2018-03-13) | RFC 10096 (révision 2026-12-09) |
|---|---|---|
| typedef | `new-master-reason-type` | `new-active-reason-type` |
| leaf | `new-master-reason` | `new-active-reason` |
| enum | `not-master` | `not-active` |
| identity | `master` | `active` |
| leaf | `master-down-interval` | `active-down-interval` |
| leaf (compteur) | `master-transitions` | `active-transitions` |
| notification | `vrrp-new-master-event` | `vrrp-new-active-event` |
| leaf de notification | `master-ip-address` | `active-ip-address` |
| leaf de notification | `new-master-reason` | `new-active-reason` |
| identity | `vrrp-event-master-timeout` | `vrrp-event-active-timeout` |
| identity | `vrrp-event-lower-priority-master` | `vrrp-event-lower-priority-active` |

L'identity `backup`, elle, reste en place. Pour un humain, ce tableau se lit en dix secondes. Pour un logiciel qui compare des chaînes de caractères, ce sont dix identifiants qui n'existent plus.

Deuxième changement, plus discret : le compteur de bascules `active-transitions` passe de 32 à 64 bits, pour s'aligner sur les autres compteurs VRRP du module. Sur le principe, rien à redire. Mais le type YANG change au passage (`counter32` devient `counter64`), et un collecteur qui déclare strictement le type de ses métriques doit en être informé. Sinon, il risque de rejeter la série ou de la scinder en deux.

Troisième changement, le plus subtil. En 2018, l'intervalle d'annonce IPv4 était rangé dans une structure conditionnelle à deux branches, un `choice` dans le jargon YANG. Une branche pour VRRP v2, en secondes (`advertise-interval-sec`, de 1 à 254, valeur par défaut 1). Une autre pour v3, en centièmes de seconde (`advertise-interval-centi-sec`, de 1 à 4095, valeur par défaut 100). Le RFC 10096 supprime cette structure : les deux champs deviennent des enfants directs de l'instance VRRP, chacun activé selon la version du protocole.

![INLINE 1](https://storage.googleapis.com/wifirst-tech-blog.firebasestorage.app/images/rfc-10096-vrrp-yang-dix-renommages-inline-1.png)
*Avant, l'intervalle d'annonce IPv4 vivait dans une structure à deux branches. Le RFC 10096 l'aplatit en deux champs voisins.*

La section 6.1 du RFC détaille les effets, et ils sont plus fins qu'il n'y paraît. Un `choice` n'apparaît jamais dans les données échangées : l'encodage de la configuration et de l'état reste donc identique. Ce qui change, c'est le chemin qui désigne ces champs dans le schéma. Toute « deviation » (la déclaration par laquelle un constructeur signale qu'il s'écarte du modèle standard) ou toute augmentation qui visait ces champs selon l'ancien chemin doit être réécrite.

Dernier effet, presque anecdotique. L'ancien `choice` n'avait pas de branche par défaut, si bien que les valeurs par défaut de l'intervalle n'étaient jamais appliquées en IPv4. Désormais, un client qui demande toutes les valeurs, implicites comprises (le mode `report-all` défini par le RFC 6243), verra apparaître l'intervalle par défaut sur les instances IPv4, comme c'était déjà le cas en IPv6. Le RFC n'attend aucun changement de comportement du protocole. Mais une donnée qui surgit dans un export où elle n'existait pas, c'est exactement ce qui fait échouer un test de non-régression un vendredi soir.

Le texte ajoute enfin deux éléments. Un champ `effective-priority` expose la priorité réelle d'un routeur, en tenant compte du fait qu'il possède ou non l'adresse virtuelle : c'est la valeur à regarder pour comprendre une élection inattendue. Une identité d'erreur `invalid-type-error` accompagne par ailleurs le compteur des paquets de type invalide.

## Même nom, autre schéma : la révision comme seul repère

Imaginez une ville qui renomme une dizaine de rues en conservant le même code postal. Le facteur qui trie son courrier par code postal arrive dans le bon quartier, sans la moindre alerte. C'est une fois sur place qu'il cherche la rue du Master et ne la trouve plus. Le RFC 10096 fait exactement cela.

Le module garde son nom, `ietf-vrrp`, et son namespace, `urn:ietf:params:xml:ns:yang:ietf-vrrp`. Le namespace est l'identifiant unique qui permet à un outil de savoir à quel modèle appartient une donnée : c'est le code postal. L'IANA, le registre qui gère les identifiants des protocoles Internet, a simplement fait pointer cet enregistrement vers le nouveau RFC. Seule la date de révision distingue les deux versions : 2018-03-13 pour l'ancienne, 2026-12-09 pour la nouvelle.

Le RFC ne s'en cache pas. Sa section 6.1 reconnaît que ces changements « are not backward-compatible » au regard des règles du RFC 7950, la spécification du langage YANG. La pratique habituelle consiste à étaler une rupture sur plusieurs étapes : on marque un élément comme déprécié, puis obsolète, puis on le retire. Ici, tout se fait en une seule itération. La justification tient en une phrase : d'après « numerous implementation polls », il n'existerait aucune implémentation du module `ietf-vrrp`.

Ces sondages ne sont pas vérifiables de l'extérieur, et je n'ai aucun moyen de faire mieux que le groupe de travail. Je prends donc l'affirmation pour ce qu'elle est : celle des auteurs. Mais sur le fond, la décision me paraît juste. Imposer des années de cohabitation entre `master-*` et `active-*` pour un modèle que personne n'aurait déployé, c'est rembourser une dette qui n'existe pas. Mieux vaut casser proprement maintenant qu'empiler des alias pendant une décennie.

Cette décision a pourtant un prix, simplement reporté ailleurs. Un outil qui identifie les données par namespace seul ne fera aucune différence entre un équipement « 2018 » et un équipement « 2026 ». La révision devient le seul repère fiable. Conséquence directe : « conforme RFC 10096 » sur une fiche produit ne veut rien dire sans la révision du module effectivement implémentée. Et, pour toute gamme qui exposait l'ancienne version, sans une date de migration.

## Le risque n'est pas dans le routeur, il est dans la tuyauterie

Soyons précis sur l'ampleur. Si le RFC dit vrai, aucun parc installé ne bascule du jour au lendemain, puisque personne n'utilisait `ietf-vrrp` en production. Je ne m'attends pas à une vague d'incidents en janvier. Le risque se loge ailleurs : dans les couches d'intégration que nous construisons tous au-dessus des équipements.

Un opérateur qui gère plusieurs constructeurs ne parle presque jamais un seul modèle. Il collecte des modèles natifs, propres à chaque fabricant, des modèles OpenConfig (un projet de modèles communs porté par de grands exploitants de réseau) et, parfois, des modèles IETF. Une couche de normalisation traduit ensuite ce mélange dans un vocabulaire unique, avant de l'écrire dans une base de séries temporelles qui alimente tableaux de bord et alertes.

```mermaid
graph LR
    subgraph "Sources de télémétrie"
        A["Modèle natif constructeur (master-reason)"]
        B["OpenConfig (openconfig-if-ip)"]
        C["ietf-vrrp révision 2018-03-13 (master-*)"]
        D["ietf-vrrp révision 2026-12-09 (active-*)"]
    end
    A -->|"NETCONF / RESTCONF"| N{"Couche de normalisation (clé : module + révision)"}
    B -->|"NETCONF / RESTCONF"| N
    C -->|"NETCONF / RESTCONF"| N
    D -->|"NETCONF / RESTCONF"| N
    N -->|"Vocabulaire pivot : active"| T[("Base de séries temporelles")]
    T --> R["Alerte : nouveau routeur actif"]
    T --> G["Tableau de bord : bascules par site"]
    style N fill:#4a2b2b,stroke:#cc0000,stroke-width:2px,color:#fff
    style T fill:#2b3a42,stroke:#00a8cc,stroke-width:2px,color:#fff
```
*Pipeline de télémétrie type, à titre d'illustration : c'est la couche de normalisation, pas le routeur, qui absorbe la refonte.*

Regardons ce que disent les sources publiques sur ces vocabulaires. Côté Cisco, le modèle natif opérationnel `Cisco-IOS-XE-vrrp-oper`, dans la copie publiée par NetConfCentral (révision 2021-03-01), définit un type `master-reason`, décrit comme la raison pour laquelle « this router became master of the VRRP group ». Cette copie peut dater, et je n'ai pas vérifié la révision courante chez Cisco.

Côté OpenConfig, `openconfig-if-ip.yang` (révision 2026-10-05) décrit encore la préemption comme la possibilité, pour un « higher priority backup router », de prendre la place d'un « lower priority master router ». Dans ses définitions VRRP, le vocabulaire « active » n'a pas encore fait son entrée.

Côté open source, la documentation de FRR, la suite de routage libre bien connue des équipes réseau, annonce une implémentation de VRRPv2 selon le RFC 3768 et de VRRPv3 selon le RFC 5798, sans citer le RFC 9568. Son dépôt contient un modèle YANG natif, `frr-vrrpd.yang`.

Un point mérite d'être dit clairement : si vous consommez OpenConfig ou un modèle natif, la refonte d'`ietf-vrrp` ne vous touche a priori pas. Personne ne vous oblige à renommer quoi que ce soit demain matin. Mais projetez votre base de télémétrie dans deux ans. « Master » côté natif, « master » dans les descriptions OpenConfig, « active » le jour où un équipement exposera la révision 2026. Trois vocabulaires pour une seule réalité physique.

Qui est réellement exposé ? Je vois quatre profils.

- **Les équipes qui ont pris le RFC 8347 comme vocabulaire pivot.** C'est une pratique saine : choisir le modèle IETF comme langue commune parce qu'il est neutre, même si aucun équipement ne l'implémente. Ces outils, schémas internes et jeux de tests parlent `master-*`.
- **Ceux qui maintiennent des deviations ou des augmentations** sur les chemins de l'ancien `choice` d'intervalle d'annonce.
- **Les collecteurs à typage strict**, que le passage du compteur en 64 bits peut surprendre.
- **Les tests de non-régression** qui comparent des exports complets et verront apparaître l'intervalle par défaut en IPv4.

![INLINE 2](https://storage.googleapis.com/wifirst-tech-blog.firebasestorage.app/images/rfc-10096-vrrp-yang-dix-renommages-inline-2.png)
*Dans un pipeline multi-modèles, une seule correspondance oubliée suffit à rendre une alerte muette.*

Ma recommandation est simple. Si vous avez un vocabulaire pivot, passez-le à `active` maintenant, même si aucun équipement ne vous y oblige encore. Et indexez vos tables de correspondance sur le couple module plus révision, jamais sur le module seul. Le jour où un constructeur livrera la révision 2026-12-09, vous ajouterez une ligne de configuration au lieu de refondre un schéma.

## Plus de trois ans pour changer un mot

Le calendrier de ce RFC raconte quelque chose sur le rythme de la normalisation. Le travail apparaît dans un draft individuel daté du 5 septembre 2023. Il devient un document du groupe de travail le 6 novembre 2024, puis enchaîne les révisions jusqu'à la version -23. Dernier appel du groupe de travail en janvier 2026. Transmission à l'IESG (l'instance qui valide les standards de l'IETF) en février. Dernier appel de l'IETF du 8 au 22 mai, approbation le 22 juin. Le texte passe ensuite cinq mois et demi dans la file de l'éditeur des RFC avant sa publication, le 9 décembre.

Les revues sont propres. Les YANG Doctors, l'équipe d'experts qui relit les modèles de données, ont rendu deux avis « Ready », en mars 2025 puis en avril 2026. La revue sécurité a conclu de même. La revue généraliste a répondu « Almost Ready », la revue opérations « Has Nits ». Rien qui ressemble à une controverse. Le processus a simplement pris le temps qu'il prend.

![INLINE 3](https://storage.googleapis.com/wifirst-tech-blog.firebasestorage.app/images/rfc-10096-vrrp-yang-dix-renommages-inline-3.png)
*Du draft individuel de septembre 2023 à la publication de décembre 2026 : le temps long de la normalisation.*

Le décalage le plus parlant est ailleurs. Le protocole a changé de vocabulaire en avril 2024 avec le RFC 9568, co-signé par Acee Lindem, qui édite aussi le RFC 10096. Le modèle de données suit en décembre 2026, plus de deux ans et demi plus tard. Les modèles natifs et OpenConfig, eux, n'ont aucune échéance commune. Pendant ce temps, les équipes d'exploitation composent avec des sources qui ne parlent pas la même langue.

Ce n'est la faute de personne. C'est la mécanique normale d'un écosystème où chaque couche, du protocole au modèle et du modèle au firmware, avance à son propre rythme. Mais c'est une raison de plus pour ne jamais confier à un namespace le rôle d'un numéro de version.

## Exigez la révision, pas le logo

Ma position est nette : le RFC 10096 est un bon texte, et sa décision de rupture est la bonne. Le danger n'est pas dans le standard. Il est dans la manière dont celui-ci sera cité dans les réponses aux appels d'offres et sur les fiches produit. « Supporte ietf-vrrp » ou « conforme RFC 10096 » sont des phrases qui, prises seules, n'engagent à rien.

Voici les questions que je poserais à tout fournisseur d'équipements ou de plateforme de supervision, qu'il s'appelle Cisco, Juniper, Arista ou autrement. Je n'ai pas de réponse publique vérifiée pour ces acteurs. C'est justement pour ça qu'il faut les poser.

1. **Quel modèle VRRP exposez-vous** en NETCONF ou RESTCONF : natif, OpenConfig, `ietf-vrrp` ? Si c'est `ietf-vrrp`, quelle révision exacte, et l'équipement l'annonce-t-il dans la liste des modules qu'il publie ?
2. **Si vous exposiez la révision 2018-03-13**, à quelle date passez-vous à 2026-12-09, et les deux révisions coexisteront-elles sur une même version logicielle ?
3. **Vos deviations** ciblent-elles les nouveaux chemins des intervalles d'annonce ?
4. **Le compteur `active-transitions`** est-il bien remonté en 64 bits ?
5. **Existe-t-il un mapping documenté** entre votre modèle natif, OpenConfig et `ietf-vrrp` ? Qui le maintient, et à quel rythme ?
6. **Comment l'écriture sur les instances VRRP est-elle restreinte ?** Le RFC rappelle que ces nœuds, s'ils sont accessibles sans autorisation, peuvent perturber le routage. Il recommande un transport sécurisé avec authentification mutuelle et le contrôle d'accès NACM (NETCONF Access Control Model).

Côté interne, trois réflexes suffisent. Une clé de normalisation qui combine module et révision. Un vocabulaire pivot aligné sur `active`. Des tests de non-régression qui couvrent le mode `report-all` et le type des compteurs. Rien de spectaculaire : de l'hygiène.

## Renommer est facile, versionner est un métier

Le RFC 10096 est un petit texte. Il retire un mot, aplatit une structure, élargit un compteur et ajoute un champ utile. Il ne fera tomber aucun réseau, et il n'a pas à s'excuser d'avoir tranché vite sur un modèle que ses auteurs jugent sans implémentation. Mais il rappelle une règle que l'automatisation pilotée par les modèles nous impose depuis le début : un nom de module n'est pas une version, et un namespace n'est pas un contrat.

Nous supervisons des milliers de passerelles redondantes à travers des couches de traduction successives. Le jour où l'une d'elles confondra deux révisions, l'alerte ne sonnera pas faux : elle ne sonnera pas du tout. Face à un fournisseur, la seule question qui compte tient donc en un mot. Vous supportez `ietf-vrrp` ? Lequel ?

## Sources

1. RFC 10096, « A YANG Data Model for the Virtual Router Redundancy Protocol (VRRP) » (texte) — https://www.rfc-editor.org/rfc/rfc10096.html
2. RFC 10096 (page d'information) — https://www.rfc-editor.org/info/rfc10096
3. RFC 8347 (modèle YANG VRRP, obsolète) — https://www.rfc-editor.org/rfc/rfc8347.html
4. RFC 9568 (VRRP version 3) — https://www.rfc-editor.org/rfc/rfc9568.html
5. Historique Datatracker de draft-ietf-rtgwg-vrrp-rfc8347bis — https://datatracker.ietf.org/doc/draft-ietf-rtgwg-vrrp-rfc8347bis/history/
6. draft-acee-rtgwg-vrrp-rfc8347bis-02 — https://www.ietf.org/archive/id/draft-acee-rtgwg-vrrp-rfc8347bis-02.html
7. openconfig-if-ip.yang (révision 2026-10-05) — https://raw.githubusercontent.com/openconfig/public/master/release/models/interfaces/openconfig-if-ip.yang
8. Documentation VRRP de FRR — https://docs.frrouting.org/en/latest/vrrp.html
9. Dépôt FRR, répertoire yang/ — https://github.com/FRRouting/frr/tree/master/yang
10. Cisco-IOS-XE-vrrp-oper, typedefs (copie NetConfCentral, révision 2021-03-01) — https://www.netconfcentral.org/modules/Cisco-IOS-XE-vrrp-oper/2021-03-01/typedefs/

---

_Vues personnelles, pas position Wifirst._
