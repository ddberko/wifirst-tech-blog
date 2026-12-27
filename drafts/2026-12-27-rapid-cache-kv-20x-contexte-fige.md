## Six dossiers, pas un de plus

Huit heures, un centre de supervision réseau. Un assistant IA hébergé en interne répond aux techniciens, et chacun l'interroge sur un site différent : le plan d'adressage d'un hôtel, le contrat de service d'une résidence étudiante, la procédure de bascule d'un entrepôt. Le scénario est fictif. Quiconque exploite quelques centaines de sites le reconnaîtra pourtant au premier coup d'œil.

Cet assistant bute sur une limite très physique. Dans la configuration mesurée par les chercheurs dont il est question ici, une carte graphique de 80 Go faisant tourner un modèle de 120 milliards de paramètres ne garde que six longs dossiers en mémoire à la fois. Au septième, il faut en oublier un, puis le relire en entier à la question suivante. Ce n'est pas l'intelligence du modèle qui plafonne. C'est sa mémoire de travail.

Le 19 décembre, quatre chercheurs de Columbia, de Pinecone et de SailPoint ont mis en ligne une prépublication baptisée [RAPID](https://arxiv.org/abs/2612.32443). Elle annonce diviser cette mémoire de travail par 20, en perdant moins d'un point de précision sur trois des quatre modèles mis en avant. Une seconde variante, taillée pour la vitesse et un peu moins précise (environ 1,4 point sous le cache complet sur LongHealth pour ce modèle de 120 milliards de paramètres), ferait passer la même carte de six dossiers à soixante-quatre.

La promesse est sérieuse, les conditions aussi. Le document ne doit pas bouger, sa compression coûte plusieurs minutes de GPU haut de gamme, et le moteur capable de servir ces caches n'existe qu'à l'état de prototype. Avant de rêver d'une capacité décuplée, il faut donc savoir lesquels de vos documents ne bougent vraiment pas.

## Compiler un document comme on compile du code

Pour comprendre ce que RAPID compresse, il faut regarder ce que fait un modèle quand il lit. Pour chaque token (le fragment de texte qu'il manipule) et dans chacune de ses couches, il calcule deux vecteurs, une clé et une valeur, qu'il conserve pour ne pas relire le texte à chaque question. C'est le cache KV, pour Key-Value. Il vit dans la HBM (High Bandwidth Memory), la mémoire ultra-rapide collée à la puce graphique, celle qui héberge déjà les poids du modèle.

Le problème, c'est le volume. D'après les tailles publiées dans le papier, un dossier de 64 000 tokens pèse de l'ordre de 2 Go de cache sur GPT-OSS-120B. Multipliez par le nombre de sites, de clients ou d'équipements à rendre interrogeables : la HBM sature bien avant les ambitions.

Les méthodes les plus connues compressent ce cache à la volée, sans optimisation préalable propre au document. RAPID fait l'inverse. Il traite le document comme du code source : on le compile une fois, hors ligne, en un binaire compact, puis on exécute ce binaire autant de fois que nécessaire. Quiconque a maintenu une chaîne de build connaît les deux corollaires. Si le source change, on recompile. Et le binaire ne tourne que sur l'architecture pour laquelle il a été produit. Ici, l'architecture cible, c'est le modèle : les codes appris sont propres à chacune de ses couches, et j'en déduis (interprétation personnelle, pas formulée ainsi par les auteurs) que changer de modèle oblige à tout recompiler.

La compilation tient en trois étages, que je résume sans équations. D'abord une factorisation couche par couche, qui cherche une représentation plus compacte des clés et des valeurs. Ensuite une répartition globale du budget de bits : tous les tokens n'ont pas droit au même nombre de dimensions, ni toutes les coordonnées à la même précision. Enfin, huit pas de gradient, autrement dit huit petites corrections successives calculées pour ce document précis, afin que le modèle réagisse au cache compressé comme au cache complet. La variante RAPID++, celle des meilleurs résultats, relit le contexte une seconde fois.

D'où une nuance que les résumés pressés vont écraser. RAPID n'exige ni données d'entraînement ni réentraînement : le modèle reste intact. Mais il y a bien une optimisation, document par document, et elle se paie. On y revient.

```mermaid
flowchart LR
    D["Document figé<br/>64K tokens"] --> P["Prefill<br/>4,4 s"]
    P --> C["Compilation RAPID++<br/>153 s, pic GPU 74 GiB"]
    C --> F["Cache compressé<br/>~0,1 Go au lieu de ~2 Go"]
    F --> S["Service<br/>noyau prototype"]
    D -.->|"le document change : tout recompiler"| P
    style C fill:#4a2b2b,stroke:#cc6600,stroke-width:2px,color:#fff
    style F fill:#2b3a42,stroke:#00a8cc,stroke-width:2px,color:#fff
```
*Chaîne de compilation mesurée sur GPT-OSS-120B, contexte de 64 000 tokens, ratio 20x, un GPU H200. Tailles de fichiers : ordres de grandeur issus du papier.*

## 20x, et la note en bas du tableau

D'abord la bonne nouvelle. Au ratio 20, sur trois des quatre modèles du résumé, l'écart avec le cache complet tient dans l'épaisseur du trait. Sur le plus gros, il devient visible.

Deux bancs de test portent l'essentiel de la démonstration. LongHealth pose des questions à choix multiples sur de longs dossiers de patients fictifs. RULER, ici en version 64 000 tokens, est un banc synthétique qui vérifie qu'un modèle sait retrouver et recouper des informations noyées dans un long texte.

| Score (en %) au ratio 20x | Qwen3-4B | Llama-3.1-8B | GPT-OSS-120B | GLM-4.7-Flash |
|---|---|---|---|---|
| LongHealth : complet → RAPID++ | 77,5 → 77,5 | 74,8 → 73,9 | 76,6 → 75,5 | 76,2 → 77,2 |
| RULER 64K : complet → RAPID++ | 88,3 → 87,7 | 79,9 → 80,1 | 70,4 → 68,1 | 84,0 → 84,2 |

Sur Qwen3-4B, Llama-3.1-8B et GLM-4.7-Flash, la perte ne dépasse pas 0,9 point. GPT-OSS-120B cède 1,1 point sur LongHealth et 2,3 sur RULER. Attention à la lecture fine, cependant. LongHealth compte 800 réponses, soit 400 questions posées deux fois ; selon mon estimation, l'erreur-type tourne autour de 1,5 à 2 points, donc un écart d'un point relève du bruit. Le point gagné par GLM sur LongHealth l'illustre : personne ne croit qu'une compression par 20 rend un modèle plus malin.

Place maintenant à la note en bas du tableau.

Sur les bancs principaux, le ratio s'arrête à 50x (seule une expérience annexe pousse à 53x, sur un petit modèle, Llama-3.2-3B). À 50x, la perte monte jusqu'à 3,8 points sur LongHealth ; RULER n'a été passé qu'à 20x. Surtout, un cinquième modèle dort en annexe. Sur Gemma-4-31B, dans une tâche de traduction (MTOB, environ 100 000 tokens de contexte), RAPID++ perd 3,2 points de chrF à 20x et 8,1 points à 50x (avec un contexte d'environ 46 000 tokens, en revanche : aucune perte à 20x, 5,7 points à 50x). Le chrF est un score de traduction calculé caractère par caractère.

Le résumé parle de quatre modèles, l'introduction de cinq. Rien n'est caché : tout figure dans le papier. Mais c'est le genre de détail qu'un comité de relecture aurait fait remonter dans le résumé, et il n'y a pas encore eu de comité.

Ce qui distingue vraiment RAPID, c'est la tenue sur des tâches variées. À 20x, [KV-Surgeon](https://arxiv.org/abs/2610.25933) et [Attention Matching](https://arxiv.org/abs/2602.16284), deux méthodes qui ajustent elles aussi le cache sur le document (comparées ici sur Qwen3-4B et Llama-3.1-8B seulement), restent à moins de 5 points du cache complet sur LongHealth, mais en perdent 12 à 34 sur RULER. Et le raffinement par gradient n'a rien d'optionnel : sans lui, à 50x, GLM-4.7-Flash chute de 26,6 points.

Le ratio, lui, n'est pas un record. [Cartridges](https://arxiv.org/abs/2506.06266) annonçait dès juin 2025 une mémoire divisée par 38,6, au prix d'un entraînement coûteux, et Attention Matching revendique jusqu'à 50x en quelques secondes sur certains jeux de données. La nouveauté revendiquée par RAPID est ailleurs : une qualité qui tient d'une tâche à l'autre, sans générer de données synthétiques.

## La facture : jusqu'à six minutes de H200 par document

![Un document figé compressé en une cartouche de données compacte](https://storage.googleapis.com/wifirst-tech-blog.firebasestorage.app/images/rapid-cache-kv-20x-contexte-fige-inline-1.png)
*Compiler un contexte figé : un passage coûteux sous la presse, une seule fois, pour un cache vingt fois plus petit à l'arrivée.*

Sur GPT-OSS-120B, compresser un dossier de 64 000 tokens avec RAPID++ prend environ trente-cinq fois plus de temps que de simplement le lire. C'est le prix de l'optimisation document par document.

Les auteurs ont chronométré la compilation sur un seul GPU H200 de NVIDIA, au ratio 20x, hors prefill (la lecture initiale du document, qui produit le cache complet).

| Modèle | Compilation RAPID++ | Prefill seul | Rapport (calcul de l'auteur) |
|---|---|---|---|
| GPT-OSS-120B | 153 s | 4,4 s | ~35x |
| GLM-4.7-Flash | 313 s | 23,3 s | ~13x |
| Qwen3-4B | 347 s | 12,8 s | ~27x |
| Llama-3.1-8B | 356 s | 11,5 s | ~31x |

Soit 2,5 à 6 minutes par document. Détail contre-intuitif : le plus gros modèle est le plus rapide à compiler. À 16 000 tokens, on descend à 26 à 63 secondes. À 128 000, on grimpe à 503 à 1 000 secondes, soit 8 à 17 minutes. De 64 000 à 128 000 tokens, doubler la longueur multiplie donc le temps par 2,7 à 3,3 : la croissance est plus que linéaire, mauvaise nouvelle pour qui rêvait de compiler des corpus entiers.

La mémoire raconte la même histoire. Sur GPT-OSS-120B, le pic GPU atteint 74 GiB à 64 000 tokens et 102 GiB à 128 000, poids compris. Qwen3-4B, un modèle de 7 GiB, culmine à 105 GiB à 128 000 tokens, plus que la mémoire entière d'un H100. Côté RAM de l'hôte, comptez 67 à 156 GiB à 64 000 tokens, et jusqu'à 301 GiB à 128 000. Mon analyse : cette compilation ne se glisse pas sur le GPU de service entre deux requêtes. C'est un build de nuit, sur machine dédiée.

Projetons sur un parc, en calcul grossier et sous ma seule responsabilité. Trois cents sites, un dossier de 64 000 tokens chacun, sur GPT-OSS-120B : 300 fois 153 secondes, soit environ 13 heures de H200 pour tout compiler. À refaire à chaque changement. En échange, environ 35 Go de caches au lieu de 600 à 700 Go.

Autre repère, tout aussi approximatif : face à un re-prefill systématique, 153 secondes de compilation valent environ 35 lectures complètes de 4,4 secondes. Ce n'est pas un seuil de rentabilité publié, puisque le calcul ignore le chargement du cache, le débit de décodage et le coût d'un déport en mémoire centrale ou sur NVMe. Mais la borne de bon sens est là. Un document interrogé trois fois dans sa vie ne mérite pas d'être compilé.

## Jusqu'à six fois plus de débit, à trois conditions

Le chiffre le plus spectaculaire du papier est aussi celui qui exige la lecture la plus attentive.

Le banc : un H100 de 80 Go, ratio 20x, des contextes de 51 000 à 59 000 tokens. Compressés, 64 contextes tiennent en mémoire, contre 7 pour GLM-4.7-Flash et 6 pour GPT-OSS-120B sans compression. Le débit agrégé est multiplié par 6,2 et par 5,4. Sur une slide, c'est imparable. Dans le papier, trois conditions l'accompagnent.

![Une mémoire GPU accueillant six blocs volumineux contre des dizaines de caches compressés](https://storage.googleapis.com/wifirst-tech-blog.firebasestorage.app/images/rapid-cache-kv-20x-contexte-fige-inline-2.png)
*Même étagère, même GPU : six contextes complets d'un côté, soixante-quatre contextes compressés de l'autre. À condition que l'étagère soit pleine.*

**Première condition : ce n'est pas la même variante.** Ces débits sont ceux d'une variante dite *kernel-aligned*, dont le format est calé sur le noyau de calcul du GPU pour aller vite. Ce n'est pas celle qui produit les chiffres de qualité du tableau précédent. Elle perd 0,9 et 1,1 point de plus, soit au total environ 1,1 à 1,4 point sous le cache complet sur la moyenne LongHealth (version originale et version étendue).

**Deuxième condition : la variante précise est lente.** La variante par défaut, la meilleure en qualité, est 3,4 à 3,8 fois plus lente que l'alignée à 64 contextes. À 4 contextes, elle est même plus lente que le cache non compressé.

**Troisième condition : il faut saturer.** Avec 1 à 4 contextes, le noyau aligné gagne au mieux 8 %. Le bénéfice n'apparaît que lorsque la mémoire déborde. Si votre GPU n'est pas plein, RAPID ne vous fera pas aller plus vite.

Un quatrième point, plus discret, change la portée du résultat. Dans ce banc, chaque séquence dispose de sa propre copie du cache, et les auteurs précisent que rien n'est partagé entre séquences. Le « 64 contre 7 » ne dit donc rien de 64 utilisateurs interrogeant le même document dans un moteur doté de prefix caching, c'est-à-dire capable de mutualiser le cache entre requêtes qui commencent par le même texte. J'y reviens plus bas.

Reste l'outillage. Le noyau de décodage est un prototype de recherche écrit en Gluon, un langage bas niveau de l'écosystème Triton, qui s'appuie sur le TMA, un mécanisme de copie mémoire apparu avec les GPU Hopper (H100, H200) ; les mesures ont été faites sur H100 uniquement.

Surtout, les auteurs le reconnaissent eux-mêmes : ce noyau n'est intégré ni à vLLM ni à SGLang, les deux moteurs d'inférence open source de référence. Le code est annoncé en matériel supplémentaire, mais je n'ai trouvé aucun lien vers un dépôt public dans la version HTML du papier.

## Prefix caching, déport, quantification : où ranger RAPID

Le réflexe naturel serait de conclure que RAPID sert dès qu'un contexte est réutilisé. C'est incomplet, et c'est mon analyse plus que celle des auteurs : la réutilisation est nécessaire, pas suffisante.

Si des centaines de requêtes partagent un seul et même préfixe, le même prompt système ou la même base documentaire, les moteurs n'en gardent déjà qu'une copie. Le [prefix caching de vLLM](https://docs.vllm.ai/en/latest/design/prefix_caching/) découpe le cache en blocs à compteur de références. Chaque requête qui commence pareil pointe vers les blocs existants, sans recalcul et sans la moindre perte. SGLang obtient le même effet avec [RadixAttention](https://arxiv.org/abs/2312.07104), un arbre de préfixes. Dans ce cas de figure, compresser par 20 en perdant un point n'a aucun sens.

L'intérêt de RAPID apparaît avec beaucoup de contextes distincts : un par site, par client, par équipement, qui ensemble débordent la HBM. Le multi-tenant (plusieurs clients isolés sur la même infrastructure) aggrave mécaniquement le phénomène. Le sel de cache prévu par vLLM, `cache_salt`, optionnel, permet d'isoler les clients : avec un sel distinct par client, tout partage entre eux est empêché à dessein. Conséquence, selon ma lecture : deux clients qui chargent la même documentation constructeur occupent deux copies distinctes, exactement le genre de pression mémoire où une compression devient pertinente.

Deuxième alternative, le déport. [LMCache](https://arxiv.org/abs/2510.09665) sort le cache du GPU vers la mémoire centrale ou le NVMe et le partage entre instances, avec jusqu'à 15 fois plus de débit selon ses auteurs. Nous avons déjà traité ici [la topologie mémoire des plateformes Vera Rubin](https://wifirst-tech-blog.web.app/post?slug=vera-rubin-58x-vllm-cache-kv-memoire) et [le déport du cache sur SSD](https://wifirst-tech-blog.web.app/post?slug=minimax-m4-cache-ssd-ouvert-modele-ferme) : à mon sens, RAPID ne remplace pas ces approches, il réduit ce qu'elles doivent déplacer.

Troisième alternative, la quantification en ligne, dont TurboQuant est l'exemple récent. Elle compresse à la volée, sans connaître le document, quand RAPID compile hors ligne un contexte précis. Le papier la cite sans l'inclure dans ses comparaisons.

L'histoire de TurboQuant, [que nous avions couverte en avril](https://wifirst-tech-blog.web.app/post?slug=google-turboquant-compression-edge-ai), reste instructive. [Google annonçait en mars](https://research.google/blog/turboquant-redefining-ai-efficiency-with-extreme-compression/) une réduction d'au moins 6x. En mai, [l'étude menée par vLLM et Red Hat](https://vllm.ai/blog/2026-05-11-turboquant) mesurait plutôt, sur Qwen3-30B, 2,3 à 3,7x de capacité pour un débit inférieur au BF16 (le format 16 bits de référence). Elle documente aussi son intégration dans vLLM, via l'option `--kv-cache-dtype`. Entre l'annonce et le moteur, les chiffres bougent. Je ne vois aucune raison pour que RAPID échappe à la règle.

Dernier cas : si vous consommez Claude, GPT ou Gemini par API, la question ne se pose pas. Vous n'avez pas la main sur le cache KV. Votre levier est le prompt caching du fournisseur, qui réutilise un préfixe exact, avec [chez Anthropic](https://platform.claude.com/docs/en/build-with-claude/prompt-caching) une durée de vie de 5 minutes par défaut et d'une heure en option. RAPID ne concerne que l'inférence auto-hébergée de modèles open-weight (dont les poids sont publiés), ou une question à poser à votre hébergeur.

L'arbre de décision qui en découle relève de mon analyse, pas du papier :

```mermaid
flowchart TD
    A{"Inférence auto-hébergée ?"} -->|"Non"| API["Prompt caching du fournisseur"]
    A -->|"Oui"| B{"Contexte stable ?"}
    B -->|"Non"| Q["Quantification en ligne, ou rien"]
    B -->|"Oui"| C{"Plus de contextes distincts<br/>que la HBM n'en contient ?"}
    C -->|"Non"| PC["Prefix caching, sans perte"]
    C -->|"Oui"| D{"Assez réinterrogés pour amortir<br/>2,5 à 6 min de compilation ?"}
    D -->|"Non"| O["Déport DRAM ou NVMe"]
    D -->|"Oui"| R["Candidat RAPID<br/>(à reproduire, moteur à intégrer)"]
    style R fill:#2a503a,stroke:#33cc33,stroke-width:2px,color:#fff
    style PC fill:#2b3a42,stroke:#00a8cc,stroke-width:2px,color:#fff
```
*Où se range RAPID face aux leviers existants. Arbre de décision proposé par l'auteur, non issu du papier.*

## Inventorier avant de compiler

Avant toute expérimentation, il faut savoir ce que le papier ne mesure pas. Aucune évaluation en dialogue multi-tour ni en boucle agentique. Les résultats principaux sont obtenus en réponse directe ; le raisonnement pas à pas n'est testé qu'en annexe, sur un seul modèle (Qwen3-4B, LongHealth, un seul ordre des options), où RAPID++ à 20x obtient 80,0 % contre 81,8 % pour le cache complet. Pas de français, pas de données réseau.

Or [SCBench](https://arxiv.org/abs/2412.10319) a montré que certaines méthodes économes en mémoire se dégradent quand la conversation s'allonge. Il n'évalue pas RAPID, mais le signal mérite un test. [Cartridges++](https://arxiv.org/abs/2609.35621) a montré qu'évaluer un cache compressé sur les seules questions portant sur le document peut masquer des régressions ailleurs ; RAPID n'y a pas été soumis. Un point favorable tout de même : face aux questions sans réponse, RAPID++ s'abstient à peu près comme le cache complet, 88,5 % contre 87,0 % sur Qwen3-4B.

Reste le statut du travail. Résultats auto-déclarés, prépublication non relue, aucune reproduction indépendante ni couverture presse trouvée à ce jour, au terme d'une recherche rapide. Les auteurs indiquent avoir utilisé l'IA générative pour l'implémentation et les expériences, avec une relecture du code par au moins deux personnes. Les autres sources citées ici donnent le contexte. Aucune ne valide les chiffres de RAPID.

![Un chemin de décision entre archive figée et réseau vivant](https://storage.googleapis.com/wifirst-tech-blog.firebasestorage.app/images/rapid-cache-kv-20x-contexte-fige-inline-3.png)
*Deux chemins dans la salle de supervision : l'archive figée, qui se compile, et le réseau vivant, qui ne se compile pas.*

Ce que je ferais, dans l'ordre (recommandation personnelle, pas conclusion du papier) :

1. **Inventorier les contextes** selon quatre critères : stabilité, fréquence de réutilisation, taille, nombre. Les bons candidats sont les procédures d'exploitation validées (runbooks), la documentation d'architecture, les contrats et engagements de niveau de service, les fiches de site qui évoluent lentement, une topologie de référence figée. Les mauvais : la topologie live, la télémétrie, les tickets en cours. Chaque modification impose une recompression, et les auteurs renvoient la mise à jour incrémentale à des travaux futurs.
2. **Mesurer avant de rêver** : le taux de succès du prefix caching et la saturation réelle de la HBM. Si le premier est élevé ou la seconde faible, RAPID n'apporte rien.
3. **Ne rien mettre en production** avant une intégration dans un moteur maintenu et une reproduction indépendante.
4. **Tester sur ses propres questions**, en français, avec du multi-tour et des questions hors document.
5. **Interroger son hébergeur** sur sa feuille de route en matière de cache compressé.

Un dernier point, de gouvernance. Le fichier compressé est un dérivé du document : même classification, même politique d'effacement. Un contrat client résilié doit disparaître des caches compilés comme de la gestion documentaire. Et puisque ce fichier est lié au modèle, chaque migration de modèle déclenche une recompilation complète du parc, à budgéter comme telle.

## Le long contexte n'est pas devenu gratuit, il est devenu compilable

RAPID est, à mes yeux, le signal le plus net à ce jour que le cache KV va devenir un artefact qu'on construit, qu'on versionne et qu'on gouverne, au même titre qu'un index de recherche. C'est une bonne nouvelle pour quiconque doit rendre interrogeables des centaines de dossiers stables sur un parc GPU fini. La qualité à 20x est crédible sur trois modèles. Elle l'est moins sur le plus gros, et franchement discutable sur celui de l'annexe.

Mais aujourd'hui, RAPID reste une mesure de laboratoire. Un noyau prototype, une prépublication non relue, et deux variantes pour deux chiffres vedettes, l'un de qualité, l'autre de débit, qu'on ne peut pas additionner. Mon pari : le vrai jalon sera le jour où vLLM ou SGLang accepteront nativement un format de cache précompilé. D'ici là, le prefix caching et le déport restent les leviers qui se déploient dès demain.

La bonne question pour une DSI n'est donc pas de savoir quel ratio atteindre. C'est de savoir quels contextes sont assez stables, assez réutilisés et assez nombreux pour justifier une compilation. Ceux qui auront fait cet inventaire sauront quoi faire le jour où les moteurs suivront. Les autres compileront des documents qui changent tous les mardis.

_Vues personnelles, pas position Wifirst._

## Sources

1. RAPID, prépublication arXiv, 19 décembre 2026 — https://arxiv.org/abs/2612.32443 (texte intégral : https://arxiv.org/html/2612.32443v1)
2. KV-Surgeon, prépublication arXiv, 19 octobre 2026 — https://arxiv.org/abs/2610.25933
3. Attention Matching, prépublication arXiv, 18 février 2026 (v2 du 26 mai 2026) — https://arxiv.org/abs/2602.16284
4. Cartridges, prépublication arXiv, 6 juin 2025 — https://arxiv.org/abs/2506.06266
5. SCBench, prépublication arXiv (v2 du 11 mars 2025) — https://arxiv.org/abs/2412.10319
6. Cartridges++, prépublication arXiv, 28 septembre 2026 (v2 du 19 décembre 2026) — https://arxiv.org/abs/2609.35621
7. LMCache, prépublication arXiv (v2 du 5 décembre 2025) — https://arxiv.org/abs/2510.09665
8. SGLang / RadixAttention, prépublication arXiv (v2 du 6 juin 2024) — https://arxiv.org/abs/2312.07104
9. vLLM, documentation du prefix caching (consultée le 27 décembre 2026) — https://docs.vllm.ai/en/latest/features/automatic_prefix_caching/ et https://docs.vllm.ai/en/latest/design/prefix_caching/
10. vLLM / Red Hat AI, étude TurboQuant, 11 mai 2026 — https://vllm.ai/blog/2026-05-11-turboquant
11. Google Research, annonce TurboQuant, 24 mars 2026 — https://research.google/blog/turboquant-redefining-ai-efficiency-with-extreme-compression/
12. Anthropic, documentation du prompt caching (consultée le 27 décembre 2026) — https://platform.claude.com/docs/en/build-with-claude/prompt-caching
