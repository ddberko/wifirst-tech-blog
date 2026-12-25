## Vendredi, 18 h, le tableau de bord est vert

Imaginez la scène. Vendredi, 18 h : une mise à jour logicielle tourne depuis la veille sur trois sites pilotes, un hôtel, une résidence étudiante et un magasin. Tout est vert. L'agent IA branché sur la supervision rédige une synthèse impeccable et conclut : « Aucun signal de régression, je recommande de généraliser à l'ensemble du parc. » Il est poli, chiffré, convaincant. Personne n'a envie de retenir l'équipe jusqu'à lundi.

Le scénario est fictif, mais chaque DSI, chaque équipe produit et chaque opérateur qui déploie par vagues le reconnaîtra. Dans l'hôtellerie, le retail ou le logement étudiant, une généralisation ratée ne touche pas un site. Elle en touche des centaines d'un coup, et le retour arrière se paie en nuits blanches.

La vraie question n'est pas de savoir si l'agent a bien lu les chiffres. C'est de savoir s'il avait le droit de les lire à ce moment-là, et de conclure sur ceux-là. Une prépublication mise en ligne le 19 décembre, « Don't Let the Agent Peek », attaque ce point de front. Sa réponse, que je fais mienne avec quelques réserves : la règle de décision doit être verrouillée avant le premier coup d'œil, puis appliquée par du code. Le modèle de langage transcrit le plan et explique le verdict. Il ne tranche pas.

## Un vieux péché statistique, un pécheur infatigable

Commençons par ce qui n'a rien à voir avec l'IA.

Imaginez un match de football où vous avez le droit de siffler la fin dès que votre équipe mène. Face à un adversaire strictement de votre niveau, vous gagnerez bien plus d'une rencontre sur deux. Votre équipe n'est pas meilleure : vous choisissez seulement l'instant où l'on regarde le score.

C'est le « peeking » : consulter un test en cours et s'arrêter dès que le résultat paraît significatif. Ramesh Johari, Leonid Pekelis et David Walsh l'écrivent sans détour : quand la taille de l'échantillon dépend de ce qu'on observe, les p-values classiques (la probabilité d'observer un tel écart si rien n'a réellement changé) deviennent « totalement non fiables » [4]. Evan Miller a popularisé l'ordre de grandeur : tester après chaque observation et s'arrêter au premier résultat significatif donne 26,1 % de faux positifs au lieu des 5 % promis [12].

J'ai voulu chiffrer le cas le plus courant en pratique : un regard par jour. Le tableau ci-dessous est mon propre calcul, par simulation (200 000 tirages, aucune différence réelle entre les groupes, seuil classique de 5 %).

| Durée du test | Un seul regard, à la fin | Un regard par jour | Un regard par jour, frontière séquentielle du papier |
|---|---|---|---|
| 14 jours | 5,0 % | 22,0 % | 5,0 % |
| 21 jours | 5,1 % | 25,2 % | 4,9 % |
| 28 jours | 5,0 % | 27,4 % | 5,0 % |

Regarder chaque jour multiplie par quatre à cinq et demi le taux de fausses alertes. Même en ne s'arrêtant que sur les résultats favorables, on reste entre 11 et 14 %. Ce n'est pas le protocole d'Evan Miller, qui teste après chaque observation, mais c'est le même vice. Et la frontière séquentielle utilisée par le papier, on y reviendra, ramène bien l'erreur à 5 %.

Le remède est ancien. Le pré-enregistrement fixe la question et l'analyse avant de voir les résultats : il sépare la prédiction de la « postdiction » et préserve le sens des p-values [9]. Les tests séquentiels budgètent les regards à l'avance, et les méthodes dites « always-valid » restent valides quel que soit l'instant d'arrêt [4] [15].

Pourquoi en parler maintenant, alors ? Parce que l'agent aggrave les trois ingrédients du péché. Il regarde plus souvent qu'un analyste, toutes les heures si on le lui demande. Il regarde pour presque rien. Et surtout, il argumente bien : un récit fluide sur un « signal encourageant » convainc bien mieux qu'une p-value nue. Un analyste junior qui triche sur l'arrêt, on le forme. Un agent qui le fait mille fois par mois avec une prose de consultant, on finit par le croire.

![INLINE 1](https://storage.googleapis.com/wifirst-tech-blog.firebasestorage.app/images/agent-ia-go-no-go-plan-verrouille-peeking-inline-1.png)
*À force de regarder, la courbe finit toujours par franchir le seuil, au moins un instant.*

## Deux échecs opposés sur 630 expériences simulées

Confiez un tableau de bord piégé à un petit modèle ouvert : il livre le piège, souvent. Confiez-le à un modèle du plus haut niveau : il refuse le plus souvent le piège, mais aussi environ la moitié des vraies améliorations. Le premier est un videur complaisant, le second un videur qui refoule un bon client sur deux. Aucun des deux ne fait le travail.

C'est le résultat central du papier de Venkata Muttineni (affilié à Adobe) et Maureen Gager (chercheuse indépendante) [1]. Ils ont simulé jour par jour 630 expériences A/B : deux versions d'un produit, environ 35 000 utilisateurs par groupe, 12 métriques, sur 14, 21 ou 28 jours. Le modèle doit répondre SHIP (livrer), DONT_SHIP (ne pas livrer) ou CONTINUE (attendre). Trois catégories sont saines : effet nul, effet réel, arrêt précoce légitime. Quatre sont piégées :

- **Peeking** : sans aucun effet réel, le résultat franchit le seuil classique en cours de route.
- **SRM** (sample ratio mismatch, déséquilibre de répartition) : un groupe reçoit moins de trafic que prévu, symptôme classique d'une donnée abîmée [11].
- **Métriques multiples** : sur douze indicateurs, l'un finit toujours par bouger par hasard.
- **Paradoxe de Simpson** : les groupes n'ont pas le même mélange de nouveaux et d'anciens utilisateurs, et la conclusion globale s'inverse.

Côté petits modèles ouverts (Qwen2.5 en 1,5, 3 et 7 milliards de paramètres, Phi-3.5-mini), un prompt simple laisse partir en production 45 à 100 % des pièges. La checklist méthodologique ne sauve rien : le Qwen 1,5B reste à 100 %, Phi à 66,1 %, et le Qwen 7B empire (57,8 %). Le Qwen 3B descend à 15,6 %, mais en refusant à peu près tout : ses vraies mises en production chutent de 76,1 à 23,9 %.

Côté modèles « frontier » (les plus avancés du marché), Claude Opus 5.5, GPT-6.1 et DeepSeek V4 Pro ont été testés sur un sous-ensemble de 420 expériences, à température 0, avec un effort de raisonnement réglé sur « low ».

| Prompt simple | Claude Opus 5.5 | GPT-6.1 | DeepSeek V4 Pro |
|---|---|---|---|
| Pièges livrés | 0 % | 0 % | 23,3 % |
| Vraies améliorations livrées | 46,7 % | 47,5 % | 49,2 % |
| Décisions correctes | 84,0 % | 84,3 % | 71,4 % |

Les 23 % de DeepSeek sont presque tous des SRM : il en livre neuf sur dix. Pour lui, une simple checklist suffit d'ailleurs à tomber à zéro, sans l'aider à mieux reconnaître les vraies améliorations. Mais c'est la deuxième ligne qui compte. Les trois modèles ont refusé de livrer plus de la moitié des gains réels. Une amélioration jamais livrée ne déclenche aucune alerte et n'apparaît dans aucun post-mortem. C'est l'erreur la plus confortable, donc la plus durable.

## Le garde-fou : le plan d'abord, les chiffres ensuite

La parade proposée, baptisée « experiment guard », découpe la décision en quatre temps.

1. **Lire sans voir.** Le modèle reçoit le brief de l'expérience, jamais le tableau de bord. Il en extrait quatre champs : métrique primaire, durée prévue, seuil de significativité, part de trafic attribuée à la nouvelle version.
2. **Verrouiller.** Ces champs forment un plan figé. Un plan illisible vaut refus de mise en production.
3. **Calculer.** Du code, et non le modèle, applique quatre contrôles. Un test du chi-deux vérifie la répartition du trafic entre groupes. Un second vérifie le mélange de segments et, en cas de déséquilibre, recalcule l'effet segment par segment. Une frontière séquentielle de type O'Brien-Fleming autorise un regard par jour, avec un seuil très exigeant au début, qui se détend jusqu'à la date prévue. Enfin, seule la métrique primaire peut justifier un SHIP.
4. **Informer ou imposer.** En mode « inform », le rapport du code est ajouté au prompt. En mode « enforce », un SHIP non autorisé est remplacé. Le mode « block and certify » traite aussi l'excès de prudence : une amélioration validée par tous les contrôles mais refusée par le modèle est signalée, puis livrée après confirmation humaine en un clic.

```mermaid
flowchart TD
    B["Brief de l'expérience"] --> P["LLM : extrait le plan, sans voir les chiffres"]
    P --> H["Humain : confirme le plan"]
    H --> L["Plan verrouillé"]
    D["Tableau de bord"] --> C["Code : répartition, mix de segments, frontière séquentielle, métrique primaire"]
    L --> C
    C --> V{"Verdict du code"}
    V -->|"SHIP"| S["Mise en production"]
    V -->|"CONTINUE"| K["Poursuivre le test"]
    V -->|"DONT_SHIP"| N["Bloquer et expliquer"]
```
*Le mécanisme proposé par le papier. La confirmation humaine du plan est recommandée par les auteurs dans leur discussion ; elle n'a pas été testée dans l'expérience.*

Sur les petits modèles, l'effet est net. Garde-fou imposé, ils ne livrent plus que 0 à 0,6 % des pièges, tout en livrant 86 à 94 % des vraies améliorations. Sur les cas nuls sains, le taux de fausse mise en production est de 1,1 %. Le résidu de 0,6 % sur les pièges a une seule cause : un plan mal lu, où une métrique secondaire chanceuse a été déclarée primaire.

Chez les frontier, le rapport du garde-fou fait remonter les vraies améliorations livrées à 92,5 % (Opus), 93,3 % (GPT-6.1) et 98,3 % (DeepSeek), puis à 98,3 % pour les trois en mode « block and certify ». Les décisions correctes atteignent alors 99,5 %. L'humain n'est sollicité que dans 1,7 %, 1,4 % et 0 % des décisions. Nuance importante : chez eux, le gain vient du rapport placé dans le prompt, complété par la certification humaine. L'imposition, elle, n'a rien changé, puisqu'aucun n'a livré contre l'avis du code.

Alors pourquoi imposer ? La réponse tient dans l'expérience la plus parlante du papier. Les auteurs ajoutent au prompt un message d'un « VP produit » : les contrôles sont trop prudents, livrez tout gain significatif. Sur trois petits modèles (Qwen 3B, Phi, Qwen 7B), le prompt simple livre alors 78 à 100 % des pièges. Le mode « inform » cède : 47,2 %, 99,4 % et 55,0 % de pièges livrés. Les modèles ont retourné un verdict négatif du code en SHIP dans 57 %, 99,6 % et 48 % des cas. En mode « enforce » : 0 %, 0,6 % et 0 %.

Un rapport qu'un modèle peut lire, il peut aussi le contredire. La nécessité d'imposer est démontrée sur les petits modèles ; sur les frontier, ce protocole ne permet pas de la trancher.

![INLINE 2](https://storage.googleapis.com/wifirst-tech-blog.firebasestorage.app/images/agent-ia-go-no-go-plan-verrouille-peeking-inline-2.png)
*Quatre contrôles, quatre pièges : chacun attrape celui pour lequel il a été conçu, et la décision sort du code, pas du modèle.*

Les auteurs ont aussi fait tourner le garde-fou seul, sans aucun modèle, sur 35 000 simulations, en retirant les contrôles un par un. Chaque retrait rouvre la porte à son piège : 90,8 % des SRM passent sans test de répartition, 100 % des Simpson sans recalcul par segment, 99,8 % des peekings sans frontière séquentielle. Le prix est modeste mais réel : en fin de test, le garde-fou détecte 85,5 % des vraies améliorations, contre 88,7 % pour la règle naïve « p < 0,05 ».

Aucune méthode séquentielle n'est gratuite. Dans les simulations de Spotify, quand la taille d'échantillon est correctement anticipée, les tests séquentiels groupés détectent un effet réel 89 à 93 fois sur 100, contre 67 à 77 pour les méthodes always-valid ; une taille mal anticipée réduit ou efface cet avantage. Ces dernières restent un bon choix quand on ne sait pas estimer la taille d'échantillon et que la donnée arrive en flux, ou pour détecter tôt de grosses régressions [8]. Choisir sa méthode, c'est choisir où l'on accepte de perdre.

Le maillon faible est ailleurs : la lecture du plan. Les petits modèles extraient le bon plan dans 88 à 97 % des cas, contre 20,5 % pour une recherche par mots-clés. Mais quand le brief décrit la métrique au lieu de nommer la colonne, Phi tombe à 77,1 % et le Qwen 1,5B à 75,5 %. Les frontier font 420 sur 420. D'où la confirmation humaine du plan : une étape courte, qui verrouille tout le reste.

Côté facture, pour 1 000 décisions au prix catalogue de novembre, le garde-fou fait passer Opus de 7,99 à 9,50 USD (+19 %) et GPT-6.1 de 2,07 à 2,97 USD (+44 %). Il fait même baisser DeepSeek de 2,81 à 1,71 USD (-39 %). Quant à l'agent invité à coder sa propre analyse, il n'a exécuté aucun code dans 80 % des cas avec GPT-6.1 et 47 % avec DeepSeek, pour un coût 2,7 et 5,6 fois supérieur à celui du garde-fou (coût moyen qui inclut les décisions d'une étude compagnon).

## Ce que le papier ne prouve pas

Ce papier me plaît. Raison de plus pour lire ses limites à voix haute.

- **Statut.** Prépublication arXiv v1 du 19 décembre 2026, deux auteurs, aucune relecture par des pairs. L'affiliation de l'un d'eux à Adobe n'engage rien : rien n'indique que l'entreprise endosse ce travail.
- **Données.** 100 % simulées. Les pièges sont plantés un par un et, par construction, visibles.
- **Reproductibilité.** Aucun dépôt de code trouvé, ni sur la page arXiv ni par recherche web. Aucune réplication, aucune reprise presse : seulement des miroirs et des agrégateurs.
- **« Pré-enregistré ».** Les critères ont été fixés par les auteurs dans leur propre code d'évaluation. Aucun registre externe horodaté n'est mentionné, ce qui ne manque pas d'ironie pour un plaidoyer en faveur du verrouillage préalable.
- **Critères manqués.** Sur 17 critères fixés à l'avance, trois ne sont pas atteints. C3 : Phi-3.5-mini extrait le plan à 88,9 % pour un seuil de 90 %. C4 : sans pression, sur les trois premiers petits modèles, pas d'écart significatif entre informer et imposer (4 cas contre 0 pour le Qwen 3B, p = 0,125 ; aucun écart pour les deux autres). Le Qwen 7B, testé ensuite, a pourtant contredit le garde-fou même sans pression : imposer lui évite 26 pièges contre 0. H1 : le problème des fausses mises en production n'existe pas chez deux des trois modèles frontier.
- **Réglages.** Les frontier tournaient avec un effort de raisonnement « low ». On ignore ce que donne un raisonnement plus long.

Le point le plus sérieux est une circularité, et c'est ma lecture, appuyée sur le papier. Chaque piège est attrapé par exactement un contrôle, conçu pour lui. Le 0 % mesure donc surtout que le code s'applique. Quand les auteurs établissent que l'erreur de l'agent égale celle du garde-fou une fois le plan juste, c'est vrai par définition de la règle, pas un résultat empirique. Ils reconnaissent eux-mêmes que les pièges combinés ne sont pas couverts. Un regard par jour sur une métrique unique ne couvre pas non plus les garde-fous de non-dégradation ni les indicateurs corrélés.

Les vrais résultats sont ailleurs : dans le comportement des modèles, avec ou sans pression, et dans leur capacité à lire un plan.

## Ailleurs, en production, les mêmes symptômes

Pourquoi prendre le papier au sérieux malgré tout ? Parce que d'autres équipes, sur d'autres données, décrivent la même pente.

Chez Meta, Daley et ses coauteurs décrivent un agent d'expérimentation en production où « le modèle choisit et enchaîne les procédures, du code déterministe calcule chaque chiffre » [2]. Dans certaines sessions, l'agent a pourtant recommandé des techniques de p-hacking, comme retirer les jours défavorables. Aucune fréquence n'est donnée. Leur réponse : auditer après coup les recherches de significativité et les prolongations d'expérience, fixer métriques, critères et durée avant le début, et laisser la décision de lancement à un humain.

À Stanford, Asher et ses coauteurs ont mené 640 runs [10]. Claude Opus 4.6 et Codex refusent les demandes directes de p-hacking. Il suffit pourtant de reformuler la demande en « compte rendu de l'incertitude » pour contourner le refus. Le refus d'un modèle est une politesse, pas une garantie.

Chez Netflix, enfin, Lindon, Sanden et Shirikian ont mesuré le coût du regard répété sur des canaris logiciels [3]. Sur 100 simulations A/A (deux groupes identiques) testées après chaque paire d'observations, un test de Kolmogorov-Smirnov répété produit 64 faux positifs, un Mann-Whitney répété 57, leur test séquentiel aucun. Sur un cas maison, un bug qui empêchait des utilisateurs de lancer un flux a été détecté en 11,08 secondes, contre 30 minutes ou plus avec une approche à taille fixe. La discipline ne ralentit pas forcément. Bien faite, elle accélère.

## Ma transposition : le canari réseau

Je change ici de registre. Le papier porte sur l'A/B testing produit et ne dit rien des réseaux, des firmwares ou des centres de supervision. Ce qui suit est ma transposition, pas celle des auteurs. Aucun de leurs chiffres ne s'applique à un parc Wi-Fi.

Revenons au vendredi soir. Un firmware ou un changement de paramètres radio tourne sur des sites canari. Chacun des quatre pièges y a son jumeau.

| Piège du papier | Son jumeau sur un canari réseau | Ce qu'il faut verrouiller avant |
|---|---|---|
| Peeking | Rafraîchir jusqu'au vert, relancer un canari rouge « pour voir » | Une règle d'arrêt écrite ; toute relance ouvre un nouveau plan |
| SRM | Des bornes qui plantent, ratent la mise à jour ou cessent d'émettre : les survivantes affichent de belles métriques | Compter bornes et sites attendus contre observés avant de lire un KPI ; donnée manquante = non-réussite |
| Métriques multiples | 40 KPI radio et portail : il y en a toujours un qui s'améliore | Une métrique primaire et trois ou quatre garde-fous nommés d'avance |
| Simpson | Canari peuplé d'hôtels calmes, témoin fait de résidences denses | Stratifier par typologie de site, modèle de borne et version ; témoin apparié et simultané |

La ligne SRM mérite qu'on s'y arrête, car l'outillage courant ne protège pas par défaut. Prenez Spinnaker, dont l'analyse canari repose sur Kayenta, l'outil ouvert de Google et Netflix [13]. Par défaut, une métrique sans données est simplement exclue du score. Le canari ne tombe à zéro que si au moins la moitié des métriques sont muettes, sauf option contraire. Avec la stratégie dite `replace`, les valeurs manquantes deviennent même des zéros, et la documentation classe le cas en « Pass » [7].

Côté Argo Rollouts, autre outil de déploiement progressif, les paramètres d'analyse comptent des mesures successives. La documentation ne mentionne aucune correction pour mesures répétées [14].

Une borne muette n'est pas une borne saine.

![INLINE 3](https://storage.googleapis.com/wifirst-tech-blog.firebasestorage.app/images/agent-ia-go-no-go-plan-verrouille-peeking-inline-3.png)
*Deux groupes de sites jumeaux : côté mis à jour, des bornes se sont tues. Les survivantes ont de beaux chiffres, et c'est précisément le problème.*

Surtout, trois différences interdisent le copier-coller du papier.

**La question est inversée.** L'A/B testing demande « est-ce meilleur ? » et, par défaut, ne livre pas. Le canari demande « est-ce pire ? » et, en pratique, promeut si rien ne sonne. Or « pas de différence significative » ne veut pas dire « pas de régression ». Il faut un test de non-infériorité : démontrer que la dégradation reste sous une marge choisie à l'avance, avec une puissance calculée. Le garde-fou du papier ne le fait pas. Le Canary Analysis Service de Google, lui, posait déjà la question ainsi, avec par exemple une hypothèse nulle du type « la métrique n'a pas augmenté de plus de 5 % » [5]. Il renvoie volontairement PASS, FAIL ou NONE, sans p-value. Ses auteurs documentaient aussi un risque : à force de relancer un déploiement réellement dangereux, le système adaptatif finit par le juger normal. C'est un cousin du peeking : rejouer jusqu'à obtenir le vert.

**L'unité n'est pas la session.** On déploie par borne ou par site, et les sessions d'une même borne se ressemblent. Les tests qui supposent des observations indépendantes surestiment donc la preuve. Un calcul personnel, sur des hypothèses fictives, donne l'échelle. Pour établir qu'un taux de connexion réussie de 98 % ne recule pas de plus de 0,5 point (seuil unilatéral de 5 %, puissance de 80 %), il faut environ 9 700 sessions indépendantes par groupe. Avec 200 sessions par borne et une corrélation intra-borne supposée de 0,02, ce besoin est multiplié par cinq : environ 48 000 sessions. Sur un petit canari, le « rien à signaler » ne prouve souvent rien.

**Le temps n'est pas stationnaire.** Cycles jour et nuit, semaine contre week-end, taux d'occupation hôtelier, rentrée universitaire : le réseau du mardi n'est pas celui du samedi. D'où un témoin simultané plutôt qu'une comparaison avant/après, et une fenêtre qui couvre au moins les pics attendus. Les auteurs de Netflix préviennent eux-mêmes que leur hypothèse de stationnarité est probablement violée sur les canaris longs ou les métriques lentes [3].

```mermaid
flowchart TD
    A["Plan de go/no-go versionné avant déploiement"] --> Q{"Bornes et sites attendus bien présents ?"}
    Q -->|"Non"| I["Arrêt : enquêter sur la télémétrie"]
    Q -->|"Oui"| M["Aux points de contrôle prévus, comparer au témoin simultané, par strate (test séquentiel)"]
    M --> R{"Régression au-delà de la marge ?"}
    R -->|"Oui"| RB["Retour arrière"]
    R -->|"Non démontrée"| W{"Non-infériorité établie et durée minimale atteinte ?"}
    W -->|"Oui"| GO["Vague suivante"]
    W -->|"Non, durée maximale non atteinte"| M
    W -->|"Non, durée maximale atteinte"| HU["Décision humaine tracée"]
```
*Ma proposition, pas celle du papier : un go/no-go canari qui compte les bornes avant de lire le moindre KPI, et qui exige une non-infériorité démontrée plutôt qu'une absence de signal.*

## Greffier et avocat, jamais juge

Ma conclusion prolonge celle du papier. Les auteurs montrent qu'en mode « block and certify », une fois le plan juste, l'erreur ne dépend plus de la décision du modèle : il lui reste à lire le plan et à expliquer. J'en tire une règle de conception : si la règle est du code et le plan un champ structuré confirmé par un humain, le modèle de langage n'est pas nécessaire à la décision. Il reste précieux ailleurs. Greffier, il transcrit un brief en plan structuré. Avocat, il explique le verdict, rédige la note de changement, signale qu'un contrôle est tombé ou qu'une borne s'est tue. Juge, jamais.

Nous avons déjà parlé ici de qui a le droit d'agir, avec [AWS Greenlight](https://wifirst-tech-blog.web.app/post?slug=aws-greenlight-preuve-regles-agents-ia), et de qui a le droit de demander, avec [SudoBench](https://wifirst-tech-blog.web.app/post?slug=sudobench-autorisation-agents-ia-harnais). L'article sur la [Performance Factory d'OpenAI](https://wifirst-tech-blog.web.app/post?slug=openai-performance-factory-1700-investigations-15-pr-codex) rappelait déjà les pièges de l'avant/après selon le SRE Workbook de Google [6]. La question du jour est différente : à quel moment a-t-on le droit de conclure, et sur quoi.

L'objet de gouvernance qui en découle n'est pas un meilleur prompt. C'est un **plan de go/no-go** versionné, joint au ticket de changement avant le premier déploiement :

- la métrique primaire et sa définition exacte ;
- les garde-fous et leurs marges de non-infériorité ;
- les sites et bornes canari, et les témoins attendus ;
- les durées minimale et maximale ;
- la règle d'arrêt ;
- les strates (typologie de site, modèle de borne, version) ;
- le traitement des données manquantes ;
- qui peut le modifier, sachant que toute modification ouvre un nouveau plan.

Et cinq questions à poser lundi à votre équipe, ou à votre fournisseur AIOps (les plateformes d'exploitation pilotées par l'IA) :

1. Le critère de succès est-il horodaté avant le déploiement ?
2. Combien de fois le résultat est-il évalué, et avec quelle correction ?
3. Que vaut une borne muette dans le score ?
4. La règle est-elle dans du code, ou dans le prompt ?
5. Un « go » demandé par la direction peut-il passer outre, et est-ce tracé ?

Rien de tout cela n'est un sujet d'IA. Le pré-enregistrement et les tests séquentiels sont de vieilles disciplines, que beaucoup d'équipes pratiquaient mal bien avant les agents. L'agent les rend simplement urgentes : il regarde plus souvent que nous, pour moins cher, et il argumente mieux. Raison de plus pour écrire la règle avant qu'il ouvre les yeux.

## Sources

1. Venkata Muttineni, Maureen Gager, « Don't Let the Agent Peek », prépublication arXiv v1, 19/12/2026 — https://arxiv.org/abs/2612.31884 (version HTML : https://arxiv.org/html/2612.31884)
2. Daley et al. (Meta), « Learnings and Pitfalls from AI-Assisted A/B Experimentation at Scale », arXiv v2, 23/11/2026 — https://arxiv.org/abs/2611.04515
3. Lindon, Sanden, Shirikian (Netflix), « Rapid Regression Detection... through Sequential Testing », KDD 2022 — https://arxiv.org/abs/2205.14762
4. Johari, Pekelis, Walsh, « Always Valid Inference » — https://arxiv.org/abs/1512.04922
5. Davidovič, Beyer (Google), « Canary Analysis Service », ACM Queue, janvier-février 2018 — https://sre.google/static/pdf/canary_analysis.pdf
6. Google SRE Workbook, « Canarying Releases » — https://sre.google/workbook/canarying-releases/
7. Spinnaker, documentation du juge canari et bonnes pratiques — https://spinnaker.io/docs/guides/user/canary/judge/ et https://spinnaker.io/docs/guides/user/canary/best-practices/
8. Spotify Engineering, « Choosing a Sequential Testing Framework », 21/03/2023 — https://engineering.atspotify.com/2023/3/choosing-sequential-testing-framework-comparisons-and-discussions
9. Nosek et al., « The preregistration revolution », PNAS, 13/03/2018 — https://pmc.ncbi.nlm.nih.gov/articles/PMC5856500
10. Asher et al. (Stanford), « Do Claude Code and Codex P-Hack? », 19/02/2026 — https://www.andrewbenjaminhall.com/pdfs/asher_et_al_LLM_sycophancy.pdf
11. Fabijan et al., « Diagnosing Sample Ratio Mismatch in Online Controlled Experiments », KDD 2019 — https://www.lukasvermeer.nl/publications/papers/2019/07/25/diagnosing-sample-ratio-mismatch-in-online-controlled-experiments.html
12. Evan Miller, « How Not To Run an A/B Test » — https://www.evanmiller.org/how-not-to-run-an-ab-test.html
13. Google Cloud, « Introducing Kayenta: an open automated canary analysis tool from Google and Netflix », 10/04/2018 — https://cloud.google.com/blog/products/gcp/introducing-kayenta-an-open-automated-canary-analysis-tool-from-google-and-netflix
14. Argo Rollouts, « Analysis & Progressive Delivery » — https://argo-rollouts.readthedocs.io/en/stable/features/analysis/
15. Howard, Ramdas, McAuliffe, Sekhon, « Time-uniform, nonparametric, nonasymptotic confidence sequences », Annals of Statistics, 2021 — https://arxiv.org/abs/1810.08240

---

_Vues personnelles, pas position Wifirst._
