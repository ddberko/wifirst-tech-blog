## Six mois de préavis, et la lettre est restée sur le bureau

Six mois de préavis, au jour près. Le 11 juin, OpenAI a fixé la fin de vie de ses modèles vedettes de 2025 au vendredi 11 décembre 2026. Ce jour-là, GPT-5, ses déclinaisons mini, nano et pro, ainsi que les modèles de raisonnement o3 et o3-pro cesseront de répondre sur l'API standard. Personne ne pourra dire qu'il n'a pas été prévenu.

Et pourtant, à quatre jours de l'échéance, la même scène se rejoue dans beaucoup d'équipes. On cherche la chaîne `gpt-5` dans le code, on la remplace par le nom du successeur, les tests passent au vert, on ferme le ticket. Sauf que ces modèles ne sont plus des démonstrateurs. Chez un opérateur Wi-Fi qui sert des hôtels, des enseignes, des sièges d'entreprise et des résidences étudiantes, un modèle de langage peut répondre aux clients, trier les alertes du NOC (le centre de supervision réseau) ou rédiger des tickets pendant la nuit. C'est de la tuyauterie de production.

Le calendrier n'aide pas. Entre le 30 novembre et le 15 décembre, OpenAI, Anthropic et Google ont chacun posé des échéances de retraite, de modèles ou d'outillage. Rien de coordonné : trois éditeurs, à peine plus de deux semaines.

Ma position est simple. Changer de modèle, c'est changer de comportement, de prix et de format de sortie. Traité comme une mise à jour de dépendance, le 11 décembre est un incident ; traité comme un changement réseau, avec inventaire, mesure de référence, déploiement progressif et retour arrière, c'est un changement planifié.

## Trois façons d'éteindre un modèle

Commençons par démonter une idée reçue : l'extinction d'un modèle ne ressemble pas à une coupure de courant. Selon le fournisseur et la plateforme, elle prend trois formes. Une seule fait du bruit.

**L'échec franc.** C'est le choix d'OpenAI : passé la date d'arrêt, le modèle n'accepte plus de requêtes via l'API standard, comme l'indique sa [page de dépréciations](https://developers.openai.com/api/docs/deprecations). Chez Anthropic, l'appel à un modèle retiré renvoie une erreur 404 ; sur Azure, une erreur 410 Gone. Brutal, mais honnête. L'alerte sonne, l'astreinte se lève, on sait où chercher.

**Le reroutage silencieux.** Sur l'API Gemini de Google (l'offre AI Studio), `gemini-2.5-pro` et `gemini-2.5-flash` se sont arrêtés le 1er décembre. Leurs appels sont pourtant redirigés automatiquement vers des modèles plus récents (`gemini-3.8-flash`, `gemini-3.5-flash-lite`), facturés au tarif du remplaçant. Même mécanique annoncée pour le 15 décembre : `gemini-4-argon` sera rerouté vers `gemini-4-carbon`.

Azure pratique une variante. Ses déploiements Standard (et leurs déclinaisons Global et Data Zone) peuvent monter de version automatiquement, région par région, selon la valeur du paramètre `versionUpgradeOption`. Refuser toute montée de version a une conséquence nette : à l'échéance, le déploiement cesse de fonctionner. Les déploiements à capacité réservée (Provisioned) ne sont pas mis à niveau d'office. Quand le reroutage ou la montée de version s'appliquent, rien ne casse. Le code reçoit toujours une réponse. Simplement, ce n'est plus le même modèle qui l'écrit.

**Le calendrier divergent.** Un même modèle n'a pas la même date de fin selon l'endroit où on l'appelle. Sur Azure, `o3` et `o3-pro` avaient une date de retraite fixée au 19 novembre 2026, déjà passée, avec `gpt-5.6-sol` comme remplaçant désigné, sous réserve de disponibilité selon la région et le type de déploiement. En revanche, `gpt-5` et `gpt-5-nano` y vivent jusqu'au 9 février 2027, `gpt-5-pro` jusqu'au 7 avril, `gpt-5-mini` jusqu'au 13 juillet 2027.

Le phénomène n'est pas propre à OpenAI. Pour Gemini 2.5 Pro et Flash, Vertex AI (le cloud d'entreprise de Google) affichait le 20 octobre, contre le 1er décembre sur l'API Gemini. Claude Sonnet 4.5 a quitté les plateformes d'Anthropic le 30 novembre, mais reste disponible en statut déprécié sur Amazon Bedrock. Anthropic précise d'ailleurs que Bedrock et Google Cloud fixent leurs propres calendriers. Ce n'est pas une erreur de documentation : c'est le fonctionnement normal d'un marché où un modèle est revendu par plusieurs clouds.

```mermaid
flowchart TD
    A["Date d'extinction atteinte"] --> B["Échec franc : erreur 404 ou 410"]
    A --> C["Reroutage automatique vers le remplaçant"]
    A --> D["Dates différentes selon la plateforme"]
    B --> E["Incident visible : alertes, astreinte, correctif"]
    C --> F["Incident silencieux : format, comportement ou coût changent sans erreur"]
    D --> G["Incident de cohérence : même modèle actif ici, retiré là"]
    style B fill:#2b3a42,stroke:#00a8cc,stroke-width:2px,color:#fff
    style C fill:#4a2b2b,stroke:#cc0000,stroke-width:2px,color:#fff
    style D fill:#3a4b5c,stroke:#00a8cc,stroke-width:2px,color:#fff
```
*Trois mécaniques d'extinction, trois natures d'incident. Seule la première déclenche une alerte.*

À mon sens, pour un opérateur, le reroutage silencieux est le pire des trois. Une erreur 404 déclenche une astreinte. Un modèle qui change sans prévenir déclenche, trois semaines plus tard, une réclamation client que personne ne sait relier à sa cause.

Le calendrier divergent, lui, impose une discipline : un parc réparti entre l'API OpenAI directe et Azure vit avec deux horloges pour la même famille de modèles. Sur Azure, vérifiez déploiement par déploiement ce que signifie une date passée. Le tableau de retraite classe encore o3 en Deprecated, alors que la politique de cycle de vie tient pour retiré tout modèle dont la date de fin d'inférence est dépassée.

![INLINE 1](https://storage.googleapis.com/wifirst-tech-blog.firebasestorage.app/images/gpt-5-o3-extinction-11-decembre-remplacer-pas-migrer-inline-1.png)
*Une passerelle, quatre fournisseurs, quatre horloges : sans point de passage unique, chaque échéance se découvre application par application.*

## Même fiche de poste, autre employé

Remplacer un modèle, c'est un peu comme remplacer le technicien de nuit de votre centre de supervision par un intérimaire plus diplômé. Même fiche de poste, même badge, mêmes accès. Mais il rédige ses tickets à sa façon, il est plus bref, et quand une consigne lui paraît floue, il préfère demander avant d'agir. Personne ne lui reprochera sa prudence. Sauf à 3 heures du matin, quand personne n'est là pour lui répondre.

Microsoft le formule sans détour dans son [guide de migration Foundry](https://learn.microsoft.com/en-us/azure/foundry/foundry-models/concepts/model-migration) : changer de modèle n'est pas une modification d'une ligne. Un autre modèle peut déplacer en silence le ton, la mise en forme, la structure du JSON, la latence, le coût ou la façon d'appeler les outils.

Côté OpenAI, la table de correspondance est claire. `gpt-5` et `o3` cèdent la place à `gpt-6.2-sol`, `gpt-5-mini` à `gpt-6.1-terra`, `gpt-5-nano` à `gpt-6-luna`. Les versions pro (`gpt-5-pro`, `o3-pro`) basculent elles aussi vers `gpt-6.2-sol`, avec un mode de raisonnement pro à activer dans l'API Responses. Des blogs tiers citent d'autres noms de successeurs : seule la page de dépréciations d'OpenAI fait foi.

Le [guide de migration vers GPT-6.2](https://developers.openai.com/api/docs/guides/latest-model) détaille ensuite ce qui bouge. Quatre changements méritent l'attention d'un CTO.

**Le hasard ne se règle plus.** Les paramètres qui pilotaient l'aléa de la génération, `temperature` et `top_p` en tête, sont à omettre, tout comme la demande de probabilités par token. Anthropic converge : depuis sa version d'API `2026-10-21`, ces réglages, `top_k` compris, provoquent une erreur 400. Ma lecture : si vos tests de non-régression reposaient sur une température à zéro pour obtenir des sorties reproductibles, cette hypothèse ne tient plus, ni sur la famille GPT-6.2, ni sur la dernière version de l'API d'Anthropic. Il faut désormais tester des propriétés de la sortie, pas des chaînes exactes.

**La plomberie change.** L'appel d'outils (la capacité du modèle à déclencher une fonction de votre code) exige désormais l'API Responses. L'effort de raisonnement se recalibre : le guide conseille de démarrer au niveau `medium` et de convertir les anciens réglages `none` ou `minimal` en `low`. Enfin, l'option de rétention du cache de prompt change de nom et de forme, au profit de `prompt_cache_options.ttl`.

**L'ordre et la mémoire.** Les instructions de haut niveau sont désormais ajoutées après l'entrée. Pour profiter du cache, OpenAI recommande de placer les consignes stables dans un premier message de rôle `developer`. Plus délicat, l'API Responses abandonne les éléments de raisonnement accumulés quand on édite l'historique ou qu'on change de modèle, avec un risque signalé de baisse de qualité et de hausse de la consommation de tokens. Une session longue qui change de modèle en route perd donc une partie de son contexte de raisonnement.

**Le caractère.** La sortie est plus concise par défaut. Et sur une tâche ambiguë, le modèle peut proposer une prochaine étape puis attendre une confirmation. Devant un humain, c'est une qualité. Devant un script, c'est un blocage.

![INLINE 2](https://storage.googleapis.com/wifirst-tech-blog.firebasestorage.app/images/gpt-5-o3-extinction-11-decembre-remplacer-pas-migrer-inline-2.png)
*Deux sorties presque identiques. Presque : c'est dans cet écart que les automatisations cassent, ou pire, se trompent sans bruit.*

### Et la facture ?

Les tarifs standard d'OpenAI, relevés le 7 décembre sur sa [page de prix](https://developers.openai.com/api/docs/pricing), donnent un premier ordre de grandeur. Cette page n'est pas datée : revérifiez-la le jour de votre arbitrage.

| Modèle retiré → remplaçant | Entrée | Entrée cachée | Sortie | Variation au token (calcul d'auteur) |
|---|---|---|---|---|
| gpt-5 → gpt-6.2-sol | 1,25 → 2,00 | 0,125 → 0,10 | 10,00 → 10,00 | entrée x1,6 ; sortie inchangée |
| gpt-5-mini → gpt-6.1-terra | 0,25 → 1,00 | 0,025 → 0,05 | 2,00 → 5,00 | entrée x4 ; sortie x2,5 |
| gpt-5-nano → gpt-6-luna | 0,05 → 0,10 | 0,005 → 0,01 | 0,40 → 0,50 | entrée x2 ; sortie x1,25 |
| o3 → gpt-6.2-sol | 2,00 → 2,00 | 0,50 → 0,10 | 8,00 → 10,00 | entrée inchangée ; sortie +25 % |

*Tarifs standard en USD par million de tokens, contexte court (jusqu'à 272 000 tokens). Les versions pro ne figurent pas : le coût du mode pro n'est pas détaillé.*

Les ratios de la dernière colonne sont mon calcul, sur les prix publiés. Deux lectures s'en dégagent. D'abord, quiconque avait choisi `gpt-5-mini` pour son coût paiera, au token, quatre fois plus cher en entrée et 2,5 fois plus cher en sortie. Ensuite, l'entrée cachée de `gpt-6.2-sol` revient moins cher que celle de `gpt-5`, et surtout que celle d'`o3`. Le renommage des options de cache n'a donc rien de cosmétique : une migration qui casse le cache se prive d'une des rares baisses de prix du tableau.

Dernier avertissement, le plus important : ces ratios valent par token, pas par tâche. Le volume de tokens de raisonnement consommé par chaque remplaçant n'est pas publié. Un modèle plus cher au token mais plus concis peut coûter moins par ticket rédigé ; l'inverse est tout aussi possible. Ne transformez pas ce tableau en budget sans mesure.

## La nuit où le pipeline attend une confirmation

Le signal terrain existe déjà. Sur le [forum communautaire d'OpenAI](https://community.openai.com/t/deprecation-notice-upcoming-model-shutdowns-in-2026/1379553), un développeur déplorait fin mai la perte répétée de solutions de repli stables, et concluait que remplacer n'est pas migrer. Un autre constatait en avril que le remplaçant officiel d'un modèle de synthèse vocale suivait mal ses instructions. Témoignages individuels, pas une statistique. Ils disent pourtant bien la nature du risque.

Transposons à un opérateur Wi-Fi, par principe et sans présumer de l'outillage de quiconque. Trois scénarios suffisent.

**L'agent NOC qui produit du JSON.** Il lit une alerte, la qualifie, puis produit un objet structuré que l'outil de ticketing ou une automatisation consomme directement. Imaginons que le nouveau modèle, plus concis, omette un champ vide ou reformule une valeur attendue. Soit le parseur casse, et c'est le bon cas. Soit l'automatisation applique une valeur par défaut, et une alerte critique part en file basse priorité sans que rien ne clignote.

**L'assistant client d'un hôtel ou d'une résidence étudiante.** Un résident demande comment se connecter. L'ancien modèle déroulait les étapes ; le nouveau répond en deux lignes, plus élégantes, mais oublie peut-être celle qui évitait l'appel au support. Le ton, la longueur, le niveau de détail sont des propriétés du produit. Elles changent avec le modèle.

**Le job de nuit sans humain.** Une chaîne automatique enrichit des tickets entre 2 et 5 heures du matin. Face à une consigne un peu floue, le remplaçant propose une prochaine étape et attend qu'on la valide. Aucune erreur, aucun 404. Juste une file qui ne bouge plus, et une équipe du matin qui découvre le retard.

![INLINE 3](https://storage.googleapis.com/wifirst-tech-blog.firebasestorage.app/images/gpt-5-o3-extinction-11-decembre-remplacer-pas-migrer-inline-3.png)
*Pas d'erreur, pas d'alerte : un assistant qui attend poliment une confirmation que personne ne donnera avant le matin.*

Deux autres échéances aggravent le tableau. La première touche la personnalisation. Le 15 décembre, la création en libre-service de jobs de fine-tuning (l'affinage d'un modèle sur vos propres données) ferme pour toutes les organisations. La date a été avancée depuis le 6 janvier 2027, après des restrictions progressives en mai et en juillet. L'inférence sur les modèles déjà affinés continue, mais seulement jusqu'à la retraite de leur modèle de base : un modèle affiné vit et meurt avec sa base.

La seconde est presque ironique. Le 30 novembre, OpenAI a fermé l'essentiel de son outillage d'évaluation hébergé : l'API Evals et son tableau de bord, les jeux de données, l'optimiseur de prompts et les correcteurs automatiques, pour lesquels la documentation cite Promptfoo comme remplaçant. Le même jour ont disparu les objets de prompt réutilisables hébergés par OpenAI (qui conseille de rapatrier les prompts dans le code), ainsi qu'Agent Builder. Ma lecture : l'outillage qui aurait dû valider la migration a disparu onze jours avant les modèles. Vos évaluations doivent vous appartenir, et tourner hors de chez le fournisseur qu'elles évaluent.

## Gérer un modèle comme un firmware

Aucun opérateur sérieux ne pousse un nouveau firmware sur des milliers de bornes Wi-Fi un vendredi soir, sans inventaire, sans mesure de référence et sans plan de retour arrière. Le 11 décembre tombe un vendredi. Le modèle qui rédige vos tickets mérite la même discipline que le logiciel de vos points d'accès.

Microsoft découpe la migration en six phases : découverte, évaluation, adaptation, validation, déploiement, retrait. Son guide note que, lorsqu'une migration bloque, c'est le plus souvent à la validation, faute de suite d'évaluation. C'est exactement là qu'il faut investir. Le dispositif que je recommande tient en cinq briques.

**1. L'inventaire.** On ne migre pas ce qu'on ne voit pas. OpenAI expose un champ `shutdown_date` via `GET /v1/models` : de quoi surveiller les échéances par programme plutôt que par veille de blogs. Anthropic propose, dans sa console, un export CSV de l'usage par clé API et par modèle. Sur Azure, je recommande une revue déploiement par déploiement, option de montée de version comprise.

**2. La passerelle et les alias versionnés.** Une passerelle LLM (un point de passage unique entre vos applications et les fournisseurs de grands modèles de langage) centralise le routage, la journalisation et le budget. Surtout, les applications n'y appellent jamais un identifiant d'éditeur, mais un alias interne versionné. `noc-triage-v3` désigne un modèle, ses paramètres et son prompt. Migrer revient alors à publier `noc-triage-v4`, pas à lancer une recherche sur vingt dépôts de code.

**3. Un jeu de référence et des évaluations portables.** Constituez un *golden set* à partir de requêtes réelles, puis gelez-le. Microsoft prévient que la capture de traces doit être activée explicitement et n'est jamais rétroactive : ce que vous n'enregistrez pas aujourd'hui n'existera pas à la prochaine migration. Les évaluations tournent dans votre intégration continue (CI), avec un outil indépendant du fournisseur évalué.

**4. Rejouer, puis exposer progressivement.** OpenAI conseille lui-même de soumettre des requêtes représentatives aux deux modèles, et de comparer sorties, latence et coût avant de basculer le trafic de production. Microsoft ajoute une règle précieuse : rejouer d'abord la configuration actuelle, sans la moindre retouche, sur le modèle cible. C'est la seule façon d'isoler l'effet du modèle de celui de vos modifications de prompt.

Viennent ensuite le mode *shadow* (le nouveau modèle traite le trafic réel sans que sa réponse soit utilisée), un canary par paliers, puis un corridor de retour arrière, que Microsoft suggère d'environ trente jours. Un plan publié par un prestataire, qui vend lui-même de l'évaluation, propose un golden set de 100 à 300 entrées réelles et des paliers à 5, 25 puis 100 %. Prenez-le comme un ordre de grandeur, pas comme une norme.

**5. Alerter sur la dérive.** Deux indicateurs à suivre en continu, alias par alias : le coût par tâche (pas par token) et la conformité du format de sortie. Concrètement, le taux de réponses valides contre le schéma attendu, leur longueur et la fréquence des demandes de confirmation. Une dérive sur l'un ou l'autre déclenche le retour à l'alias précédent.

```mermaid
flowchart LR
    subgraph CONSO["Consommateurs"]
        A1["Agents NOC : triage et tickets"]
        A2["Assistants de support client"]
    end
    subgraph GW["Passerelle LLM"]
        G1["Alias versionné : noc-triage-v3"]
        G2["Routage pondéré et journalisation"]
        G3["Budget et alertes de dérive : coût par tâche, format"]
    end
    A1 --> G1
    A2 --> G1
    G1 --> G2
    G2 --> P1["OpenAI direct"]
    G2 --> P2["Azure Foundry"]
    G2 --> P3["Anthropic"]
    G2 --> P4["Google"]
    G2 --> G3
    E1["Golden set gelé et évaluations portables"] --> E2["Porte de validation en CI"]
    E2 --> E3["Shadow puis canary par paliers"]
    E3 -->|"Validé"| G1
    E3 -->|"Régression"| E4["Retour à l'alias précédent"]
    G3 -.->|"Dérive détectée"| E4
    style G1 fill:#3a4b5c,stroke:#00a8cc,stroke-width:2px,color:#fff
    style E4 fill:#5c3a3a,stroke:#cc3333,stroke-width:2px,color:#fff
```
*Architecture cible : les applications appellent un alias, la passerelle choisit le fournisseur, les évaluations décident de la bascule. Les paliers de canary sont à calibrer, pas à copier.*

Un détail de calendrier mérite d'être exploité ; c'est une lecture d'auteur. Le calendrier divergent, piège quand il surprend, devient un atout quand on le connaît. Après le 11 décembre, plus de retour possible vers `gpt-5` sur l'API OpenAI directe, sauf capacité dédiée obtenue auprès de l'éditeur. Sur Azure, `gpt-5` reste annoncé jusqu'au 9 février 2027, à confirmer pour votre région et votre abonnement. Une passerelle multi-plateforme transforme ces deux mois en corridor de repli. Pour `o3`, en revanche, Azure ne sauve personne : sa date y est déjà passée.

## Six mois, soixante jours : l'écart se négocie

Les politiques publiées sont un plancher, pas un contrat. OpenAI annonce au moins six mois de préavis pour ses modèles en disponibilité générale (GA), trois mois pour les variantes spécialisées, parfois deux semaines pour les préversions. Anthropic et Azure s'engagent sur 60 jours. L'écart, environ quatre mois, sépare une migration propre d'une migration bâclée.

Les clouds ajoutent leurs propres règles. Vertex AI promet au moins douze mois de vie après la sortie d'un modèle GA, et s'interdit d'avancer une date. Azure désigne son remplaçant officiel environ 90 à 120 jours avant la retraite, sans extension possible des dates.

Ce qui suit relève de ma recommandation, pas de clauses publiées par les éditeurs. Pour un usage de production, je négocierais six points :

1. **Un préavis aligné sur le plus long publié**, six mois, quelle que soit la plateforme d'accès.
2. **Une notification double** : email aux contacts techniques et champ lisible par API, sur le modèle de `shutdown_date`.
3. **Un droit à une capacité dédiée après l'arrêt**, le temps de finir la migration. OpenAI évoque déjà cette possibilité au cas par cas.
4. **La divulgation écrite des changements** de comportement et de paramètres du remplaçant, au niveau de détail du guide GPT-6.2.
5. **La plateforme à laquelle s'applique chaque date**, puisque l'éditeur et les clouds qui revendent le modèle n'ont pas la même échéance.
6. **Aucun reroutage vers un autre modèle sans accord explicite** de votre part.

Anthropic s'est par ailleurs [engagé en novembre 2025](https://www.anthropic.com/research/deprecation-commitments) à conserver les poids de ses modèles publics. Utile pour l'histoire de la discipline, sans effet sur un engagement de niveau de service (SLA).

Pour un opérateur dont les propres clients, un groupe hôtelier ou une enseigne, attendent des engagements de continuité, ces clauses n'ont rien de juridisme. Elles conditionnent ce qu'on peut promettre en aval.

## Le préavis donne une date, pas une preuve

Il reste quatre jours. Voici ce qui peut encore se faire d'ici vendredi :

- Lister chaque appel vers les six identifiants, plateforme par plateforme.
- Lancer dès aujourd'hui la capture de traces réelles : elles ne sont pas rétroactives.
- Rejouer la configuration actuelle, sans retouche, sur le remplaçant ; comparer sortie, latence et coût par tâche.
- Retirer les paramètres d'échantillonnage, passer à l'API Responses pour les outils, vérifier que le cache tient.
- Tester chaque job sans humain : que se passe-t-il quand le modèle demande une confirmation ?
- Choisir son corridor de repli (Azure jusqu'au 9 février pour `gpt-5`, capacité dédiée, ou rien) et le faire en connaissance de cause.

OpenAI n'a rien raté : le préavis a été tenu au jour près. Mais faites le calcul. Entre la date inscrite dans son identifiant de version (7 août 2025) et son extinction, `gpt-5` aura vécu seize mois sur l'API directe. Azure, de son côté, raisonne sur un cycle standard de dix-huit mois pour ses modèles GA. Voilà l'ordre de grandeur de la durée de vie d'un composant d'IA de production. Elle est plus courte que bien des contrats de service qui s'appuient dessus.

Un composant à durée de vie courte se gère avec un cycle de vie, pas avec un rechercher-remplacer. Les équipes qui auront posé cette semaine la passerelle, les alias et les évaluations vivront le prochain avis de fin de vie comme un changement planifié de plus. Les autres revivront cette semaine. Le préavis donne une date. Seule l'évaluation apporte la preuve.

_Vues personnelles, pas position Wifirst._

## Sources

1. OpenAI, Deprecations (version brute : https://developers.openai.com/api/docs/deprecations.md) — https://developers.openai.com/api/docs/deprecations
2. OpenAI, Latest model / guide de migration GPT-6.2 — https://developers.openai.com/api/docs/guides/latest-model
3. OpenAI, Pricing (page non datée, consultée le 7 décembre 2026) — https://developers.openai.com/api/docs/pricing
4. Anthropic, Model deprecations — https://platform.claude.com/docs/en/about-claude/model-deprecations
5. Anthropic, Commitments on Model Deprecation (4 novembre 2025) — https://www.anthropic.com/research/deprecation-commitments
6. Google, Gemini API deprecations — https://ai.google.dev/gemini-api/docs/deprecations
7. Google Cloud, Vertex AI model versions — https://docs.cloud.google.com/vertex-ai/generative-ai/docs/learn/model-versions
8. Microsoft Foundry, Model retirement schedule — https://learn.microsoft.com/en-us/azure/foundry/openai/concepts/model-retirement-schedule
9. Microsoft Foundry, Lifecycle and support policy — https://learn.microsoft.com/en-us/azure/foundry/openai/concepts/model-retirements
10. Microsoft Foundry, Model migration — https://learn.microsoft.com/en-us/azure/foundry/foundry-models/concepts/model-migration
11. OpenAI Community, fil Deprecation notice: upcoming model shutdowns in 2026 (témoignages individuels) — https://community.openai.com/t/deprecation-notice-upcoming-model-shutdowns-in-2026/1379553
12. ecorpit, plan de migration GPT-5 / o3 (blog tiers à visée commerciale, cité avec réserve) — https://ecorpit.com/openai-gpt-5-o3-shutdown-december-2026-migration/
