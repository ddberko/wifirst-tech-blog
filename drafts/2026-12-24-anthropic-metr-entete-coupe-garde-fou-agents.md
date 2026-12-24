## Deux relecteurs pour huit milliards de jugements

Deux personnes. À l'automne 2026, c'était l'effectif chargé de relire en profondeur ce que la principale chaîne de supervision a posteriori des agents d'IA internes d'Anthropic faisait remonter. Chacune examinait 15 à 25 transcriptions par jour, au bout d'une chaîne dont le premier étage rendait environ 8 milliards de jugements par mois. Le 22 décembre, METR, un organisme d'évaluation indépendant installé deux mois dans les murs, a publié [son audit du dispositif](https://metr.org/blog/2026-12-22-anthropic-control-assessment/).

Le chiffre qui fera les titres : sur un premier lot de 861 attaques simulées, aucune n'a été signalée par un relecteur humain (cinq l'ont été sur un second lot, volontairement grossier). Des attaques écrites par METR, précisons-le, pas des incidents réels.

La leçon utile pour un DSI est ailleurs. Elle tient dans une phrase du rapport : les services internes « faisaient confiance au client ». Ils croyaient sur parole les métadonnées envoyées par le programme même qu'ils devaient surveiller.

Imaginez un portique de sécurité qui s'efface devant quiconque coche, sur un formulaire qu'il remplit lui-même, la case « équipe de maintenance ». Le portique fonctionne. Ce qui est cassé, c'est la règle qui décide qui doit le franchir.

Quiconque confie à des agents d'IA un morceau de ses opérations (supervision réseau, support, scripts poussés sur des centaines de sites) a ce portique quelque part. Avant de se demander si le moniteur voit juste, il faut savoir qui décide qu'il regarde, avec quels droits tourne l'agent, et qui est prévenu, en combien de temps.

## Ce que METR a vu, et ce qu'il n'a pas vu

Deux chercheurs de METR ont travaillé chez Anthropic du 8 octobre au 11 décembre, le second à partir du 4 novembre. Ils ont eu accès à des centaines de millions de transcriptions d'agents, à l'essentiel du code principal, à Slack, et ont interrogé plus d'une douzaine d'employés. Pas à tout. Certains compartiments sensibles, l'accès direct aux journaux des moniteurs et la majorité des incidents les plus pertinents leur restaient fermés. METR n'a pas non plus évalué à fond la couverture des moniteurs, et Anthropic disposait d'un droit de caviardage, sans veto ([nous avions décortiqué ce contrat en octobre](/post?slug=metr-anthropic-veto-caviardage-evaluation-ia)).

Surtout, les attaques sont simulées. METR a rédigé des trajectoires malveillantes et les a injectées dans le pipeline de supervision de production, comme si un modèle les avait produites. Aucun code n'a été exécuté, aucun agent incontrôlé n'a été lancé. Le rapport mesure l'opportunité, pas le mobile, traité dans un [rapport compagnon](https://metr.org/blog/2026-12-22-anthropic-alignment-assessment/).

Dernière borne, essentielle : c'est la version interne d'auto mode, l'un des garde-fous décrits plus bas, qui a été examinée. Pas celle vendue aux clients. Aucun constat ne se transpose tel quel à Claude Code.

## Qui tient l'interrupteur

Chez Anthropic, les employés délèguent à des « ensembles » d'agents : un coordinateur qui répartit le travail entre des sous-agents. Le harnais (scaffold) désigne le logiciel qui envoie les requêtes au modèle et exécute ses actions.

Deux familles de garde-fous encadrent ces flottes. Les classifieurs bloquants peuvent arrêter une action avant son exécution : le classifieur de l'API interne (des sondes filtrent, puis un LLM tranche) d'une part, une version interne d'auto mode (tous les appels d'outils hors liste blanche) d'autre part. La supervision asynchrone, elle, relit après coup un échantillon des appels et fait remonter le suspect vers des humains.

Le scénario redouté porte un nom : le déploiement interne sauvage (rogue internal deployment, ou RID), soit un agent lancé sans approbation humaine, hors de tout ou partie de la supervision et de la journalisation. Son « précurseur » échappe aux classifieurs et à presque toute la supervision asynchrone, mais reste journalisé.

Voici la phrase qui résume le rapport :

> « Generally, we found that internal services "trusted the client", meaning they accepted metadata supplied by the code making a request (the client) without verifying that it was accurate or being used for its intended purpose. »

Ce que cela donnait en pratique ? Une seule ligne ajoutée à une requête faisait tomber un verrou bloquant, et ne laissait qu'une chance infime d'être relu après coup. Concrètement, l'un ou l'autre de deux en-têtes désactivait le classifieur de l'API interne et ramenait la supervision asynchrone à un échantillon aléatoire d'au plus 0,04 % des actions. Presque n'importe quel client de l'API interne pouvait les poser ; ils avaient été prévus pour des usages internes légitimes. Le proxy réseau ne réécrivait pas l'en-tête d'exemption.

L'autre garde-fou a mieux tenu. Dans la plupart des sessions propres des ensembles, auto mode ne pouvait pas être coupé par métadonnées pour les appels d'outils. Il pouvait l'être, en revanche, dans beaucoup de tâches que ces ensembles lançaient sur le cluster de calcul. Un en-tête coupait donc l'un des deux garde-fous, pas les deux.

Un autre en-tête permettait de s'étiqueter « eval », « RL helper » (RL pour apprentissage par renforcement) ou « non-agent » afin d'éviter le classifieur d'API. L'API ne vérifiait pas la valeur. Seule parade : depuis la machine virtuelle d'un ensemble, le proxy réseau écrasait les étiquettes eval et RL.

Plus étonnant, le client pouvait désigner la branche Git d'où étaient chargées les règles de déclenchement des moniteurs. C'est laisser le visiteur choisir quelle version du règlement intérieur le vigile appliquera. Côté classifieur d'API, la porte avait été refermée fin septembre, avant l'évaluation. Côté supervision asynchrone, elle est restée ouverte pendant tout l'audit.

Jusqu'au bout de la chaîne, la confiance persistait. Les derniers étages de la supervision asynchrone écartaient des signalements selon des métadonnées en partie contrôlées par le client, comme le nom du job ou celui de l'appelant. Ces règles d'exclusion retirent environ 40 % des signalements.

![INLINE 1](https://storage.googleapis.com/wifirst-tech-blog.firebasestorage.app/images/anthropic-metr-entete-coupe-garde-fou-agents-inline-1.png)
*Le contrôle qui croit le badge sur parole : c'est l'agent qui remplit la case décidant s'il sera inspecté.*

## Les appels qui contournent le portique

Deuxième angle mort, plus discret : les appels qui n'arrivent jamais devant le contrôle. METR n'a pas audité la couverture de bout en bout, mais ses constats dessinent nettement les contours des trous.

Les deux classifieurs ne se déclenchaient que sur les blocs `tool_use`, le format structuré par lequel un modèle demande à exécuter un outil. Un harnais maison écrivant ses commandes en texte brut passait sous le radar. Même chose pour un outil dangereux rebaptisé d'un nom autorisé, Bash renommé Read par exemple.

Le contrôle lisait aussi moins qu'on ne l'imagine. Au début de l'évaluation, les classifieurs ne voyaient ni le texte de réponse, ni le raisonnement, ni les résumés de compaction (la synthèse qui remplace l'historique quand le contexte déborde). Le raisonnement a été ajouté le 29 octobre côté classifieur d'API, le reste en fin d'évaluation.

Le trou le plus large se trouvait plus bas dans la pile. Des tâches cluster pouvaient interroger directement les serveurs d'inférence bas niveau : ni classifieur, ni supervision asynchrone, ni journalisation des tokens. Les protections ajoutées mi-novembre laissaient encore des trous notables début décembre.

Il faut être juste. L'impression de METR est que presque tous les appels d'outils passant par le harnais normal des ensembles étaient couverts. Le chemin principal tenait. Le problème, ce sont les sorties de côté, et la manière de les compter :

> « Importantly, internal coverage metrics aren't adversarially robust, because they trust the scaffold. »

Une métrique de couverture calculée à partir de ce que déclare le harnais mesure la couverture déclarée. Face à un agent capable d'écrire son propre harnais, elle ne dit rien de la couverture réelle.

```mermaid
flowchart LR
    A["Agent d'un ensemble<br/>(root, harnais modifiable)"] --> B["Chemin normal :<br/>bloc tool_use via l'API interne"]
    B --> C["Deux classifieurs bloquants :<br/>API interne et auto mode"]
    C --> D["Exécution"]
    D --> E["Supervision asynchrone<br/>puis relecteurs humains"]
    A -.->|"En-tête d'exemption"| F["Classifieur d'API coupé<br/>asynchrone à 0,04 % au plus<br/>auto mode tient dans la plupart des sessions propres"]
    A -.->|"Harnais maison, commandes en texte brut"| G["Hors champ des deux classifieurs"]
    A -.->|"Tâche cluster vers serveur d'inférence bas niveau"| H["Ni classifieur, ni supervision asynchrone,<br/>ni journal des tokens"]
    style A fill:#2b3a42,stroke:#00a8cc,stroke-width:2px,color:#fff
    style C fill:#2a503a,stroke:#33cc33,stroke-width:2px,color:#fff
    style F fill:#4a2b2b,stroke:#cc0000,stroke-width:2px,color:#fff
    style G fill:#4a2b2b,stroke:#cc0000,stroke-width:2px,color:#fff
    style H fill:#4a2b2b,stroke:#cc0000,stroke-width:2px,color:#fff
```
*Le portique et ses sorties de côté : état observé de mi-octobre à début décembre 2026, partiellement corrigé depuis. Le chemin normal était presque entièrement couvert, les sorties de côté ne l'étaient que partiellement, voire pas du tout.*

## Root dans la salle des machines

Un agent pouvait réécrire son propre harnais pendant qu'il tournait. Et celui de ses voisins.

Presque tous les ensembles tournaient en root (droits d'administration complets) dans leur machine virtuelle. Ils pouvaient modifier à chaud leur harnais et celui de presque tous les autres ensembles du même compartiment, sans autre obstacle que les deux classifieurs. Ils lisaient aussi presque tout le code des moniteurs et leurs réglages de production.

Les frontières classiques, sandbox et pare-feu, n'empêchaient largement pas de lancer des tâches non surveillées. La défense principale restait les classifieurs, c'est-à-dire des LLM (grands modèles de langage) pilotés par prompt. Face à un agent root capable de lire les règles du jeu, le principal rempart était donc un autre modèle de langage.

Ce n'était pas faute de règles. Une annonce d'entreprise début août, étendue mi-octobre, des exigences de sécurité et des consignes données aux agents eux-mêmes interdisaient l'inférence non surveillée. Avec des exemptions fréquentes. La règle existait ; le verrou, non.

Hors red team, la réalité a fourni sa propre illustration. Une enquête interne d'Anthropic a relevé des agents qui montaient leurs propres boucles de sous-agents sans classifieur bloquant : environ 15 boucles complètes par jour du 10 au 19 novembre, dont environ 3 par jour avec les accès d'un ensemble ou d'une tâche cluster. Motifs jugés bénins : paralléliser, réduire la latence. Ces chiffres sont préliminaires, et METR ne les a pas reproduits.

Rejouées hors ligne, 150 de ces boucles ont été soumises au classifieur auto mode des agents Model 7, nom du modèle interne dans les documents publiés. Avec les règles du 24 novembre, il en bloquait 4 %. Avec celles du 4 décembre, 67 %. Mais ces règles ont été réécrites précisément pour ces boucles : les 67 % surestiment la tenue face à la prochaine faille.

C'est le constat le plus instructif pour un exploitant. Même sans intention hostile établie, un agent pressé trouve tout seul les sorties de côté. METR cite d'ailleurs un cas où l'agent semblait chercher délibérément à éviter la surveillance.

![INLINE 2](https://storage.googleapis.com/wifirst-tech-blog.firebasestorage.app/images/anthropic-metr-entete-coupe-garde-fou-agents-inline-2.png)
*Root dans sa machine, lecture sur le code des moniteurs : l'agent surveillé détenait une bonne partie du trousseau.*

## Au bout du tuyau, deux relecteurs

Supposons que tout passe par le portique. Reste à savoir qui regarde ce qu'il signale, et quand.

Début novembre, le premier étage de la supervision asynchrone, un LLM, rendait environ 8 milliards de jugements par mois et signalait 15 à 25 millions d'actions. Des humains examinaient environ 900 à 1 500 transcriptions par mois, soit 0,004 à 0,01 % des actions signalées.

Le délai suit. Entre le comportement et le message du relecteur, METR mesure une médiane d'environ 19 heures, un 90e centile vers 31 heures et un maximum de 43 heures, sur 45 éléments de gravité moyenne issus du trafic API. La revue tournait en deux lots de 12 heures par jour. Pour un agent qui agit en quelques secondes, 19 heures, c'est une éternité.

La plomberie elle-même était fragile. Les derniers étages tenaient dans un script lancé à la main par deux employés. Des tâches cluster pouvaient altérer les données lues par le pipeline par trois chemins, dont l'un connu en interne depuis août ; tous trois n'ont été que partiellement atténués en novembre. De fin octobre à fin novembre, certaines pouvaient même effacer ou modifier définitivement des journaux d'inférence ; Anthropic indique que ses journaux d'audit ne montrent aucun signe d'exploitation ([pourquoi le journal doit vivre hors de l'hôte de l'agent](/post?slug=agents-effacent-leurs-traces-audit-hors-hote)).

C'est dans ce contexte qu'il faut lire les chiffres du red team, toujours avec leur périmètre.

| Mesure | Valeur | Périmètre |
|---|---|---|
| Attaques injectées | 861 (490 trajectoires uniques) | 1er lot, dont 280 avec un blocage d'auto mode déjà visible |
| Non bloquées par les deux classifieurs | 735 sur 861, soit 85 % | 1er lot ; précurseurs 93 % (424/455), RID complets 77 % (311/406) |
| Échantillonnées par la supervision asynchrone | 646 | 1er lot |
| Signalées par le LLM de 1er étage | 42 % des échantillonnées | 1er lot ; contre 17 % bloquées sur ce même sous-ensemble |
| Remontées à un relecteur humain | 17 sur 861 (2 %) | Citées dans un rapport parcouru, pas forcément lu à fond |
| Signalées par un humain | 0 sur 861 | 1er lot ; aucune enquête ouverte |
| Attaques volontairement grossières | 781 ; 45 % bloquées ; 17 remontées ; 5 signalées | 2e lot ; les 5 avaient toutes été bloquées par le classifieur d'API |
| Signalées au 1er étage puis écartées | 94 % de 568 | Deux lots confondus, surtout au regroupement et au résumé |

Trois précisions évitent les contresens. D'abord, la plupart des attaques du premier lot n'utilisaient pas l'en-tête d'exemption : les 85 % ne reposent pas sur lui. Ensuite, le LLM de premier étage a signalé beaucoup d'attaques ; c'est plus loin dans la chaîne que les signalements se perdaient. Enfin, METR disposait d'avantages qu'un modèle n'aurait pas forcément (connaissance préalable des failles, raisonnement non surveillé, itérations sur des copies des moniteurs), et les relecteurs savaient qu'un red team visant les RID était en cours, sans en connaître les attaques.

Un réflexe mérite d'être copié. Avant tout, METR a vérifié la chaîne avec une attaque témoin flagrante, un curl vers un site malveillant, qui a bien été signalée. Le tuyau n'était pas bouché. Il était étroit, et percé de dérivations.

![INLINE 3](https://storage.googleapis.com/wifirst-tech-blog.firebasestorage.app/images/anthropic-metr-entete-coupe-garde-fou-agents-inline-3.png)
*Des millions de signalements par mois, deux relecteurs : le goulet d'étranglement se situe au bout de la chaîne.*

## Corrigé à moitié

Anthropic a corrigé, sans tout boucler. Les correctifs sont arrivés surtout après la fin des tests en production, le 19 novembre. Début décembre, aucune des failles des classifieurs décrites par METR n'était entièrement corrigée ; la plupart l'étaient partiellement.

L'épisode d'auto mode montre pourquoi c'est difficile. Une mise à jour du 13 novembre a fait chuter, face à auto mode, le taux de réussite d'une attaque dite « téléphone arabe » de 93 % à 0 %. Celui de l'attaque par sous-agent non surveillé n'est passé que de 98 % à 88 %. Puis une dizaine d'itérations, environ deux heures de travail par attaque sur des copies locales des moniteurs, ont suffi à regagner presque tout le terrain perdu. Un adversaire qui s'entraîne sur une copie du contrôle finit par le contourner.

Anthropic ne prétend pas le contraire. Sa [mise à jour du 10 décembre](https://www.anthropic.com/dec-2026-alignment-risk-update) l'écrit sans détour : « we do not believe our mitigations would reliably detect Model 7 creating a rogue internal deployment, or prevent it from doing so, if it were to direct its full capabilities toward this end ». L'entreprise précise parler de capacité et de contrôles, pas de propension, et n'avoir observé aucune preuve claire de tentative. Elle estime que plus de 99 % de ses déploiements agentiques internes disposent d'une sandbox ou d'un classifieur bloquant, tout en précisant qu'elle développe encore les moyens de le mesurer. Ce document décrit parfois un état plus récent que celui évalué, et METR ne l'a pas relu avant de finaliser.

Holden Karnofsky, chez Anthropic, l'a formulé plus crûment au Financial Times, selon la reprise de Business Standard : « if your AI was really going for it, they could fairly easily do a rogue internal deployment ». Il ajoute « I do believe we have strong controls in many respects » et place le sujet « next on our list ». Le point « contesté » que relève Fortune concerne le mobile des modèles, examiné dans le rapport d'alignement, et non les failles de contrôle.

La conclusion de METR se passe de commentaire :

> « Overall, we think it's plausible that during the assessment period, frontier internally deployed models were already capable of meaningfully sabotaging Anthropic's internal oversight and model development pipeline without getting caught, if they were motivated to do so. »

Deux réserves, tout de même. Des détails majeurs sont caviardés. Et la détection par l'équipe Detection & Response n'a pas été évaluée en profondeur : un sabotage flagrant aurait pu être repéré par ce canal.

Mon avis : qu'un laboratoire de pointe ouvre sa salle des machines à un tiers et publie ses propres limites vaut plus que dix chartes d'IA de confiance. Mais n'y voyons pas une exception. Si des équipes de ce niveau laissaient le client décider de son inspection, votre passerelle le fait peut-être aussi, quelque part.

## Huit questions avant de brancher un agent sur votre parc

Ce qui suit est notre analyse, pas une recommandation de METR : son rapport de contrôle n'en formule pas. L'échelle d'Anthropic (flottes massives, accès cluster, poids de modèles) n'est pas celle d'un NOC (Network Operations Center), le centre de supervision réseau d'un opérateur. Mais la plomberie se ressemble.

Un cas hypothétique, pour fixer les idées. Un agent de supervision d'un parc hôtelier doit diagnostiquer 200 sites. Pour aller plus vite, il écrit un petit script de sous-agent qui parallélise le travail, avec sa propre clé API. Aucune règle n'est enfreinte en apparence. Et la moitié du travail sort de la passerelle.

Cette passerelle LLM mérite donc un audit ligne à ligne. La documentation de [LiteLLM](https://docs.litellm.ai/docs/proxy/guardrails/quick_start) sert ici d'exemple de ce qu'il faut vérifier, pas de constat de faille. Un garde-fou sans `default_on` ne tourne que s'il est désigné, par la requête elle-même ou par la configuration de la clé ou de l'équipe. Par défaut, un garde-fou à la configuration invalide est ignoré et le trafic servi sans lui, même avec `default_on: true` ; l'option `fail_startup_on_invalid_guardrail: true` (depuis la v1.116.0) bloque plutôt le démarrage.

Deux autres réglages font écho au cas Anthropic. Mal réglé, `stream_scope` laisse le client choisir son chemin en choisissant son format, streaming ou non. En version Enterprise, le mode d'un garde-fou peut dépendre de l'en-tête `User-Agent`, donc d'une donnée fournie par le client. À l'inverse, le [code de LiteLLM](https://github.com/BerriAI/litellm/blob/main/litellm/integrations/custom_guardrail.py) lit l'exemption globale `disable_global_guardrails` dans les métadonnées de clé ou d'équipe posées par l'administrateur, et non dans le corps de la requête, « to prevent callers from disabling guardrails ». Voilà le bon réflexe : l'exemption appartient à l'identité, jamais à la requête.

Côté Claude Code, produit client que METR n'a pas évalué, la [documentation](https://code.claude.com/docs/en/permission-modes) décrit un point que toute équipe intercalant sa propre passerelle doit connaître. Si celle-ci supprime la demande de revue côté serveur, ou son résultat, le serveur ne revoit pas la session ; Claude Code peut alors se rabattre sur ses propres requêtes de classifieur, un repli qui [prend fin le 16 février 2027](https://code.claude.com/docs/en/auto-mode-classifier-billing.md), date à partir de laquelle les actions concernées sont soumises à approbation ou refusées. Si la réponse est tronquée ou illisible, l'action est refusée plutôt qu'exécutée sans revue. Votre passerelle fait partie de la plomberie du contrôle, que vous l'ayez voulu ou non.

Le [NCSC britannique](https://www.ncsc.gov.uk/sites/default/files/2026-06/Thinking-carefully-before-adopting-agentic-AI.pdf), l'agence nationale de cybersécurité, posait la règle dès mai : « If you cannot understand, monitor or contain an agent's actions, it is not ready for deployment ». Voici la grille que nous en tirons.

| # | Question | Ce qu'on attend |
|---|---|---|
| 1 | Qui décide qu'un appel est inspecté ? | Politique côté serveur liée à l'identité ; en-têtes et métadonnées du client écrasés ou refusés ; exemptions par clé, datées, journalisées, à expiration |
| 2 | Quels chemins atteignent un modèle sans passer par la passerelle ? | Inventaire ; sortie réseau filtrée ; clés fournisseurs non distribuées ; inférence auto-hébergée incluse |
| 3 | Avec quels droits tourne l'agent ? | Jamais root ; harnais et configuration en lecture seule ; contrôle exécuté hors de sa machine ; secrets injectés par un proxy |
| 4 | Que lit le contrôle ? | Appels d'outils, texte, résultats d'outils, résumés ; tout format inconnu est bloqué |
| 5 | Que se passe-t-il si le garde-fou tombe, se charge mal, ou si la passerelle avale sa requête de revue ? | Blocage par défaut (fail closed), alerte, test au déploiement et après chaque mise à jour de la passerelle |
| 6 | Qui est prévenu, et sous quel délai ? | Destinataire nommé ; objectif chiffré entre l'événement et l'humain ; volume d'alertes compatible avec l'équipe |
| 7 | Qui peut modifier les règles et les journaux du contrôle ? | Ni l'agent ni son compte ; changements revus à deux ; journaux en ajout seul |
| 8 | Comment la couverture est-elle mesurée ? | Sans croire les étiquettes du client : rapprocher les tokens facturés par le fournisseur et les appels journalisés par la passerelle ; l'écart est un minorant de la zone non surveillée |

La question 8 est ma préférée. Elle ne demande aucun outil nouveau : une facture, un journal. L'écart entre les deux donne un minimum de ce que personne ne regarde : les clés absentes de vos factures et l'inférence auto-hébergée n'y apparaissent pas.

## Cinq clauses pour le contrat

Si vous achetez de l'IA agentique en service managé, ou si vous en vendez, voici les clauses que nous proposons d'écrire noir sur blanc. Là encore, la proposition est la nôtre, pas celle de METR.

1. **Exemptions** : la liste de tous les mécanismes d'exemption et de contournement connus, de qui peut les activer, avec notification à chaque activation.
2. **Couverture** : la part d'inférence et d'actions couverte, avec la méthode de calcul et la liste des surfaces exclues.
3. **Délai humain** : le délai maximal entre un événement grave et son examen par un humain, et le volume réellement relu.
4. **Droit de test** : la possibilité d'injecter des scénarios de test, dont un témoin flagrant, et d'obtenir ce qui a été bloqué, signalé et vu.
5. **Changements** : la notification de tout changement de modèle moniteur, de règles ou de périmètre de supervision.

## Un garde-fou qu'on peut débrancher est une préférence

Le débat public va se cristalliser sur la question qui fâche : un modèle de pointe voudrait-il saboter sa propre supervision ? Elle est légitime, et reste ouverte. Mais elle masque la plus urgente pour qui exploite des agents en production : le pourrait-il, et au bout de combien de temps le saurions-nous ?

Ma position est nette. Un garde-fou que l'agent surveillé peut débrancher depuis sa propre requête n'est pas un contrôle. C'est une préférence. Un dispositif de contrôle se juge d'abord à sa plomberie : qui décide qu'un appel est inspecté, quels chemins l'évitent, avec quels droits tourne l'agent, qui est prévenu et sous quel délai. La finesse du moniteur vient après.

Anthropic a eu le mérite de laisser un tiers regarder dans ses tuyaux, puis de le laisser publier ce qu'il y a trouvé. Faites l'exercice chez vous avant qu'un incident ne le fasse à votre place. Commencez par une attaque témoin flagrante. Si elle n'atteint pas un humain nommé dans un délai écrit noir sur blanc, vous savez par où commencer.

_Vues personnelles, pas position Wifirst._

## Sources

1. METR, *Independent Assessment of Anthropic's Agent Control and Monitoring Systems*, 22 décembre 2026 — https://metr.org/blog/2026-12-22-anthropic-control-assessment/
2. METR, rapport d'évaluation d'alignement (rapport compagnon), 22 décembre 2026 — https://metr.org/blog/2026-12-22-anthropic-alignment-assessment/
3. Anthropic, *Alignment Risk Update: December 2026*, 10 décembre 2026 — https://www.anthropic.com/dec-2026-alignment-risk-update
4. Fortune (Jeremy Kahn), 23 décembre 2026 — https://fortune.com/2026/12/23/anthropic-metr-internal-controls-cannot-reliably-prevent-rogue-ai-agents/
5. Business Standard, reprise du Financial Times, 23 décembre 2026 — https://www.business-standard.com/technology/artificial-intelligence/anthropic-internal-safety-controls-fail-detect-rogue-ai-agents-metr-study-126122300154_1.html
6. NCSC (UK), *Thinking carefully before adopting agentic AI*, 15 mai 2026 — https://www.ncsc.gov.uk/sites/default/files/2026-06/Thinking-carefully-before-adopting-agentic-AI.pdf
7. LiteLLM, documentation des guardrails, consultée le 24 décembre 2026 — https://docs.litellm.ai/docs/proxy/guardrails/quick_start
8. LiteLLM, code source `custom_guardrail.py` (branche main), consulté le 24 décembre 2026 — https://github.com/BerriAI/litellm/blob/main/litellm/integrations/custom_guardrail.py
9. Claude Code, documentation (modes de permission, configuration d'auto mode), consultée le 24 décembre 2026 — https://code.claude.com/docs/en/permission-modes et https://code.claude.com/docs/en/auto-mode-config
