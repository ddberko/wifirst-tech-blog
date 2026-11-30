## Un rapport signé par une autorité, et pourtant pas un certificat

Imaginez la scène dans quelques mois. Un éditeur d'agents IA pose sur la table de votre comité d'achat un rapport signé par une autorité publique européenne, qui atteste que son produit a passé une période sous supervision réglementaire. La tentation sera forte d'y voir un certificat. Ce n'en est pas un.

Ce document porte un nom : le rapport de sortie (exit report) d'un bac à sable réglementaire IA. Un bac à sable, c'est un cadre dans lequel une entreprise expérimente un système d'intelligence artificielle sous l'œil d'un régulateur. Les règles communes de ces dispositifs, fixées par le règlement d'exécution 2026/2487 de la Commission européenne, entrent en vigueur demain, 1er décembre 2026.

Qui est concerné ? Les fournisseurs d'IA, qui vont candidater. Mais surtout, à mon sens, ceux qui achètent : DSI, directions achats, opérateurs qui déploient des IA conçues par d'autres dans des hôtels, des magasins, des résidences étudiantes ou des sièges sociaux. Ce sont eux qui recevront ces rapports en annexe des réponses à appel d'offres.

Et le calendrier presse. Les obligations du règlement européen sur l'IA (l'AI Act) pour les systèmes à haut risque de son Annexe III s'appliqueront le 2 décembre 2027. D'ici là, les premiers rapports de sortie devraient circuler au moment précis où les contrats d'IA se négocient.

Ma position tient en une phrase : un rapport de sortie est une preuve d'effort, jamais une preuve de conformité.

## Du dossier au rapport signé : une mécanique enfin écrite

Commençons par ce que le texte fixe, parce qu'il fixe beaucoup. Le règlement d'exécution (UE) 2026/2487 a été adopté par la Commission le 10 novembre 2026, sur la base de l'article 58(1) de l'AI Act, et publié au Journal officiel le lendemain. Le Comité européen de l'intelligence artificielle (Comité IA) et le Contrôleur européen de la protection des données (CEPD, avis du 6 mars 2026) ont rendu leur avis en amont.

Directement applicable dans les vingt-sept États membres, sans transposition, il entre en vigueur le vingtième jour suivant sa publication. Le texte n'écrit pas de date : c'est le calcul qui donne le 1er décembre 2026, sans date d'application distincte.

Sa portée est large. Il couvre tous les bacs créés au titre de l'article 57 de l'AI Act : nationaux, régionaux ou locaux, conjoints entre plusieurs États, celui du CEPD, et le nouveau bac de niveau Union confié au Bureau de l'IA de la Commission (AI Office).

Le parcours tient en cinq étapes, et chacune a désormais ses règles.

1. **Candidature.** Elle est déposée par un fournisseur ou un futur fournisseur, éventuellement en partenariat avec des déployeurs (art. 3(2)(a)). Le système doit être soit pas encore commercialisé, soit déjà sur le marché mais en cours de modification substantielle, soit en train de devenir haut risque parce qu'on a changé sa destination (art. 3(2)(b)).
2. **Sélection.** L'autorité décide au plus tard trois mois après le dépôt du dossier complet ou la date limite de l'appel, avec un droit de recours (art. 3(7)).
3. **Plan de bac à sable.** C'est le contrat de l'expérimentation (art. 5(2)) : calendrier et date de fin estimée, objectifs, rôles, obligations supervisées, traitement des données personnelles, garde-fous de gestion des risques et procédure de gestion des incidents graves « lorsque cela est jugé nécessaire et approprié », plan de test en conditions réelles le cas échéant. Il ne se modifie que d'un commun accord (art. 5(4)).
4. **Participation.** Aucune durée maximale : elle est proportionnée à la capacité de l'autorité, au périmètre et à la complexité du projet (art. 4(4)). Prolongation possible, si les deux parties sont d'accord et qu'elle est justifiée, jusqu'à 30 jours calendaires avant la fin prévue ; suspension possible en cas de violation du plan, de risques significatifs non atténuables ou à la demande motivée du participant (art. 8).
5. **Sortie.** L'autorité rédige et signe un rapport de sortie, remis au plus tard 45 jours ouvrés après la fin de la participation (art. 6(5)). Il recense au minimum les principaux enjeux réglementaires et leur résolution, les outils, benchmarks ou mesures testés, le registre des incidents graves le cas échéant, et les bonnes pratiques identifiées (art. 6(3)).

```mermaid
flowchart LR
    A["Candidature fournisseur<br/>art. 3"] --> B["Sélection<br/>décision sous 3 mois"]
    B --> C["Plan de bac à sable<br/>art. 5<br/>tests à négocier"]
    C --> D["Participation<br/>durée sans maximum<br/>prolongation jusqu'à J-30"]
    D --> E["Écrit de preuve + rapport de sortie<br/>art. 6<br/>au plus tard 45 jours ouvrés"]
    E --> F["Pris en compte par autorités<br/>et organismes notifiés<br/>sans présomption de conformité"]
    C -. plan suivi de bonne foi .-> G["Pas d'amende AI Act<br/>art. 57(12) AI Act"]
    D -. dommage à un tiers .-> H["Responsabilité maintenue<br/>art. 57(12) AI Act"]
```
*Le parcours d'un projet de bac à sable : les étapes et les délais sont harmonisés, la responsabilité envers les tiers reste à la charge du participant.*

Côté coûts, le texte favorise les petits. Les PME, start-up comprises, sont prioritaires et ne paient ni le conseil, ni l'orientation, ni la supervision, hors coûts exceptionnels annoncés avant le démarrage (art. 2(3)). Les autres peuvent se voir facturer le coût complet, selon un barème publié à l'ouverture de l'appel (art. 2(4)).

Rien à redire sur cette mécanique. Elle est lisible, rythmée par des délais, harmonisée par des modèles communs. C'est sur ce qu'elle ne fait pas que tout se joue.

![INLINE 1](https://storage.googleapis.com/wifirst-tech-blog.firebasestorage.app/images/reglement-2026-2487-bac-a-sable-ia-piece-de-dossier-inline-1.png)
*Cinq étapes balisées, de la candidature au rapport signé : la procédure est harmonisée, le contenu des tests ne l'est pas.*

## Un parapluie à trous

Pour comprendre ce que vaut un rapport de sortie, pensez au carnet d'entretien d'une voiture d'occasion. Les tampons du garage prouvent que des révisions ont eu lieu, à telle date, sur tels points. Ils rassurent, et c'est légitime. Mais un carnet bien tamponné ne remplace pas le contrôle technique. Il ne dit rien des freins si personne ne les a regardés. Et il ne transfère pas au garagiste la responsabilité du prochain accident.

Le rapport de sortie, c'est ce carnet. Le texte le dit sans détour : ni l'écrit de preuve (art. 6(2)), ni le rapport de sortie (art. 6(5)) n'ont le même statut ou le même effet juridique qu'une déclaration de conformité au sens de l'article 47 de l'AI Act. Le considérant 20 enfonce le clou : sortir d'un bac à sable *does not grant presumption of conformity*. Aucune présomption de conformité, donc.

Que vaut-il, alors ? L'article 57(7) de l'AI Act permet au fournisseur d'utiliser cette documentation pour démontrer sa conformité, lors de l'évaluation de conformité ou face à la surveillance du marché. Elle est prise en compte positivement pour accélérer la procédure, *to a reasonable extent* : dans une mesure raisonnable. L'article 6(9) du règlement d'exécution ajoute que les autorités de surveillance et les organismes notifiés de tout État membre la reconnaissent comme documentation des activités menées, de leurs résultats et des enseignements tirés. Une pièce de dossier, en somme. Utile, accélératrice, reconnue partout. Mais une pièce, pas un verdict.

Côté responsabilité, le tableau est encore plus net. L'article 2(6) du règlement rappelle que les participants restent responsables du respect du droit de l'Union applicable. L'article 57(12) de l'AI Act, que la révision de juillet 2026 (dite Omnibus IA) n'a pas modifié, va plus loin : il maintient leur responsabilité, au titre du droit de l'Union et du droit national, pour tout dommage causé à des tiers du fait de l'expérimentation. Quant à l'assurance, le règlement d'exécution n'en impose aucune. Le mot n'y figure pas.

Ce que le bac offre vraiment tient en une exemption, et elle est conditionnelle. Pas d'amende administrative au titre de l'AI Act si le participant respecte le plan et les conditions de sa participation, et suit de bonne foi les orientations de l'autorité. Pour les autres législations, RGPD en tête, l'exemption n'existe que si les autorités compétentes correspondantes ont été activement impliquées dans la supervision et ont donné des orientations.

Voilà le parapluie. Il protège des amendes AI Act, sous condition. Il protège des amendes RGPD seulement si l'autorité de protection des données s'est activement impliquée. Il ne protège jamais d'une action en réparation intentée par un tiers.

Un détail de rédaction mérite l'attention des juristes. Dans l'article 57(12), la phrase sur la responsabilité vise *providers and prospective providers*. Celle qui accorde l'exemption d'amendes ne vise que *the prospective providers*, les futurs fournisseurs. Pour un système déjà sur le marché, entré dans le bac au titre d'une modification substantielle, le texte ne dit pas clairement si l'exemption joue. Je n'en tire pas de conclusion. Je note seulement que la zone grise existe, et qu'elle se dissipera au premier contentieux ou à la première orientation officielle.

La Cloud Security Alliance a titré sa note d'analyse du 12 novembre « Sandboxes Without Safe Harbor ». La formule est celle d'un analyste, pas du législateur. Elle résume pourtant assez fidèlement l'équilibre que le texte organise.

![INLINE 2](https://storage.googleapis.com/wifirst-tech-blog.firebasestorage.app/images/reglement-2026-2487-bac-a-sable-ia-piece-de-dossier-inline-2.png)
*Le bac à sable protège des amendes AI Act sous conditions, pas des dommages causés aux tiers : une couverture partielle, à lire comme telle.*

## Les tests de sécurité se négocient, ils ne sont pas imposés

Prenez un agent IA de supervision réseau, hypothétique mais réaliste. Il lit les tickets, consulte les journaux, peut redémarrer un équipement. Un champ de ticket rédigé par un tiers malveillant, une consigne cachée dans un e-mail, et l'agent exécute une action que personne ne lui a demandée. C'est le scénario de l'injection de prompt (prompt injection) et du détournement d'outils. À mes yeux, c'est le premier risque opérationnel des agents autonomes. Cherchez-le dans le règlement 2026/2487 : il n'y est pas.

La recherche dans le texte est sans appel. Le règlement d'exécution ne contient aucune occurrence de « adversarial », « prompt », « robustness », « cybersecurity », « red team » ou « injection ». L'AI Act lui-même ignore l'expression « prompt injection ». Son article 15(5), consacré à la cybersécurité des systèmes à haut risque, cite l'empoisonnement des données et des modèles, les exemples adversariaux ou contournements de modèle, les attaques contre la confidentialité et les défauts de modèle. C'est un socle. Ce n'est pas un catalogue de tests.

Les autres accroches restent générales. L'article 58(2)(i) de l'AI Act demande que les bacs facilitent les outils de test de précision, de robustesse et de cybersécurité. L'article 4(3) du règlement d'exécution prévoit que les outils et benchmarks issus des bacs puissent être partagés sur une plateforme de la Commission. Condition : une pertinence avérée (*proven relevance*), confirmée par la Commission après consultation du Comité IA. Un référentiel commun pourrait donc émerger avec le temps. Il n'existe pas aujourd'hui.

Conséquence pratique : le plan de bac à sable n'impose aucun test adversarial. Tout se joue dans la négociation entre le fournisseur et l'autorité. Et comme le rapport de sortie recense les outils, benchmarks ou mesures *testés*, un risque absent du plan sera, logiquement, absent du rapport. Un rapport muet sur l'injection de prompt ne dit pas que l'agent y résiste. Il dit que personne ne l'a inscrit au programme.

Je ne reproche pas ce silence au texte. Un règlement d'exécution n'est pas une norme de test, et une liste d'attaques figée en 2026 serait périmée en 2028. Mais ce choix déplace la charge de la vérification vers l'acheteur. C'est à lui de poser la question.

## Vingt-sept guichets, un seul passeport

Deuxième angle mort, plus structurel. Un fournisseur n'est pas tenu de candidater dans l'État membre où il est établi : le dernier alinéa de l'article 3(2) le dit en toutes lettres. L'article 58(2)(g) de l'AI Act prévoit que la participation à un bac d'un État membre est reconnue mutuellement et uniformément, avec les mêmes effets juridiques dans toute l'Union. Et l'article 6(9) du règlement d'exécution fait reconnaître le rapport par les autorités de surveillance et organismes notifiés de tout État membre.

Le texte n'ignore pas le risque de fragmentation. Les modèles et orientations du Comité IA sont obligatoires (art. 3(5), 5(5) et 6(4)), et le considérant 13 n'autorise les adaptations que si elles sont strictement nécessaires et dûment justifiées. Mais chaque autorité garde des marges réelles. Elle peut ajouter des critères de sélection raisonnables, proportionnés et dûment justifiés (considérant 14). Elle peut prioriser des secteurs (art. 3(4)). La durée n'a pas de plafond. Et aucun catalogue de tests n'encadre le tout.

Mettez ces pièces bout à bout. Le fournisseur choisit son guichet, la rigueur du plan dépend en partie du guichet, et le rapport vaut la même chose partout. J'en déduis un risque d'hétérogénéité de rigueur entre autorités, avec une incitation naturelle à frapper à la porte où le plan sera le moins exigeant. C'est une inférence tirée du texte, pas un fait établi. Aucune donnée publique ne permet aujourd'hui de comparer les pratiques des autorités, et les bacs nationaux ont jusqu'au 2 août 2027 pour être opérationnels.

Pour l'acheteur, la conséquence est simple. L'État membre émetteur et la rigueur du plan deviennent des critères d'achat, au même titre que le prix ou le SLA (Service Level Agreement, l'engagement de niveau de service).

![INLINE 3](https://storage.googleapis.com/wifirst-tech-blog.firebasestorage.app/images/reglement-2026-2487-bac-a-sable-ia-piece-de-dossier-inline-3.png)
*Deux portes, deux niveaux d'exigence, un même rapport reconnu partout : la bonne question devient « par quel guichet êtes-vous passé ? ».*

## Six questions à poser avant de signer

Un opérateur comme Wifirst est d'abord déployeur : il intègre des IA conçues par d'autres, agents de supervision ou assistants d'exploitation, plutôt qu'il n'en fournit. Le bac à sable est un instrument de fournisseur. Notre métier, c'est de savoir le lire. Voici la grille que je recommande pour tout rapport de sortie joint à une offre.

1. **Qui a signé, où, quand ?** L'autorité, l'État membre, les dates de début et de fin. Pas pour juger un pays, mais pour savoir quels critères de sélection et quelle durée s'appliquaient.
2. **Que disait le plan ?** Demandez le périmètre signé, au moins sa partie non confidentielle : obligations supervisées, tests en conditions réelles prévus ou non. Le rapport résume, le plan engage.
3. **Quels tests adversariaux ont été planifiés, puis réalisés ?** Injection de prompt, détournement d'outils, empoisonnement de données. Si la réponse est « aucun », vous savez exactement ce que le rapport ne couvre pas.
4. **Que contient le registre des incidents graves ?** L'article 6(3) le prévoit le cas échéant. Vérifiez aussi que le plan comportait une procédure d'incident : sans elle, un registre vide ne prouve pas grand-chose.
5. **La version testée est-elle celle qu'on vous livre ?** Le texte fait d'une modification substantielle un motif d'entrée dans un bac (art. 3(2)(b)). J'en déduis, à titre d'interprétation, qu'un système substantiellement modifié depuis sa sortie ne bénéficie plus pleinement de la portée du rapport.
6. **Qui paie si ça casse ?** La responsabilité envers les tiers reste au participant (art. 57(12) de l'AI Act). Pour un opérateur, la participation de son fournisseur à un bac ne réduit en rien sa propre exposition contractuelle vis-à-vis de ses clients. Garanties, indemnisation, assurance, droit d'audit du plan et du rapport : tout cela se négocie au contrat, pas au bac à sable.

Deux points concernent l'opérateur lui-même. D'abord, la frontière entre déployeur et fournisseur est plus fine qu'on ne le croit. L'article 25(1)(c) de l'AI Act traite comme fournisseur le déployeur qui modifie la destination d'un système non classé haut risque, modèle d'IA à usage général compris, au point de le rendre haut risque. C'est le cas visé par l'article 3(2)(b)(3) du règlement d'exécution. À ma lecture, un déployeur ne peut candidater seul que s'il devient fournisseur, par exemple de cette façon : l'article 3(2)(a) ne vise que fournisseurs, futurs fournisseurs ou mandataires, les déployeurs n'y figurant qu'en partenaires.

À l'inverse, je ne présume pas qu'un agent de supervision réseau soit haut risque. L'Annexe III, point 2, vise les systèmes destinés à servir de composants de sécurité dans la gestion et l'exploitation d'infrastructures numériques critiques. Un agent qui assiste l'exploitation d'un Wi-Fi managé n'y entre pas automatiquement. C'est une analyse à valider juridiquement, et surtout à documenter avant le 2 décembre 2027.

Ensuite, la confidentialité, pour le jour où un opérateur participerait à un bac aux côtés d'un fournisseur partenaire. Le participant identifie les informations confidentielles du plan « au mieux de ses capacités » (art. 5(3)). Sans marquage dans le plan ou avant la fin du projet, l'information est présumée communicable, et l'autorité peut publier les constats et enseignements non confidentiels sans l'accord du participant (art. 6(8)). Seule la publication du rapport complet exige l'accord explicite des deux parties (art. 6(7)). Marquez tôt, et explicitement.

## Le calendrier : 2027 se négocie maintenant

Le règlement d'exécution s'inscrit dans un calendrier qui a bougé cet été. L'Omnibus IA, règlement (UE) 2026/1744 du 8 juillet 2026, en vigueur depuis le 27 juillet, a repoussé d'un an l'échéance des bacs nationaux : 2 août 2027 au lieu du 2 août 2026. Il a créé le bac de niveau Union du Bureau de l'IA, avec un accès prioritaire pour les PME et les petites entreprises de taille intermédiaire. Et il a fixé les obligations haut risque au 2 décembre 2027 pour l'Annexe III, au 2 août 2028 pour l'Annexe I.

Une précision qui compte : le 2 août 2027 est une date limite, pas une date d'ouverture. Rien n'interdit à un État d'ouvrir son bac plus tôt. Le considérant 6 du règlement 2026/2487 encourage même des projets pilotes avant la désignation des autorités.

```mermaid
flowchart TD
    T1["27 juillet 2026<br/>Omnibus IA 2026/1744 en vigueur<br/>(date calculée)"] --> T2["11 novembre 2026<br/>Publication du règlement 2026/2487"]
    T2 --> T3["1er décembre 2026<br/>Entrée en vigueur du 2026/2487<br/>(20e jour, date calculée)"]
    T3 --> T4["2 août 2027<br/>Au plus tard : un bac national<br/>opérationnel par État membre"]
    T4 --> T5["2 décembre 2027<br/>Obligations haut risque<br/>Annexe III"]
    T5 --> T6["2 août 2028<br/>Obligations haut risque<br/>Annexe I"]
```
*Les échéances clés. Les dates d'entrée en vigueur sont calculées à partir des dates de publication au Journal officiel.*

La lecture stratégique est claire. C'est dans cette fenêtre que les premiers rapports de sortie devraient apparaître dans les dossiers commerciaux, avant que les obligations haut risque ne s'appliquent. C'est aussi la période où se signent les contrats pluriannuels d'IA. Ce qui ne sera pas exigé au contrat en 2027 sera difficile à rajouter en 2028.

## Exigez le plan, pas seulement le rapport

Le règlement 2026/2487 est un bon texte de procédure. Il donne aux fournisseurs un parcours lisible, des délais encadrés, des modèles communs et une reconnaissance dans toute l'Union. Pour les PME, la gratuité de la supervision est un vrai levier d'accès.

Mais il faut le lire pour ce qu'il est : une voie d'accès à la conformité, pas une protection. Le participant reste responsable des dommages aux tiers. Le rapport de sortie n'emporte aucune présomption de conformité. Et sa valeur dépend entièrement de ce que le plan a réellement testé, ce qu'aucun catalogue commun ne fixe aujourd'hui.

Pour l'acheteur d'IA, la conclusion opérationnelle tient en une ligne : un rapport de sortie se lit comme une preuve d'effort, jamais comme une preuve de conformité. Le jour où un fournisseur vous tend son rapport, demandez-lui le plan. S'il refuse de vous en montrer la partie non confidentielle, vous avez votre réponse.

_Vues personnelles, pas position Wifirst._

## Sources

1. Règlement d'exécution (UE) 2026/2487 de la Commission du 10 novembre 2026 relatif aux bacs à sable réglementaires de l'IA, JO du 11.11.2026 : https://eur-lex.europa.eu/eli/reg_impl/2026/2487/oj (texte lisible : https://publications.europa.eu/resource/celex/32026R2487)
2. Règlement (UE) 2026/1744 « Digital Omnibus on AI » du 8 juillet 2026, JO du 24.7.2026 : https://publications.europa.eu/resource/celex/32026R1744
3. Règlement (UE) 2024/1689 (AI Act), texte du Journal officiel : https://eur-lex.europa.eu/eli/reg/2024/1689/oj
4. Commission européenne, AI Act Service Desk, article 57 (version consolidée, consultée le 30 novembre 2026) : https://ai-act-service-desk.ec.europa.eu/en/ai-act/article-57
5. Cloud Security Alliance Labs, « Sandboxes Without Safe Harbor: EU AI Sandbox Rules and Security Testing », 12 novembre 2026 : https://labs.cloudsecurityalliance.org/research/csa-research-note-eu-ai-regulatory-sandbox-rules-20261112-cs/
6. Praxikon, « The rules of the AI regulatory sandbox: Article 58 AI Act and Implementing Regulation (EU) 2026/2487 », 19 novembre 2026 : https://www.praxikon.com/en/posts/ai-regulatory-sandbox-rules-article-58-ai-act-implementing-regulation-2026-2487
7. CEPD, commentaires formels du 6 mars 2026 sur le projet de règlement relatif aux bacs à sable réglementaires de l'IA : https://www.edps.europa.eu/data-protection/our-work/publications/formal-comments/2026-03-06-edps-commission-regulation-regards-operation-and-supervision-ai-regulatory-sandboxes_en
