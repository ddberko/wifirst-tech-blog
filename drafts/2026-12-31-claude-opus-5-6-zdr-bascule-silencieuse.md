## Un chiffre change, et la promesse faite au client avec lui

Un 5 devient un 6. Sur le papier, c'est tout ce qu'il faut changer dans le code pour passer au nouveau modèle d'Anthropic, Opus 5.6, sorti le 21 décembre. Une ligne modifiée, une revue de code bouclée avant les fêtes, une facture qui ne bouge pas : le prix est exactement celui d'Opus 5.5.

Ce qui bouge, c'est ce qui est conservé. Et pour qui.

Depuis deux ans, beaucoup d'entreprises ont obtenu de leurs fournisseurs d'IA une clause de conservation zéro (Zero Data Retention, ZDR) : une fois la requête traitée, ni la question ni la réponse ne sont stockées. Les DSI l'ont inscrite au registre des traitements. Les équipes commerciales l'ont promise à leurs clients. Chez un opérateur qui gère le Wi-Fi d'hôtels, de résidences étudiantes ou de sièges sociaux, cette promesse peut figurer dans un contrat signé avec un groupe de plusieurs centaines de sites.

Or Opus 5.6 n'hérite pas automatiquement de cette clause. Parfois, votre code le signalera par un refus net. Parfois, il ne dira rien : la requête passera, et les données seront conservées au moins trente jours. C'est ce second cas qui doit vous empêcher de dormir. Et la première semaine de janvier, quand les équipes reviennent et mettent leurs outils à jour, est précisément le moment où il risque de se produire.

## La règle en clair : le passeport ne suffit plus

Anthropic range certains modèles dans une catégorie à part, les « Covered Models ». Au 31 décembre 2026, la liste compte Fable 5, 5.1 et 5.2, Mythos 5, 5.1 et 5.2, et désormais Opus 5.6. Opus 5.5 n'y figure pas. Sonnet 5.6, lancé le même jour, non plus.

Pour ces modèles, le régime par défaut est une rétention de trente jours. Le [guide de migration](https://platform.claude.com/docs/en/models/opus-5-6/migration-guide) l'écrit sans détour : "Claude Opus 5.6 requires 30-day data retention unless your organization is eligible to use it with zero data retention (ZDR). It's a Covered Model, and your current model isn't."

La vraie nouveauté est là. Jusqu'ici, la règle visait Fable et Mythos, des modèles qu'on réserve à des charges particulières et qu'on n'active pas par réflexe. Elle descend maintenant d'un étage, au niveau d'Opus : le modèle qu'on met par défaut un peu partout, vendu au même prix que son prédécesseur.

L'image la plus juste est celle du voyage. Votre accord ZDR historique, que la documentation appelle « Legacy ZDR », est un passeport : toujours valide, il ouvre la plupart des destinations. Les Covered Models exigent un visa en plus. Pour Fable et Mythos, ce visa n'est délivré que sur autorisation expresse. Pour Opus 5.6, il existe un test d'éligibilité, ouvert à l'usage interne et aux offres dites « non promptables » (j'y reviens plus bas), après confirmation par Anthropic et, le cas échéant, acceptation de termes complémentaires.

La [documentation de rétention](https://platform.claude.com/docs/en/manage-claude/api-and-data-retention) le formule ainsi : "Not every organization with a Legacy ZDR arrangement is eligible to use Claude Opus 5.6 under it." Les critères précis, eux, ne sont pas publiés dans les pages que j'ai consultées.

Deux résumés circulent, qui semblent se contredire. Côté presse, The Decoder et Notebookcheck mettent en avant une rétention de trente jours qui touche aussi les clients ZDR, tout en signalant qu'une exemption reste possible. Le changelog d'Anthropic, mis à jour le 22 décembre pour préciser qui est concerné, présente Opus 5.6 comme disponible en ZDR pour les clients entreprise. Les deux raccourcis sont incomplets. Votre contrat existant ne suffit pas, mais il n'est pas caduc : il faut une éligibilité propre au modèle, et confirmée. Tant qu'elle ne l'est pas, vous êtes à trente jours ou sans accès.

Ma formulation : **le ZDR n'est plus acquis, il se vérifie modèle par modèle.**

### Ce que « trente jours » veut dire

Trente jours est un régime nominal, pas un plafond. La page support consacrée aux Covered Models précise "at least 30 days", puis suppression, sauf enquête de sécurité ou obligation légale. Le contenu signalé par les systèmes de détection peut être gardé jusqu'à deux ans, y compris sous ZDR. Par défaut, personne chez Anthropic ne lit vos prompts : seul un petit groupe habilité peut examiner du contenu signalé, et chaque accès est journalisé. Pas d'entraînement sur les données commerciales sans permission explicite.

Le motif avancé par Anthropic tient debout. Certaines attaques ne se voient que sur plusieurs requêtes : le best-of-N (reformuler la même demande des centaines de fois jusqu'à obtenir la réponse interdite), l'espionnage, l'extorsion. Un vigile sans mémoire ne remarque pas l'inconnu qui passe devant la porte pour la dixième fois. Je comprends la logique. Je constate simplement qu'elle a un coût, et que ce coût atterrit dans vos contrats.

## Bruyant contre silencieux : l'erreur 400 est votre alliée

Un détecteur de fumée qui sonne à trois heures du matin est pénible. Une fuite d'eau derrière une cloison, elle, ne sonne jamais : on la découvre le jour où le plafond du voisin cède. La migration vers Opus 5.6 produit les deux.

Le cas bruyant d'abord. Sur l'API Claude, une organisation sous ZDR, sans éligibilité confirmée pour ce modèle, qui appelle `claude-opus-5-6` reçoit une erreur 400 de type `invalid_request_error`, avec ce message : "In order to access this model, your organization or workspace must have data retention enabled." Sur l'offre Claude gérée par Google Cloud, c'est une erreur 403 qui réclame l'activation du partage de données. Sur Bedrock, une `ValidationException`. Le monitoring passe au rouge, quelqu'un ouvre un ticket, on arbitre. Le système a fait son travail. Une organisation déjà en rétention standard, elle, n'a rien à changer.

Attention à ne pas tout mettre sur le compte de la rétention. Le guide de migration prévient qu'un simple changement d'identifiant peut provoquer des 400. Depuis Opus 5.5, les réglages de raisonnement et de choix d'outil se reportent tels quels, mais d'autres points peuvent casser : un historique de conversation modifié est rejeté par défaut, la plupart des mots-clés de schéma non standard sont refusés (sorties structurées et outils stricts), certains noms de serveurs MCP aussi, et sur Bedrock le pilotage d'écran (computer use) impose le nouveau jeu d'outils. Anthropic hiérarchise d'ailleurs lui-même : "Check two things first: the data retention requirement, and whether your code edits earlier turns."

Le cas silencieux, maintenant. Il survient quand la rétention est déjà active sur le périmètre où arrive la requête. Sur l'API Claude, on passe à trente jours workspace par workspace (l'espace qui regroupe clés d'API et réglages). La doc précise : "The setting covers the workspace's requests to every model, not only to Covered Models." Les autres workspaces gardent leur Legacy ZDR. Mais certaines applications permettent de se connecter avec un compte Console sans choisir de workspace : leurs requêtes retombent alors dans le workspace par défaut. Si un ingénieur a basculé celui-là pour tester Opus 5.6 un vendredi soir, ces requêtes suivent, quel que soit le modèle appelé.

Sur Bedrock, la [doc d'Anthropic](https://platform.claude.com/docs/en/build-with-claude/claude-on-amazon-bedrock-legacy) est encore plus directe : "If your account already has data retention turned on, for example to use Claude Fable, prompts and responses for Claude Opus 5.6 are retained too." Le réglage vaut par région, au niveau du compte ou du projet, le projet l'emportant. La réciproque est vraie : le mode `aws_review` qu'exige Opus 5.6 est celui des modèles Fable. L'ouvrir pour l'un remplit la condition de l'autre sur le même périmètre.

Troisième source de silence : les alias. L'identifiant `claude-opus-5-6` est fixe, et une application épinglée sur `claude-opus-5-5` ne bougera pas toute seule. Le danger vient des raccourcis. Dans Claude Code, l'alias `opus` pointe vers Opus 5.6 depuis la version 2.1.354, et c'est le modèle par défaut des offres Pro, Max, Team et de l'API Anthropic. Le même défaut s'applique quand Claude Code passe par Bedrock, Google ou Claude Platform on AWS, à quelques exceptions régionales près ; sur Foundry, c'est Sonnet 5.6.

La [doc ZDR de Claude Code](https://code.claude.com/docs/en/zero-data-retention) le reconnaît noir sur blanc : "Claude Opus 5.6, the default model on most plans, is also a Covered Model." Même logique pour les routeurs et passerelles qui choisissent le modèle à votre place, ou basculent sur un autre en cas d'échec (le fallback) : voir à ce sujet mon billet du 17 décembre sur le routeur Claude Enterprise.

```mermaid
flowchart TD
    A["Passage à Opus 5.6"] --> B{"Rétention déjà active sur ce périmètre ?"}
    B -->|"Oui"| C["La requête passe, les données sont conservées"]
    B -->|"Non"| D{"ZDR confirmé pour ce modèle ?"}
    D -->|"Oui"| E["La requête passe sans rétention"]
    D -->|"Non"| F["Requête rejetée : 400, 403 ou ValidationException"]
    C --> G["Vérifier les engagements pris auprès des clients"]
    F --> H["Rester sur un modèle non couvert ou ouvrir un périmètre à 30 jours"]
    style C fill:#5c3a3a,stroke:#cc3333,stroke-width:2px,color:#fff
    style F fill:#5c4a2a,stroke:#cc9933,stroke-width:2px,color:#fff
    style E fill:#2a503a,stroke:#33cc33,stroke-width:2px,color:#fff
```
*Le chemin dangereux n'est pas celui qui échoue : c'est la branche « Oui » du premier losange, où rien ne se voit.*

C'est le point sur lequel je veux être net : vos tests d'intégration ne vous protégeront pas. Un test voit un 400. Il ne voit pas une rétention. Une requête traitée dans un workspace à trente jours renvoie exactement la même réponse qu'une requête sous ZDR. La non-régression doit donc vérifier la configuration (workspace effectif, mode de rétention du compte, modèle réellement résolu derrière l'alias), pas la réponse.

![INLINE 1](https://storage.googleapis.com/wifirst-tech-blog.firebasestorage.app/images/claude-opus-5-6-zdr-bascule-silencieuse-inline-1.png)
*Deux migrations, deux destins : l'une s'arrête sur une erreur, l'autre remplit un stockage sans que personne ne le remarque.*

## Six portes d'entrée, six régimes

Le même modèle ne se comporte pas de la même façon selon la porte par laquelle on entre. État des lieux au 31 décembre 2026, dix jours après le lancement, sur des documentations qui bougent encore :

| Porte d'entrée | Si le ZDR n'est pas confirmé pour Opus 5.6 | Où le silence peut se glisser | À retenir |
|---|---|---|---|
| API Claude | Erreur 400 `invalid_request_error` | Workspace déjà à 30 jours, ou workspace par défaut | Le réglage couvre tous les modèles du workspace |
| Amazon Bedrock | `ValidationException` tant que le mode n'est ni `aws_review` ni l'ancien `provider_data_share` | Compte ou projet déjà en rétention, par exemple pour Fable | Réglage par région ; le projet prime sur le compte |
| Google Cloud (offre gérée par Google) | Erreur 403 tant que le partage de données n'est pas activé | Une fois le partage activé, la requête passe normalement | Le partage donne à Anthropic accès aux prompts et aux réponses |
| Microsoft Foundry | Rétention configurée par abonnement Azure | Réglage hors de la Console Claude, donc hors de vos contrôles habituels | Éligibilité et réglage à confirmer avec Anthropic ou Microsoft |
| GitHub Copilot | Modèle hors de l'accord ZDR GitHub/Anthropic par défaut | Activation du modèle par un administrateur | Approbation possible pour certains clients Business/Enterprise, usage interne uniquement |
| Claude Code | Erreur ; la doc conseille `/model claude-opus-5-5` | Alias `opus` et modèle par défaut | En Enterprise, Opus 5.5 reste le défaut tant que l'organisation n'autorise pas 5.6 |

Trois points méritent qu'on s'y arrête.

**Bedrock garde, Google partage.** La [fiche modèle AWS](https://docs.aws.amazon.com/bedrock/latest/userguide/model-card-anthropic-claude-opus-5-6.html) est explicite : "To use this model, set your data retention mode to `aws_review`". Les comptes approuvés ZDR peuvent rester en `none` ou `default`. Hors approbation, entrées et sorties sont conservées jusqu'à trente jours dans un stockage géré par Amazon. AWS peut faire relire par un humain le trafic signalé par sa détection d'abus, et ni les entrées ni les sorties ne sont partagées avec Anthropic, qui ne reçoit que des données de dossier (numéro, statut, compte AWS et issue de la revue). Sur l'offre gérée par Google, la logique est inverse : "Data sharing gives Anthropic access to your prompts to this model and its responses." Ce ne sont pas les mêmes acteurs qui voient vos données.

Si vous avez déjà déployé les garde-fous EFS (Enterprise Frontier Safeguards) sur Bedrock, la conservation suit les règles de votre propre bucket ; j'en ai détaillé la mécanique dans [l'article du 25 novembre](/post?slug=claude-bedrock-efs-prompts-cle-astreinte).

**Le verrou existe, servez-vous-en.** AWS fournit des clés de condition IAM (`bedrock:DataRetentionMode` et `bedrock-mantle:DataRetentionMode`). Combinées à une SCP (Service Control Policy, la règle qui s'impose à tous les comptes d'une organisation AWS), elles empêchent un compte d'ouvrir la rétention sans validation préalable.

**L'Europe reste une question ouverte.** À la date de consultation, la fiche AWS ne propose depuis les régions UE, Paris compris, que l'inférence « Global » pour Opus 5.6. Pas d'inférence dans la région, pas de profil géographique européen, alors qu'un profil US existe. Que deviennent les données retenues quand l'inférence est globale ? La [page AWS sur la revue automatisée et humaine](https://docs.aws.amazon.com/bedrock/latest/userguide/automated-review-human-review.html) répond en partie : le contenu signalé traité sous un profil d'inférence global est examiné aux États-Unis, alors que celui traité dans l'UE l'est dans l'UE. Je n'y ai pas trouvé, en revanche, la région où les données sont stockées. C'est une question à poser par écrit. Je ne trancherai pas non plus la question RGPD : aucune source ne le fait à ce stade.

![INLINE 2](https://storage.googleapis.com/wifirst-tech-blog.firebasestorage.app/images/claude-opus-5-6-zdr-bascule-silencieuse-inline-2.png)
*Six plateformes, six états de verrou : recenser les chemins vers un modèle est devenu un exercice de cartographie.*

## Quand vous servez Claude à vos propres clients

Tout ce qui précède concerne votre usage interne. Dès que vous exposez Claude à vos clients, vous changez de catégorie. Une plateforme doit alors faire confirmer son éligibilité et accepter les « Platform Zero Data Retention terms ». Deux exceptions : des termes antérieurs qui couvrent déjà le modèle, ou des offres exclusivement non promptables, confirmées comme telles. Seuls des clients professionnels éligibles, sous accord direct, peuvent recevoir le ZDR. Les autres passent en rétention standard.

La notion pivot est celle d'offre promptable. Une offre l'est quand le client final donne des instructions libres **et** obtient une sortie libre. Un assistant cantonné à un domaine reste promptable si l'utilisateur écrit ce qu'il veut et lit la réponse telle quelle. La [documentation](https://platform.claude.com/docs/en/manage-claude/user-profiles/promptable-offerings) enterre une illusion répandue : "A system prompt alone isn't enough." Un prompt système qui ordonne « ne parle que de Wi-Fi » ne transforme pas un chat en offre non promptable.

Deux règles complètent le tableau. La première porte sur la cascade : "If an eligible end customer serves Claude to their own customers, only their internal use can get ZDR." La seconde porte sur l'étanchéité : un workspace par groupe de clients sur l'API Claude, un compte AWS par groupe sur Bedrock, un projet Google ou un abonnement Azure par groupe. La [page d'éligibilité](https://platform.claude.com/docs/en/manage-claude/user-profiles/check-eligibility) ajoute une phrase qui pourrait servir d'épigraphe à tout cet article : "A wrong setting doesn't return an error."

Côté calendrier, je cite tel quel : "For Claude Opus 5.6, an end customer must be eligible when you first serve them with ZDR on or after February 1, 2027."

### Un cas d'école, hypothétique

Prenons un opérateur de Wi-Fi managé imaginaire. C'est un métier que je connais, mais je ne décris ici ni les outils, ni les contrats, ni les plateformes de Wifirst : c'est une analyse d'auteur, pas un inventaire. Les assistants de notre opérateur fictif manipulent des noms de clients, des numéros de chambre, des adresses MAC, des identifiants de connexion, des journaux de sessions.

Premier monde, l'usage interne : tri des tickets, aide au diagnostic pour le NOC (le centre de supervision réseau), code écrit avec Claude Code. Ce monde est éligible à un examen pour le ZDR. Encore faut-il le demander, et obtenir la réponse par écrit.

Deuxième monde, les offres exposées. Un résumé automatique de ticket envoyé au gestionnaire d'un hôtel, avec des instructions figées et un format fixe, peut être non promptable. Un chat en langage libre pour ce même gestionnaire est promptable : il relève des règles plateforme. Un chat destiné aux voyageurs de l'hôtel tombe sous la règle de cascade, puisque seul l'usage interne du client final, ici le groupe hôtelier, peut prétendre au ZDR.

```mermaid
flowchart LR
    GW{"Passerelle IA : quel périmètre ?"}
    GW -->|"Usage interne"| P1["Périmètre interne : ZDR si éligibilité confirmée"]
    GW -->|"Client professionnel éligible, accord direct"| P2["Périmètre clients éligibles : ZDR"]
    GW -->|"Client non éligible ou service à ses propres clients"| P3["Périmètre clients : rétention 30 jours"]
    P1 --> REG["Registre : modèle, plateforme, durée, lieu, relecteurs"]
    P2 --> REG
    P3 --> REG
    style GW fill:#3a4b5c,stroke:#00a8cc,stroke-width:2px,color:#fff
    style P3 fill:#5c3a3a,stroke:#cc3333,stroke-width:2px,color:#fff
```
*Trois périmètres séparés (workspace, compte AWS, projet Google ou abonnement Azure dédié), et une passerelle qui refuse de les mélanger.*

Le risque, c'est la clause « aucun sous-traitant IA ne conserve vos données » promise à un groupe hôtelier ou à un campus. Elle peut devenir fausse par un simple changement dans la chaîne de modèles : un fallback, un alias, un workspace partagé. Personne n'aura menti. Personne n'aura rien vu.

![INLINE 3](https://storage.googleapis.com/wifirst-tech-blog.firebasestorage.app/images/claude-opus-5-6-zdr-bascule-silencieuse-inline-3.png)
*Trois canaux étanches pour trois régimes de données : la séparation se décide dans l'architecture, pas dans le contrat.*

## Ce que je ferais lundi matin

Cinq gestes pour la première semaine de janvier :

1. **Inventorier tous les chemins vers un modèle** : API, Bedrock, Google, Foundry, Claude Code, Copilot, routeurs et passerelles, avec leurs alias et leurs modèles par défaut.
2. **Épingler les identifiants** et tenir une liste blanche (réglage `availableModels`, politiques IAM côté AWS). Pas de `latest`, pas d'alias en production.
3. **Donner à la passerelle un attribut « régime de rétention »** pour chaque couple modèle × plateforme, et lui faire refuser tout routage ou fallback qui franchit la frontière.
4. **Auditer l'existant** : quels comptes AWS ont déjà `aws_review` ou `provider_data_share` (là, rien n'échouera), quel est le workspace par défaut et qui s'y connecte.
5. **Écrire à l'account team** pour obtenir par écrit la confirmation d'éligibilité à Opus 5.6. En attendant, rester sur Opus 5.5 ou Sonnet 5.6 pour les charges sensibles, en sachant que Sonnet 5.6 a aussi ses ruptures d'API.

Côté achats et DPO (délégué à la protection des données), je proposerais une clause simple : tout nouveau modèle est un changement de traitement, notifié et approuvé avant mise en production. Le registre liste, pour chaque modèle autorisé, la plateforme, la durée de conservation, le lieu et les relecteurs possibles.

J'écrivais le 13 décembre qu'aucun contrat IA ne devrait nommer un modèle. Je maintiens, avec une nuance que cette affaire m'impose. Ne nommez pas le modèle, mais exigez le régime de données de chaque modèle autorisé. Un contrat qui fige « Opus 5.5 » sera obsolète dans six mois. Un contrat qui ignore la rétention modèle par modèle est faux dès la prochaine mise à jour d'un outil.

## L'identifiant de modèle est devenu une clause

Je ne reproche rien à Anthropic. Le motif est défendable, le prix n'a pas bougé, et la documentation est d'une franchise rare : c'est l'éditeur lui-même qui écrit qu'un mauvais réglage ne renvoie pas d'erreur. Ce que je reproche à notre industrie, c'est d'avoir traité l'identifiant de modèle comme un paramètre de performance, rangé à côté de la température et de la taille de contexte.

C'est devenu un paramètre contractuel.

Choisir un identifiant de modèle, c'est désormais choisir un régime de données. Les équipes qui l'auront compris en janvier passeront à Opus 5.6 sereinement, périmètre par périmètre, registre à jour. Les autres le découvriront lors d'un audit client, ou pire, lors d'un incident.

L'erreur 400 vous coûtera une matinée. La requête qui passe sans rien dire peut vous coûter un client.

_Vues personnelles, pas position Wifirst._

## Sources

1. Anthropic, guide de migration Claude Opus 5.6 — https://platform.claude.com/docs/en/models/opus-5-6/migration-guide
2. Anthropic, API and data retention — https://platform.claude.com/docs/en/manage-claude/api-and-data-retention
3. Anthropic, release notes (21/12/2026) — https://platform.claude.com/docs/en/release-notes/overview
4. Anthropic, annonce Claude Opus 5.6 (21/12/2026) — https://www.anthropic.com/news/claude-opus-5-6
5. Claude, changelog rétention Opus 5.6 (21/12, mis à jour le 22/12/2026) — https://claude.com/changelog/claude-opus-5-6-data-retention
6. Claude Help Center, Covered Models — https://support.claude.com/en/articles/15425695
7. Claude Help Center, Data retention practices for Covered Models — https://support.claude.com/en/articles/15425996-data-retention-practices-for-covered-models
8. Anthropic, offres promptables et non promptables — https://platform.claude.com/docs/en/manage-claude/user-profiles/promptable-offerings
9. Anthropic, éligibilité des clients finaux — https://platform.claude.com/docs/en/manage-claude/user-profiles/check-eligibility
10. Anthropic, Claude on Amazon Bedrock — https://platform.claude.com/docs/en/build-with-claude/claude-on-amazon-bedrock-legacy
11. Anthropic, Claude on Google Cloud (offre gérée par Google) — https://platform.claude.com/docs/en/build-with-claude/claude-models-on-google-cloud/google-managed
12. Anthropic, Microsoft Foundry data handling — https://platform.claude.com/docs/en/manage-claude/microsoft-foundry-data-handling
13. Claude Code, Zero data retention — https://code.claude.com/docs/en/zero-data-retention
14. Claude Code, model configuration — https://code.claude.com/docs/en/model-config
15. AWS, fiche modèle Claude Opus 5.6 sur Bedrock — https://docs.aws.amazon.com/bedrock/latest/userguide/model-card-anthropic-claude-opus-5-6.html
16. AWS, Bedrock data retention — https://docs.aws.amazon.com/bedrock/latest/userguide/data-retention.html
17. AWS, Bedrock abuse detection — https://docs.aws.amazon.com/bedrock/latest/userguide/abuse-detection.html
18. AWS, automated review and human review — https://docs.aws.amazon.com/bedrock/latest/userguide/automated-review-human-review.html
19. GitHub, Copilot model hosting — https://docs.github.com/en/copilot/reference/ai-models/model-hosting
20. Anthropic, demande EFS et exemption — https://platform.claude.com/docs/en/manage-claude/enterprise-frontier-safeguards/apply
21. The Decoder (30/12/2026) — https://the-decoder.com/anthropic-limits-zero-data-retention-for-businesses-using-claude-opus-5-6/
22. Notebookcheck (24/12, mis à jour le 26/12/2026) — https://www.notebookcheck.net/Anthropic-mandates-30-day-data-retention-on-Claude-Opus-5-6-even-for-ZDR-customers.1486906.0.html
23. CASRAI (30/12/2026) — https://casrai.org/news/claude-opus-5-6-zero-data-retention-30-days-health-records-2026

Pages de documentation non datées consultées le 31 décembre 2026.
