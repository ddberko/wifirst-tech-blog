## Le vrai coût d'un assistant qui se souvient

Lundi matin, un technicien de supervision pose une question simple à son assistant IA : pourquoi trois hôtels d'une même chaîne perdent-ils leurs clients Wi-Fi à chaque vague d'arrivées ? Pour répondre, l'assistant doit relire les configurations de 300 sites, six mois de tickets et la télémétrie de la nuit. Peut-être 800 000 tokens, ces fragments de mots qu'un modèle lit un à un.

La question qui fâche n'est pas de savoir quel modèle est le plus brillant. C'est de savoir où l'assistant range tout ce qu'il vient de lire pendant qu'il raisonne. Cette mémoire de travail grossit à chaque page. Elle occupe la mémoire la plus chère du serveur. Et c'est elle, bien plus que le modèle lui-même, qui fait gonfler la facture des longs contextes.

Le jeudi 3 décembre, le laboratoire chinois MiniMax a lancé son modèle M4 avec une réponse sans paillettes : ranger l'essentiel de cette mémoire sur des disques SSD, à un prix au gigaoctet qu'il estime environ 176 fois inférieur à celui de la mémoire ultrarapide collée aux puces IA. Dans la foulée, l'outil qui fait ce travail a été publié sous licence libre. Le modèle, lui, reste une API hébergée à Shanghai, avec des poids promis mais toujours pas publiés.

Pour qui fait tourner des agents sur l'historique de centaines d'hôtels, de magasins ou de résidences étudiantes, la nuance est décisive. L'idée s'achète dès aujourd'hui. Le fournisseur, c'est une autre affaire.

## M4 en cinq lignes, et une note de bas de page qui compte

Les chiffres d'abord, tels que MiniMax les publie [1]. M4 compte 2 740 milliards de paramètres (2,74 T), dont 66 milliards activés à chaque token. C'est une architecture MoE (Mixture of Experts) : un aiguilleur n'éveille qu'une poignée de spécialistes pour chaque mot, 4 experts sur 384 plus un expert partagé selon Neurohive [7]. Contexte d'un million de tokens, multimodalité native. Les premières dépêches parlaient d'un modèle de « 3 T » : le chiffre officiel reste 2,74 T [11].

La nouveauté est ailleurs, dans l'attention, ce mécanisme par lequel le modèle relie chaque mot à tout ce qu'il a déjà lu. Les 68 couches d'attention de M4 utilisent MSA2 (MiniMax Sparse Attention 2). Plutôt que de tout relire à chaque étape, le modèle consulte un index compressé et ne charge que les blocs utiles. MiniMax annonce une mémoire par token divisée par quatre, un prefill (la lecture initiale du prompt) 4,48 fois plus rapide et un décodage 8 fois plus rapide [1].

Voici la note de bas de page. Ces trois facteurs sont mesurés par rapport à la version précédente du modèle MiniMax, pas par rapport à une attention dense classique. Ils sont auto-déclarés. Personne ne les a reproduits à ce jour.

La troisième brique s'appelle MFlashKV. Elle décharge sur SSD « la grande majorité » du KV cache, c'est-à-dire les clés et valeurs d'attention que le modèle conserve pour chaque token déjà lu : sa mémoire de travail. Seuls les blocs chauds et les index restent sur la puce [1, 12].

Reste le prix public : 0,80 USD par million de tokens en entrée, 3,10 USD en sortie, et 0,05 USD pour une entrée déjà en cache [1, 8]. AI Weekly situe l'ensemble autour d'un tiers du tarif mixte de Kimi K3.1 Pro, facturé 2,00 et 10,00 USD. Deux réserves rapportées d'après Bloomberg tempèrent l'étiquette : M4 coûte environ cinq fois plus par token que M3.1-Flash, et son mode « thinking » ne se désactive pas [11]. Le prix au token ne dit donc pas le coût réel, un point développé dans [notre article sur la mesure par tâche](https://wifirst-tech-blog.web.app/post?slug=evolving-infra-serving-agentique-mesure-par-tache), sur lequel je ne reviens pas.

## Le plan de travail, le frigo et la chambre froide

Pensez à une cuisine de restaurant. Le plan de travail du chef est minuscule et hors de prix au mètre carré, mais tout y est à portée de main. Le frigo est plus grand, moins cher, à deux pas. La chambre froide du sous-sol est immense et bon marché. Seulement, il faut descendre l'escalier.

Un serveur d'inférence fonctionne exactement ainsi. Le plan de travail, c'est la HBM (High Bandwidth Memory), cette mémoire empilée au plus près du processeur graphique. Le frigo, c'est la DRAM, la mémoire vive classique du serveur. La chambre froide, ce sont les SSD NVMe, les disques flash rapides branchés en direct sur le bus du serveur.

Les écarts de prix donnent le vertige. Environ 220 USD le gigaoctet pour la HBM selon MiniMax, 10 à 34 USD pour la DRAM selon Wccftech, et 1,25 USD pour le SSD, toujours selon l'estimation de MiniMax [3, 12]. Entre le sommet et la base, un rapport de 1 à 176.

Le 14 novembre, [nous décrivions le deuxième étage](https://wifirst-tech-blog.web.app/post?slug=vera-rubin-58x-vllm-cache-kv-memoire) : déborder le KV cache vers la DRAM d'autres serveurs, par accès mémoire direct à travers le réseau (RDMA). M4 assume le troisième étage. Et MFlashKV ne fait même pas l'escale par le frigo : ce sont les programmes de calcul de l'accélérateur eux-mêmes qui lisent et écrivent sur le disque, par blocs de 4 KiB [2].

Reste le problème de l'escalier. Un chef qui descend à la chambre froide pour chaque ingrédient ne sert personne. L'astuce de M4 tient dans un commis : pendant que le chef exécute une étape, le commis lit la recette deux étapes en avance et monte les ingrédients avant qu'on ne les réclame.

Techniquement, pendant le calcul d'une couche, l'index prédit les blocs dont auront besoin les couches suivantes, jusqu'à deux couches d'avance. La lecture sur SSD se déroule en parallèle du calcul [1, 12]. Le temps d'accès au disque disparaît derrière le travail utile.

```mermaid
graph LR
    subgraph "Un pas de décodage M4 (schéma simplifié, chiffres constructeur)"
        A["Couche N : calcul en cours"] --> B["Index en HBM : prédit les blocs utiles à la couche N+2"]
        B --> C["Lecture NVMe en parallèle (blocs de 4 KiB)"]
        C --> D["HBM : blocs chauds, index, blocs récents"]
        D --> E["Couche N+2 : les blocs sont déjà en place"]
        A -.->|"le calcul masque la lecture"| E
    end
    subgraph "Prix au Go (estimations MiniMax et Wccftech)"
        P1["HBM : environ 220 USD"]
        P2["DRAM : 10 à 34 USD"]
        P3["SSD NVMe : environ 1,25 USD"]
        P1 --> P2
        P2 --> P3
    end
    style A fill:#2b3a42,stroke:#00a8cc,stroke-width:2px,color:#fff
    style B fill:#2b3a42,stroke:#00a8cc,stroke-width:2px,color:#fff
    style C fill:#3a4b5c,stroke:#00a8cc,stroke-width:2px,color:#fff
    style D fill:#2b3a42,stroke:#00a8cc,stroke-width:2px,color:#fff
    style E fill:#2a503a,stroke:#33cc33,stroke-width:2px,color:#fff
    style P1 fill:#5c3a3a,stroke:#cc3333,stroke-width:2px,color:#fff
    style P2 fill:#5c4a2a,stroke:#cc8800,stroke-width:2px,color:#fff
    style P3 fill:#2a503a,stroke:#33cc33,stroke-width:2px,color:#fff
```

Le résultat revendiqué est spectaculaire. Sur un rejeu de 768 sessions simultanées avec M4, la configuration SSD atteint 99,3 % du débit d'une configuration tout-HBM, avec une latence médiane identique de 14,2 ms par token [3, 12]. Si ce chiffre tient hors des murs de MiniMax, c'est l'information la plus importante du lancement, bien devant le nombre de paramètres. Tout repose sur ce « si ».

![INLINE 1](https://storage.googleapis.com/wifirst-tech-blog.firebasestorage.app/images/minimax-m4-cache-ssd-ouvert-modele-ferme-inline-1.png)
*Trois étages de mémoire, et un écart de prix au gigaoctet de 1 à 176 entre le sommet et la base.*

## Ce que coûte vraiment le gigaoctet à 1,25 USD

Commençons par le chiffre qui finira dans toutes les présentations. « 176 fois moins cher » est exact pour ce qu'il mesure : un prix au gigaoctet de stockage. Ce n'est pas un coût système. Il ignore les contrôleurs et la bande passante NVMe, l'usure des disques, les cartes réseau si le SSD est distant, et le fait que MFlashKV réclame des disques dédiés. Un TCO (coût total de possession) honnête se calcule sur un serveur complet, pas sur une cellule de tableur.

Deuxième point, plus subtil : le commis doit être formé avec le chef. Selon l'analyse du papier technique publiée par explainx, introduire le lookahead (la prédiction anticipée) dès l'entraînement ne coûte presque rien, environ +0,002 sur la perte du modèle [14]. Le greffer sur un modèle qui n'a pas été entraîné pour, c'est une autre histoire.

Sur RULER-32K multi-clés, un test qui consiste à retrouver plusieurs informations dispersées dans 32 000 tokens, le score tombe alors de 81,80 % à 70,20 %. Un entraînement continu rattrape l'écart : après 17 500 itérations, la variante à 128 000 tokens du même test atteint 99,8 % [14]. La leçon est nette. L'étage SSD n'est pas un composant qu'on visse sur n'importe quel modèle. Il se co-conçoit avec lui.

Troisième point : le code. Le dépôt MFlashKV contient une bibliothèque C++17 et un module pour le noyau Linux, qui permettent aux calculs de l'accélérateur de lire et d'écrire directement des blocs de 4 KiB sur un SSD [2]. La licence est MIT : utilisable, modifiable, intégrable dans un produit commercial.

Côté Nvidia, il faut un GPU de génération Hopper ou plus récent, avec CUDA 12.2 au minimum. Le disque peut être local, ou distant via le RDMA sur Ethernet (RoCEv2). Côté Huawei, la cible est la puce Ascend 950 [2].

Vient ensuite la ligne qu'aucun communiqué ne met en avant. Le module `mflashkv_target.ko` prend le contrôle exclusif d'un contrôleur NVMe : le pilote natif est délié, le système de fichiers devient inaccessible, et il faut le privilège `CAP_SYS_RAWIO`. Le README recommande un SSD dédié, hors ligne, pour les tests d'écriture. Aucun framework d'inférence, vLLM ou autre, n'est cité [2]. C'est une brique, pas un produit.

Quatrième point : ce qui n'est pas publié. Pas de modèle de SSD dans le benchmark, pas de latence de lecture, pas de profondeur de file d'attente [14]. Rien sur l'endurance des disques, alors qu'un cache réécrit en permanence use la mémoire flash. Rien sur le taux de réussite du préchargement [9]. Or c'est toute la question : quand le commis se trompe d'ingrédient, le chef attend.

![INLINE 2](https://storage.googleapis.com/wifirst-tech-blog.firebasestorage.app/images/minimax-m4-cache-ssd-ouvert-modele-ferme-inline-2.png)
*Le prix caché de MFlashKV : un SSD entier confisqué par le module noyau, devenu invisible pour le système de fichiers.*

## Affirmé, vérifié, reproduit : trois cases pour chaque chiffre

Un lancement de modèle ressemble à une plaquette commerciale accompagnée d'annexes techniques. Le travail d'un CTO consiste à ranger chaque chiffre dans la bonne case. Pour M4, presque tout tombe dans la première.

| Chiffre annoncé | Qui l'affirme | Ce qui manque |
|---|---|---|
| 3 fois le débit de Kimi K3.1 sur GB300 | MiniMax | Côté Nvidia, un autre modèle et un autre logiciel ; côté Huawei, aucune reproduction |
| 99,3 % du débit tout-HBM, 14,2 ms/token | MiniMax, rejeu de 768 sessions | Modèle de SSD, latence de lecture, profondeur de file |
| 176 fois moins cher | MiniMax, prix au Go | Coût système : contrôleurs, réseau, endurance, disques dédiés |
| KV cache ÷4, prefill ×4,48, décodage ×8 | MiniMax | Référence = version précédente, pas une attention dense |
| 27 benchmarks gagnés sur 30 | MiniMax, tests menés par l'éditeur | Le seul classement indépendant cité place M4 15e sur 45 |
| 1 589 tokens/s par puce 950DT | MiniMax | Non réconcilié avec les données publiques d'InferenceX |

Le « 3x » mérite qu'on s'y arrête. MiniMax affirme que M4 sur Ascend 950DT délivre trois fois le débit de Kimi K3.1 sur GB300, la plateforme Nvidia, à 100 tokens par seconde. Le côté Nvidia est emprunté à InferenceX, le tableau de bord de l'analyste SemiAnalysis, qui mesure un autre modèle sur un autre matériel avec un autre logiciel. Le côté Huawei, personne ne l'a reproduit [8, 9, 10].

J'ai voulu recouper. La page publique d'InferenceX ne comporte aucune entrée « Kimi K3.1 ». Pour « Kimi K3 2.8T », en charge agentique sur GB300 NVL72 en précision FP4, elle affiche 10 839 tokens/s par GPU à 125 tokens/s par utilisateur [16]. C'est près de sept fois les 1 589 tokens/s par puce revendiqués pour le 950DT, à 100 tokens/s par utilisateur [10].

Je n'en conclus à aucune erreur. Modèle, charge, définition de la « puce » et versions diffèrent, et la page, non officielle, prévient elle-même qu'elle peut être datée. Mais ces chiffres ne sont pas réconciliés avec les données publiques que j'ai pu consulter. On ne signe pas sur un chiffre qu'on ne sait pas réconcilier.

Même prudence sur les benchmarks. Les 27 victoires sur 30 proviennent de tests lancés par MiniMax elle-même [9]. Le seul classement indépendant cité, celui de Vals AI, donne 61,65 % (±1,28) et une 15e place sur 45 [9].

MiniMax a l'honnêteté d'afficher ses écarts : 56,6 contre 68,2 pour Kimi K3.1 Pro sur Terminal-Bench 4.1, 44,0 contre 73,3 pour Claude Fable 5.2 sur SWE-Marathon. L'éditeur écrit lui-même que « a substantial gap remains compared with the very best overseas models » [1]. Dernier détail : sur Code Arena, M4 est noté par évaluation automatique quand ses concurrents le sont par votes humains [7].

## Ouvert, promis, fermé, non reproduit

MFlashKV n'est pas né d'un caprice d'ingénieur. Il est l'enfant de la pénurie, et MiniMax ne s'en cache pas : son annonce s'intitule « The Intelligence Frontier Under Compute Constraints » [1]. M4 cible deux plateformes chinoises, l'Ascend 950DT de Huawei et le SuperNode Zhenwu M890 de T-Head.

Selon MiniMax, le 950DT offre la moitié de la HBM d'un GB300 et 13 % de son calcul. Les chiffres rapportés par la presse donnent 144 Go de HBM à 4 To/s et 2 PFLOPS en FP4, contre 288 Go, 8 To/s et 15 PFLOPS côté Nvidia [9, 13]. Quand la mémoire rapide manque, on apprend à s'en passer. C'est exactement ce que fait MFlashKV.

Le contexte réglementaire n'est pas neutre non plus. Depuis la mi-novembre, une règle intérimaire du BIS (Bureau of Industry and Security, le contrôle américain des exportations) traite l'accès distant à du calcul avancé par des entités basées notamment en Chine ou à Macao comme une exportation [17]. TechTimes rapproche le calendrier de M4 de cette règle, sans affirmer de lien de cause [9]. Je n'en dirai pas davantage. Le mouvement de fond, lui, est limpide : une pile d'IA chinoise apprend à vivre sans Nvidia.

Pour un acteur européen, M4 se découpe en cinq briques qui n'ont pas du tout le même statut.

```mermaid
graph TD
    M4["MiniMax M4 : cinq briques, cinq statuts"]
    M4 --> A["MFlashKV : licence MIT, CUDA Hopper SM90 et plus"]
    M4 --> B["Poids du modèle : promis, sans date ni licence nommée"]
    M4 --> C["API hébergée : disponible, données traitées hors UE"]
    M4 --> D["Édition Cyber : réservée à des instituts de recherche"]
    M4 --> E["Ascend 950DT et Zhenwu M890 : débits non reproduits ou non publiés"]
    A --> V["Utilisable aujourd'hui"]
    B --> W["À surveiller"]
    C --> X["Sous conditions RGPD"]
    D --> Y["Hors de portée"]
    E --> Y
    style M4 fill:#2b3a42,stroke:#00a8cc,stroke-width:2px,color:#fff
    style A fill:#2a503a,stroke:#33cc33,stroke-width:2px,color:#fff
    style V fill:#2a503a,stroke:#33cc33,stroke-width:2px,color:#fff
    style B fill:#5c4a2a,stroke:#cc8800,stroke-width:2px,color:#fff
    style W fill:#5c4a2a,stroke:#cc8800,stroke-width:2px,color:#fff
    style C fill:#5c4a2a,stroke:#cc8800,stroke-width:2px,color:#fff
    style X fill:#5c4a2a,stroke:#cc8800,stroke-width:2px,color:#fff
    style D fill:#5c3a3a,stroke:#cc3333,stroke-width:2px,color:#fff
    style E fill:#5c3a3a,stroke:#cc3333,stroke-width:2px,color:#fff
    style Y fill:#5c3a3a,stroke:#cc3333,stroke-width:2px,color:#fff
```

Derrière ce schéma se cachent trois dépendances qu'il ne faut surtout pas confondre.

**Les puces.** Le débit du 950DT n'a pas été reproduit, celui du Zhenwu M890 n'est même pas publié [10]. MiniMax ne dit ni sur quel matériel tourne son service public, ni sur quelles puces M4 a été entraîné [9, 10]. Et rien, dans les sources disponibles, n'établit qu'un acteur européen puisse se procurer ces puces.

**L'API.** MiniMax est basée à Shanghai. Tout prompt envoyé à l'API hébergée est une donnée transférée hors de l'Union européenne, au sens du chapitre V du RGPD. Pour un opérateur Wi-Fi, cela exclut d'emblée des prompts les journaux de connexion et les identités d'accès des clients invités, sauf analyse d'impact préalable.

**Les poids.** Le texte de MiniMax dit : « Following the completion of internal and third-party safety evaluations, we will continue to open-source the model weights », avec l'espoir d'aboutir « within the next few weeks » [1]. Le dépôt MFlashKV, lui, ne contient que le code d'accès aux blocs et ne publie aucun poids [2]. Aucune licence n'est nommée, alors que la précédente licence de MiniMax exigeait des accords séparés pour l'usage commercial [9].

Plusieurs titres de presse ont présenté M4 comme un modèle « open-weight » [5, 7, 11]. À ce jour, c'est inexact : poids annoncés, non publiés, licence non nommée. J'ai détaillé le 8 décembre [la grille que j'applique aux poids publiés sous condition](https://wifirst-tech-blog.web.app/post?slug=deepseek-poids-de-pointe-sous-condition) ; M4 se situe un cran en amont, puisqu'il n'y a encore rien à évaluer.

Reste une quatrième case, plus discrète, celle de la cybersécurité. MiniMax écrit avoir « attenuated certain cybersecurity capabilities in the publicly released general-purpose version », et réserve une édition Cyber séparée à des institutions de recherche en sécurité jugées conformes [1]. Les résultats de cryptanalyse et d'audit de code mis en avant proviennent d'une version interne, pas de la version publique [7].

Conséquence directe pour les équipes SecOps. Un opérateur qui espérait un copilote d'analyse de vulnérabilités ou de pentest interne doit évaluer le modèle public lui-même, sans supposer qu'il égale les benchmarks affichés. L'édition réservée, elle, ne lui est pas ouverte.

![INLINE 3](https://storage.googleapis.com/wifirst-tech-blog.firebasestorage.app/images/minimax-m4-cache-ssd-ouvert-modele-ferme-inline-3.png)
*Deux écosystèmes de puces, une frontière réglementaire, et des poids toujours sous scellés.*

## Acheter l'idée, pas le fournisseur

Mon avis est tranché. MFlashKV est la contribution la plus utile de ce lancement, et de loin. M4, en tant que modèle, n'est pas encore un objet d'achat pour un opérateur européen. Les deux affirmations tiennent ensemble.

Un opérateur comme Wifirst n'entraîne pas de LLM. Il en consomme, par API ou en auto-hébergement, pour des agents de NOC (centre de supervision réseau), l'analyse de logs et de configurations multi-sites, le support client. Ce sont des charges à contexte long par nature : historique de tickets, configurations d'un parc entier, télémétrie. C'est précisément là que le KV cache domine la facture. Voici ce que je recommande.

1. **Lire la facture autrement.** Le tarif de l'entrée en cache de M4, 0,05 USD contre 0,80 USD, soit un seizième, signale qu'un étage mémoire bon marché existe derrière l'API. La question vaut pour tous les fournisseurs, Anthropic, OpenAI, Mistral, Bedrock comme MiniMax : quelle durée de vie du cache (TTL), à quel prix, et que se passe-t-il quand il est évincé ? Sur nos charges, la réponse pèse plus lourd que le prix catalogue.

2. **Tester sur ses propres traces.** Ne rien contractualiser sur la foi du « 3x ». Exiger un essai sur nos contextes longs réels, avec notre taux de réutilisation de préfixe, c'est-à-dire la part du prompt identique d'une requête à l'autre. C'est là que le cache paie, ou pas.

3. **Ajouter l'étage SSD aux grilles d'achat.** Dans tout appel d'offres d'infrastructure IA, une ligne doit figurer : votre pile sait-elle déborder le KV cache vers NVMe, et à quel coût système, pas au gigaoctet ? En revanche, ne promettez à aucun DSI un « KV sur SSD » prêt à déployer. MFlashKV confisque un contrôleur NVMe et ne cite aucun framework d'inférence. C'est un chantier d'ingénierie, pas une case à cocher.

4. **Séparer les trois dépendances.** Puces, API et poids ne se traitent pas dans le même comité. La première relève de la stratégie d'approvisionnement, la deuxième du délégué à la protection des données, la troisième du juridique, une fois la licence publiée.

5. **Rouvrir le dossier M4 à trois conditions.** Poids publiés, licence lue, débit reproduit par un tiers. Pas avant.

Ce lancement dit quelque chose de plus large que MiniMax. Pendant trois ans, les DSI ont comparé des modèles. Ils vont désormais comparer des hiérarchies mémoire, parce que c'est là que se joue l'économie des contextes longs. Un laboratoire contraint dans son accès aux puces vient de montrer qu'un disque à 1,25 USD le gigaoctet peut, sous conditions strictes, tenir le rôle d'une mémoire à 220 USD. Et il a publié le mode d'emploi sous licence MIT.

Le token reste l'unité de facture. Le gigaoctet devient l'unité de coût. Prenez l'idée. Pour le fournisseur, attendez les poids, la licence et une mesure indépendante.

_Vues personnelles, pas position Wifirst._

## Sources

1. [MiniMax — M4: The Intelligence Frontier Under Compute Constraints](https://minimax.io/blog/m4) — blog officiel, lancement le 3 décembre 2026 (page non datée)
2. [MiniMax-AI/MFlashKV (GitHub, licence MIT)](https://github.com/MiniMax-AI/MFlashKV) — code et documentation, décembre 2026
3. [TechNode — MiniMax open-sources MFlashKV, shifting AI inference cache from HBM to SSDs](https://technode.com/2026/12/08/minimax-open-sources-mflashkv-shifting-ai-inference-cache-from-hbm-to-ssds/) — 8 décembre 2026
4. [TechNode — MiniMax launches M4 flagship model with million-token context and domestic chip support](https://technode.com/2026/12/04/minimax-launches-m4-flagship-model-with-million-token-context-and-domestic-chip-support/) — 4 décembre 2026
5. [MarkTechPost — MiniMax M4](https://www.marktechpost.com/2026/12/03/minimax-m4-open-weight-2-74t-moe-model/) — 3 décembre 2026
6. [MarkTechPost — MiniMax MFlashKV SSD KV cache engine](https://www.marktechpost.com/2026/12/09/minimax-mflashkv-ssd-kv-cache-engine/) — 9 décembre 2026
7. [Neurohive — MiniMax M4: MoE model benchmarks](https://neurohive.io/en/news/minimax-m4-open-weight-moe-model-benchmarks/) — 3 décembre 2026
8. [AI Weekly — MiniMax unveils 2.74T M4 model built for Huawei Ascend chips](https://aiweekly.co/alerts/minimax-unveils-274t-m4-model-built-for-huawei-ascend-chips) — 3-4 décembre 2026
9. [TechTimes — China's MiniMax launches M4 AI model: cache on SSDs, Huawei chips, no outside speed test](https://techtimes.com/articles/332244/20261205/chinas-minimax-launches-m4-ai-model-cache-ssds-huawei-chips-no-outside-speed-test.htm) — 5 décembre 2026
10. [WinBuzzer — MiniMax M4, Huawei chips and the per-chip text output test](https://winbuzzer.com/2026/12/04/minimax-m4-ai-huawei-chips-nvidia-text-output-per-chip-test-xcxwbn/) — 4 décembre 2026
11. [Let's Data Science — MiniMax launches M4, aimed at Chinese chips](https://letsdatascience.com/news/minimax-launches-m4-open-weight-model-aimed-at-chinese-chips-561d7495) — 3 décembre 2026
12. [Wccftech — MiniMax open-sources MFlashKV, an NVMe SSD KV cache engine for AI inference](https://wccftech.com/minimax-open-sources-mflashkv-nvme-ssd-kv-cache-engine-ai-inference/) — 7 décembre 2026
13. [Xenospectrum — MiniMax M4 SSD benchmarks](https://xenospectrum.com/en/minimax-m4-ssd-benchmarks/) — 8 décembre 2026
14. [explainx — MiniMax M4, MSA2 and MFlashKV: SSD KV cache](https://explainx.ai/blog/minimax-m4-msa2-mflashkv-ssd-kv-cache-december-2026) — 7 décembre 2026
15. [CryptoBriefing — MiniMax M4 model and SSD memory launch](https://cryptobriefing.com/minimax-m4-model-ssd-memory-launch/) — 7 décembre 2026
16. [SemiAnalysis InferenceX — Fastest GPU for Kimi K3](https://inferencex.semianalysis.com/rankings/fastest-gpu-for-kimi-k3) — données d'analyste, page non officielle, dernier résultat du 27 octobre 2026
17. [WilmerHale — US Government Restricts Remote Access to Advanced AI Chips and Formally Rescinds the AI Diffusion Rule](https://www.wilmerhale.com/en/insights/client-alerts/20261117-us-government-restricts-remote-access-to-advanced-ai-chips-and-formally-rescinds-the-ai-diffusion-rule) — 17 novembre 2026
