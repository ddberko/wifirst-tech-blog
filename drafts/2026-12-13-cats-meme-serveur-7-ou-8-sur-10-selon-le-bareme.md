## Même machine, même seconde, deux notes

Prenez un petit serveur posé dans la baie technique d'un hôtel. Même seconde, même charge, mêmes mesures. Deux équipes lui attribuent une note de 0 à 10 en appliquant le même projet de standard, sans en trahir une ligne. La première obtient 8 : la machine devient « prioritaire » pour recevoir le trafic. La seconde obtient 7 : elle n'est plus qu'une option.

Personne ne s'est trompé.

Ce scénario n'est pas un incident vécu. C'est un calcul que j'ai refait à partir de l'exemple chiffré publié en annexe du texte, en ne changeant qu'une chose : le poids donné à la qualité du lien réseau. Le texte vient de l'IETF (Internet Engineering Task Force, l'organisme qui écrit les standards de l'Internet). Il décrit comment un réseau peut choisir, parmi plusieurs serveurs capables de rendre le même service, celui qui est le mieux placé pour répondre. Le 11 décembre 2026, il est entré dans sa dernière ligne droite au sein de son groupe de travail.

Pourquoi un DSI devrait-il s'en soucier ? Parce que les « scores de santé » sur 10 envahissent déjà les offres de contrôleurs Wi-Fi, de plateformes de calcul sur site et d'outils d'exploitation assistée par IA. Nous les achetons pour des centaines d'hôtels, de magasins et de résidences étudiantes. Ce futur standard fixe l'échelle de la note. Il ne fixe pas le barème. Et c'est le barème qui décide où part le trafic.

## Le bulletin de notes des serveurs

Le projet s'appelle CATS, pour Computing-Aware Traffic Steering : un aiguillage du trafic qui tient compte de l'état des serveurs, pas seulement de la distance réseau. Aujourd'hui, une requête part vers le site le plus proche ou le moins coûteux à joindre, même si la machine au bout sature. Le cadre a été publié en octobre 2026 dans deux RFC informatives (10053 pour l'architecture, 10054 pour les cas d'usage et les exigences), toutes deux limitées au réseau d'un seul opérateur.

Le document qui nous occupe, `draft-ietf-cats-metric-definition-16`, dit quoi mesurer et comment l'exprimer. Pour le lire sans migraine, pensez à un bulletin scolaire.

- **Niveau 0, les copies brutes.** Processeur, mémoire, charge du NPU (la puce dédiée à l'IA), débit, délai, perte, requêtes ou tokens par seconde. Chaque mesure garde son unité d'origine.
- **Niveau 1, les notes par matière.** Quatre catégories : calcul, communication, service, et une catégorie composée qui combine les autres.
- **Niveau 2, la moyenne générale.** Un score unique, sans unité, de 0 à 10, avec ses mentions : de 0 à 3, « capacité faible, déconseillé pour l'aiguillage » ; de 4 à 7, « capacité moyenne, optionnel » ; de 8 à 10, « capacité élevée, prioritaire ».

Chaque valeur publiée porte aussi son état civil : une source (valeur nominale, estimation ou mesure directe), une heure d'observation, une durée de validité et une fenêtre de mesure de 10 secondes par défaut. Le texte demande enfin l'ouverture d'un registre officiel « CATS Metrics », avec cinq entrées et onze identifiants.

Le parallèle scolaire tient jusqu'au bout, et c'est là qu'il devient inconfortable. Au bac, l'échelle, les mentions et les coefficients sont nationaux. Dans CATS, l'échelle et les mentions sont normées. Les coefficients, non.

Côté calendrier, l'historique public du document enregistre le 11 décembre 2026 son passage en WGLC (Working Group Last Call, le dernier appel du groupe de travail), avec un statut visé de « Proposed Standard ». Zone grise, à signaler sans la trancher : le jalon du groupe évoque encore une publication « Informational ». Les auteurs viennent de China Mobile, Huawei, Telefonica et Qualcomm. Parmi les contributeurs figurent Orange et Aruba (HPE), seul lien direct avec le monde Wi-Fi. Je n'en tire aucune conclusion sur une intention produit.

![INLINE 1](https://storage.googleapis.com/wifirst-tech-blog.firebasestorage.app/images/cats-meme-serveur-7-ou-8-sur-10-selon-le-bareme-inline-1.png)
*Trois étages : des dizaines de mesures brutes en bas, quatre notes par catégorie au milieu, un seul score de 0 à 10 au sommet.*

## Mêmes notes, autres coefficients

L'annexe B.1 du draft contient un exemple chiffré, et c'est le passage le plus instructif du document. Une instance de service reçoit trois notes de niveau 1 : 8 en calcul, 6 en communication, 9 en service. L'opérateur les pondère à 0,4 / 0,3 / 0,3, ce qui donne 7,7. Il passe ce résultat dans une sigmoïde, une courbe en S qui tasse les extrêmes et étire le milieu, centrée sur 5 avec une pente de 2. Sortie : 7,94, arrondi à 8. Mention « prioritaire ».

Changez maintenant d'opérateur. Celui-ci transporte surtout de la visioconférence et de la voix : pour lui, la qualité du lien prime. Il pondère à 0,2 / 0,6 / 0,2. Mêmes notes, même courbe. La moyenne tombe à 7,0, la sigmoïde renvoie 7,31, arrondi à 7. Mention « optionnel ».

Ce second calcul est le mien, pas celui de l'IETF. Il ne demande aucune contorsion : un seul jeu de poids change, et l'instance change de catégorie.

```mermaid
flowchart LR
  IN["Notes de niveau 1<br/>calcul 8 / communication 6 / service 9"]
  IN --> R1["Recette A (annexe B.1)<br/>poids 0,4 / 0,3 / 0,3<br/>sigmoïde centre 5, pente 2"]
  IN --> R2["Recette B (illustration)<br/>poids 0,2 / 0,6 / 0,2<br/>sigmoïde centre 5, pente 2"]
  R1 --> S1["7,7 → 7,94 → score 8<br/>mention : prioritaire"]
  R2 --> S2["7,0 → 7,31 → score 7<br/>mention : optionnel"]
  S1 --> D1["Instance favorisée"]
  S2 --> D2["Instance en simple option"]
  style S1 fill:#2a503a,stroke:#33cc33,stroke-width:2px,color:#fff
  style S2 fill:#5c3a3a,stroke:#cc3333,stroke-width:2px,color:#fff
```
*Calcul de l'auteur d'après l'annexe B.1 du draft -16. La recette A reprend les paramètres de l'annexe ; la recette B est un exemple d'illustration, pas un cas publié par l'IETF.*

Défaut de conception ? Non : choix assumé, écrit noir sur blanc. Le §4.2.1 précise que les fonctions d'agrégation « ne sont pas standardisées dans ce document » et restent « propres à chaque implémentation et contrôlées par les politiques de l'opérateur ». Le §4.2.2 en dit autant des fonctions de normalisation. Les mesures brutes de niveau 0, elles, sont laissées aux outils et aux ressources qui les produisent.

La raison tient dans le §5 : selon les déploiements, le niveau 0 peut recouvrir des centaines, voire des milliers de métriques distinctes. Je comprends le raisonnement. Imposer une recette unique pour un GPU de datacenter, la puce IA d'une borne Wi-Fi et la carte d'un routeur, ce serait légiférer pour un pays dont on ignore encore la géographie.

Mais la conséquence est mécanique. Tant que personne n'a écrit le barème, un 8 publié par un fournisseur et un 8 publié par un autre ne parlent pas la même langue. La norme fixe le cadran. Pas le moteur.

## Une recette renvoyée de guichet en guichet

Si la recette n'est pas dans le texte, où est-elle ? Le draft répond par trois renvois. Les suivre ressemble à un parcours administratif : le guichet A vous envoie au guichet B, qui n'a pas encore ouvert.

Le premier, on l'a vu : agrégation et normalisation relèvent de la politique de chaque opérateur.

Le deuxième est au §4. Le document ne définit ni format de fil (la manière d'encoder la valeur dans un message) ni protocole de transport, et renvoie ces sujets à des documents ultérieurs. À ma connaissance, aucun draft de groupe de travail ne décrit l'annonce des métriques CATS en BGP (Border Gateway Protocol, le protocole qui échange les routes entre réseaux). Il existe des drafts individuels, comme `draft-ll-idr-cats-bgp-extension` ou `draft-yxl-cats-protocols-applicability-02`. Rien de plus.

Le troisième est au §7.5. La traduction des paramètres de normalisation et d'agrégation en YANG, le langage qui modélise la configuration des équipements réseau, est confiée à un autre texte : `draft-ietf-cats-data-model`. Sa révision -00, datée du 23 septembre 2026, vise une soumission en novembre 2027. D'après sa page de suivi, elle ne modélise encore ni les paramètres de normalisation, ni la fenêtre de mesure ; les objets les plus proches sont des intervalles de mise à jour et de notification. Le renvoi pointe donc vers un document qui ne contient pas encore l'objet promis. Rien d'anormal pour une -00. Mais c'est à surveiller.

```mermaid
flowchart TD
  M["draft metric-definition-16<br/>sémantique, champs, registre"]
  M -->|"pas de format de fil (§4)"| W["Transport des métriques<br/>drafts BGP individuels"]
  M -->|"mapping YANG renvoyé (§7.5)"| Y["draft-ietf-cats-data-model-00<br/>normalisation pas encore modélisée"]
  M -->|"recette libre (§4.2)"| MAN["Manifeste versionné<br/>échelle, bornes, poids, sens, version"]
  MAN --> CAL["Calibration rejouable<br/>charge fixe + corrélation QoE"]
  CAL -->|"écart au-delà du seuil"| MAN
  MAN --> RFP["Clause contractuelle<br/>le seul endroit où le chiffre existe"]
  style MAN fill:#3a4b5c,stroke:#00a8cc,stroke-width:2px,color:#fff
  style RFP fill:#2a503a,stroke:#33cc33,stroke-width:2px,color:#fff
```
*La chaîne de renvois du draft -16 : le seul maillon qui porte un chiffre est celui que l'opérateur et ses fournisseurs écrivent eux-mêmes.*

## Des relecteurs au manifeste

Avant le dernier appel, un texte IETF passe devant des équipes de relecteurs transverses, les « directorates » : sécurité, opérations, routage, métriques de performance. Ce draft a reçu quatre relectures anticipées. Une seule sans réserve finale : la sécurité, d'abord « Has Issues » sur la -08, puis « Ready » sur la -10 le 22 juin.

La relecture opérations de Fung Lim, sur la même version le 2 juillet 2026, a conclu « Has Issues ». En substance : sans section dédiée à l'exploitation, un 7 chez un fournisseur ne garantit rien sur la capacité d'un 7 chez un autre. Le relecteur demandait qui calibre, à quelle fréquence, quel écart déclenche un recalibrage, quel débit d'annonce tenir pour des centaines ou des milliers d'instances. Il reconnaissait aussi un vrai besoin d'interopérabilité. Les slides présentées au groupe mi-juillet faisaient de cette réponse le préalable au dernier appel.

La relecture métriques de performance de Giuseppe Fioccola, sur la -13 le 14 octobre, a rendu « Not Ready ». Motif principal : la description trop floue des entrées du registre. Ce verdict précède les versions -14 à -16, et je n'ai trouvé aucune relecture de suivi. Rien dans le dossier public ne permet d'écrire que ce point est réglé.

La relecture routage de Rakesh Gandhi, sur la -15 le 9 décembre, a conclu « Has Nits ». Il relevait que le §4 promettait un encodage jamais défini. Et que combiner des hertz et des octets exige des règles communes, si l'on veut que deux implémentations produisent des scores comparables. Deux jours plus tard, la -16 reformulait le §4. Le calendrier, lui, a glissé : selon mon décompte, le dernier appel arrive environ neuf mois après la date prévue de soumission à l'IESG (l'instance qui approuve les standards), fixée à mars 2026.

La réponse de fond tient dans une nouvelle section 7. Pas de chiffre : une procédure. Au sein d'un même domaine administratif, les parties s'entendent sur la plage du score (0 à 10 recommandé), la méthode de normalisation et ses bornes, la formule d'agrégation et ses poids, le sens de comparaison. Le tout est consigné dans un « manifeste de configuration formel et versionné », sans négociation dynamique à l'exécution. Le texte en assume la logique : il est « essentiel que tous les fournisseurs aient une compréhension cohérente des scores CATS, faute de quoi les décisions d'aiguillage risquent d'être biaisées ».

Lisez la suite avec attention. Chaque composant doit supposer par défaut que les valeurs des autres fournisseurs, traitées selon les fonctions convenues, sont comparables. Mais pour maintenir cette comparabilité, précise le §7.1, « une calibration opérationnelle reste nécessaire ». La comparabilité n'est donc pas garantie : c'est une hypothèse de travail, que la calibration doit vérifier.

Celle-ci intervient au déploiement, après chaque modification du manifeste, puis périodiquement. Elle se déclenche si l'écart entre fournisseurs dépasse un seuil configuré, si la part de scores anormaux dépasse une limite configurée, ou si les scores divergent durablement de la QoE (qualité d'expérience) mesurée côté application. Aucun de ces seuils n'a de valeur dans le texte.

Même le seul chiffre de calibration reste glissant. Pour le score de niveau 2, le registre demande un écart « inférieur à 0,1 (un score anormal tous les dix tours de test) ». À ma lecture, deux notions accolées : un centième de l'échelle, un dixième des tours. Avec des scores arrondis à l'entier, comme dans l'annexe, un écart sous 0,1 veut simplement dire « identique ».

C'est honnête, et sans doute la seule réponse possible à ce stade. Mais une procédure sans chiffre reste un formulaire vierge. Quelqu'un doit le remplir.

![INLINE 2](https://storage.googleapis.com/wifirst-tech-blog.firebasestorage.app/images/cats-meme-serveur-7-ou-8-sur-10-selon-le-bareme-inline-2.png)
*La calibration selon le §7.1 : une charge de référence, plusieurs fournisseurs, et un écart toléré que la norme laisse à fixer.*

## Dans la baie technique d'un hôtel

Soyons clairs : CATS n'est pas un produit à commander pour un parc Wi-Fi. Il suppose un réseau d'opérateur, avec ses calculateurs de chemins, ses contrôleurs et ses routeurs d'entrée. Je n'ai identifié aucun déploiement en Wi-Fi, en hôtellerie ou en retail. La seule donnée d'usage trouvée est un communiqué de ZTE et China Mobile au Mobile World Congress de mars 2024 : un routeur présenté comme le premier du genre, et plus de 30 % d'utilisation supplémentaire des sites de calcul edge. Ni latence, ni méthode, ni suivi publié depuis. Une promesse de vendeur, pas une preuve. Aucune couverture indépendante, presse spécialisée ou analyste, n'est venue la compléter.

Je ne vois donc pas un parc hôtelier déployer CATS tel quel. Sa structure, en revanche, fait une excellente grille d'achat. Quand un fournisseur de plateforme edge, de contrôleur Wi-Fi ou d'AIOps (exploitation assistée par IA) vous vend un « health score » sur 10, posez-lui les questions que CATS se pose : quelles mesures brutes, quelle recette, quelle fraîcheur, quelle source.

Sur un nœud de site, mini-serveur de baie ou borne dotée d'une puce IA, retenez peu de signaux, bruts, en unités de base. Processeur, mémoire, charge du NPU, débit, perte et délai du lien montant, requêtes et tokens par seconde pour l'inférence locale. La philosophie de Prometheus, que le draft cite comme exemple de télémétrie de niveau 0, est la bonne : des secondes et des octets, des ratios plutôt que des pourcentages, des compteurs bruts dont l'outil calcule lui-même les taux. Un compteur se recalcule. Un score pré-cuit, non.

Le draft fournit même l'argument contractuel. Son §7.2 prévoit que, si la négociation des paramètres échoue, les parties peuvent se rabattre sur une métrique de niveau 0, avec unité et source explicites. La norme elle-même fait du niveau 0 le filet de sécurité. Un fournisseur qui vous le refuse vous retire ce filet.

Côté fraîcheur, les ordres de grandeur du texte font un bon point de départ. Fenêtre de 10 secondes, une mise à jour au plus par fenêtre et par instance. Dernière valeur valide conservée deux à trois fenêtres, puis déclassement de l'instance, puis repli sur un aiguillage purement réseau. Trois alarmes méritent d'exister dès le premier jour : le score figé alors que les mesures brutes bougent, la chute brutale, et la contradiction entre niveau 1 et niveau 2.

Reste la sécurité, où le ton change. Le §8 rappelle que les métriques CATS « ne sont pas de simples données de télémétrie, mais des entrées importantes de la logique de sélection ». Suivent cinq exigences au niveau d'obligation le plus fort de l'IETF, le MUST : intégrité, authenticité, contrôle des publieurs, protection contre le rejeu, chiffrement en transit. Le contraste est saisissant. On impose de signer une valeur dont la recette reste libre.

![INLINE 3](https://storage.googleapis.com/wifirst-tech-blog.firebasestorage.app/images/cats-meme-serveur-7-ou-8-sur-10-selon-le-bareme-inline-3.png)
*Un nœud edge dans une baie hôtelière : peu de signaux, bruts, en unités de base, plutôt qu'un score pré-calculé.*

## Achetez le barème, pas la note

Ma position est simple. CATS est un texte sérieux, plutôt honnête sur ses limites. Mais un acheteur qui se contente d'un « compatible CATS » ou d'un « score de 0 à 10 » achète un cadran. Le chiffre qui compte vit dans le manifeste et dans la calibration. La norme ne le fixe pas : le contrat doit le faire.

L'IETF fournit elle-même l'argument. Sa RFC 6390, qui encadre depuis 2011 la définition des métriques de performance, exige que toute définition précise l'algorithme exact de calcul, les unités et la précision temporelle. CATS ne revendique pas ce statut, mais l'une de ses relectures l'a examiné sous cet angle. Exiger le manifeste, c'est demander à un fournisseur ce que l'IETF exige de ses propres auteurs depuis quinze ans.

Voici où vit chaque chiffre aujourd'hui, et où il doit vivre demain.

| Paramètre | Ce que fixe le draft -16 | Ce que le contrat doit fixer |
|---|---|---|
| Échelle et normalisation | 0 à 10 recommandé ; méthode et bornes à négocier | Méthode, bornes, sens de comparaison, version du manifeste |
| Agrégation | Libre, « politiques de l'opérateur » | Formule et poids écrits ; tout changement notifié puis recalibré |
| Mesures brutes | Hors périmètre ; repli possible sur le niveau 0 | Export en unités de base, avec source et horodatage |
| Fraîcheur et cadence | Fenêtre de 10 s, tolérance de 2 à 3 fenêtres | Durée de validité, comportement à péremption, débit d'annonce à N sites |
| Recalibrage | Déclencheurs prévus, aucun seuil chiffré | Jeu de charge rejouable, seuil d'écart fixé par l'acheteur |
| Lien avec l'expérience | Divergence durable avec la QoE : recalibrage | Site pilote, métrique QoE nommée, divergence = non-conformité |
| Intégrité | Cinq exigences de niveau MUST | Signature, authentification du publieur, anti-rejeu |
| Réversibilité | Hors du périmètre du draft | Export du manifeste et de l'historique des scores en format ouvert |

Ce qu'on ne sait pas mérite d'être dit aussi nettement. Je ne connais aucune implémentation interopérable publique, aucun test d'interopérabilité. La méthodologie de banc d'essai, `draft-yl-bmwg-cats-05`, reste un draft individuel, limité à un seul réseau autonome. Elle laisse seuils et intervalles aux implémenteurs : deux laboratoires n'y produiront pas de résultats comparables sans valeurs partagées. L'issue du dernier appel est inconnue, la relecture « Not Ready » n'a pas été rejouée, et le statut final reste à confirmer.

Rien de tout cela ne justifie d'attendre. Les scores sur 10 sont déjà dans les consoles que nous achetons, et CATS met enfin des mots sur ce qu'il faut exiger. Un 8 sur 10 sans barème n'est pas une mesure. C'est une opinion. Bientôt, une opinion signée.

_Vues personnelles, pas position Wifirst._

## Sources

1. IETF, `draft-ietf-cats-metric-definition-16`, texte intégral, 11 décembre 2026 — https://www.ietf.org/archive/id/draft-ietf-cats-metric-definition-16.txt
2. IETF Datatracker, page du draft et historique des états — https://datatracker.ietf.org/doc/draft-ietf-cats-metric-definition/ ; https://datatracker.ietf.org/doc/draft-ietf-cats-metric-definition/history/
3. OPSDIR, early review de la -10 (Fung Lim), 2 juillet 2026 — https://datatracker.ietf.org/doc/review-ietf-cats-metric-definition-10-opsdir-early-lim-2026-07-02/
4. PERFMETRDIR, early review de la -13 (Giuseppe Fioccola), 14 octobre 2026 — https://datatracker.ietf.org/doc/review-ietf-cats-metric-definition-13-perfmetrdir-early-fioccola-2026-10-14/
5. RTGDIR, early review de la -15 (Rakesh Gandhi), 9 décembre 2026 — https://datatracker.ietf.org/doc/review-ietf-cats-metric-definition-15-rtgdir-early-gandhi-2026-12-09/
6. RFC 10053, framework CATS, octobre 2026 — https://datatracker.ietf.org/doc/rfc10053/
7. RFC 10054, problème, cas d'usage et exigences CATS, octobre 2026 — https://datatracker.ietf.org/doc/rfc10054/
8. `draft-ietf-cats-data-model-00`, 23 septembre 2026 — https://datatracker.ietf.org/doc/draft-ietf-cats-data-model/
9. `draft-yl-bmwg-cats-05`, méthodologie de benchmark CATS, 31 juillet 2026 — https://www.ietf.org/archive/id/draft-yl-bmwg-cats-05.txt
10. RFC 6390, guidelines pour la définition de nouvelles métriques de performance, 2011 — https://www.rfc-editor.org/rfc/rfc6390.html
11. Prometheus, « Writing exporters », consulté le 13 décembre 2026 — https://prometheus.io/docs/instrumenting/writing_exporters/
12. Mobile World Live, China Mobile et ZTE lancent un routeur CATS, 5 mars 2024 — https://www.mobileworldlive.com/china-mobile-and-zte-launch-the-first-computing-aware-traffic-steeringcats-router/
13. `draft-yxl-cats-protocols-applicability-02`, octobre 2026 — https://www.ietf.org/archive/id/draft-yxl-cats-protocols-applicability-02.html
14. IETF 126, slides du groupe CATS sur la définition des métriques, 15 juillet 2026 — https://datatracker.ietf.org/meeting/126/materials/slides-126-cats-2a-cats-metrics-definition-00
15. `draft-ll-idr-cats-bgp-extension` — https://datatracker.ietf.org/doc/html/draft-ll-idr-cats-bgp-extension/
