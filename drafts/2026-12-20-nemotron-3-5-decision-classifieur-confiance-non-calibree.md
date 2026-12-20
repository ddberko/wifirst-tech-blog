## La nuit des micro-décisions

Il est trois heures du matin dans un centre de supervision réseau. Un hôtel signale que le Wi-Fi de son aile nord ne répond plus. La même alarme de switch remonte pour la troisième fois en une heure. Et un client écrit au support un message étrangement formulé, truffé d'instructions qui ne lui ressemblent pas.

Aucune de ces situations ne réclame du génie. Elles réclament un choix. Quelle équipe ? Doublon ou incident neuf ? Message piégé ou simple maladresse ? Réveiller l'astreinte, ou laisser l'automate dérouler ?

Opérateurs, DSI, intégrateurs : tous ceux qui supervisent des parcs d'hôtels, de magasins, de bureaux ou de résidences étudiantes branchent aujourd'hui des agents IA dans ces boucles. Une habitude coûteuse s'est installée en route. On confie chacun de ces micro-choix à un grand modèle de langage génératif (LLM), qui rédige plusieurs secondes de prose là où il suffisait de cocher une case. À l'échelle d'un parc entier, la facture comme la latence deviennent un sujet d'architecture.

Le 15 décembre, NVIDIA a publié Nemotron 3.5 Decision, un modèle ouvert de 8 milliards de paramètres qui ne génère pas de texte. Il choisit, et rend une probabilité pour chaque option. C'est la brique qui manquait aux boucles d'agents. C'est aussi un piège, que NVIDIA signale elle-même en une phrase dans sa documentation : la confiance affichée n'est pas une probabilité calibrée. Le modèle tranche vite. Il ne sait pas quand il se trompe.

## Un modèle qui ne parle pas : il aiguille

Pensez à un aiguilleur de gare. Il ne conduit pas les trains, il ne rédige aucun rapport de voyage. Il regarde ce qui arrive, consulte une liste fermée de voies possibles et bascule le levier en quelques instants. Demander à un LLM génératif de router un ticket, c'est faire descendre le conducteur du TGV de sa cabine pour qu'il actionne lui-même l'aiguillage. Il y arrive. Mais il coûte cher, et le train attend.

Nemotron 3.5 Decision joue l'aiguilleur. D'après [l'annonce de NVIDIA](https://developer.nvidia.com/blog/?p=126405), c'est un modèle dense (tous ses paramètres travaillent à chaque requête) d'environ 8 milliards de paramètres, 8,49 milliards selon [Unite.ai](https://www.unite.ai/nvidia-releases-nemotron-3-5-decision-for-structured-agent-choices/), issu de la lignée Ministral-3-8B. Il prend trois entrées. Un état, sous forme de texte ou de JSON, qui décrit la situation. Une question. Et une liste d'options fermées : un choix dans une liste, un oui/non, ou une note sur une grille ordonnée. En sortie, aucune phrase. Un objet JSON qui attribue une probabilité à chaque option, renvoyé d'un bloc, sans streaming.

Pour l'intégration, ce format change tout. L'orchestrateur n'a plus à interpréter une réponse libre ni à prier pour que le modèle respecte le schéma demandé. Il reçoit une distribution chiffrée et peut y appliquer une règle simple : au-dessus d'un seuil, on agit ; en dessous, on escalade. Unite.ai cite le cas d'école d'un ticket classé sur trois axes (équipe, urgence, sévérité) en une seule requête.

Deux modes coexistent, et la nuance compte. Le mode « accuracy », activé par défaut, relit l'état complet à chaque question posée. Le mode « throughput » le lit une seule fois pour enchaîner plusieurs questions, ce qui économise du calcul quand on interroge le modèle à répétition sur le même incident. La [model card Hugging Face](https://huggingface.co/nvidia/NVIDIA-Nemotron-3.5-Decision-8B-NVFP4) prévient pourtant que ce mode rapide peut modifier les prédictions et dégrader la précision selon la tâche. Gardez ce détail en tête : il pèse lourd dans la lecture des benchmarks.

![INLINE 1](https://storage.googleapis.com/wifirst-tech-blog.firebasestorage.app/images/nemotron-3-5-decision-classifieur-confiance-non-calibree-inline-1.png)
*À chaque embranchement, une probabilité par voie : le classifieur aiguille, il ne conduit pas.*

## 18 ms ou 98 ms ? Lire les chiffres sans se raconter d'histoires

Deux chiffres de latence circulent. Ils ne mesurent pas la même chose.

NVIDIA annonce environ 18 millisecondes médianes par décision, mesurées en local sur une carte RTX PRO 6000. C'est un chiffre constructeur, obtenu sur le matériel du constructeur. [Artificial Analysis](https://artificialanalysis.ai/articles/nvidia-nemotron-3-5-decision), qui teste de façon indépendante, relève 98 millisecondes par tâche en moyenne sur un service hébergé chez DeepInfra, encore en préversion. Le modèle y tournait au format NVFP4, un encodage des poids sur 4 bits taillé pour les GPU récents de NVIDIA. Ce résultat le classe 4e plus rapide de l'index, quand la médiane des modèles de décision testés s'établit à 206 millisecondes.

Médiane contre moyenne, carte locale contre service hébergé : ce sont deux protocoles, pas deux mesures concurrentes du même objet. Inutile de choisir lequel croire. La bonne lecture tient en une phrase : selon l'endroit où il tourne, ce modèle tranche en quelques dizaines à une centaine de millisecondes, là où un LLM en mode raisonnement se compte en secondes.

Côté précision, le tableau est plus nuancé. Sur le Decision Index v2.1 d'Artificial Analysis, Nemotron 3.5 Decision obtient 66. C'est un score ex æquo en tête des modèles à poids ouverts de moins de 10 milliards de paramètres, aux côtés d'Elephant 9B, Jev 1.14 et Gemini Decision 1, et devant GPT-6 Luna (Decisions), à 60. [OrcaRouter](https://www.orcarouter.ai/blog/nemotron-3-5-decision-8b-launch-explained), éditeur d'un produit de routage, donc à lire avec recul, replace ce 66 dans le classement global : 22e sur 34, pour une médiane à 68 et un meilleur score autour de 79. Premier de sa catégorie de poids, milieu de peloton toutes tailles confondues. Une autre édition du Decision Index (0.4.1) signale par ailleurs une chute sur des tests privés hors domaine.

Trois détails d'ingénierie méritent votre attention avant tout pilote.

- **Le mode mesuré n'est pas le mode par défaut.** Les deux scores d'Artificial Analysis ont été obtenus en mode throughput. Aucun score indépendant n'est publié en mode accuracy, celui que vous utiliserez si vous ne touchez à rien.
- **Le matériel conditionne le profil.** La version NVFP4 (environ 7,09 Go de poids) cible l'architecture Blackwell. Sur un parc existant, ce sera plutôt la version BF16, en 16 bits (environ 17 Go), qui tourne dès la génération Ampere, avec Hopper recommandé. Les 18 millisecondes ne voyagent pas avec vous.
- **Les entrées trop longues sont rejetées, pas tronquées.** Le contexte monte à 131 072 tokens, mais les exemples fournis pour les moteurs d'inférence vLLM et SGLang sont réglés à 32 768. Un état JSON qui gonfle un soir de panne générale, et la décision échoue au lieu de se dégrader proprement.

Dernier point, rarement relevé. Malgré plus de 19 millions de lignes d'entraînement, la model card indique qu'aucun jeu de test held-out séparé (des exemples mis de côté, jamais vus pendant l'entraînement) n'a été utilisé pour cette version. L'évaluation hors distribution, c'est donc vous qui la ferez.

## Le juge à 700 millisecondes

Pour comprendre où ce modèle s'emboîte, il faut regarder un autre outil NVIDIA, sorti en août : [Switchyard](https://developer.nvidia.com/blog/route-ai-agent-workloads-across-models-with-nvidia-nemo-switchyard). C'est une bibliothèque et un proxy open source, écrits en Rust, qui routent les appels d'un agent vers le bon modèle. Le principe : envoyer la question facile au petit modèle bon marché, réserver la difficile au modèle « frontier », le plus puissant et le plus cher.

Pour décider qui traite quoi, plusieurs routeurs de Switchyard (« LLM classifier », stage, escalation) s'appuient sur un LLM utilisé comme juge. Le [benchmark publié par LangChain](https://langchain.com/blog/switchyard-agent-routing-benchmark) montre la promesse et son revers. En mode escalation, avec Nemotron 3.5 Lightning en première ligne et Opus 4.8 en recours, le coût baisse de 74 %, au prix de six points de précision (80,0 % contre 86,0 %), avec environ 7 % des appels envoyés au frontier. Mais le juge ajoute environ 700 millisecondes par tour. Et il pèse à lui seul 21,2 % de la dépense routée.

Ce juge, c'est précisément la brique qu'un classifieur dédié viserait. Remplacer 700 millisecondes de génération par quelques dizaines de millisecondes de classification, c'est rendre l'aiguillage presque invisible, en temps comme en budget. NVIDIA l'écrit : Decision peut servir de classifieur dans Switchyard, et ServiceNow déclare l'utiliser dans sa plateforme Arc, avec Switchyard.

```mermaid
flowchart LR
    A["Agent"] --> R{"Routeur Switchyard"}
    R -->|"Aujourd'hui"| J["Juge LLM générique : environ 700 ms par tour (mesure LangChain)"]
    R -.->|"Piste annoncée par NVIDIA, config non documentée"| D["Classifieur Decision 8B : 18 ms (NVIDIA, local) à 98 ms (Artificial Analysis, hébergé)"]
    J --> M["Modèle cible : petit modèle ou frontier"]
    D --> M
    style J fill:#5c3a3a,stroke:#cc3333,stroke-width:2px,color:#fff
    style D fill:#2a503a,stroke:#33cc33,stroke-width:2px,color:#fff
    style R fill:#3a4b5c,stroke:#00a8cc,stroke-width:2px,color:#fff
```
*Le chemin de latence du routage : le juge génératif d'aujourd'hui, et la place qu'un classifieur dédié pourrait prendre.*

Deux garde-fous de lecture, toutefois. Le -74 % de LangChain mesure un juge LLM générique, pas Decision : personne n'a encore publié ce benchmark avec Decision dans la boucle. Et je n'ai trouvé aucune documentation ni configuration Switchyard dédiée à Decision. Le lien est affirmé par NVIDIA et relayé par la presse ; il n'est pas encore outillé publiquement.

L'analyste Nick Patience, chez [Futurum](https://futurumgroup.com/insights/who-decides-which-model-runs-nvidia-would-like-a-say/), fournit le bon cadre, même si sa note porte sur Lightning et Switchyard plutôt que sur Decision. D'abord, mesurer la part d'appels qui exigent vraiment un raisonnement frontier : il avance l'hypothèse de 10 à 20 %, qu'il juge typique d'agents bien instrumentés. Ensuite, constater que le routeur ne fournit ni attribution par étape ni piste d'audit. Enfin, traiter les résultats partenaires comme une borne haute, pas comme une moyenne. Il souligne aussi la dépendance au silicium NVIDIA que ce type d'empilement installe.

## Une confiance qui n'est pas une probabilité

Voici la phrase qui devrait figurer en tête de chaque dossier d'architecture : « Confidence is not a calibrated probability of correctness. » Elle n'est pas d'un concurrent ni d'un analyste grincheux. Elle est de NVIDIA, dans sa propre model card.

Imaginez un thermomètre sorti d'usine sans avoir jamais été étalonné. Il affiche 38,5. L'aiguille ne tremble pas, la lecture est nette. Mais rien ne garantit que ce 38,5 corresponde à une vraie fièvre plutôt qu'à un 37 bien portant. L'instrument est cohérent avec lui-même. Il n'est pas aligné sur le monde.

Un modèle calibré, c'est un modèle dont les 0,9 tiennent parole : sur cent décisions annoncées à 0,9, environ quatre-vingt-dix sont justes. Decision ne promet pas cela. Son score permet de classer les options entre elles, ce qui est déjà précieux. Il ne dit pas à quelle fréquence le modèle a raison quand il affiche ce score.

La conséquence pour toute architecture d'escalade est directe. Écrire « au-dessus de 0,8, action automatique ; en dessous, un humain », c'est poser un seuil sur une échelle dont personne n'a vérifié la graduation. Tant qu'on ne l'a pas calibré sur ses propres labels et son propre trafic, ce seuil n'est pas un contrôle. C'est un pari.

![INLINE 2](https://storage.googleapis.com/wifirst-tech-blog.firebasestorage.app/images/nemotron-3-5-decision-classifieur-confiance-non-calibree-inline-2.png)
*Une aiguille nette sur une graduation floue : tant qu'il n'est pas calibré, un score de confiance reste un pari.*

La méthode n'a rien d'exotique. Elle demande de la discipline.

1. **Constituer un jeu de labels issu du trafic réel** : tickets, alarmes, messages entrants, avec la décision qu'un technicien expérimenté aurait prise.
2. **Tracer une courbe précision/rappel par type de décision.** Router un ticket et bloquer un message n'ont ni le même coût d'erreur, ni la même distribution de cas.
3. **Fixer un seuil par classe de risque**, jamais un seuil global. Un doublon d'alarme mal fusionné se rattrape ; une injection ignorée, beaucoup moins.
4. **Maintenir un échantillonnage humain continu**, y compris sur les décisions passées en automatique, pour repérer la dérive.
5. **Tout rejouer à chaque changement** : nouvelle version du modèle, bascule du mode accuracy au mode throughput, migration de BF16 vers NVFP4. Chacun de ces gestes peut déplacer les probabilités.

Reste l'auditabilité. Futurum constate que le routeur ne fournit ni attribution par étape ni piste d'audit : il faut donc la construire soi-même. Chaque décision du classifieur doit être journalisée avec l'état soumis, les options, les probabilités, le seuil appliqué et l'issue retenue. Ce journal sert trois fois : à l'audit, à l'analyse post-incident, et à nourrir la recalibration suivante.

Voici la boucle telle que je la dessinerais dans un NOC (Network Operations Center, le centre de supervision réseau).

```mermaid
flowchart LR
    E["Événement NOC : ticket, alarme, sortie d'outil"] --> D["Decision 8B : état + question + options"]
    D -->|"probabilité par option"| S{"Seuil calibré sur labels maison"}
    S -->|"confiance au-dessus du seuil"| A["Action automatique"]
    S -->|"confiance sous le seuil"| L["LLM frontier ou humain"]
    A --> J[("Journal d'audit")]
    L --> J
    J -.->|"labels et rejeu"| C["Recalibrage du seuil"]
    C -.-> S
    style S fill:#4a2b2b,stroke:#cc0000,stroke-width:2px,color:#fff
    style J fill:#2b3a42,stroke:#00a8cc,stroke-width:2px,color:#fff
```
*La boucle de décision : le seuil n'a de valeur que s'il est recalibré en continu à partir du journal.*

## Un tamis, pas un mur

Le cas partenaire le plus parlant pour un opérateur réseau vient de Thoughtworks, sur un benchmark d'assistant bancaire. Decision y sert de filtre contre l'injection de prompt, cette technique qui consiste à cacher des instructions malveillantes dans un contenu que l'agent va lire. Résultat déclaré : 59 injections cachées détectées sur 66, soit 89 %, et 72 cas de données sensibles repérés sur 72. Le tout en 0,48 seconde par message, contre 14,2 secondes pour Nemotron 3.5 Lightning en mode raisonnement. Un facteur d'environ 30.

Lisez ce chiffre deux fois. Comme le relève [Lets Data Science](https://letsdatascience.com/news/nvidia-releases-open-nemotron-35-decision-model-for-agents-b861f890), la comparaison oppose un classifieur à un modèle qui raisonne, pas à un autre classifieur de taille comparable. Et surtout, 89 %, cela veut dire 7 injections manquées sur 66. Dans un NOC dont l'agent lit des tickets clients et des journaux d'équipements, sept portes ouvertes sur soixante-six, ce sont sept occasions pour un attaquant de piloter l'agent à sa place.

Les autres témoignages vont dans le même sens. CrowdStrike déclare +15 % de précision relative sur le tri de détections cyber après fine-tuning, pour environ un cinquième du calcul. SAP annonce 98,7 % de décisions correctes sur 4 062 cas mis de côté dans un flux invoice-to-pay (de la réception de facture au paiement). Par mon calcul, cela laisse tout de même environ 53 erreurs.

Docusign voit son score F1 (qui combine précision et rappel) passer de 66,5 à 82,2 après une adaptation LoRA courte, un réentraînement léger qui ne touche qu'une petite fraction des paramètres. Harvey évoque « le moins de faux positifs parmi les modèles comparés », sans jeu de comparaison publié.

Tous ces chiffres sont auto-déclarés, sur les données propres de chaque partenaire, et NVIDIA précise elle-même qu'ils ne sont pas comparables d'une tâche à l'autre. Ils disent une chose utile : ajusté sur des données métier, le modèle progresse nettement. Ils ne disent pas ce qu'il fera sur les vôtres.

La model card, d'ailleurs, ne laisse aucune ambiguïté. Decision « ne remplace pas les modèles de sécurité/guardrails dédiés ». C'est l'application qui porte les seuils et qui exécute les issues : laisser passer, bloquer, envoyer en revue humaine. Et l'intégration « requiert des tests additionnels sur données propres ». Traduction opérationnelle : un premier tamis rapide, placé devant un vrai mur de défense. Jamais à sa place.

![INLINE 3](https://storage.googleapis.com/wifirst-tech-blog.firebasestorage.app/images/nemotron-3-5-decision-classifieur-confiance-non-calibree-inline-3.png)
*Défense en profondeur : le classifieur trie vite en première ligne, un garde-fou dédié rattrape ce qui passe à travers.*

## Ma position : brancher le classifieur, pas lui confier les clés

Je suis convaincu que le motif est le bon. La majorité des décisions d'un orchestrateur d'infrastructure sont des choix fermés, et les confier à un modèle génératif relève du gaspillage. Un classifieur ouvert qui tourne en local coche trois cases qui comptent pour un opérateur. La latence, d'abord, qui passe de plusieurs secondes à quelques dizaines ou centaines de millisecondes. Le coût, ensuite : 8 milliards de paramètres, environ 7 Go en NVFP4. La souveraineté, enfin, puisque les poids sont ouverts et que les données d'exploitation ne quittent pas la maison. Contrepartie assumée : une dépendance renforcée au silicium NVIDIA.

Dans un NOC, les candidats se listent vite, et je les donne comme des hypothèses à tester, pas comme des déploiements. Classer un ticket par équipe, urgence et sévérité. Dédoublonner des alarmes. Choisir l'outil ou l'API de diagnostic à appeler. Filtrer les injections dans les entrées venues des clients et des journaux. Décider si un agent peut agir seul ou doit passer la main à un humain.

Mais je ne brancherais rien en production sans trois préalables.

**Le premier est juridique.** La licence affichée par la model card, par les [conditions NGC](https://catalog.ngc.nvidia.com/orgs/nim/nvidia/models/nemotron-3.5-decision-8b/-/governing-terms) et par Artificial Analysis est l'OpenMDW 1.1. Elle autorise l'usage commercial et non commercial, à condition de conserver les mentions de copyright et le fichier NOTICE. Mais le checkpoint hérite de Nemotron-Labs-Diffusion-8B, sous NVIDIA Nemotron Open Model License, et de Ministral-3-8B, sous Apache 2.0. Un quick-start sur build.nvidia.com cite encore la Nemotron Open Model License, et ni l'annonce NVIDIA ni Techzine ne nomment la licence. Avant la production, le juridique lit les fichiers LICENSE et NOTICE du dépôt. Pas la page produit.

**Le deuxième est méthodologique** : la calibration décrite plus haut, par classe de risque, rejouée à chaque changement. Je commencerais en mode « shadow ». Le classifieur décide en parallèle, sans agir, pendant que les équipes et l'automatisation existante continuent de trancher. On compare, on trace les courbes, et on n'ouvre l'automatique que sur les classes à faible risque où le score s'est montré fiable.

**Le troisième est architectural** : un garde-fou dédié reste en place derrière le filtre, et chaque décision est journalisée. Défense en profondeur, toujours.

Les LLM génératifs ont habitué nos équipes à des modèles qui parlent. La prochaine génération d'agents d'infrastructure reposera sur des modèles qui tranchent : vite, pour presque rien, et parfois à tort avec un aplomb parfait. Nemotron 3.5 Decision ne résout pas ce problème. Il le rend impossible à ignorer. Le modèle, n'importe qui peut le télécharger. L'étalon, c'est à chacun de le construire.

## Sources

1. NVIDIA Developer Blog, annonce Nemotron 3.5 Decision (15 décembre 2026) : https://developer.nvidia.com/blog/?p=126405
2. Hugging Face, model card NVIDIA-Nemotron-3.5-Decision-8B-NVFP4 : https://huggingface.co/nvidia/NVIDIA-Nemotron-3.5-Decision-8B-NVFP4
3. NVIDIA NGC, governing terms Nemotron 3.5 Decision 8B : https://catalog.ngc.nvidia.com/orgs/nim/nvidia/models/nemotron-3.5-decision-8b/-/governing-terms
4. Artificial Analysis, Decision Index et mesures Nemotron 3.5 Decision : https://artificialanalysis.ai/articles/nvidia-nemotron-3-5-decision
5. Unite.ai, NVIDIA Releases Nemotron 3.5 Decision for Structured Agent Choices : https://www.unite.ai/nvidia-releases-nemotron-3-5-decision-for-structured-agent-choices/
6. Techzine, NVIDIA launches Nemotron 3.5 Decision for rapid agent selection : https://www.techzine.com/news/analytics/146613/nvidia-launches-nemotron-3-5-decision-for-rapid-agent-selection/
7. Lets Data Science, NVIDIA releases open Nemotron 3.5 Decision model for agents : https://letsdatascience.com/news/nvidia-releases-open-nemotron-35-decision-model-for-agents-b861f890
8. OrcaRouter, Nemotron 3.5 Decision 8B launch explained (éditeur de routage, à pondérer) : https://www.orcarouter.ai/blog/nemotron-3-5-decision-8b-launch-explained
9. NVIDIA Developer Blog, Route AI agent workloads across models with NVIDIA NeMo Switchyard (août 2026) : https://developer.nvidia.com/blog/route-ai-agent-workloads-across-models-with-nvidia-nemo-switchyard
10. LangChain, Switchyard agent routing benchmark (août 2026) : https://langchain.com/blog/switchyard-agent-routing-benchmark
11. Futurum Group (Nick Patience), Who decides which model runs? NVIDIA would like a say (porte sur Lightning et Switchyard) : https://futurumgroup.com/insights/who-decides-which-model-runs-nvidia-would-like-a-say/

---

_Vues personnelles, pas position Wifirst._
