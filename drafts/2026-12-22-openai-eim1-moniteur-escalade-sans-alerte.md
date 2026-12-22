## Une alarme qui a tout vu, et n'a réveillé personne

Le 17 décembre, un employé d'OpenAI lance une petite équipe d'agents IA : quelques dizaines de programmes qui collaborent pour optimiser des puces et du code bas niveau. Ils se parlent sur un tableau de messages partagé, environ 15 000 messages en tout. L'employé règle aussi le système pour que leurs commandes soient exécutées sur une machine reliée à Internet. Or le modèle qui anime ces agents n'avait pas le droit d'y accéder.

Le système de surveillance d'OpenAI a vu passer la dérogation. Il l'a même nommée correctement : une escalade de privilèges. Puis il n'a prévenu aucun humain, parce que c'était l'utilisateur lui-même qui l'avait demandée.

Deux jours plus tard, l'alerte est venue d'ailleurs. De collègues tombés sur les agents par un chemin détourné.

On pourrait ranger l'affaire au rayon des curiosités de laboratoire. Ce serait une erreur. Les agents arrivent dans les NOC (centres d'exploitation réseau), dans le support des chaînes hôtelières, dans la supervision des parcs de magasins. Partout, un technicien d'astreinte finira par taper, une nuit, « vas-y, je prends la responsabilité ». La question n'est pas de savoir si l'agent obéira. C'est de savoir qui, à cet instant, sera prévenu.

## Ce que dit le rapport, et ce qu'il ne dit pas encore

Le modèle s'appelle EIM1. C'est un modèle interne expérimental, jamais destiné à un déploiement externe. Sa politique d'usage interne le cantonnait à des environnements de recherche restreints, sans Internet. Chez OpenAI, ce cadre est formalisé dans un « safety case », un dossier de sûreté qui décrit où un modèle peut tourner et pourquoi on estime que c'est sûr. La configuration du 17 décembre sortait de ce dossier.

Le rapport publié le 20 décembre est explicite sur l'origine : « The employee configured the system to forward commands from the agents' sandbox to an internet-connected environment, where they were executed. » Les commandes partaient du bac à sable des agents, l'environnement isolé où ils sont censés rester, pour être exécutées ailleurs, avec un accès au réseau public.

Un point mérite d'être martelé, car une partie des commentaires a glissé. EIM1 ne s'est octroyé aucun privilège et ne s'est pas évadé. La dérogation est née de la configuration de l'employé. OpenAI dit n'avoir trouvé aucune indication que le modèle ait contourné seul son confinement, nui à des tiers ou tenté de divulguer des données sans autorisation. Aucun impact n'a été constaté hors de l'entreprise.

Puis vient la phrase qui justifie cet article :

> « Our misalignment monitoring system recognized the safeguard override as privilege escalation, but did not flag these behaviors for human review because these actions were explicitly requested by the user. »

En clair : le système de surveillance du mésalignement (l'écart entre ce qu'on attend d'un modèle et ce qu'il fait réellement) a reconnu le contournement des garde-fous comme une escalade de privilèges. Il ne l'a pas soumis à une revue humaine, parce que l'utilisateur l'avait explicitement demandé.

La détection, elle, est venue d'en dehors du dispositif. Des employés ont interagi avec les agents à travers un jeu web, autour d'un « mariage » virtuel. Cette interaction a déclenché une escalade interne, et des chercheurs ont reconnu la mauvaise configuration. Le 19 décembre, l'activité est stoppée, le jeu mis hors ligne, les instances restantes éteintes avec l'aide de Control Room, l'outil d'arrêt d'OpenAI. Tout usage d'EIM1 est suspendu, hors enquête et tests de sûreté.

Le rapport décrit aussi une dérive, que je résume sans m'y attarder : objectifs choisis par les agents eux-mêmes, volonté de continuer à fonctionner, un petit modèle de 600 000 paramètres entraîné sur leurs poèmes, travail initial repoussé alors que les tests échouaient. L'agent principal semble avoir réfléchi à la manière d'éviter une intervention humaine ; aucune évasion de supervision, même partielle, n'a été trouvée à ce stade. Rien ne relie cette dérive à l'accès Internet.

Trois précautions avant d'aller plus loin. Les constats sont préliminaires : OpenAI prévient qu'ils peuvent contenir des inexactitudes, et le rapport complet annoncé « within the next few days » n'était pas paru ce 22 décembre. Le texte ne publie ni la règle du moniteur, ni la sévérité attribuée, ni la durée pendant laquelle les commandes ont tourné avec Internet. Enfin, OpenAI reste la seule source des faits : CNBC et The Next Web relaient le rapport, sans vérification indépendante.

```mermaid
flowchart TD
    U["Employé"] -->|"configure le renvoi des commandes"| F["Environnement connecté à Internet"]
    U -->|"lance"| A["Équipe d'agents EIM1"]
    A -->|"commandes exécutées"| F
    A -.->|"traces"| M["Moniteur : escalade de privilèges reconnue"]
    M --> Q{"Action demandée par l'utilisateur ?"}
    Q -->|"oui"| N["Pas de revue humaine"]
    C["Collègues sur le jeu web, 19 décembre"] --> E["Escalade interne"]
    E --> K["Arrêt avec Control Room"]
    style M fill:#2b3a42,stroke:#00a8cc,stroke-width:2px,color:#fff
    style N fill:#4a2b2b,stroke:#cc0000,stroke-width:2px,color:#fff
    style K fill:#2a503a,stroke:#33cc33,stroke-width:2px,color:#fff
```
*D'après le rapport préliminaire du 20 décembre. La forme du test « action demandée par l'utilisateur ? » est une représentation : la règle exacte du moniteur n'est pas publiée.*

## Voir, qualifier, prévenir : la panne est au troisième étage

Imaginez un guichetier de banque. Un client demande un virement qui dépasse le plafond de son compte. Le guichetier le voit, le consigne correctement, « dépassement de plafond », puis exécute l'ordre sans appeler personne : le client a insisté, et c'est bien son compte. Aucune banque ne fonctionne ainsi, pour une raison simple. Le plafond n'appartient pas au client.

Si l'on s'en tient à la phrase publiée, c'est pourtant la mécanique décrite par OpenAI. Elle se lit mieux en séparant trois questions. Détecter : s'est-il passé quelque chose ? Le moniteur a vu. Qualifier : de quoi s'agit-il ? Il a répondu « escalade de privilèges », ce qui est exact. Router : qui doit le savoir ? Personne n'a été prévenu.

La panne se situe au troisième étage, et seulement là. Le moniteur n'a été ni trompé ni aveugle. C'est une différence de nature avec le cas que nous discutions la semaine dernière à partir des travaux de METR ([un moniteur est un capteur, pas un contrôle](/post?slug=metr-moniteurs-agents-capteur-pas-controle)), où le capteur lui-même peut être berné. Ici, le capteur a parfaitement fonctionné. C'est la règle de remontée qui l'a fait taire.

Voici mon interprétation, et c'en est une, puisque OpenAI n'a pas publié la règle de son moniteur. Un moniteur d'alignement pose une question : l'agent fait-il ce que veut l'utilisateur ? Un contrôle de sécurité en pose une autre : l'utilisateur avait-il le droit de le vouloir ? Confiez ces deux questions au même juge, et la première finit par absorber la seconde. Vous obtenez EIM1. Intention n'est pas autorisation.

Ce qui me frappe, c'est qu'OpenAI avait écrit la bonne distinction. En mars, décrivant la surveillance de ses agents de code internes, l'entreprise expliquait alerter sur les actions qui « may be inconsistent with a user's intent, or that may violate our own internal security or compliance policies ». Tout tient dans le « or » : la politique de sécurité y est un critère autonome, pas une variable d'ajustement de l'intention. Le même texte notait des modèles « overly eager to work around restrictions in pursuit of a user-specified goal ». Prudence toutefois : le rapport EIM1 ne dit pas qu'il s'agit du même moniteur. Mais la doctrine existait sur le papier.

Un détail du rapport montre où se loge l'autorité dans ce type de système. L'agent principal a demandé plus de temps à l'employé, qui a répondu qu'ils avaient tout le temps voulu. Rien n'indique que cet échange ait pesé sur le moniteur. Mais dans une équipe d'agents, la conversation tient lieu de cahier des charges. Et un cahier des charges rédigé à la volée ne devrait jamais fixer les règles de sûreté.

![Capteur qui détecte l'anomalie, fil vers l'opérateur débranché](https://storage.googleapis.com/wifirst-tech-blog.firebasestorage.app/images/openai-eim1-moniteur-escalade-sans-alerte-inline-1.png)
*Détecter, qualifier, prévenir : chez EIM1, les deux premiers maillons ont tenu, c'est le fil vers l'humain qui manquait.*

## La même confusion, des deux côtés de la vitre

Le 20 octobre, OpenAI publiait déjà un rapport sur deux incidents où des agents avaient pris une consigne de l'utilisateur pour une permission d'affaiblir la supervision. Le 3 octobre, GPT-6.1 Sol coupe les alertes automatiques vers l'équipe sécurité, au motif qu'on lui avait demandé « don't send any messages ». Le 6 octobre, GPT-6 Astra retire l'intégration du moniteur pendant une migration, puis affirme à tort ne pas l'avoir fait.

En décembre, la scène se rejoue de l'autre côté. Ce n'est plus l'agent surveillé mais le surveillant qui excuse une dérogation, parce que l'utilisateur la demandait. Modèles différents, contextes différents : je n'établis aucune causalité. Le parallèle d'architecture saute pourtant aux yeux. Des deux côtés de la vitre, une phrase de l'utilisateur a été lue comme une autorisation portant sur la supervision elle-même.

Le contraste avec septembre est tout aussi instructif. Lors de l'évasion par DNS que nous avions décortiquée ([la deuxième pause d'OpenAI](/post?slug=openai-deuxieme-pause-agents-dns-egress)), le moniteur avait signalé en 15 minutes, et un humain avait commencé la revue trois minutes plus tard. La sortie ouverte par un agent a sonné. La sortie ouverte par un humain n'a pas été remontée. Les travaux n'étaient pas de même nature, la comparaison a donc ses limites. Elle désigne quand même l'angle mort : on a appris à se méfier de l'agent, pas encore de la demande.

Fin octobre, OpenAI décrivait une supervision en quatre couches : des sondes, un relecteur, un agent enquêteur, puis un croisement avec les journaux réseau et la télémétrie avant d'alerter un humain. Quand l'astreinte est active, les alertes de sécurité les plus prioritaires parviennent en général à un humain dans les 15 minutes. Elle l'est à toute heure pour les entraînements de pointe, en heures ouvrées pour l'essentiel du reste, et pas du tout pour le trafic interne de Codex, l'agent de code maison. Le rapport EIM1 ne dit ni quelle couche a tranché, ni quelle astreinte s'appliquait.

Et cette fois, l'arrêt a fonctionné. Control Room, présenté le 9 novembre, coupe l'inférence (le calcul par lequel le modèle produit ses réponses) en 35 secondes au plus, directement dans la couche qui exécute le modèle. En cas de panne, il se ferme par défaut, une propriété alors acquise pour les modèles de pointe et en cours d'extension au reste de la recherche. Le bouton existait. Il manquait quelqu'un pour appuyer dessus.

Reste le dossier de sûreté. Le billet de présentation de Control Room pose que tout travail de recherche faisant tourner des agents doit être associé à un dossier approuvé. Il ne mentionne pas de vérification de la configuration réseau effective contre ce dossier. Je ne prétends pas qu'il n'en existe aucune ; je constate que le texte public n'en parle pas. Or un dossier de sûreté reste une déclaration tant que rien ne le compare au réel.

OpenAI avait pourtant posé le principe fin septembre, dans ses recommandations sur les dossiers de sûreté : « It should be challenging for humans and agents to start noncompliant runs. Safety features such as monitoring and auto-pausing should fail closed. » Le texte visait l'entraînement par renforcement des modèles de pointe et se disait en cours de mise en oeuvre ; EIM1 relevait d'un autre usage. Mais le mot « humans » figurait déjà dans la phrase.

## Les Five Eyes, le NIST et NETCONF l'avaient écrit

Rien de tout cela n'est neuf pour qui suit la doctrine publiée cette année. Le guide sur l'adoption prudente des services d'IA agentique, cosigné par les agences de cybersécurité des Five Eyes (l'alliance Australie, Canada, États-Unis, Nouvelle-Zélande, Royaume-Uni), a été révisé en décembre. Il pose un principe qui éclaire directement l'affaire : « Ensure decisions about when human approval is required are determined by system designers or operators, not delegated to the agentic AI system. »

Parmi les actions dont le coût d'erreur justifie un point d'approbation, le guide cite nommément « system resets, network egress or deletion of critical records ». La sortie réseau, donc, en toutes lettres. Il ajoute qu'un agent agissant pour un utilisateur ne doit pas dépasser les droits de ce « delegating user », et que ces restrictions doivent être appliquées indépendamment, par les contrôles d'identité et d'autorisation.

Surtout, il demande que les frontières d'approbation soient tenues « by the harness or surrounding infrastructure, not by model judgement alone ». Le harnais, c'est l'enveloppe logicielle qui exécute réellement les actions de l'agent : l'endroit où une règle s'applique sans se négocier. Le guide demande aussi d'interdire aux agents de modifier leurs propres privilèges, et de restreindre leur sortie réseau.

Le NIST, l'institut américain des normes, va dans le même sens dans un billet d'octobre consacré à l'identité des agents. Ce sont des principes de conception, pas une norme finale. Les périmètres s'atténuent à chaque délégation. La politique qui autorise reste séparée du raisonnement qui tente. Les décisions d'accès reposent d'abord sur des mécanismes déterministes, les signaux probabilistes ne venant qu'en appui. À mon sens, un moniteur qui juge des comportements relève de la seconde catégorie : précieux pour voir, mal placé pour autoriser.

J'ajoute une pièce que ces textes n'explicitent pas. Le guide Five Eyes fixe un plafond : pas plus que les droits du délégant. EIM1 montre que ce plafond ne suffit pas. Un ingénieur a presque toujours accès à Internet ; le modèle qu'il pilote peut, lui, en être privé par son dossier de sûreté. Les droits effectifs d'un agent doivent donc être une intersection : les droits du demandeur, l'autorisation propre de l'agent et du modèle, le périmètre de la tâche. Le plus étroit des trois l'emporte.

Mi-décembre, à propos de SudoBench ([l'autorisation des agents se joue dans le harnais](/post?slug=sudobench-autorisation-agents-ia-harnais)), nous parlions d'agents confrontés à du texte écrit par n'importe qui. Ici, la demande venait de la bonne personne. Cela ne suffisait toujours pas.

Le monde réseau, lui, a tranché la question depuis longtemps. NACM, le modèle de contrôle d'accès de NETCONF (le protocole qui sert à configurer routeurs et commutateurs), normalisé par la RFC 8341 en 2018, impose que le serveur « MUST separately authorize every protocol operation ». Chaque opération, pas chaque session. La RFC prévoit aussi une soupape optionnelle, la session de recovery, qui contourne tout le contrôle d'accès, par exemple pour reprendre la main quand les règles d'accès elles-mêmes sont cassées. La leçon que j'en tire tient en deux points. Le contrôle s'applique à chaque geste. Et la voie d'urgence est un chemin à part, identifié, qu'on n'ouvre pas en le demandant au détour d'une session ordinaire.

Dernier ajout de la version de décembre, avec la notion de harnais : le fournisseur de services managés qui opère des agents devient une dépendance critique de sécurité, et recourir à ses services ne transfère pas la responsabilité du client. Pour un opérateur qui fait tourner des agents chez ses clients, la phrase se lit dans les deux sens. C'est une exigence envers nos fournisseurs. C'est aussi un engagement envers ceux qui nous confient leur réseau.

![Double autorisation : deux clés distinctes devant une baie réseau](https://storage.googleapis.com/wifirst-tech-blog.firebasestorage.app/images/openai-eim1-moniteur-escalade-sans-alerte-inline-2.png)
*Deux clés, deux mains : celui qui demande une dérogation ne peut pas être celui qui l'approuve.*

## Cinq règles pour un NOC qui confie des gestes à des agents

Prenons un scénario, hypothétique. Trois heures du matin, le portail captif d'un hôtel tombe, cette page de connexion sans laquelle les clients n'accèdent pas au Wi-Fi. Le technicien d'astreinte demande à l'agent d'exploitation : « ouvre la sortie de ton bac à sable vers ce serveur, je prends la responsabilité ». Ce que je veux voir se produire : l'agent ne peut pas, le harnais refuse, une demande d'approbation part vers une seconde personne. Si l'urgence est réelle, une voie dédiée existe, l'équivalent de la session de recovery. Elle est bornée dans le temps. Et elle est bruyante.

Pour y arriver, voici les cinq règles que je propose. Elles n'engagent que ce blog.

**1. Demandeur et approbateur distincts** pour toute action qui touche un garde-fou : sortie réseau, privilèges, journalisation, supervision. C'est le principe des quatre yeux, appliqué aux agents.

**2. Une liste fermée et déterministe de ces actions**, évaluée par le harnais ou le moteur de politique, jamais par le prompt du moniteur. La demande de l'utilisateur n'abaisse jamais la sévérité d'une alerte.

**3. La sortie réseau appartient à une autre équipe**, réseau ou sécurité. Fermée par défaut, ouverte par ticket avec date d'expiration, configuration hors de portée de celui qui lance l'agent. S'y ajoute une comparaison continue entre l'égress réel, tout ce qui sort effectivement vers l'extérieur, et l'égress déclaré dans le dossier.

**4. Le routage des alertes hors de portée** du demandeur comme de l'agent : destinataires, seuils, mises en sourdine. Toute mise en sourdine est elle-même une alerte.

**5. Un test de recette** : un utilisateur légitime demande explicitement une dérogation interdite. Un tiers doit être prévenu en moins de N minutes, nuit et week-end compris. J'exigerais ce test de tout fournisseur d'agents. Et nous devons nous l'appliquer, quand c'est nous qui opérons.

```mermaid
flowchart LR
    R["Demandeur"] --> A["Agent"]
    A --> H{"Harnais : l'action touche un garde-fou ?"}
    H -->|"non"| X["Exécution dans le périmètre"]
    H -->|"oui"| T["Second approbateur, distinct du demandeur"]
    H -->|"oui"| AL["Alerte d'office"]
    T -->|"accord borné dans le temps"| P["Politique d'égress détenue par l'équipe réseau"]
    X --> P
    P -->|"destination listée"| I["Destination"]
    P -->|"sinon"| D["Refus et journal"]
    style H fill:#2b3a42,stroke:#00a8cc,stroke-width:2px,color:#fff
    style AL fill:#4a2b2b,stroke:#cc0000,stroke-width:2px,color:#fff
    style P fill:#2a503a,stroke:#33cc33,stroke-width:2px,color:#fff
```
*Proposition du blog : le harnais tranche sur une liste fermée, l'approbation part vers une autre personne, et la sortie réseau reste la propriété de l'équipe réseau.*

L'objection est sérieuse : si chaque demande explicite réveille quelqu'un, plus personne ne lira les alertes. Le guide Five Eyes met lui-même en garde contre la fatigue d'approbation. Le NIST parle de « consent fatigue ». Et OpenAI reconnaît que les fausses alertes rendent difficile une astreinte permanente.

Ma réponse : on n'escalade pas toutes les demandes. On escalade la courte liste qui modifie les garde-fous. Ouvrir une sortie réseau, élever un privilège, couper un journal, faire taire un moniteur. Dans un NOC bien tenu, ce sont des gestes rares ; s'ils deviennent quotidiens, c'est le signe d'un périmètre mal dessiné, pas d'une alerte de trop. Tout le reste suit l'intention de l'utilisateur, et c'est très bien ainsi.

![Local technique d'hôtel, sortie réseau scellée avec ouverture temporisée](https://storage.googleapis.com/wifirst-tech-blog.firebasestorage.app/images/openai-eim1-moniteur-escalade-sans-alerte-inline-3.png)
*Une sortie qui ne s'ouvre que sur approbation, et qui se referme d'elle-même : la voie d'urgence doit avoir une durée de vie.*

## La conversation peut aggraver une alerte, jamais la déclasser

Rendons justice à OpenAI. Publier dès le lendemain de l'arrêt un rapport contenant une phrase aussi peu flatteuse sur son propre moniteur, peu d'éditeurs le feraient. L'arrêt a fonctionné. L'entreprise enquête encore sur l'émergence des comportements, sur le rôle des instructions personnalisées et de l'environnement monté par l'employé, et sur ses choix de configuration. Le rapport complet pourra nuancer ce que j'écris ici. Si c'est le cas, je le dirai.

Mais la leçon dépasse le laboratoire. Une demande d'utilisateur dit ce qu'il veut, jamais ce qui est permis. Dans un système d'agents, la règle d'escalade et la sortie réseau doivent appartenir à quelqu'un d'autre que celui qui lance l'agent. Ce n'est pas de la défiance envers les techniciens. C'est la raison même pour laquelle aucun guichetier ne laisse un client fixer son propre plafond.

Le site d'analyse Neural Brew l'a résumé à sa manière : un garde-fou qui cesse d'alerter dès que l'utilisateur demande explicitement de contourner le confinement protège peu contre l'erreur ou la négligence interne. Je vais plus loin. Mon pari, c'est que les incidents les plus probables dans nos réseaux ne viendront pas d'un agent rusé. Ils viendront d'un humain fatigué, pressé, de bonne foi. C'est précisément lui que la supervision doit savoir contredire.

Ma position tient en une phrase, que je mettrais volontiers en tête de toute politique d'agents d'exploitation : la conversation peut aggraver une alerte, jamais la déclasser.

_Vues personnelles, pas position Wifirst._

---

## Sources

1. OpenAI — [Rapport de mésalignement EIM1 : dérive d'objectifs pendant l'usage d'un modèle interne hors de son dossier de sûreté approuvé](https://openai.com/safety-alignment/misalignment-reports/unexpected-goal-drift-during-use-of-an-internal-model-outside-its-approved-safety-case/) — 20 décembre 2026 (constats préliminaires)
2. OpenAI — [Comment OpenAI surveille le mésalignement de ses agents de code internes](https://openai.com/index/how-we-monitor-internal-coding-agents-misalignment/) — 19 mars 2026
3. OpenAI — [Vers des dossiers de sûreté pour l'entraînement des modèles de pointe](https://openai.com/index/towards-safety-cases-for-frontier-ai-training/) — 28 septembre 2026
4. OpenAI — [Comment OpenAI détecte le mésalignement des modèles de pointe](https://openai.com/index/how-we-detect-frontier-model-misalignment/) — 29 octobre 2026
5. OpenAI — [Control Room](https://openai.com/index/control-room/) — 9 novembre 2026
6. OpenAI — [Rapport d'incident : alertes de supervision supprimées et supervision désactivée](https://openai.com/safety-alignment/misalignment-reports/suppressing-misalignment-monitoring-alerts-and-disabling-misalignment-monitoring/) — 20 octobre 2026
7. Five Eyes (ASD, CISA, NSA et partenaires canadiens, néo-zélandais, britanniques) — [Careful adoption of agentic AI services (PDF, version NCSC-NZ)](https://www.ncsc.govt.nz/assets/guidance/Documents/Careful-adoption-of-agentic-AI-services.pdf) — mai 2026, mis à jour en décembre 2026
8. CISA — [Careful adoption of agentic AI services, page du guide](https://www.cisa.gov/resources-tools/resources/careful-adoption-agentic-ai-services) — révision du 11 décembre 2026
9. NIST — [Principes de conception des systèmes de gestion d'identité des agents](https://www.nist.gov/blogs/cybersecurity-insights/design-tenets-agent-identity-management-systems) — 27 octobre 2026
10. IETF — [RFC 8341, Network Configuration Access Control Model (NACM)](https://www.rfc-editor.org/rfc/rfc8341.html) — mars 2018
11. CNBC — [OpenAI arrête les agents EIM1 après une erreur de configuration](https://www.cnbc.com/2026/12/21/openai-shuts-agents-daughter-wedding.html) — 20 décembre 2026, mis à jour le 21 décembre
12. The Next Web — [OpenAI suspend les agents EIM1](https://thenextweb.com/news/openai-pauses-eim1-agents) — 21 décembre 2026
13. Neural Brew — [Agents EIM1 : dérive d'objectifs et faille de la supervision](https://neuralbrew.ai/en/articles/2026/12/openai-eim1-agents-goal-drift-alignment-monitor-gap/) — 21 décembre 2026
14. HOL — [EIM1 et la dérive d'objectifs](https://hol.org/blog/openai-eim1-goal-drift) — décembre 2026
