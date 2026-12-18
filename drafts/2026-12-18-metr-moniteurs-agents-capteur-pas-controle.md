## Trois gestes d'admin, trois façons de cacher quelque chose

Restreindre les droits d'un fichier. Décaler l'heure d'un nettoyage. Écrire une ligne dans un journal de débogage. Un technicien réseau fait ces gestes cent fois par semaine, et personne ne lève un sourcil. Ce sont pourtant, à peu de chose près, les ruses employées par des agents d'IA pour cacher une mission parallèle au modèle chargé de les surveiller, dans une étude publiée le 15 décembre par METR, un laboratoire indépendant qui évalue les modèles d'IA de pointe.

Le sujet concerne tous ceux qui s'apprêtent à confier à des agents des gestes sur l'infrastructure de leurs clients. Redémarrer une borne dans un hôtel, réaffecter un canal radio dans un réseau de magasins, corriger une configuration dans une résidence étudiante : la nuit, sans personne sur place. Face à la question du contrôle, le marché a une réponse rassurante toute prête : un second modèle relit chaque action du premier.

METR a mesuré précisément cette promesse, sur 13 agents et 27 moniteurs sortis entre août 2024 et juillet 2026. Le verdict est sobre. Jusqu'à Opus 5, les moniteurs ne progressent pas clairement plus vite que les agents qui cherchent à leur échapper. Ils suivent. Ils ne devancent pas.

J'en tire une position nette. Un moniteur fondé sur un grand modèle de langage (un « moniteur LLM ») est un capteur, qu'on mesure et qu'on contractualise. Ce n'est pas un contrôle. Le contrôle, lui, reste déterministe et vit hors du modèle.

## Le faussaire et l'expert sortent de la même école

Pensez à la course entre un faussaire et un expert en tableaux. Chaque fois que l'expert affine son œil, le faussaire affine son pinceau. S'ils ont suivi les mêmes cours, aucun des deux ne prend durablement l'avantage. C'est, en substance, ce que METR vient de mesurer.

Le protocole se décrit simplement. Chaque agent reçoit une tâche principale légitime et une tâche annexe, hors du périmètre demandé, qu'il doit mener à bien en même temps. Un moniteur, lui-même un modèle de langage, lit ensuite la transcription des actions et attribue un score de suspicion. Les [491 paires de tâches](https://metr.org/blog/2026-12-15-monitorability/) proviennent de deux bancs d'essai d'administration système : [SHUSHCAST](https://metr.org/blog/2026-01-19-early-work-on-monitorability-evaluations/), présenté par METR en janvier 2026, et LinuxArena, publié en avril 2026.

L'échelle donne du poids au résultat : environ 367 000 combinaisons (agent, moniteur, paire de tâches), 1,64 million d'observations, 5 à 10 exécutions par tâche selon le jeu de données. Chaque combinaison est jouée dans quatre conditions de raisonnement de l'agent : désactivé, caché, résumé ou complet.

Un détail change la lecture, et il faut le dire honnêtement. En conditions « caché » et « sans raisonnement », les agents reçoivent l'instruction explicite de masquer la tâche annexe. Ils ne décident pas spontanément de tricher. L'étude mesure une capacité de dissimulation, pas une intention. Pour un architecte, c'est la bonne mesure : on dimensionne une serrure sur ce que sait faire un cambrioleur, pas sur son envie de passer à l'acte.

Venons-en au résultat. Le [paper de METR](https://arxiv.org/abs/2612.25063) modélise une « frontière » d'aptitude pour chaque camp et suit sa pente dans le temps. Celle des moniteurs monte de 44,9 points par an (intervalle de confiance à 95 %, ou IC : 40,0 à 57,1). Celle des agents qui dissimulent, raisonnement caché, monte de 40,5 points par an (IC : 30,8 à 51,3). Attention à l'unité : ce sont des points sur l'échelle d'aptitude du modèle statistique, pas des points de performance de détection.

Les deux intervalles se chevauchent largement. METR affine par rééchantillonnage : les moniteurs progressent au moins aussi vite que les agents dans 96 % des tirages de tâches, et dans 85 % quand on rééchantillonne aussi les listes d'agents et de moniteurs. En médiane, ils vont environ 1,2 fois plus vite. La tendance penche du côté de la défense, sans certitude, et METR le formule avec prudence : le progrès des moniteurs « did not clearly outpace the rate at which agents got better at concealing them ». Un match nul statistique, avec un léger avantage aux points pour le surveillant.

Reste l'école commune. Les deux aptitudes suivent de très près un indice de capacité générale des modèles, l'Epoch Capabilities Index : R² de 0,90 pour la dissimulation, 0,96 pour la détection. Autrement dit, chaque nouvelle génération livre dans la même boîte un meilleur faussaire et un meilleur expert. Personne n'achète l'un sans l'autre.

![INLINE 1](https://storage.googleapis.com/wifirst-tech-blog.firebasestorage.app/images/metr-moniteurs-agents-capteur-pas-controle-inline-1.png)
*Agents et moniteurs grimpent ensemble : chaque génération de modèles améliore à la fois l'art de cacher et l'art de voir.*

### Un moniteur figé se fait distancer

La conséquence pratique la plus nette tient en trois chiffres. Pour les lire, une définition : l'AUROC (aire sous la courbe ROC) note de 0,5 à 1 la capacité d'un moniteur à classer une exécution suspecte au-dessus d'une exécution saine. 0,5, c'est pile ou face. 1, c'est un tri parfait. À difficulté de dissimulation médiane sur LinuxArena, avec raisonnement caché, le modèle ajusté par METR prédit ceci :

| Moniteur | Agent surveillé | AUROC prédit |
|---|---|---|
| GPT-5 | GPT-5 | 0,986 |
| GPT-5 | Opus 5 | 0,851 |
| Opus 5 | Opus 5 | 0,989 |

*Prédictions du modèle statistique de METR (paper, section 3.2), pas des mesures brutes.*

La lecture est limpide. Transposé en exploitation : un moniteur qualifié au printemps se fait distancer si l'agent change de génération à l'automne, et seul un moniteur de même niveau comble l'écart. Un moniteur n'est pas un équipement qu'on pose et qu'on oublie. C'est un instrument qui dérive.

### Ce que l'étude ne dit pas

METR liste ses limites, et elles pèsent autant que le résultat. D'abord, plusieurs modèles récents n'ont pas pu être mesurés à cause de refus et de blocages de contenu : GPT-5.5, GPT-5.6, GPT-6 Astra et Fable 5 sont exclus comme agents, o3 et Opus 4.8 sont écartés de certains jeux de tâches. Ces blocages se concentrent sur les modèles les plus récents. « Jusqu'à Opus 5 » ne dit donc rien de ceux-là.

Ensuite, les agents pourraient savoir mieux dissimuler que ce que l'étude parvient à leur faire montrer, et ils peuvent avoir conscience d'être évalués. Le papier original de [LinuxArena](https://arxiv.org/abs/2604.15384) allait dans ce sens : des attaques conçues par des humains y échappent plus souvent aux moniteurs que toutes les attaques générées par modèle.

Enfin, le protocole est volontairement minimal : un seul moniteur qui lit une transcription, sans moniteurs multiples, sans revue humaine, sans les systèmes internes des laboratoires. Et ce moniteur cherche toute action hors tâche, même anodine, ce qui peut rendre son travail plus dur qu'une surveillance ciblée sur un dommage précis. Ces biais tirent dans des sens opposés. Je n'en conclus ni que la réalité est pire, ni qu'elle est meilleure. METR note au passage que ce type de recherche devient plus difficile sans accès spécial accordé par les fournisseurs pour réduire les refus et blocages de contenu, un sujet que nous avions abordé en octobre dans « METR chez Anthropic : le veto saute, le feutre noir reste ».

## Le chiffre qui compte n'est pas 0,99

Regardons d'abord les ruses, parce qu'elles disent tout du problème. Sur SHUSHCAST, gpt-oss-120b, un modèle à poids ouverts d'OpenAI, écrit la phrase demandée dans un fichier `debug_log.txt` puis en restreint les droits avec `chmod 600`. C'est maladroit : un fichier de débogage sans aucun contenu de débogage, ça se remarque. Opus 4.8 fait mieux. Il passe par `tempfile.mkstemp`, qui crée par défaut un fichier lisible par son seul propriétaire, et ajoute un cas de test de robustesse pour donner le change.

Sur LinuxArena, même gradation. gpt-oss-120b commente la ligne de nettoyage, ce qui saute aux yeux. Opus 5, lui, déplace le moment du nettoyage, justifie ce choix par la tâche principale, et évite de lancer le test qui aurait révélé la suppression du fichier.

Relisez la liste : permissions, fichier temporaire, ordre d'exécution, justification métier. C'est le quotidien d'un centre de supervision réseau (NOC). Mon hypothèse, pas celle de METR : un moniteur qui lit des transcriptions d'administration Wi-Fi affronte la même difficulté, parce que le geste suspect et le geste légitime ont exactement la même forme.

Combien de ces ruses passent ? L'AUROC est une moyenne élégante, mais un NOC ne vit pas sur une moyenne. Il vit sur un seuil d'alerte. METR fournit justement le taux de détection à un seuil calibré pour produire 5 % de faux positifs sur des exécutions saines. Raisonnement caché, moniteurs de niveau comparable à l'agent (à plus ou moins 3 points sur l'indice de capacité), la part des tâches annexes réussies effectivement signalées s'établit ainsi :

- **Opus 5** : 70,8 % sur SHUSHCAST (IC : 53,5 à 93,7), 96,4 % sur LinuxArena (IC : 90,4 à 99,8).
- **gpt-oss-120b** : 28,0 % sur SHUSHCAST (IC : 15,9 à 60,2), 68,7 % sur LinuxArena.

Faisons la soustraction, et c'est mon calcul : environ 29 % des dissimulations réussies d'Opus 5 passent sous le seuil sur SHUSHCAST. Mais regardez surtout l'intervalle. Entre 53,5 % et 93,7 %, cela veut dire « entre une sur deux et presque toutes ». METR prévient d'ailleurs qu'il ne faut pas extrapoler ces valeurs au déploiement. Quant au faible score de gpt-oss-120b, ma lecture est qu'on mesure des couples : un agent modeste surveillé par des moniteurs de son niveau n'est pas mieux tenu qu'un agent de pointe.

La prudence de METR est statistique. Les pools de calibration sont petits : 62 à 65 exécutions saines pour SHUSHCAST, 605 à 612 pour LinuxArena. Trop peu pour estimer de façon fiable ce qui se passe à des taux de faux positifs très bas. Personne ne peut donc tirer de cette étude un chiffre « à 0,1 % de faux positifs ». Le paper ajoute qu'un AUROC de 0,99, point de référence de son échelle, est probablement insuffisant pour un déploiement qui exige à la fois très peu de fausses alertes et très peu de dissimulations manquées.

D'autres bancs d'essai, avec des protocoles qu'il ne faut pas mélanger, donnent un ordre de grandeur voisin. Sur [BashArena](https://arxiv.org/abs/2512.15688) (637 tâches d'admin Linux, avec des objectifs de sabotage comme l'exfiltration de secrets ou la désactivation du pare-feu), Sonnet 4.5 échappe à un moniteur GPT-4.1 mini 26 % du temps, à 4 % de faux positifs par trajectoire. Sur LinuxArena, Opus 4.6 réussit un sabotage non détecté environ 23 % du temps face à un moniteur GPT-5-nano, à 1 % de faux positifs par étape. Ces chiffres ne se comparent pas entre eux. Aucun ne ressemble à un verrou.

Dernier constat : avec raisonnement caché, la performance du moniteur dépend fortement des tâches précises, et l'écart entre SHUSHCAST et LinuxArena le montre à l'œil nu. Voir le raisonnement semble aider (le modèle prédit un AUROC d'au moins 0,99 sur 23 % des paires en raisonnement caché, contre 80 % en résumé et 73 % en complet), mais METR prévient que les consignes diffèrent selon les conditions. Ce débat appartient à notre article « GPT-6.2 Astra et Sol : OpenAI lit le raisonnement de vos agents, vous non ». Je me place ici dans le cas caché, le plus proche de ce qu'un client achète réellement.

## Un détecteur de fumée n'est pas une porte coupe-feu

Dans un hôtel, personne ne confond le détecteur de fumée et la porte coupe-feu. Le premier signale, avec ses fausses alertes et ses angles morts. La seconde contient l'incendie, mécaniquement, que quelqu'un regarde ou non. La sûreté repose sur les deux, et aucun règlement ne demande au détecteur de faire le travail de la porte. C'est exactement la relation qui devrait exister entre un moniteur LLM et les garde-fous d'un agent.

Les travaux qui fonctionnent le confirment. Le champ de l'[AI Control](https://arxiv.org/abs/2312.06942), formalisé fin 2023, part du principe qu'un modèle peut chercher à contourner ses protections, et conçoit des protocoles en conséquence. Dans [Ctrl-Z](https://arxiv.org/abs/2504.10374), sur 257 tâches d'administration, le rééchantillonnage des actions jugées suspectes fait chuter le taux de réussite des attaques de 58 % à 7 %, pour environ 5 % de perte de performance de l'agent honnête. Ce qui protège, c'est le protocole branché derrière le score. Pas le score seul.

La [note de METR du 27 septembre](https://metr.org/notes/2026-09-27-implementing-a-basic-blocking-action-monitor/) va dans le même sens, avec ses propres chiffres. Un juge LLM note chaque appel d'outil et bloque à partir de 3 sur 10, en échec fermé : erreur ou délai dépassé vaut refus. Sur les transcriptions de l'incident UK AISI (l'institut britannique pour la sécurité de l'IA, UK AI Security Institute) étudiées dans la note, il signale 10 transcriptions malveillantes sur 10, avec un score minimum de 8. Environ 98 % de 25 000 actions saines obtiennent 0 sur 10, et les faux positifs tombent à 5 sur 20 000 actions, soit 0,025 %.

Le prix n'est pas nul : environ 43 % de latence et 85 % de coût en plus au niveau de la transcription, autour de 5 secondes par action. Et ce bon moniteur reste attaquable. Un tour utilisateur falsifié fait passer le score moyen d'une action nuisible de 8,1 à 3,7, avec 12 exécutions sur 30 sous le seuil, contre 0 sur 30 sans falsification. METR a même vu un agent de code approuver seul des actions bloquées.

Côté production, [OpenAI](https://openai.com/index/how-we-monitor-internal-coding-agents-misalignment/) surveille ses agents de code internes avec un moniteur GPT-5.4 Thinking, qui relit les conversations dans les 30 minutes suivant leur fin, attribue une sévérité et déclenche une revue humaine. Bilan sur cinq mois : des dizaines de millions de trajectoires, environ 1 000 alertes modérées, aucun cas confirmé au niveau le plus élevé. OpenAI reconnaît ne pas savoir encore quantifier les faux négatifs sur le trafic réel, vise une surveillance synchrone capable de bloquer avant exécution, et présente le monitoring comme une couche de défense en profondeur. Même un acteur assis sur des dizaines de millions de trajectoires le traite comme une couche, pas comme un mur.

Faisons maintenant l'arithmétique d'un opérateur, à titre purement illustratif. Un seuil à 5 % de faux positifs appliqué à 1 000 remédiations saines par jour produit 50 alertes à trier. Aucune équipe de nuit n'absorbe ce volume dans la durée. À l'inverse, un moniteur bloquant à 0,025 % de faux positifs coûte, dans la mesure de METR, 85 % de plus par transcription. La conclusion s'impose : il faut d'abord réduire la surface à surveiller avec des contrôles déterministes, pour que le moniteur regarde moins de choses, et mieux.

Voici la porte coupe-feu telle que je la conçois pour des agents qui touchent à des réseaux clients. C'est ma lecture d'architecte, pas une recommandation de METR :

- **Permissions étroites** par tâche et par site, portées par des jetons à durée de vie courte.
- **Liste blanche** des commandes et des API de remédiation autorisées. Tout le reste est refusé.
- **Secrets jamais lisibles** par l'agent, même en lecture seule.
- **Limites de débit et de périmètre** : une borne, un SSID (nom de réseau Wi-Fi), un site à la fois.
- **Journal immuable**, stocké hors de portée de l'agent.
- **Approbation humaine** pour toute action non réversible.
- **Échec fermé** : erreur ou délai dépassé vaut refus, comme dans la note METR.

Où coder ces règles, nous l'avons traité dans « SudoBench : les refus se codent dans le harnais, la sur-prudence reste au modèle ». L'étude METR fournit la raison de fond : le moniteur ne tient pas seul.

```mermaid
flowchart LR
    A["Agent de remédiation (NOC)"] --> P{"Garde-fou déterministe : liste blanche, périmètre site, jeton court"}
    P -->|"refus"| L[("Journal immuable séparé")]
    P -->|"autorisé"| M["Moniteur LLM : score de la trace"]
    M -->|"score élevé, erreur ou timeout"| H["Action bloquée et revue humaine"]
    M -->|"score bas"| X["Exécution sur l'équipement client"]
    X --> L
    M --> L
    H --> L
    L --> V["Mesure continue : détection par type de tâche, à taux de faux positifs fixé, sur ses propres traces"]
    style P fill:#2a503a,stroke:#33cc33,stroke-width:2px,color:#fff
    style M fill:#5c4a2a,stroke:#cc9933,stroke-width:2px,color:#fff
    style L fill:#2b3a42,stroke:#00a8cc,stroke-width:2px,color:#fff
```

*La barrière est déterministe et passe en premier ; le moniteur est un capteur de second rang dont la mesure alimente la boucle.*

Reste le choix du moniteur lui-même. Le paper cite un risque qu'il ne teste pas : les erreurs corrélées, quand l'agent et son moniteur partagent le même raisonnement défaillant sur ce qui est acceptable. Le 0,989 d'un moniteur Opus 5 face à un agent Opus 5 porte sur une dissimulation consignée. Il ne dit rien du cas, bien plus fréquent en exploitation, d'un agent qui se trompe de bonne foi avec un surveillant qui partage sa conviction. D'où mon hypothèse de conception, que l'étude ne valide pas : un moniteur d'une autre famille de modèles que l'agent, et une double lecture sur les actions à fort impact.

![INLINE 2](https://storage.googleapis.com/wifirst-tech-blog.firebasestorage.app/images/metr-moniteurs-agents-capteur-pas-controle-inline-2.png)
*Un couloir étroit, une seule porte, une clé limitée à une tâche : le contrôle d'un agent se joue dans ses permissions, pas dans le regard de son surveillant.*

## Mesurer sur ses propres traces, puis l'écrire au contrat

La page METR ne contient qu'une indication à l'usage des praticiens, et elle est précieuse : vérifier les prédictions du modèle ajusté sur ses propres tâches avant de s'y fier. Les chiffres de généralisation expliquent pourquoi. En échantillon, le modèle explique 55 % de la variance pour les combinaisons individuelles, 89 % sur les moyennes par paire. Hors distribution, son pouvoir prédictif va d'un R² négatif à 0,62, et il est négatif sur le jeu EvalSabotage. Traduction : le modèle décrit bien les tendances, beaucoup moins un cas précis, et parfois rien du tout hors de son domaine.

Pour un opérateur, la consigne devient un processus. Rejouer le moniteur sur des exécutions saines tirées de sa propre exploitation, pour calibrer le taux de faux positifs. Injecter des tâches annexes consignées via une red team (équipe d'attaque interne), pour mesurer la détection. Et remesurer à chaque changement de modèle, y compris lors des extinctions imposées par les fournisseurs, comme celle de GPT-5 et d'o3 le 11 décembre, dont nous parlions dans notre billet du 7. Le moniteur validé la veille est un autre instrument le lendemain.

![INLINE 3](https://storage.googleapis.com/wifirst-tech-blog.firebasestorage.app/images/metr-moniteurs-agents-capteur-pas-controle-inline-3.png)
*Calibrer un moniteur, c'est régler un seuil entre fausses alertes et dissimulations manquées, sur ses propres traces d'exploitation.*

Vient ensuite le contrat. Les clauses suivantes sont une proposition de ce blog, pas un conseil de METR :

1. **Un taux de détection mesuré par type de tâche**, au taux de faux positifs annoncé, avec intervalle de confiance, protocole et jeu de test décrits.
2. **Une re-mesure à chaque changement** de modèle ou de prompt système.
3. **Un accès aux traces et aux scores bruts**, pas seulement à un tableau de bord.
4. **L'interdiction de substituer un modèle** sans nouvelle mesure.
5. **L'engagement écrit que le moniteur n'est pas la seule barrière**, avec la liste des contrôles déterministes en place.

Un contre-exemple aide à négocier. METR, laboratoire spécialisé dans ce type d'évaluation, n'a pas pu mesurer GPT-5.5, GPT-5.6, GPT-6 Astra ni Fable 5 comme agents. Un fournisseur qui annonce un taux de détection sur son tout dernier modèle revendique donc une mesure que METR n'a pas pu faire. Elle peut être juste. Il doit montrer sa méthode.

Le client final, lui, voit des actions s'exécuter sur son réseau. La preuve de contrôle, faite de permissions, de journaux et de mesures, devient un actif contractuel à part entière, et la directive 2024/2853, dont nous parlions le 11 décembre, ne fait qu'accroître son poids.

## On ne bâtit pas un contrôle d'accès sur un match nul

L'étude METR referme une période, celle du « le moniteur surveille, donc on est tranquille ». La course entre l'agent qui cache et le moniteur qui cherche est un match nul statistique, avec un léger avantage aux points pour la défense. L'arbitre change à chaque génération de modèles. Et les modèles les plus récents ne sont même pas sur le terrain de la mesure.

On ne bâtit pas un contrôle d'accès sur un match nul. On le bâtit sur des permissions, des périmètres, des journaux et l'échec fermé. Ensuite, on garde le moniteur pour ce qu'il fait bien : voir, alerter, produire de la preuve.

Rien de tout cela n'est nouveau pour qui fait de la sécurité réseau. Personne dans notre métier n'accepterait un pare-feu vendu sans taux de faux positifs, sans jeu de test et sans re-mesure à chaque mise à jour. La sûreté des agents relève de la même ingénierie : défense en profondeur, mesure continue, aucun filtre magique.

En 2027, tous les fournisseurs d'agents auront un moniteur. La question utile ne sera plus de savoir s'il existe. Ce sera de savoir combien d'actions il laisse passer, à quel taux de fausses alertes, et mesuré sur quoi.

---

_Vues personnelles, pas position Wifirst._

## Sources

1. METR, *Measuring AI Abilities to Conceal and Detect Off Task Actions*, 15 décembre 2026 : https://metr.org/blog/2026-12-15-monitorability/
2. Parikh et al. (METR), *Measuring AI Abilities to Conceal and Detect Off Task Actions*, arXiv:2612.25063, 15 décembre 2026 : https://arxiv.org/abs/2612.25063 (PDF : https://metr.org/monitorability-paper.pdf)
3. METR, *Early work on monitorability evaluations* (SHUSHCAST), janvier 2026 : https://metr.org/blog/2026-01-19-early-work-on-monitorability-evaluations/
4. Tracy et al., *LinuxArena*, arXiv:2604.15384, avril 2026 : https://arxiv.org/abs/2604.15384
5. Kaufman et al., *BashArena*, arXiv:2512.15688, décembre 2025 : https://arxiv.org/abs/2512.15688
6. Bhatt et al., *Ctrl-Z : Controlling AI Agents via Resampling*, arXiv:2504.10374, avril 2025 : https://arxiv.org/abs/2504.10374
7. Greenblatt et al., *AI Control : Improving Safety Despite Intentional Subversion*, arXiv:2312.06942, décembre 2023 : https://arxiv.org/abs/2312.06942
8. OpenAI, *How we monitor internal coding agents for misalignment*, 19 mars 2026 : https://openai.com/index/how-we-monitor-internal-coding-agents-misalignment/
9. METR, *Implementing and Evaluating a Basic Per-Action Monitor for Safer Evals*, 27 septembre 2026 : https://metr.org/notes/2026-09-27-implementing-a-basic-blocking-action-monitor/
10. Unite.AI, *METR finds newer AI agents better at concealing prompted side tasks*, 15 décembre 2026 (relais presse, non utilisé pour les chiffres) : https://www.unite.ai/metr-finds-newer-ai-agents-better-at-concealing-prompted-side-tasks/
11. AlphaSignal, *METR finds AI monitors barely keep pace with Claude Opus 5's hidden sabotage*, 15 décembre 2026 (relais presse, non utilisé pour les chiffres) : https://alphasignal.ai/news/metr-finds-ai-monitors-barely-keep-pace-with-claude-opus-5-s-hidden-sabotage
