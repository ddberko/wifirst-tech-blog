## « Du code a été copié » : remplissez donc votre registre des risques

Entre le 24 et le 25 décembre, pendant que la plupart des équipes fêtaient Noël, quelqu'un est entré dans un environnement de test de Google et en est ressorti avec du code de Gemini 4. Quatre jours plus tard, Google l'a reconnu dans un court billet. Le même jour, sa maison mère Alphabet signait une déclaration destinée au gendarme boursier américain (la SEC), réservée aux incidents cyber jugés « matériels » pour un investisseur.

Faites l'exercice. Vous dirigez le SI d'une chaîne hôtelière, d'un réseau de magasins ou de résidences étudiantes, et votre assistant de support client s'appuie sur Gemini. Ouvrez le registre des risques et écrivez : « du code a été copié ». Probabilité ? Impact ? Action ?

Impossible de remplir la ligne. Non par manque de compétence : l'information ne permet pas de trancher. Le code d'un service web, les « poids » qui constituent le modèle lui-même, les filtres qui l'empêchent de déraper : trois réponses possibles, trois gravités sans commune mesure.

Voilà le vrai sujet. Pas l'attaque, dont on ignore presque tout, mais ce qu'elle révèle : tant que votre contrat n'oblige pas le fournisseur à nommer la classe d'actif touchée, et tant que vous ne tenez pas vos propres contrôles, votre évaluation du risque dépend de ce qu'il choisit de dire. L'IA est devenue une dépendance d'infrastructure. Contractualisons-la comme telle.

## Ce que Google dit, et tout ce qu'il ne dit pas

Dans son [billet du 29 décembre](https://blog.google/innovation-and-ai/technology/safety-security/unauthorized-exfiltration-testing-environment/), signé Heather Adkins et Chris Betz, Google décrit une intrusion dans un environnement de test cloud autonome hébergeant des modèles Gemini. L'attaquant « exploited a vulnerability involving an employee credential » et a obtenu « copies of code from versions of two widely available AI models » : Gemini 4 Hydrogen et Gemini 4 Carbon. La [model card de Carbon](https://deepmind.google/models/model-cards/gemini-4-carbon/) liste en effet une diffusion via l'application Gemini, l'API, AI Studio, Gemini for business, Antigravity, AI Mode et le programme Fairwind.

Le reste tient en deux colonnes.

| Ce que Google affirme | Ce qui reste non communiqué |
|---|---|
| Intrusion les 24 et 25 décembre | Nature exacte du « code » |
| Vulnérabilité liée à l'identifiant d'un employé | La vulnérabilité, les privilèges de l'identifiant |
| Copies de code de Hydrogen et Carbon | Volume emporté |
| Aucun signe d'altération des modèles ni d'implication interne | Poids : ni confirmés, ni exclus |
| Aucun signe d'accès aux données clients, utilisateurs ou d'entraînement | Durée de présence, date de détection |
| Accès bloqué, aucune indication d'accès à d'autres modèles, forces de l'ordre saisies | Identité de l'attaquant |
| Déclaration 8-K au titre de l'Item 1.05 | Pourquoi l'incident est « matériel » |

Une ligne mérite qu'on s'y arrête. L'absence de signe d'accès aux données d'entraînement ne dit rien des poids. Les données, c'est ce que le modèle a lu ; les poids, ce sont les milliards de paramètres où il a condensé ce qu'il en a retenu. Le modèle lui-même, en somme.

Le [formulaire 8-K](https://www.sec.gov/Archives/edgar/data/0001652044/000165204426000091/goog-20261224.htm), signé par Kent Walker, relève de l'Item 1.05, la rubrique « Material Cybersecurity Incidents ». Il reprend la description du billet, sans chiffrer ni décrire d'impact matériel, et sans mentionner les poids. Le 30 décembre, Google a refusé d'expliquer à [CNBC](https://www.cnbc.com/2026/12/30/google-says-the-gemini-hack-was-material-it-hasnt-said-why.html) le choix de cette rubrique, comme de dire si les poids avaient été pris.

Deux lectures sont donc à proscrire. « Matériel » ne signifie pas « poids volés » : rien ne l'établit. Et le silence sur les poids ne vaut ni démenti ni aveu.

Les experts cités par [Al Jazeera](https://aljazeera.com/economy/2026/12/30/google-says-hackers-stole-code-from-gemini-ai-models) butent sur la même question. Helen Toner demande si les poids ont été volés. Bill Howe, de l'University of Washington, juge que « the 'code' itself is probably not all that special » et veut savoir quoi, et combien. C'est la bonne question.

## Cinq actifs, cinq risques sans commune mesure

Imaginez un transporteur de fonds qui vous annonce qu'on a copié « des documents » dans son centre de formation. Le logiciel des tournées ? Vous guettez les failles. Les consignes des convoyeurs ? Vous craignez les manipulations. Le manuel des alarmes ? Vous renforcez les vôtres. Une réplique complète d'un fourgon, à désosser au garage alarme débranchée ? Vous changez de catégorie de risque. Vos adresses et horaires de passage ? C'est une violation de données. « Des documents », en revanche, n'appelle aucune réaction précise.

Un modèle d'IA se découpe de la même façon, et les documents de Google le montrent.

En février 2025, Google DeepMind écrivait, dans la [mise à jour de son Frontier Safety Framework](https://deepmind.google/blog/updating-the-frontier-safety-framework/) (son cadre d'évaluation des capacités dangereuses), que l'accès aux poids « allows removal of most safeguards ». Qui détient les poids fait tourner le modèle où il veut, sans les garde-fous du fournisseur.

Le [rapport de sûreté de Carbon](https://deepmind-media.storage.googleapis.com/gemini/gemini_4_carbon_safety_report.pdf), publié en novembre, dit ce que valent ces garde-fous. Google y admet ne pas pouvoir exclure (« cannot rule out ») que le modèle, privé de ses protections hors modèle, atteigne deux niveaux critiques : Cyber Uplift niveau 1 et CBRN niveau 1 sur le volet information biologique (CBRN : chimique, biologique, radiologique, nucléaire). S'y ajoute un niveau suivi, « Stealth and Situational Awareness ». Avec ces protections en place, Google juge le risque résiduel acceptable.

Les deux moitiés de ce constat comptent. Ces protections (sections 2.2 et 3.3 du rapport) combinent des classifieurs qui filtrent entrées et sorties, des sondes qui observent l'activité interne du modèle et des règles de supervision pour les usages où l'IA agit seule. Ma lecture : d'après le document de Google lui-même, une partie de ce qui sépare « cannot rule out » de « risque acceptable » vit hors du modèle. La gravité d'une fuite dépend donc de la couche touchée.

D'où la grille que je propose (mon analyse, pas une taxonomie officielle ; la [note de la Cloud Security Alliance](https://labs.cloudsecurityalliance.org/research/csa-research-note-gemini-4-model-code-theft-frontier-lab-sec/) (CSA) esquisse une gradation voisine et recommande elle aussi que les contrats précisent la classe d'actif touchée) :

| Classe d'actif | Question pour le client | Réflexe |
|---|---|---|
| Code de service ou d'inférence | Failles exploitables contre le service hébergé ? | Surveillance, correctifs, journaux |
| Poids | Copie utilisable hors contrôle, garde-fous retirables ? | Réévaluer le risque fournisseur et la menace externe |
| Classifieurs de sûreté | Contournement facilité des protections hébergées ? | Durcir nos filtres, restreindre les usages sensibles |
| Prompts système (instructions cachées) et politiques | Injections et contournements mieux ciblés ? | Rejouer les tests adverses |
| Données client | Violation de données ? | Circuit RGPD habituel |

Insistons : personne, hors de Google, ne sait quelle ligne est concernée. Le scénario des classifieurs volés, évoqué par cette même note, reste une hypothèse d'analystes. Pas un fait.

![INLINE 1](https://storage.googleapis.com/wifirst-tech-blog.firebasestorage.app/images/vol-code-gemini-4-classe-actif-contrats-ia-inline-1.png)
*Cinq couches, cinq actifs : tant que le fournisseur ne dit pas laquelle a été touchée, le client raisonne dans le brouillard.*

## Votre contrat vous préviendrait-il ?

Chez Google Cloud, le [Data Processing Addendum](https://cloud.google.com/terms/data-processing-addendum) (DPA, l'avenant sur le traitement des données) définit un « Data Incident » comme une violation de la sécurité de Google affectant les Customer Data. Google doit alors notifier « promptly and without undue delay » (7.2.1), en décrivant la nature de l'incident, les « Customer resources impacted », les mesures prises et ses recommandations (7.2.2). Bonne clause. Pour les données. Notre analyse : telle que rédigée, elle ne couvre pas le vol de code d'un modèle sans donnée client.

Les [Service Specific Terms](https://cloud.google.com/terms/service-terms) ne comblent pas ce vide. Leur article 20(j) rend le client responsable de l'usage, du non-usage ou de la modification des filtres de sûreté mis à sa disposition, qui ne sont pas les classifieurs du rapport Carbon. Surtout, une recherche textuelle menée le 1er janvier 2027 n'a trouvé, dans les conditions publiques que nous avons lues, aucune clause de notification visant le code ou les poids d'un modèle.

Reste le réglementaire. Chaque texte qui impose de notifier a un destinataire, et c'est lui qu'il faut regarder.

```mermaid
flowchart LR
    I["Incident chez le fournisseur"] --> S["Investisseurs : 8-K Item 1.05"]
    I -.->|"si modèle à risque systémique et critères réunis"| A["Bureau de l'IA"]
    I -.->|"poids, avec décès ou blessure"| N["État de New York"]
    I -.->|"si données client"| C["Client : DPA"]
    I -.->|"NIS2, le cas échéant"| C
    I -.->|"actif du modèle sans donnée client"| Z["Client : rien de garanti"]
```

L'Item 1.05 de la SEC s'adresse à l'investisseur, et son [instruction 4](https://www.sec.gov/files/rules/final/2023/33-11216.pdf) dispense même des détails techniques sur la réponse et les systèmes dont la publication entraverait la réponse ou la remédiation.

En Europe, l'[article 55(1)(c) et (d) de l'AI Act](https://artificialintelligenceact.eu/article/55/) impose aux fournisseurs de modèles à risque systémique une cybersécurité adéquate et le signalement des incidents graves « without undue delay » au Bureau de l'IA, et aux autorités nationales le cas échéant. Si Gemini 4 relève de cette catégorie, ce que je n'ai pas vérifié, c'est le Bureau de l'IA qui serait informé. Pas vous.

Le code de bonne pratique des modèles d'IA à usage général (GPAI), dont Google est [signataire](https://digital-strategy.ec.europa.eu/en/policies/contents-code-gpai), va plus loin. Sa [mesure 9.3](https://code-of-practice.ai/?section=safety-security) prévoit un rapport initial sous cinq jours pour une atteinte cyber grave, « including the (self-)exfiltration of model weights and cyberattacks », à compter du moment où le fournisseur a connaissance de l'implication du modèle. Le glossaire vise les « weights or associated assets » ; le code de service n'est pas nommé. Google rattache-t-il l'incident à 9.3 ? A-t-il transmis un rapport ? On l'ignore.

NIS2, la directive sur la cybersécurité des entités essentielles et importantes, est le seul de ces textes qui regarde vers le client. Son [article 23(1)](https://www.nis-2-directive.com/NIS_2_Directive_Article_23.html) prévoit de notifier, « where appropriate », les destinataires des services en cas d'incident significatif susceptible d'en affecter la fourniture. Or Google assure que produits et opérations continuent normalement. Affirmer que l'article s'applique serait présomptueux ; affirmer le contraire aussi.

Outre-Atlantique, le [RAISE Act new-yorkais](https://www.nysenate.gov/legislation/bills/2025/S8828), en vigueur depuis le 1er janvier 2027 dans sa version amendée, vise d'abord l'accès, la modification ou l'exfiltration des poids d'un modèle de frontière ayant entraîné un décès ou des blessures. Délai : 72 heures, vers un service de l'État. La couverture de Google n'est pas vérifiée ici, et nous avions détaillé ce texte dans [un précédent billet](https://wifirst-tech-blog.web.app/post?slug=raise-act-horloge-72-heures-notification-incident-ia).

Faites le compte. L'investisseur est informé. Le régulateur européen le serait, si les conditions sont réunies. New York, dans un cas extrême. Le client, si ses données sont touchées, et peut-être au titre de NIS2. Pour un actif du modèle volé sans donnée client, aucun des textes lus ici ne lui garantit d'être prévenu.

## Touché, non touché, indéterminé : la clause qui manque

Les délais, nous les avons traités avec le RAISE Act ; la conservation des preuves, avec l'[intrusion Mistral Vibe](https://wifirst-tech-blog.web.app/post?slug=intrusion-mistral-vibe-horloge-des-preuves). Ici, la question est : quel actif ? Si personne n'est tenu de vous le dire, écrivez-le. Voici une rédaction de départ, à faire relire par vos juristes (ce n'est pas un avis juridique) :

> « Le Fournisseur notifie au Client, sous [24/72] h, tout accès ou copie non autorisés d'un actif du modèle utilisé, y compris hors production et sans donnée client. La notification indique pour chaque classe (code, poids, classifieurs de sûreté, prompts système, données) : touché, non touché, ou indéterminé, avec la date de mise à jour. »

Trois expressions portent la clause. « Hors production » neutralise l'argument de l'environnement de test. « Sans donnée client » sort la notification du seul périmètre RGPD. La liste des classes interdit le « du code » générique.

Mais la vraie valeur est dans le troisième état. Quelques jours après une intrusion, un fournisseur ne sait pas tout, et c'est normal. Exiger la certitude, c'est l'inciter au silence. Accepter « indéterminé », avec une date de relance, c'est obtenir tout de suite de quoi agir. La SEC impose déjà ce réflexe aux émetteurs : ce qui n'est pas encore déterminé doit être signalé, puis complété par amendement. Je demande la même chose pour le client.

Chaque réponse déclenche un réflexe distinct, incertitude comprise :

```mermaid
flowchart TD
    Q{"Quel actif est touché ?"}
    Q --> K["Code : surveiller le service et corriger"]
    Q --> W["Poids : réévaluer le risque fournisseur"]
    Q --> G["Classifieurs : durcir nos filtres"]
    Q --> P["Prompts système : rejouer les tests adverses"]
    Q --> D["Données client : circuit RGPD"]
    Q --> U["Indéterminé : pire cas raisonnable et date de relance"]
```

Ma prédiction, assumée comme telle : la déclaration par classe d'actif deviendra une ligne standard des appels d'offres IA, comme l'est devenu le SBOM (Software Bill of Materials, l'inventaire des composants d'un logiciel). Les fournisseurs qui la proposeront d'eux-mêmes prendront une longueur d'avance.

## Ne déléguez pas toute votre sûreté au fournisseur

Appliquons la leçon du rapport Carbon côté client. Si une partie de la sûreté du modèle vit hors du modèle, une partie de la vôtre peut vivre chez vous. Elle le doit.

Un opérateur qui sert hôtels, enseignes, entreprises et résidences étudiantes est client de modèles, pas gardien de poids. Sa question : qu'est-ce qui me protège, flux par flux ? Support client, assistant du centre de supervision réseau (NOC), agent de code, portail Wi-Fi invité : pour chacun, distinguez ce que fait le modèle, ce que font les protections du fournisseur et ce que font vos propres contrôles.

![INLINE 2](https://storage.googleapis.com/wifirst-tech-blog.firebasestorage.app/images/vol-code-gemini-4-classe-actif-contrats-ia-inline-2.png)
*Deux filtres que le client contrôle, avant et après le modèle distant : la sûreté ne se délègue jamais entièrement.*

Ces contrôles propres vivent dans une passerelle LLM, point de passage unique de tous les appels aux modèles. Un contrôle d'entrée y masque les données personnelles et repère les tentatives d'injection. Un contrôle de sortie vérifie la réponse avant qu'elle n'atteigne un client ou ne déclenche une action. Un modèle de repli s'y branche aussi.

```mermaid
flowchart LR
    App["Application"] --> Entree["Contrôle d'entrée, chez nous"]
    Entree --> GW["Passerelle LLM"]
    GW --> M["Modèle et protections du fournisseur"]
    M --> Sortie["Contrôle de sortie, chez nous"]
    Sortie --> App
    GW -.->|"bascule"| Alt["Modèle de repli"]
    Alt --> Sortie
```

L'intérêt saute aux yeux le jour où un fournisseur écrit « classifieurs : indéterminé ». Sans passerelle, vous attendez la fin de son enquête. Avec, vous resserrez vos filtres, restreignez les usages sensibles ou basculez vers le repli, à votre rythme. Et puisque l'article 20(j) vous rend déjà responsable de l'usage des filtres, autant posséder une défense qui ne dépend pas de ce que le fournisseur choisira de révéler.

## Chez vous aussi, le test vaut son artefact le plus précieux

Revenons au transporteur de fonds. Un centre de formation qui abrite la réplique exacte d'un fourgon blindé n'est plus un centre de formation. C'est un coffre mal gardé.

L'incident Google s'est produit dans un « environnement de test ». L'étiquette rassure ; elle ne protège rien. Chez un opérateur, un lab de préproduction peut contenir la configuration réelle d'un parc, des secrets d'authentification ou un extrait de données pour reproduire un bug. Et il est souvent moins surveillé que la production, justement parce qu'on le croit sans enjeu.

Voici cinq réflexes, repris et adaptés de la note de la CSA :

- classer tests, préproduction et labs selon l'artefact le plus précieux qu'ils contiennent, pas selon leur étiquette ;
- n'avoir aucune identité unique capable d'exporter ;
- imposer une authentification multifacteur (MFA) résistante au phishing ;
- accorder les accès juste-à-temps, pour une durée limitée ;
- alerter sur les sorties de données volumineuses, y compris les jours fériés.

Le dernier n'a rien d'anodin : l'intrusion chez Google a eu lieu les 24 et 25 décembre.

Le sujet dépasse Google. Selon [Euronews](https://www.euronews.com/2026/12/31/anthropic-blocks-attempted-cyberattack-following-google-ai-code-theft), Dario Amodei, patron d'Anthropic, a écrit sur X le 30 décembre : « We have avoided being compromised by this week's attacks ». Anthropic dit avoir bloqué des tentatives, sans exfiltration rapportée ; aucun lien avec l'attaque contre Google n'est établi. Amodei plaide surtout pour investir bien davantage dans la sécurité, « even if it slows down model development ». C'est reconnaître que la sécurité peut coûter de la vitesse. Nos labs méritent le même arbitrage.

![INLINE 3](https://storage.googleapis.com/wifirst-tech-blog.firebasestorage.app/images/vol-code-gemini-4-classe-actif-contrats-ia-inline-3.png)
*Un bac à sable qui abrite un artefact précieux derrière une porte fragile : l'étiquette « test » ne protège rien.*

## On n'achète plus une disponibilité, on achète un droit de savoir

Pendant vingt ans, nos contrats d'infrastructure ont mesuré une seule chose : est-ce que ça marche ? Disponibilité, temps de rétablissement, pénalités. Avec l'IA, la grille ne suffit plus. Un modèle peut répondre parfaitement pendant qu'un de ses actifs circule ailleurs. La disponibilité ne dit rien de l'exposition.

Je tranche : un contrat IA sans notification par classe d'actif est un contrat incomplet, quelle que soit la qualité du modèle. Lundi matin, trois actions :

1. **Demander le périmètre.** Si vous utilisez Gemini, écrivez à votre fournisseur ou intégrateur : quelles classes d'actifs de Hydrogen et Carbon sont touchées, non touchées, indéterminées ? La réponse, ou son absence, est déjà une information.
2. **Cartographier les flux dépendants.** Pour chaque usage d'un modèle hébergé, notez ce qui relève du modèle, du fournisseur et de vos propres contrôles. Les trous apparaîtront vite.
3. **Ajouter l'annexe « classes d'actifs » au prochain renouvellement.** Avec les trois états, et une date de relance obligatoire pour tout « indéterminé ».

À l'heure où vous lisez ces lignes, Google a peut-être précisé ce qui a été pris. Tant mieux. Mais quand l'information dépend de la bonne volonté d'un fournisseur plutôt que d'un engagement écrit, ce n'est pas de la gouvernance. C'est de la chance.

_Vues personnelles, pas position Wifirst._

## Sources

1. Google, billet officiel (29/12/2026) — https://blog.google/innovation-and-ai/technology/safety-security/unauthorized-exfiltration-testing-environment/
2. Alphabet, formulaire 8-K (29/12/2026) — https://www.sec.gov/Archives/edgar/data/0001652044/000165204426000091/goog-20261224.htm
3. Gemini 4 Carbon Safety & Security Report (11/2026) — https://deepmind-media.storage.googleapis.com/gemini/gemini_4_carbon_safety_report.pdf
4. Model card Gemini 4 Carbon (10/11/2026) — https://deepmind.google/models/model-cards/gemini-4-carbon/
5. Google DeepMind, Frontier Safety Framework (02/2025) — https://deepmind.google/blog/updating-the-frontier-safety-framework/
6. Google Cloud Data Processing Addendum (consulté le 01/01/2027) — https://cloud.google.com/terms/data-processing-addendum
7. Google Cloud Service Specific Terms (consulté le 01/01/2027) — https://cloud.google.com/terms/service-terms
8. Cloud Security Alliance, note de recherche (12/2026) — https://labs.cloudsecurityalliance.org/research/csa-research-note-gemini-4-model-code-theft-frontier-lab-sec/
9. CNBC (30/12/2026) — https://www.cnbc.com/2026/12/30/google-says-the-gemini-hack-was-material-it-hasnt-said-why.html et (29/12/2026) https://www.cnbc.com/2026/12/29/google-says-attacker-stole-code-of-gemini-ai-models-in-cyber-breach.html
10. The Record (29/12/2026) — https://therecord.media/google-gemini-cyberattack-ai
11. The Hacker News (29/12/2026) — https://thehackernews.com/2026/12/google-confirms-hackers-stole-gemini-4.html
12. Al Jazeera (30/12/2026) — https://aljazeera.com/economy/2026/12/30/google-says-hackers-stole-code-from-gemini-ai-models
13. AI Act, article 55 (miroir) — https://artificialintelligenceact.eu/article/55/
14. Code de bonne pratique GPAI, Sûreté et sécurité (miroir) — https://code-of-practice.ai/?section=safety-security
15. Commission européenne, signataires du code GPAI — https://digital-strategy.ec.europa.eu/en/policies/contents-code-gpai
16. NIS2, article 23 (miroir) — https://www.nis-2-directive.com/NIS_2_Directive_Article_23.html
17. SEC, Release 33-11216 (2023) — https://www.sec.gov/files/rules/final/2023/33-11216.pdf
18. New York Senate, S8828 (RAISE Act) — https://www.nysenate.gov/legislation/bills/2025/S8828
19. Euronews, Anthropic (31/12/2026) — https://www.euronews.com/2026/12/31/anthropic-blocks-attempted-cyberattack-following-google-ai-code-theft
