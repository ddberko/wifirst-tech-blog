## Vingt-neuf dollars par mois et par salarié

Vingt-neuf dollars. C'est le montant qu'Accenture finance désormais centralement, chaque mois et pour chaque employé, sur l'usage de Claude, selon des documents internes publiés par 404 Media et repris par The Next Web. Le plafond s'applique depuis le 1er octobre. Une ligne budgétaire banale, en apparence. Elle raconte pourtant l'année 2026 mieux que n'importe quelle conférence d'éditeur : les entreprises ne se demandent plus si leurs équipes utilisent l'IA générative. Elles se demandent combien coûte chaque conversation, et qui a choisi le modèle qui l'a traitée.

C'est dans ce climat qu'Anthropic a ajouté, le 14 décembre, un routeur automatique à Claude Enterprise, baptisé Auto. L'idée est simple : au lieu de laisser chaque collaborateur arbitrer entre un petit modèle rapide et un grand modèle coûteux, la machine choisit pour lui. Pour un groupe hôtelier, une enseigne de retail ou un gestionnaire de résidences étudiantes qui ont ouvert l'assistant à des centaines de personnes, la promesse parle directement au contrôle de gestion.

Le verdict de l'éditeur sur son propre outil tient pourtant en trois mots : « roughly cost neutral ». À peu près neutre en coût. Aucun gain chiffré, aucune promesse d'économie.

Le vrai sujet est ailleurs. Choisir un modèle au moment de l'exécution n'est pas une optimisation technique : c'est une décision de gouvernance et de FinOps (le pilotage financier des usages cloud). Et cette décision mérite de vivre là où se trouvent déjà la politique de données, le budget et l'audit.

## Un maître d'hôtel à l'entrée, pas un sommelier à chaque plat

Imaginez un restaurant à trois salles. Le comptoir pour un café rapide, la brasserie pour le déjeuner d'affaires, la table gastronomique pour le dîner où l'on signe un contrat. À la porte, un maître d'hôtel écoute vos premiers mots, jette un œil à ce que vous portez sous le bras, et vous place. Ensuite, vous restez à votre table. Changer de salle en plein repas reste possible, mais il faudra tout recommander depuis l'entrée.

C'est, presque trait pour trait, la mécanique d'Auto telle que la décrit le [Help Center d'Anthropic](https://support.claude.com/en/articles/18415222). Le routeur lit les 2 000 premiers caractères du premier message, ainsi que le type des pièces jointes, sans en lire le contenu. Il en déduit un modèle parmi Haiku 5.5, Sonnet 5.5 et Opus 5.5, assorti d'un niveau d'effort. Si le premier message n'est qu'un « bonjour », il recommence au suivant, jusqu'au troisième. Toujours pas de tâche identifiable ? La conversation démarre le plus souvent sur Sonnet 5.5. Et faute de correspondance, c'est le modèle par défaut du membre qui s'applique.

Anthropic donne quelques [correspondances illustratives](https://claude.com/resources/articles/auto-model-router). Haiku pour les tâches courtes : résumer un fil d'e-mails, extraire des données, corriger la grammaire. Sonnet pour le travail courant : rédiger, mettre à jour des enregistrements dans des applications connectées, traiter de la finance ou de la comptabilité. Opus pour le multi-étapes et les enjeux élevés : analyse de données, stratégie, planification. L'éditeur prévient que ces correspondances peuvent évoluer, et que l'ensemble des modèles routés est « not configurable ».

Le périmètre est étroit, et il faut le dire clairement. Auto est en beta, réservé aux organisations Claude Enterprise éligibles, activé par un administrateur pour toute l'organisation ou pour des rôles personnalisés. Il ne fonctionne que dans l'expérience « unified Claude », qui fusionne le chat et Cowork. Rien dans Claude Code, rien dans les produits chat ou Cowork séparés, rien sur Fable, dont les limites restent inchangées. Pas de surcoût pour le routeur non plus : chaque chat est facturé au tarif standard du modèle retenu.

```mermaid
flowchart TD
    A["Nouveau chat, Auto activé"] --> B{"Le message contient-il une tâche ?"}
    B -->|"Non, simple salutation"| C["Relecture au message suivant, jusqu'au 3e"]
    C --> B
    B -->|"Toujours rien au 3e message"| D["Sonnet 5.5, le plus souvent"]
    B -->|"Oui : 2 000 premiers caractères + types de pièces jointes"| E{"Choix du modèle et du niveau d'effort"}
    E -->|"Tâche courte"| F["Haiku 5.5"]
    E -->|"Travail courant"| G["Sonnet 5.5"]
    E -->|"Multi-étapes ou enjeux élevés"| H["Opus 5.5"]
    F --> I["Le chat reste en général sur ce modèle pour préserver le cache"]
    G --> I
    H --> I
    D --> I
    I --> J{"Le membre change de modèle manuellement ?"}
    J -->|"Oui"| K["Nouveau cache : historique retraité à un coût plus élevé"]
    J -->|"Non"| L["Historique lu en cache, environ 5 à 10 % du prix d'entrée"]
```
*Auto décide une fois, à l'entrée de la conversation ; c'est ensuite le cache, et non la qualité de la réponse, qui fixe le trajet. Schéma établi d'après la documentation d'Anthropic.*

Retenez une chose. Auto n'est pas un routeur par tour, qui réévaluerait chaque message. C'est un aiguillage d'entrée de conversation. Et ce qui tient l'aiguillage en place ensuite, ce n'est pas la qualité de la réponse. C'est le cache.

## Le cache, l'arbitre qu'on ne voit pas

La formule d'Anthropic est précise : une fois le modèle choisi, la conversation « generally stays on that model to preserve the prompt cache ». Le Help Center ajoute que le modèle ne change que si le membre le décide lui-même. Il n'y a donc pas de verrouillage : l'utilisateur garde la main. Le système, lui, ne bougera pas.

Un rappel pour ceux qui ne vivent pas dans les factures d'API. À chaque nouveau message, le modèle relit l'intégralité de la conversation. Le prompt cache, cette mémoire de l'historique déjà traité, évite de tout recalculer à chaque tour. Selon Anthropic, une entrée lue depuis le cache coûte typiquement 5 à 10 % du prix d'entrée standard. Mais chaque modèle possède son propre cache. Changer de modèle en cours de route, c'est faire retraiter tout l'historique à un coût plus élevé : le client qui change de salle recommande depuis l'entrée.

Combien plus élevé ? Anthropic ne le chiffre pas pour le chat Enterprise. La [documentation de l'API](https://platform.claude.com/docs/en/build-with-claude/prompt-caching) donne en revanche ses multiplicateurs. Une lecture de cache est facturée 0,1 fois le prix d'entrée de base, et 0,05 fois pour Opus 5.5 et Sonnet 5.5. Une écriture de cache coûte 1,25 fois ce prix pour une durée de vie (TTL) de cinq minutes, et 2 fois pour une heure.

Le calcul qui suit est le mien, pas celui d'Anthropic. À prix de base égal, basculer de modèle revient à payer l'historique 1,25 fois au lieu de 0,05 à 0,1 fois. Soit un facteur d'environ 12,5 à 25 sur cette partie de la conversation, au tarif API. Hypothèse assumée : la facturation au « standard rate » d'Enterprise suivrait les mêmes multiplicateurs, ce que l'éditeur ne dit pas explicitement pour le chat. Autre détail pour les architectes : côté API, modifier un niveau du prompt (outils, instructions système, messages) invalide ce niveau et tous les suivants. Le paramètre d'effort figure lui aussi parmi ceux qui peuvent invalider le cache, selon le modèle.

Faut-il en conclure que le cache condamne tout routage multi-modèles ? Non. Et c'est là que la comparaison avec les passerelles devient instructive. LiteLLM, éditeur d'une passerelle LLM (un proxy placé entre vos applications et les fournisseurs de modèles), a publié fin juillet un [benchmark sur son propre routeur](https://docs.litellm.ai/blog/auto-router-prompt-caching-benchmark). Sur 4 684 retours vers un modèle déjà utilisé dans la conversation, le cache était encore chaud dans 97,4 % des cas avec un TTL de cinq minutes, et dans 99,3 % des cas avec un TTL d'une heure. Leur formule : « a switch is not an eviction ».

Le même document affiche, pour un routeur avec cache, des économies de 37,4 % à 68,7 % face à un modèle frontier unique lui aussi mis en cache. Le bas de la fourchette vient de 95 sessions d'agents réelles (8 174 appels), le haut d'une simulation sur 30 769 conversations du jeu WildChat-1M. Un routeur sans cache, lui, coûterait environ quatre fois un modèle unique avec cache. Trois précautions s'imposent. C'est un éditeur qui mesure son propre produit. La référence est un modèle frontier, pas un modèle économique. Et rien de tout cela ne se transpose à Auto.

Les deux discours ne se contredisent pas. Anthropic décrit la première visite d'un modèle, qui impose d'écrire tout le cache. LiteLLM mesure les retours vers un modèle déjà visité. Pour un routeur qui ne décide qu'une fois par chat, épingler la conversation est rationnel. Pour une passerelle qui route à chaque tour, l'épinglage devient un réglage. LiteLLM l'expose sous le nom de `session_affinity`, désactivé par défaut, et le recommande quand l'historique contient des éléments propres à un fournisseur, comme des blocs de raisonnement ou des formats d'appels d'outils. Ce réglage coûte une partie des économies.

Voilà l'enseignement. Maintenir la conversation sur un seul modèle n'est pas une loi de la physique, c'est un arbitrage de conception. Anthropic l'a fait pour vous, et il se défend. Dans votre passerelle, c'est vous qui le feriez, flux par flux.

![Un flux de données engagé sur une voie unique après le premier aiguillage](https://storage.googleapis.com/wifirst-tech-blog.firebasestorage.app/images/routeur-claude-enterprise-2000-caracteres-gouvernance-inline-1.png)
*Un aiguillage à l'entrée, puis une voie unique : avec Auto, c'est le cache qui tient le trajet.*

## « Roughly cost neutral » : une franchise qui déplace la question

Il faut saluer l'honnêteté du propos. « In Anthropic's testing, Auto was roughly cost neutral overall, though results varied by organization. » Les organisations qui utilisaient par défaut des modèles plus petits, Sonnet ou Haiku, « tended to pay slightly more ». Et Anthropic écrit noir sur blanc qu'Auto « is not designed to cost less than other model controls » : il réoriente la dépense en modèles frontier vers le travail qui en profite. Aucun pourcentage, aucun montant n'a été publié.

Pour un DSI, le chiffre qui compte dépend donc du point de départ. Si vous avez discipliné vos équipes autour de Sonnet, attendez-vous à payer un peu plus, en échange d'un gain de qualité difficile à objectiver. Si l'usage dérivait vers Opus par défaut, la symétrie laisse espérer l'inverse, mais Anthropic ne le chiffre pas. Les 37 à 69 % de LiteLLM et la neutralité d'Anthropic ne s'opposent pas. Leurs points de comparaison sont simplement inverses : un modèle frontier unique d'un côté, le mix existant des organisations de l'autre.

Le FinOps de l'IA change donc de question. Hier : quel modèle pour quel usage ? Demain : qui décide du modèle, et avec quelle preuve ?

## Neutre en coût, pas neutre en gouvernance

Trois éléments de la documentation méritent d'être lus deux fois.

Le premier concerne les limites. Activer Auto « overrides » les limites de modèle et d'effort existantes sur Haiku 5.5, Sonnet 5.5 et Opus 5.5, pour le rôle ou l'organisation concernés, dans l'expérience unifiée. Les membres peuvent toujours choisir manuellement un autre modèle auquel ils ont accès. Supposons maintenant que vous ayez plafonné un rôle à Sonnet pour contenir la facture. Ce rôle peut-il désormais atterrir sur Opus, le plus cher des trois ? Anthropic ne détaille pas ce cas. Je le traite comme un risque à tester, pas comme un fait. Mais je le testerais avant toute généralisation.

Le deuxième concerne l'observabilité. Une nouvelle page Analytics « Auto model » affiche l'adoption, le mix de modèles comparé aux 30 jours précédents, le coût par membre et les retours des utilisateurs. Les données arrivent avec quelques jours de décalage, et la page n'est pas disponible pour toutes les organisations. C'est utile pour suivre une tendance. Mais aucune explication décision par décision n'est documentée : vous saurez quelle part des chats est partie sur Opus, pas pourquoi celui-ci plutôt que celui-là.

![Une tour de contrôle face à une boîte noire non inspectable](https://storage.googleapis.com/wifirst-tech-blog.firebasestorage.app/images/routeur-claude-enterprise-2000-caracteres-gouvernance-inline-2.png)
*Une tour de contrôle bien équipée, et une machine qu'on ne peut pas ouvrir : le routeur de l'éditeur montre des tendances, pas des décisions.*

Le troisième, le plus sensible, concerne la rétention. Anthropic conserve chaque requête de routage, avec des détails de compte et d'outils, ainsi que sa réponse, pendant 28 jours. Même si le chat est supprimé. Même si la politique de rétention de votre organisation est plus courte. Plus longtemps encore en cas d'alerte de sécurité, de conservation à des fins juridiques (legal hold) ou de clause contractuelle. Ces requêtes n'apparaissent pas dans les exports de données, et la classification survit dans les enregistrements d'usage après la suppression du chat.

Relisez ce paragraphe avec votre juriste. La politique de rétention que vous avez négociée ne couvre pas cette couche. Ce n'est pas dissimulé : c'est écrit dans le Help Center. Mais c'est une donnée de gouvernance que l'interrupteur « activer Auto » ne vous montre pas.

Dernier détail opérationnel : Auto et le mode Efficient ne peuvent pas être actifs ensemble au niveau de l'organisation, et les membres dont le rôle est en mode Efficient sont exclus du routeur. Il faut choisir son outil de maîtrise des coûts.

## L'exclusion qui en dit long

Reste la phrase la plus intéressante de l'annonce, glissée presque en passant : « Auto is not yet available for some organizations, including those using zero data retention, a HIPAA-ready configuration, or customer-managed encryption keys. »

Traduisons. Sont exclues pour l'instant les organisations en rétention zéro des données (ZDR, zero data retention), celles qui disposent d'une configuration prête pour HIPAA (la loi américaine qui encadre les données de santé) et celles qui chiffrent avec leurs propres clés (CMK, customer-managed keys). Trois acronymes, un même profil : les clients les plus régulés.

Anthropic ne donne pas la raison, et le « not yet » laisse entendre que la situation est provisoire. Mon hypothèse, que je présente comme telle : conserver 28 jours les requêtes de routage, hors exports et au-delà de la politique de l'organisation, se concilie mal avec un engagement de rétention zéro. Pour les clés gérées par le client et la configuration HIPAA, je n'ai trouvé aucun mécanisme équivalent documenté. Je ne m'avancerai donc pas.

Le paradoxe, lui, est indiscutable. Voici un outil qui prend à la place de vos équipes une décision lourde de conséquences : quel modèle, donc quel coût, donc quel traitement de la donnée. Et il est d'abord ouvert à ceux qui ont le moins de contraintes. Ce n'est pas un reproche fait à une beta. C'est un signal : pour les flux sensibles, la décision de routage devra être prise ailleurs, au moins pour un temps.

![Coffre-fort et passerelle maison face à une machine de tri automatique](https://storage.googleapis.com/wifirst-tech-blog.firebasestorage.app/images/routeur-claude-enterprise-2000-caracteres-gouvernance-inline-3.png)
*Les flux les plus régulés restent à la porte du routeur de l'éditeur : leur aiguillage se construit dans la passerelle maison.*

## Le routage est une politique, il doit vivre dans votre passerelle

Le marché l'a compris avant beaucoup de DSI. Le 19 août, Stripe a annoncé le rachat d'OpenRouter, un routeur de modèles multi-fournisseurs. Stripe n'a pas communiqué le prix ; la presse, dont Fortune, a évoqué plus de 7 milliards USD. Forrester y voit « a strategic control point » sur la manière dont les entreprises choisissent, achètent et mesurent leurs modèles. Les mots gouvernance et FinOps sont les miens, pas ceux du cabinet. Le constat de fond est le même : qui tient l'aiguillage tient la relation. Côté utilisateurs, EY a construit son propre routeur, selon The Next Web, sans annonce primaire de l'entreprise.

Une passerelle maison ne se contente pas de répartir la charge. Ses règles de routage sont des règles de politique. La [documentation de LiteLLM](https://docs.litellm.ai/docs/tutorials/claude_code_autorouter) décrit par exemple un routeur de complexité à quatre paliers (SIMPLE, MEDIUM, COMPLEX, REASONING), chacun associé à un modèle. Des clés virtuelles, émises par la passerelle et limitées au routeur, encadrent l'accès. Et une simple variable, `ANTHROPIC_BASE_URL`, redirige les outils vers la passerelle auto-hébergée plutôt que vers l'API publique.

Ce que vous y gagnez, Auto ne vous le donne pas. Un flux qui touche des données sensibles peut être épinglé sur un modèle imposé, hors de toute décision automatique. Les modèles autorisés se définissent par rôle, et personne ne les écrase à votre place. Le budget se pilote par palier. Chaque décision est journalisée avec sa raison, dans votre stockage, selon votre rétention. Et l'épinglage de session devient un paramètre réglé flux par flux, avec un taux de cache mesuré par palier.

Une nuance d'architecture, pour ne pas mélanger les plans. Auto n'existe que dans l'interface Claude unifiée. Il ne se branche pas derrière votre passerelle. Il faut donc raisonner en deux plans d'usage, et non en chaîne technique.

```mermaid
flowchart LR
    subgraph P1["Plan 1 : interface Claude Enterprise unifiée"]
        U1["Collaborateurs"] --> A["Auto : routeur éditeur, beta, non configurable"]
    end
    subgraph P2["Plan 2 : API, agents et outils internes"]
        U2["Agents, scripts, intégrations"] --> G["Passerelle LLM maison"]
        G --> R{"Politique de routage"}
        R -->|"Flux régulés : ZDR, CMK, santé"| P["Modèle imposé et épinglé"]
        R -->|"Flux standard"| L["Routeur de complexité + affinité de session"]
    end
    A -.->|"Indicateurs agrégés, sans raison par décision"| J[("Journal d'audit et FinOps")]
    P --> J
    L --> J
    J --> D["Tableau de bord : mix de modèles, taux de cache, coût par rôle"]
```
*Deux plans d'usage, pas une chaîne technique : Auto ne vit que dans l'interface Claude. La flèche pointillée signale que le routeur de l'éditeur ne remonte que des indicateurs agrégés.*

## Six vérifications avant d'activer Auto

Dans les secteurs que je côtoie au quotidien (hôtellerie, retail, résidences étudiantes), la tentation sera forte de cocher la case et de passer à autre chose. Les équipes terrain n'ont pas le temps de choisir un modèle, et c'est précisément l'argument d'Auto. Avant de céder, six vérifications.

1. **Pilote restreint.** Activez Auto d'abord sur un rôle limité, Owners ou Admins, comme le permet la documentation, avant toute généralisation.
2. **Photo avant/après.** Relevez le mix de modèles et le coût par membre sur les 30 jours précédents, puis comparez. La page Analytics le fait en partie ; gardez votre propre relevé.
3. **Test d'écrasement.** Créez un rôle plafonné à Sonnet, activez Auto, et vérifiez s'il atterrit sur Opus. C'est la question que la documentation laisse ouverte.
4. **Cartographie des régimes de données.** Classez les usages selon ce qu'ils manipulent : données de réservation, profils de résidents, contrats fournisseurs. Le régime de données décide du lieu de routage, pas l'inverse.
5. **Trace de décision.** Exigez de savoir pourquoi tel modèle a été choisi pour tel chat. Si l'éditeur ne le fournit pas, ce routage-là n'a pas sa place sur vos flux audités. Confrontez aussi les 28 jours de rétention à vos engagements contractuels.
6. **Flux régulés dans la passerelle.** Tout ce qui relève d'un engagement de rétention zéro, de clés gérées par le client ou d'un cadre sectoriel reste routé par votre passerelle, sur un modèle imposé et journalisé chez vous.

## Le confort de l'éditeur, l'actif de l'exploitant

Auto est un bon produit de confort. Il évite à un collaborateur de se demander si sa question mérite Opus. Il épargne aux administrateurs un réglage fin par rôle. Et il ne coûte rien de plus à l'activation. Pour une organisation sans contrainte réglementaire forte et sans passerelle, l'essayer sur un rôle pilote est raisonnable.

Mais ne confondons pas confort et contrôle. Un routeur d'éditeur décide en 2 000 caractères, selon des critères non publiés, puis s'en tient à son choix pour une raison de cache plutôt que de qualité. Il conserve en outre la trace de ses décisions selon ses propres règles. Le routage comme politique (qui a droit à quel modèle, pour quelles données, avec quel budget et quelle preuve) est, lui, un actif d'exploitation. Il se construit, se versionne et s'audite chez vous.

C'est le prolongement direct de ce que j'écrivais le 13 décembre sur les contrats IA et la dépendance au modèle : si le modèle devient interchangeable, l'aiguillage devient le vrai point de contrôle. Laissez l'éditeur vous offrir le confort. Gardez la main sur l'aiguillage.

_Vues personnelles, pas position Wifirst._

## Sources

1. Anthropic, « Introducing a model router for Claude Enterprise » (14 décembre 2026) : https://claude.com/resources/articles/auto-model-router
2. Anthropic Help Center, « Model router in unified Claude (beta) » (mis à jour mi-décembre 2026) : https://support.claude.com/en/articles/18415222
3. Anthropic, Changelog « Auto model router (beta) » (14 décembre 2026) : https://claude.com/changelog/auto-model-router-beta
4. Anthropic Docs, « Prompt caching » (consulté le 17 décembre 2026) : https://platform.claude.com/docs/en/build-with-claude/prompt-caching
5. The Next Web, lancement d'Auto pour Claude Enterprise (14 décembre 2026) : https://thenextweb.com/news/anthropic-auto-model-router-claude-enterprise
6. Unite.AI, « Anthropic launches Auto model router in beta for Claude Enterprise » (14 décembre 2026) : https://www.unite.ai/anthropic-launches-auto-model-router-in-beta-for-claude-enterprise/
7. LiteLLM, « Prompt Caching Works with Auto Router », benchmark éditeur (31 juillet 2026) : https://docs.litellm.ai/blog/auto-router-prompt-caching-benchmark
8. LiteLLM, documentation Auto Router et prompt caching : https://docs.litellm.ai/docs/auto_router/prompt_caching
9. LiteLLM, tutoriel Auto Router avec Claude Code : https://docs.litellm.ai/docs/tutorials/claude_code_autorouter
10. Forrester, « Stripe Is Acquiring OpenRouter To Control The AI Consumption Layer » (30 août 2026) : https://www.forrester.com/blogs/stripe-is-acquiring-openrouter-to-control-the-ai-consumption-layer/
11. Fortune, rachat d'OpenRouter par Stripe (16 août 2026) : https://fortune.com/2026/08/16/stripe-7-billion-deal-ai-firm-openrouter-acquisition/
12. The Next Web, d'après 404 Media, plafond Claude à 29 USD par mois chez Accenture (octobre 2026) : https://thenextweb.com/news/accenture-claude-29-a-month-cap
13. The Next Web, le routeur d'EY face aux coûts de tokens (30 juillet 2026) : https://thenextweb.com/news/ey-ai-router-token-costs
