## Un vendredi soir, vingt kilomètres en amont du Wi-Fi

Prenez un hôtel de 250 chambres, un vendredi à 21 h. Le Wi-Fi des clients rame, le terminal de paiement du bar met dix secondes à valider une carte, et l'équipe sur place n'a touché à rien. Le problème n'est pas dans le bâtiment. Il est en amont, chez le fournisseur de fibre, où une passerelle de raccordement sature pendant que sa voisine tourne à moitié vide. Cette passerelle, c'est le BNG (Broadband Network Gateway) : la machine qui ouvre la session Internet de chaque abonné et par laquelle passe tout son trafic.

Le scénario parle à tous ceux qui vendent de la connectivité sans posséder la collecte : opérateurs Wi-Fi de l'hôtellerie, du retail ou des résidences étudiantes, DSI qui achètent de la fibre en gros pour des centaines de sites. Ils ne voient jamais ces passerelles. Ils en subissent chaque saturation, chaque maintenance, chaque redémarrage.

Le Broadband Forum, l'organisme qui écrit les règles du haut débit fixe, vient de s'attaquer au sujet. Sa spécification TR-474, publiée en novembre 2026 et annoncée le 9 décembre, décrit comment déplacer des abonnés d'une passerelle à une autre pendant la vie de leur connexion. La presse a résumé la promesse en deux mots : sans coupure.

J'ai lu les 107 pages. Elles décrivent très bien le comment. Aucune ne dit combien de temps dure la bascule, ni combien de paquets elle coûte. Pour qui vend de la disponibilité, c'est pourtant la seule question qui compte.

## La fin du mariage forcé entre un abonné et sa passerelle

Sur un réseau fibre classique, le chemin d'un abonné est figé par le câblage. Sa ligne arrive sur un OLT (Optical Line Terminal, l'équipement de central qui termine les fibres d'un quartier), remonte vers une agrégation, puis atterrit sur un BNG bien précis. Si ce BNG sature, l'abonné reste dessus. S'il faut le mettre à jour, on planifie une fenêtre de maintenance et on coupe.

Le Forum a déjà fait une partie du chemin. Sa spécification TR-459 a coupé le BNG en deux : d'un côté un plan de contrôle centralisé qui gère l'authentification et les politiques (le SG-CP, pour Service Gateway Control Plane), de l'autre des plans usager qui transportent les paquets (les SG-UP). Restait une question simple. Qui décide, et quand, quel plan usager sert quel abonné ?

C'est le rôle de TR-474, baptisé Subscriber Session Steering, ou 3S. Le texte résume son ambition en une formule : « decoupling session steering decisions from fixed network topology ». Autrement dit, découpler le choix de la passerelle du câblage physique, au moment où l'abonné se raccorde comme pendant toute la durée de sa session.

L'image la plus juste est ferroviaire. Imaginez une gare de triage où chaque train serait soudé à son quai d'arrivée. TR-474 y installe un poste d'aiguillage, des aiguilles sur les voies et un détecteur à l'entrée de la gare. Concrètement, quatre blocs fonctionnels :

- **L'UPSF** (User Plane Selection Function), c'est l'aiguilleur. Il tient la base de steering, applique la politique de l'opérateur, choisit le plan usager de chaque abonné et pilote les déplacements en masse.
- **Le TSF** (Traffic Steering Function), c'est l'aiguille. Scindé en une partie contrôle (TSF-CP) et une partie transport (TSF-UP), il redirige le trafic de l'équipement d'accès vers le plan usager choisi. Il peut vivre dans l'OLT lui-même ou dans l'agrégation.
- **L'ASDF**, c'est le détecteur. Il repère le « first sign of life » d'une ligne : la synchronisation d'un modem DSL, ou le ranging d'un terminal sur un réseau optique passif (PON).
- **Le Domain Orchestrator**, issu du modèle de central virtualisé du Forum (CloudCO), supervise l'ensemble.

```mermaid
graph LR
    A["Site client : box et bornes Wi-Fi"] --> B["OLT avec TSF-UP"]
    B --> C["Agrégation"]
    C --> D["SG-UP A (BNG saturé)"]
    C --> E["SG-UP B (BNG disponible)"]
    D --> F["Cœur de réseau / remise wholesale"]
    E --> F
    G["ASDF : first sign of life"] --> H{"UPSF : politique et sélection"}
    H --> I["TSF-CP"]
    I --> B
    H --> J["SG-CP"]
    J --> D
    J --> E
    D -.->|"Bascule Make Before Break"| E
    style H fill:#2b3a42,stroke:#00a8cc,stroke-width:2px,color:#fff
    style D fill:#4a2b2b,stroke:#cc0000,stroke-width:2px,color:#fff
    style E fill:#2a503a,stroke:#33cc33,stroke-width:2px,color:#fff
```

Les blocs dialoguent en gRPC, un protocole d'appel de procédure à distance très répandu. Côté gestion, le Forum s'appuie sur NETCONF et sur YANG, le couple standard de la configuration réseau automatisée.

Le statut, lui, est net. À Denver, début novembre, le groupe Network Architecture du Forum a approuvé le texte de travail WT-474 et l'a envoyé en vote final. L'Issue 1 est datée du 25 novembre 2026, éditée par Jonathan Newton (Vodafone) et Hans-Joerg Kolbe (Radisys), et enregistrée « In Force » dans la bibliothèque technique du Forum. Le modèle YANG est publié sur GitHub sous l'étiquette `TR-474-v1.0.0`. L'annonce publique, elle, date du 9 décembre.

Précision utile pour éviter les contresens : TR-474 déplace des sessions d'abonnés, pas des flux applicatifs, explicitement exclus. Ce n'est pas du SD-WAN. Et sa version 1 se concentre sur le BNG et sur le point de remise wholesale.

![INLINE 1](https://storage.googleapis.com/wifirst-tech-blog.firebasestorage.app/images/tr-474-session-steering-aucune-duree-de-coupure-inline-1.png)
*Le principe du steering : répartir les sessions d'une passerelle saturée sur plusieurs plans usager, sans recâbler le réseau d'accès.*

## On ne déplace pas un abonné, on déplace un groupe

Premier détail qui compte pour un site professionnel : TR-474 ne déplace pas un abonné. Il déplace un groupe.

Pour filer l'image ferroviaire, on n'aiguille pas un wagon, on aiguille une rame entière. L'unité de mobilité s'appelle le SGRP (Subscriber Group). Pour un BNG, un SGRP correspond à un jeu de préfixes IP. Quand le groupe change de plan usager, « the routing advertisement for the corresponding prefixes will also be moved » : l'annonce de routage suit le groupe, et une adresse MAC virtuelle flottante désigne la passerelle qui le sert désormais.

C'est élégant. Le cœur de réseau voit les préfixes réapparaître ailleurs, et les adresses voyagent avec le groupe. Le texte décrit deux mécanismes pour réaliser ce mouvement, baptisés LP Switchover et TSF Re-map. Dans les deux cas, on bouge un bloc d'abonnés et ses préfixes d'un seul tenant.

Le revers tient dans une phrase discrète du §4.4. Pour déplacer une session seule tout en conservant son adresse IP, il faudrait un groupe à un seul membre. Or ce SGRP mono-abonné est « not supported by TR-459i3 », c'est-à-dire par l'Issue 3 de la spécification du BNG désagrégé sur laquelle TR-474 s'appuie.

Traduction opérationnelle : TR-474 décrit la granularité fine, mais elle repose sur une procédure que le BNG désagrégé de référence ne supporte pas aujourd'hui. Si un fournisseur veut sortir un site précis d'une passerelle sans déplacer tout son groupe, il ne peut donc pas compter sur la norme pour garantir la conservation de l'adresse. Il lui reste à découper ses groupes plus finement (la taille maximale d'un SGRP est laissée à l'opérateur, §4.4.2), au prix de plus de signalisation et de plus de préfixes annoncés. Pour un site qui vit avec une IP publique fixe, un tunnel IPsec vers le siège ou un terminal de paiement filtré par adresse, la nuance n'a rien d'académique.

Deuxième détail : les versions. En 2024, Horia Miclea, dans un billet de la communauté Juniper (aujourd'hui dans le giron de HPE), décrivait une architecture de BNG désagrégé, dite CUPS (Control and User Plane Separation), qui se réfère à TR-459 Issue 2. Il estimait alors que le steering de WT-474 « likely won't be fully productized for a while ». TR-474, lui, s'appuie sur l'Issue 3. Avant de croire qu'un BNG du marché sait exécuter les mouvements décrits, il faut donc vérifier quelle version de TR-459 il implémente réellement. Une conformité affichée à « TR-459 », sans numéro d'Issue, ne veut pas dire grand-chose.

## Ce que les 107 pages laissent ouvert

Une norme se juge autant à ce qu'elle tait qu'à ce qu'elle impose. Sur TR-474, les silences sont assumés, écrits noir sur blanc. Ils n'en sont pas moins structurants pour qui achète le service.

**L'algorithme de choix.** Le §1.2 exclut la « normative definition of algorithms for the selection of Service Gateway ». Deux fournisseurs conformes peuvent donc consolider leurs abonnés selon des logiques opposées. L'un remplira ses passerelles au maximum pour en éteindre d'autres. L'autre gardera une marge confortable sur chacune. Même norme, comportements contraires au moment du pic.

**L'aiguille, et la dépendance qui va avec.** Le protocole entre la partie contrôle et la partie transport du TSF est « out of scope of the current version ». Même chose pour le lien entre deux UPSF. Or la partie transport vit dans l'OLT ou dans l'agrégation. Concrètement, faire dialoguer l'OLT d'un constructeur avec le contrôleur d'un autre relève d'accords bilatéraux, pas de la norme.

Un fournisseur qui adopte 3S risque donc de lier son choix d'OLT à son choix de BNG pour plusieurs années. Une norme ouverte qui produit des couples fermés : le paradoxe n'est pas nouveau dans les télécoms, mais il mérite d'être dit avant la signature.

![INLINE 2](https://storage.googleapis.com/wifirst-tech-blog.firebasestorage.app/images/tr-474-session-steering-aucune-duree-de-coupure-inline-2.png)
*L'aiguillage vit dans l'OLT ou l'agrégation, et son protocole de commande n'est pas normalisé en version 1 : c'est là que se loge la dépendance fournisseur.*

**Un aiguilleur central, donc un point de défaillance.** Le tableau 5 du §4.7 est honnête. Si l'UPSF tombe, « no new sessions can be set up », et aucune session établie ne peut être modifiée. Les sessions en cours restent en place, et les plans usager continuent sur le dernier état connu si la partie contrôle du TSF disparaît. Le tableau ne traite pas le cas d'une box qui redémarre, mais selon ma lecture elle ne pourrait pas rétablir sa session tant que l'UPSF est indisponible : le premier signe de vie détecté par l'ASDF (synchronisation DSL ou ranging PON) passe par l'UPSF, et les fonctions concernées restent en mode retry jusqu'à la restauration. Le document demande de protéger ce composant « with best possible availability mechanisms ». Au fournisseur de dire lesquels.

**La sécurité et le wholesale, laissés à l'opérateur.** Le chiffrement et l'authentification des interfaces 3S sont « at the discretion of the service providers ». La limitation de débit (rate limiting) est hors périmètre. En modèle wholesale, la sécurité à la traversée de domaines est « a Service Provider specific decision ». La norme exige bien qu'un plan usager se trouve au point de remise wholesale (exigence R-14), ce que le Forum appelle l'interface A10-NSP. En revanche, aucun lien standard ne relie l'aiguilleur du grossiste à celui de son client.

Comme le résume Ken Pyle, du Broadband Forum, dans l'article du blog technique de l'IEEE ComSoc, à la remise wholesale le steering reste local et la terminaison du service reste chez le partenaire. Le texte ne définit aucun lien entre les UPSF de deux opérateurs (§4.3.6, « for further study ») et laisse hors périmètre les SLA et modèles opérationnels (§4.7). Je n'y ai trouvé aucune obligation de notification : rien n'impose, d'après ma lecture, qu'un grossiste prévienne son client avant de déplacer des sessions.

**L'énergie, sans chiffre.** Les §3.1 et §4.2.3.3 décrivent le « scale-in » : consolider les sessions sur moins de plans usager et éteindre les autres. Un scénario du §7.5.1 prend même pour exemple une demande d'économie d'énergie en urgence. Aucun chiffre d'économie ne figure pourtant dans le document. Et l'argument a son revers : plus la consolidation est agressive, moins il reste de marge quand le pic arrive.

## « Sans coupure » : une intention de conception, pas une garantie

Dans le meilleur des cas, votre site change de passerelle un mardi à 3 h du matin et personne ne s'en aperçoit. Dans le pire, la bascule échoue à mi-chemin et la session tombe. TR-474 prévoit les deux.

Le mécanisme s'appelle Make Before Break (MBB), et il porte bien son nom. On construit le pont neuf à côté de l'ancien, on fait passer la circulation, puis on démolit. Le §7.6, prévu pour les déplacements de maintenance où la passerelle d'origine fonctionne encore, le décrit en cinq étapes pilotées par l'UPSF : l'état des sessions est configuré sur le plan usager cible, le préfixe est annoncé au cœur de réseau, le TSF bascule le trafic montant, puis l'ancien état est supprimé.

```mermaid
sequenceDiagram
    participant U as UPSF
    participant CP as SG-CP
    participant B as SG-UP cible
    participant TC as TSF-CP
    participant TU as TSF-UP
    participant A as SG-UP origine
    U->>CP: Étape 1, préparer le groupe sur la cible
    CP->>B: Installation des états de session
    B->>B: Annonce du préfixe au cœur de réseau
    B-->>U: Étape 2, cible prête
    U->>TC: Étape 3, basculer le trafic montant
    TC->>TU: Redirection vers la cible
    U->>CP: Étapes 4 et 5, retirer les anciens états
    CP->>A: Suppression des états sur origine
    Note over U,A: Durée de coupure cible non spécifiée. Si une étape échoue, état MBB Failed puis repli avec coupure
```

Sur le papier, la séquence est propre. Regardez maintenant ce qu'elle ne contient pas.

Le texte ne fixe aucune durée cible. Il ne borne ni la perte de paquets ni la gigue pendant la transition. Pour savoir quand le trafic descendant a effectivement migré vers la nouvelle passerelle, il renvoie la question à l'implémentation : « how this is determined is out of scope ».

Et si une étape échoue ? Le groupe passe dans l'état « MBB Failed ». Charge à l'UPSF de rattraper la situation, ou d'effectuer un déplacement sans MBB. Autrement dit, avec coupure.

Le §4.2.3 parle d'ailleurs de « minimal service interruption », pas d'absence d'interruption. La formulation honnête est donc : sans coupure par conception, repli avec coupure en cas d'échec. C'est déjà bien mieux qu'une fenêtre de maintenance nocturne annoncée trois semaines à l'avance. Ce n'est pas une garantie.

![INLINE 3](https://storage.googleapis.com/wifirst-tech-blog.firebasestorage.app/images/tr-474-session-steering-aucune-duree-de-coupure-inline-3.png)
*Make Before Break : bâtir le nouveau chemin avant de retirer l'ancien. La norme décrit la séquence, pas le temps qu'elle prend.*

Restait à savoir ce que donne cette séquence sur du vrai matériel. J'ai cherché.

En novembre 2024, une démonstration multi-fournisseurs a réuni Adtran (TSF intégré à un OLT SDX 6330), BISDN (UPSF bâti sur le projet open source OB-STEER, avec des micro plans usager BNG en mode cloud-native) et OutSys (sondes de qualité d'expérience TR-452). Elle a montré une consolidation sous un seuil de charge et un re-routage après la panne d'un lien montant. Dans les sources que j'ai consultées, aucune mesure de durée de coupure n'a été publiée.

OB-STEER, de son côté, est un prototype en Python qui assume privilégier le « rapid prototyping instead of system performance ». C'est honnête, utile pour comprendre l'architecture, et inutile pour dimensionner quoi que ce soit.

Reste le communiqué du 9 décembre. Il s'ouvre sur une histoire efficace : des téléchargements de GTA VI auraient causé un problème sur l'un des BNG de l'opérateur britannique YouFibre, avec de la congestion le temps de rééquilibrer le trafic. Aucune date, aucune durée, aucun nombre d'abonnés. Rien n'indique que YouFibre utilise TR-474, et ISPreview le relève lui-même : ni déploiement, ni fournisseur, ni chiffre de performance. C'est un habillage de communiqué, pas une preuve.

Je n'ai trouvé aucune preuve publique de déploiement en production. Je n'ai pas trouvé non plus d'analyse indépendante, cabinet d'analystes ou régulateur, publiée à ce jour sur TR-474. On retrouve exactement le schéma que je décrivais à propos de la [RFC 10064 et de ses treize objectifs sans percentile](/post?slug=rfc-10064-treize-objectifs-aucun-percentile) : des objectifs bien écrits, rien pour les mesurer.

| Sujet | Ce que TR-474 fixe | Ce qu'il laisse ouvert |
|---|---|---|
| Unité de déplacement | Le groupe d'abonnés (SGRP) et ses préfixes | La session isolée qui garde son adresse (non supportée par TR-459 Issue 3) |
| Bascule | Une séquence MBB en cinq étapes | La durée de coupure, la perte maximale, la détection de fin de migration descendante |
| Choix de la passerelle | Une politique opérateur portée par l'UPSF | L'algorithme de sélection, non normatif |
| Interfaces | gRPC (paquet `bbf.sss.v1`), NETCONF et YANG | Le protocole TSF-CP vers TSF-UP, le lien entre deux UPSF |
| Sécurité | Rien d'imposé | Chiffrement, authentification et limitation de débit, à la discrétion de l'opérateur |
| Résilience | Sessions établies maintenues si l'UPSF tombe | Aucune nouvelle session tant que l'UPSF est indisponible |
| Énergie | Un scénario de consolidation décrit | Aucun chiffre d'économie |

## Cinq clauses à glisser dans le contrat de collecte

Faut-il pour autant ignorer TR-474 ? Non. Le problème qu'il traite est réel, et un fournisseur capable de déplacer des sessions sans fenêtre de maintenance rend un vrai service à ses clients.

Mais pour qui revend de la connectivité sur une collecte achetée en gros, ce qui est le cas de nombreux opérateurs Wi-Fi de l'hôtellerie, du retail ou du logement étudiant, l'enjeu n'est pas d'implémenter 3S. C'est d'obtenir de son fournisseur les preuves avant de compter sur la promesse. Voici les cinq questions que je poserais, chacune avec la clause qui va avec.

**1. Mon adresse survit-elle à une bascule ?** Demander à quel groupe appartient chaque site, si un déplacement peut viser un site isolément, et ce que deviennent l'adresse publique et les tunnels pendant l'opération. Clause : conservation de l'adresse IP et des sessions VPN lors des bascules, ou à défaut préavis et fenêtre convenue.

**2. Combien de temps dure une bascule, mesurée ?** Pas « minimale ». La durée de coupure au 95e et au 99e percentile observée sur les MBB réels, le taux de bascules passées en repli avec coupure, le nombre de bascules par mois. Clause : une annexe SLA avec ces trois indicateurs, plus un préavis pour toute bascule planifiée.

**3. Quels couples d'équipements sont validés ?** Puisque le dialogue entre les deux moitiés du TSF n'est pas normalisé, exiger la liste des combinaisons OLT, BNG et UPSF testées ensemble, avec la version de TR-459 effectivement supportée. Clause : notification de tout changement dans cette matrice.

**4. Qui me prévient, et comment le canal est-il protégé ?** En wholesale, je n'ai trouvé dans la norme aucune obligation pour le grossiste d'informer son client. Clause : notification des bascules qui touchent mes sessions, accès aux événements correspondants, et description écrite du chiffrement et de l'authentification des interfaces 3S.

**5. Quelle marge en pic, et que se passe-t-il si l'aiguilleur tombe ?** Clause : seuils de consolidation documentés, capacité de réserve garantie aux heures de pointe, architecture de redondance de l'UPSF et durée maximale pendant laquelle aucune nouvelle session ne peut s'ouvrir.

Une sixième exigence ne se négocie pas : elle se construit. Mesurer soi-même. La démonstration de 2024 s'appuyait sur des sondes côté abonné, indépendantes du fournisseur de passerelle, et c'est la bonne intuition. Une bascule ne se prouve pas avec le tableau de bord de celui qui l'a déclenchée.

C'est le même réflexe que celui que je défendais pour [TR-369 et le protocole USP](/post?slug=tr-369-usp-norme-prete-deploiements-a-prouver) : norme prête, déploiements à prouver. Seule la couche change. TR-369 gère les box et les bornes en bout de ligne. TR-474 décide quelle passerelle, au cœur du réseau d'accès, sert le site.

## Verdict : à citer en appel d'offres, pas à croire sur parole

TR-474 est un bon travail de normalisation. Il s'attaque à une rigidité réelle, celle qui soude un abonné à sa passerelle par le simple hasard du câblage. Il propose une architecture lisible, publie ses modèles et ses interfaces, et documente ses propres limites avec une franchise rare. Le PDF ne survend rien. C'est la communication autour qui a raccourci « minimal service interruption » en « sans coupure ».

Mais une norme qui fixe le comment sans le combien déplace la charge de la preuve vers l'acheteur. Tant qu'aucun opérateur ne publie de durées de coupure mesurées en production, avec des percentiles et une méthode, la promesse reste une intention de conception.

Ma position est donc simple. Citez TR-474 dans vos appels d'offres : c'est un vocabulaire commun utile, et un fournisseur incapable d'en parler mérite une question de plus. Ne signez en revanche rien qui repose sur « sans coupure » sans un chiffre, un percentile et une méthode de mesure indépendante.

Le pont neuf est dessiné. Demandez à voir les camions passer dessus.

_Vues personnelles, pas position Wifirst._

## Sources

1. IEEE ComSoc Tech Blog (Alan Weissberger), Broadband Forum et Subscriber Session Steering, 12 novembre 2026 — https://techblog.comsoc.org/2026/11/12/broadband-forum-advances-subscriber-session-steering-for-dynamic-bng-resource-optimization/
2. Broadband Forum, TR-474 Issue 1, Subscriber Session Steering (3S), 25 novembre 2026 — https://www.broadband-forum.org/pdfs/tr-474-1-0-0.pdf
3. Broadband Forum, bibliothèque technique, entrée TR-474 (statut « In Force ») — http://www.broadband-forum.org/technical-library/?number=TR-474
4. GitHub BroadbandForum/yang, release TR-474-v1.0.0 — https://github.com/BroadbandForum/yang/releases/tag/TR-474-v1.0.0
5. Broadband Forum, Open Broadband – Subscriber Session Steering (OB-STEER) — https://broadband-forum.atlassian.net/wiki/spaces/BBF/pages/46649496/Open+Broadband+-+Subscriber+Session+Steering+OB-STEER
6. ISPreview UK, 9 décembre 2026 — https://www.ispreview.co.uk/index.php/2026/12/broadband-forum-publish-new-standard-to-help-isps-cope-with-gta6-style-demands.html
7. Telecompaper, 10 décembre 2026 — https://www.telecompaper.com/news/broadband-forum-launches-tr-474-session-steering-standard--1591488
8. Juniper/HPE Community (Horia Miclea), Juniper BNG CUPS architecture, 13 mai 2024 — https://community.networking.hpe.com/blogs/horia-miclea/2024/05/13/juniper-bng-cups-architecture
9. IoT Insider, incident YouFibre, 9 décembre 2026 — https://www.iotinsider.com/industries/communications/gta-vi-download-surge-exposes-broadband-network-bottlenecks-youfibre-reports/
