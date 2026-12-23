## 7 h 40, la caisse ne répond plus

Un samedi de décembre, 7 h 40, dans un magasin qui ouvre à 9 heures : la caisse principale est hors ligne. L'agent IA de l'enseigne, celui qui trie les incidents de ses deux cents points de vente, adresse une demande à l'agent de l'opérateur réseau : reconfigurer le port du switch qui dessert la caisse. Trente secondes passent. L'appel expire. L'agent de l'enseigne renvoie la même demande. À 7 h 52, la caisse fonctionne, mais le port a été reconfiguré deux fois. Et personne, ni chez l'enseigne ni chez l'opérateur, ne sait dire si la seconde opération a écrasé un réglage posé entre-temps par un technicien.

Le scénario est inventé. Ses mécanismes, eux, sont documentés. Les 18 et 21 décembre, OpenAI a ajouté à la version Python de son Agents SDK, le kit de développement qui sert à construire des agents, de quoi parler A2A. Ce protocole, Agent2Agent, permet à un agent d'en appeler un autre comme on appelle un service web. Exposer un agent devient une affaire de quelques lignes. L'exploiter reste entièrement à votre charge.

Ma thèse tient en une phrase : une tâche A2A n'est pas une preuve d'exécution. Sans exploitant nommé, sans clé d'idempotence métier (un identifiant qui garantit qu'une même intervention ne s'exécute qu'une fois), sans procédure de réconciliation, aucun agent exposé ne devrait toucher au réseau.

## Deux briques en trois jours

La nouveauté tient en deux versions. La v0.28.0, publiée le 18 décembre, ajoute un client A2A optionnel et typé, la classe `A2AClient`, qui parle A2A 1.0 sur JSON-RPC, un format d'appel de procédure à distance encodé en JSON [2]. Trois jours plus tard, la v0.29.0 livre l'autre moitié : `A2AExecutor`, qui permet de servir un agent à d'autres agents [1].

L'exécuteur ne sert pas le protocole lui-même. Il se branche sur le *request handler* du SDK A2A officiel, et c'est ce handler qui reçoit les requêtes et stocke les tâches ; l'exécuteur se contente de lancer `Runner.run()`, la boucle d'exécution de l'agent [3]. OpenAI fournit le moteur. Le châssis vient d'ailleurs.

Côté appelant, le client couvre l'essentiel : envoyer un message (y compris pour reprendre une tâche en attente), consulter une tâche, l'annuler, lire l'Agent Card, la fiche d'identité publiée par chaque agent. Il ne gère en revanche ni le streaming, ni les notifications push, ni l'opération `ListTasks` qui permettrait de retrouver une tâche dont on a perdu l'identifiant [3, 4]. Le serveur, lui, peut diffuser statuts et artefacts en continu ; c'est le client typé qui ne sait pas s'y abonner.

La documentation a le mérite de la franchise : « Your application controls authentication, authorization, and private run state. » Elle laisse aussi à l'application le stockage durable, la sérialisation des suites d'une même tâche, le routage de l'annulation, les échéances des appels bloquants et la réconciliation après redémarrage [3, 4]. Sur l'autorisation, je ne refais pas la démonstration : elle est dans « Un jeton par saut : MCP l'exige, A2A pas encore », publié ici le 23 novembre.

L'image que je garde : le SDK transforme votre agent en petit bâtiment de service, avec une belle porte d'entrée. La salle de contrôle, le registre des opérations et le téléphone d'astreinte, c'est à vous de les construire.

![Un agent devenu service : porte d’entrée, salle de contrôle, registre et astreinte](https://storage.googleapis.com/wifirst-tech-blog.firebasestorage.app/images/a2a-openai-agents-sdk-tache-annulee-effet-reel-inline-1.png)
*Le SDK livre la porte d'entrée ; la salle de contrôle, le registre et l'astreinte restent à bâtir.*

## Une tâche n'est pas une transaction

Dans une base de données, une transaction offre une garantie rassurante : elle a eu lieu, ou elle n'a pas eu lieu. Une tâche A2A ne promet rien de tel. C'est un dossier de suivi tenu par le serveur, qui décrit ce que l'agent distant croit être en train de faire.

La spécification A2A 1.0.1 (28 mai 2026) définit huit états, plus une valeur « non spécifiée » [5]. Deux sont actifs : SUBMITTED et WORKING. Deux sont des pauses : INPUT_REQUIRED quand l'agent attend une saisie, AUTH_REQUIRED quand il attend une authentification. Quatre sont terminaux : COMPLETED, FAILED, CANCELED, REJECTED.

Aucun ne signifie « je ne sais pas ». L'incertitude n'a pas d'état côté serveur : elle vit chez l'appelant, sous la forme d'un drapeau `outcome_unknown` que le client OpenAI lève quand il ne peut pas conclure.

```mermaid
stateDiagram-v2
    [*] --> SUBMITTED
    SUBMITTED --> WORKING
    SUBMITTED --> REJECTED
    WORKING --> INPUT_REQUIRED
    WORKING --> AUTH_REQUIRED
    INPUT_REQUIRED --> WORKING
    AUTH_REQUIRED --> WORKING
    WORKING --> COMPLETED
    WORKING --> FAILED
    WORKING --> CANCELED
    note right of FAILED : effet réel possible
    note right of CANCELED : un outil peut encore écrire
```
*Vue simplifiée des transitions du cycle de vie A2A ; l'exécuteur OpenAI n'émet ni REJECTED ni AUTH_REQUIRED.*

À la lecture du code, l'exécuteur OpenAI n'émet en effet jamais ces deux états-là. Une validation humaine se traduit par INPUT_REQUIRED, avec le libellé « Awaiting application approval », et un message distant qui répondrait « Approved » ne vaut pas autorisation. Tant mieux. Sans gestionnaire d'approbation côté application, l'interruption fait simplement échouer la tâche [3, 4].

Reste la question qui fâche : que se passe-t-il si la même demande arrive deux fois ? La spec répond avec une prudence remarquable. L'envoi de message « MAY be idempotent », et l'agent PEUT utiliser l'identifiant de message (`messageId`) pour dédupliquer (§3.3.1). Il peut ; il n'y est pas tenu. Le texte est identique dans la 1.1.0-rc [5, 6].

Dernier détail, et pas le moindre : l'identifiant de tâche (`taskId`) est généré par le serveur. Si la toute première réponse se perd, l'appelant n'a littéralement rien à consulter.

## Quatre lectures trompeuses, à l'épreuve d'un essai local

Pour voir ce que ces nuances donnent en pratique, un essai local reproductible a été monté pour cet article, sur un périmètre volontairement étroit : `openai-agents` 0.29.0 et `a2a-sdk` 1.4.1 sous Python 3.13, un seul processus en boucle locale, tâches stockées en mémoire, modèle scripté (aucun LLM réel), aucune authentification, tracing désactivé, outil factice baptisé `reboot_ap`. Ce n'est ni un audit, ni un benchmark, ni une statistique, et cela ne dit rien d'un serveur qui ajouterait sa propre déduplication. Cela suffit à démonter quatre réflexes de lecture.

### Un timeout ne veut pas dire « rien »

Par défaut, l'envoi est bloquant : sans l'option `return_immediately`, la réponse n'arrive qu'une fois la tâche terminée ou mise en pause (§3.2.2 de la spec). Or `A2AClient` coupe par défaut chaque opération au bout de 30 secondes [4]. Une reconfiguration un peu lente, et l'appelant décroche pendant que le serveur travaille.

Dans l'essai, délai client ramené à 0,5 s, outil de 1,5 s. Le client remonte un timeout avec `outcome_unknown=True` : aucun effet au moment de la coupure, un effet ensuite, et aucun `taskId` reçu. La tâche n'a pu être retrouvée, en COMPLETED, qu'en fixant au départ un `contextId` (identifiant de conversation) côté appelant, puis en interrogeant `ListTasks` en JSON-RPC brut, hors du client typé.

Ce contournement n'est pas une recette. La spec dit qu'un client « SHOULD NOT » fournir de `contextId` sans savoir comment le serveur le traite : c'est une clause à négocier avec le pair. Elle doit en outre rester bornée au propriétaire authentifié, car le préprint A2ABreak signale des injections de contexte entre clients via des `contextId` non protégés [14].

### Renvoyer, c'est doubler

Même `message_id` envoyé deux fois : deux tâches distinctes, deux exécutions de l'outil. La doc OpenAI l'écrit noir sur blanc, réutiliser un `message_id` « alone cannot prevent a duplicate reservation » ; à défaut d'autre mécanisme, il reste la réconciliation manuelle [3]. Une reproduction publique indépendante, sur `a2a-sdk` 1.1.5, aboutit au même constat (deux effets pour une opération) et retombe à un seul effet avec une déduplication applicative [8].

Le piège le plus sournois est ailleurs. `A2AClient` ne relance jamais de lui-même. Le modèle, si. Quand l'appel A2A est enveloppé dans un outil, une erreur d'outil est par défaut renvoyée au modèle, qui peut décider de rappeler l'outil : votre propre agent fabrique le doublon. L'exemple officiel désactive ce comportement (`@tool(failure_error_function=None)`), interdit les appels parallèles et arrête le run au premier résultat [4]. Ces garde-fous valent pour un seul run, pas pour le second lancé par un humain pressé.

![Deux commandes identiques vers le même port de switch avant l’ouverture du magasin](https://storage.googleapis.com/wifirst-tech-blog.firebasestorage.app/images/a2a-openai-agents-sdk-tache-annulee-effet-reel-inline-2.png)
*Deux commandes identiques, un seul port : sans clé d'idempotence métier, le renvoi devient un doublon.*

### CANCELED peut avoir agi

Annuler une tâche A2A, c'est appeler la pizzeria pour annuler une commande. Au téléphone, on vous confirme, l'application affiche « annulée »… mais le livreur était peut-être déjà dans l'escalier. L'annulation est coopérative : le client peut lire CANCELED pendant qu'un outil libère encore ses ressources, et les écritures faites comme les artefacts publiés peuvent survivre [3].

L'essai le montre sans fard. Un outil synchrone de 2 s, annulé à 0,5 s : réponse CANCELED, aucun effet. Trois secondes plus tard, la tâche affiche toujours CANCELED, et l'effet a eu lieu.

L'inverse existe aussi. Annuler une tâche déjà COMPLETED, ou annuler deux fois la même tâche, renvoie une erreur avec `outcome_unknown=True` alors que rien n'a changé. La spec elle-même hésite, entre un §3.3.1 qui dit l'annulation idempotente et un §3.1.5 qui prévoit une erreur pour une tâche déjà annulée. Quant à l'annulation en cascade entre agents, traitée ici le 10 novembre dans l'article sur le kill switch, je n'y reviens pas.

### FAILED n'a pas forcément échoué

L'exemple officiel `after_approval.py` raconte exactement cela : l'entrepôt réserve, la confirmation se perd, la tâche affiche FAILED. Consigne de la doc : vérifier la commande avant de relancer [4]. FAILED ne veut donc pas dire « rien fait ».

Et FAILED ne dit pas toujours pourquoi. Dans l'essai, une panne simulée du fournisseur de modèle côté serveur produit une tâche FAILED sans message ni artefact, et rien sur la cause dans les logs Python, même en DEBUG (le tracing étant désactivé, rien à en conclure sur les traces). Après un redémarrage avec stockage en mémoire, `GetTask` renvoie le même message que pour un identifiant inexistant : le code -32001 (tâche introuvable) existe, mais le client typé ne l'expose pas.

## Qui décroche quand la tâche ne répond plus ?

Mon analyse est simple : exposer un agent en A2A, c'est publier un service. Un service a un propriétaire, avec un nom, une astreinte et un budget d'exploitation. Pas une « équipe IA » qui livre le code et passe au projet suivant.

Ce propriétaire doit tenir au moins les chantiers suivants, la plupart explicitement renvoyés à l'application par la doc, les exemples ou les notes de version d'OpenAI [1, 3, 4] :

| Chantier | Pourquoi il ne se délègue pas |
|---|---|
| Authentification et autorisation | Explicitement laissées à l'application par la doc OpenAI |
| Stockage durable des tâches | Le quickstart utilise `InMemoryTaskStore` : un redémarrage efface tout |
| Sérialisation par tâche | Deux suites d'une même tâche ne doivent pas s'exécuter en parallèle |
| Routage de l'annulation | Un store partagé n'arrête pas un run qui tourne sur un autre processus |
| Arrêts et déploiements | Fermer le handler peut interrompre des runs sans état terminal : des tâches fantômes |
| Approbations et péremption | La spec 1.0.1 ne fixe aucune durée de vie normative à une tâche |
| Montée de version, rollback | Certains runs en pause passent au schéma 1.28, illisible par les anciens workers |
| Astreinte | Quelqu'un doit pouvoir trancher à 7 h 40 |

La ligne « rollback » mérite qu'on s'y arrête. La v0.29.0 sérialise certains runs en pause dans un schéma 1.28, contre 1.26 par défaut, que les workers plus anciens ne savent pas lire. Il faut donc les router vers des workers 0.29.0, y compris pendant un retour arrière [1]. C'est typiquement le détail qui transforme une opération banale en incident.

Les agences de cybersécurité anglo-saxonnes ne disent pas autre chose. Leur guide conjoint « Careful Adoption of Agentic AI Services » (CISA, NSA et homologues australiens, canadiens, néo-zélandais et britanniques, 1er mai 2026) réclame des journaux d'audit unifiés pour les échanges entre agents [11, 12]. Il exclut toute action à fort impact sans validation humaine, exige des procédures de réponse à incident testées et une responsabilité explicitement attribuée pour les effets indésirables. L'ANSSI ne figure pas parmi les signataires ; je vois mal, pour autant, un auditeur français se contenter de moins.

Pour un opérateur qui sert hôtels, enseignes, entreprises et résidences étudiantes, ces effets sont physiques et datés. Le port de la caisse avant l'ouverture. Les bornes Wi-Fi d'une salle pendant un séminaire. La création de comptes le jour de la rentrée. D'où ma règle : la clé d'idempotence doit être métier (site, équipement, intervention, fenêtre horaire), et c'est le service qui agit qui la vérifie, pas l'appelant qui l'espère.

## Le runbook « résultat incertain »

Quand un appel revient en timeout, ou en erreur avec `outcome_unknown=True`, le réflexe est de relancer. C'est précisément ce qu'il ne faut pas faire. Le drapeau est volontairement prudent : il peut être levé alors que rien n'a changé. Le NOC (le centre d'exploitation réseau) doit le lire comme « à vérifier », jamais comme « exécuté » ni comme « échoué ».

```mermaid
flowchart TD
    A["Timeout ou erreur avec outcome_unknown"] --> B["Geler toute relance automatique"]
    B --> C{"taskId connu ?"}
    C -->|"Oui"| D["GetTask chez le pair"]
    C -->|"Non"| E{"Recherche par identifiant métier prévue au contrat ?"}
    E -->|"Oui"| D
    E -->|"Non"| F["Vérifier l'état réel de l'équipement"]
    D --> F
    F --> G{"Effet constaté ?"}
    G -->|"Oui"| H["Clore avec preuve, ne pas rejouer"]
    G -->|"Non, et aucun run actif"| I["Rejouer sous la même clé métier"]
    G -->|"Indéterminé"| J["Escalade humaine, ticket ouvert"]
```
*Runbook « résultat incertain » : geler, consulter, puis vérifier l'équipement avant toute relance.*

Cinq étapes, dans l'ordre. Geler toute relance automatique, y compris celles que le modèle pourrait déclencher. Consulter la tâche si l'on connaît son `taskId`. Sinon, chercher par identifiant métier chez le pair, à condition que cette recherche figure au contrat. Vérifier l'état réel de l'équipement. À défaut de conclusion, escalader vers un humain et laisser le ticket ouvert.

L'avant-dernière étape est le cœur de l'affaire. La source de vérité, c'est le réseau, pas la tâche. Un port se lit, une configuration se compare à la précédente. Une tâche A2A, elle, raconte ce qu'un processus distant a bien voulu enregistrer, parfois juste avant de tomber.

## Observer un agent qu'on n'opère pas

Première règle : `return_immediately=True` pour toute action à effet. L'appelant récupère un `taskId` tout de suite, au lieu de parier sur une réponse bloquante coupée à 30 secondes. La fenêtre de perte ne disparaît pas ; elle rétrécit. Deuxième règle : journaliser systématiquement le ticket métier, le `messageId`, le `contextId`, le `taskId`, l'état et le pair.

Ne comptez pas sur l'outillage pour le faire à votre place. Ni `client.py` ni `executor.py` ne contiennent d'instrumentation de trace, et le client ne pose lui-même que trois en-têtes HTTP (`Accept-Encoding`, `A2A-Version`, `Content-Type`), en plus des en-têtes standard de la bibliothèque HTTP et de ceux qu'ajoute votre propre client : aucun contexte de trace. Détail qui piquera les équipes réseau : ses clients HTTP internes ignorent les proxys définis dans l'environnement [4].

OpenTelemetry, le standard ouvert de télémétrie, a bien défini des conventions A2A (`a2a.task.id`, `a2a.task.state`, `a2a.message.id`), mais au statut « Development » : les noms peuvent encore changer [9]. Le SDK A2A officiel a ajouté un plugin OpenTelemetry en version 1.4.0, qui peut se brancher côté serveur sur le handler. Côté appelant, `A2AClient` n'utilisant pas le client officiel, ce plugin ne devrait pas s'y appliquer ; c'est une déduction tirée du code, non testée [7].

L'éditeur Dash0 pointe deux limites utiles [10]. Une tâche longue peut traverser plusieurs traces, ce qui fait d'`a2a.task.id` la clé de corrélation la plus fiable. Et un agent que vous n'opérez pas ne vous montre que votre propre span client. Sauf s'il partage ses traces, chez le pair, vous êtes aveugle.

Dernière brique : alerter sur les tâches restées trop longtemps en WORKING ou en INPUT_REQUIRED, avec des seuils que vous seul pouvez fixer. L'écart d'échelle donne le vertige. D'un côté, 30 secondes par défaut sur le client OpenAI ; de l'autre, AWS Bedrock AgentCore Runtime, qui accepte A2A, autorise 15 minutes en synchrone, 8 heures en asynchrone sur microVM et 14 jours sur ses Instances [13].

![Comparer la fiche de statut d’une tâche avec l’état réel des ports](https://storage.googleapis.com/wifirst-tech-blog.firebasestorage.app/images/a2a-openai-agents-sdk-tache-annulee-effet-reel-inline-3.png)
*La source de vérité reste l'équipement : un statut de tâche se vérifie contre les ports, jamais l'inverse.*

## Ma position : lire dès maintenant, agir après recette

Je tranche. Lecture seule (diagnostic, inventaire, état d'un port, collecte de journaux) : oui, dès maintenant. Au pire, une réponse perdue ou dupliquée coûte du temps, pas un incident. Action à effet (reboot, reconfiguration, commande, ticket facturé) : seulement après une recette qui rejoue, sur votre pile et avec votre pair, six pannes.

1. **Réponse perdue** : le serveur agit, l'appelant ne reçoit rien.
2. **Renvoi** du même message, par le code puis par le modèle.
3. **Annulation** pendant qu'un outil travaille.
4. **Redémarrage** du serveur avec des tâches actives.
5. **Panne du fournisseur de modèle** en cours de tâche.
6. **Rollback** de version avec des runs en pause.

Pour chacune, deux questions. Combien d'effets réels sur l'équipement ? Le NOC sait-il le dire sans ouvrir le code ? L'essai décrit plus haut ne remplace pas cette recette : un processus, un modèle scripté, aucune authentification. Il montre seulement que, réglages par défaut, les pièges existent.

Ce qui arrive aidera, sans tout régler. A2A 1.1, toujours en release candidate (tag du 29 octobre), introduit un compteur `generation` par tâche, le long-polling de `GetTask` et une condition `ifGenerationMatch` qui refuse un message de suivi si la tâche a bougé entre-temps [6]. Utile contre la concurrence sur une tâche existante. Inopérant contre le doublon à la création. La préversion 1.5.0-rc.0 du SDK Python officiel (22 décembre) implémente ces mécanismes et ajoute une file `DatabaseWorkQueue` pour gérer la propriété des tâches entre réplicas, mais `openai-agents` exige `a2a-sdk>=1.4.0,<2` et la compatibilité n'est pas testée [7].

Côté sécurité, gardez en tête le préprint A2ABreak : 11 vulnérabilités recensées dans la spécification A2A elle-même, pas dans le SDK d'OpenAI [14]. Le protocole, projet hébergé par l'Agentic AI Foundation (AAIF) depuis août [15], mûrit vite. Pas encore assez pour qu'on lui confie un port de caisse à 7 h 40 sans filet.

Un agent exposé n'est pas une démo qui répond : c'est un service qui agit. La question n'est plus « est-ce que ça marche ? », mais « qui décroche quand ça ne répond pas ? ». Si vous n'avez pas de nom à mettre en face, vous n'avez pas encore de service. Vous avez un risque avec une API.

---

_Vues personnelles, pas position Wifirst._

## Sources

1. OpenAI, openai-agents-python, release v0.29.0 (21 décembre 2026) — https://github.com/openai/openai-agents-python/releases/tag/v0.29.0
2. OpenAI, openai-agents-python, release v0.28.0 (18 décembre 2026) — https://github.com/openai/openai-agents-python/releases/tag/v0.28.0
3. OpenAI Agents SDK, documentation A2A (vue d'ensemble, client, executor) — https://openai.github.io/openai-agents-python/a2a/ ; https://openai.github.io/openai-agents-python/a2a/client/ ; https://openai.github.io/openai-agents-python/a2a/executor/
4. OpenAI, code et exemples A2A v0.29.0 — https://github.com/openai/openai-agents-python/tree/v0.29.0/examples/a2a
5. A2A, spécification 1.0.1 (28 mai 2026) — https://github.com/a2aproject/A2A/blob/v1.0.1/docs/specification.md
6. A2A, spécification 1.1.0-rc (29 octobre 2026) — https://github.com/a2aproject/A2A/blob/v1.1.0-rc/docs/specification.md
7. a2a-python, CHANGELOG 1.4.x et tag 1.5.0-rc.0 — https://github.com/a2aproject/a2a-python
8. Reproduction « réponse perdue » (dépôt individuel) — https://github.com/arjun2075/a2a-lost-response-repro
9. OpenTelemetry, conventions sémantiques A2A (statut Development) — https://github.com/open-telemetry/semantic-conventions-genai/blob/main/docs/a2a/README.md
10. Dash0, guide de tracing A2A avec OpenTelemetry (16 décembre 2026) — https://www.dash0.com/guides/tracing-a2a-agents-with-opentelemetry
11. CISA et partenaires, Careful Adoption of Agentic AI Services (1er mai 2026) — https://content.govdelivery.com/accounts/USDHSCISA/bulletins/41544ff
12. Centre canadien pour la cybersécurité, Careful Adoption of Agentic AI (mai 2026) — https://www.cyber.gc.ca/en/guidance/careful-adoption-agentic-ai
13. AWS, quotas Bedrock AgentCore — https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/bedrock-agentcore-limits.html
14. Lotfi, Rahman, Karim, Bertino, A2ABreak (préprint arXiv, v3 du 24 octobre 2026) — https://arxiv.org/abs/2609.10871
15. AAIF, « A2A joins AAIF » (17 août 2026) — https://aaif.io/blog/a2a-joins-aaif
