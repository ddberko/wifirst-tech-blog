## Vingt millisecondes, 99,9 % et un PDF tout vert

Prenez un groupe hôtelier de 300 établissements. Son contrat de réseau inter-sites promet « 20 ms et 99,9 % ». Tous les soirs vers 19 h, à l'heure des arrivées, les terminaux de paiement de la réception rament et la visio avec le siège se fige. Le fournisseur, lui, envoie chaque mois un PDF où tous les voyants sont au vert. Qui a raison ? Impossible à dire. Personne n'a écrit où l'on mesure, sur quelle période, ni ce que « 20 ms » veut dire un soir d'affluence.

Le scénario est fictif, mais chaque DSI de réseau multi-sites en a vécu une variante : chaînes hôtelières, enseignes de distribution, résidences étudiantes, sièges reliés au cloud. La promesse de service se négocie en annexes Word et en tableurs, chaque fournisseur avec ses propres définitions. Comparer deux offres relève de l'archéologie.

Fin novembre, l'IETF (l'organisme qui normalise les protocoles d'Internet) a publié la [RFC 10064](https://www.rfc-editor.org/rfc/rfc10064.html). Une norme IETF décrit désormais, dans un format lisible par une machine, comment un client commande une « tranche » de réseau logique, un slice, avec des objectifs chiffrés : débit, latence, gigue, perte, disponibilité. C'est une vraie avancée. Mais à la lecture ligne à ligne, une asymétrie saute aux yeux. La commande est normalisée avec soin. La preuve, elle, reste hors du texte.

## Un formulaire Cerfa pour le réseau

Commençons par ce qui fonctionne. La RFC 10064 définit un module YANG nommé `ietf-network-slice-service`. YANG est un langage de modélisation : il décrit, case par case, ce qu'un système accepte en configuration et ce qu'il expose en lecture. Voyez-le comme un formulaire Cerfa pour le réseau. Chaque case a un nom, un type, des valeurs autorisées, et le logiciel d'en face la lit sans qu'un humain ait à réinterpréter le texte.

Le statut change tout. C'est un Proposed Standard, la voie normative de l'IETF, porté par le groupe de travail TEAS et signé par des ingénieurs de Huawei, Ciena et Cisco, avec des contributions de Telefónica et China Mobile. Le module a une révision unique, datée du 29 novembre 2026 et enregistrée à l'IANA (le registre des identifiants d'Internet). On est loin de la [RFC 10090 sur le SD-WAN](/rfc-10090-sd-wan-bgp-pas-un-octet-normalise), simple document d'information : ici, il y a un objet précis qu'un acheteur peut exiger et vérifier.

Un cadrage honnête s'impose. La RFC se présente comme un modèle de service client, placé à l'interface entre un client et le fournisseur d'un slice au sens de la [RFC 9543](https://www.rfc-editor.org/rfc/rfc9543.html), le cadre publié en mars 2024. Les usages qu'elle cite : 5G, vente en gros entre opérateurs, partage d'infrastructure, virtualisation des fonctions réseau, interconnexion de datacenters. Le WAN d'entreprise multi-sites n'y figure pas. L'appliquer à l'achat d'un WAN managé pour l'hôtellerie ou le retail, c'est ma lecture d'auteur, pas l'intention des rédacteurs. Et ce slice-là, construit sur les réseaux fixes des opérateurs, n'est pas le slicing des cœurs mobiles 5G [évoqué en octobre](/gsa-5g-sa-98-sur-390-preuve-avant-promesse-redcap-slicing).

### Ce que la commande sait dire

Un slice se décrit avec une poignée d'éléments : un identifiant, une description, des étiquettes. Puis au moins deux points de démarcation, les SDP (Service Demarcation Points), là où le service commence et s'arrête, côté routeur du client ou côté routeur de l'opérateur. Le module impose `min-elements 2` : un slice à un seul bout n'existe pas. Viennent ensuite les groupes de connexion, qui disent qui parle à qui, et une politique de niveau de service.

Cette politique mélange deux familles. Les SLO (Service Level Objectives) sont les objectifs mesurables. Le module en définit 13 types : trois de bande passante (sens unique, aller-retour, partagée), quatre de délai et quatre de variation de délai (maximum ou percentile, sens unique ou aller-retour), deux de perte de paquets. S'y ajoutent la disponibilité, en cinq paliers de 99 % à 99,9999 %, et la taille maximale de paquet (MTU). Les SLE (Service Level Expectations) couvrent ce que le client ne peut pas mesurer lui-même : sécurité (authentification, intégrité, chiffrement), isolation, taux d'occupation maximal, contraintes de chemin comme la diversité de routes.

Pour un réseau multi-sites, deux mécanismes comptent. La topologie, d'abord : point-à-point, multipoint, tout-à-tout par défaut, et un modèle en étoile (hub-and-spoke) qui épouse le schéma classique d'un siège ou d'un cloud relié à des centaines de sites. Le tri des flux, ensuite, par VLAN, préfixe IP, liste de contrôle d'accès ou marquage DSCP (le champ de priorité de l'en-tête IP).

L'exemple de l'annexe B.4 envoie le trafic marqué EF, la classe prioritaire, vers un gabarit « low-latency », et le reste vers le gabarit standard. Transposé à un hôtel : paiement et voix dans le gabarit tendu, Wi-Fi invité dans le standard. Ces gabarits (`slo-sle-templates`) forment un catalogue partagé entre client et fournisseur, où la portée la plus étroite l'emporte sur la plus large. Un piège à vérifier en recette : sans règle `match-any`, le trafic non apparié est abandonné. Le trafic hors profil aussi, sauf politique contraire convenue.

Reste `test-only`, à mes yeux l'élément le plus utile du texte. Le client envoie sa demande avec ce drapeau. Le contrôleur du fournisseur calcule le slice sans rien créer ni réserver, puis répond par un statut : « admin-up » si c'est faisable, « rejected » avec une raison sinon (ressources insuffisantes, contrainte violée). Ces statuts viennent de la RFC 9833, publiée en septembre 2025. En clair, un avenant se teste avant de se signer. Quand on ajoute quarante sites d'un coup, ce n'est pas un détail.

```mermaid
flowchart LR
    C["Système de gestion du client (OSS)"] -->|"slice-service + test-only"| N["Contrôleur de slice du fournisseur (NSC)"]
    N -->|"admin-up, ou rejected + raison"| C
    C -->|"commande réelle : SDP, groupes, gabarit SLO/SLE"| N
    N -->|"statut admin/oper + last-change"| C
    N -.->|"YANG-Push : délai, gigue, perte, débit"| C
    P["Sonde indépendante du client"] -.->|"mesure de bout en bout entre SDP"| C
```
*Le cycle de commande que permet la RFC 10064 : tester, commander, suivre. La seule flèche qui ne part pas du fournisseur est celle de la sonde, et la norme ne la décrit pas.*

### Deux aspérités et un calendrier qui en dit long

Le modèle a ses défauts de jeunesse. L'unité de chaque objectif est une chaîne de caractères libre (« Mbps », « milliseconds » dans les exemples), et la borne est un entier. L'interopérabilité repose donc sur une convention, pas sur un type, et un objectif sub-milliseconde oblige à changer d'unité. Éric Vyncke, membre de l'IESG (l'instance qui valide les normes de l'IETF), a d'ailleurs posé la question de l'entier.

Plus gênant : le texte annonce que les contraintes de chemin couvrent les « restrictions géographiques », mais le module ne contient aucune feuille pour les exprimer. Une exigence du type « mon trafic ne sort pas de l'Union européenne » n'a donc pas de case standard.

Le calendrier, ensuite. Premier brouillon le 29 septembre 2021. Approbation par l'IESG le 12 mai 2025, sans aucune objection bloquante au scrutin. Puis dix-huit mois dans la file de l'éditeur des RFC en état « MISSREF », c'est-à-dire en attente d'une référence normative pas encore publiée. Mon hypothèse, que la Datatracker de l'IETF n'écrit pas en toutes lettres : le texte attendait le brouillon devenu [RFC 10056](https://www.rfc-editor.org/rfc/rfc10056.html) (les types YANG communs de l'ingénierie de trafic), publié ce même mois de novembre et signalé dans le scrutin. Soit cinq ans et deux mois au total.

Conséquence directe pour un acheteur : tout ce qu'un équipementier a pu livrer avant fin novembre visait un brouillon, de la version -00 à la -26. « Supporte le draft » ne veut pas dire « supporte la RFC 10064, révision 2026-11-29 ».

![INLINE 1](https://storage.googleapis.com/wifirst-tech-blog.firebasestorage.app/images/rfc-10064-treize-objectifs-aucun-percentile-inline-1.png)
*La demande se règle au cadran près ; le tableau de bord censé la vérifier a perdu ses aiguilles.*

## Le thermomètre du frigoriste

Imaginez que vous commandiez une chambre froide garantie à 4 °C pendant 95 % du temps. Le frigoriste installe un thermomètre. Le sien. Il affiche la température de l'instant, sans enregistreur, sans dire où se trouve la sonde ni sur quelle période se calculent les 95 %. Ce thermomètre n'est pas faux. Il ne prouve simplement rien de ce que vous avez acheté.

C'est, à peu de chose près, ce que la RFC 10064 met dans sa partie relevé.

Le modèle expose trois conteneurs en lecture seule (`config false`, dans le jargon YANG). Pour chaque point de démarcation, `sdp-monitoring` remonte quatre valeurs : le débit entrant et sortant en bits par seconde, plus deux pourcentages. Pour les liaisons et les groupes de liaisons, `connectivity-construct-monitoring` et `connection-group-monitoring` remontent chacun huit feuilles reprises de la RFC 10056 : délai minimum, délai maximum, variation de délai et perte de paquets, en sens unique et en aller-retour. Les délais sont exprimés en microsecondes, la perte en pourcentage à cinq décimales. À chaque niveau s'ajoute un statut administratif et opérationnel, horodaté par `last-change`.

Pour recevoir ces valeurs, le module ne définit ni notification ni action propre. Il s'appuie sur l'abonnement générique YANG-Push (RFC 8639 et 8641). L'exemple de la RFC demande une mise à jour périodique de 500 centisecondes, soit une toutes les cinq secondes.

Voici maintenant ce qui manque, vérifié dans le module :

- **aucun percentile**, alors que quatre des treize objectifs commandables en sont un (un délai « à 95,000 % », par exemple) ;
- **aucune fenêtre** ni période de mesure ;
- **aucune méthode** ni point de vue : mesure active ou passive, depuis où, sur quel trafic ;
- **aucun indicateur de conformité** par objectif ;
- **aucune disponibilité mesurée**, seulement l'état opérationnel et la date de son dernier changement ;
- **aucun historique** : ce sont des jauges instantanées ;
- des pourcentages de bande passante dont la description ne dit pas par rapport à quoi ils se calculent ;
- ni crédit, ni pénalité, ni maintenance planifiée, ni prix, ni date d'expiration : ces termes n'apparaissent nulle part dans la RFC.

Ce n'est pas un oubli. C'est un choix d'architecture, posé dès le cadre. La RFC 9543 définit un SLO comme mesurable et précise qu'un client « can determine whether the provider is meeting the SLOs by performing measurements on the traffic ». Elle range les SLE (chiffrement, géographie, occupation) parmi ce que le client ne peut pas mesurer. Le monitoring de la RFC 10064 est donc ce que le contrôleur du fournisseur publie sur son propre état. La vérification est renvoyée au client.

L'IESG a vu le trou. Mahesh Jethanandani a demandé si le modèle pouvait exposer d'autres informations de supervision, en notant que les paquets rejetés par les politiques de qualité de service, en entrée comme en sortie, ne sont pas couverts. Et le brouillon [ONSEN](https://www.ietf.org/archive/id/draft-kbf-onsen-problem-statement-00.html), publié en juillet par Nokia, Intwine et China Telecom, dresse le même constat sur l'ensemble des modèles de service de l'IETF : « the information provided is often insufficient for operators to determine whether the service is functioning as intended ».

```mermaid
flowchart LR
    subgraph D["Demande : normalisée par la RFC 10064"]
        D1["13 types d'objectifs, dont 4 en percentile"]
        D2["Disponibilité : 99 % à 99,9999 %"]
        D3["SLE : sécurité, isolation, diversité"]
    end
    subgraph R["Relevé : publié par le fournisseur (config false)"]
        R1["min, max, variation, perte : jauges instantanées"]
        R2["Statut admin / oper + last-change"]
    end
    subgraph X["Preuve : hors du modèle"]
        X1["Méthode, fenêtre, percentile : contrat"]
        X2["VI / SVI, SLO statistiques : RFC 9544"]
        X3["Événements, exclusions, crédits : MEF 168"]
    end
    D1 -->|"aucun percentile remonté"| R1
    D2 -->|"aucune disponibilité mesurée"| R2
    D3 -.->|"non mesurable par le client"| X1
    R1 --> X2
    R2 --> X3
```
*Trois étages : la demande que la RFC normalise, le relevé que le fournisseur publie, la preuve qu'il faut aller chercher ailleurs.*

## La grille d'appel d'offres en trois colonnes

Comment transformer cette lecture en cahier des charges ? En trois colonnes : ce que la RFC permet d'exiger sur pièce, ce qu'il faut écrire au contrat, ce qu'il faut mesurer soi-même. Les clauses contractuelles détaillées, je les ai déjà passées en revue dans [l'article sur la mesure des SLA en campus NaaS](/campus-naas-12-md-usd-2030-qui-mesure-le-sla) ; je ne les répète pas ici.

### À exiger, vérifiable sur pièce

1. Le module `ietf-network-slice-service` à la révision 2026-11-29 ou plus récente, exposé en NETCONF ou RESTCONF (les deux protocoles standard de configuration à distance), en lecture **et** en écriture, avec la liste YANG-library du produit. Toute réponse qui parle de « draft » sans numéro de RFC doit être requalifiée.
2. La liste des types d'objectifs réellement implémentés parmi les treize, des paliers de disponibilité et des SLE supportés, avec les unités acceptées.
3. Le catalogue de gabarits récupérable par une simple requête GET, avec la règle de précédence et de surcharge documentée.
4. `test-only` disponible avant toute commande ou avenant, avec une raison de refus lisible.
5. La topologie adaptée (étoile vers le siège et le cloud, ou tout-à-tout) et le tri des flux par DSCP, VLAN ou préfixe, pour séparer le paiement du Wi-Fi invité.
6. L'abonnement YANG-Push aux feuilles de supervision et l'accès aux horodatages de changement d'état.
7. L'authentification mutuelle et un contrôle d'accès par rôle (NACM) sur l'API de commande.

Ce dernier point n'a rien de cosmétique. La section sécurité de la RFC impose un transport chiffré (SSH, TLS ou QUIC) avec authentification mutuelle, et liste les sous-arbres sensibles. Modifier un gabarit dégrade tous les slices futurs. Toucher un `slice-service` reconfigure des routeurs de l'opérateur. Les `service-tags`, eux, peuvent contenir des noms de clients. Une API qui commande votre réseau est une surface d'attaque, et elle mérite son propre chapitre.

![INLINE 2](https://storage.googleapis.com/wifirst-tech-blog.firebasestorage.app/images/rfc-10064-treize-objectifs-aucun-percentile-inline-2.png)
*Un siège, un cloud, des centaines de sites : chaque point de démarcation est l'endroit où la promesse commence, et celui où il faudra la mesurer.*

### À écrire au contrat, faute de case standard

La méthode et le point de mesure. La fenêtre d'évaluation. Le calcul des percentiles. La définition de la disponibilité, avec sa période et sa durée maximale d'indisponibilité : la RFC 9543 la cite comme usuelle, la RFC 10064 ne la porte pas. Les exclusions et les maintenances. Les crédits et pénalités. La restriction géographique, qui n'a pas de nœud. Le niveau d'isolation, puisque « dedicated » n'existe qu'en exemple d'annexe et que la seule identité standard, `traffic-isolation`, désigne une séparation par VPN. La vérification du chiffrement, que le client ne peut pas mesurer. La conservation et l'export des relevés bruts. Le prix, la durée, l'expiration.

C'est long. C'est surtout la partie qui décide de l'issue d'un litige.

### À instrumenter soi-même

Reste la preuve. Le seul moyen de vérifier un objectif de latence, c'est de mesurer le trafic entre deux points de démarcation avec un outil qui n'appartient pas au fournisseur : une sonde par site, ou au moins sur un échantillon de sites représentatifs.

Le vocabulaire existe déjà. La [RFC 9544](https://www.rfc-editor.org/rfc/rfc9544.html) (PAM, pour Precision Availability Metrics, mars 2024) a été écrite pour les services régis par des SLO et cite explicitement les slices de la RFC 9543. Elle découpe le temps en intervalles, typiquement d'une seconde selon la recommandation G.826 de l'UIT-T. Elle compte ceux qui violent l'objectif (VI) et ceux qui le violent sévèrement (SVI), puis en tire des ratios. Elle propose aussi des objectifs statistiques : 30 ms pour tout paquet, 25 ms pour 99,999 % d'entre eux, 20 ms pour 99 %. C'est exactement le langage qui manque au relevé de la RFC 10064.

Pour la couche financière, [MEF 168](https://www.mplify.net/wp-content/uploads/MEF-168.pdf) (février 2025) décrit l'automatisation des rapports de crédits SLA : objets « SLA Event », exclusions, réconciliation entre acheteur et vendeur. Son constat de départ mérite d'être cité : la production de ces rapports reste « a manual process in most telecoms ». L'API de supervision de performance LSO Legato « Grace », encore à l'état de brouillon de travail, vise la même couche.

![INLINE 3](https://storage.googleapis.com/wifirst-tech-blog.firebasestorage.app/images/rfc-10064-treize-objectifs-aucun-percentile-inline-3.png)
*Une sonde, une LED, un câble : la preuve d'un SLA tient souvent dans un boîtier que le fournisseur ne contrôle pas.*

## Exiger le module, écrire la mesure, brancher des sondes

L'état des lieux, franchement. Au 30 novembre, je n'ai trouvé aucun article de presse spécialisée ni aucune annonce d'implémentation de la RFC 10064, après des recherches côté Cisco, Huawei, Ciena et Nokia. Absence de résultat ne veut pas dire absence de produit, et la RFC a un jour. La seule trace d'implémentation retrouvée date du hackathon de l'IETF 116, autour de TeraFlow SDN : antérieure à la RFC, donc sur un brouillon.

Le terrain n'est pas exempt de critiques. ONSEN reproche aux modèles de service de l'IETF des paramètres nommés différemment d'un modèle à l'autre, des sémantiques divergentes (« cost, availability, or performance may be represented using different definitions ») et l'absence de dates d'activation ou d'expiration natives. Il cite même la version -26 du modèle de slice comme un chevauchement non résolu avec les modèles de service VPN existants. Quant au brouillon de Huawei qui relie un slice à ses ressources réalisées, il précise que ces correspondances restent internes, réservées à la supervision et au diagnostic. La réalisation est masquée au client par conception.

Côté marché, les chiffres dépendent de qui compte. TeleGeography (52 réponses, 13 entretiens) voit l'adoption du NaaS (le réseau consommé comme un service) stagner entre 15 et 17 %. ISG, auprès de 200 décideurs de grandes entreprises, trouve 61 % d'adoption « au moins partielle ». Populations et définitions diffèrent : inutile de les opposer. Retenons plutôt un frein listé par ISG, l'intégration. C'est précisément ce qu'un modèle de commande commun peut réduire.

Ma position tient en trois verbes. **Exiger** le module, à sa révision datée, en lecture et en écriture, et faire tourner `test-only` pendant la soutenance plutôt que croire une slide. **Écrire** la mesure au contrat, parce que le modèle n'en dit rien et ne prétend pas en dire quoi que ce soit. **Brancher** des sondes, calculer ses propres intervalles violés, et arriver à la revue trimestrielle avec ses chiffres.

Côté fournisseur, je préfère un client qui mesure à un client qui soupçonne. Un relevé indépendant tranche un désaccord en dix minutes. Un PDF tout vert opposé à une réception qui rame l'envenime pendant des mois. Mon pari : les opérateurs qui accepteront d'être mesurés sur des définitions écrites gagneront plus de contrats qu'ils n'en perdront.

La RFC 10064 a fait le plus dur côté langue : elle donne au client un bon de commande que la machine d'en face sait lire. Le procès-verbal de réception, personne ne l'écrira à sa place.

_Vues personnelles, pas position Wifirst._

## Sources

1. RFC 10064, « A YANG Data Model for the RFC 9543 Network Slice Service », IETF, Standards Track, novembre 2026 (module révision 2026-11-29) — https://www.rfc-editor.org/rfc/rfc10064.html (texte brut : https://www.rfc-editor.org/rfc/rfc10064.txt)
2. RFC 9543, « A Framework for Network Slices in Networks Built from IETF Technologies », IETF, Informational, mars 2024 — https://www.rfc-editor.org/rfc/rfc9543.html
3. RFC 9544, « Precision Availability Metrics (PAM) for Services Governed by Service Level Objectives (SLOs) », IETF, Informational, mars 2024 — https://www.rfc-editor.org/rfc/rfc9544.html
4. RFC 10056, types YANG communs pour l'ingénierie de trafic (obsolète la RFC 8776), IETF, Standards Track, novembre 2026 — https://www.rfc-editor.org/rfc/rfc10056.html
5. RFC 9833, modèle YANG commun pour les circuits d'accès, IETF, Standards Track, septembre 2025 — https://www.rfc-editor.org/rfc/rfc9833.html
6. IETF Datatracker, historique de draft-ietf-teas-ietf-network-slice-nbi-yang, consulté le 30 novembre 2026 — https://datatracker.ietf.org/doc/draft-ietf-teas-ietf-network-slice-nbi-yang/history/
7. IETF Datatracker, scrutin IESG de draft-ietf-teas-ietf-network-slice-nbi-yang, consulté le 30 novembre 2026 — https://datatracker.ietf.org/doc/draft-ietf-teas-ietf-network-slice-nbi-yang/ballot/
8. ONSEN Problem Statement (draft-kbf-onsen-problem-statement-00), brouillon IETF, 6 juillet 2026 — https://www.ietf.org/archive/id/draft-kbf-onsen-problem-statement-00.html
9. IETF Network Slice Service Mapping YANG (draft-dhody-teas-ietf-network-slice-mapping-08), brouillon IETF, 4 juillet 2026 — https://www.ietf.org/ietf-ftp/internet-drafts/draft-dhody-teas-ietf-network-slice-mapping-08.html
10. MEF 168, « SLA Reporting Business Requirements and Use Cases », MEF / Mplify, février 2025 — https://www.mplify.net/wp-content/uploads/MEF-168.pdf
11. MEF / Mplify, API LSO Legato « Grace » de supervision de performance, brouillon de travail — https://lso.mplify.net/api-catalog/performance-monitoring/api-performance-monitoring-lso-legato-grace
12. TeleGeography, « WAN Trends Explained » (WAN Manager Survey, septième édition) — https://resources.telegeography.com/wan-trends-explained
13. ISG, « Network-as-a-Service Study 2026 » — https://research.isg-one.com/isg-market-lens/network-as-a-service-study-2026
