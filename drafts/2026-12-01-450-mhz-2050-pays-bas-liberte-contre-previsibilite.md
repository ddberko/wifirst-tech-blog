## Le luxe de savoir où l'on sera en 2050

Peu d'entreprises savent sur quelle fréquence parleront leurs capteurs en 2050. Alliander et Stedin, deux gestionnaires de réseaux de distribution d'énergie aux Pays-Bas, le savent désormais. Le 30 novembre, Nokia et Utility Connect, leur coentreprise, ont annoncé un accord pluriannuel pour bâtir un réseau national dédié aux objets critiques : compteurs communicants, pilotage et supervision du réseau électrique, communications entre machines. Le tout sur une bande basse, autour de 450 MHz, attribuée à Utility Connect jusqu'en 2050.

Ce mois-ci, la France éteint sa 2G. Selon le calendrier de l'ARCEP, le régulateur des télécoms, Orange l'a coupée le 20 octobre, et SFR comme Bouygues Telecom bouclent leurs fenêtres d'arrêt d'ici au 15 décembre. Téléalarmes d'ascenseur, télésurveillance, pilotage du chauffage : ce qui tournait encore sur ce réseau doit migrer. Au rythme fixé par quelqu'un d'autre.

Disons-le d'emblée : chez Wifirst, le 450 MHz n'est pas notre terrain. Nos clients sont des hôtels, des enseignes de retail, des résidences étudiantes, pas des gestionnaires de réseau électrique. Mais ce contrat est un cas d'école rare. À l'échelle d'un pays, il éclaire une question que chaque DSI se pose à l'échelle d'un immeuble : louer la disponibilité sur un réseau public, ou la posséder sur un réseau dédié ? Les Néerlandais ont tranché. Ils ont acheté de la prévisibilité. Ce qu'elle leur coûte ne se lit pas dans le montant du contrat, d'ailleurs non divulgué.

## Une voie privée tracée à travers tout un pays

Pour saisir ce qui se joue, pensez au réseau routier. Un réseau mobile public, c'est l'autoroute : large, bien entretenue, ouverte à tous les véhicules du marché. Mais elle est partagée, et c'est le concessionnaire qui décide quand il ferme une voie, ou quand il en interdit l'accès aux modèles trop anciens. Un spectre dédié, c'est une voie privée tracée à travers le pays. Personne d'autre n'y roule. En contrepartie, il faut la construire, l'entretenir, et se contenter des rares véhicules homologués pour son gabarit.

Utility Connect a choisi la voie privée, et ce n'est pas nouveau : la coentreprise exploite un réseau dédié aux utilities depuis 2014. Ce qui change, c'est la technologie. Le nouveau réseau sera en LTE-M, la variante basse consommation de la 4G pensée pour les objets connectés : peu de débit, une consommation réduite, une couverture étendue. Et il opère à 450 MHz, une fréquence basse. Plus une onde est basse, plus elle porte loin et mieux elle traverse les murs. C'est précieux quand les objets à joindre dorment dans des armoires techniques, des sous-sols ou des postes de transformation.

Côté fournisseur, Nokia livre un ensemble complet : un cœur de réseau conçu pour les utilities (Core Enterprise Solution for Utilities), sa suite Digital Operations, l'outil de gestion de réseau MantaRay NM, une passerelle de sécurité et un package de services sur mesure. Le déploiement initial porte sur plus de 200 sites radio. Il a démarré en 2026.

Viennent ensuite les chiffres qui font les titres. Selon le communiqué Nokia, le réseau doit supporter 6 millions d'objets connectés au démarrage, avec une extension possible jusqu'à 10 millions et une couverture nationale complète. Deux précisions s'imposent. D'abord, c'est un dimensionnement, pas un parc raccordé : rien n'indique que 6 millions d'objets sont connectés aujourd'hui, ni à quelle date le plafond de 10 millions serait atteint. Ensuite, si toute la presse spécialisée reprend ces chiffres, elle reprend le même communiqué. Une seule origine, déclarative, sans audit tiers.

Dernier point, qui mérite d'être écrit noir sur blanc. À l'heure où j'écris, je n'ai trouvé aucun commentaire d'analyste indépendant sur cet accord. Tout le discours public vient des deux signataires : Arjan Olde Damink, CEO d'Utility Connect, et Patrick Langelaan, VP Mission Critical Enterprise Europe chez Nokia. Tous deux présentent le réseau comme une plateforme appelée à servir les utilities néerlandaises pendant des décennies. C'est leur rôle. Ce n'est pas une évaluation.

![INLINE 1](https://storage.googleapis.com/wifirst-tech-blog.firebasestorage.app/images/450-mhz-2050-pays-bas-liberte-contre-previsibilite-inline-1.png)
*Réseau public ou spectre dédié : l'autoroute partagée contre la voie privée, chacune avec ses propres règles d'accès.*

## Exclusif ne veut pas dire illimité

Le communiqué présente la licence comme exclusive et valable jusqu'en 2050 au moins. Pour comprendre ce que recouvre ce mot, il faut remonter à avril 2024. Le ministère néerlandais des Affaires économiques et du Climat attribue alors à Utility Connect un bloc de la bande 450 MHz baptisé phase B : 2x1,5 MHz, soit deux canaux de 1,5 MHz, l'un pour la voie montante, l'autre pour la voie descendante. La licence court jusqu'en 2050 et impose une technologie de génération 4G au minimum. Le bloc voisin, la phase A, de même largeur et déjà prolongé jusqu'en 2035, passe lui aussi sous la gestion d'Utility Connect de 2035 à 2050.

Sur le papier, Utility Connect dispose donc de 2x3 MHz jusqu'en 2050. Dans les faits, le tableau est plus serré. Une étude de Dialogic publiée en mars 2025, consacrée à la voix critique dans les zones énergétiques de la mer du Nord, apporte la nuance absente du communiqué. À terre, Utility Connect doit maintenir jusqu'en 2035 une porteuse (un canal radio) de l'ancienne technologie, le CDMA450. Conséquence : une seule porteuse LTE-M possible à terre jusqu'en juillet 2035.

Cela éclaire une divergence entre sources. Le communiqué décrit un réseau *greenfield*, construit de zéro ; IoT Insider écrit qu'il remplace l'infrastructure existante. Les deux lectures se rejoignent. Le LTE-M est neuf, mais il succède à un réseau CDMA450 qui, selon Dialogic, cohabitera avec lui à terre pendant près d'une décennie.

```mermaid
flowchart TD
  A["2014 : réseau privé des utilities, en CDMA450"] --> B["Avril 2024 : phase B attribuée, 2x1,5 MHz, jusqu'en 2050"]
  B --> C["2026 : accord avec Nokia, début du déploiement LTE-M"]
  C --> D["Jusqu'en juillet 2035 : une seule porteuse LTE-M à terre, le CDMA450 reste en service"]
  D --> E["2035 : fin de la prolongation de la phase A, reprise par Utility Connect jusqu'en 2050"]
  E --> F["2050 : échéance de la licence (au moins 2050 selon le communiqué)"]
```
*De 2014 à 2050 : la licence 450 MHz d'Utility Connect, et la contrainte qui pèse sur la capacité LTE-M jusqu'en 2035.*

Faisons maintenant un raisonnement de coin de table. C'est une hypothèse de l'auteur, qu'aucune source ne calcule : faire tenir 6 à 10 millions d'objets sur une seule porteuse LTE-M d'environ 1,4 MHz suppose un trafic très faible par objet. C'est plausible pour des compteurs qui remontent quelques messages courts. Ça l'est beaucoup moins si l'on veut y empiler des usages bavards, ou si la montée en charge arrive avant 2035.

Dialogic soulève un second point. L'étude juge la voix critique normalisée par le 3GPP, l'organisme qui standardise les réseaux mobiles, peu compatible avec le LTE-M (ces services sont regroupés sous le sigle MCX, pour *Mission Critical*). Or le communiqué cite les communications critiques parmi les usages du réseau. Pas forcément contradictoire : une donnée critique n'est pas une conversation radio. Mais c'est exactement le genre de nuance qu'un acheteur doit faire préciser par écrit. Avant la signature, pas après.

## Le second prix : un écosystème à la taille d'un atelier

La voie privée a un coût moins visible que la facture : les véhicules. D'après le rapport 2022 de la 450 MHz Alliance, cinq bandes LTE sont normalisées dans la plage 380-512 MHz : les bandes 31, 72 et 73 autour de 450 MHz, les bandes 87 et 88 autour de 410 MHz. Toutes acceptent le LTE, le LTE-M et le NB-IoT, l'autre variante bas débit de la 4G. Ni le communiqué ni les articles que j'ai lus ne précisent laquelle exploitera le réseau néerlandais.

Le vrai sujet, c'est le nombre de terminaux. Le dernier état des lieux public que j'ai pu lire date d'avril 2022. La 450 MHz Alliance y recensait 187 appareils compatibles avec ces bandes basses, d'après des données de janvier 2022 de la GSA, l'association mondiale des fournisseurs de l'industrie mobile. Compteurs et routeurs dominaient nettement. L'alliance jugeait elle-même cet écosystème correct au regard du nombre de réseaux commerciaux, mais assez limité comparé à l'ensemble de l'industrie mobile mondiale. Ces chiffres ont près de cinq ans. Ils ne décrivent pas 2026 et je ne les présente pas comme tels : ils donnent un ordre d'idée du point de départ.

Les choses bougent, lentement. Depuis le 6 juin 2024, le GCF (Global Certification Forum, l'organisme qui certifie l'interopérabilité des terminaux mobiles) certifie des appareils sur les bandes 31 et 72. Il prévoit d'étendre ce programme au LTE-M et à la 5G RedCap, une version allégée de la 5G destinée aux objets, sans date annoncée. Des modules LTE-M couvrant ces bandes existent sur le marché. Mais entre un module disponible et un catalogue où l'on peut mettre trois fournisseurs en concurrence, il y a un monde.

La physique ajoute sa part. À 450 MHz, la longueur d'onde avoisine 67 centimètres : une antenne efficace prend de la place, bien plus que pour les bandes mobiles grand public. Rien d'insurmontable sur un compteur ou un routeur industriel. Un vrai sujet d'intégration dès qu'on vise un capteur compact.

Côté infrastructure, la dépendance est assumée. Cœur de réseau, gestion, sécurité et services viennent du même équipementier. Ce n'est pas un reproche : sur un réseau critique de cette taille, un intégrateur unique simplifie la chaîne de responsabilité. Mais sur près d'un quart de siècle, ce n'est plus un contrat, c'est un mariage. Et un mariage se négocie sur la clause de séparation autant que sur la cérémonie.

Le modèle n'est pas isolé, et l'Allemagne donne l'échelle. En octobre 2025, l'opérateur 450connect y a activé son millième site radio et revendique une couverture de 90 % du territoire, avec une résilience annoncée de 72 heures en cas de coupure secteur. Ses usages couvrent l'énergie, l'eau, le transport, la logistique et la santé. Chiffres déclaratifs, eux aussi. Mais ils rappellent que les 200 sites néerlandais sont une première phase, pas une couverture nationale.

![INLINE 2](https://storage.googleapis.com/wifirst-tech-blog.firebasestorage.app/images/450-mhz-2050-pays-bas-liberte-contre-previsibilite-inline-2.png)
*Quelques modules, une antenne encombrante : à 450 MHz, l'écosystème de terminaux se compte en références, pas en catalogues.*

## Ce que la prévisibilité achète vraiment

Revenons à l'autoroute. Le réseau mobile public offre ce que la voie privée n'aura jamais : un écosystème immense, des modules produits en masse, une couverture déjà construite. Ce qu'il n'offre pas, c'est la maîtrise du calendrier. Un opérateur mobile s'engage sur un service, pas sur la durée de vie d'une génération de réseau pour vos objets. La 2G française en fait la démonstration ce mois-ci.

Le spectre dédié inverse la relation. Utility Connect appartient aux gestionnaires de réseau qui l'utilisent : l'exploitant et le client sont, à peu de choses près, la même entité. Aucun opérateur tiers ne viendra leur annoncer l'arrêt de la génération radio dont dépendent leurs compteurs. La décision leur appartient, dans le cadre de leur licence. Voilà ce qu'Alliander et Stedin ont acheté : un horizon de planification qui ressemble enfin à celui d'un réseau électrique.

Prévisibilité ne veut pas dire garantie mesurée. Aucun engagement chiffré de disponibilité ou de latence n'a été publié pour le réseau néerlandais. Peut-être en existe-t-il un dans le contrat ; il n'est pas public. Or c'est le fil rouge de nos derniers articles, du NaaS de campus (le réseau vendu comme un service) à la RFC 10064 : un engagement de niveau de service (SLA, ou SLO dans le vocabulaire de la RFC) qui n'est mesuré ni par un tiers ni par le client avec ses propres sondes reste une promesse. Un réseau dédié déplace la question. Il ne la supprime pas. Quand le client et l'exploitant ne font qu'un, qui écrit le rapport d'incident ?

## Dans un immeuble, la même équation en miniature

Transposons. Un hôtel, une résidence étudiante ou un magasin abrite lui aussi des objets critiques qui parlent peu mais ne doivent jamais se taire. L'ARCEP en dresse la liste parmi les équipements touchés par l'arrêt de la 2G : alarmes et télésurveillance, téléalarmes d'ascenseurs, gestion de l'eau, pilotage du chauffage, interphones connectés.

Le calendrier, lui, est serré. D'après la fiche entreprises de l'ARCEP, qui précise qu'il peut encore évoluer, Orange a éteint sa 2G le 20 octobre 2026. Free Mobile, qui n'a pas de réseau 2G propre, suit le calendrier d'Orange. SFR coupe entre le 16 novembre et le 15 décembre. Bouygues Telecom coupe entre le 1er et le 15 décembre, après avoir commencé dès le 15 novembre à Brest, Guipavas, Nancy et Vandœuvre. La 3G, elle, reste en service : arrêt prévu en 2028 chez Orange, fin 2028 chez SFR, fin 2029 chez Bouygues Telecom. Nous avions détaillé en octobre l'audit des bâtiments qu'impose la coupure d'Orange. Le sujet n'a pas vieilli.

Face à cette échéance, trois familles de solutions s'offrent au gestionnaire d'un bâtiment. Elles ne vendent pas la même chose.

- **LTE-M ou NB-IoT sur le réseau d'un opérateur mobile.** Écosystème large, couverture existante, aucune infrastructure à poser. Mais la disponibilité dépend d'un contrat, et la durée de vie de la génération radio dépend d'une feuille de route que vous ne contrôlez pas.
- **Un réseau LoRaWAN en bande ISM**, ces fréquences libres utilisables sans licence. Longue portée, très faible consommation, infrastructure maîtrisable. En revanche, un débit minime, et aucune protection contre les voisins qui partagent la même bande.
- **Le Wi-Fi HaLow (802.11ah)**, un Wi-Fi sub-GHz qui fonctionne lui aussi en bande libre, entre 850 et 950 MHz selon les régions, avec un débit nettement supérieur à celui de LoRa. Il repose sur une infrastructure posée et exploitée sur site. Nous lui avions consacré un article en avril.

```mermaid
flowchart LR
  A["Objet critique : compteur, alarme, ascenseur"] --> B{"Qui garantit la disponibilité ?"}
  B -->|"Spectre dédié, l'exploitant est le client"| C["Réseau privé 450 MHz (modèle Utility Connect + Nokia)"]
  B -->|"SLA contractuel"| D["LTE-M ou NB-IoT sur réseau mobile public"]
  B -->|"Infrastructure maîtrisée sur site"| E["Wi-Fi HaLow ou LoRaWAN en bandes libres"]
  C --> C1["+ horizon de licence jusqu'en 2050<br/>- écosystème étroit, un seul équipementier"]
  D --> D1["+ écosystème large<br/>- SLA à faire mesurer, extinction des générations"]
  E --> E1["+ maîtrise locale<br/>- pas de couverture étendue garantie"]
```
*Du pays à l'immeuble : trois réponses à la même question, et trois dépendances différentes.*

Aucune de ces options n'est supérieure dans l'absolu. Chacune déplace la dépendance : vers le calendrier d'un opérateur, vers la qualité d'une infrastructure locale, ou vers un écosystème étroit. Avant de comparer les fiches techniques, je pose trois questions, toujours dans cet ordre.

1. **Qui garantit la disponibilité, et qui la mesure ?** Un SLA que seul le fournisseur mesure, c'est un bulletin météo rédigé par l'organisateur du pique-nique.
2. **Combien de fournisseurs de modules pouvez-vous mettre en concurrence ?** Si la réponse est un seul, votre prochain renouvellement de terminaux se négociera en position de faiblesse.
3. **Quelle est la clause de sortie ?** Préavis, portabilité des objets, réversibilité de la supervision : ce qui n'est pas écrit le jour de la signature ne le sera jamais.

![INLINE 3](https://storage.googleapis.com/wifirst-tech-blog.firebasestorage.app/images/450-mhz-2050-pays-bas-liberte-contre-previsibilite-inline-3.png)
*Ascenseur, chaufferie, couloir : à l'échelle d'un bâtiment, les objets critiques posent la même question que le réseau néerlandais.*

## Rédigez la dépendance avant de choisir la radio

Le réseau néerlandais n'est pas un modèle à copier. C'est un modèle à lire. Pour des gestionnaires de réseau dont les actifs vivent des décennies, payer la prévisibilité en écosystème étroit et en fournisseur unique est un arbitrage cohérent. Ils ont regardé leur horizon, choisi leur dépendance, et l'ont inscrite dans une licence qui court jusqu'en 2050.

Pour un hôtel ou une résidence étudiante, l'arbitrage n'est pas le même. La leçon, si. L'extinction de la 2G montre ce que coûte une dépendance non écrite : le calendrier de quelqu'un d'autre devient votre urgence. Le spectre dédié montre ce que coûte une dépendance choisie : moins de fournisseurs, moins de marge de négociation, mais un horizon que vous tenez en main.

Ma position est simple. Il n'existe pas d'architecture IoT sans dépendance. Il existe des dépendances rédigées et des dépendances subies. Le bon ordre de travail n'est donc pas la techno, puis le contrat. C'est l'inverse : disponibilité, écosystème, sortie, et seulement ensuite la radio.

Les Néerlandais ont fait cet exercice à l'échelle d'un pays. Faites-le à l'échelle d'un immeuble, maintenant, pendant que la 2G s'éteint. Selon le calendrier actuel de l'ARCEP, la 3G vous laisse jusqu'en 2028 pour ne pas refaire la même erreur une génération plus tard.

---

_Vues personnelles, pas position Wifirst._

## Sources

1. [StockTitan, miroir du communiqué Nokia et Utility Connect (30 novembre 2026)](https://www.stocktitan.net/news/NOK/nokia-and-utility-connect-agree-multi-year-deal-to-modernize-the-mtjxlzjosxf6.html)
2. [Yahoo Finance, syndication GlobeNewswire du communiqué (30 novembre 2026)](https://finance.yahoo.com/technology/articles/nokia-utility-connect-agree-multi-080000717.html)
3. [The Fast Mode, Nokia et Utility Connect construisent un réseau LTE-M national à 450 MHz (30 novembre 2026)](https://www.thefastmode.com/technology-solutions/51626-nokia-utility-connect-partner-to-build-nationwide-450-mhz-lte-m-critical-communications-network-in-the-netherlands)
4. [IoT Insider, réseau privé 450 MHz pour les utilities néerlandaises (30 novembre 2026)](https://www.iotinsider.com/industries/communications/nokia-to-build-450-mhz-private-network-for-dutch-energy-utilities)
5. [Critical Communications Review, attribution de la licence 450 MHz à Utility Connect jusqu'en 2050 (15 avril 2024)](https://www.criticalcommunicationsreview.com/ccr/other-news/113232/utility-connect-awarded-450-mhz-license-through-2050-in-the-netherlands)
6. [Dialogic, étude sur la voix critique en LTE450 dans les zones énergétiques de la mer du Nord (mars 2025)](https://dialogic.nl/en/projecten/missiekritische-spraak-met-lte450-in-energiegebieden-op-de-noordzee)
7. [450 MHz Alliance, Annual Equipment Report (avril 2022, données anciennes)](https://www.icasa.org.za/uploads/files/450Alliance-annual-equipment-report-P-rev-Final.pdf)
8. [GCF via 3GPP, certification des terminaux sur les bandes 450 MHz (6 juin 2024)](https://3gpp.org/news-events/partner-news/gcf-450)
9. [Critical Communications Review, 450connect atteint 1 000 sites et 90 % de couverture en Allemagne (10 octobre 2025)](https://www.criticalcommunicationsreview.com/ccr/news/117198/450connect-achieves-1-000-radio-sites-reaching-90-national-coverage-to-strengthen-germany-s-critical-infrastructure-resilience)
10. [ARCEP, fiche entreprises sur l'extinction des réseaux 2G et 3G (consultée le 1er décembre 2026)](https://www.arcep.fr/mes-demarches-et-services/entreprises/fiches-pratiques/extinction-reseaux-mobiles-2g-3g.html)
