## Un rachat annoncé à 43,9 milliards, et pas une virgule de changée dans votre contrat

Chaque matin, des milliers d'hôtels, de magasins et de résidences étudiantes font passer leur trafic internet par un service de sécurité dans le cloud dont personne, sur place, n'a jamais vu les serveurs. Le 23 novembre, l'un des deux poids lourds de ce marché, Zscaler, a annoncé avoir signé pour passer sous le contrôle de CrowdStrike. L'opération se fait tout en actions, pour une valeur d'entreprise d'environ 43,9 milliards de dollars [1].

Rien n'est encore fait. La clôture est attendue entre août 2027 et janvier 2028, et les deux sociétés restent indépendantes d'ici là [1][2].

Votre contrat, lui, ne bouge pas d'une virgule. C'est précisément le problème.

DSI multi-sites, intégrateurs, opérateurs qui revendent ces services : nombre d'entre eux vont renouveler dans les prochains mois des engagements pluriannuels sur une plateforme dont le propriétaire peut changer en cours de route, et la grille tarifaire au renouvellement. Et le calendrier se resserre. Le 12 janvier 2027, dans vingt jours, le règlement européen sur les données (le Data Act) interdit les frais de changement de fournisseur cloud [3]. Beaucoup y verront une sortie de secours gratuite. Elle existe. Elle n'est pas gratuite.

Ma position tient en une phrase. Face à un fournisseur SASE (Secure Access Service Edge, la fusion du réseau d'entreprise et de sa sécurité dans le cloud) qui peut changer de mains, la protection ne viendra ni de l'acquéreur ni du règlement : elle s'écrit dans les documents contractuels signés par le fournisseur, avant de re-signer. La règle vaut pour tous les fournisseurs, pas seulement pour Zscaler.

## Le bail continue, le propriétaire change

Pensez à un locataire dont l'immeuble vient d'être vendu. Le bail continue : même loyer, même durée, même adresse. Mais c'est le nouveau propriétaire qui fixera le loyer au renouvellement, choisira les travaux et pourra un jour confier la gestion à une autre société de son groupe. Si le bail ne dit rien d'une vente, le locataire n'a rien à négocier avant l'échéance.

C'est la configuration exacte de l'opération CrowdStrike-Zscaler. Une filiale de fusion de CrowdStrike sera absorbée par Zscaler, qui survivra comme filiale détenue à 100 % [2]. Votre cocontractant reste Zscaler, votre contrat n'est a priori pas cédé. Juridiquement, il ne se passe rien qui vous donne prise.

J'ai relu les conditions publiques de Zscaler en ligne au 23 décembre : le contrat de souscription (EUSA, pour End User Subscription Agreement) mis à jour le 1er novembre, l'accord de traitement des données personnelles (DPA) et la page des niveaux de service (SLA) [4][5][6]. Aucune occurrence de *change of control*. Pas de résiliation libre et sans frais non plus : à votre initiative, l'EUSA prévoit la résiliation pour manquement grave non corrigé sous 30 jours ou pour insolvabilité, et renvoie, pour les clients établis dans l'Union, à l'addendum Data Act détaillé plus bas [4].

Plus subtil, l'article 12.5 de l'EUSA. Il permet à chaque partie de céder le contrat entier sans l'accord de l'autre dans deux cas : au profit d'un *Affiliate* (toute entité qui contrôle une partie, est contrôlée par elle ou se trouve sous contrôle commun avec elle), ou lors d'une fusion ou acquisition n'impliquant pas un concurrent direct de l'autre partie [4]. Ma lecture, à faire valider par un juriste : après la clôture, CrowdStrike serait un *Affiliate*, et le contrat pourrait lui être cédé sans votre consentement. L'EUSA relève du droit californien. L'effet réel d'une telle fusion est une question d'avocat, pas d'ingénieur.

Reste l'aléa, que beaucoup oublient. L'accord fixe une date butoir au 23 novembre 2027, prolongée automatiquement au 23 février 2028 sous conditions, et prévoit une indemnité de rupture de 1,4 milliard de dollars à la charge de Zscaler dans certains cas [2]. Il faut encore le vote des actionnaires de Zscaler et des autorisations réglementaires, dont le contrôle américain des concentrations (procédure HSR) [1][2]. Dans son dernier rapport trimestriel, CrowdStrike liste lui-même le risque de ne pas conclure dans les délais, voire pas du tout [7]. Vos clauses doivent donc tenir dans les deux scénarios : rachat conclu, rachat abandonné.

```mermaid
flowchart LR
  A["23/11/2026 : accord annoncé"] --> B["12/01/2027 : fin des frais de changement"]
  B --> C["01/08/2027 au 31/01/2028 : clôture attendue"]
  C -.->|"au plus tard"| D["23/11/2027, extensible au 23/02/2028 : date butoir"]
  B -.-> E["Renouvellement de 36 mois signé en 2027 : engagé jusqu'en 2030"]
```
*Un engagement de 36 mois signé en 2027 vous lie bien au-delà de la clôture, quelle qu'en soit l'issue.*

## Les promesses de l'annonce ne sont pas des clauses

Depuis le 23 novembre, la communication rassure. Le guide de questions-réponses remis par Zscaler à certains de ses salariés, et déposé auprès de la SEC (le régulateur boursier américain), indique que les prix contractuels restent bloqués pour la durée du contrat en cours [8]. Les renouvellements suivront les dispositions des accords existants, et les données resteront dans les data centers utilisés aujourd'hui. Et après la clôture ? Sur les prix, les renouvellements et les data centers, le document ne prend aucun engagement explicite.

Le webinaire clients daté du 16 décembre va dans le même sens. Jay Chaudhry, côté Zscaler, y assure que les API vers les autres éditeurs de sécurité du poste de travail resteront disponibles. George Kurtz, côté CrowdStrike, affirme que les autres technologies seront prises en charge [9]. Le guide FAQ l'écrit aussi, dans sa partie destinée aux partenaires technologiques : les API publiques, connecteurs et intégrations continueront d'être maintenus et pris en charge [8].

Je ne mets pas leur sincérité en doute. Mais l'article 12.9 de l'EUSA écarte les déclarations antérieures ou contemporaines au contrat [4]. C'est la clause d'intégralité classique : seul compte ce qui est signé. Une promesse en webinaire pèse le poids d'une slide. Ce qui n'est pas écrit dans un document accepté par Zscaler ne vous est pas acquis.

Ce que CrowdStrike vise après la clôture mérite aussi d'être lu de près. Le groupe annonce 500 millions de dollars de synergies de coûts en rythme annuel sous 18 à 24 mois, obtenues principalement, selon son communiqué, en optimisant son infrastructure de data centers, ses fournisseurs et ses opérations [10]. Il vise environ 1 milliard de dollars de synergies de revenus à 30 mois. Les clients pourront regrouper les produits des deux sociétés sur un contrat unique, Falcon Flex [1]. Et dans le webinaire, George Kurtz résume la logique commerciale en substance : plus vous vous engagez, plus la remise grossit [9].

Relisez ces chiffres avec un regard d'exploitant. Des économies tirées de l'infrastructure de data centers peuvent toucher, à terme, les points de présence (PoP) qui servent vos sites. Des synergies de revenus, c'est de la vente croisée, donc une pression pour élargir le périmètre au renouvellement. Rien d'illégitime là-dedans, et personne ne peut affirmer que les prix vont monter : c'est une crainte d'analystes, pas un fait. L'analyste Sanchit Gogia résume l'enjeu dans Network World : la consolidation se vend à la première signature et se facture à la seconde [11]. Votre seconde signature, c'est le renouvellement.

## Le Data Act vous donne le droit de partir, pas celui d'arrêter de payer

Imaginez qu'au quatorzième mois d'un engagement de 36 mois, vous décidiez de partir. Le règlement européen vous y autorise, et Zscaler a même écrit la procédure. Vous récupérez vos politiques et vos configurations. Puis vous réglez les 22 mois restants.

![INLINE 1](https://storage.googleapis.com/wifirst-tech-blog.firebasestorage.app/images/crowdstrike-zscaler-data-act-clauses-sase-inline-1.png)
*Une sortie de secours bien réelle sur le service de sécurité cloud, mais un péage devant : la réversibilité telle que l'écrivent les contrats.*

Sur le papier, le Data Act (règlement 2023/2854) tient parole. À partir du 12 janvier 2027, aucun frais de changement de fournisseur ne peut plus être facturé (article 29) [3]. L'article 25 encadre la sortie : préavis de deux mois au plus, transition de 30 jours (jusqu'à sept mois si c'est techniquement impossible), récupération des données pendant au moins 30 jours [3].

Zscaler l'a anticipé. Son addendum Data Act, mis à jour le 6 janvier 2026 et incorporé à l'EUSA pour les clients établis dans l'Union, reprend ce schéma : deux mois de préavis, 30 jours de transition extensibles, 30 jours de récupération [12]. Les politiques et configurations figurent parmi les données exportables (annexe 1), dans la mesure où Zscaler les conserve. Bonne nouvelle pour qui a passé des années à affiner ses règles de filtrage.

Puis vient le §8.2. La *Termination Fee*, définie au §1, correspond à la totalité des redevances de la durée restante [12]. L'assistance qui dépasse les outils en libre-service et le support inclus est en outre facturée au tarif des services professionnels (§4.2). La porte est ouverte. Le péage est au tarif plein.

Est-ce compatible avec le règlement ? Le Data Act distingue les frais de changement, interdits, des pénalités de résiliation anticipée : son considérant 89 admet des pénalités proportionnées sur les contrats à durée déterminée [3]. Cent pour cent du solde, est-ce proportionné ? Le texte ne définit pas la proportionnalité, le droit national a aussi son mot à dire, et je ne trancherai pas. C'est une question ouverte, à poser par écrit à votre juriste comme à votre fournisseur. Détail qui compte : l'addendum (§7.2) n'évoque des frais facturés à prix coûtant que jusqu'au 12 janvier 2027 [12]. Rien, dans ma lecture, n'indique que la *Termination Fee* suive le même chemin.

Ne voyez pas là une particularité de Zscaler. L'addendum de Cisco, dans sa version de septembre 2025, prévoit lui aussi en cas de résiliation anticipée le paiement de tous les montants dus et des frais convenus pour la durée minimale non expirée [13]. Il ne porte que sur les services de traitement de données concernés : n'en tirez rien pour le matériel SD-WAN (le réseau étendu piloté par logiciel). Or Cisco et Zscaler sont les deux noms que Dell'Oro cite en tête du SASE [14]. Les deux fournisseurs aboutissent au même résultat. Plus largement, le règlement vise les services de traitement de données, et la qualification de chaque brique d'une offre SASE, du boîtier de site aux liens d'accès, reste à vérifier au cas par cas.

Dans les conditions publiques que j'ai lues, la sortie avec remboursement que vous pouvez déclencher sans manquement de Zscaler passe par un chemin inattendu : les données personnelles. (L'article 8.2 de l'EUSA prévoit aussi un remboursement au prorata si Zscaler résilie de lui-même à la suite d'une réclamation en contrefaçon : ce n'est pas un levier pour le client.) Le DPA impose d'annoncer tout nouveau sous-traitant ultérieur 30 jours à l'avance. Vous pouvez objecter pour des motifs de protection des données ; faute de solution sous 30 jours, vous résiliez le produit concerné avec remboursement au prorata (DPA §4) [5]. Nuance de taille : Zscaler indique que ses sites d'hébergement ne sont pas des sous-traitants ultérieurs [15]. J'en déduis, sous réserve de validation, que déplacer ou fermer un PoP n'ouvrirait pas ce droit.

```mermaid
flowchart TD
  A["Clôture du rachat"] --> B{"Clause de changement de contrôle écrite ?"}
  B -->|"Oui"| C["Fenêtre de sortie sans pénalité, prix plafonné"]
  B -->|"Non"| D{"Nouveau sous-traitant de données personnelles ?"}
  D -->|"Oui, objection non résolue"| E["Résiliation du produit, remboursement au prorata"]
  D -->|"Non"| F{"Sortie Data Act demandée ?"}
  F -->|"Oui"| G["Données récupérées, redevances restantes dues"]
  F -->|"Non"| H["Contrat inchangé jusqu'au terme"]
```
*Sans clause acceptée par Zscaler, et hors manquement de sa part, vos leviers se limitent à une objection sur un sous-traitant ou à une sortie Data Act payée au prix fort.*

## Dix clauses à écrire avant de re-signer

Une précaution d'abord : tout ce qui précède vaut pour les conditions publiques en ligne au 23 décembre 2026. Un contrat-cadre négocié (MSA, Master Services Agreement) ou un contrat signé via un partenaire peut différer, et c'est tout l'enjeu. Attention au véhicule : l'article 12.10 de l'EUSA déclare nulles les conditions ajoutées sur votre propre bon de commande ou tout autre document de commande non émis par Zscaler [4]. Les clauses ci-dessous doivent figurer dans un avenant ou une commande que Zscaler accepte par écrit ; un engagement pris par le seul partenaire revendeur n'engage a priori pas l'éditeur. Les critères techniques de choix, nous les avons traités dans [notre analyse du marché de la sécurité réseau](https://wifirst-tech-blog.web.app/post?slug=dell-oro-securite-reseau-3t-2026-plan-de-controle). Ici, on parle de papier. Les durées citées ci-dessous (6 à 12 mois, 90 jours) sont des propositions de ma part, pas des standards de marché.

### Le propriétaire et le prix

**1. Changement de contrôle.** Nommez l'opération : le projet de rachat de Zscaler par CrowdStrike annoncé le 23 novembre 2026. Prévoyez une fenêtre de résiliation après la clôture, de 6 à 12 mois par exemple, sans *Termination Fee* et avec remboursement au prorata.

**2. Cession.** Consentement écrit requis pour toute cession, *Affiliate* compris, avec maintien des conditions.

**3. Prix.** Zscaler indique que les prix contractuels sont bloqués sur la durée en cours [8], mais l'EUSA ne prévoit aucun plafond au renouvellement. Plafonnez le premier renouvellement après clôture, par produit et par unité, sans reconditionnement imposé. Si vous achetez via un partenaire, prix et paiement se fixent avec lui (EUSA §3) [4] : la clause se négocie à deux niveaux.

**4. Contrat plateforme unique.** Falcon Flex, pourquoi pas, mais à vos conditions : migration volontaire, prix détaillé par module, retrait d'un module sans perdre la remise sur les autres, aucune résiliation ni défaut croisés entre produits.

![INLINE 2](https://storage.googleapis.com/wifirst-tech-blog.firebasestorage.app/images/crowdstrike-zscaler-data-act-clauses-sase-inline-2.png)
*Le levier de négociation n'existe qu'une fois, au moment de re-signer. Le sablier tourne déjà.*

### La durée et la sortie

**5. Durée.** Douze mois avec options de renouvellement, ou des points de sortie intermédiaires. Exigez la co-terminaison de tous les sites : un déploiement par vagues crée autant d'échéances que de vagues.

**6. Documents en ligne.** L'EUSA est modifiable, son usage continu vaut acceptation, et la page SLA y est incorporée par simple lien [4]. Annexez les versions datées, imposez toute modification par avenant signé et fixez l'ordre de priorité des documents. Vérifiez au passage l'articulation avec l'addendum Data Act, qui prime en cas de conflit [12].

**7. Réversibilité.** Pénalité nulle en cas de changement de contrôle, dégressive dans les autres cas. Export des politiques testé chaque année, pas découvert le jour du divorce. Export continu des journaux vers votre SIEM (votre outil central d'analyse des événements de sécurité). Et une période de double exploitation chiffrée à l'avance.

### Le SLA : 26 secondes sur le papier

La page SLA de Zscaler affiche 99,999 % de disponibilité pour ZIA, ZPA et ZDX, ses services d'accès internet sécurisé, d'accès privé aux applications et de mesure de l'expérience utilisateur (99,9 % pour plusieurs modules annexes) [6]. Sur un mois de 30 jours, 99,999 % représente environ 26 secondes d'indisponibilité, selon mon calcul. Impressionnant. Regardez maintenant comment c'est mesuré.

ZIA se calcule sur les transactions traitées, ZPA sur les heures. La latence ZIA promise, 100 ms en moyenne pour 95 % du trafic éligible (requêtes de moins de 1 Mo, hors streaming, hors règles de bande passante et dans un volume raisonnable par utilisateur), se mesure dans le proxy, de la réception à la tentative de transmission. Ce n'est pas une latence de bout en bout depuis votre site. Sont exclus les défauts d'acheminement par votre réseau, la défaillance d'un fournisseur d'accès intermédiaire et la maintenance planifiée publiée sur le Trust Portal. Les crédits de service sont le *sole and exclusive remedy*, plafonnés à 30 jours de redevances par mois. L'incident doit être déclaré sous 24 heures, le crédit demandé sous 10 jours. Et cette page ne prévoit aucun droit de résiliation pour manquements répétés.

Pour un parc multi-sites, j'ajoute une inférence que je n'ai pas pu vérifier en pratique : un taux calculé sur l'ensemble des transactions d'un client peut diluer la panne d'un seul site. Un hôtel coupé toute une matinée pèse peu face à trois cents établissements qui tournent normalement.

**8. SLA.** Mesure par région ou par site, délais de déclaration allongés, résiliation pour manquements répétés.

### La carte : où passe vraiment votre trafic

![INLINE 3](https://storage.googleapis.com/wifirst-tech-blog.firebasestorage.app/images/crowdstrike-zscaler-data-act-clauses-sase-inline-3.png)
*Plus de 150 data centers dans le monde : la carte des points de présence qui servent vos sites peut bouger, et le contrat doit le prévoir.*

Zscaler traite le trafic dans le data center le plus proche de l'utilisateur, parmi plus de 150 : un utilisateur européen en voyage aux États-Unis y est donc traité [15]. Le choix de région pour stocker les journaux existe selon le produit, mais il ne dit rien du lieu de traitement. Le support est assuré aussi depuis les États-Unis et l'Inde. Quant au DPA, il contient votre consentement au transfert hors du territoire de collecte, encadré par les clauses contractuelles types et le Data Privacy Framework (DPF) [5][15].

Évitons un contresens : les deux sociétés sont américaines, le rachat ne crée donc pas d'exposition au droit américain. Ce qu'il peut changer, c'est la carte. Des synergies de coûts portant d'abord sur l'infrastructure de data centers peuvent se traduire par des PoP regroupés ou déplacés. Rien ne l'annonce, rien ne l'exclut. Rappelez-vous enfin que la restitution prévue par le DPA porte sur les données personnelles. Vos configurations et politiques relèvent de l'addendum Data Act.

**9. Localisation.** Liste écrite des régions de traitement, de stockage des journaux et de support. Un préavis, de 90 jours par exemple, avant la fermeture ou le déplacement d'un PoP servant vos sites. Un droit de sortie si cela se produit.

**10. Intégrations et télémétrie.** La disponibilité des API vers les éditeurs tiers repose aujourd'hui sur des déclarations, dans le guide FAQ et le webinaire, et non sur une clause [8][9]. Écrivez un maintien daté des intégrations avec vos outils non CrowdStrike (sécurité du poste, SIEM, gestion des identités), et interdisez toute réutilisation croisée de vos données sans accord écrit.

### Le multi-sites amplifie tout

Nous l'avions vu avec [Cambium](https://wifirst-tech-blog.web.app/post?slug=cambium-demantele-bornes-tiennent-gestion-vacille) : quand un fournisseur est démantelé, les bornes tiennent et c'est la gestion qui vacille. Avec un service de sécurité cloud, la gestion *est* le service. Trois points pèsent plus lourd sur un parc d'hôtels, de commerces ou de résidences que sur un siège social.

**Le dos à dos.** Un opérateur ou un intégrateur qui revend doit comparer la sortie qu'il accorde à ses clients avec celle qu'il obtient en amont. L'écart reste à sa charge, et il peut se chiffrer en mois de redevances.

**Le découplage.** Gardez la capacité de rebasculer le SD-WAN sans le SSE (Security Service Edge, le volet sécurité du SASE), et inversement. Sachez aussi quelle règle s'applique sur le site quand le service cloud est injoignable. Laisser passer ou bloquer, c'est une décision d'architecture et de responsabilité, pas un paramètre par défaut.

**Le Wi-Fi invité.** Un réseau invité d'hôtel ou de résidence ne se comporte pas comme un parc de postes d'entreprise. Vérifiez ce que votre contrat dit des limites de débit, de requêtes DNS et de volume de transactions. Je n'affirme pas qu'elles posent problème. Je dis que la question se pose avant la signature, pas après.

## Vingt jours pour commencer, un an pour négocier

**Maintenant.** Inventaire des échéances, des préavis et des reconductions tacites, site par site.

**Avant le 12 janvier 2027.** Demandez par écrit l'addendum Data Act et les informations sur les pénalités de résiliation anticipée prévues à l'article 29 §4 du règlement [3].

**Pour un renouvellement avant la clôture.** Signez court, ou exigez au minimum les clauses 1, 3 et 6. Infotech recommande des plafonds de prix qui survivent au changement de contrôle, et déconseille les nouveaux engagements pluriannuels là où les deux catalogues se recouvrent : sécurité IA du poste, navigateur, SOC managé (centre opérationnel de sécurité externalisé) [16]. Futurum privilégie des durées courtes ou la co-terminaison [17]. Forrester conseille de nommer les protections liées à l'opération elle-même et de sécuriser l'export des données. Le cabinet signale aussi un risque de concentration et un possible retard côté régulateurs européens et britanniques [18]. C'est un avis : je n'ai identifié à ce jour aucune décision ni aucun dépôt auprès de ces autorités.

**Le 6 janvier 2027.** Zscaler a annoncé une nouvelle session d'information clients [19]. Envoyez vos questions par écrit avant, et demandez des réponses écrites après.

### Et NIS2 ?

La directive NIS2 (2022/2555) demande aux entités essentielles et importantes de traiter la sécurité de la chaîne d'approvisionnement, y compris les vulnérabilités propres à chaque fournisseur direct (article 21, §2 d et §3) [20]. Son règlement d'exécution 2024/2690 va plus loin, mais ne s'applique qu'à certaines catégories : fournisseurs DNS, registres de domaines de premier niveau, cloud, data centers, réseaux de diffusion de contenu, services gérés et services de sécurité gérés, places de marché, moteurs de recherche, réseaux sociaux, services de confiance [21]. Pour elles, son annexe demande de tenir compte de la diversification et de la limitation du verrouillage, là où c'est applicable (point 5.1.2 d). Elle demande aussi de prévoir au contrat, lorsque c'est approprié, la notification d'incidents, l'audit ou les rapports d'audit, la sous-traitance et les obligations de fin de contrat (5.1.4 d, e, g, h), puis de réexaminer la politique et de suivre l'évolution des pratiques de cybersécurité des fournisseurs, à intervalles planifiés et lors de changements importants des opérations ou des risques, ou d'incidents significatifs (5.1.6).

Lecture d'auteur : l'annonce du rachat d'un fournisseur critique est une bonne raison de déclencher cette revue, même si le texte ne mentionne pas les acquisitions. Pour les entités hors de ces catégories, ces points forment une liste de contrôle, pas une obligation, et la qualification dépend de chaque entité. En France, la loi Résilience a été adoptée définitivement le 15 décembre. Au 23 décembre, je n'ai trouvé aucune promulgation, et les décrets restent attendus [22][23]. Nous en détaillions [l'horloge des 24 heures et les décrets à venir](https://wifirst-tech-blog.web.app/post?slug=loi-resilience-horloge-24-heures-decrets) la semaine dernière.

## Votre contrat ne change que si vous l'écrivez

Un dernier chiffre pour remettre les choses en perspective. Au troisième trimestre 2026, selon Dell'Oro, le SASE a pesé 3,7 milliards de dollars de revenus fabricants, en hausse de 23 % sur un an, et le SD-WAN (+33 %) a fourni plus de la moitié de cette croissance [14]. Cisco reprend la tête du SASE après douze trimestres de leadership de Zscaler, qui reste premier sur la partie sécurité (SSE). Le rachat ayant été annoncé après la fin du trimestre, ces chiffres n'en mesurent aucun effet. Mais un détail compte : le multi-fournisseurs progresse de 21 %, presque aussi vite que le mono-fournisseur (+24 %). Ce chiffre ne dit rien des changements de fournisseur, mais le modèle à plusieurs fournisseurs reste bien vivant.

Je ne sais pas si ce rachat sera bon ou mauvais pour les clients de Zscaler, et ceux qui prétendent le savoir ont quelque chose à vendre. Une plateforme unifiée peut simplifier l'exploitation et réduire le nombre de consoles à surveiller. Elle peut aussi réduire votre pouvoir de négociation au moment précis où vous en aurez besoin. Ce que je sais, c'est que votre levier n'existe qu'une fois : avant de re-signer. Après, il vous restera des promesses sans valeur contractuelle, un règlement qui vous laisse partir en payant, et un SLA qui vous compense en avoirs sur vos factures futures.

Le rachat de Zscaler n'est qu'un cas d'école. Demain, ce sera peut-être un autre fournisseur, une autre opération : relisez vos conditions avec la même question. Votre fournisseur peut changer de propriétaire sans vous demander votre avis. Votre contrat, lui, ne change que si vous l'écrivez.

_Vues personnelles, pas position Wifirst._

## Sources

1. CrowdStrike / Zscaler, communiqué d'annonce (dépôt SEC côté Zscaler), 23/11/2026 — https://www.sec.gov/Archives/edgar/data/0001713683/000119312526471211/d115803dex991.htm
2. CrowdStrike, formulaire 8-K (structure de l'opération, date butoir, indemnité de rupture), 11/2026 — https://www.sec.gov/Archives/edgar/data/0001535527/000110465926130785/tm2630454d1_8k.htm
3. Règlement (UE) 2023/2854 (Data Act), art. 23, 25, 29, 31 et considérant 89 — https://eur-lex.europa.eu/eli/reg/2023/2854/oj
4. Zscaler, End User Subscription Agreement, mis à jour le 01/11/2026 — https://www.zscaler.com/legal/end-user-subscription-agreement
5. Zscaler, Data Processing Agreement, mis à jour en 08/2026 — https://www.zscaler.com/legal/data-processing-agreement
6. Zscaler, Service Level Agreements and Support, mis à jour le 24/11/2026 — https://www.zscaler.com/legal/sla-support
7. CrowdStrike, rapport trimestriel 10-Q au 31/10/2026 — https://www.sec.gov/Archives/edgar/data/0001535527/000153552726000038/crwd-20261031.htm
8. Zscaler, guide FAQ clients et partenaires (Form 425), 23/11/2026 — https://www.sec.gov/Archives/edgar/data/0001713683/000171368326000230/customerpartnerenablementg.htm
9. Webinaire clients Zscaler-CrowdStrike, transcription (Form 425), 16/12/2026 — https://www.sec.gov/Archives/edgar/data/1713683/000171368326000286/zscrwdcustomerwebinar121626.htm
10. CrowdStrike, annexe 99.1 au 8-K (synergies), 23/11/2026 — https://www.sec.gov/Archives/edgar/data/0001535527/000110465926130785/tm2630454d1_ex99-1.htm
11. Network World, analyse de l'opération CrowdStrike-Zscaler (S. Gogia), 23/11/2026 — https://www.networkworld.com/article/4252109/crowdstrike-buys-missing-network-security-piece-in-43-9b-zscaler-deal-2.html
12. Zscaler, Data Act Addendum for EU Established Customers, mis à jour le 06/01/2026 — https://www.zscaler.com/legal/data-act-addendum
13. Cisco, Service Switching Supplemental Terms, 10/09/2025 — https://www.cisco.com/c/dam/en_us/about/doing_business/legal/supplemental-terms/Service-Switching-Supplemental-Terms.pdf
14. Dell'Oro Group, marché SASE au 3T 2026, 10/12/2026 — https://www.delloro.com/newsroom/sase-market-growth-3q-2026/
15. Zscaler, FAQ vie privée (PoP, support, journaux) — https://www.zscaler.com/privacy/faq
16. Infotech / SoftwareReviews, « What CISOs Should Do Before the Deal Closes », 26/11/2026 — https://www.softwarereviews.com/vendor-technology-notes/crowdstrike-to-acquire-zscaler-what-cisos-should-do-before-the-deal-closes
17. Futurum Group (F. Montenegro), 23/11/2026 — https://futurumgroup.com/insights/crowdstrike-buys-zscaler-sketching-a-future-of-endpoint-and-network-as-one/
18. Forrester, analyse de l'opération CrowdStrike-Zscaler, 24/11/2026 — https://www.forrester.com/blogs/crowdstrike-and-zscaler-the-pre-black-friday-43-billion-deal/
19. Zscaler, e-mail aux clients (sessions des 17/12 et 06/01), 09/12/2026 — https://www.sec.gov/Archives/edgar/data/0001713683/000171368326000266/zsemltocustomers12926.htm
20. Directive (UE) 2022/2555 (NIS2) — https://eur-lex.europa.eu/eli/dir/2022/2555/oj
21. Règlement d'exécution (UE) 2024/2690 — https://eur-lex.europa.eu/eli/reg_impl/2024/2690/oj
22. Sénat, texte de la commission mixte paritaire (pjl26-267), 10/12/2026 — https://www.senat.fr/leg/pjl26-267.pdf
23. Clubic, adoption de la loi, 16/12/2026 — https://www.clubic.com/actualite-644665-loi-nis-2-adoptee-incident-anssi-24-heures-amendes.html
