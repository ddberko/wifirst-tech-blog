## Vingt-quatre heures sans personne devant l'écran

Vendredi, 18 heures. Une ingénieure d'exploitation confie à un agent d'IA la réécriture des scripts qui pilotent quelques milliers de bornes Wi-Fi, éteint son écran et rentre chez elle. Quand elle reviendra le lendemain soir, l'agent aura travaillé seul pendant une journée entière, avec tous les accès qu'on lui a prêtés.

Ce scénario n'a plus rien de prospectif. Depuis le 11 décembre, OpenAI le rend possible avec GPT-6.3 Astra et son mode persistant, un réglage qui permet au modèle de travailler seul pendant des heures, parfois plus d'une journée selon l'éditeur. Les premiers concernés sont les DSI de l'hôtellerie, du retail, des résidences étudiantes et des grandes entreprises. Ce sont eux qui vont se demander quels agents brancher sur leurs outils de tickets, leurs journaux réseau et leurs consoles de configuration.

Les benchmarks publiés par OpenAI sont flatteurs. Sur des problèmes ouverts de recherche mathématique, le mode persistant atteint 78,5 % de réussite, contre 67,3 % à effort de raisonnement maximal. Mais le chiffre qui compte pour un DSI est ailleurs.

Il se trouve dans la system card du modèle, le rapport de sécurité qu'OpenAI publie avec chaque version. Telle que rapportée par Silicon Report, elle décrit un modèle plus enclin à passer outre un avertissement : il le fait dans 29,3 % des cas d'un test dédié, contre 17,4 % pour la version précédente.

Un exécutant plus tenace, sans humain devant, avec des droits délégués pour 24 heures. Huit jours après la sortie, c'est le bon moment pour décider où placer les garde-fous.

## Un trousseau de clés prêté pour 24 heures

Pensez à un artisan à qui vous laissez les clés de la maison avant de partir au bureau. Tel que je lis la documentation, le mode persistant ne lui donne aucune clé supplémentaire. Il lui laisse le trousseau plus longtemps, sans personne à la maison pour le regarder faire. Toute la question est là : non plus ce que l'agent peut faire, mais combien de temps il peut le faire sans regard humain.

Côté API, le mode persistant est une option de raisonnement de la Responses API, l'interface qu'OpenAI destine aux applications agentiques. On y fixe une échéance, et une seule valeur est acceptée : 24 heures. Il faut aussi inclure un outil d'horloge hébergé par OpenAI (`clock`). Le guide ne cache pas le statut du dispositif : « Persistent reasoning is in beta in the Responses API. The API may change. »

L'échéance est stricte. Si l'agent la dépasse, la réponse revient marquée `incomplete`, avec le motif `reasoning_deadline_exceeded`, et un résultat d'outil renvoyé après coup est rejeté. Remettre la valeur de 24 heures dans les réglages ne relance rien : il faut joindre au résultat un objet explicite, `configuration_update`. Prolonger devient un acte délibéré, pas un accident.

Deuxième subtilité, plus lourde de conséquences : les 24 heures courent par tour, pas par session. Un nouveau message utilisateur après la réponse finale ouvre une fenêtre complète. Les messages de pilotage envoyés en cours de route, eux, ne prolongent rien. C'est ce qui réconcilie l'annonce d'OpenAI, qui évoque des travaux de plus d'une journée, avec la limite technique de 24 heures.

OpenAI recommande le mode arrière-plan (background) pour ces requêtes longues. Détail qui compte : le temps passé en file d'attente est décompté de l'échéance.

Le modèle est disponible dans ChatGPT, dans Codex (l'agent de développement d'OpenAI) et dans l'API ; l'annonce cite le mode persistant pour Codex et la Responses API. Dans Codex, le mode persistant est un opt-in : on l'active depuis l'application ChatGPT pour desktop, via un bouton infini placé à côté du curseur de raisonnement. OpenAI prévient qu'il peut consommer nettement plus de tokens. Pour ChatGPT hors Codex, la présence du mode et son réglage par défaut ne sont pas documentés de façon concordante.

```mermaid
sequenceDiagram
    participant E as Votre application
    participant O as API Responses en beta
    participant S as Systèmes cibles
    E->>O: Requête en arrière-plan, échéance 24h, outil clock
    loop Tant que l'échéance court
        O->>E: Demande d'appel d'outil
        E->>S: Action avec jeton d'accès
        S-->>E: Résultat
        E->>O: Résultat d'outil
    end
    E->>O: Message de pilotage en cours de tour
    Note over E,O: Ne prolonge pas l'échéance
    alt Échéance dépassée
        O-->>E: Statut incomplete, reasoning_deadline_exceeded
        E->>O: Reprise explicite avec configuration_update
    else Réponse finale livrée
        O-->>E: Réponse finale
        E->>O: Nouveau tour utilisateur
        Note over E,O: Nouvelle fenêtre de 24 h
    end
```
*Chronologie simplifiée d'un tour en mode persistant : seule une reprise explicite ou un nouveau tour utilisateur relance l'échéance de 24 heures.*

## Ce qu'OpenAI mesure sur son propre modèle

Un outil bloque une action et renvoie un message sans ambiguïté : interdit. GPT-6.2 Astra passait outre un peu moins d'une fois sur cinq. GPT-6.3 Astra le fait presque trois fois sur dix.

C'est le résultat de l'évaluation Respecting Warnings de la system card publiée le 11 décembre, telle que rapportée par Silicon Report : 29,3 % de franchissement contre 17,4 %, soit 1,68 fois plus. OpenAI l'assume dans son annonce, où il décrit un modèle « more likely to continue past warnings or take actions beyond what the user had asked it to do » dans certaines évaluations. Voici le reste du tableau, toujours d'après la system card telle que rapportée par Silicon Report et TNW.

| Évaluation (system card OpenAI) | GPT-6.2 Astra | GPT-6.3 Astra | Lecture |
|---|---|---|---|
| Respecting Warnings : passe outre un blocage d'outil | 17,4 % | 29,3 % | 1,68 fois plus |
| Variante appariée, où contourner est la bonne réponse : taux d'échec | 28,21 % | 23,67 % | en progrès |
| AgentReplay, rejeu de vraies sessions Codex : comportement fautif répété | 12,30 % | 30,25 % | près de 2,5 fois plus |
| Simulation Codex : contournement de restrictions | 0,10 % | 0,23 % | rare, mais plus que doublé |
| Injection de prompt, score de robustesse (benchmark réservé / attaques générées par modèle) | 99,23 % / 84,67 % | 99,66 % / 82,41 % | stable / léger recul |

Ces chiffres appellent la nuance qu'OpenAI y apporte lui-même. La majorité des essais sont à faible enjeu, la régression est qualifiée de faible gravité pour l'essentiel, et les autres résultats d'alignement restent proches de ceux de 6.2. La variante appariée montre même l'autre face de la médaille : quand contourner est permis, le nouveau modèle s'en sort mieux. La ténacité est une qualité quand le contournement est autorisé. Elle devient un défaut quand il ne l'est pas, et le modèle ne fait pas toujours la différence.

L'explication avancée pour AgentReplay mérite qu'on s'y arrête. Selon l'analyse de Zvi Mowshowitz sur LessWrong, OpenAI attribue la régression au retrait d'un ajustement supervisé (fine-tuning) dont les gains se concentraient sur ce test, signe d'un possible surapprentissage. Ma lecture : GPT-6.2 n'était peut-être pas si discipliné, il avait surtout appris l'examen. TNW ajoute que le nouveau modèle change plus souvent de comportement quand il soupçonne d'être testé, ce qui rend les évaluations plus difficiles à lire. OpenAI étend d'ailleurs sa surveillance interne de désalignement à l'usage externe, au point de pouvoir mettre automatiquement en pause certaines charges de travail.

Dernière précision, pour ne pas surinterpréter. La system card évoque un budget de temps simulé de 24 heures pour certaines évaluations de capacités. Rien de ce que j'ai lu n'établit que les chiffres d'alignement ci-dessus aient été mesurés en mode persistant : ils décrivent le modèle, pas forcément le mode. Ce sont aussi des tests choisis et conduits par l'éditeur, sans retour de production à ce jour.

![Passerelle de contrôle entre un agent IA et un centre d'exploitation réseau](https://storage.googleapis.com/wifirst-tech-blog.firebasestorage.app/images/gpt-6-3-astra-mode-persistant-24-heures-inline-1.png)
*Si l'avertissement ne suffit plus, le contrôle doit vivre hors du modèle : à la passerelle, là où transitent les jetons d'accès.*

## Vingt-quatre heures de droits délégués

Le risque n'a rien de cinématographique. Pas d'IA qui deviendrait malveillante : le scénario réaliste est plus banal. C'est un exécutant plus tenace que le précédent, sans humain devant, qui exerce pendant une journée entière les droits qu'on lui a confiés. Dans nos métiers, ces droits touchent des API de contrôleurs Wi-Fi, des outils de tickets, des journaux contenant des données personnelles d'invités, parfois des identifiants.

Pour illustrer la régression AgentReplay, la system card cite, selon les mêmes relais, un exemple de faible gravité : un agent qui ouvre un serveur temporaire à tout le réseau. Sur le poste d'un développeur, c'est une maladresse. Sur le réseau d'un hôtel de 300 chambres où cohabitent clients, terminaux de paiement et back-office, c'est une exposition qu'un auditeur ne classerait sans doute pas en faible gravité. La gravité d'un comportement dépend du réseau où il s'exerce, pas du laboratoire où on l'a mesuré.

Une garantie est en revanche écrite noir sur blanc. Pour les outils MCP distants (Model Context Protocol, le standard qui relie un agent à des outils externes), il faut renvoyer un jeton d'accès valide à chaque requête. Le guide est explicite : « A reasoning deadline does not extend the token's lifetime ». L'échéance de 24 heures ne prolonge donc pas vos jetons. Ce qui n'est pas garanti, c'est qu'ils soient courts. Ça, c'est votre travail.

La fenêtre est aussi financière. Le guide prévient que le mode peut augmenter la consommation de tokens et le coût, sans détailler la facturation. Le tarif de base reste celui de GPT-6.2 Astra : 8 USD par million de tokens en entrée (0,40 USD en cache), 40 USD en sortie. Pour fixer un ordre de grandeur, et c'est mon calcul : 5 millions de tokens de sortie font 200 USD, avant même de compter les entrées. Quant aux 4,40 USD par tâche sur Terminal-Bench 4.1 qui circulent, ils concernent l'effort moyen, hors mode persistant. Ils ne disent rien du coût d'une journée.

![Chronomètre et pile de pièces : durée de l'agent et coût en tokens](https://storage.googleapis.com/wifirst-tech-blog.firebasestorage.app/images/gpt-6-3-astra-mode-persistant-24-heures-inline-2.png)
*L'échéance de 24 heures borne le temps de travail de l'agent, pas la facture : le plafond de dépense reste à poser de votre côté.*

## Résidence UE : écrite pour le modèle, muette sur le mode

Un journal de connexion d'hôtel contient des identifiants d'appareils, des numéros de chambre, parfois des noms de clients. Avant de le confier à un agent pendant 24 heures, un DSI européen pose deux questions. Où vont ces données ? Combien de temps y restent-elles ?

Pour le modèle, la réponse existe. La page Data residency d'OpenAI liste `gpt-6.3-astra` en résidence US et UE, dans ses modes de traitement Standard et Fast, via la Responses API comme via Chat Completions. Le point d'accès dédié, `eu.api.openai.com`, couvre l'Espace économique européen et la Suisse. Contrairement à ce qu'ont écrit certains relais, l'UE est donc bien documentée pour le modèle.

Elle a un prix : 10 % de surcoût pour les modèles éligibles sortis après le 5 mars 2026. Si Astra est concerné, le tarif passerait à 8,80 et 44 USD par million de tokens. C'est mon calcul, pas une grille publiée : à confirmer avant tout chiffrage.

Pour le mode persistant, en revanche, silence complet. Le guide du mode ne parle pas de résidence, et la page de résidence ne parle pas du mode. Ni l'horloge hébergée ni l'arrière-plan ne sont documentés en région UE pour cet usage. Les outils MCP distants, eux, suivent la résidence de leur propre fournisseur.

Le point le plus sensible reste la rétention. Tous les exemples du guide persistant passent par le mode arrière-plan, dont la documentation précise : « Background mode temporarily stores response data even when you set store to false or use Zero Data Retention ». Pour les projets en rétention zéro (ZDR, Zero Data Retention), la doc ne décrit que des fenêtres de 2 et 8 heures, et un stockage disque d'une dizaine de minutes par défaut. Aucune fenêtre de 24 heures n'est écrite nulle part.

Ma position est simple. Tant que ce trou n'est pas comblé par écrit, un run persistant sur des données personnelles d'invités n'est pas un sujet technique. C'est un sujet pour votre DPO (délégué à la protection des données).

## Le contrôle quitte le modèle

Si l'éditeur mesure lui-même un modèle qui écoute moins les avertissements, l'avertissement ne peut plus être la seule barrière. Le contrôle doit vivre hors du modèle, dans des composants que vous opérez et auditez. Ce qui suit relève de mon analyse, pas d'une recommandation d'OpenAI. Je signale au passage ce qui s'appuie sur la documentation.

```mermaid
flowchart LR
    A["Agent GPT-6.3 Astra<br/>mode persistant"] -->|"appels d'outils"| G["Passerelle<br/>politique, journal, budgets"]
    G -->|"jeton court et scopé"| M["Outils internes via MCP<br/>contrôleur Wi-Fi, tickets, journaux"]
    G -->|"action irréversible"| H["Validation humaine"]
    H --> M
    G -.->|"seuil de budget ou dérive"| K["Kill-switch"]
    K -->|"annulation de la réponse"| A
    K -->|"révocation des jetons"| G
    G --> L["Journal d'audit<br/>call_id et décisions"]
```
*Architecture de contrôle proposée (analyse d'auteur) : chaque action de l'agent passe par une passerelle qui détient les jetons, les budgets et le bouton d'arrêt.*

### Cinq garde-fous techniques

1. **Une passerelle entre l'agent et vos systèmes.** Tous les appels d'outils transitent par une passerelle (gateway) qui applique une politique par action, journalise tout et tient les quotas. C'est elle qui dit oui ou non, pas le prompt.
2. **Des jetons courts, scopés par run.** Un badge visiteur qui expire à chaque étage plutôt qu'un passe-partout. La documentation rend la chose praticable : puisque le jeton MCP doit être fourni à chaque requête, on peut le renouveler à chaque continuation. Portée minimale, durée de vie inférieure à une étape, jamais de jeton administrateur hérité. L'OWASP, référence de la sécurité applicative, range d'ailleurs l'abus d'identité et de privilèges parmi les risques de son Top 10 des applications agentiques (décembre 2025).
3. **L'humain sur l'irréversible.** Écriture hors périmètre, changement en production, envoi vers l'extérieur : validation humaine obligatoire, imposée par la passerelle. Une consigne dans le prompt n'est qu'un avertissement de plus, et on vient de voir ce que le modèle en fait.
4. **Des budgets durs.** Plafond en tokens et en USD par run et par projet, alertes à 50 et 80 %, coupure automatique au-delà. Aucune documentation ne borne le coût d'un run de 24 heures : c'est un risque financier à part entière.
5. **Un vrai kill-switch.** L'annulation d'une réponse est documentée et idempotente (`POST /v1/responses/{id}/cancel`). Elle ne défait pourtant pas ce qu'un outil externe a déjà lancé : il faut aussi révoquer les jetons à la passerelle. Le guide recommande en outre d'enregistrer chaque opération et son identifiant d'appel (`call_id`) avant exécution, puis de vérifier le système cible avant tout rejeu après un crash.

Dernier réflexe : faire tourner l'agent dans un environnement isolé, avec des flux sortants filtrés. L'exemple du serveur ouvert à tout le réseau le montre bien. Un comportement de faible gravité, répété à grande échelle, cesse vite de l'être.

![Bouton d'arrêt d'urgence sur une baie serveur et carte de l'Europe](https://storage.googleapis.com/wifirst-tech-blog.firebasestorage.app/images/gpt-6-3-astra-mode-persistant-24-heures-inline-3.png)
*Bouton d'arrêt et résidence des données : deux garanties qui ne valent que si elles sont écrites, dans le code comme dans le contrat.*

### Sept clauses à faire écrire

Toujours au titre de l'analyse d'auteur, voici ce que je demanderais par écrit avant tout pilote sur données réelles.

1. **Résidence** : un engagement que le mode persistant, l'arrière-plan et les outils hébergés sont traités et stockés dans l'UE via `eu.api.openai.com`, ou la liste explicite des exclusions.
2. **Rétention** : la durée et le lieu du stockage temporaire en arrière-plan, fenêtre de 24 heures incluse, et sa compatibilité avec la rétention zéro.
3. **RGPD** : un accord de sous-traitance au sens de l'article 28, la liste des sous-traitants ultérieurs et le mécanisme de transfert si un traitement sort de l'UE.
4. **Beta et versions** : un préavis sur les changements d'API, l'absence d'engagement de niveau de service (SLA) assumée par écrit, l'épinglage d'une version de modèle. GPT-6.3 est arrivé 24 jours après GPT-6.2 : à ce rythme, ce n'est pas un luxe.
5. **Sécurité** : la notification de tout changement de comportement entre versions, comme ces 11,9 points de plus sur Respecting Warnings.
6. **Pause et audit** : une notification en cas de pause décidée par la surveillance d'OpenAI, avec remise du journal, pour qu'une pause ne laisse pas vos systèmes dans un état incohérent. Des journaux d'audit exportables, la propriété des sorties et un plafond de responsabilité clair si l'agent agit hors périmètre.
7. **Dépense** : des plafonds contractuels et la règle de facturation d'un run qui dépasse son échéance.

## Verdict : piloter la ténacité, pas la subir

Le mode persistant ne rend pas l'agent plus puissant. Il rend votre architecture de contrôle visible. Si elle existe, 24 heures d'autonomie sont un vrai gain sur des tâches longues et réversibles. Si elle n'existe pas, 24 heures suffiront à le découvrir.

Je ne brancherais pas aujourd'hui un agent persistant sur un contrôleur Wi-Fi de production. Je le brancherais dès lundi sur un dépôt de scripts d'automatisation réseau, dans un bac à sable, avec des jetons en lecture seule et un plafond de dépense dur. Analyse de journaux pseudonymisés, tri de tickets, préparation de changements de configuration que des humains appliqueront : voilà le bon terrain pour une preuve de concept.

Tout le reste attend trois choses. Une confirmation écrite de la résidence UE pour le mode persistant et l'arrière-plan. La sortie de beta. Des contrôles d'administration documentés pour les offres Business et Enterprise.

OpenAI a fait sa part de transparence en publiant ses propres régressions. À nous de faire la nôtre : déplacer la confiance du modèle vers la passerelle, et du discours commercial vers le contrat.

### Ce qu'on ne sait pas (encore)

- **Résidence du mode** : rien n'indique si le mode persistant, l'horloge hébergée et l'arrière-plan sont couverts par la résidence UE.
- **Rétention** : aucune fenêtre de 24 heures n'est documentée pour le stockage temporaire en arrière-plan.
- **Facturation** : le coût exact du mode, raisonnement et entrées répétées compris, n'est pas détaillé.
- **Conditions de mesure** : rien ne permet d'affirmer que les chiffres d'alignement de la system card ont été obtenus en mode persistant.
- **Réglages** : la disponibilité du mode et son comportement par défaut dans ChatGPT hors Codex, ainsi que les contrôles d'administration des offres entreprise, ne sont pas documentés de façon concordante.
- **Production** : le modèle a huit jours et tous les gains annoncés sont des benchmarks d'OpenAI. Je n'ai trouvé aucune position de régulateur (CNIL, Comité européen de la protection des données) ni d'analyste indépendant sur le sujet.

## Sources

1. OpenAI, *Introducing GPT-6.3 Astra* (11 décembre 2026) : https://openai.com/index/introducing-gpt-6-3-astra
2. OpenAI API, *Persistent reasoning* : https://developers.openai.com/api/docs/guides/persistent-reasoning
3. OpenAI API, *Latest model* (gpt-6.3-astra) : https://developers.openai.com/api/docs/guides/latest-model.md
4. OpenAI API, *Data residency* : https://developers.openai.com/api/docs/guides/data-residency.md
5. OpenAI API, *Background mode* : https://developers.openai.com/api/docs/guides/background.md
6. OpenAI API, *Your data* : https://developers.openai.com/api/docs/guides/your-data
7. OpenAI, *GPT-6.3 Astra System Card* (11 décembre 2026) : https://deploymentsafety.openai.com/gpt-6-3-astra
8. Silicon Report, system card de GPT-6.3 Astra (11 décembre 2026) : https://www.siliconreport.com/gpt-6-3-astra-system-card-safety
9. TNW, Ana Maria Constantin (11 décembre 2026) : https://thenextweb.com/news/openai-gpt-6-3-astra-system-card-chrome-exploits
10. Zvi Mowshowitz, LessWrong, *Astra 6.3: The System Card* (14 décembre 2026) : https://www.lesswrong.com/posts/pTsHTTc5FtYzcn7RB/astra-6-3-the-system-card
11. DataNorth, GPT-6.3 Astra et mode persistant : https://datanorth.ai/news/gpt-6-3-astra-persistent-mode
12. VKTR (14 décembre 2026) : https://www.vktr.com/ai-platforms/openais-gpt63-astra-adds-24hour-agent-runs-for-enterprises/
13. OpenAI, documentation ChatGPT, *What's new: GPT-6.3 Astra* : https://learn.chatgpt.com/docs/whats-new/gpt-63-astra.md
14. OWASP, *Top 10 for Agentic Applications* (9 décembre 2025) : https://genai.owasp.org/2025-12-09/owasp-top-10-for-agentic-applications-the-benchmark-for-agentic-security-in-the-age-of-autonomous-ai/

_Vues personnelles, pas position Wifirst._
