## Quarante hôtels et un logiciel maison

Une chaîne de quarante hôtels décide un jour d'écrire elle-même son logiciel de gestion, parce que ceux du marché ne collent pas à ses process. Pendant deux ans, c'est une réussite : plus rapide, mieux taillé, aucune licence à payer. Puis arrivent un nouveau canal de réservation, la facturation électronique obligatoire, une norme de paiement. Chaque évolution du monde extérieur devient un chantier interne. L'équipe recrutée pour inventer passe ses semaines à rattraper.

Tout DSI a croisé cette histoire au moins une fois. Le 11 décembre, Cloudflare l'a racontée à son tour, avec des cartes graphiques à la place des chambres. L'entreprise a publié en open source Infire, son moteur d'inférence maison (le logiciel qui fait tourner les modèles d'IA sur ses serveurs). Dans le même billet, elle explique qu'elle ne prévoit plus de s'en servir pour ses nouveaux modèles. En substance : le garder à jour face aux nouvelles générations de modèles mangeait le temps consacré à expérimenter.

Pourquoi un DSI de la distribution, de l'hôtellerie ou du logement étudiant devrait-il s'y intéresser ? Parce que quiconque achète de l'inférence, en propre ou chez un prestataire, achète aussi la capacité de ce prestataire à suivre des modèles qui grossissent plus vite que les équipes. Et parce que ce billet, lu de près, est d'abord une leçon d'infrastructure. Le sujet n'est pas Rust contre Python. C'est la maintenance, et les gigaoctets qui transitent entre deux serveurs.

## Ce que Cloudflare a vraiment publié

Commençons par les faits, parce que les reprises de presse ont vite simplifié.

Le code est sous licence Apache 2.0. Il est écrit en Rust, avec des noyaux CUDA (les routines de calcul qui s'exécutent directement sur les GPU NVIDIA) et une API Python. Le statut, lui, est posé noir sur blanc dans [le billet de Cloudflare](https://blog.cloudflare.com/open-sourcing-infire) : « Infire is a research project and should be considered a reference implementation rather than production-ready. » Un projet de recherche, une implémentation de référence. Pas un produit. Le README ajoute que le moteur ne suit pas tous les nouveaux modèles ni toutes les nouvelles fonctions de service.

[Le dépôt GitHub](https://github.com/cloudflareresearch/infire) va dans le même sens. Au 14 décembre, il affichait 106 étoiles, 11 forks, un seul commit, aucun guide de contribution visible, et un serveur qui n'écoute par défaut que sur la machine locale (127.0.0.1:3000). Ma lecture, qui n'engage que moi : cela ressemble davantage à un instantané figé qu'à un projet communautaire appelé à vivre.

Un rappel express, puisque nous avons détaillé le mécanisme dans nos articles du 14 novembre (Vera Rubin) et du 18 novembre (l'évolution de l'infrastructure d'inférence). Servir un grand modèle, c'est deux métiers. Le *prefill* lit tout le prompt d'un coup et en tire une mémoire de travail, le cache KV (pour clé-valeur). Le *decode* s'appuie sur ce cache pour produire la réponse, jeton par jeton. Placer ces deux étages sur des machines distinctes, c'est la désagrégation : chacun est dimensionné pour son propre goulot. Avec un prix à payer : le cache doit voyager de l'un à l'autre.

La démonstration publiée applique ce schéma à la lettre. Trois serveurs : un routeur compatible avec l'API d'OpenAI, un étage de prefill, un étage de decode. Ces deux derniers tournent chacun sur une machine à huit GPU H200, avec un découpage du modèle propre à chaque étage (TP4/PP2 côté prefill, TP8/PP1 côté decode, pour les amateurs de parallélisme).

Le cache transite par RDMA (Remote Direct Memory Access : la carte réseau écrit directement dans la mémoire de la machine d'en face, sans solliciter son processeur), via la brique Mooncake Transfer Engine, « without staging it in CPU memory ». Dernier détail, qui comptera plus loin : la désagrégation d'Infire ne fonctionne qu'en FP8, un format numérique compact sur 8 bits.

## Courir derrière les modèles, le coût que personne ne chiffre

Pour comprendre l'arrêt, il faut revenir à la naissance. En août 2025, Cloudflare [présentait Infire](https://blog.cloudflare.com/cloudflares-most-efficient-ai-inference-engine/) comme la réponse à un problème très concret. Sur ses serveurs installés en bordure de réseau, au plus près des utilisateurs, vLLM, le moteur open source de référence, « didn't allow us to fully utilize the GPUs at the edge ».

Les raisons étaient prosaïques. vLLM tournait sous gVisor, un bac à sable de sécurité, et pouvait consommer jusqu'à 2,5 cœurs de processeur. Le cas d'usage était modeste : Llama 3.1 8B, un petit modèle servi sur Workers AI, la plateforme d'inférence de Cloudflare. Le benchmark de l'époque donnait Infire jusqu'à 7 % plus rapide que vLLM 0.10.0, pour 25 % de CPU consommé contre 140 % à 250 % côté vLLM. Petit modèle, environnement contraint, gain mesurable : c'est exactement le cas où un moteur taillé sur mesure se justifie.

Puis le monde a bougé. Un peu plus d'un an plus tard, Cloudflare écrit qu'Infire « is a generation behind other popular inference engines » sur les nouveaux modèles et les nouvelles fonctions de service. L'exemple choisi est parlant. Kimi K3.1 Pro, sorti pendant la rédaction du billet, « grows from 1T to 2.8T parameters » par rapport à Kimi K2.5. Presque trois fois plus de paramètres d'une version à l'autre.

Chaque saut de ce genre oblige à porter une nouvelle architecture de modèle, à réécrire ou réajuster des noyaux GPU, puis à revalider toute la chaîne de service, désagrégation comprise. Multipliez par le nombre de familles de modèles que vos clients réclament. Vous obtenez une équipe qui ne fait plus que du portage.

![INLINE 1](https://storage.googleapis.com/wifirst-tech-blog.firebasestorage.app/images/cloudflare-infire-moteur-inference-maison-inline-1.png)
*Un moteur maison, c'est une équipe qui assemble à la main pendant que des modèles toujours plus gros arrivent sur le tapis.*

Tout opérateur réseau connaît ce film. Forker le firmware de ses bornes Wi-Fi pour gratter quelques points de performance, c'est séduisant le premier trimestre. Au troisième, chaque correctif du constructeur devient un portage à refaire à la main. On croyait gagner un sprint. On avait signé pour un marathon, sur une piste que quelqu'un d'autre redessine tous les trois mois.

Cloudflare apporte une nuance honnête : « Supporting Kimi K3.1 Pro in Infire may be routine for our AI agents ». L'entreprise s'est en effet servie d'agents IA pour régler ses noyaux GPU. Peut-être l'automatisation finira-t-elle par rendre ce portage bon marché. Mais le choix final parle de lui-même : même avec ces agents, Cloudflare ne prévoit pas d'utiliser Infire pour ses nouveaux déploiements de modèles.

```mermaid
flowchart LR
  A["Nouveau modèle publié<br/>ex. Kimi K3.1 Pro : 1T vers 2,8T paramètres"] --> B{"Quel moteur ?"}
  B -->|"Maison (Infire)"| C["Porter l'architecture<br/>+ noyaux GPU + désagrégation"]
  B -->|"Ouvert (vLLM, SGLang)"| D["Support par la communauté<br/>+ contributions en amont"]
  C --> E["Temps retiré à l'expérimentation"]
  D --> F["Dépendance à la feuille de route amont"]
```
*Deux façons de payer chaque nouveau modèle : en temps d'équipe, ou en dépendance à une communauté.*

Reste à lire correctement la suite, que plusieurs reprises de presse ont raccourcie. Certaines, dont TNW, en ont tiré que Cloudflare passait à SGLang et vLLM. Le billet ne dit pas cela. Il dit « we don't currently plan to use it for new model deployments ». Il dit aussi « we believe in building on open-source work and contributing improvements where we can », en citant SGLang et vLLM pour leurs larges communautés de contributeurs. Le moteur qui sert réellement les nouveaux modèles de Workers AI n'est pas nommé.

Un renoncement n'est pas une migration annoncée. Un DSI qui rédige un contrat doit savoir faire cette différence.

Ma lecture : le vrai coût d'un moteur propriétaire ne se mesure pas le jour de sa mise en production. Il se paie à chaque sortie de modèle qui suit. Ce coût n'apparaît dans aucun benchmark. Il apparaît dans le délai entre l'annonce d'un modèle et le jour où vous pouvez enfin l'utiliser.

## Le réseau, deuxième facture cachée

Reprenons l'image du cache KV comme mémoire de travail. Imaginez un cabinet où un premier juriste lit un dossier de trois cents pages et l'annote, avant de le confier à un confrère qui rédige la réponse. La désagrégation, c'est installer ces deux juristes dans deux immeubles différents. Le dossier annoté doit traverser la rue à chaque requête. Et ce dossier est lourd.

Cloudflare donne l'ordre de grandeur. Pour Kimi K2.7 Code, le cache d'un prompt de 8 000 jetons pèse environ 4,50 Go en BF16, un format sur 16 bits. Avec « eight independent 400 Gb/s InfiniBand links fully used », le transfert prend 11,2 ms en théorie, les temps réels dépendant d'autres facteurs. Le calcul tient : huit liens à 400 Gb/s font 400 Go/s, et 4,5 Go divisés par 400 Go/s donnent un peu plus de 11 ms.

Passons au FP8, puisque c'est le seul format que gère la désagrégation d'Infire. Cloudflare l'écrit ainsi : « Infire's disaggregation only supports FP8, halving those sizes and ideal times. » D'après mon calcul, cela donne environ 2,25 Go et 5,6 ms théoriques pour le même prompt.

Poussons l'exercice, en le balisant clairement : ce qui suit est un **calcul illustratif de ma part**, pas une mesure de Cloudflare. Un service qui encaisse 100 requêtes par seconde de 8 000 jetons en FP8 déplace en continu environ 225 Go/s entre l'étage prefill et l'étage decode. Cela représente environ 1,8 Tb/s de trafic interne soutenu, l'équivalent de quatre à cinq liens 400G saturés en permanence. Pas un octet de ce trafic ne va vers l'utilisateur.

C'est la ligne que les budgets IA oublient. On chiffre les GPU, l'électricité, parfois le refroidissement. Rarement le réseau est-ouest (celui qui relie les serveurs entre eux) capable d'encaisser ce flux sans broncher.

```mermaid
flowchart LR
  R["Routeur<br/>API compatible OpenAI"] --> P["Prefill<br/>8x H200, TP4/PP2"]
  R --> D["Decode<br/>8x H200, TP8/PP1"]
  P -->|"Cache KV FP8 : ~2,25 Go pour 8k jetons (calcul)<br/>RDMA via Mooncake Transfer Engine"| D
  P -.-|"Réseau privé obligatoire<br/>pas d'authentification applicative"| D
```
*Le chemin du cache KV dans la démonstration Cloudflare : tout se joue sur le lien entre les deux étages (volume indiqué : ordre de grandeur calculé, pas une mesure).*

Ce trafic ne passe pas par TCP. Il exige du RDMA, soit sur InfiniBand (le réseau historique des supercalculateurs), soit sur RoCE (RDMA over Converged Ethernet, la même logique portée sur Ethernet). [La documentation du connecteur Mooncake de vLLM](https://docs.vllm.ai/en/latest/features/mooncake_connector_usage/) donne le ton : protocole RDMA par défaut, et possibilité de mélanger ports InfiniBand et RoCE en désignant explicitement les interfaces.

Autrement dit, ce n'est pas un réglage applicatif. C'est un chantier d'exploitation système, qui descend jusqu'au module noyau `nvidia-peermem` à charger sur chaque machine (ou son alternative, DMA-BUF).

Bonne nouvelle, cette tuyauterie n'est pas propriétaire. [Mooncake](https://pytorch.org/blog/mooncake-joins-pytorch-ecosystem/), né chez Moonshot AI et à l'université Tsinghua, a rejoint l'écosystème PyTorch. Il est utilisé par Moonshot, Alibaba Cloud, Ant Group, JD.com, Tencent ou Meituan, et son Transfer Engine s'intègre à SGLang, vLLM et TensorRT-LLM. La brique réseau qu'utilisait Infire est donc disponible dans les deux grands moteurs ouverts. Avec, en prime, de l'observabilité.

Un avertissement de Cloudflare mérite d'être affiché au-dessus de chaque baie : « Infire's disaggregation has no application-layer authentication ». La consigne suit : « Make sure to keep the prefill/decode servers on a private network ». Traduction opérationnelle : rien, au niveau applicatif, ne vérifie qui parle aux serveurs de prefill et de decode. Toute la sécurité repose sur l'isolation du réseau. Cloudflare a le mérite de l'écrire. Votre prestataire le fera-t-il aussi clairement ?

Reste le paramètre le plus prosaïque : les délais de livraison. Selon [Dell'Oro Group](https://www.delloro.com/news/ai-back-end-networks-switch-sales-surpass-front-end-networks-for-the-first-time-in-2q2026/), au deuxième trimestre 2026, les ventes de commutateurs pour les réseaux back-end IA (ceux qui relient les GPU entre eux) ont dépassé pour la première fois celles du front-end. Ethernet y a encore creusé son avance. Le 800 Gb/s représente la grande majorité des livraisons Ethernet, et le 1,6 Tb/s est en échantillonnage avec une montée en volume au second semestre 2026. Surtout, le cabinet anticipe un marché limité par l'offre plutôt que par la demande, pour au moins un à deux ans.

Ma conclusion côté réseau : si vous internalisez tout ou partie de l'inférence, la commande réseau se décide avant celle des GPU, pas après. Et sauf contrainte particulière, je miserais sur Ethernet avec RoCE plutôt que sur InfiniBand. C'est là que se concentrent les volumes, donc la concurrence entre fournisseurs. Le connecteur Mooncake de vLLM sait travailler avec les deux, ce qui garde une porte de sortie.

![INLINE 2](https://storage.googleapis.com/wifirst-tech-blog.firebasestorage.app/images/cloudflare-infire-moteur-inference-maison-inline-2.png)
*Entre l'étage prefill et l'étage decode, des gigaoctets de cache par requête, sur un réseau qui doit rester privé.*

## 44 % plus rapide : un chiffre à lire à la loupe

C'est le chiffre qui a fait les titres. Infire serait jusqu'à environ 44 % plus rapide que SGLang en prefill, et environ 14 % en decode. Avant de le recopier dans un comité d'architecture, regardons ce qu'il couvre vraiment.

| Chiffre | Ce qui est affirmé | Périmètre | Vérifié indépendamment ? |
|---|---|---|---|
| Jusqu'à +7 % (2025) | Débit d'Infire face à vLLM 0.10.0 | Llama 3.1 8B, GPU H100 NVL, mesure Cloudflare | Non documenté dans les sources consultées |
| Jusqu'à ~+44 % (2026) | Débit de prefill face à SGLang 0.5.18 | Kimi K2.7 Code, 8x H200 par machine, fortes concurrences non chiffrées, benchmarks internes | Non, aucune reproduction publiée |
| Jusqu'à ~+14 % (2026) | Débit de decode face à SGLang 0.5.18 | Même périmètre | Non, aucune reproduction publiée |

Les benchmarks 2026 ont été exécutés par l'équipe Workers AI elle-même, sur un « standard set of internal benchmarks ». Les gains apparaissent à des « higher concurrency levels », sous forme de courbes de débit en fonction de la concurrence, sans valeurs chiffrées. Une seule combinaison modèle-matériel. Une version de SGLang figée à la date du test. Et aucune source indépendante n'a, à ce jour, reproduit ces mesures.

Notez au passage l'étalon qui glisse. En 2025, Infire se mesurait à vLLM ; en 2026, à SGLang. Modèles, GPU et versions ont changé entre-temps. Il n'y a aucune continuité à tirer entre le 7 % d'hier et les 44 % d'aujourd'hui.

Un autre chiffre circule dans les mêmes articles, et il faut le tenir soigneusement à l'écart des précédents. Cloudflare écrit : « After Workers AI shifted production traffic to disaggregated serving, p90 time per token fell by roughly 3x. » Le p90, c'est la valeur sous laquelle tombent 90 % des mesures : un indicateur de régularité, plus parlant qu'une moyenne. Le billet ne précise ni le moteur, ni le modèle, ni la date, ni la base de comparaison.

C'est donc un effet d'architecture, celui de la désagrégation. Pas un gain d'Infire sur un concurrent. Ce chiffre ne s'additionne à rien et ne se compare à rien d'autre dans le billet. Le site DiarioBitcoin relève d'ailleurs une tension que Cloudflare ne lève pas : Workers AI sert Kimi K2.7 Code en mode désagrégé, alors que l'entreprise n'annonce pas de nouveaux déploiements sous Infire. Quel moteur sert quoi ? On ne le sait pas.

Cloudflare avance enfin une thèse qui relativise tout ce débat de vitesse : « For many agent workloads, the agent makes multiple model and tool calls before returning a result to the user, hiding some of the model latency ». Pour beaucoup d'usages agentiques, l'API, les agents et leur outillage pèseraient donc davantage que la vitesse brute du moteur. Je partage largement cette lecture. Je note aussi que Cloudflare vend précisément cet outillage. Les deux peuvent être vrais en même temps.

![INLINE 3](https://storage.googleapis.com/wifirst-tech-blog.firebasestorage.app/images/cloudflare-infire-moteur-inference-maison-inline-3.png)
*Un benchmark interne pèse peu tant qu'il n'a pas été reproduit sur vos propres charges.*

## Six lignes pour votre prochain appel d'offres

Si je devais acheter de l'inférence demain, pour un parc de sites ou pour un service client, voici ce que j'ajouterais au cahier des charges. Aucune de ces lignes ne parle de Rust.

1. **Moteur et version nommés au contrat.** vLLM ou SGLang, avec une version minimale et un engagement de montée de version. Un *moteur optimisé maison* sans nom ni feuille de route est un signal d'alerte, pas un argument commercial.
2. **Délai de support des nouveaux modèles.** Une clause chiffrée : nombre maximal de semaines entre la sortie publique d'un modèle et sa disponibilité en production. C'est précisément la métrique sur laquelle Infire a décroché.
3. **Réversibilité.** API compatible OpenAI, aucun format de cache propriétaire, procédure documentée pour rebasculer vers un autre prestataire ou vers l'interne.
4. **Isolation entre étages.** Réseau privé et authentification entre prefill et decode. Demandez comment c'est fait, schéma à l'appui. Infire n'avait aucune authentification applicative à cet endroit.
5. **Observabilité du transfert de cache.** Le connecteur Mooncake de vLLM expose des métriques Prometheus : durée des transferts, volume d'octets, transferts échoués, caches expirés côté prefill. Exigez-les dans vos tableaux de bord, pas dans un rapport trimestriel.
6. **Benchmarks reproductibles.** Sur vos prompts, vos longueurs de contexte, vos niveaux de concurrence, chiffrés. Un chiffre vendor non reproduit reste une hypothèse.

Et lisez la documentation jusqu'au bout. Celle du connecteur Mooncake de vLLM liste elle-même des fonctions non supportées, comme la préemption, et au moins une fonction étiquetée expérimentale (HiSparse). L'open source ne dispense pas de vérifier le périmètre. Il permet de le faire.

## Verdict : l'avantage n'est pas dans le moteur

Cloudflare a fait un choix sain, et l'a documenté avec une franchise rare chez un vendor. Construire Infire en 2025 avait du sens : petit modèle, GPU sous-utilisés, contrainte de bac à sable. Le mettre de côté en 2026 en a tout autant. Publier le code plutôt que l'enterrer relève même d'une certaine élégance.

Ma position est nette. Pour un acheteur d'IA en B2B, un moteur d'inférence propriétaire est un passif tant qu'on n'a pas l'équipe et la volonté de suivre chaque génération de modèles. La valeur se déplace vers trois couches que l'on contrôle vraiment : le réseau qui transporte le cache, l'observabilité qui le surveille, et les contrats qui garantissent la sortie. Si Cloudflare, avec ses moyens et des agents IA capables de régler des noyaux GPU, ne prévoit plus d'utiliser son moteur pour ses nouveaux modèles, la plupart d'entre nous n'ont aucune raison de se lancer dans cette course.

### Ce que je ne conclus pas

- **Qu'Infire soit à déployer.** C'est une implémentation de référence, sans authentification applicative entre étages, que son auteur ne prévoit plus d'utiliser pour de nouveaux modèles.
- **Que les 44 % se transposent chez vous.** Ils valent pour Kimi K2.7 Code, des machines 8x H200 et une désagrégation en FP8, à des niveaux de concurrence non publiés.
- **Que le gain d'environ 3x sur le p90 revienne à Infire.** Le billet ne l'attribue à aucun moteur.
- **Que vLLM ou SGLang soient *meilleurs*.** L'abandon d'un moteur maison renseigne sur le coût de la maintenance, pas sur la supériorité technique des alternatives.

La bonne question n'est donc pas *quel moteur est le plus rapide*. C'est : qui le maintiendra quand le prochain modèle triplera de taille ?

_Vues personnelles, pas position Wifirst._

## Sources

1. Cloudflare — *Open-sourcing Infire: Lessons from building an inference engine in Rust* (2026-12-11) — https://blog.cloudflare.com/open-sourcing-infire
2. The Next Web — *Cloudflare open-sources Infire, its AI engine, as new models outpace it* (2026-12-11) — https://thenextweb.com/news/cloudflare-open-sources-infire-rust-inference-engine
3. Unite.ai — *Cloudflare open-sources Infire as a research reference implementation* (2026-12-11) — https://www.unite.ai/cloudflare-open-sources-infire-as-a-research-reference-implementation/
4. GitHub — *cloudflareresearch/infire* (consulté le 2026-12-14) — https://github.com/cloudflareresearch/infire
5. Cloudflare — *How we built the most efficient inference engine for Cloudflare's network* (2025-08-27, mis à jour 2026-07-15) — https://blog.cloudflare.com/cloudflares-most-efficient-ai-inference-engine/
6. DiarioBitcoin — *Cloudflare libera Infire para investigación y deja de priorizar su motor propio* (2026-12-11) — https://www.diariobitcoin.com/tecnologia/cloudflare-libera-infire-para-investigacion-y-deja-de-priorizar-su-motor-propio/
7. PyTorch Foundation — *Mooncake Joins PyTorch Ecosystem* (mis à jour 2026-07-23) — https://pytorch.org/blog/mooncake-joins-pytorch-ecosystem/
8. vLLM — *Mooncake connector usage* (documentation, version latest au 2026-12-14) — https://docs.vllm.ai/en/latest/features/mooncake_connector_usage/
9. Dell'Oro Group — *AI back-end networks switch sales surpass front-end for the first time in 2Q2026* (2026-09-03) — https://www.delloro.com/news/ai-back-end-networks-switch-sales-surpass-front-end-networks-for-the-first-time-in-2q2026/
