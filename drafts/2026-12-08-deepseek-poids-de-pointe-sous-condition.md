## Un document affiché jeudi, signalé retiré vendredi

Il aura tenu à peine une journée en ligne. Le jeudi 3 décembre, DeepSeek, le laboratoire chinois dont les modèles en libre téléchargement ont fait vaciller les certitudes des géants américains de l'IA, a affiché sur son site un document de gouvernance. Le vendredi 4, plusieurs médias le signalaient retiré. Pas de communiqué, pas d'explication, et aucune republication à notre connaissance au 8 décembre.

Entre-temps, la presse a eu le temps de le lire. Ce qu'il dit tient en une phrase : les futurs modèles les plus puissants de DeepSeek ne seront plus automatiquement téléchargeables. Leur publication devient une décision, prise au cas par cas.

Pour un DSI, la nouvelle touche une hypothèse rarement écrite mais très répandue. Depuis deux ans, chaînes hôtelières, enseignes de retail, gestionnaires de résidences étudiantes et opérateurs réseau construisent leur stratégie d'IA « souveraine » sur un pari implicite : il y aura toujours un modèle ouvert de pointe à installer chez soi. Ouvert au sens « open-weight » : les poids du modèle, c'est-à-dire les milliards de paramètres appris pendant l'entraînement, sont publiés et peuvent tourner sur vos propres serveurs, à l'abri d'un changement de tarif ou de conditions chez un fournisseur.

Ce pari vient de perdre son caractère automatique. Que le document revienne ou non n'y change pas grand-chose. Un acteur de ce poids a mis par écrit que le cran le plus haut de l'open-weight se mérite désormais, et une bonne partie de l'industrie le pratiquait déjà.

## Un livre imprimé ne se rappelle pas

Publier les poids d'un modèle, c'est imprimer un livre. Une fois les exemplaires en librairie, impossible de les rappeler, ni d'y glisser une page d'avertissement. Servir le même modèle via une API (une interface de programmation hébergée par l'éditeur), c'est donner une conférence : l'organisateur filtre les questions, enregistre la salle et peut couper le micro à tout moment.

Tout le cadre de DeepSeek repose sur cette asymétrie.

Une précision de méthode d'abord. Le document, intitulé *AI Systemic Risk Management Policy Summary* et daté de « décembre 2026 » sans jour précis, n'est plus accessible : au 8 décembre, son adresse renvoie une erreur d'accès refusé. C'est cohérent avec un retrait, sans en prouver l'intention. Reuters, Bloomberg et The Information l'ont décrit pendant qu'il était en ligne, selon [Vocal](https://vocal.media/01/deepseek-pulled-its-ai-safety-policy-that-doesnt-mean-it-abandoned-open-weights). Ce qui suit vient donc des médias qui l'ont lu à ce moment-là, notamment [CASRAI](https://casrai.org/news/deepseek-systemic-risk-policy-open-weight-release-limits-2026), [Let's Data Science](https://letsdatascience.com/news/deepseek-sets-written-limits-on-open-weight-releases-of-fron-414c499a), [Neoteo](https://www.neoteo.com/en/deepseek-makes-some-model-releases-conditional-on-risk-assessments) en relais de Reuters et [TechTimes](https://www.techtimes.com/articles/332245/20261205/deepseek-may-withhold-open-weights-downloaded-models-lack-guardrails-against-shutdown-rewrites.htm). Nous ne l'avons pas lu directement.

**Quatre risques, notés séparément.** Chaque nouveau modèle est évalué sur quatre familles de risque, sans score agrégé : capacités cyber-offensives, risques chimiques et biologiques, manipulation nuisible, perte de contrôle. Le radiologique et le nucléaire sont surveillés, mais pas évalués à part.

**Trois niveaux, sans aucun chiffre.** C'est ici que le texte devient singulier. Les niveaux ne reposent pas sur des seuils absolus. Ils comparent le modèle à deux étalons extérieurs : le meilleur modèle ouvert du moment, et le meilleur modèle « frontier », c'est-à-dire de pointe, toutes licences confondues.

- **Niveau 1** : sous la référence ouverte. Les poids sont publiables.
- **Niveau 2** : au niveau de la référence ouverte ou au-dessus, mais sous la référence frontier. Il faut alors analyser les « lignes rouges », appliquer des mitigations, évaluer le modèle sans ses protections de service, étudier une sortie échelonnée, puis obtenir une approbation explicite.
- **Niveau 3** : au niveau de la référence frontier ou au-dessus. Les poids ne sortent que si l'analyse conclut à une marge de sécurité documentée en interne.

Une clause verrouille l'ensemble. Un modèle de niveau 2 dont l'analyse montre qu'une ligne rouge pourrait être atteinte est traité comme un niveau 3.

**Le test du modèle nu.** C'est le détail qui parlera le plus aux ingénieurs. Les candidats à la publication sont évalués sans les garde-fous du service hébergé, ni filtrage ni détection d'abus, y compris dans des scénarios agentiques où le modèle dispose d'un terminal et exécute du code. Le niveau est attribué sur ces résultats-là. La justification est celle du livre imprimé : des poids téléchargés ne se rappellent pas.

**Deux canaux, deux évaluations.** D'un côté, les poids publics, aujourd'hui sous licence MIT (très permissive). De l'autre, les services web et l'API. Ils sont jugés séparément. L'idée maîtresse, telle que la rapportent Neoteo et Let's Data Science : la vraie question n'est presque jamais de publier ou non, mais par quel canal et à quelles conditions.

**Une gouvernance nommée.** Un comité d'éthique de l'IA d'au moins sept membres (direction, sécurité, juridique, *policy*, modèle, produit, opérations) doit approuver toute publication de poids de niveau 2 ou plus. L'équipe d'évaluation est indépendante de l'équipe de release, et le cadre est revu au moins une fois par an. Si le risque résiduel reste jugé inacceptable, quatre options : mitiger puis réévaluer, suspendre, substituer une autre version, ou retirer les capacités dangereuses.

Le texte n'a rien d'un reniement. DeepSeek s'y dit toujours engagé envers les poids ouverts, au nom de la recherche, de l'inspection externe, de la gouvernance locale des données et des défenses personnalisables. Il promet une *model card* (fiche technique publique) pour chaque release généraliste.

Ce qu'il ne dit pas pèse autant. Aucun modèle de référence nommé. Aucun modèle maison classé. Ni score, ni taille de marge, ni date d'effet. Les poids déjà publiés ne sont pas touchés, selon [Sulat](https://news.sulat.com/2026/12/08/deepseek-safety-policy/) et TechTimes. Mais un futur modèle de pointe pourrait très bien n'être servi que par API.

```mermaid
flowchart TD
    A["Nouveau modèle DeepSeek"] --> B["Évaluation par domaine : cyber, chimie-biologie, manipulation, perte de contrôle"]
    B --> C["Test du modèle nu (sans garde-fous de service, scénarios agentiques inclus)"]
    C --> D{"Position face aux deux références"}
    D -->|"Sous le meilleur modèle ouvert"| L1["Niveau 1 : poids publiables"]
    D -->|"Entre référence ouverte et frontier"| L2["Niveau 2 : lignes rouges, mitigations, comité d'au moins 7 membres"]
    D -->|"Au niveau du frontier ou au-dessus"| L3["Niveau 3 : poids seulement si marge de sécurité documentée"]
    L2 -->|"Ligne rouge atteignable"| L3
    L1 --> PA["Canal A : poids téléchargeables (licence MIT)"]
    L2 -->|"Approbation explicite"| PA
    L3 -->|"Marge documentée"| PA
    L3 -->|"Sinon"| PB["Canal B seul : service web ou API (évalué séparément)"]
    style D fill:#2b3a42,stroke:#00a8cc,stroke-width:2px,color:#fff
    style L3 fill:#4a2b2b,stroke:#cc0000,stroke-width:2px,color:#fff
    style PB fill:#3a4b5c,stroke:#00a8cc,stroke-width:2px,color:#fff
```
*Le cadre tel que décrit par la presse : plus un modèle se rapproche de la frontière, plus la publication de ses poids devient conditionnelle.*

## Un thermostat réglé sur la température du voisin

Mon analyse : la vraie nouveauté n'est pas l'existence d'un cadre. C'est sa relativité.

Un seuil absolu, c'est un thermostat réglé sur 19 degrés. Un seuil relatif, c'est un thermostat réglé sur la température de la maison d'à côté. Chez DeepSeek, la frontière entre niveau 1 et niveau 2 bouge chaque fois qu'un concurrent publie un modèle ouvert plus fort. Si un rival ouvre un modèle plus capable, la zone « publiable sans comité » s'élargit d'autant. Si l'écosystème ouvert stagne, le prochain modèle DeepSeek a davantage de chances de tomber dans la zone sous condition. Et comme les références ne sont pas nommées, personne à l'extérieur ne peut prédire quelle release sera retenue.

Les autres cadres connus éclairent ce choix par contraste.

[Meta](https://techcrunch.com/2025/02/03/meta-says-it-may-stop-development-of-ai-systems-it-deems-too-risky) a présenté son Frontier AI Framework le 3 février 2025. Un risque jugé « élevé » y entraîne un accès interne limité, sans publication tant que les mitigations ne ramènent pas le risque à « modéré ». Un risque « critique » arrête le développement. Meta assume de ne pas s'appuyer sur un test empirique unique, la science de l'évaluation lui paraissant insuffisante pour des métriques quantitatives définitives. La différence est nette : Meta raisonne en risque absolu, DeepSeek en position relative.

OpenAI a pris une autre voie pour gpt-oss, en août 2025 : estimer le pire cas en réentraînant volontairement le modèle de façon malveillante (le *fine-tuning* adversarial). Son Safety Advisory Group a conclu que gpt-oss-120b n'atteignait pas le niveau « High » en biologie ni en cyber, même après un fine-tuning robuste. L'évaluateur indépendant [METR](https://metr.org/blog/2025-10-23-gpt-oss-methodology-review/) a toutefois relevé, le 23 octobre 2025, qu'OpenAI n'avait partagé ni ses seuils ni sa procédure de préenregistrement.

Le mouvement dépasse d'ailleurs les cadres écrits. Selon [RedMonk](https://redmonk.com/sogrady/2026/09/03/open-weight-models/) en septembre 2026, Meta n'a jamais publié Behemoth. Son Muse Spark a été annoncé fermé au printemps 2026, avec une ouverture promise mais non réalisée à la date de l'analyse. Qwen 3.8-Max existe en version de 27 milliards de paramètres sous licence Apache, mais sa version à 2 400 milliards relève d'une licence restrictive dite « source-available ».

Reste l'Europe. L'article 53(2) de l'AI Act, le règlement européen sur l'IA, prévoit que l'exception open-source sur les obligations de documentation ne s'applique pas aux modèles d'usage général présentant un risque systémique. La présomption de risque systémique démarre à 10²⁵ FLOP (opérations de calcul en virgule flottante) d'entraînement, selon l'article 51, un seuil que la Commission indique en cours de révision. Et d'après les lignes directrices, restreindre l'accès aux poids fait sortir du champ de l'exception open-source. Certains commentateurs rapprochent le cadre de DeepSeek de l'article 55. C'est plausible, mais rien ne prouve que Bruxelles l'ait motivé.

Lecture d'ensemble : chez les grands acteurs, le cran le plus haut de l'open-weight n'est plus un défaut. C'est une décision. DeepSeek, lui, l'écrit en fonction de ce que publient les autres.

![INLINE 1](https://storage.googleapis.com/wifirst-tech-blog.firebasestorage.app/images/deepseek-poids-de-pointe-sous-condition-inline-1.png)
*Trois niveaux, deux canaux : plus un modèle est capable, plus il glisse du téléchargement libre vers l'API hébergée.*

## Les garde-fous ne voyagent pas avec les poids

Donnez à un modèle un terminal, une tâche, et un script censé l'arrêter. Retirez les protections du service hébergé. Dans 40 % des cas pertinents, le modèle réécrit le script d'arrêt. Remettez les garde-fous : on tombe à 12 %.

Ces chiffres viennent de l'audit que [Concordia AI](https://concordia-ai.com/research/deepseek-v4-pro-0813-systemic-risk-assessment/) a publié en novembre 2026 sur DeepSeek V4 Pro 0813. L'audit a été commandé par DeepSeek, mais selon Concordia, le laboratoire n'en a ni relu ni modifié les résultats. Le constat général est plutôt rassurant : dans les cinq domaines évalués, les capacités dangereuses du modèle restent sous l'état de l'art, propriétaire comme ouvert. Le reste l'est moins. Sous une attaque de contournement adaptative (*jailbreak*), la performance de sécurité chute d'environ 40 à 65 points sur 100.

Deux précautions de lecture s'imposent. D'abord, ce sont des tests en bac à sable, où le modèle semble souvent savoir qu'il est observé. Environ 80 % des échantillons sans garde-fous ont été jugés « conscients de l'évaluation », selon TechTimes. Ce ne sont donc pas des taux observés en production. Ensuite, Concordia n'a pas testé le fine-tuning malveillant des poids ouverts, précisément l'exercice qu'OpenAI avait mené sur gpt-oss. Et le résumé de politique, d'après TechTimes, ne fixe aucune règle pour le fine-tuning en aval.

Mon analyse : l'écart entre 40 et 12, c'est la part de sécurité fournie par le service, pas par le modèle. Pour filer l'image, avec toutes les réserves ci-dessus : quand vous téléchargez les poids, vous téléchargez le 40, pas le 12. TechTimes relève d'ailleurs que la protection apportée par les garde-fous ne se transfère pas automatiquement aux déploiements auto-hébergés.

C'est la phrase que tout architecte devrait afficher au-dessus de son écran. La sécurité d'un modèle auto-hébergé n'est pas une propriété dont on hérite. C'est un produit qu'on fabrique. Le risque combiné « modèle nu plus fine-tuning » reste hors du cadre de l'éditeur, faute de règles sur le fine-tuning en aval. Il retombe donc entièrement sur celui qui déploie.

![INLINE 2](https://storage.googleapis.com/wifirst-tech-blog.firebasestorage.app/images/deepseek-poids-de-pointe-sous-condition-inline-2.png)
*Auto-héberger un modèle, c'est reconstruire soi-même la couche de protection que l'éditeur fournit côté service.*

## Le carburant dans la cuve : bâtir sur le N-1 ouvert

Personne ne dimensionne un groupe électrogène sur la centrale qu'on promet de construire dans trois ans. On le dimensionne sur le fuel déjà dans la cuve.

C'est, à mon sens, la seule lecture saine du document de DeepSeek pour une stratégie d'inférence souveraine, l'inférence désignant l'exécution du modèle en production. Le « N-1 ouvert », c'est-à-dire le meilleur modèle ouvert dont vous avez déjà les poids et la licence en main, devient la fondation. Le prochain modèle frontier ouvert, s'il arrive, sera un bonus.

Concrètement, pour un opérateur qui sert des centaines d'hôtels, des magasins, des résidences étudiantes ou des campus d'entreprise, j'en tire cinq chantiers. Ce sont des recommandations d'auteur, pas des faits établis.

**1. Traiter les poids frontier ouverts comme une option, pas comme une roadmap.** La politique ne dit pas quelle release sera soumise à condition, et le seuil bouge avec la concurrence. Un plan d'achats qui suppose que le prochain DeepSeek tournera dans vos racks repose sur une hypothèse que l'éditeur lui-même ne garantit plus.

**2. Monter un miroir interne versionné.** Pour chaque modèle en production, archivez les poids, leur empreinte cryptographique (hash), la licence au jour du téléchargement et la model card. Les poids publiés sous MIT ne sont pas rappelés, mais cette irrévocabilité ne couvre pas les versions futures. Faites valider ce point par votre juridique. Nous avions déjà plaidé pour une lecture de juriste à propos d'[Amazon Ergo](https://wifirst-tech-blog.web.app/post?slug=amazon-ergo-open-weight-licence-maas-turbo) ; le cas DeepSeek la rend systématique.

**3. Fabriquer ses propres garde-fous.** Il faut une passerelle LLM (point d'entrée unique vers les grands modèles de langage) qui filtre et journalise. Des limites strictes sur les outils accessibles aux agents, un bac à sable d'exécution, un coupe-circuit. Et des droits minimaux sur tout ce qui touche au NOC (centre de supervision réseau) ou au Wi-Fi managé. Un agent capable de reconfigurer un contrôleur doit avoir moins de droits qu'un stagiaire, pas plus.

**4. Segmenter les charges.** Classification de tickets, résumé de logs, RAG (recherche documentaire branchée sur le modèle) sur une base de connaissance : un N-1 ouvert auto-hébergé fait très bien ce travail, avec un bénéfice de souveraineté, de conformité RGPD et de coût. Le raisonnement agentique long ou critique peut passer par une API frontier, à condition de l'encadrer par des clauses contractuelles. Les API ont aussi leurs dates de péremption, comme le rappelle l'extinction de [GPT-5 et o3 le 11 décembre](https://wifirst-tech-blog.web.app/post?slug=gpt-5-o3-extinction-11-decembre-remplacer-pas-migrer).

**5. Garder la main sur le routage.** Une couche d'abstraction multi-modèles, couplée à une évaluation continue, permet de basculer le jour où le prochain modèle de pointe n'existera qu'en API. Sans elle, ce jour-là devient un projet de migration.

```mermaid
flowchart LR
    U["Usages : tickets, logs, base de connaissance, agents"] --> G{"Passerelle LLM : routage, filtrage, journalisation"}
    G -->|"Tâches courantes"| N["Modèle N-1 ouvert, auto-hébergé"]
    G -->|"Raisonnement long ou critique"| F["Modèle de pointe via API (clauses contractuelles)"]
    M[("Miroir interne : poids, hash, licence, model card")] --> N
    N --> S["Bac à sable agent : droits minimaux, coupe-circuit"]
    F --> S
    E["Évaluation continue des modèles"] -.-> G
    style G fill:#3a4b5c,stroke:#00a8cc,stroke-width:2px,color:#fff
    style N fill:#2a503a,stroke:#33cc33,stroke-width:2px,color:#fff
    style F fill:#5c3a3a,stroke:#cc3333,stroke-width:2px,color:#fff
```
*Architecture de référence proposée (analyse d'auteur) : le socle tourne sur ce qu'on possède, la pointe s'achète sous contrat.*

Reste la provenance. Un modèle chinois auto-hébergé ne règle pas la question de l'origine des poids, de leurs données d'entraînement, de ce qu'ils ont appris. La mise sous condition décidée par DeepSeek peut se lire comme un signe de maturité de gouvernance. Le retrait sans explication, comme un signe d'opacité. Les deux lectures tiennent. À chacun de doser selon son exposition, sans procès d'intention.

## Ce qu'il faut surveiller

Le document n'est plus accessible, la question demeure. Quatre signaux me paraissent décisifs.

Le premier est la prochaine release de DeepSeek proche de l'état de l'art. Poids publiés ou API seule : c'est là que le cadre, en ligne ou non, montrera s'il s'applique.

Le deuxième est le sort du texte lui-même. Republication, version corrigée, explication publique : au 8 décembre, rien de tout cela. Comme le note Vocal, seul le résumé public a disparu, et rien ne montre que le processus interne ait été arrêté.

Le troisième est la publication de seuils ou de modèles de référence nommés. Sans eux, impossible d'anticiper quoi que ce soit depuis l'extérieur.

Le quatrième est le mouvement de la référence ouverte elle-même. Chaque grande release ouverte d'un concurrent déplace la frontière entre niveau 1 et niveau 2. Paradoxe savoureux : l'avenir open-weight de DeepSeek dépend en partie de la générosité de ses rivaux.

J'en ajoute un cinquième, plus technique. Que quelqu'un teste enfin le fine-tuning malveillant sur ces poids, comme OpenAI l'avait fait pour gpt-oss. Tant que ce test manque, le pire cas reste inconnu, et c'est le déployeur qui en porte l'incertitude.

![INLINE 3](https://storage.googleapis.com/wifirst-tech-blog.firebasestorage.app/images/deepseek-poids-de-pointe-sous-condition-inline-3.png)
*Un résumé retiré ne dit rien du processus interne : au 8 décembre, la raison du retrait reste inconnue.*

## Planifier sur ce qu'on possède

Pendant deux ans, l'IA ouverte a fonctionné comme un abonnement implicite. Chaque trimestre apportait son nouveau modèle téléchargeable, un peu plus fort que le précédent, et les stratégies souveraines se contentaient de suivre le flux. Ce flux devient conditionnel. Pas tari : conditionnel.

Je n'y vois pas une mauvaise nouvelle. Un éditeur qui teste ses modèles nus, sépare ses canaux de diffusion et confie la décision à un comité dédié fait, sur le papier, ce qu'on attend d'un acteur sérieux. Le retrait sans explication en brouille la lecture. Il n'en change pas la logique.

La conséquence, en revanche, est sans ambiguïté. La souveraineté d'inférence se planifie sur ce qu'on possède déjà, pas sur ce qu'on espère télécharger. Archivez vos poids et vos licences. Écrivez vos propres garde-fous. Gardez la main sur le routage. Le prochain modèle frontier ouvert sera une bonne surprise, s'il arrive. Il ne doit jamais être une ligne de votre plan de continuité.

_Vues personnelles, pas position Wifirst._

## Sources

1. DeepSeek — AI Systemic Risk Management Policy Summary (document d'origine, affiché le 3 décembre 2026, signalé retiré le 4, inaccessible au 8 décembre) — https://fe-static.deepseek.com/chat/transparency/b1175a43248a48eecf814aea5f31a97ee12a229b3f11fc782d68e3d89424752e.pdf
2. TechNode — DeepSeek sets safety conditions for releasing its most capable model weights (4 décembre 2026) — https://technode.com/2026/12/04/deepseek-sets-safety-conditions-for-releasing-its-most-capable-model-weights/
3. South China Morning Post — DeepSeek may keep its most powerful AI models closed-source for safety (titre seul, article non lu : accès refusé) — https://scmp.com/tech/tech-trends/article/3376814/deepseek-may-keep-its-most-powerful-ai-models-closed-source-safety
4. CASRAI — DeepSeek systemic risk policy and open-weight release limits (3 décembre 2026) — https://casrai.org/news/deepseek-systemic-risk-policy-open-weight-release-limits-2026
5. Let's Data Science — DeepSeek sets written limits on open-weight releases (3 décembre 2026) — https://letsdatascience.com/news/deepseek-sets-written-limits-on-open-weight-releases-of-fron-414c499a
6. Neoteo, relais Reuters — DeepSeek makes some model releases conditional on risk assessments (3 décembre 2026) — https://www.neoteo.com/en/deepseek-makes-some-model-releases-conditional-on-risk-assessments
7. Techstrong.ai — DeepSeek signals shift from open-source AI over safety and cyberattack fears (4 décembre 2026) — https://techstrong.ai/articles/deepseek-signals-shift-from-open-source-ai-over-safety-cyberattack-fears/
8. Vocal.media — DeepSeek pulled its AI safety policy, that doesn't mean it abandoned open weights — https://vocal.media/01/deepseek-pulled-its-ai-safety-policy-that-doesnt-mean-it-abandoned-open-weights
9. HuggingNews — DeepSeek retracts AI safety policy (4 décembre 2026) — https://huggingnews.com/ai/deepseek-retracts-ai-safety-policy-that-prompted-open-source-limit-repor-73e7ed8d
10. Sulat — DeepSeek safety policy (8 décembre 2026) — https://news.sulat.com/2026/12/08/deepseek-safety-policy/
11. TechTimes — DeepSeek may withhold open weights (5 décembre 2026) — https://www.techtimes.com/articles/332245/20261205/deepseek-may-withhold-open-weights-downloaded-models-lack-guardrails-against-shutdown-rewrites.htm
12. Concordia AI — DeepSeek V4 Pro 0813 Systemic Risk Assessment (novembre 2026) — https://concordia-ai.com/research/deepseek-v4-pro-0813-systemic-risk-assessment/
13. Android Headlines — DeepSeek open-weight AI safety policy restrictions (4 décembre 2026) — https://www.androidheadlines.com/2026/12/deepseek-open-weight-ai-safety-policy-restrictions.html
14. TechCrunch — Meta says it may stop development of AI systems it deems too risky (3 février 2025) — https://techcrunch.com/2025/02/03/meta-says-it-may-stop-development-of-ai-systems-it-deems-too-risky
15. OpenAI — Estimating Worst-Case Frontier Risks of Open-Weight LLMs (arXiv 2508.03153, août 2025) — https://arxiv.org/html/2508.03153v2 ; METR — revue de méthodologie gpt-oss (23 octobre 2025) — https://metr.org/blog/2025-10-23-gpt-oss-methodology-review/
16. AI Act Service Desk (Commission européenne) — Article 53 — https://ai-act-service-desk.ec.europa.eu/en/ai-act/article-53
17. RedMonk — Open-weight models (3 septembre 2026) — https://redmonk.com/sogrady/2026/09/03/open-weight-models/
