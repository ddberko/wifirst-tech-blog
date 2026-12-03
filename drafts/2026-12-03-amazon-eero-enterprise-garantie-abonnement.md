## Quatre mille robots, et pas un seul contrôleur Wi-Fi

Dans un entrepôt Amazon de Carteret, dans le New Jersey, environ 4 000 robots circulent entre des rayonnages métalliques. Le réseau sans fil qui les relie ne porte ni le logo de Cisco, ni celui de HPE. Il porte celui d'eero, une marque née en 2014 dans le Wi-Fi domestique et surtout connue pour les routeurs grand public d'Amazon.

Le 30 novembre, en marge d'AWS re:Invent (la grand-messe annuelle du cloud d'Amazon), cette marque a changé de catégorie. Baptisée eero Enterprise, l'offre vise les entreprises moyennes et grandes : chaînes de magasins, restaurants, entrepôts, réseaux multisites. C'est très exactement le terrain des opérateurs de Wi-Fi managé, Wifirst compris, de l'hôtellerie au retail.

Le calendrier n'a rien d'un hasard. Selon le cabinet IDC, le Wi-Fi d'entreprise a pesé 3,2 milliards de dollars au deuxième trimestre 2026, en hausse de 23,2 % sur un an. Dans le même temps, la mémoire et les droits de douane font grimper les prix, et Cisco a relevé ses tarifs. La fenêtre est ouverte.

Ma lecture, d'entrée de jeu : le matériel n'est pas l'événement. Du Wi-Fi 7 piloté depuis le cloud, c'est désormais l'ordinaire du marché. Ce qu'Amazon met réellement sur la table, c'est un contrat : un équipement qu'on achète, un abonnement qu'on paie par équipement, et une garantie à vie qui s'éteint le jour où l'abonnement s'arrête.

## Sur la fiche technique, rien qui fasse trembler Cisco

Posez la fiche technique d'eero Enterprise à côté de celles des leaders, et vous chercherez longtemps la rupture. À mon sens, c'est voulu. Amazon ne cherche pas à réinventer la radio ; il cherche à rendre le réseau banal à déployer.

Côté radio, les points d'accès (les bornes Wi-Fi fixées au plafond) sont en Wi-Fi 7. Le modèle de base, l'eero PoE 7, est alimenté directement par son câble réseau grâce au PoE (Power over Ethernet). Sa variante Directional 7 est la seule pièce qui trahisse une origine logistique. Montée au plafond, elle concentre son faisceau sur un angle de 40° par 105° pour couvrir les allées étroites qui séparent les racks métalliques, plutôt que d'arroser les étagères.

Un cran au-dessus, l'eero PoE Gateway cumule les rôles de routeur et de switch alimentant les bornes, avec 8 ports 2,5 GbE (Gigabit Ethernet) en PoE et 2 ports 10 GbE. Son vrai rôle est ailleurs. Elle remplace le contrôleur Wi-Fi traditionnel, ce boîtier central qui orchestre toutes les bornes d'un site. Pour grandir, on ajoute des gateways au lieu de remplacer un équipement unique par un plus gros : c'est ce que les ingénieurs appellent passer à l'échelle horizontalement.

Nouveauté de ce lancement, eero sort ses premiers switches. L'eero Switch est un modèle L3 (il sait router, pas seulement commuter) au format rack, décliné en quatre versions : 24 ou 48 ports, avec ou sans PoE. Il aligne des ports d'accès en 2,5 GbE, deux liens montants en 10 GbE, deux cages SFP28 pour modules optiques, et un budget d'alimentation PoE mutualisé de 360 ou 720 W.

Le tout se pilote depuis eero Insight, la console cloud, assortie d'une API (interface de programmation) et d'un provisionnement sans intervention : on branche l'équipement, il récupère seul sa configuration. Les fonctions d'IA reposent sur Amazon Bedrock, le service d'IA générative d'AWS. Elles couvrent un chat de dépannage, la recherche de cause racine, des alertes d'anomalies et des recommandations préventives. Un lien cellulaire de secours complète la panoplie.

Un détail, enfin. eero dispose déjà de silicium Wi-Fi 8 précoce, mais garde l'essentiel de sa gamme en Wi-Fi 7, la norme n'étant pas finalisée. Bon réflexe, à mon avis. Vendre du Wi-Fi 8 sur une spécification mouvante, c'est promettre des fonctions qu'un brouillon de norme peut encore réécrire.

Reste le prix, et c'est là que le flou commence. L'offre est annoncée disponible immédiatement, en direct, sur Amazon.com et chez des revendeurs IT. Mais les chiffres publiés sont parcellaires, parfois contradictoires.

| Élément | Ce qui est annoncé | Prix | Statut |
|---|---|---|---|
| eero PoE 7 et Directional 7 | Bornes Wi-Fi 7 ; faisceau 40° × 105° pour la Directional | Non publié dans les sources lues | Confirmé (vendor et presse) |
| eero PoE Gateway | Routeur et switch PoE+, 8 × 2,5 GbE + 2 × 10 GbE, remplace le contrôleur | 499,99 USD selon Silicon Report ; 600 à 700 USD selon Nick Weaver (eero), cité par Network World | Prix divergents, non résolus |
| eero Switch (4 modèles) | L3, 24 ou 48 ports, PoE 360 ou 720 W, 2 × 10 GbE, 2 × SFP28 | 1 299, 1 799, 2 299 et 2 799 USD ; correspondance prix-modèle non publiée | Prix déclarés via relais ; livraisons en volume annoncées pour début 2027 |
| Abonnement par équipement | Cloud, sécurité, IA, support 24/7, garantie à vie limitée | Non publié | Principe confirmé par eero, aucun tarif |

![INLINE 1](https://storage.googleapis.com/wifirst-tech-blog.firebasestorage.app/images/amazon-eero-enterprise-garantie-abonnement-inline-1.png)
*Bornes, switch, gateways redondantes, tunnel chiffré vers le cloud : une pile réseau classique, verticalisée par Amazon.*

## EWR9 : la vitrine aux 4 000 robots

Dans un entrepôt robotisé, une panne Wi-Fi ne se traduit pas par des mails en retard. Elle se traduit par des robots à l'arrêt. C'est sur ce terrain hostile, saturé de métal et de mouvement, qu'Amazon a choisi de faire sa démonstration.

Le site de référence s'appelle EWR9, à Carteret. Il s'étend sur 1,3 million de pieds carrés, soit environ 120 000 m². On y recense près de 4 000 robots connectés en 5 et 6 GHz, quelque 6 000 clients au total, environ 500 bornes PoE 7 et seulement 4 PoE Gateways. Selon Andrew Johnson, principal network engineer cité par la presse spécialisée, le site tourne à 100 % sur eero depuis fin septembre. La redondance est pensée dans le maillage : chaque borne dispose de plusieurs chemins, et le site encaisse la perte d'une ou deux gateways.

Premier bémol, que je préfère signaler tout de suite. La communication d'eero évoque des sites allant jusqu'à environ 1 000 bornes, quand la vitrine en affiche 500. Les deux chiffres ne sont pas réconciliés dans les sources. EWR9 est peut-être plus petit que la moyenne, ou le millier est un ordre de grandeur marketing. En attendant, c'est le 500 qui est documenté.

EWR9 n'est pas un cas isolé. Une douzaine de centres de traitement Amazon tournent déjà entièrement sur eero Enterprise. L'un d'eux est passé d'une vingtaine de bornes à un réseau 100 % eero en un peu plus d'un an, et Amazon ferait désormais d'eero son fournisseur préféré pour ses sites neufs ou modernisés.

L'architecture de sécurité, elle, suit une logique très AWS. Chaque site monte, depuis sa PoE Gateway, un tunnel chiffré vers l'instance AWS du client, et le trafic reste chiffré jusqu'au pare-feu. Le routage peut ensuite passer par AWS Transit Gateway (le carrefour de routage d'AWS) et AWS Network Firewall. On dimensionne alors le tunnel en bande passante ; Network World évoque des exemples de 5 ou 10 gigabits. Toujours selon la même source, un réseau de 200 à 300 unités eero fonctionne sans aucun contrôleur.

```mermaid
flowchart LR
    A["Robots et terminaux (5 et 6 GHz)"] --> B["Bornes PoE 7 et Directional 7 (~500 sur EWR9)"]
    B --> C["eero Switch L3 PoE (360 ou 720 W)"]
    C --> D["4 PoE Gateways (multi-chemins)"]
    D --> E["Tunnel chiffré vers l'instance AWS du client"]
    E --> F["AWS Transit Gateway + Network Firewall"]
    F --> G["Internet"]
    H["eero Insight + IA Bedrock (cloud)"] -.->|"pilotage sans contrôleur local"| B
    H -.-> C
    H -.-> D
    style H fill:#2b3a42,stroke:#00a8cc,stroke-width:2px,color:#fff
    style D fill:#4a2b2b,stroke:#cc6600,stroke-width:2px,color:#fff
```
*Schéma générique reconstitué par l'auteur à partir des sources. Le rôle exact des switches sur EWR9 n'est pas documenté publiquement.*

Pour saisir ce que cela change, pensez à une gare. Le contrôleur Wi-Fi classique, c'est le poste d'aiguillage installé sur le quai : il voit tout, décide de tout, et s'il tombe, plus aucun train ne part. eero déménage la supervision dans un centre de commandement distant, le cloud, et confie les aiguillages à plusieurs gateways capables de se suppléer. C'est plus souple et plus simple à exploiter. Mais une question reste entière, et les sources lues ne la tranchent pas : que fait la gare quand la liaison avec le centre de commandement tombe ?

![INLINE 2](https://storage.googleapis.com/wifirst-tech-blog.firebasestorage.app/images/amazon-eero-enterprise-garantie-abonnement-inline-2.png)
*Du contrôleur sur site à la console cloud : eero fait disparaître le boîtier central, pas la dépendance.*

## Le vrai produit, c'est le contrat

Il faut lire la page produit jusqu'au bout pour trouver la phrase qui compte. La garantie à vie limitée d'eero Enterprise exige un abonnement actif, souscrit au moment de l'activation de l'équipement. Elle ne dure que tant que cet abonnement reste actif.

Cet abonnement se paie par équipement. Il regroupe la gestion cloud, la sécurité, les outils d'IA, le support 24/7 et la fameuse garantie. Son prix ? Aucun n'est publié. La page vendor promet une tarification mensuelle et annuelle claire, sans afficher le moindre chiffre, et précise que le tarif varie selon les besoins logiciels.

Imaginez acheter une voiture neuve garantie à vie. Petite condition : signer, le jour de la livraison, le contrat d'entretien du constructeur, et ne jamais le résilier. Le jour où vous arrêtez de payer, la garantie s'évapore. Quant à savoir si la voiture continue de rouler, la brochure ne le dit pas. C'est, à peu de chose près, la situation de l'acheteur d'eero Enterprise aujourd'hui.

Le modèle n'est pas inédit ; il est déplacé. Chez Cisco Meraki, la garantie est attachée au matériel, mais la licence cloud est obligatoire pour que ce matériel fonctionne. Meraki conditionne donc l'usage à la licence. eero conditionne la garantie à l'abonnement, sans dire publiquement ce qu'il advient de l'usage. Deux verrous différents, posés au même endroit : la récurrence. Précision utile, il s'agit d'une mise en regard d'ingénieur, pas d'une analyse juridique.

Je n'ai rien contre l'abonnement par équipement. C'est la norme du cloud-managed, et c'est la logique même du service managé. Ce qui me gêne, c'est l'ordre des révélations. On connaît le prix du switch, de 1 299 à 2 799 USD, mais pas celui de la ligne récurrente qui l'accompagnera toute sa vie. Or, sur cinq ans, c'est le cumul du matériel et de cette ligne récurrente qui fait le TCO (coût total de possession), pas le seul prix de la boîte.

![INLINE 3](https://storage.googleapis.com/wifirst-tech-blog.firebasestorage.app/images/amazon-eero-enterprise-garantie-abonnement-inline-3.png)
*Garantie à vie limitée : le matériel est acheté, mais sa couverture reste suspendue à l'abonnement.*

Le seul retour client externe chiffré illustre le problème. Pour les Boston Celtics, équipés au bureau et au centre d'entraînement, eero annonce des économies, mais les versions divergent selon les relais. Les uns parlent d'une facture 25 à 50 % moins élevée, matériel et abonnement compris. Telecom Ramblings, d'après le dirigeant d'eero, rapporte plutôt un matériel environ 25 % moins cher et des services à moins de la moitié du prix précédent. Dans tous les cas, c'est un chiffre déclaré par le vendeur, face à un ancien fournisseur non nommé, sans validation indépendante.

Le contexte rend pourtant l'argument audible. Aux hausses de prix déjà évoquées s'ajoutent, selon IDC, des délais de livraison qui s'allongent. Un challenger qui se dit moins cher trouvera une oreille attentive. Raison de plus pour le juger sur cinq ans, abonnement inclus, et non sur l'étiquette d'un switch.

## Ma lecture d'opérateur : eero vise notre terrain

Ce qui suit est ma lecture d'opérateur. Les faits sont sourcés ; les conclusions sont les miennes.

**La cible.** Brandon Butler, chez IDC, juge le modèle simple et cloud séduisant pour les organisations aux équipes IT légères et pour les réseaux multisites. Les segments qu'il cite (multisites, restaurants, entrepôts, entreprises de taille intermédiaire) recoupent presque exactement la carte d'un opérateur de Wi-Fi managé. Ceux qu'il écarte pour l'instant aussi : campus, santé, éducation, secteurs régulés. eero ne vient donc pas d'abord chercher les grands comptes de Cisco. Il vient chercher les chaînes de magasins et de restaurants.

**La preuve.** Elle reste largement captive. Les entrepôts Amazon et Whole Foods, propriété d'Amazon, sont des clients captifs, souligne IDC, et ce sont les victoires indépendantes qui compteront. Il y en a : Five Guys, sur plusieurs restaurants dont son plus grand site américain à Las Vegas, et les Boston Celtics. C'est un début, pas un historique. IDC qualifie d'ailleurs la robotique d'entrepôt de niche, et estime qu'eero doit encore se défaire de son image grand public.

**Le canal.** C'est le point le plus sensible. Environ 200 fournisseurs d'accès et opérateurs télécoms, dont Verizon, T-Mobile et Frontier, vendent déjà l'eero grand public. Nick Weaver, côté eero, s'attend à ce que la plupart déploient eero Enterprise sous une forme ou une autre. J'y vois deux scénarios. Dans le premier, le télécom vend directement le Wi-Fi d'entreprise à la chaîne multisite et court-circuite l'intégrateur. Dans le second, eero devient un matériel en marque blanche qu'un MSP (fournisseur de services managés) habille de son propre service. Les offres partenaires ne sont pas détaillées publiquement : impossible, à ce stade, de dire lequel l'emportera.

**La dépendance.** IDC soulève la question AWS pour deux profils : les distributeurs concurrents d'Amazon et les entreprises multicloud. Pour un retailer, faire transiter le trafic de ses magasins par le cloud de son concurrent le plus redouté est une question de gouvernance avant d'être une question technique. Et la portabilité des données (configurations, journaux, historiques) n'est pas documentée, relève Chip Dispatch.

**La concurrence.** Au deuxième trimestre 2026, IDC crédite Cisco de 39,0 % du Wi-Fi d'entreprise, HPE avec Juniper de 17,2 %, Ubiquiti de 12,8 % et Huawei d'environ 11 %. Pour Siân Morgan, chez Dell'Oro, c'est Ubiquiti qu'eero affrontera en premier ; Ubiquiti a d'ailleurs dépassé Huawei pour la troisième place fin 2025. Sur un marché mondial du matériel Wi-Fi d'entreprise que le même IDC chiffre à 10,5 milliards de dollars en 2025, la bagarre se jouera, à mon sens, dans le milieu de gamme multisite. Pas sur les campus.

## Ce qu'on ignore encore, et cinq questions à poser

Soyons honnêtes sur les trous du dossier. À ce jour, les sources publiques ne disent pas :

- le prix de l'abonnement, par équipement, au mois ou à l'année ;
- quel prix correspond à quel modèle de switch ;
- le prix réel de la PoE Gateway (499,99 USD ou 600 à 700 USD selon les sources) ;
- la date précise des livraisons en volume, annoncées pour début 2027 ;
- la taille réelle des sites (500 bornes documentées, jusqu'à 1 000 annoncées) ;
- l'économie réellement constatée chez les Celtics ;
- le sort du matériel si l'abonnement s'arrête, et les conditions d'export des données.

Ces inconnues ne sont pas propres à eero. Elles dessinent la grille que j'applique à tout vendeur cloud-managed, Meraki compris :

1. **Combien coûte un équipement sur cinq ans ?** Matériel, abonnement, indexation, remises de volume. Un prix de switch sans prix d'abonnement n'est pas un prix.
2. **Que devient le matériel si j'arrête de payer ?** Fonctionne-t-il normalement, en mode dégradé, ou plus du tout ? Et à quelle date exacte la garantie s'éteint-elle ?
3. **Puis-je partir avec mes données ?** Configurations, journaux, historiques de performance : format, délai et coût de l'export.
4. **Que fait mon site si le cloud tombe ?** Quels services restent locaux, combien de temps, et avec quelle dépendance à un fournisseur cloud précis ?
5. **Que garantit vraiment le support ?** Un support 24/7 décrit une plage horaire, pas un délai de résolution. Il faut des engagements écrits, avec pénalités.

## Le premier qui publie son coût sur cinq ans gagnera

Je ne crois pas qu'eero Enterprise menace demain les campus de Cisco. En revanche, je le prends très au sérieux sur le multisite, retail et restauration en tête, et plus encore s'il arrive par le canal des télécoms. Une marque connue, une intégration AWS native et une vitrine de 4 000 robots : face à un DSI pressé, l'argumentaire est redoutable.

Ce qu'Amazon révèle surtout, c'est un déplacement. La bataille du Wi-Fi d'entreprise a quitté la radio pour le contrat. Le Wi-Fi 7 est devenu une commodité, et la différence se fait désormais sur trois terrains : la lisibilité du coût sur cinq ans, la réversibilité et la qualité du service. Sur aucun d'eux un opérateur managé n'a de raison de se sentir en retard. À une condition : jouer cartes sur table, plus vite et plus franchement qu'Amazon ne le fait aujourd'hui.

Ma position est simple. Une garantie à vie conditionnée à l'abonnement est acceptable si la sortie est écrite noir sur blanc. Tant qu'eero ne publie ni ses tarifs d'abonnement ni ses conditions de sortie, eero Enterprise reste une promesse séduisante, pas une offre comparable. Le premier acteur qui affichera son coût total sur cinq ans, sortie comprise, aura gagné l'argument. J'aimerais que ce soit un opérateur.

_Vues personnelles, pas position Wifirst._

## Sources

1. [eero — eero Enterprise, page produit (consultée le 3 décembre 2026)](https://eero.com/enterprise)
2. [eero — eero Enterprise, matériel (consultée le 3 décembre 2026)](https://eero.com/enterprise/hardware)
3. [Network World — Amazon launches eero Enterprise for large-scale business Wi-Fi (30 novembre 2026)](https://www.networkworld.com/article/4254710/amazons-eero-targets-large-enterprise-wi-fi-with-cloud-first-design.html)
4. [Telecom Ramblings / TR Newswire — communiqué et réactions d'analystes (30 novembre 2026)](https://newswire.telecomramblings.com/2026/11/amazon-eero-takes-on-enterprise-wi-fi-incumbents/)
5. [Silicon Report — lancement d'eero Enterprise et des premiers switches eero](https://www.siliconreport.com/amazon-s-eero-launches-enterprise-wi-fi-and-its-first-switches)
6. [Magica — eero Enterprise et les centres de traitement Amazon](https://magica.com/news/eero-enterprise-wifi-amazon-fulfillment-centers)
7. [Chip Dispatch — abonnements par équipement et points non divulgués (1er décembre 2026)](https://chipdispatch.com/articles/amazon-pushes-eero-into-enterprise-wi-fi-with-per-device-subscriptions)
8. Relais de GeekWire, utilisés pour le recoupement des prix et de la disponibilité : [Zubiqo](https://zubiqo.com/news/amazon-s-eero-launches-eero-enterprise-wi-fi-platform-with-first-switches-starting-at-1-299-1qxtp6) ; [Lavx](https://news.lavx.hu/article/amazon-s-eero-launches-enterprise-wi-fi-starting-with-its-own-warehouses)
9. [Cisco Meraki — Licensing FAQs](https://documentation.meraki.com/General_Administration/Licensing/Meraki_Licensing_FAQs)
10. [IDC — parts de marché du Wi-Fi d'entreprise au T2 2026 et analyse de Brandon Butler, via Telecom Ramblings](https://newswire.telecomramblings.com/2026/11/amazon-eero-takes-on-enterprise-wi-fi-incumbents/)
11. [Dell'Oro — analyse de Siân Morgan, via Telecom Ramblings](https://newswire.telecomramblings.com/2026/11/amazon-eero-takes-on-enterprise-wi-fi-incumbents/)

_Note : l'article source de GeekWire n'a pas pu être consulté directement ; les chiffres qui en proviennent sont repris via les relais listés ci-dessus._
