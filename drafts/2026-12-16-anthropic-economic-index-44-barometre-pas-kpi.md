## Le chiffre qui va s'inviter dans vos comités budgétaires

Quelque part, cette semaine, un directeur général va recevoir une slide avec une phrase choc : « L'IA fait déjà 44 % des tâches toute seule. Source : Anthropic. » Autour de la table, quelqu'un fera le calcul réflexe. Si près de la moitié du travail est automatisable, combien de postes au support, combien d'astreintes, combien de lignes à couper dans le budget 2027 ?

Pour qui dirige la technique d'une chaîne hôtelière, d'un réseau de magasins ou d'un parc de résidences étudiantes, la question n'a rien de théorique. C'est la saison des budgets, et les objectifs d'automatisation chiffrés sont à la mode.

Le chiffre sort du rapport « Undercurrents », publié le 15 décembre 2026 par l'équipe économique d'Anthropic dans le cadre de son Economic Index, une série d'études sur l'usage réel de ses modèles [1]. C'est un travail sérieux, souvent prudent, que je lis avec intérêt. Mais ce 44 % ne mesure pas ce que l'IA fait. Il mesure ce qu'environ 650 utilisateurs de comptes personnels pensent qu'elle pourrait faire, sans pondération, dans un panel mondial.

La nuance n'a rien d'académique. Elle sépare un baromètre d'un indicateur de pilotage. Ma position tient en une ligne : lisez Anthropic comme un baromètre, pilotez avec vos propres logs.

## Ce que mesure vraiment le « 44 % »

Aucun ingénieur Wi-Fi ne dimensionnerait le réseau d'un hôtel de 400 chambres à partir d'un questionnaire « Trouvez-vous le Wi-Fi rapide ? ». On lit les compteurs : débit par point d'accès, déconnexions, tickets ouverts. Le questionnaire dit quelque chose d'utile, la perception des clients. Il ne dit rien de la capacité réelle du réseau. Le 44 % d'Anthropic, c'est le questionnaire.

Les chiffres exacts, d'abord. En avril, les personnes interrogées estimaient que l'IA pouvait réaliser « about 36% » de leurs tâches « entirely on its own ». Elles anticipaient 51 % à un an. En octobre, elles répondaient « about 44% ».

Le périmètre, ensuite. Il est écrit noir sur blanc dans la légende de la figure 5 : environ 650 personnes en emploi ayant répondu à l'enquête en avril et en octobre, données non pondérées. Les réponses se donnent par tranches, et les moyennes sont calculées sur le milieu de chaque tranche. La formulation exacte de la question ne figure pas dans le corps du rapport.

L'appendice méthodologique complète le tableau [2]. Depuis avril 2026, l'enquête tire chaque mois un nouvel échantillon aléatoire parmi les abonnés des offres personnelles (Free, Pro et Max). Les entretiens sont menés par un agent conversationnel maison, « Anthropic Interviewer », et 2 à 3 % d'entre eux sont écartés par un classifieur chargé de repérer les réponses de mauvaise foi. L'échantillon d'analyse d'avril à octobre compte environ 34 000 personnes. Mais seul un répondant d'avril sur cinq environ a été ré-interrogé en octobre, et le 44 % repose sur ce petit sous-ensemble suivi aux deux dates. L'annonce de l'enquête, en avril, ne précisait déjà aucune méthode de pondération [4].

L'enquête est mondiale et, de l'aveu même des auteurs, « not representative of workers in any of these countries ». Les États-Unis pèsent 16 % des répondants, l'Inde 11 %, le Brésil 6 %, le Japon 5 %, l'Allemagne et la Corée du Sud 4 % chacun, sans pondération par pays. Le niveau bouge d'ailleurs avec la population regardée. Pour les quelque 4 200 répondants américains en emploi, l'IA pourrait faire 32 % des tâches, contre 38 % pour l'ensemble, sans que la portée exacte de ce 38 % soit précisée. Trois chiffres, 32, 38 et 44, pour une même famille de question.

Le détail qui devrait arrêter net tout CTO tient en une parenthèse : les comptes fournis par l'employeur sont exclus. On parle de particuliers qui utilisent Claude avec leur abonnement personnel. Pas de salariés qui travaillent sous la gouvernance, les droits d'accès et les procédures de validation d'une entreprise.

Un dernier calcul, le mien et non celui d'Anthropic. Une trajectoire linéaire de 36 % à 51 % en douze mois passe par 43,5 % au bout de six mois. Le panel retombe donc presque pile sur sa propre prévision d'avril. Cela montre que les déclarations sont cohérentes entre elles, pas qu'elles décrivent la réalité. Un étudiant qui annonce 14 sur 20 avant l'examen, puis s'attribue 14 sur 20 après, n'a rien démontré sur sa copie.

Les auteurs, à leur crédit, ne survendent rien. Ils qualifient eux-mêmes leur enquête de « unweighted and small ». Quand la part de répondants qui perçoivent un fort gain de productivité passe de 73 % à 84 % chez les plus exposés et de 61 % à 67 % chez les autres, ils préviennent aussitôt : « our sample is too small to rule out an equal increase in both groups ».

## Déclaré, classé, mesuré : trois autonomies qui ne se valent pas

Le 44 % n'est donc pas de la télémétrie d'exécution autonome. La même série de rapports contient pourtant des mesures plus proches de l'usage réel. Les distinguer est le premier réflexe à prendre.

Le premier niveau, c'est le **déclaré** : une enquête où des utilisateurs estiment ce que l'IA pourrait faire. C'est le cœur du rapport de décembre.

Le deuxième, c'est le **classé par le fournisseur**. En janvier 2026, le rapport « Economic primitives » analysait des conversations anonymisées collectées du 13 au 20 novembre 2025 [7]. Claude y jouait le rôle de classifieur et notait chaque échange selon cinq « primitives » : complexité, compétence, finalité, autonomie (sur une échelle de 1 à 5) et succès. Le taux de succès atteignait 67 % sur Claude.ai contre 49 % via l'API. En mars, « Learning curves » montrait que les utilisateurs de plus de six mois d'ancienneté obtenaient environ 10 % de succès en plus en relatif, soit 3 à 5 points absolus après contrôles [6]. En juin, « Cadences » mesurait que Claude Code, l'agent de programmation d'Anthropic, affichait 0,37 point d'autonomie de plus que le chat et Cowork [5].

Ce deuxième niveau est plus solide que le premier, mais il reste auto-référentiel. Anthropic classe ses propres transcrits avec son propre modèle, Claude Sonnet 4.6, et sonde ses propres utilisateurs [3]. Le fournisseur est à la fois l'objet de la mesure, l'instrument et l'arbitre. Ce n'est pas un procès en malhonnêteté. C'est une question d'architecture de mesure : dans nos métiers, personne n'accepte qu'un équipementier soit seul juge de la disponibilité de ses propres équipements. On pose une sonde indépendante.

Le troisième niveau, c'est le **mesuré chez vous**. Ce sont les journaux de votre passerelle LLM, ce point de passage unique par lequel transitent les appels de vos applications aux grands modèles de langage. Là, vous voyez ce que l'agent a proposé, puis ce qu'un humain a validé, modifié ou annulé.

```mermaid
flowchart LR
  A["Déclaré<br/>Enquête sur comptes personnels<br/>~650 personnes, non pondéré<br/>44 % (oct. 2026)"] --> D{"Qui contrôle la mesure ?"}
  B["Classé par le fournisseur<br/>Claude lit les transcrits<br/>échelle 1-5 (janv. 2026)"] --> D
  C["Mesuré chez vous<br/>Logs de la passerelle LLM<br/>validations, reprises, escalades"] --> D
  D -->|Fournisseur| E["Baromètre macro<br/>non contractuel"]
  D -->|Vous| F["KPI d'exploitation<br/>opposable en contrat"]
```

Seul ce troisième niveau peut devenir un indicateur clé de pilotage (KPI) opposable. Les deux autres renseignent sur la tendance du marché. Ils ne disent rien du taux d'incident, de la reprise humaine ou du coût par ticket de votre centre de supervision.

![Trois couches de mesure de l'autonomie IA : déclaré, classé, mesuré](https://storage.googleapis.com/wifirst-tech-blog.firebasestorage.app/images/anthropic-economic-index-44-barometre-pas-kpi-inline-1.png)
*Déclaré, classé par le fournisseur, mesuré chez soi : trois couches de mesure de l'autonomie, trois niveaux de confiance.*

## Productivité : tout dépend de l'endroit où l'on place le zéro

Le second chiffre du rapport mérite la même vigilance. Les industries américaines les plus exposées à l'IA afficheraient une productivité environ 20 % au-dessus de leur niveau de novembre 2022, contre environ 3 % pour les moins exposées. L'écart frappe. Il faut pourtant le lire comme un niveau cumulé sur près de quatre ans, pas comme l'effet isolé de l'IA.

Imaginez mesurer la croissance d'un enfant avec une toise dont vous choisissez vous-même le zéro. Selon l'endroit où vous le placez, l'enfant a grandi de 1,5 ou de 12 centimètres. C'est, à peu de choses près, ce que montre l'appendice d'Anthropic.

La méthode, d'abord. Les auteurs suivent 63 industries des comptes nationaux américains (BEA, Bureau of Economic Analysis) jusqu'au deuxième trimestre 2026, exploitations agricoles et logement exclus. L'exposition de chaque industrie est déduite des usages observés de Claude, pondérés par l'emploi et la masse salariale. Ils appliquent ensuite une « différence de différences » : comparer l'évolution des industries exposées et des autres, avant et après une date de rupture fixée au premier trimestre 2025.

Le résultat central tient. Le quart d'industries le plus exposé croît de 6,3 points par an de plus que les autres (erreur-type de 1,26), et l'écart résiste aux sept spécifications avec contrôles testées. L'effet continu, lui, est plus fragile : les 2,4 points de croissance supplémentaire pour 10 points d'exposition en plus deviennent non significatifs dès qu'on contrôle la part de télétravail et la part de diplômés.

Vient ensuite la sensibilité à l'estimateur, c'est-à-dire à la toise choisie.

| Estimateur (écart au T2 2026) | Écart estimé (points) | Erreur-type |
|---|---|---|
| Différence de différences, référence 2020 à T3 2022 | 1,5 | 6,7 |
| Imputation linéaire, calée sur 2020 à T4 2024 | 6,0 | 2,9 |
| Différence de différences, référence 2020 à T4 2024 | 8,4 | 2,2 |
| Modèle à variable dépendante retardée (LDV) | 12,2 | 2,5 |

*Écart entre industries exposées et autres selon l'estimateur, lu sur la figure 1 de l'appendice d'Anthropic. Le premier résultat n'est pas significatif.*

De 1,5 à 12,2 points selon la règle. Et si l'on prend le lancement de ChatGPT, fin 2022, comme date de rupture, les effets sont « mostly negative through 2025 ». Ils ne deviennent positifs, de façon imprécise, qu'en 2026. Les auteurs reconnaissent que retenir 2025 comme date de bascule est « somewhat data-driven ». Autrement dit, choisi après avoir regardé les données.

La suite est un modèle d'honnêteté. Extrapolée brutalement, l'analyse attribuerait à l'IA 4,4 points de productivité par an, un chiffre que les auteurs jugent eux-mêmes « implausibly large » : dans leurs données, la productivité n'a progressé que de 1,9 % par an. Leur estimation finale tombe à 0,3 à 1 point par an pour la productivité du travail américaine depuis 2025, « plausible but far from certain ». Le bas de fourchette s'appuie sur des enquêtes auprès des travailleurs (0,4 point) et sur l'OCDE (0,2 point). Le haut reprend la croissance au-dessus de tendance du quart le plus exposé. Et ils ajoutent : « We still suspect that this overstates the contribution of AI so far ».

Dernier signal, macroéconomique celui-là. La productivité globale des facteurs (la part de croissance qui ne s'explique ni par plus de capital ni par plus de travail), une fois corrigée du taux d'utilisation des capacités, « has grown little since late 2023 ». Les auteurs notent eux-mêmes que ce constat pèse contre l'hypothèse de gains de productivité liés à l'IA.

![Quatre règles de longueurs différentes alignées sur une même ligne de base](https://storage.googleapis.com/wifirst-tech-blog.firebasestorage.app/images/anthropic-economic-index-44-barometre-pas-kpi-inline-2.png)
*Quatre estimateurs, quatre longueurs : l'effet de l'IA sur la productivité varie de 1,5 à 12,2 points selon l'estimateur et la période de référence retenus.*

## Ce que disent les thermomètres indépendants

Un baromètre fournisseur se recoupe. Six sources indépendantes d'Anthropic permettent de le faire. Aucune ne livre de chiffre net et définitif.

Commençons par la statistique officielle. Le 8 décembre, le BLS (Bureau of Labor Statistics, l'institut statistique américain du travail) a révisé la productivité du secteur non agricole au troisième trimestre 2026 : +4,9 % en rythme annualisé, contre 3,6 % en estimation préliminaire, et +2,4 % sur un an [9]. La révision vient de la production, revue de 1,2 point. Mon interprétation : quand la série de référence bouge de plus d'un point entre deux publications, un effet IA estimé entre 0,3 et 1 point par an se situe dans l'ordre de grandeur du bruit de révision. Inutile, au passage, d'opposer ces chiffres aux 1,9 % des données d'Anthropic. Périmètres et fenêtres diffèrent.

Côté adoption, les enquêtes se contredisent moins qu'elles ne mesurent des choses différentes. Le Census Bureau, via son enquête de conjoncture auprès des entreprises (BTOS, Business Trends and Outlook Survey), situe l'usage de l'IA entre 17 % et 20 % des entreprises de décembre 2025 à mai 2026 [10]. Le chiffre monte à 37 % pour les entreprises de plus de 250 salariés et à 39,7 % dans le secteur de l'information. Le commerce de détail plafonne autour de 14 %. Pour ceux d'entre nous qui servent des enseignes, le rappel est utile : le retail n'est pas en avance.

Mais la question elle-même a changé en novembre 2025, élargie à « any business function ». La Fed de St. Louis a documenté l'effet dans une note au titre explicite, « How you ask matters » [12]. La reformulation a fait passer le taux d'environ 10 % à 17 %. Sept points qui tiennent largement à la manière de poser la question.

Une note de la Réserve fédérale publiée en avril aligne trois mesures [11] : environ 18 % des entreprises selon le Census, environ 41 % des travailleurs qui utilisent l'IA générative au travail, et 78 % dans une enquête auprès de dirigeants pondérée par l'emploi. Elle met en garde contre le biais de désirabilité sociale, ce réflexe qui pousse à déclarer l'outil dont tout le monde parle, et contre la difficulté à distinguer un usage ponctuel d'une adoption réelle.

Le document de travail du Census CES-WP-26-25, révisé en octobre, apporte la nuance la plus utile pour un CTO [13]. 18 % des entreprises utilisent l'IA dans au moins une fonction, 32 % en pondérant par l'emploi. Parmi elles, 66 % s'en servent uniquement pour augmenter le travail existant. Seules 2 % des entreprises connaissent une baisse d'emploi liée à l'IA. Et la performance commerciale est corrélée à l'étendue de l'intégration, pas au simple fait d'avoir ouvert des abonnements.

Enfin, l'OCDE, selon une dépêche du 11 décembre [14]. Sur 71 652 répondants dans 62 pays, 6 % des salariés utilisent l'IA quotidiennement au travail et 20 % pour leurs tâches de cœur. L'adoption actuelle « could lift » la croissance annuelle de la productivité de 0,2 à 0,6 point dans les pays de l'OCDE. C'est une projection conditionnelle, pas un effet mesuré, et le rapport complet n'a pas pu être consulté pour cet article.

Moralité : sur l'adoption comme sur la productivité, l'écart entre deux chiffres tient souvent davantage à la question posée qu'à la réalité observée.

## Dans un NOC, l'autonomie se lit dans les journaux

Revenons à la salle de supervision. Un NOC (Network Operations Center, le centre qui surveille les réseaux en continu) qui gère des milliers de points d'accès dans des hôtels, des magasins et des résidences étudiantes voit arriver des agents IA. Ils savent diagnostiquer une panne, proposer un changement de canal radio, redémarrer un équipement ou rédiger la réponse au client. La question n'est pas de savoir si l'IA « pourrait » faire 44 % de ces tâches. C'est de savoir combien elle en fait correctement, ici, cette semaine, sur ce parc.

Cinq métriques suffisent pour commencer, toutes calculables à partir des journaux de la passerelle LLM et de l'outil de ticketing :

- **Taux de validation sans modification** : la part des actions proposées par l'agent et appliquées telles quelles par un technicien. C'est la vraie mesure d'autonomie.
- **Taux de reprise ou de rollback** : la part des actions appliquées puis annulées. Un agent qui oblige à défaire son travail coûte plus qu'il ne rapporte.
- **Taux d'escalade** : la part des incidents que l'agent rend à un humain, et à quel stade.
- **Coût par tâche acceptée** : consommation de modèle et temps humain de relecture, divisés par les tâches effectivement acceptées, pas par les tâches tentées.
- **Temps moyen de résolution (MTTR)** avec et sans agent, sur des familles d'incidents comparables.

Aucune de ces métriques n'exige de croire le fournisseur sur parole. Toutes exigent en revanche qu'il vous laisse accéder aux données. D'où trois exigences contractuelles que je tiens pour non négociables : des journaux exportables dans un format exploitable, une définition écrite de chaque mesure, et un droit d'audit.

```mermaid
flowchart TD
  S["Statistique fournisseur<br/>(autonomie, productivité)"] --> Q{"Mesurée dans vos logs ?"}
  Q -->|Non| W["Signal d'information<br/>pas de décision budgétaire"]
  Q -->|Oui| K["KPI opposable<br/>seuil, revue trimestrielle"]
  K --> M["Validation sans modification,<br/>rollback, escalade,<br/>coût par tâche acceptée, MTTR"]
  M --> C["Clause : export de logs,<br/>définition de la mesure, droit d'audit"]
```

Ajoutez une règle de gouvernance simple. N'indexez jamais un objectif d'autonomie, ni une ligne budgétaire, sur une statistique publiée par un fournisseur. Si un plan d'automatisation 2027 cite « 44 % » comme hypothèse de départ, renvoyez-le à son auteur avec trois questions : mesuré où, sur qui, par qui ?

Le rapport « Learning curves » d'Anthropic donne d'ailleurs un argument de plus pour mesurer chez soi : l'ancienneté d'usage améliore le taux de succès. Vos équipes progresseront avec l'outil, à leur rythme et sur vos cas d'usage. Aucune moyenne mondiale ne capturera cette courbe à votre place.

![Technicien NOC validant des actions d'agent IA avec retour arrière](https://storage.googleapis.com/wifirst-tech-blog.firebasestorage.app/images/anthropic-economic-index-44-barometre-pas-kpi-inline-3.png)
*Dans le back-office d'un hôtel, l'autonomie d'un agent se juge à ce que le technicien valide, corrige ou annule, pas à une moyenne publiée par le fournisseur.*

## Lire le baromètre sans s'y indexer

Rien de tout cela ne disqualifie l'Economic Index. Il devient même plus utile. À partir de cette livraison, Anthropic publie ses données chaque mois, environ 45 jours après la fin du mois concerné ; la livraison de décembre couvre jusqu'à octobre 2026 [3]. Les rapports complets, eux, continuent de paraître périodiquement. C'est la donnée qui devient mensuelle, pas l'analyse.

Deux précautions s'imposent. D'abord, cette livraison constitue une « fresh baseline » : tout l'historique a été reclassé avec Sonnet 4.6, et Anthropic demande explicitement de ne pas comparer ces chiffres à ceux des rapports précédents. Des révisions restent possibles, documentées dans un journal des modifications. Quiconque recolle janvier, mars, juin et décembre sur une même courbe compare des choses incomparables. Ensuite, le périmètre n'est pas homogène dans le temps : le chat et Cowork sont suivis mensuellement depuis avril 2024, l'API directe et Claude Code seulement depuis avril 2026.

Ceux qui chercheraient dans ce rapport un signal de réduction d'effectifs seront déçus. Il relève un chômage américain à 4,0 %, selon la publication « Employment Situation » du BLS pour novembre 2026 (parue le 4 décembre). L'écart de chômage entre métiers exposés et moins exposés, d'environ un point en faveur des exposés, est stable depuis la pandémie. Les salaires horaires réels ne divergent pas sous l'effet de l'IA. Les auteurs reconnaissent toutefois une limite : ils ne mesurent pas le chômage des primo-entrants, et les 22-24 ans ne pèsent qu'environ 2 % de la population active.

Bien utilisé, ce baromètre sert à trois choses : repérer les métiers et les industries où l'exposition progresse, nourrir une discussion sur les compétences, et confronter vos propres courbes à une tendance de marché. Il ne sert ni à fixer un objectif, ni à négocier un contrat, ni à justifier un plan social.

## Des logs, pas des sondages

Undercurrents est un bon rapport. Il est transparent sur ses limites, et ses auteurs écrivent eux-mêmes qu'ils surestiment probablement l'apport de l'IA. Le risque ne vient pas d'Anthropic. Il vient de la slide du mardi matin, qui retiendra « 44 % » et oubliera « environ 650 personnes, comptes personnels, non pondéré ».

Un CTO n'a pas à choisir entre l'enthousiasme et le scepticisme. Il doit choisir son instrument de mesure. Pour la tendance de fond, l'Economic Index, le BLS et le Census sont de bons thermomètres, à condition de lire leurs notes de bas de page. Pour décider combien d'actions un agent peut exécuter seul sur un réseau qui sert des clients en production, il n'existe qu'un instrument légitime : vos journaux, définis par vous, exportables et auditables.

Lisez Anthropic comme un baromètre. Pilotez avec vos logs.

---

_Vues personnelles, pas position Wifirst._

## Sources

1. Anthropic, « Undercurrents » (Economic Index, rapport de décembre 2026), 15 décembre 2026 : https://www.anthropic.com/research/economic-index-december-2026-report
2. Anthropic, appendice méthodologique du rapport Undercurrents (PDF), décembre 2026 : https://www.anthropic.com/document/economic-index-december-2026-appendix
3. Anthropic, Economic Index data release de décembre 2026, 15 décembre 2026 : https://www.anthropic.com/research/economic-index-data-release-december-2026
4. Anthropic, annonce de l'Economic Index Survey, 22 avril 2026 : https://www.anthropic.com/research/economic-index-survey-announcement
5. Anthropic, « Cadences » (Economic Index, juin 2026), 26 juin 2026 : https://www.anthropic.com/research/economic-index-june-2026-report
6. Anthropic, « Learning curves » (Economic Index, mars 2026), 24 mars 2026 : https://www.anthropic.com/research/economic-index-march-2026-report
7. Anthropic, « Economic primitives » (Economic Index, janvier 2026), 15 janvier 2026 : https://www.anthropic.com/research/anthropic-economic-index-january-2026-report
8. Anthropic, « Labor market impacts of AI », 5 mars 2026 : https://www.anthropic.com/research/labor-market-impacts
9. U.S. Bureau of Labor Statistics, Productivity and Costs, T3 2026 révisé, 8 décembre 2026 : https://www.bls.gov/news.release/archives/prod2_12082026.htm
10. U.S. Census Bureau, AI use in businesses (BTOS), 26 mai 2026 : https://www.census.gov/library/stories/2026/05/ai-use-businesses.html
11. Federal Reserve Board, FEDS Note (Allen), « Monitoring AI adoption in the U.S. economy », 3 avril 2026 : https://www.federalreserve.gov/econres/notes/feds-notes/monitoring-ai-adoption-in-the-u-s-economy-20260403.html
12. Federal Reserve Bank of St. Louis, « Measuring AI adoption by firms: how you ask matters », 1er juin 2026 : https://www.stlouisfed.org/on-the-economy/2026/jun/measuring-ai-adoption-firms-how-you-ask-matters
13. U.S. Census Bureau, CES-WP-26-25 (Bonney et al.), « The Microstructure of AI Diffusion », avril 2026, révisé le 14 octobre 2026 : https://www.census.gov/library/working-papers/2026/adrm/CES-WP-26-25.html
14. OCDE, via Reuters / The Star, 11 décembre 2026 : https://www.thestar.com.my/tech/tech-news/2026/12/11/early-ai-usage-lifts-productivity-poorer-nations-lagging-oecd-says
