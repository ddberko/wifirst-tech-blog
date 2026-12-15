## Dix-huit mois de savoir-faire, et un contrat muet

Imaginez dix-huit mois passés à apprendre à un assistant IA comment on dépanne le Wi-Fi d'un hôtel de 300 chambres un samedi soir. Quel équipement relancer en premier, quel lien vérifier, quel gérant prévenir, quelle fausse alerte ignorer. Puis le fournisseur augmente ses prix, ou se fait distancer par un concurrent. Vous voulez partir. Qu'est-ce qui part avec vous ?

Le 7 décembre, OpenAI, Microsoft, NVIDIA et Notion ont publié une lettre ouverte, « Interoperable Context », qui plaide pour qu'une entreprise puisse passer d'un agent IA à un autre sans perdre le travail accumulé. La question concerne directement les DSI et les opérateurs B2B qui confient déjà des tâches d'exploitation à des agents, souvent chez plusieurs fournisseurs à la fois. Retail, hôtellerie, résidences étudiantes : des milliers de sites à superviser. Et le calendrier n'est pas neutre. Dans 28 jours, le 12 janvier 2027, le règlement européen sur les données (Data Act) interdira les frais facturés pour quitter un fournisseur cloud.

J'ai lu la lettre. Elle ne contient ni schéma, ni calendrier, ni gouvernance, ni licence. Elle laisse elle-même hors du champ portable ce qui a le plus de valeur : les mémoires des agents. C'est un signal d'intention, utile, mais ce n'est pas un standard. Ma position tient en une phrase : la portabilité de vos agents ne se présume pas, elle se signe.

## Ce que contient la page, et ce qu'elle tait

Commençons par ce que la page contient, parce que c'est vite fait. Quatre logos : OpenAI, Notion, Microsoft, NVIDIA. Aucun nom de personne, aucune date de signature. La rubrique censée recenser les entreprises qui soutiennent l'initiative est vide. La seule date affichée est une mention de dernière mise à jour au 7 décembre 2026 ; la presse date le lancement du même jour.

Les engagements tiennent en trois verbes. Adopter et étendre les standards qui existent déjà. En développer ensemble là où il n'y en a pas. Appeler le reste de l'écosystème à investir. Un groupe de travail est ouvert à qui envoie un e-mail, sans règles de fonctionnement publiées.

Passons à ce que la page ne contient pas. Pas de spécification technique, pas de calendrier, pas de mécanisme d'application : OfficeChai dresse le même constat. Pas de licence, pas de clause de propriété intellectuelle. Aucune mention de la Linux Foundation ni de l'Agentic AI Foundation (AAIF), qui héberge pourtant trois des quatre formats cités. Forklog résume sobrement l'enjeu : ce que l'utilisateur pourra réellement emporter dépendra de la façon dont chaque produit implémente ces formats.

Deux absents se remarquent. Anthropic, qui a créé MCP (Model Context Protocol, le protocole qui branche un agent sur des outils et des données) ainsi qu'Agent Skills. Et Google. Tous deux figuraient parmi les membres Platinum annoncés à la création de l'AAIF. La lettre n'explique pas leur absence, et je ne vais pas lui inventer une raison. Je constate seulement qu'elle n'engage que ses quatre signataires, et que le créateur de deux des quatre formats qu'elle cite n'en fait pas partie.

Larry Dignan, analyste chez Constellation Research, a la formule juste : « every great standard starts with a press release ». Tout grand standard commence par un communiqué. La réciproque, hélas, ne tient pas.

## Les recettes voyagent, le tour de main reste en cuisine

Pour saisir ce que la lettre rend portable, pensez à un restaurant qui change de chef. Les recettes écrites passent d'une cuisine à l'autre sans difficulté : ce sont des fiches, tout cuisinier compétent peut les suivre. Le règlement affiché au mur aussi. Mais ce que l'ancien chef a appris en dix ans part avec lui. La table 12 veut toujours sa viande saignante, le four de gauche chauffe trop : ce savoir-là n'est écrit nulle part.

La lettre trace exactement cette ligne. Côté portable, elle vise trois usages : une base de connaissances partagée par plusieurs agents ; des plugins, skills et instructions réutilisés d'un outil à l'autre ; des documents créés par un agent et repris par un autre. Ce sont les recettes. Côté privé, elle écrit noir sur blanc que peuvent le rester les « conversation histories, memories, personalization, and other internal states ». Les fournisseurs peuvent aussi protéger les informations sur leurs modèles et leurs systèmes, et la lettre précise que tout n'a pas vocation à être interopérable. C'est le tour de main.

```mermaid
flowchart LR
    A["Agent du fournisseur A"]
    B["Agent du fournisseur B"]
    subgraph PORT["Portable : visé par la lettre"]
        S1["Skills : SKILL.md et ressources"]
        S2["Instructions : AGENTS.md"]
        S3["Plugins : plugin.json"]
        S4["Outils : configuration des serveurs MCP"]
        S5["Base de connaissances et documents produits"]
    end
    subgraph PRIV["Peut rester privé : exclu par la lettre"]
        R1["Historiques de conversation"]
        R2["Mémoires"]
        R3["Personnalisation"]
        R4["États internes"]
    end
    A -->|"export"| PORT
    PORT -->|"import"| B
    A -.->|"reste chez A"| PRIV
    style PORT fill:#16343a,stroke:#00a8cc,color:#fff
    style PRIV fill:#3a2b16,stroke:#cc8800,color:#fff
```
*Le périmètre de la lettre : ce que vise la portabilité, et ce que chaque fournisseur peut garder pour lui.*

Le détail qui fâche se trouve ailleurs. Selon TNW, Ivan Zhao, le patron de Notion, a expliqué à Bloomberg que le groupe s'intéresse « specifically things like skills, memories, the plugins ». Des mémoires, donc. TNW relève l'écart : le texte signé laisse au contraire chaque fournisseur libre de les garder. Entre une déclaration orale rapportée et un texte publié, je tranche pour le texte. C'est lui que votre juriste lira le jour où vous voudrez partir.

Pourquoi c'est central ? Un skill, c'est une procédure empaquetée qu'un agent sait exécuter, décrite dans un fichier SKILL.md accompagné de ses ressources. Une recette, en somme, que l'on peut réécrire si besoin. Une mémoire, c'est la somme de ce que l'agent a déduit de vos incidents, de vos préférences, de vos exceptions. Ça, on ne le reconstruit pas en une semaine. Neil Shah, de Counterpoint, le dit à CIO : sans la mémoire apprise, on repart de zéro.

![INLINE 1](https://storage.googleapis.com/wifirst-tech-blog.firebasestorage.app/images/interoperable-context-quatre-logos-zero-schema-inline-1.png)
*Les fiches voyagent d'un fournisseur à l'autre ; la mémoire accumulée reste derrière la vitre.*

## Quatre formats, deux gouvernances, aucune fédération

La lettre ne crée aucun format. Elle en nomme quatre qui existent déjà. Encore faut-il savoir qui les tient.

Trois d'entre eux vivent à l'AAIF, fondation dédiée aux agents créée au sein de la Linux Foundation et annoncée le 9 décembre 2025. MCP et AGENTS.md, le fichier d'instructions apporté par OpenAI, en étaient des projets fondateurs, aux côtés de goose (Block). Agent Skills, donné par Anthropic, l'a rejointe le 22 octobre 2026, ce qui portait à dix le nombre de projets hébergés. Anthropic annonce pour ce format des mainteneurs à titre individuel venus d'Anthropic, de Google, d'OpenAI et d'ailleurs, une feuille de route versionnée et un processus de proposition formel.

Le quatrième, Agent Plugins, joue dans une autre cour. Sa version 1.0, publiée le 6 août 2026, est gouvernée par un comité technique (Technical Steering Committee) de cinq organisations : Amazon, Cursor, Microsoft, OpenAI et Vercel. VS Code, Cursor, GitHub Copilot et OpenAI Codex l'ont pris en charge au lancement. L'AAIF précise elle-même que ce n'est pas l'un de ses projets, et qu'il n'a pas demandé à le devenir. La lettre, elle, ne fédère rien. Elle cite.

```mermaid
flowchart TB
    L["Lettre Interoperable Context : 4 signataires, aucune gouvernance publiée"]
    subgraph AAIF["AAIF, au sein de la Linux Foundation"]
        M["MCP : Anthropic, projet fondateur, déc. 2025"]
        G["AGENTS.md : OpenAI, projet fondateur, déc. 2025"]
        K["Agent Skills : don d'Anthropic, oct. 2026"]
    end
    subgraph TSC["Comité technique indépendant : Amazon, Cursor, Microsoft, OpenAI, Vercel"]
        P["Agent Plugins 1.0 : août 2026"]
    end
    L -.->|"cite"| M
    L -.->|"cite"| G
    L -.->|"cite"| K
    L -.->|"cite"| P
    P -->|"empaquette"| M
    P -->|"empaquette"| K
```
*Quatre formats, deux régimes de gouvernance : la lettre les cite sans les relier formellement.*

Le vrai enseignement vient d'Agent Plugins 1.0, parce que c'est la couche la plus standardisée du lot. Elle ne rend portables que deux types de composants : des Agent Skills et des serveurs MCP, déclarés dans un manifeste plugin.json, avec des règles de validation et d'isolation des pannes. Agents, commandes, hooks (des déclencheurs qui exécutent du code à un moment donné), règles et extensions d'interface restent hors du périmètre. Chaque client peut ajouter ses propres extensions dans un espace de noms réservé.

Surtout, trois sujets sont explicitement laissés à chaque client. La distribution : registres, installation, mises à jour. L'exécution : permissions, approbations, bac à sable. La confiance : identité de l'éditeur, provenance, signatures, politique. Autrement dit, le format voyage, le comportement non. Le même plugin peut s'installer chez deux fournisseurs et s'y comporter différemment, avec d'autres garde-fous et d'autres validations humaines.

AGENTS.md pousse la logique plus loin. C'est du Markdown ordinaire, et son site le revendique : « no required schema or fields ». Le fichier le plus proche du code édité prime, et une consigne explicite donnée dans la conversation l'emporte. Le site affiche plus de 60 000 projets open source qui en contiennent un. Chiffre auto-déclaré, sans méthode publiée, et qui mesure une adoption, pas une portabilité : deux agents peuvent lire le même fichier et en tirer deux comportements.

![INLINE 2](https://storage.googleapis.com/wifirst-tech-blog.firebasestorage.app/images/interoperable-context-quatre-logos-zero-schema-inline-2.png)
*Une lettre sans fondations, deux plateformes de gouvernance distinctes, et tout en bas l'exploitation qui paie l'écart.*

## Les analystes ont vu la mémoire, moins les extensions

Les analystes interrogés par CIO le 8 décembre sont sceptiques, avec des nuances utiles. Anand Joshi (JP Data) redoute des fonctions premium adossées à des métadonnées qui ne fonctionnent qu'avec les modèles du fournisseur. Lian Jye Su (Omdia) estime que tout se jouera sur l'adoption par les autres grands développeurs et les clouds, et que les différences de représentation des données restent un obstacle. Sumit Agarwal (Gartner) rappelle que la plupart des agents d'entreprise tournent aujourd'hui dans une seule plateforme. Pour lui, un format commun ne suffira pas s'il ne transporte pas aussi l'origine des données et les contrôles d'accès.

Dignan, de son côté, convoque Apache Iceberg, le format ouvert de tables analytiques : il a fallu que les clients insistent pour que les éditeurs jouent le jeu. Les couches de contexte, ajoute-t-il, sont des douves commerciales. Il a raison.

Ce qu'ils soulignent moins, c'est le piège des extensions. Joshi s'en approche sans le nommer. Agent Plugins autorise officiellement des extensions propres à chaque client, et AGENTS.md n'impose aucun schéma. Rien n'empêche donc un fournisseur de livrer un skill estampillé standard qui ne fonctionne qu'avec son hook maison, sa commande propriétaire, son format de mémoire. Le verrouillage ne viendra pas du format. Il viendra de ce qu'on greffe dessus.

## Dans un centre de supervision, la mémoire est l'actif

Transposons chez un opérateur. Un NOC (Network Operations Center, le centre de supervision réseau) qui suit des milliers de sites hôteliers, commerciaux ou étudiants peut, demain, faire tourner des agents de deux ou trois fournisseurs. L'un trie les alertes, l'autre rédige les tickets, un troisième produit l'analyse post-incident.

Dans ce paysage, les skills sont vos runbooks (procédures d'exploitation) : diagnostiquer un portail captif, vérifier un lien d'accès, relancer un contrôleur Wi-Fi. AGENTS.md porte les conventions de vos dépôts d'infrastructure : nommage, outils autorisés, ce qu'on ne touche jamais en production. Ces deux couches-là, vous pouvez les écrire, les versionner dans Git et les garder chez vous. C'est la partie facile.

La partie difficile, c'est ce qu'un agent aura appris après un an d'incidents. Que tel site subit une coupure électrique planifiée chaque premier mardi du mois. Que tel switch remonte chaque matin une alarme sans conséquence. Que tel client veut être appelé, pas écrit. Au sens de la lettre, c'est de la mémoire, de la personnalisation, de l'état interne. Donc, par défaut, ça reste chez le fournisseur, sauf si votre contrat dit autre chose.

Voilà l'inversion à voir. La valeur d'un agent d'exploitation glisse des recettes vers le tour de main. Et le tour de main, c'est précisément la zone que la lettre laisse au fournisseur.

## Huit clauses à écrire avant de signer

La sécurité de ces agents, qui autorise quoi et à chaque saut, je l'ai traitée ici en novembre. La question du jour est différente : qui possède quoi le jour du départ. Ce qui suit relève de mon analyse, pas d'un standard publié ni d'un avis juridique. Ce sont les clauses que je mettrais sur la table d'un appel d'offres d'agents.

1. **Inventaire des artefacts portables.** Nommément : fichiers SKILL.md et leurs ressources, AGENTS.md, manifestes de plugins, configuration des serveurs MCP, bases de connaissances, documents générés. Ce qui n'est pas listé ne partira pas.
2. **Format et version épinglés.** Une référence nommée (telle version d'Agent Skills, Agent Plugins 1.0, telle révision de MCP), un préavis pour toute rupture, et l'interdiction de rendre un artefact dépendant d'une extension propriétaire sans équivalent exportable.
3. **Export.** Machine-lisible, sans frais, dans un délai chiffré, métadonnées et configurations comprises.
4. **Mémoire et états appris.** Une classification explicite : donnée client ou propriété du fournisseur. Ensuite, un droit d'export ou de purge, un certificat de suppression et l'interdiction d'entraîner des modèles sur vos incidents. À défaut, un prix de sortie écrit noir sur blanc.
5. **Extensions spécifiques.** Hooks, commandes, espaces de noms : liste déclarée, usage en production soumis à votre approbation, plan de sortie pour chacune.
6. **Preuve d'exécution.** Pour chaque action de l'agent, la version du skill ou du plugin utilisée, dans un journal exportable. Puisqu'Agent Plugins laisse provenance et signatures à chaque client, c'est au contrat de les exiger.
7. **Réversibilité testée.** Un exercice annuel : rejouer vos skills chez un second fournisseur et mesurer la part qui s'exécute sans modification. La métrique reste à définir, aucune donnée publique n'existe aujourd'hui. C'est pourtant la seule qui dise la vérité.
8. **Aucune conformité à une lettre.** Refusez « conforme à Interoperable Context » comme engagement. La lettre n'a ni texte normatif ni mécanisme d'application : la clause ne vous protégerait de rien.

Pour la clause d'export, un levier réglementaire existe, à manier avec prudence. Le chapitre VI du Data Act (règlement UE 2023/2854) encadre le changement de fournisseur de services de traitement de données, SaaS compris selon les cas. Il fixe un préavis contractuel de deux mois maximum et une transition de trente jours calendaires, extensible à sept mois si elle est techniquement irréalisable. À partir du 12 janvier 2027, les frais de changement sont interdits, transfert sortant des données compris ; jusque-là, ils sont limités au coût réel. Configurations, réglages de sécurité, droits d'accès et de contrôle figurent parmi les actifs numériques concernés.

Trois réserves, et elles pèsent. D'abord, les données exportables excluent ce que le fournisseur protège au titre de la propriété intellectuelle ou du secret des affaires : c'est exactement là qu'il tentera de ranger vos mémoires. Ensuite, les services dont la majorité des fonctions principales a été développée sur mesure pour un client échappent à une partie des obligations, notamment à l'interdiction des frais de changement, ce qui mérite examen pour un agent d'exploitation taillé pour vous. Enfin, la qualification d'une plateforme d'agents comme service de traitement de données reste à établir, et l'effet éventuel du paquet Digital Omnibus sur ce chapitre est à vérifier. Faites valider par votre juridique, et servez-vous du texte comme d'une base de négociation, pas comme d'un droit acquis.

![INLINE 3](https://storage.googleapis.com/wifirst-tech-blog.firebasestorage.app/images/interoperable-context-quatre-logos-zero-schema-inline-3.png)
*L'export se négocie avant la signature, pas le jour du départ.*

## Lire la lettre comme un signal, signer comme si elle n'existait pas

Dans les télécoms, nous connaissons la chanson. La portabilité du numéro mobile n'est pas née d'une lettre d'intention des opérateurs. Elle est née d'une obligation, assortie d'une procédure et d'un délai. Celle des agents suivra le même chemin : poussée par les clients, comme Iceberg avant elle, ou imposée par le régulateur.

Je ne boude pas la lettre pour autant. Que quatre acteurs de ce poids écrivent que le client doit pouvoir changer d'outil sans perdre son contexte, c'est un point d'appui en négociation, et il faut s'en servir. Mais rien dans ce texte n'est opposable à un fournisseur. Rien.

Quatre signaux à surveiller dans les prochains mois. La première publication du groupe de travail : un schéma, un calendrier, des règles de gouvernance, ou rien. Les premiers signataires au-delà des quatre. La position d'Anthropic, dont la lettre cite deux formats, et celle de Google. Et le 12 janvier 2027, qui dira si le Data Act s'invite dans les contrats d'agents.

D'ici là, la règle est simple. Les recettes, écrivez-les et versionnez-les chez vous. Le tour de main, mettez-le au contrat.

---

_Vues personnelles, pas position Wifirst._

## Sources

1. [Lettre « Interoperable Context »](https://interoperable-context.org/letter) — OpenAI, Microsoft, NVIDIA, Notion, dernière mise à jour le 7 décembre 2026 (version française : https://interoperable-context.org/fr/letter)
2. [Linux Foundation, création de l'Agentic AI Foundation](https://www.linuxfoundation.org/press/linux-foundation-announces-the-formation-of-the-agentic-ai-foundation) — communiqué, 9 décembre 2025
3. [Linux Foundation, quatre nouveaux projets AAIF dont Agent Skills](https://www.linuxfoundation.org/press/agentic-ai-foundation-announces-four-new-projects-agent-skills-open-responses-openenv-and-opensandbox) — communiqué, 22 octobre 2026
4. [AAIF, « From skills and tools to portable agent plugins »](https://aaif.io/blog/from-skills-and-tools-to-portable-agent-plugins) — 6 août 2026
5. [Anthropic, don d'Agent Skills à l'Agentic AI Foundation](https://www.anthropic.com/news/donating-agent-skills-to-the-agentic-ai-foundation) — 22 octobre 2026
6. [agents.md](https://agents.md/) — site de référence du format AGENTS.md, consulté le 15 décembre 2026
7. [The Next Web, lettre Interoperable Context et mémoires des agents](https://thenextweb.com/news/interoperable-context-letter-ai-agent-memories-private) — Ana Maria Constantin, 7 décembre 2026
8. [CIO, OpenAI, Microsoft, NVIDIA push standards to let enterprises switch AI agents more easily](https://cio.com/article/4257901/openai-microsoft-nvidia-push-standards-to-let-enterprises-switch-ai-agents-more-easily.html) — Prasanth Aby Thomas, 8 décembre 2026
9. [Constellation Research, Interoperable context sounds great, vendors will balk](https://www.constellationr.com/insights/news/interoperable-context-sounds-great-vendors-will-balk) — Larry Dignan, 8 décembre 2026
10. [Forklog, OpenAI, Microsoft, NVIDIA and Notion back common formats for AI agents](https://forklog.com/hub/en/ai/openai-microsoft-nvidia-and-notion-back-common-formats-for-ai-agents/) — 8 décembre 2026
11. [OfficeChai, appel à un contexte interopérable entre agents IA](https://officechai.com/ai/openai-microsoft-nvidia-notion-call-for-interoperable-context-across-ai-agents/) — 8 décembre 2026
12. [Pebblous, analyse de la lettre Interoperable Context](https://blog.pebblous.ai/blog/interoperable-context-letter-agent-memory/en/) — blog d'analyse
13. [The Next Web, Agent Plugins 1.0](https://thenextweb.com/news/openai-agent-plugins-open-standard-skills-mcp) — 6 août 2026
14. Data Act, règles de changement de fournisseur : [Pinsent Masons](https://www.pinsentmasons.com/out-law/guides/switching-porting-rules-eu-data-act) ; [Latham & Watkins](https://www.lw.com/en/insights/2025/08/EU-Data-Act-Significant-New-Switching-Requirements-Due-to-Take-Effect-for-Data-Processing-Services) — août 2025 (texte officiel sur EUR-Lex)
15. [Data Act, article 31 (régime des services sur mesure)](https://www.springlex.eu/en/packages/data-act/data-act-regulation/article-31/) — texte consolidé
