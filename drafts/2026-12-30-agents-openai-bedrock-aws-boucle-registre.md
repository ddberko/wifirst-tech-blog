## Un agent échoue, son dossier reste vide

Un agent logiciel reçoit une mission, se met au travail, appelle deux outils, puis échoue en plein milieu. Le lendemain, vous ouvrez son dossier : la demande initiale, un statut « au repos », aucune erreur signalée. Rien d'autre.

Ce n'est pas un scénario inventé pour faire peur. C'est le comportement documenté de la préversion d'Amazon Bedrock Managed Agents for OpenAI, le service où AWS fait tourner pour vous des agents propulsés par les modèles d'OpenAI, sans que vous ayez à coder la boucle qui les pilote [5].

Pourquoi en parler maintenant ? Le 28 décembre, AWS a publié un billet technique qui transforme cette préversion en mode d'emploi [1]. La promesse parle à toute DSI qui opère pour d'autres : intégrateurs, éditeurs SaaS (logiciel vendu en service), opérateurs qui gèrent des milliers de sites pour des enseignes ou des hôtels. Moins de code d'orchestration, plus de temps pour le métier.

J'ai lu la documentation comme un contrat de partage des responsabilités. Je n'ai rien testé : tout vient des pages AWS consultées le 30 décembre 2026. Mon verdict tient en une phrase. Confier la boucle à AWS ne lui confie ni le cloisonnement entre vos clients, ni la preuve de ce que l'agent a fait, ni la reprise après échec, et aucune région européenne n'est ouverte.

## AWS conduit, vous répondez du reste

Premier réflexe à corriger : ce n'est pas un lancement. Le service, que j'abrégerai BMA, a connu une préversion limitée dès le 28 avril 2026 [18], puis une préversion le 29 septembre dans trois régions américaines [17], relayée début octobre [19].

Le vrai changement date du 1er décembre. AWS a ouvert un nouveau point d'accès d'API, `bedrock`, et y réserve désormais les nouveautés. Les sessions (une conversation de travail avec l'agent) et leurs items (la trace de chaque étape) créés sur l'ancien point d'accès, `bedrock-mantle`, ne sont pas repris [10]. Aucune date d'arrêt de l'ancien n'est publiée.

Conséquence pratique : tout contenu antérieur à décembre est en partie périmé, analyses tierces sérieuses comprises [24]. Même le tutoriel vers lequel renvoie le billet du 28 décembre utilise encore l'ancien point d'accès, d'anciennes permissions et un identifiant de modèle sans préfixe, incompatibles avec le nouveau [7][10][15]. À revérifier le jour où vous vous lancez.

Maintenant, une image pour fixer les idées. Louer une voiture avec chauffeur, c'est confier la conduite. Ce n'est pas confier la liste des passagers autorisés, ni le carnet de bord, ni la responsabilité d'un colis livré à la mauvaise adresse. BMA fonctionne exactement ainsi.

AWS opère l'API, la boucle agentique (le harnais de Codex, l'agent de code d'OpenAI), le stockage des sessions et l'inférence. Vous répondez du rôle de session, des environnements d'exécution et de tout ce qu'ils atteignent, des outils et de leurs autorisations, des données, et de ce que l'agent a le droit de faire [3]. Côté exécution, trois options : AgentCore Runtime (l'environnement d'exécution géré par AWS, mais déployé dans votre compte), une machine que vous hébergez, ou rien du tout [2].

```mermaid
flowchart LR
  subgraph OP["Opérateur : à construire"]
    F["Façade : client vers session"]
    R["Registre des actes"]
  end
  subgraph AWS["AWS opère (BMA, US ou Inde)"]
    L["Boucle Codex"]
    S["Sessions et items"]
    M["Inférence OpenAI"]
  end
  subgraph ACC["Votre compte ou vos machines"]
    E["Environnement d'exécution"]
    G["AgentCore Gateway et outils"]
  end
  F -->|"SigV4, rôle IAM"| L
  L --> M
  L --> S
  E -->|"connexion sortante"| L
  L --> G
  L -->|"flux d'événements"| R
  S -->|"export des items"| R
```
*La ligne de partage telle que je la lis dans la documentation. Le bloc « Opérateur » n'existe pas dans le service : c'est ce qu'il vous reste à construire.*

Le côté « vous » mérite qu'on s'y arrête, car la documentation de sécurité est d'une franchise rare. Toute commande exécutée sur AgentCore Runtime peut lire les identifiants du rôle d'exécution. Ces identifiants restent valides jusqu'à expiration, même après suppression de la session. Et en mode réseau public, la même commande peut joindre n'importe quel hôte sur Internet [3].

Traduction : un agent détourné par une instruction piégée dans un document dispose d'une clé et d'une porte de sortie. AWS demande d'ailleurs un Runtime et un rôle distincts pour chaque niveau de confiance, ainsi que le mode VPC (réseau privé virtuel) [3]. On retrouve les trois premiers risques du Top 10 agentique de l'OWASP, la référence communautaire en sécurité applicative : détournement d'objectif, mésusage d'outils, abus de privilèges [22].

## Cloisonnement : un hôtel où chaque badge ouvre tout l'étage

Une phrase de la documentation devrait arrêter net tout opérateur multi-clients : « No per-user isolation in the preview » [3][4]. Quiconque dispose des permissions sur les sessions et les agents d'un compte et d'une région peut voir, utiliser et supprimer tous ceux qui s'y trouvent.

Imaginez un hôtel où le badge de la chambre 112 ouvre aussi la 114, la 116 et le coffre de la réception. L'ascenseur fonctionne, le petit-déjeuner est servi. Mais vous n'y logeriez pas deux clients concurrents.

Les détails aggravent le tableau. Tous les identifiants de ressources du service (les ARN) passent par un unique projet nommé `default` [3], et la politique d'exemple accorde `bedrock:*OpenAI*` sur `project/default/*`, soit toutes les sessions et tous les agents du compte dans la région [7]. Plusieurs applications clientes peuvent travailler dans la même session. Un message envoyé pendant un tour, c'est-à-dire un cycle de travail de l'agent, le réoriente [1][5].

Deux finesses encore. Quand l'agent est décrit directement dans la session plutôt qu'enregistré à part, l'appelant n'est pas contrôlé sur le profil d'inférence (la désignation du modèle) ni sur la passerelle d'outils choisis [3]. Et si des routes de tags existent [9], aucun cloisonnement par tag n'est documenté : ne bâtissez rien dessus.

![INLINE 1](https://storage.googleapis.com/wifirst-tech-blog.firebasestorage.app/images/agents-openai-bedrock-aws-boucle-registre-inline-1.png)
*Dans la préversion, le compte et la région forment la seule cloison native : à l'intérieur, toutes les sessions partagent le même hall.*

Ma recommandation, qui est la mienne et pas celle d'AWS : **un compte AWS par client**, ou au minimum par classe de sensibilité. Rôles, listes de sessions, quotas, configuration de chiffrement et rétention se raisonnent tous au niveau du compte. Le coût est réel. Il faut une fabrique de comptes, et le déploiement comme l'observabilité se multiplient d'autant.

Si ce modèle est hors de portée, une **façade opérateur** devient obligatoire, toujours selon moi. Aucun client final ne reçoit de droits sur BMA. La façade tient la table qui associe chaque client à ses sessions, refuse tout identifiant hors périmètre et n'expose jamais les listes.

Une piste que la documentation ne décrit pas et que je n'ai pas testée : des politiques de session STS (le service d'identifiants temporaires d'AWS) restreintes à l'ARN d'une seule session. Les opérations de lecture, d'envoi, de consultation des items et de suppression s'autorisent en effet sur cet ARN [3]. À valider par un test d'intrusion croisée avant d'y croire.

## Résidence et rétention : hors d'Europe, jusqu'à ce que vous effaciez

Au 30 décembre, BMA tourne dans quatre régions : us-east-1, us-east-2 et us-west-2 aux États-Unis, ap-south-1 à Mumbai. Aucune dans l'Union européenne [2]. Les items et événements restent stockés dans la région de la session jusqu'à leur suppression [3].

Le profil d'inférence fixe aussi où le calcul est servi. Le préfixe `us.` reste aux États-Unis, `in.` à Mumbai, et `global.` peut être servi par n'importe quelle région commerciale [7]. Les profils d'inférence applicatifs, ceux qu'on crée soi-même, ne sont pas acceptés [7].

Côté rétention, trois faits à consigner noir sur blanc. Les items de session sont conservés même quand l'inférence, elle, ne conserve rien [3]. Une session supprimée devient inaccessible immédiatement, mais son effacement ne commence qu'à 28 jours et s'achève sous 31 jours [3]. Enfin, rien ne part tout seul : sessions et agents ne sont jamais supprimés automatiquement [1].

Côté modèle, le trafic OpenAI signalé par un classifieur d'abus peut être conservé jusqu'à 30 jours, modèles gpt-oss exceptés. Une option de rétention nulle chez OpenAI (ZDR, zero data retention) existe, en préversion et sous condition d'éligibilité [16].

Une clé de chiffrement client est possible, à raison d'une configuration par compte et par région, mais identifiants, statuts, horodatages et identité du créateur restent hors de sa portée [9].

![INLINE 2](https://storage.googleapis.com/wifirst-tech-blog.firebasestorage.app/images/agents-openai-bedrock-aws-boucle-registre-inline-2.png)
*Quatre régions, aucune en Europe : pour un client européen, chaque session vit hors de l'Union jusqu'à son effacement effectif.*

Reste la question juridique de ces transferts vers les États-Unis et l'Inde. Elle appartient à votre DPO (délégué à la protection des données), pas à ce billet : je n'ai pas vérifié l'encadrement applicable et je ne prétendrai pas le connaître. Ce que je sais, c'est qu'elle se tranche avant le premier client, pas après.

## Traçabilité : une boîte noire qui n'enregistre que les vols réussis

Revenons à l'agent du début. La documentation l'écrit sans détour : « In the preview, a failed turn isn't recorded durably » [5]. Après un échec, la session s'affiche `idle`, le champ `error` vaut `null`, et les items ne contiennent que le message d'entrée. Pour savoir qu'un tour a échoué, il faut avoir ouvert le flux d'événements avant d'envoyer le travail [5].

Autrement dit, une boîte noire d'avion qui n'enregistrerait que les vols sans incident.

Deux subtilités aggravent le cas. Les items d'un tour en cours n'apparaissent qu'à la fin [4][5]. Et le flux d'événements passe en SSE (Server-Sent Events, une connexion HTTP qui pousse les événements au fil de l'eau), qu'un proxy d'entreprise inspectant le TLS peut retenir [14]. Or c'est le seul moyen que la documentation indique pour détecter un tour en échec [5]. Elle propose des parades (laisser passer le SSE sans mise en tampon, appeler depuis AWS, par exemple un VPC, ou relire les items toutes les quelques secondes [14]), mais la dernière ne signale pas un échec. Votre propre équipement de sécurité peut rendre vos échecs invisibles.

Et CloudTrail, le journal d'audit d'AWS ? Par défaut, il enregistre les événements de gestion. L'envoi de messages et la lecture des items, des événements et des sous-agents relèvent des *data events* : à activer explicitement (`AWS::Bedrock::OpenAISession`), et facturés [3]. La documentation ne précise pas quels champs de requête ou de réponse y figurent.

La trace détaillée, elle, vit dans les items rattachés à la session : commande, code de sortie, sortie, appels MCP (Model Context Protocol, le standard de branchement d'outils) [5]. Supprimez la session, la trace part avec. Le billet AWS fait d'ailleurs exporter les items utiles avant suppression [1].

L'annonce d'avril indiquait que le service « logs each action » [18]. À lire en regard de la documentation actuelle : les data events ne sont pas activés par défaut, et un tour en échec n'est pas enregistré durablement.

Ma position : **le registre est à vous**. Captez le flux et les items dans un stockage qui vous appartient, horodaté, hors de portée de l'agent. Reconstituez la chaîne demande, autorisation, action, résultat qu'attend l'ANSSI dans son guide d'octobre sur les systèmes d'IA agentique [20]. CloudTrail dit qui a appelé l'API. Il ne dit pas ce que l'agent a fait dans le monde.

## Reprise : rien n'est idempotent, rien ne se défait

Une opération idempotente se rejoue sans effet de bord : appuyer deux fois sur le bouton de l'ascenseur ne fait pas venir deux cabines. Dans BMA, ni la création de session ni l'envoi d'événements ne le sont, et aucune clé d'idempotence n'est proposée [4][6]. Une erreur 500 sur ces appels peut masquer une requête acceptée : vérifiez avant de rejouer [12].

Le reste suit la même pente. La déconnexion du client n'annule pas le travail en cours, et l'annulation ne défait pas les actions déjà exécutées [5]. En mode micro-machine virtuelle, AgentCore Runtime arrête par défaut le conteneur après 900 secondes d'inactivité et le fait vivre 8 heures au plus ; remplacer la machine ne préserve pas les processus en cours [11][13]. J'avais décrit un piège voisin dans *A2A dans l'Agents SDK d'OpenAI : une tâche annulée peut quand même avoir agi*.

![INLINE 3](https://storage.googleapis.com/wifirst-tech-blog.firebasestorage.app/images/agents-openai-bedrock-aws-boucle-registre-inline-3.png)
*Annuler un tour arrête la boucle, pas les colis déjà partis : l'idempotence doit vivre dans l'outil qui agit.*

Ma règle d'architecte : **l'idempotence se place dans l'outil, pas dans l'agent**. On écrit l'intention avant l'appel. On relit le statut de la session et ses items avant de rejouer, en gardant en tête qu'une absence dans les items ne prouve pas un refus, puisqu'ils ne sont publiés qu'en fin de tour. Et c'est l'outil, jamais le modèle, qui dérive une clé métier : identifiant de facture plus action, par exemple. L'ANSSI demande justement de vérifier qu'après restauration, une action à effet externe n'est pas rejouée [20].

```mermaid
sequenceDiagram
  participant A as Application opérateur
  participant R as Registre
  participant B as BMA
  participant T as Outil métier
  A->>R: Écrit l'intention
  A->>B: Ouvre le flux d'événements
  A->>B: Envoie le message
  B--xA: Réponse perdue ou erreur 500
  A->>B: Relit statut de session et items
  alt Demande déjà acceptée
    A->>B: Reprend le suivi sans rejouer
  else Aucune trace
    A->>B: Renvoie une seule fois
  end
  B->>T: Appelle l'outil
  T->>T: Vérifie la clé métier
  T-->>B: Résultat unique
  B-->>A: Tour terminé ou en échec
  A->>R: Consigne le résultat
```
*Proposition d'auteur, non testée : relire avant de rejouer, et laisser l'outil métier refuser le doublon.*

Prévoyez enfin un arrêt d'urgence en quatre gestes : annuler le tour, retirer les droits du rôle de session, révoquer les identifiants du rôle Runtime, supprimer les sessions. Supprimer la session seule ne suffit pas, les identifiants déjà lus restant valides [3][5]. Corriger l'agent non plus : une session copie sa configuration à la création, et modifier ou supprimer l'agent ne touche pas les sessions existantes [8]. Changer d'outils, de rôle ou de modèle impose une nouvelle session [5].

## Mon verdict : six portes avant le premier client

### Ce que dit l'annonce, ce que dit la documentation

Un écart mérite d'être posé sans procès d'intention. L'annonce du 29 septembre indiquait que BMA « supports human approval before consequential actions » [17]. La documentation actuelle classe « Automatic review / tool approval » comme « Not available » [6] et renvoie l'approbation à votre application ou à l'outil [3]. Je n'en tire aucune conclusion sur l'origine de cet écart. Je constate simplement qu'à ce jour, la documentation ne fournit pas de mécanisme intégré.

La liste des absences est plus large : pas de contrôle de budget, pas d'appel de fonctions, pas de mémoire entre sessions, pas de webhooks, pas d'entrée PDF ou fichier texte [6]. Les quotas s'appliquent par compte, sans valeurs publiées ni visibilité dans la console Service Quotas [4].

À la décharge d'AWS, son propre billet dit l'essentiel. Sur un exemple de facture à 18 400 USD pour une commande de 16 000 USD, il écrit : « The skill guides the agent. It does not enforce the rule. » Puis : « The finance API, not the agent's instructions, decides which actions this caller can take. » [1] Tout est là. La règle vit dans l'API métier, jamais dans le prompt.

Même logique pour la facture d'AWS elle-même. Aucun supplément BMA pendant la préversion, mais l'inférence, le Runtime, le registre d'images, le stockage, la supervision et le réseau restent facturés, et le tarif peut changer à la disponibilité générale [2]. L'effort de raisonnement monte jusqu'à `max`, le niveau de service jusqu'à `priority` [5]. Or aucune des clés de condition IAM (les règles de droits d'AWS) propres à BMA ne les couvre, alors qu'il en existe pour le modèle, les instructions, les outils et le multi-agent [8]. Bedrock propose bien une clé `bedrock:ServiceTier` sur l'appel au modèle, mais son effet sur les appels que BMA passe au nom du rôle de session n'est pas documenté : à tester. Plafonnez donc dans la façade : tours par session, effort, niveau de service, sous-agents.

### Les six portes

Mon verdict est net. BMA convient à des agents internes, sur un périmètre unique, avec des données non sensibles. Ce n'est pas, en l'état de la préversion, un socle multi-clients sans couche opérateur au-dessus. Voici la grille que j'appliquerais. C'est une grille d'auteur, pas une checklist AWS.

1. **Données** : un transfert hors UE est-il acceptable et encadré pour ce client ? Sinon, stop.
2. **Cloisonnement** : un compte par client, ou une façade testée en intrusion croisée.
3. **Exécution** : mode VPC, sortie réseau filtrée, rôle Runtime minimal, secrets derrière AgentCore Gateway (la passerelle d'outils d'AWS).
4. **Actions** : chacune classée autonome, soumise à approbation humaine ou interdite, et ce classement appliqué hors du modèle [20].
5. **Registre** : flux et items exportés, data events activés, conservation et purge définies.
6. **Reprise** : coupure réseau testée pendant un envoi, puis pendant un tour. Aucun effet rejoué.

Le CERT-FR a déjà écarté de la production les agents autonomes installés sur poste de travail [21]. Le périmètre est différent, et je ne l'étends pas à un service serveur comme BMA. Mais le réflexe, bac à sable et validation humaine, vaut pour l'environnement d'exécution que vous hébergez vous-même. C'est la question que posait déjà *HPE CX7300 : qui a signé l'action que personne n'a validée ?*

### Qui tient l'état tient le client

Reste la réversibilité. L'API suit celle d'OpenAI, ce qui rassure pour le code. Mais l'état vit chez AWS, et la bascule de décembre a montré qu'il n'est pas repris d'un point d'accès à l'autre [10]. En février, commentant une annonce antérieure sur l'IA à état d'OpenAI sur AWS, et non sur BMA, l'analyste Sanchit Vir Gogia (Greyhound Research) résumait : « We are moving from a model race to a control plane race. » [23] La formule visait un autre produit. Elle décrit pourtant bien l'enjeu ici : gardez votre propre copie de ce qui compte.

AWS tient la boucle, et la tient bien. Le cloisonnement, le registre et la reprise restent chez vous. Construisez-les avant d'y mettre un seul client.

_Vues personnelles, pas position Wifirst._

## Sources

1. AWS Machine Learning Blog, Ahmed et Ipince, « Introducing Amazon Bedrock Managed Agents for OpenAI (preview) », 28/12/2026 — https://aws.amazon.com/blogs/machine-learning/introducing-amazon-bedrock-managed-agents-for-openai-preview/
2. Documentation AWS, Bedrock Managed Agents for OpenAI, vue d'ensemble (consultée le 30/12/2026) — https://docs.aws.amazon.com/bedrock/latest/userguide/bedrock-managed-agents-openai.md
3. Documentation AWS, Security and IAM — https://docs.aws.amazon.com/bedrock/latest/userguide/bedrock-managed-agents-openai-security.md
4. Documentation AWS, Quotas and limitations — https://docs.aws.amazon.com/bedrock/latest/userguide/bedrock-managed-agents-openai-quotas-limitations.html
5. Documentation AWS, Run and manage sessions — https://docs.aws.amazon.com/bedrock/latest/userguide/bedrock-managed-agents-openai-sessions.md
6. Documentation AWS, Differences with OpenAI Agents API — https://docs.aws.amazon.com/bedrock/latest/userguide/bedrock-managed-agents-openai-differences.md
7. Documentation AWS, Permissions and prerequisites — https://docs.aws.amazon.com/bedrock/latest/userguide/bedrock-managed-agents-openai-prerequisites.md
8. Documentation AWS, Saved agents — https://docs.aws.amazon.com/bedrock/latest/userguide/bedrock-managed-agents-openai-saved-agents.md
9. Documentation AWS, Customer managed key — https://docs.aws.amazon.com/bedrock/latest/userguide/bedrock-managed-agents-openai-encryption.md
10. Documentation AWS, Migration depuis bedrock-mantle (bascule du 01/12/2026) — https://docs.aws.amazon.com/bedrock/latest/userguide/bedrock-managed-agents-openai-migrate.md
11. Documentation AWS, Files, storage and Runtime lifecycle — https://docs.aws.amazon.com/bedrock/latest/userguide/bedrock-managed-agents-openai-files-storage.md
12. Documentation AWS, API reference — https://docs.aws.amazon.com/bedrock/latest/userguide/bedrock-managed-agents-openai-api-reference.md
13. Documentation AWS, AgentCore Runtime lifecycle settings — https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/runtime-lifecycle-settings.md
14. Documentation AWS, Troubleshooting — https://docs.aws.amazon.com/bedrock/latest/userguide/bedrock-managed-agents-openai-troubleshooting.md
15. Documentation AWS, tutoriel AgentCore Runtime pour BMA (encore sur l'ancien point d'accès) — https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/runtime-get-started-bma.md
16. Documentation AWS, Abuse detection et Data retention — https://docs.aws.amazon.com/bedrock/latest/userguide/abuse-detection.md ; https://docs.aws.amazon.com/bedrock/latest/userguide/data-retention.md
17. AWS What's New, préversion de Bedrock Managed Agents, 29/09/2026 — https://aws.amazon.com/about-aws/whats-new/2026/09/bedrock-managed-agents-preview/
18. AWS What's New, préversion limitée (modèles OpenAI, Codex et agents gérés), 28/04/2026 — https://aws.amazon.com/about-aws/whats-new/2026/04/bedrock-openai-models-codex-managed-agents/
19. AWS Weekly Roundup, 05/10/2026 — https://aws.amazon.com/blogs/aws/aws-weekly-roundup-amazon-bedrock-managed-agents-powered-by-openai-q3-service-availability-updates-kiro-workflows-and-more-october-5-2026/
20. ANSSI, « Sécuriser un système IA agentique », V1.0, octobre 2026 — https://messervices.cyber.gouv.fr/documents-guides/anssi_essentiels_ia-agentique_v1.0.pdf
21. CERT-FR, CERTFR-2026-ACT-016, 13/04/2026 — https://cert.cyber.gouv.fr/actualite/CERTFR-2026-ACT-016
22. OWASP, Top 10 for Agentic Applications, 09/12/2025 — https://genai.owasp.org/2025/12/09/owasp-top-10-for-agentic-applications-the-benchmark-for-agentic-security-in-the-age-of-autonomous-ai/
23. InfoWorld, Taryn Plumb, « OpenAI launches stateful AI on AWS, signaling a control plane power shift », 27/02/2026 — https://www.infoworld.com/article/4138825/openai-launches-stateful-ai-on-aws-signaling-a-control-plane-power-shift.html
24. FactualMinds, analyse de la préversion, 30/09/2026, mise à jour le 28/10/2026 — https://www.factualminds.com/blog/amazon-bedrock-managed-agents-openai-preview-2026/
