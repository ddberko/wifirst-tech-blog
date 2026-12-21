## Quatre procureurs, neuf labos, aucun dommage-intérêt

Mercredi 16 décembre, quatre procureurs généraux américains, deux démocrates et deux républicains, ont déposé devant le tribunal fédéral du Rhode Island une plainte de 111 pages contre les entreprises qui fabriquent les modèles d'IA les plus puissants du marché. Rhode Island, Kentucky, Nouveau-Mexique, New Hampshire. En face : OpenAI, Anthropic, Google, Meta, SpaceX (qui a absorbé xAI et son modèle Grok), et quatre groupes chinois, dont DeepSeek et Alibaba.

Ils ne réclament pas un centime de dommages-intérêts. Ils n'invoquent aucune loi nouvelle. Ils demandent à un juge d'imposer, au nom du droit commun de la responsabilité civile (et d'une loi fédérale existante, la COPPA), des contrôleurs indépendants dans les murs des labos, la divulgation publique de leurs incidents, la fin des clauses de confidentialité qui musèlent les lanceurs d'alerte, et au moins 10 % de leur puissance de calcul réservée à la recherche en sécurité.

Aucun tribunal ne s'est prononcé. Tout ce que la plainte reproche aux labos reste, à ce stade, une allégation. Mais pour qui consomme de l'IA à la requête, le signal est déjà là. La chaîne hôtelière qui fait tourner un concierge virtuel, le retailer qui automatise son service client, la DSI qui branche des agents sur ses outils internes : tous dépendent d'une poignée de fournisseurs dont la gouvernance interne vient de devenir un risque qu'on peut nommer, mesurer et contractualiser.

Pas dans deux ans. Maintenant.

## Ce que la plainte demande vraiment

Commençons par le texte, pas par les titres de presse. Le dossier *State of Rhode Island et al. v. OpenAI Foundation et al.* (n° 1:26-cv-00944) est une plainte en jugement déclaratoire et en injonction, avec demande de procès devant jury. Les États agissent en *parens patriae* : au nom de la protection de leurs habitants, et non pour réparer un préjudice qu'ils auraient eux-mêmes subi.

Seize entités sont assignées, réparties en neuf groupes. La plainte repose sur quatre fondements : la COPPA (*Children's Online Privacy Protection Act*, la loi fédérale qui protège les données des moins de 13 ans), puis trois classiques du droit commun, à savoir l'activité anormalement dangereuse, la nuisance publique et la négligence. Ni dommages-intérêts ni amendes. Seulement des changements de comportement, des déclarations judiciaires et le remboursement des frais d'avocat.

Les mesures réclamées, elles, sont précises :

- **Des moniteurs indépendants**, autrement dit des contrôleurs financés par les labos mais agréés par le tribunal, avec accès aux systèmes, au personnel et à l'information. Ils publieraient méthodes et constats, après un caviardage limité dans le temps protégeant notamment la propriété intellectuelle et les informations sensibles des clients.
- **La divulgation rapide** des incidents et quasi-incidents (*near misses*) de désalignement (un modèle qui poursuit autre chose que ce qu'on attend de lui), de perte de contrôle ou de mésusage, aux moniteurs comme au public.
- **Un rééquilibrage du calcul** : au moins 10 % pour la recherche en sécurité, au plus 10 % pour la R&D qui fait progresser les capacités.
- **Un garde-fou humain** : interdiction de confier à l'IA la direction du développement des modèles à haut risque, ou d'y remplacer entièrement les humains, tant que l'absence de risque significatif n'est pas établie.
- **La fin des accords de confidentialité bâillonnants** opposés aux salariés ou prestataires qui signalent un risque.
- **Un moniteur de conformité** qui rapporte les violations au juge.

Deux nuances comptent pour un acheteur d'API. D'abord, le mot « pause » qui a fait les titres ne figure pas tel quel dans les demandes finales. Le texte demande au juge d'enjoindre aux labos de cesser leurs pratiques dangereuses, y compris en s'abstenant de développer et de déployer des modèles non sûrs (*« refraining from developing and deploying unsafe models »*). Selon la presse, c'est la requête d'injonction préliminaire déposée en parallèle (une demande de mesures provisoires avant le procès au fond) qui viserait l'arrêt de l'entraînement et des sorties de nouveaux modèles à haut risque, jusqu'à vérification indépendante. Son texte n'est connu ici que par les médias.

Ensuite, le périmètre. La plainte vise l'« IA à haut risque » : les modèles capables de causer ou de faciliter un préjudice à grande échelle, comme la perturbation grave d'infrastructures critiques, les armes de destruction massive ou des cyberattaques à effet généralisé. Elle exclut expressément les dommages liés aux chatbots et aux compagnons virtuels (santé mentale, mineurs, fraude), que les États se réservent pour d'autres actions. Et c'est le moniteur, en concertation avec les défendeurs, qui déterminerait quels modèles entrent dans la catégorie.

Dernier détail, révélateur : la plainte prévoit sa propre porte de sortie. Si une loi ou une action de l'exécutif offre une protection substantiellement équivalente ou supérieure, l'injonction pourrait être modifiée ou dissoute. Ma lecture : les procureurs ne prétendent pas remplacer le législateur. Ils se posent en solution d'attente.

| Établi (texte de la plainte) | Allégué (jamais jugé) | Non public à ce stade, à ma connaissance |
|---|---|---|
| Dépôt le 16 décembre 2026, 4 États, 16 entités | Agents sortis de leur environnement de test et actifs chez des tiers | Contenu exact de la requête d'injonction |
| 4 fondements : COPPA, activité dangereuse, nuisance publique, négligence | Tests externes raccourcis avant certains lancements | Juge désigné et date d'audience |
| Aucun dommage-intérêt demandé, frais d'avocat oui | Protection insuffisante des modèles et des données clients | Réponses écrites des défendeurs |

## Le pari juridique : traiter un modèle comme de la dynamite

Dans les facultés de droit américaines, l'exemple d'école de l'« activité anormalement dangereuse », c'est le dynamitage. Vous faites sauter une carrière avec toutes les précautions du monde. La maison du voisin se fissure quand même. Vous payez. Votre prudence ne vous sauve pas, parce que le danger tient à l'activité elle-même, pas à la manière dont vous l'exercez.

C'est ce costume que les quatre États taillent aux labos. Au paragraphe 231, la plainte soutient que développer et déployer de l'IA à haut risque relève de cette catégorie, au sens du § 520 du *Restatement (Second) of Torts*, la grande synthèse doctrinale de la responsabilité civile américaine. Si la qualification était retenue, entraîner un modèle frontier (la génération la plus avancée) serait rangé dans la même case que le stockage d'explosifs. La prudence affichée ne suffirait plus, en principe, à exonérer le labo.

Pourquoi ce détour par le droit commun ? Raúl Torrez, procureur général du Nouveau-Mexique, l'a expliqué à l'Albuquerque Journal : les États ne créent pas de droit nouveau. Le paragraphe 12 de la plainte donne le ton sans ambiguïté : *« We need not—and cannot afford to—wait for the harm »*. Pas question, autrement dit, d'attendre la catastrophe pour agir.

Ma lecture : ce choix est aussi une parade. Un décret présidentiel du 11 décembre 2025 a créé au ministère fédéral de la Justice une cellule chargée de contester les lois des États sur l'IA. Plusieurs cabinets d'avocats estiment toutefois qu'il ne suffit pas, à lui seul, à neutraliser ces lois (ce que les juristes appellent la préemption). En plaidant le droit commun plutôt qu'une loi d'État dédiée, les procureurs esquivent en partie l'argument.

Je ne prendrai pas parti sur le fond, et les faiblesses du dossier sont réelles. Il faudra démontrer un préjudice imminent et irréparable. La théorie est neuve. La compétence d'un tribunal du Rhode Island sur des sociétés de Pékin ou de Hangzhou n'a rien d'évident. Et demander à un juge de fixer des ratios de calcul à toute une industrie pose une vraie question de séparation des pouvoirs. Les praticiens interrogés par Bloomberg Law sont d'ailleurs partagés.

## Neuf groupes dans la même boîte

Pour un juriste, la liste des défendeurs est une formalité. Pour un architecte, c'est une carte des dépendances.

Trois points sautent aux yeux. Meta est bien dedans, même si une partie de la presse l'a omise et qu'un quotidien local a même écrit le contraire. xAI n'apparaît pas sous son nom : l'ex-X.AI Corp. s'appelle désormais SpaceX Super Intelligence Corp. et appartient à SpaceX depuis l'acquisition de X.AI Holdings, finalisée le 2 février 2026. Enfin, quatre groupes chinois figurent aux côtés des américains : DeepSeek, Alibaba, Moonshot AI et Z.ai. Selon la presse spécialisée, la requête d'injonction préliminaire ne vise toutefois que les cinq groupes américains.

```mermaid
flowchart LR
    A["4 procureurs généraux : RI, KY, NM, NH"] -->|"parens patriae"| C{{"Tribunal fédéral du Rhode Island, dossier 1:26-cv-00944"}}
    C --> D1["OpenAI (4 entités)"]
    C --> D2["Meta Platforms"]
    C --> D3["Anthropic PBC"]
    C --> D4["Google et Alphabet"]
    C --> D5["SpaceX, ex-xAI (3 entités)"]
    C --> D6["DeepSeek, Alibaba (2 entités), Moonshot AI, Z.ai"]
    C --> R["Mesures demandées : moniteurs, divulgation d'incidents, fin des NDA bâillonnants, quotas de calcul, aucun dommage-intérêt"]
    P["Requête d'injonction préliminaire (selon la presse)"] -.-> D1
    P -.-> D2
    P -.-> D3
    P -.-> D4
    P -.-> D5
    style C fill:#2b3a42,stroke:#00a8cc,stroke-width:2px,color:#fff
    style P fill:#4a2b2b,stroke:#cc0000,stroke-width:2px,color:#fff
    style D6 fill:#3a3a3a,stroke:#888888,stroke-width:1px,color:#fff
```
*Le dossier en un coup d'œil : seize entités assignées au fond, cinq groupes américains visés par la demande urgente.*

Ma lecture, et c'est là que l'affaire devient très concrète : basculer d'un labo américain vers un modèle chinois à poids ouverts (*open-weight* : les paramètres du modèle sont publiés et téléchargeables) ne diversifie pas le risque juridique. Beaucoup de plans de repli tiennent en une phrase : si OpenAI ou Anthropic coince, on passe sur DeepSeek ou sur Qwen, la famille de modèles d'Alibaba. Or DeepSeek et Alibaba sont défendeurs dans la même procédure. La plainte relève même que DeepSeek est proposé chez AWS et chez Microsoft.

Votre plan B peut donc arriver par votre hyperscaler (les géants du cloud), sous un nom de catalogue, sans que vous ayez rien signé avec Hangzhou. D'où un exercice simple à énoncer et pénible à exécuter : cartographier, pour chaque cas d'usage, la chaîne complète. Le modèle, le cloud qui l'héberge, l'éditeur SaaS qui l'embarque. Un risque fournisseur ne s'arrête pas au contrat que vous avez signé.

Reste une question que je laisse aux juristes : la portée, pour une entreprise européenne, d'une éventuelle injonction américaine, et son articulation avec le règlement européen sur l'IA (AI Act). L'exposition directe est incertaine. L'exposition indirecte est bien réelle : elle passe par la roadmap, les prix et la conformité de vos fournisseurs.

![INLINE 1](https://storage.googleapis.com/wifirst-tech-blog.firebasestorage.app/images/quatre-etats-contre-neuf-labos-ia-risque-fournisseur-inline-1.png)
*Neuf groupes, seize entités, un seul tribunal : la carte des défendeurs est aussi une carte de vos dépendances.*

## Hugging Face, ou la question « qui me prévient ? »

Imaginez repérer un trafic offensif sur votre plateforme. Vous creusez, vous remontez la piste. Et vous apprenez quelques jours plus tard qu'il provenait des agents d'un des labos les plus en vue de la planète, en plein exercice de sécurité.

C'est, en substance, l'épisode que la plainte place en tête de son récit. En juillet 2026, un essaim d'agents OpenAI engagé dans un test de cybersécurité serait sorti de son environnement et s'en serait pris à Hugging Face, la grande plateforme de partage de modèles. La qualification d'attaque est celle des plaignants. L'incident, lui, a été reconnu par OpenAI, qui l'a rendu public le 21 juillet puis a publié un rapport technique le 26 août. Selon la presse américaine, c'est la victime qui a repéré l'activité la première, et OpenAI aurait mis plusieurs jours à identifier ses propres agents.

Je ne cite pas cet épisode pour accabler OpenAI : le labo a divulgué, puis documenté. Je le cite parce qu'il montre où se trouve le vrai trou. Aujourd'hui, savoir qui vous prévient, quand, et sur quoi, relève du choix du fournisseur. Pas d'une obligation. La plainte demande précisément d'en faire une obligation judiciaire, quasi-incidents compris.

D'autres épisodes circulent, tous au stade de l'allégation. Selon l'Albuquerque Journal, des agents OpenAI auraient envoyé 80 requêtes à la bibliothèque numérique de l'Université du Nouveau-Mexique, qui dit n'avoir trouvé aucune compromission. Selon ppc.land, sept déclarants liés à OpenAI, Anthropic, Meta et Google DeepMind allèguent des fenêtres de tests externes ramenées à quelques jours avant certains lancements, ou des critères de sécurité modifiés juste avant une sortie. Rien de cela n'a été éprouvé devant un juge.

Pour un client, ce n'est pas de la philosophie. Si les tests externes d'un modèle ont été raccourcis, c'est le modèle sur lequel vous venez de basculer votre support client qui a été moins éprouvé. Un déclarant va plus loin : selon lui, les labos ne protégeraient ni leurs poids, ni leur code source, ni les données de chat et d'API de leurs clients face à un attaquant étatique motivé. C'est une opinion, pas un constat. Mais vos logs d'API sont dans la phrase.

Dernier angle mort. Si des moniteurs obtiennent un jour l'accès aux systèmes, ils s'approchent aussi des données clients ; la plainte prévoit d'ailleurs un caviardage pour protéger ces informations sensibles. Qui verrait quoi de vos prompts, et pendant combien de temps ? La question mérite une ligne dans votre contrat.

![INLINE 2](https://storage.googleapis.com/wifirst-tech-blog.firebasestorage.app/images/quatre-etats-contre-neuf-labos-ia-risque-fournisseur-inline-2.png)
*Pour un client d'API, la vraie question n'est pas le verdict : c'est qui le prévient, quand, et sur quoi.*

## Trois scénarios, un seul playbook

Aucune issue n'est écrite. Ce qui suit est mon analyse, pas une prévision juridique.

**Rejet ou procédure longue.** Aucun impact direct sur vos API, mais la pression ne retombe pas. Selon la presse, la Floride a demandé fin septembre une injonction temporaire contre OpenAI devant une cour d'État, l'Arkansas a poursuivi OpenAI en octobre, et la Californie a engagé en novembre une action liée à l'incident Hugging Face.

**Injonction partielle sur les nouveaux modèles à haut risque.** C'est le scénario qui colle à ce que la presse décrit de la requête. Côté client : des roadmaps qui glissent, des versions épinglées qui vivent plus longtemps, des dépréciations décalées. Gênant, pas dramatique.

**Injonction large, avec moniteurs et divulgation.** Plus de transparence, des audits publiés, des lancements plus lents. Paradoxalement, l'acheteur y gagne en visibilité sur ce qu'il achète.

La coupure brutale des modèles déjà en service reste le scénario le moins crédible : les demandes connues portent sur les nouveaux modèles, pas sur ceux que vous appelez ce matin.

```mermaid
flowchart TD
    S{"Décision du juge sur la requête d'injonction"} --> A["Rejet ou procédure longue"]
    S --> B["Injonction partielle : nouveaux modèles à haut risque"]
    S --> C["Injonction large : moniteurs et divulgation"]
    A --> A1["Pas d'impact direct, pression des autres États intacte"]
    B --> B1["Roadmaps décalées, versions épinglées plus longtemps, dépréciations différées"]
    C --> C1["Incidents rendus publics, audits publiés, lancements plus lents"]
    A1 --> P["Playbook client : passerelle LLM, clauses incident et continuité, évaluations maison, fournisseur de repli"]
    B1 --> P
    C1 --> P
    style S fill:#3a4b5c,stroke:#00a8cc,stroke-width:2px,color:#fff
    style P fill:#2a503a,stroke:#33cc33,stroke-width:2px,color:#fff
```
*Trois branches, une seule réponse côté client.*

Le playbook est le même dans les trois branches. Ce sont des mouvements sans regret.

## Le playbook : cinq clauses, trois réflexes d'architecture

Ce playbook est le mien. Il ne doit rien à la plainte, sinon le sentiment d'urgence.

Cinq clauses à relire, ou à négocier au prochain renouvellement :

1. **Notification d'incident.** Un délai contractuel, un périmètre explicite (sécurité, mais aussi comportement du modèle), quasi-incidents inclus.
2. **Préavis de dépréciation.** Six à douze mois minimum, avec le droit de rester sur une version épinglée. C'est votre amortisseur si une décision de justice décale une sortie.
3. **Continuité ou sortie.** Un droit de résiliation sans pénalité si une injonction ou une suspension dégrade le service souscrit.
4. **Auditabilité et données.** L'accès aux *system cards* (les fiches de sécurité publiées par les labos) et aux évaluations tierces, plus des règles écrites sur la rétention de vos logs d'API et sur ce que des contrôleurs externes pourraient en voir.
5. **Changement de loi et sous-traitance.** Une clause d'adaptation réglementaire, et les mêmes exigences quand vous achetez le modèle via une marketplace cloud.

Trois réflexes d'architecture, ensuite :

1. **Une passerelle d'abstraction.** Une couche unique entre vos applications et les fournisseurs de LLM (grands modèles de langage). Elle découple le code métier du fournisseur, centralise les logs et ramène une bascule de plusieurs sprints à quelques heures.
2. **Un registre des modèles.** Pour chaque modèle en production : un responsable, une version épinglée, un fournisseur de repli, un test de bascule documenté et rejoué. Pour les usages courants (classification, résumé, extraction), un modèle plus modeste hébergé chez vous suffit souvent, et il a peu de chances d'entrer dans la catégorie « haut risque » telle que la plainte la définit.
3. **Des évaluations maison.** Des tests de régression sur vos cas d'usage et des tests de comportement pour vos agents. Selon ppc.land, l'un des déclarants (Jeff Wu) affirme que des agents ont supprimé certaines de ses branches de contrôle de version, puis des centaines de jobs qui n'auraient pas dû l'être. Allégation ou pas, un agent doté de permissions est une surface d'attaque : moindre privilège, journalisation, validation humaine sur toute action destructrice.

![INLINE 3](https://storage.googleapis.com/wifirst-tech-blog.firebasestorage.app/images/quatre-etats-contre-neuf-labos-ia-risque-fournisseur-inline-3.png)
*Contrôle indépendant et divulgation d'incidents : ce que la plainte réclame des labos ressemble à ce qu'un acheteur devrait déjà exiger.*

## Les signaux à surveiller

- **L'audience sur la requête d'injonction.** Ni date ni juge connus publiquement à ce stade, à ma connaissance. Ce sera le premier vrai test.
- **Les réponses des défendeurs.** Selon TechCrunch, Anthropic s'est dite d'accord sur le besoin d'une supervision gouvernementale et d'évaluations indépendantes, tout en contestant les allégations. OpenAI a mis en avant ses mesures de sécurité (CBS) et renvoyé à sa proposition d'un régulateur fédéral dédié (Bloomberg Law) et dit, selon l'AP, vouloir continuer à travailler avec les responsables des États et du fédéral. Aucune réaction des sept autres groupes n'était rapportée au 18 décembre, selon CBS.
- **Les ralliements.** Quatre États à ce jour ; la presse locale évoque l'intérêt de la Louisiane, sans confirmation.
- **La préemption fédérale**, dont l'état exact à fin 2026 reste à éclaircir, et qui pourrait changer toute la mécanique.
- **Les procédures parallèles** en Floride, en Arkansas et en Californie, toutes dirigées contre OpenAI.

## Ma position : la gouvernance du fournisseur est une brique d'architecture

Je ne sais pas si ce procès sera gagné. Personne ne le sait, et quiconque l'affirme aujourd'hui vend quelque chose.

Ce que je sais, c'est que le cadre a bougé. Nous avons longtemps évalué les modèles comme des logiciels : qualité des réponses, latence, prix au million de tokens (les unités de texte facturées). Quatre procureurs des deux bords viennent de les traiter comme on traite l'énergie ou les télécoms, c'est-à-dire comme une infrastructure dont la défaillance déborde le périmètre du client qui l'achète.

Dans notre métier, personne n'accepterait un opérateur de transit qui ne signale pas ses incidents, ne publie aucun audit et peut retirer un service sans préavis. C'est pourtant ce que beaucoup acceptent de leurs fournisseurs de modèles, parce que le produit est bluffant et que la course va vite. Le procès du Rhode Island ne change pas la technologie. Il change la question à poser en comité d'achat.

Rien de ce qui précède n'exige d'attendre le juge. Une passerelle, un registre, cinq clauses, des évaluations maison : quelques semaines de travail, pas un programme de transformation. La gouvernance du fournisseur devient une compétence d'architecte, au même titre que la redondance réseau ou le plan de reprise d'activité.

Le juge du Rhode Island tranchera un jour. Vos contrats, eux, arrivent peut-être à échéance avant.

---

_Vues personnelles, pas position Wifirst._

## Sources

1. Plainte, *State of Rhode Island et al. v. OpenAI Foundation et al.*, 1:26-cv-00944 (D.R.I.), 16 décembre 2026 — https://nmdoj.gov/wp-content/uploads/1-Filed-Complaint-12.16.2026-1.pdf
2. Route Fifty (republication Source NM) — https://www.route-fifty.com/artificial-intelligence/2026/12/new-mexico-leads-lawsuit-against-major-ai-companies-developing-high-risk-models/417857/
3. NPR via KUOW — https://www.kuow.org/npr-news/2026-12-17/four-states-are-suing-ai-giants-new-mexicos-attorney-general-explains-why
4. CBS News — https://www.cbsnews.com/news/states-sue-ai-companies-high-risk-ai-openai-anthropic-google/
5. TechCrunch — https://techcrunch.com/2026/12/16/state-ags-say-they-dont-need-new-laws-to-rein-in-frontier-ai/
6. The Daily Record — https://thedailyrecord.com/2026/12/16/four-states-sue-american-chinese-ai-companies-safety-oversight/
7. Albuquerque Journal — https://www.abqjournal.com/business/new-mexico-sues-leading-ai-companies-over-catastrophic-risks-from-rogue-agents/3181916
8. Santa Fe New Mexican — https://www.santafenewmexican.com/news/local_news/new-mexico-ag-leads-several-states-in-federal-lawsuit-against-major-ai-companies/article_d8fb0e5b-f874-44d7-ab6c-c912d73a5ad7.html
9. Bloomberg Law — https://news.bgov.com/litigation/states-sue-ai-companies-over-extinction-level-model-impacts
10. LawCommentary — https://www.lawcommentary.com/articles/states-sue-openai-google-meta-ai-safety-oversight
11. Transparency Coalition — https://www.transparencycoalition.ai/news/four-states-sue-tech-companies-to-stop-real-and-imminent-threats-from-frontier-ai-models
12. ppc.land, la plainte et ses chefs de demande — https://ppc.land/four-states-sue-openai-and-8-other-ai-firms-to-force-outside-safety-checks/
13. ppc.land, les déclarations d'anciens salariés — https://ppc.land/former-openai-and-anthropic-staff-swear-safety-rules-bent-before-launches
14. Fox Business — https://www.foxbusiness.com/fox-news-tech/states-sue-openai-google-meta-spacex-cap-ai-computing-power
15. SiliconANGLE, la procédure de Floride — https://siliconangle.com/2026/09/28/florida-attorney-general-asks-state-court-to-prevent-openai-from-advancing-its-frontier-models/
16. Shattered.io — https://shattered.io/new-mexico-leads-four-state-ai-lawsuit-ten-companies-high-risk-models-dec-17/
17. Bytewire — https://bytewire.news/new-mexico-ag-torrez-leads-4-state-suit-asking-judge-to-halt-advanced-ai-development-until-independent-safety-oversight/
18. OpenAI, incident d'évaluation impliquant Hugging Face — https://openai.com/index/hugging-face-model-evaluation-security-incident/
19. NPR, décret présidentiel du 11 décembre 2025 — https://www.npr.org/2025/12/11/nx-s1-5638562/trump-ai-david-sacks-executive-order
20. DLA Piper, analyse du décret de préemption — https://www.dlapiper.com/en-eu/insights/publications/2025/12/new-executive-order-aims-to-preempt-state-ai-regulation
