## Amazon donne enfin les clés, mais garde le règlement

Pendant vingt ans, Amazon a vendu de la puissance de calcul au monde entier en gardant ses propres modèles d'IA sous clé. Le 1er décembre, à re:Invent, la règle a changé. AWS, sa branche cloud, a publié Ergo, son premier grand modèle « open-weight » : les poids, c'est-à-dire le cerveau entraîné lui-même, se téléchargent librement. Taille : 1 100 milliards de paramètres. Prix : zéro pour le télécharger, à partir de 1 dollar par million de tokens (les unités de texte que consomme un modèle) pour l'interroger dans le cloud d'Amazon.

Pour une DSI ou un opérateur qui gère le Wi-Fi de centaines d'hôtels, d'enseignes ou de résidences étudiantes, l'annonce tombe pile. Tout le monde cherche un modèle capable de lire des journaux techniques, de trier des tickets ou d'écrire des configurations, sans confier ses données à un fournisseur dont l'origine inquiète les juristes. Sur le papier, Ergo coche beaucoup de cases.

Sauf qu'ouvert ne veut pas dire libre. La licence contient un plafond de chiffre d'affaires à 20 millions de dollars et une liste d'usages encadrés qui touche de plein fouet l'hôtellerie, le retail et le logement étudiant. Et à côté de la licence, un mode ultra-rapide que personne ne peut encore acheter.

J'ai lu le texte ligne par ligne. Voici où je place la barre.

## Un hôpital de 256 spécialistes

Imaginez un hôpital de 256 spécialistes. Chaque patient n'en consulte que huit, désignés par un régulateur à l'accueil, plus un généraliste de garde que tout le monde voit. Le bâtiment est immense. La consultation, elle, reste légère.

C'est l'architecture d'Ergo. Le modèle est un « mélange d'experts » (MoE, pour Mixture of Experts) : 1 100 milliards de paramètres au total, mais seulement 55 milliards activés pour chaque token traité, soit à peine 5 % de la masse. Chacune de ses 64 couches compte 256 experts, dont 8 travaillent à chaque passage, plus un expert partagé. Le fichier de configuration publié sur Hugging Face le confirme [2].

Le reste de la fiche est taillé pour le travail d'agent. Un contexte d'un million de tokens, de quoi avaler une grosse base de code ou des semaines de logs de contrôleurs Wi-Fi. Jusqu'à 128 000 tokens en sortie. Et une limite qui compte : texte seul. Pas d'image, pas de capture de dashboard, pas de schéma réseau scanné. Côté outillage, Amazon a fait ses devoirs : Ergo tourne dès le premier jour sur les moteurs d'inférence open source vLLM et SGLang, et se branche dans Claude Code, Codex, OpenCode ou Kiro [2][7].

![INLINE 1](https://storage.googleapis.com/wifirst-tech-blog.firebasestorage.app/images/amazon-ergo-open-weight-licence-maas-turbo-inline-1.png)
*256 experts par couche, 8 réveillés à chaque token : l'essentiel du modèle dort pendant qu'il travaille.*

Le diable est dans les octets. Le dépôt principal pèse 626 Go en MXFP4, un format qui compresse chaque nombre sur 4 bits. La version 8 bits monte à 1,17 To, la version pleine précision à 2,22 To [2]. Et la fiche ne donne aucun prérequis matériel.

Voici donc mon estimation, à prendre comme telle : c'est un calcul d'auteur, non sourcé par Amazon. Un serveur classique à 8 GPU de 80 Go offre 640 Go de mémoire. Les poids y tiennent à peine, et il ne reste presque rien pour la mémoire de travail des conversations en cours. Le minimum réaliste me semble être un nœud 8 GPU de dernière génération à 140-190 Go par carte (classe H200 ou B200), soit 1,1 à 1,5 To. Les versions 8 et 16 bits imposent plusieurs nœuds.

Cette mémoire de travail s'appelle le KV cache : le carnet de notes où le modèle garde trace de tout ce qu'il a déjà lu. Toujours en estimation d'auteur, d'après le fichier config.json, il faut compter environ 64 Ko par token, soit près de 65 Go pour une seule session qui exploiterait le million de tokens. Presque une carte de 80 Go entière, pour un seul utilisateur. Le contexte géant existe, mais il se paie session par session. Ces ordres de grandeur sont à valider avec les recettes vLLM et SGLang avant tout achat.

## 2 200 tokens par seconde, en vitrine seulement

Une page de texte de 700 mots environ, affichée en moins d'une seconde. C'est la promesse du mode Turbo d'Ergo. Ron Diamant, vice-président chargé des puces chez AWS, revendique une vitesse environ cinq fois supérieure : environ 2 200 tokens par seconde, contre plus de 400 en mode standard sur Bedrock, le service de modèles managés d'AWS [5][6]. Pour un agent qui enchaîne les appels d'outils, c'est la différence entre un collègue qui réfléchit et un collègue qui fait patienter.

D'où vient ce gain ? Générer du texte se fait en deux temps. D'abord, le modèle lit tout le prompt d'un bloc : c'est le prefill, gourmand en calcul. Ensuite, il écrit un token après l'autre : c'est le decode, limité non par la puissance de calcul mais par la vitesse à laquelle on va chercher les poids en mémoire. Lire un dossier et dicter une réponse sont deux métiers.

Trainium3SR sépare ces deux métiers. Les puces Trainium3 d'Amazon se chargent de la lecture ; une seconde puce, dotée de SRAM (une mémoire ultra-rapide gravée sur le silicium même), prend l'écriture [6].

```mermaid
flowchart LR
    subgraph S1["Mode standard (Bedrock, Trainium3)"]
        A1["Prompt de l'agent"] --> B1["Trainium3 : prefill et decode sur la même puce"]
        B1 --> C1["Plus de 400 tokens/s annoncés"]
    end
    subgraph S2["Mode Turbo (Trainium3SR, limited preview)"]
        A2["Prompt de l'agent"] --> B2["Trainium3 : prefill, lecture du contexte"]
        B2 -->|"Transfert du KV cache"| C2["Puce à SRAM on-chip : decode, écriture token par token"]
        C2 --> D2["Environ 2 200 tokens/s annoncés"]
    end
    style B2 fill:#2b3a42,stroke:#00a8cc,stroke-width:2px,color:#fff
    style C2 fill:#4a2b2b,stroke:#cc0000,stroke-width:2px,color:#fff
```

Trois réserves, et elles pèsent lourd.

D'abord, ces 2 200 tokens par seconde ne sont une propriété ni d'Ergo, ni de Trainium3SR en général. C'est Ergo, en mode Turbo, sur cette plateforme précise. Un opérateur qui auto-héberge Ergo sur ses propres GPU n'y aura pas accès : la vitesse appartient à AWS, pas au modèle.

Ensuite, ce sont des chiffres constructeur, publiés sans conditions de mesure : ni longueur de prompt, ni taille de lot, ni nombre de requêtes simultanées. Le blog shattered.io relève aussi l'absence de spécifications silicium et de prix [11]. Même l'arithmétique est généreuse : 2 200 divisé par « plus de 400 », cela donne 5,5, arrondi à « cinq fois ».

Enfin, Turbo est en limited preview. Pas de prix, pas de SLA (engagement contractuel de disponibilité), pas de région, pas de date de disponibilité générale [5][7]. Turbo, c'est le concept-car du salon de l'auto : on l'admire, on ne le met pas au catalogue. L'inscrire dans une offre B2B, c'est vendre à ses clients un délai qu'on ne maîtrise pas.

Un détail en dit long : AWS prévoit d'ouvrir Trainium3SR à d'autres modèles via Bedrock, « plus tard » [7]. Le vrai produit, c'est la puce. Ergo en est la vitrine.

![INLINE 2](https://storage.googleapis.com/wifirst-tech-blog.firebasestorage.app/images/amazon-ergo-open-weight-licence-maas-turbo-inline-2.png)
*Lire le prompt, écrire la réponse : deux métiers, deux puces. C'est le principe de Trainium3SR, réservé pour l'instant au mode Turbo.*

## Le plafond des 20 millions : qui est vraiment visé ?

Prenons un cas concret. Votre portail client intègre un assistant qui aide le directeur d'un hôtel à comprendre pourquoi le Wi-Fi du troisième étage rame. Il tape ses questions, l'assistant répond. Êtes-vous en train de revendre de l'intelligence artificielle ?

Avec Ergo, la question n'a rien de théorique. La licence [3] commence pourtant par être généreuse : usage, fine-tuning (réentraînement sur ses propres données), modification, redistribution et même vente, le tout gratuitement. En échange : respecter la loi et la politique d'usage acceptable, ne pas chercher à reconstituer les données d'entraînement, et accepter un modèle fourni « as is », sans garantie ni responsabilité d'Amazon.

Puis vient la clause qui compte. Si le licencié ou ses affiliés exploitent une activité de « Model as a Service » (MaaS) et que leur chiffre d'affaires brut agrégé dépasse 20 millions de dollars sur douze mois glissants, il faut un accord écrit séparé avec Amazon avant de proposer le modèle.

Pensez à une voiture prêtée gratuitement. Vous pouvez la conduire, la repeindre, la revendre. Mais si vous montez une compagnie de taxis et que votre groupe pèse plus de 20 millions, il faut d'abord repasser chez le concessionnaire.

Deux pièges se cachent dans cette clause. Le premier : le seuil porte sur le chiffre d'affaires du groupe entier, pas sur celui de l'activité MaaS. Une filiale qui facture quelques dizaines de milliers de dollars d'inférence dans un groupe de 30 millions franchit donc la ligne. Plusieurs articles résument la clause en « fournisseurs MaaS de plus de 20 M USD » : c'est inexact. Et 20 millions de dollars de chiffre d'affaires, c'est le niveau d'une PME, pas d'un géant.

Le second piège, c'est la définition. Le MaaS consiste à fournir à des tiers l'accès à un modèle, via une API ou un endpoint hébergé, quand ces tiers contrôlent les entrées (ou les données d'entraînement) et reçoivent les sorties. La licence prévoit deux exclusions explicites : l'usage interne, et l'usage du modèle « comme composant » pour alimenter les fonctions de son propre produit ou service.

Pour un opérateur réseau, l'essentiel tombe du bon côté. Un copilote pour le NOC (le centre de supervision réseau), le tri des tickets, la génération de configurations, un assistant de portail qui explique un incident à partir de vos données : c'est du composant, hors plafond. La zone grise, c'est le chat libre exposé aux clients, où l'hôtelier tape ce qu'il veut et récupère la réponse brute. Cela ressemble furieusement à la définition. Ma règle : tant qu'Amazon n'a pas écrit où passe la ligne, ce cas se traite comme du MaaS.

Détail rassurant pour un acteur européen : si le licencié est établi dans l'Espace économique européen, en Suisse ou au Royaume-Uni, la contrepartie est Amazon Media EU S.à r.l., au Luxembourg [3]. Amazon a aussi publié le résumé public de ses données d'entraînement, plus de 10 000 milliards de tokens collectés jusqu'en novembre 2026, en ligne avec les obligations de l'AI Act pour les modèles à usage général [4]. C'est du travail propre.

## L'AUP, le vrai sujet pour l'hôtel, l'enseigne et la résidence

Un internat qui héberge des lycéens. Un centre commercial qui veut reconstituer le parcours de ses visiteurs à partir des connexions Wi-Fi. Un gestionnaire de résidences qui veut automatiser la présélection des candidatures. Trois cas business banals, trois cas où la politique d'usage acceptable d'Ergo, l'AUP (Acceptable Use Policy), a son mot à dire. Le plafond MaaS ne mord que si vous revendez de l'inférence. L'AUP, elle, s'applique à tout le monde, dès le premier token.

L'annexe A, datée du 1er décembre, interdit notamment le tracking, la surveillance et l'identification illicites de personnes, les atteintes à la sécurité des réseaux, le spam et le contournement des garde-fous du modèle. Sa section « Responsible AI » va plus loin. Le modèle n'est pas destiné aux moins de 18 ans. Le licencié doit informer les utilisateurs finaux des risques. Et pour les « décisions conséquentes » (accès au logement, à l'éducation, à l'emploi, au crédit, conseil juridique, médical ou financier), supervision humaine et tests sont obligatoires [3].

Une nuance que beaucoup de résumés ratent. Pour les usages à haut risque au sens de l'article 6 de l'AI Act, le texte n'écrit pas « interdit ». Il écrit « not intended, designed, or validated ». Ce n'est pas une interdiction, c'est un transfert de responsabilité. Amazon ne vous empêche pas d'y aller ; il vous laisse seul si ça tourne mal.

Les résidences étudiantes cumulent les signaux : des résidents parfois mineurs, et deux décisions conséquentes citées en toutes lettres, le logement et l'éducation. Un assistant qui répond aux questions sur le Wi-Fi ? Faisable pour des résidents majeurs, avec une information claire. Dans un internat de lycéens, même ce cas bute sur la clause des moins de 18 ans. Un scoring des résidents ou un tri automatique des dossiers ? Pas d'Ergo tant que le juridique n'a pas tranché, et dans tous les cas supervision humaine et tests documentés.

Pour l'hôtellerie et le retail, le point dur s'appelle analytics de présence. Adresses MAC (les identifiants matériels des terminaux), géolocalisation, parcours en magasin : brancher un modèle de langage là-dessus sans validation RGPD préalable, c'est s'exposer deux fois, devant la CNIL et devant la licence.

Reste la responsabilité. Rien dans le texte lu ne ressemble à une indemnisation : face à l'hôtel ou à l'enseigne, c'est l'opérateur qui répond des sorties du modèle. Et la licence ne contient aucune clause visible sur la mise à jour de l'AUP ou sur la résiliation.

![INLINE 3](https://storage.googleapis.com/wifirst-tech-blog.firebasestorage.app/images/amazon-ergo-open-weight-licence-maas-turbo-inline-3.png)
*Hall d'hôtel, couloir de résidence : c'est ici que l'AUP d'Ergo pèse le plus lourd, bien avant le plafond de chiffre d'affaires.*

## Des benchmarks à lire avec des pincettes

Amazon revendique la première place parmi les modèles open-weight américains sur sept benchmarks de code [1]. Dans cette phrase, le mot « américains » fait beaucoup de travail.

Précaution d'abord : tous les scores qui suivent sont auto-déclarés par Amazon ou repris de ses supports. Au 2 décembre, aucune évaluation indépendante n'existe, et Artificial Analysis, l'indexeur de référence, n'a pas encore classé Ergo.

Sur DeepSWE, Ergo annonce 74,2 : devant Claude Opus 5.5 (71,3) et GPT-6 Astra (71,2), mais derrière le chinois Kimi K3.1 Pro (77,9). Sur Terminal-Bench 4.0, l'écart se creuse : 46,2, contre 63,3 pour Kimi et 65,2 pour Opus 5.5 [8][10]. Sur FMR-Bench AI SWE, le benchmark interne d'Amazon, Ergo bat Kimi (65,4 contre 58,6) mais reste loin d'Opus 5.5 (85,3) et de GPT-6 Astra (80,8). Sur les tâches à très long horizon, c'est 20,5 contre 60,1 pour Opus 5.5. Quant au « +18 % » mis en avant par VentureBeat, il compare Ergo à la génération précédente, GPT-5.5 et Opus 4.8 [6].

Ma lecture : Ergo est un très bon modèle open-weight, pas un modèle de frontière. Et c'est très bien ainsi. Pour lire des logs RADIUS (le protocole qui authentifie les utilisateurs du réseau) ou relire un playbook d'automatisation, on n'a pas besoin du meilleur cerveau du monde. On a besoin d'un cerveau fiable, rapide, et dont on maîtrise la facture.

L'argument le plus utile d'Amazon est d'ailleurs le coût par tâche. Sur son benchmark interne, Ergo boucle une tâche en 14,3 minutes pour 1,41 USD, contre 21,7 minutes et 1,58 USD pour Kimi K3.1 Pro, d'où le slogan « 50 % plus rapide, 10 % moins cher » [1][7]. Mesure interne, non reproduite. Mais c'est la bonne métrique, celle qu'un DSI devrait exiger de tous ses fournisseurs.

Les limites déclarées méritent autant d'attention [8]. L'effort de raisonnement est fixe : le modèle produit beaucoup de tokens de sortie, même pour une question simple, alors que la sortie coûte trois fois plus cher que l'entrée. Ergo est aussi moins bon au premier essai et sur le raisonnement scientifique ; Amazon recommande lui-même des boucles « test-and-verify ». Traduction pour une équipe d'exploitation : aucune configuration générée par Ergo ne part en production sans validation automatique.

## Bedrock d'abord, l'auto-hébergement sur dossier

Faisons le calcul pour un usage d'exploitation réaliste : 1 milliard de tokens d'entrée et 100 millions de tokens de sortie par mois. C'est une estimation d'auteur, sur la base des tarifs publics Bedrock (1 USD par million de tokens en entrée, 0,03 USD en entrée cachée, 3 USD en sortie [2][8]). Sans cache : 1 000 + 300, soit 1 300 USD par mois. Avec 80 % de l'entrée en cache, fréquent quand les prompts système et le contexte réseau se répètent : 200 + 24 + 300, soit environ 524 USD. Surveillez la ligne « sortie » : avec un raisonnement à effort fixe, c'est elle qui risque de déraper.

En face, il faut un nœud de huit GPU haut de gamme, son électricité et des ingénieurs MLOps (l'exploitation des modèles en production) pour le faire tourner. Je n'ai pas de prix sourcé à avancer ; demandez des devis. Mais l'ordre de grandeur laisse peu de suspense. À ces volumes, l'auto-hébergement ne se justifie pas par le coût. Il se justifie par le contrôle : des données qui ne quittent jamais votre périmètre, une version figée du modèle, aucune dépendance à une région cloud. Bedrock promet déjà zéro rétention des données et une isolation par Nitro, la couche de virtualisation matérielle d'AWS [2][8]. Reste à l'obtenir par contrat, dans une région européenne.

L'argument géopolitique mérite aussi d'être remis à sa place. Ergo se vend comme l'alternative américaine aux modèles open-weight chinois déjà présents sur Bedrock (DeepSeek, MiniMax, Z.ai), qui suscitent chez les clients « a bunch of angst », selon Peter DeSantis, le dirigeant d'Amazon qui pilote ses modèles d'IA et ses puces [7]. Pour un acteur français, la question n'est pas Washington contre Pékin. C'est la résidence des données, l'entité contractante et le verrouillage : un modèle optimisé pour Trainium attache naturellement à AWS. Gardez aussi en tête qui parle. TechCrunch voit dans Ergo une protection de l'« exhaust » des entreprises (leurs prompts, leur contexte), mais aussi une excellente publicité pour un cloud qui vend ses propres services d'IA [5]. Et Amazon, gros investisseur d'Anthropic, publie ici un concurrent direct [7][9]. Rien d'illégitime, mais un vendeur qui conseille se lit en conséquence.

L'arbre de décision ci-dessous résume la démarche.

```mermaid
flowchart TD
    A["Cas d'usage IA envisagé"] --> B{"Revente d'inférence à des tiers via API ou endpoint ?"}
    B -->|"Non : usage interne ou composant produit"| C["Hors plafond MaaS"]
    B -->|"Oui"| D{"CA brut du groupe supérieur à 20 M USD sur 12 mois ?"}
    D -->|"Non"| C
    D -->|"Oui"| E["Accord écrit d'Amazon requis avant mise en service"]
    C --> F{"AUP : mineurs, tracking, décisions conséquentes ?"}
    E --> F
    F -->|"Oui"| G["Supervision humaine, tests documentés, revue juridique"]
    F -->|"Non"| H{"Souveraineté ou contrôle exigés ?"}
    G --> H
    H -->|"Non"| I["Bedrock standard : 1 USD en entrée, 3 USD en sortie par M tokens"]
    H -->|"Oui"| J["Auto-hébergement vLLM ou SGLang sur nœud 8 GPU haut de gamme"]
    I --> K["Turbo : attendre prix, SLA et disponibilité générale"]
    style B fill:#2b3a42,stroke:#00a8cc,stroke-width:2px,color:#fff
    style F fill:#4a2b2b,stroke:#cc0000,stroke-width:2px,color:#fff
    style I fill:#2a503a,stroke:#33cc33,stroke-width:2px,color:#fff
```

Ma recommandation tient en trois temps : démarrer sur Bedrock standard, pour des usages de type composant ; ne pas auto-héberger sans business case chiffré ; exiger cinq garanties écrites avant tout engagement.

1. **Région et rétention.** Ergo standard dans une région Bedrock européenne, avec la zéro rétention inscrite au contrat ; idem pour Turbo le jour venu. Les sources disponibles ne confirment aucune disponibilité européenne à ce jour.
2. **Périmètre MaaS.** Une position écrite d'Amazon sur un assistant embarqué dans un produit B2B multi-clients où le client final saisit ses propres prompts, et sur le calcul du seuil de 20 M USD au niveau du groupe.
3. **Turbo contractualisable.** Prix, SLA, date de disponibilité générale et conditions de mesure du débit (longueur de prompt, lot, concurrence). Sans cela, Turbo n'entre dans aucune offre.
4. **AUP sous revue juridique.** Une confrontation ligne à ligne avec vos cas d'usage réels (mineurs, tracking, décisions conséquentes), et un mécanisme de notification en cas de modification du texte.
5. **Preuves indépendantes.** Les résultats d'Artificial Analysis dès leur publication, et un POC (preuve de concept) sur vos propres tâches, avec mesure du coût par tâche, avant de croire au « 50 % plus rapide, 10 % moins cher ».

## Ouvert ne veut pas dire libre

Ergo est une bonne nouvelle. Un acteur majeur publie un modèle puissant, documenté, accompagné d'un résumé de ses données d'entraînement et d'une licence qui autorise presque tout. Pour lire des logs, trier des tickets et relire des configurations, c'est une option sérieuse.

Mais ce modèle se lit comme un contrat, parce que c'en est un. Le plafond MaaS épargnera la plupart des usages internes. L'AUP, elle, touchera directement l'hôtellerie, le retail et le logement étudiant. Et le mode Turbo restera une vitrine tant qu'il n'aura ni prix ni SLA.

Le vrai pari d'Amazon, au fond, n'est pas Ergo. C'est Trainium. Le modèle est gratuit parce que la puce, elle, se loue. Ceux qui l'auront compris choisiront Ergo pour ce qu'il fait bien aujourd'hui, sans s'attacher à ce qu'il promet pour demain.

---

_Vues personnelles, pas position Wifirst._

## Sources

1. [Amazon FMR, annonce officielle d'Amazon Ergo](https://www.aboutamazon.com/amazon-ergo) — 2026-12-01
2. [Hugging Face, fiche modèle Amazon-FMR/Ergo (README, config.json)](https://huggingface.co/Amazon-FMR/Ergo) — 2026-12-01
3. [Amazon Ergo Open-Weights License et AUP (LICENSE.md)](https://huggingface.co/Amazon-FMR/Ergo/blob/main/LICENSE.md) — 2026-12-01
4. [Amazon Ergo, Public Summary of Training Content (PDF)](https://huggingface.co/Amazon-FMR/Ergo/blob/main/Amazon_Ergo_Public_Summary_of_Training_Content.pdf) — 2026-11-29
5. [TechCrunch, Amazon releases its first open-weight model Ergo to protect enterprise exhaust](https://techcrunch.com/2026/12/01/amazon-releases-its-first-open-weight-model-ergo-to-protect-enterprise-exhaust/) — 2026-12-01
6. [VentureBeat, Amazon debuts open-weights AI model Ergo running at up to 2,200 tokens per second on its Trainium chips](https://venturebeat.com/technology/amazon-debuts-open-weights-ai-model-ergo-running-at-up-to-2-200-tokens-per-second-on-its-trainium-chips) — 2026-12-01
7. [CNBC, AWS Ergo open-weight AI model](https://www.cnbc.com/2026/12/01/aws-ergo-open-weight-ai-model.html) — 2026-12-01
8. [Interesting Engineering, Amazon Ergo 1.1 trillion parameter open model](https://interestingengineering.com/ai-robotics/amazon-ergo-1-1-trillion-parameter-open-model) — 2026-12-01
9. [Analytics India Magazine, Anthropic investor Amazon unveils Ergo](https://analyticsindiamag.com/ai-news/anthropic-investor-amazon-unveils-ergo-a-11-trillion-parameter-open-weights-model) — 2026-12
10. [TestingCatalog, Amazon releases Ergo open-weights model for coding agents](https://www.testingcatalog.com/amazon-releases-ergo-open-weights-model-for-coding-agents/) — 2026-12
11. [shattered.io, réserves sur Ergo et Trainium3SR (source secondaire, citée comme réserve)](https://shattered.io/amazon-ergo-open-weight-model-400-tokens-per-second-trainium3sr-dec-2/) — 2026-12-02
