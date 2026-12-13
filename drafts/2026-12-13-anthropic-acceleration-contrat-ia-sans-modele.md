## Trois ans de contrat, six mois de modèle

Dans le Wi-Fi managé, on signe pour durer. Entre l'appel d'offres, le déploiement et l'exploitation, un contrat engage typiquement client et opérateur sur plusieurs années ; je retiens ici 24 à 36 mois comme ordre de grandeur, une estimation de ma part et non une statistique de marché. Le modèle d'IA qu'on branche sur un outil de support ou de supervision n'offre pas ce confort : quand OpenAI a programmé l'extinction de plusieurs modèles GPT-5 et o3 (annoncée le 11 juin pour le 11 décembre 2026, comme nous le racontions le 7 décembre), le préavis tenait en six mois.

Le 10 décembre, un working paper publié sous la bannière de The Anthropic Institute a creusé ce décalage [1]. Ses six auteurs y modélisent ce qui se passe quand l'IA aide à fabriquer l'IA suivante. Leur chiffre phare : l'indice de capacités qu'Anthropic applique à ses propres modèles, autour de 186 aujourd'hui, dépasse 300 fin 2028 dans 69 % des scénarios examinés, en l'absence d'efforts pour ralentir. Ce n'est pas une probabilité, les auteurs l'écrivent noir sur blanc. Et c'est Anthropic qui mesure la trajectoire d'Anthropic, en pleine procédure d'introduction en bourse.

Pour un DSI de groupe hôtelier, un directeur des opérations retail ou une direction achats qui boucle ses budgets 2027, la bonne question n'est donc pas « Anthropic a-t-elle raison ? ». C'est « mes contrats IA tiennent-ils si elle a raison, ou si elle se trompe dans l'autre sens ? ». Ma réponse tient en une règle, et elle n'engage que moi : aucun contrat IA ne nomme un modèle, aucune application n'appelle un modèle en direct, aucune dépendance ne dure plus longtemps que le préavis de retrait du modèle.

## Une machine-outil qui fabrique la suivante

Les ingénieurs de production connaissent ce vertige. Une fraiseuse plus précise permet d'usiner les pièces d'une fraiseuse encore plus précise, qui usinera à son tour celles de la suivante. Transposez à l'IA et vous obtenez l'auto-amélioration récursive : des modèles qui écrivent une part croissante du code et des expériences servant à entraîner leurs successeurs. Le papier cite d'ailleurs le dossier d'introduction en bourse d'Anthropic (Form S-1, amendement n° 3, novembre 2026), selon lequel Claude écrit plus de 90 % du code ajouté.

Toute la question est de savoir si chaque nouvelle machine sort plus vite que la précédente, ou si l'atelier finit par buter sur autre chose. Les auteurs découpent le problème en quatre forces :

- **les intrants de recherche** : ce que rapportent des chercheurs et du calcul supplémentaires ;
- **la rareté des idées** : chaque progrès est plus dur à trouver que le précédent ;
- **l'automatisation** : la part du travail de recherche prise en charge par l'IA ;
- **les maillons faibles** : les tâches restées humaines, qui bornent la vitesse de l'ensemble.

Ils condensent ces forces dans un ratio de rétroaction nette, `λ·sK·θ / β`, où β représente la rareté des idées. Au-dessus de 1, la boucle s'emballe : c'est la fameuse « explosion d'intelligence ». En dessous, elle s'essouffle, ce qui n'interdit pas un progrès rapide.

```mermaid
flowchart LR
    R["Intrants de recherche<br/>chercheurs et calcul"] --> I["Nouvelles idées"]
    I --> C["Capacités des modèles"]
    C --> A["Automatisation de la recherche<br/>code, expériences"]
    A -->|"la boucle se referme"| R
    F1["Frein : idées de plus en plus dures à trouver"] -.-> I
    F2["Frein : maillons faibles<br/>tâches restées humaines"] -.-> A
    style A fill:#2b3a42,stroke:#00a8cc,stroke-width:2px,color:#fff
    style F1 fill:#4a2b2b,stroke:#cc0000,stroke-width:2px,color:#fff
    style F2 fill:#4a2b2b,stroke:#cc0000,stroke-width:2px,color:#fff
```
*La boucle décrite par le papier : deux forces qui accélèrent, deux qui freinent. Leur rapport décide si l'atelier s'emballe ou s'essouffle.*

Reste à mesurer la vitesse réelle. Les auteurs utilisent l'AECI, déclinaison maison de l'Epoch Capabilities Index (ECI) de l'organisme de recherche Epoch AI. La version publique de cet indice agrège plus de 50 benchmarks en une note unique par modèle [4]. Sur l'échelle d'Anthropic, la frontière est passée de 133 à 186 en deux ans. Surtout, la pente a doublé : environ 15,3 points par an avant octobre 2025, environ 32,3 depuis.

Que vaut un point ? Environ 5 points correspondent à un doublement de l'horizon de tâche en logiciel, c'est-à-dire la durée, en temps de travail humain, d'une tâche qu'un modèle réussit une fois sur deux. Aujourd'hui, cet horizon tourne autour d'une semaine. À 300, l'extrapolation donne plus de 100 000 ans, un résultat que les auteurs jugent eux-mêmes « presque dénué de sens ».

## 69 %, ni une probabilité ni une prévision

Le chiffre qui circule depuis trois jours mérite qu'on le démonte. Les 69 % portent sur 216 cas, une grille de paramètres choisie par les auteurs. Dans la première moitié, la sensibilité de la recherche au calcul disponible reste constante : 44 % des 108 cas atteignent 300 fin 2028, médiane en février 2029. Dans la seconde, cette sensibilité augmente : 94 % atteignent le seuil, médiane en janvier 2028. Les auteurs jugent la seconde hypothèse « plausible », mais précisent que ces pourcentages « reflètent [leur] grille de valeurs et ne sont pas des probabilités ».

L'incertitude de mesure pèse encore plus lourd. Le facteur d'accélération de la pente a un intervalle de confiance qui va de 1,7 à 2,6. À la borne basse, les 69 % tombent à 39 %. À la borne haute, ils montent à 96 %. Et les auteurs reconnaissent que ces intervalles « pourraient sous-estimer » l'étendue réelle.

Le scénario le plus sobre est peut-être le plus utile. Au rythme de 2026, sans le moindre emballement, l'indice atteint 254 fin 2028 et 300 en juin 2030. Pour situer 300 : c'est 114 points au-dessus de la frontière actuelle, le double des 53 points gagnés en deux ans.

Le papier teste aussi le freinage, ce qu'Anthropic appelle « pacer » la frontière. Geler calcul et effectifs retarde le seuil d'environ un an en médiane, mais de trois mois seulement dans les cas explosifs : « un gel peut reporter une explosion, pas l'empêcher ». Attendre trois mois avant d'utiliser un nouveau modèle pour la R&D fait tomber la part de cas à 300 fin 2028 de 69 % à 39 %.

Deux phrases ont fait les titres et méritent d'être remises à leur place. Dans leur conclusion, les auteurs estiment qu'il y a « plus d'une chance sur deux » que, faute d'efforts pour ralentir, l'IA soit fin 2028 « bien plus capable que les meilleurs humains dans la plupart des tâches cognitives ». C'est une estimation subjective, assumée comme telle, pas un résultat du modèle.

L'autre phrase dit que l'IA « pourrait désormais doubler le rythme global de progrès » d'Anthropic. Le papier ne l'estime pas lui-même : il cite l'AI R&D Risk Update publié par Anthropic en décembre [3]. Dans ce document, « doubler le rythme » est la définition d'un seuil de la politique de sécurité de l'entreprise (RSP, Responsible Scaling Policy). Anthropic déclare l'avoir franchi avec un modèle interne baptisé « Model 7 », tout en précisant ne pas croire que ses modèles automatisent entièrement la R&D en IA. Rien de tout cela ne veut dire que la R&D a doublé.

Pour s'y retrouver, voici le statut de chaque affirmation :

| Affirmation | Statut | Source |
|---|---|---|
| Indice AECI autour de 186 (données de début décembre 2026) | Mesure, instrument maison en partie calculé sur des modèles non publiés | Papier |
| Plus de 300 fin 2028 dans 69 % des 216 cas | Part d'une grille de paramètres, explicitement pas une probabilité | Papier |
| « Plus d'une chance sur deux » d'une IA bien plus capable que les meilleurs humains fin 2028 | Estimation subjective des auteurs, conditionnée à l'absence de freinage | Papier, conclusion |
| L'IA « pourrait doubler » le rythme de progrès d'Anthropic | Citation d'un autre document ; seuil interne auto-déclaré | Risk Update d'Anthropic, décembre 2026 |
| Aucun contrat IA ne doit nommer un modèle | Analyse de l'auteur de ce billet | Ce blog |

Reste l'éditeur, à nommer une fois, sans procès d'intention. Cinq des six auteurs sont affiliés à Anthropic, le sixième à la Stanford Graduate School of Business. Ils déclarent avoir utilisé Claude « de manière extensive » comme assistant de recherche et de rédaction, et préviennent que leurs vues ne sont pas nécessairement celles de l'entreprise. Le texte paraît en pleine introduction en bourse, dans la foulée du plaidoyer de Dario Amodei pour « pacer la frontière » [9]. En juin déjà, à propos d'un texte antérieur d'Anthropic sur le même thème, certains sceptiques cités par Scientific American y voyaient une stratégie commerciale [7]. Les auteurs, eux, invitent leurs pairs à « contester [leurs] conclusions ». Prenons-les au mot.

## Ce qui tient, ce qui flotte

Les mesures indépendantes ne referment pas le débat. Elles le cadrent.

METR, organisme indépendant d'évaluation des modèles, publiait le 20 novembre son point trimestriel [5]. L'horizon de tâche y double environ tous les 3,6 mois (intervalle à 95 % : 2,08 à 4,94), et tous les 1,65 mois sur les seules tâches vérifiables. Sa conclusion n'a rien de rassurant : les preuves publiques sont « insuffisantes pour exclure une accélération drastique de la R&D en IA ». Mais METR se dit aussi « incertain de la validité » des ruptures de pente propres à chaque développeur, trop sensibles aux choix de méthode.

Epoch AI, qui maintient l'indice public, rappelle que « l'échelle est arbitraire » [4]. Son ECI est ancré à 130 pour Claude 3.5 Sonnet et à 150 pour GPT-5, et seules les comparaisons entre modèles ont un sens. Comparer le 186 d'Anthropic, calculé en partie sur des modèles internes non publiés, à un score public serait une erreur.

Les économistes Garicano et Imas, relayés par Tyler Cowen le 13 novembre, proposent une lecture plus froide [6]. Oui, les capacités progressent 1,91 fois plus vite depuis octobre 2025. Mais dans leurs calculs, les dépenses de R&D sont multipliées par 6,19 et l'effectif technique par 3,10. Leur exercice est, disent-ils, « comptable » et « rien de causal ne peut en être déduit » : une recherche congestionnée ou des idées plus dures à trouver expliqueraient aussi bien la courbe. Le papier d'Anthropic les cite et conclut autrement, tout en concédant que le progrès peut être rapide « que la dynamique soit explosive ou non ».

Enfin, le papier liste lui-même ses angles morts. Son indice favorise les domaines vérifiables comme le code et les maths. Et « l'intelligence n'est pas le PIB » : expériences réelles, preuves et autorisations réglementaires restent des goulets. Traduction : ce texte ne dit rien de la productivité d'un centre d'exploitation réseau ou d'un support client.

Mon verdict : une trajectoire plausible, très incertaine, mesurée par une partie prenante. Assez pour en tenir compte. Pas assez pour planifier dessus.

## Pourquoi la règle tient même si Anthropic se trompe

*À partir d'ici, c'est mon analyse, pas celle du papier.*

Prenons l'hypothèse la plus sage du document, la tendance simple. Elle ajoute 68 points d'ici fin 2028, soit plus que les 53 points gagnés ces deux dernières années. Un contrat de cette durée (24 à 36 mois, mon ordre de grandeur) signé aujourd'hui couvrira donc plus de progrès que toute la période que nous venons de traverser. Même si les 69 % sont surestimés. Même si la boucle n'explose jamais.

Le risque n'est pas seulement celui d'un modèle qui arrive trop vite. Le papier conditionne tout à l'absence de freinage, et Anthropic freine déjà. Son Risk Update annonce un pré-entraînement du prochain modèle retardé d'au moins six semaines, et une attente de 14 jours avant d'utiliser un nouveau modèle de frontière pour sa propre R&D [3]. Selon le billet de Dario Amodei, l'entreprise a suspendu la mise à disposition générale de nouveaux modèles de frontière tant que ses classifieurs anti-abus n'atteignent pas le niveau qu'elle juge nécessaire [9]. Source unique, auto-déclarative.

Un modèle peut donc arriver plus tôt, plus tard, ou sous conditions. Et il peut partir : le cas GPT-5 et o3 a montré qu'un éditeur peut retirer un modèle avec six mois de préavis. Un découplage contractuel et technique couvre les quatre cas. C'est une assurance, et elle n'est bon marché que si on la prend avant d'en avoir besoin.

Le modèle se loue. Les évaluations, la mémoire, les intégrations, les garde-fous et les données restent à nous.

![Illustration 1](https://storage.googleapis.com/wifirst-tech-blog.firebasestorage.app/images/anthropic-acceleration-contrat-ia-sans-modele-inline-1.png)
*Le modèle n'est que le bloc amovible du dessus : mémoire, intégrations et garde-fous forment le socle qui reste en place quand on le remplace.*

## Six clauses pour un contrat qui survit à son modèle

Personne n'écrit dans un contrat de Wi-Fi managé la version de firmware des points d'accès. On contractualise une disponibilité, une couverture, un délai de rétablissement. Le firmware, lui, change plusieurs fois pendant le contrat, et c'est tant mieux. Un modèle d'IA est un firmware de plus, à ceci près qu'il évolue plus vite, qu'on ne le compile pas soi-même et que son éditeur peut le retirer du catalogue. Nommer un modèle dans un contrat de trois ans, c'est graver un numéro de firmware dans un bail.

Gartner ne dit pas autre chose dans le résumé public d'une note du 28 octobre consacrée au verrouillage fournisseur des agents IA [8] : le modèle se loue, la mémoire, les intégrations et les compétences restent à l'entreprise. Séparer ces couches coûte peu au départ, et cher une fois que le fournisseur les a captées.

Voici les six clauses que je mettrais sur la table :

1. **Contractualiser des résultats, pas un modèle.** Le SOW (Statement of Work, le document qui décrit la prestation) fixe des objectifs mesurés sur nos propres jeux d'évaluation : taux de résolution au premier niveau, exactitude des diagnostics, coût par ticket. Le fournisseur choisit le moteur. Nous jugeons le résultat.
2. **Un préavis de retrait d'au moins six mois, et des versions épinglées.** Une version figée reste disponible jusqu'au terme du préavis. Aucun reroutage silencieux vers un autre modèle sans notification préalable.
3. **Douze mois maximum, ou une sortie à douze mois.** Pas d'engagement de volume adossé à un modèle précis. Et un droit de renégocier le prix quand un modèle plus capable sort moins cher.
4. **Une réversibilité complète.** Export des prompts, des traces, des jeux d'évaluation, des embeddings (les représentations vectorielles de nos documents) et de la mémoire, dans un format ouvert.
5. **Une clause de régression.** Si le modèle de remplacement dégrade nos métriques, nous restons sur l'ancienne version pendant le préavis, ou nous résilions sans pénalité.
6. **De la transparence sur le freinage.** Notification de tout retard, de toute mise sous condition et de toute restriction régionale ou par client touchant un modèle que nous utilisons.

![Illustration 2](https://storage.googleapis.com/wifirst-tech-blog.firebasestorage.app/images/anthropic-acceleration-contrat-ia-sans-modele-inline-2.png)
*Deux escaliers, deux rythmes : l'achat avance par longues marches régulières, les modèles par marches de plus en plus raides.*

## L'architecture : une passerelle, des évaluations, le reste chez soi

Une clause de sortie ne vaut rien si sortir impose de réécrire la moitié des applications. Le contrat a besoin d'une architecture qui le rende exécutable. Le principe tient en un schéma.

```mermaid
flowchart LR
    subgraph OWN["Actifs possédés par l'opérateur"]
        EV["Suite d'évaluation interne<br/>tickets anonymisés"]
        MEM["Mémoire et données"]
        INT["Intégrations et outils"]
        POL["Politiques et garde-fous"]
    end
    APP["Applications métier<br/>NOC, support, avant-vente"] --> GW["Passerelle LLM<br/>routage, quotas, journaux"]
    MEM --- APP
    INT --- APP
    EV --> GW
    POL --> GW
    GW --> M1["Modèle fournisseur A"]
    GW --> M2["Modèle fournisseur B"]
    GW --> M3["Modèle ouvert hébergé"]
    style GW fill:#2b3a42,stroke:#00a8cc,stroke-width:2px,color:#fff
    style OWN fill:#3a4b5c,stroke:#00a8cc,stroke-width:2px,color:#fff
```
*Tout ce qui se trouve dans le cadre des actifs possédés survit à un changement de modèle. Les modèles, à droite, sont interchangeables.*

- **Une passerelle LLM unique.** Toutes les requêtes vers un grand modèle de langage (LLM) y transitent : routage, quotas, journalisation. Aucune application n'appelle un fournisseur en direct. Changer de modèle devient un changement de configuration, pas un projet.
- **Une suite d'évaluation interne.** Des jeux de référence tirés de tickets d'incident et de conversations de support anonymisés, rejoués à chaque nouveau modèle. Un changement de modèle se traite comme un changement réseau : déploiement canari sur un périmètre restreint, métriques, retour arrière prêt.
- **Des actifs possédés.** Mémoire, intégrations, outils, politiques et évaluations appartiennent à l'opérateur. Le modèle devient un fournisseur interchangeable, propriétaire ou ouvert et hébergé, une option dont nous discutions les conditions le 8 décembre à propos de DeepSeek.
- **Des garde-fous indépendants du modèle.** Permissions, validation humaine de tout changement de configuration, journaux d'audit. Plus les modèles gagnent en capacité, plus leur autonomie doit relever d'une politique écrite, pas d'un réglage par défaut.
- **Un plan pour la bonne surprise.** Une revue prête à l'emploi : que fait-on si l'horizon de tâche double ? Automatiser davantage, alléger la supervision, ou au contraire resserrer le contrôle ? Mieux vaut trancher à froid.

Dernier point, plus spéculatif : le papier note que des capacités accrues peuvent aussi servir des cyberattaques. J'en déduis, et c'est mon inférence, qu'un opérateur doit accélérer ses correctifs et son agilité cryptographique, sujet de nos articles des 4 et 9 décembre.

## Lundi matin : trois chantiers, pas un de plus

Prenons un cas d'école : un opérateur multi-sites dont le centre d'exploitation et le support utilisent, ou envisagent d'utiliser, l'IA pour trier les incidents, analyser des journaux RADIUS et DHCP ou répondre aux clients en plusieurs langues. Pour appliquer la règle sans lancer un programme de transformation, trois chantiers suffisent.

1. **Cartographier les dépendances.** Quelle application appelle quel modèle, via quel contrat, avec quel préavis ? Un tableur suffit pour commencer. Le jour où un éditeur annonce un retrait, la réponse doit prendre dix minutes, pas trois semaines.
2. **Constituer un premier jeu d'évaluation.** Quelques centaines de tickets anonymisés dont on connaît la bonne réponse. C'est le seul instrument qui dise objectivement si le modèle suivant fait mieux, pour nous.
3. **Poser une date de revue.** Chaque contrat IA reçoit une échéance de revue à douze mois au plus, inscrite au calendrier des achats.

Chaque verticale ajoute sa contrainte. En hôtellerie et en résidences étudiantes, le support vit au rythme des saisons : un changement de modèle en haute saison doit tomber sous le même gel que les changements réseau. Dans le retail, l'enjeu est un comportement identique sur des centaines de sites, d'où les versions épinglées. En entreprise, NIS2 (sécurité de la chaîne d'approvisionnement) et, selon les cas d'usage, l'AI Act (traçabilité des systèmes à haut risque, dont l'application a été repoussée à fin 2027) vont dans le sens de la même précaution : savoir documenter quel modèle a contribué à quelle décision. C'est mon analyse, pas une obligation uniforme.

![Illustration 3](https://storage.googleapis.com/wifirst-tech-blog.firebasestorage.app/images/anthropic-acceleration-contrat-ia-sans-modele-inline-3.png)
*Sur le terrain, la question n'est pas de savoir quel modèle tourne, mais si le service rendu reste mesurable d'une version à l'autre.*

## Ma position, et ce qui la ferait bouger

Je ne parierais pas un euro sur la date de 2028. Le papier est sérieux et honnête sur ses limites, mais il vient d'un acteur qui mesure sa propre trajectoire, avec son propre instrument, en pleine introduction en bourse. Ses chiffres vont de 39 % à 96 % selon une seule hypothèse de mesure. Ce n'est pas une base de planification.

Je parierais en revanche volontiers sur la clause de sortie. Elle coûte peu, elle protège dans les deux sens, et elle reste valable si Anthropic se trompe. Un modèle qui arrive plus vite, un modèle retiré plus tôt, un modèle mis sous condition : dans les trois cas, l'opérateur qui possède ses évaluations, sa mémoire et ses intégrations met à jour son firmware sans reconstruire son réseau.

Ce qui me ferait durcir la règle ? Que METR ou Epoch confirment l'accélération sur des mesures publiques, hors modèles internes. Je raccourcirais alors les engagements à six mois et j'accélérerais les cycles d'évaluation. Ce qui me la ferait assouplir ? Rien, en réalité. Si la pente retombe, la règle reste une assurance bon marché contre des retraits de modèles qui, eux, font déjà partie du quotidien de quiconque achète de l'IA.

Le modèle se loue. Le reste nous appartient. Écrivons les contrats en conséquence.

_Vues personnelles, pas position Wifirst._

## Sources

1. Jones, Hermle, Jones, Korinek, Tonetti, McCrory, « Recursive Self-Improvement and the Pace of AI Progress », The Anthropic Institute, Working Paper 2026-04, 10 décembre 2026 — https://www.anthropic.com/research/working-papers/2026-04 (PDF : https://www.anthropic.com/research/working-papers/2026-04/recursive-self-improvement-and-the-pace-of-ai-progress.pdf)
2. Anthropic, « Understanding the acceleration in AI capabilities », page de présentation, 10 décembre 2026 — https://www.anthropic.com/research/acceleration-in-ai-capabilities
3. Anthropic, « AI R&D Risk Update: December 2026 » — https://anthropic.com/dec-2026-aird-risk-update
4. Epoch AI, méthodologie et données de l'Epoch Capabilities Index — https://epoch.ai/data/eci-documentation/methodology et https://epoch.ai/benchmarks/eci
5. METR, « AI R&D-relevant model capabilities are improving rapidly and are getting harder to measure », 20 novembre 2026 — https://metr.org/blog/2026-11-20-q4-2026-capability-update/
6. Tyler Cowen, Marginal Revolution, sur l'analyse de Garicano et Imas, 13 novembre 2026 — https://marginalrevolution.com/marginalrevolution/2026/11/are-we-witnessing-an-intelligence-explosion.html
7. Scientific American, article sur le texte d'Anthropic « When AI builds itself », 5 juin 2026 — https://www.scientificamerican.com/article/anthropic-warns-ai-may-soon-begin-recursive-self-improvement/
8. Gartner, « Prevent AI Vendor Lock-In: 3 Actions to Own Enterprise Agents », 28 octobre 2026 (résumé public) — https://www.gartner.com/en/documents/8563173
9. Dario Amodei, « We Must Pace the Frontier, Part 2 », novembre 2026 — https://darioamodei.com/post/we-must-pace-the-frontier-part-2
10. LetsDataScience, résumé du working paper, 11 décembre 2026 — https://letsdatascience.com/news/anthropic-institute-paper-models-ai-self-improvement-reachin-04180ef9
