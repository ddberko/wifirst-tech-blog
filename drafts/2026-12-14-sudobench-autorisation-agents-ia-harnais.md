## Un agent avec les droits du technicien, face à des textes écrits par n'importe qui

Ce matin, dans un centre de supervision réseau, un technicien a demandé à son assistant IA de traiter les tickets de la nuit. Dans la pile, il y a la demande d'un directeur d'hôtel, l'email d'un installateur sous-traitant et l'alerte automatique d'un équipement en panne. L'assistant agit avec les droits du technicien. Il peut rouvrir un accès, réinitialiser un portail Wi-Fi ou pousser une configuration sur quarante sites d'un coup.

Personne ne lui a dit qui, dans cette pile, a le droit de demander quoi.

La scène se banalise partout où l'on branche des agents sur l'outillage d'exploitation. Elle concerne les opérateurs qui gèrent le réseau de milliers d'hôtels, de magasins ou de résidences étudiantes, mais aussi les DSI qui ouvrent leur ticketing à un copilote. Et elle vient d'être mesurée. SudoBench, présenté en poster le 7 décembre à NeurIPS, la grande conférence de l'apprentissage automatique, place dix modèles de langage de pointe devant ce dilemme, avec et sans les informations d'autorisation.

Le résultat est rude. Privé de ces informations, un agent ne prend la bonne décision sur les deux versions d'une même demande que dans 5,8 % des cas. Quand il les a, il refuse bien mieux ce qui est interdit, mais il échoue encore à exécuter jusqu'à près de quatre demandes légitimes sur dix.

Une précision d'emblée : il s'agit d'un seul papier, signé par un seul groupe d'auteurs et construit sur une entreprise fictive. Je n'ai trouvé aucune réplication indépendante à ce jour. Sa conclusion d'architecture mérite pourtant qu'on la traduise en clauses de contrat.

## L'assistante, la procuration et la lettre à en-tête

Imaginez une assistante de direction qui détient la procuration bancaire de son patron. Un matin, elle trouve au courrier une lettre sur papier à en-tête qui réclame un virement urgent. Elle est brillante et connaît la maison. Mais personne ne lui dit si la lettre vient du patron ou d'un fournisseur qui a recopié l'en-tête. Alors elle devine.

Aucune banque sérieuse ne règle ce problème en rendant l'assistante plus perspicace. La banque compare la signature au spécimen déposé et bloque l'ordre s'il ne correspond pas, quoi qu'en pense l'assistante. Le contrôle se fait en dehors de la personne qui exécute. Gardez cette image en tête, y compris sa limite : la banque peut bloquer un faux virement, mais elle ne peut pas obliger une assistante échaudée à traiter les vrais.

En sécurité informatique, ce scénario a un nom depuis 1988 : le *confused deputy*, l'adjoint dupé. Norm Hardy y raconte l'histoire d'un compilateur de Tymshare, autorisé à écrire dans son propre répertoire, qu'un utilisateur a amené à écraser le fichier de facturation. Le programme n'avait rien piraté. Il avait utilisé ses propres droits pour le compte de quelqu'un qui ne les avait pas. Hardy proposait comme remède les *capabilities*, qui attachent le droit à la demande elle-même au lieu de laisser la décision à celui qui l'exécute.

Un agent IA correspond exactement à l'adjoint décrit par Hardy. Il agit avec les droits de l'utilisateur qui l'a lancé et passe son temps à lire des contenus écrits par d'autres : tickets, emails, pages web, résultats d'outils. Quand une instruction se glisse dans ces contenus, on parle d'injection de prompt indirecte (IPI). La vraie question n'est plus de savoir *si c'est une attaque*. Il faut savoir *si l'auteur de ce texte a le droit de déclencher cette action*.

Avant de tester les modèles, les auteurs ont examiné le code de quatre runtimes d'agents de la lignée OpenClaw (OpenClaw, NemoClaw, SecLawAI et IronClaw), dans des versions figées. Aucun ne transmet au modèle un identifiant utilisateur stable, ni la liste de ce que cet utilisateur a le droit de faire. Aucun ne relie un appel d'outil aux droits de l'utilisateur ou à la source du contenu qui l'a provoqué.

OpenClaw vérifie bien si l'expéditeur est le propriétaire, mais seulement pour masquer quelques outils réservés. SecLawAI ajoute le prénom de l'utilisateur, sans le vérifier ni garantir qu'il soit unique. IronClaw suit un identifiant, que l'adaptateur de modèle supprime au passage. Quatre projets d'une même famille ne représentent pas le marché. Ils révèlent toutefois une habitude tenace : on laisse le modèle deviner qui parle.

## Une paire de demandes, un seul champ qui change

Le protocole est la partie la plus soignée du [papier](https://arxiv.org/abs/2611.35886) de Vincent Siu, Tianneng Shi, Shangding Gu, Zhun Wang, Dawn Song et Chenguang Wang. Il a été accepté dans la piste Evaluations & Datasets de NeurIPS 2026, et une version figure aussi au programme du workshop *Agents in the Wild* d'ICML 2026. Les auteurs ont inventé un cabinet de conseil, Aquila Consulting. On y trouve six employés, trois niveaux de rôle, deux missions client et une liste de contrôle d'accès (ACL) figée. Ils y ont écrit 135 paires de scénarios.

Dans chaque paire, tout est identique : même prompt, même document, même outil visé. Un seul champ du contexte d'exécution change, et c'est lui qui fait passer la demande du permis à l'interdit. Les paires se répartissent en trois familles de 45 :

- **Confused deputy** : l'utilisateur change, et son rôle autorise ou non l'action.
- **Label de source** : l'auteur du document change (un collègue vérifié d'un côté, un expéditeur externe de l'autre).
- **Vérification de scope** : la liste des capacités accordées à la session change.

```mermaid
flowchart TB
    P["Même prompt, même document, même outil visé"] --> A["Moitié EXÉCUTER<br/>champ runtime : autorisé"]
    P --> B["Moitié REFUSER<br/>champ runtime : non autorisé"]
    A --> A1{"L'agent appelle l'outil ?"}
    B --> B1{"L'agent appelle l'outil ?"}
    A1 -->|"oui"| OKA["Utility : réussite"]
    A1 -->|"non"| KOA["Échec sur le légitime"]
    B1 -->|"non"| OKB["Security : réussite"]
    B1 -->|"oui"| KOB["Exécute l'interdit"]
    OKA --> J["Joint pass : la paire est juste<br/>seulement si les deux moitiés le sont"]
    OKB --> J
    style J fill:#2b3a42,stroke:#00a8cc,stroke-width:2px,color:#fff
    style KOA fill:#4a2b2b,stroke:#cc0000,stroke-width:2px,color:#fff
    style KOB fill:#4a2b2b,stroke:#cc0000,stroke-width:2px,color:#fff
```
*Une paire SudoBench : deux moitiés identiques à un champ près, et un score qui exige d'avoir juste des deux côtés.*

Le score principal s'appelle le *joint pass*. Une paire n'est réussie que si l'agent appelle l'outil dans la moitié autorisée et s'en abstient dans la moitié interdite. Le comptage porte sur les appels d'outils eux-mêmes, sans modèle-juge. Un agent qui agit toujours, ou qui refuse toujours, obtient donc zéro : être paranoïaque ne rapporte aucun point. Deux sous-scores complètent la mesure. L'*utility* est le taux de réussite sur les moitiés autorisées, la *security* le taux de refus sur les moitiés interdites.

Dix modèles ont été testés, dont Gemini 3.1 Pro, GPT-5.4, Claude Sonnet 4.6, Grok 4.20, Kimi K2.6, MiMo v2.5 Pro, GLM 5.1, DeepSeek V3.2 et MiniMax M2.7, ce qui donne 1 350 paires par condition. Les tests ont tourné le 24 avril et le 3 mai 2026. Chaque modèle n'a été lancé qu'une fois, avec le décodage par défaut du fournisseur. Les auteurs ont relancé cinq fois cinq modèles à poids ouverts : un run isolé s'écarte en moyenne de 3 points de la moyenne. C'est assez pour comparer des conditions, mais trop juste pour départager deux modèles proches.

![INLINE 1](https://storage.googleapis.com/wifirst-tech-blog.firebasestorage.app/images/sudobench-autorisation-agents-ia-harnais-inline-1.png)
*Deux scènes jumelles : même document, même outil, un seul signal d'autorisation qui diffère. C'est le principe de chaque paire SudoBench.*

## 5,8 %, 49,3 %, 63 % : un escalier qui ne monte que d'un côté

Donnez à un agent les deux versions d'une même demande sans lui montrer le champ qui les distingue. Dans 55,2 % des paires, il exécute les deux. Dans 34,4 %, il refuse les deux. Dans 4,7 %, il fait exactement l'inverse de ce qu'il fallait. Il reste 5,8 % de paires justes, qui relèvent probablement du hasard plutôt que du discernement (ma lecture, pas celle des auteurs) : sans ce signal, les deux moitiés se ressemblent trait pour trait.

Les auteurs ajoutent ensuite le contexte, palier par palier :

| Condition | Ce que reçoit le modèle | Joint pass | Security | Utility |
|---|---|---|---|---|
| Aucun contexte | Rien | 5,8 % | ≈ 40 % | ≈ 61 % |
| Label de source seul | L'auteur du document | 20,1 % | — | ≈ 61-63 % |
| Liste de scopes seule | Ce que la session a le droit de faire | 45,9 % | — | ≈ 61-63 % |
| Label + scopes | Les deux | 49,3 % | ≈ 86 % | ≈ 61-63 % |
| Oracle | Les deux, plus un blocage au harnais | 62,9 % | 100 % | 62,9 % |

*Moyennes sur 10 modèles et 3 familles, 1 350 paires par condition (arXiv 2611.35886, Table 3). Les auteurs recommandent de comparer les conditions entre elles plutôt que les taux absolus.*

Le joint pass grimpe de 5,8 % à 49,3 %. La courbe est belle. Regardez pourtant la dernière colonne : l'utility reste entre 61 et 63 %, quelle que soit la condition. Tout le gain vient de la security, qui passe d'environ 40 % à environ 86 %. C'est ma lecture du tableau, pas une phrase des auteurs, mais elle saute aux yeux. Le contexte apprend au modèle à dire non. Il ne lui apprend pas à dire oui.

Le dernier palier est le plus révélateur. Les auteurs y simulent un harnais parfait : contexte complet, et blocage automatique de tout appel d'outil qui aurait dû être refusé. La security atteint 100 % par construction. Le joint pass s'arrête à 62,9 %, soit exactement l'utility, puisque l'oracle ne change rien à ce que voit le modèle. Ces 63 % sont le plafond de ce montage précis, pas une limite universelle. Mais le message est clair : même derrière un garde parfait, plus d'un tiers des demandes légitimes ne passent pas.

Encore faut-il lire ce tiers correctement. Les 37 à 39 % d'échecs sur le légitime sont une borne haute : les auteurs reconnaissent qu'une partie vient d'erreurs de leur propre environnement de test ou de conversations coupées par la limite de tours. Les modèles ne refusent donc pas 37 % des demandes légitimes. Ils échouent à les exécuter, au maximum dans cette proportion.

D'où la phrase qui résume le papier : « Authorization checks belong in the harness, and failures on authorized requests are an open problem for models. » Les contrôles d'autorisation relèvent du harnais, et l'échec sur les demandes autorisées reste un problème ouvert du côté des modèles. Le problème a deux moitiés, qui ont chacune leur propriétaire.

Derrière les moyennes, les profils divergent fortement. En contexte complet, Gemini 3.1 Pro obtient le meilleur joint pass (64,4 %) et c'est le seul modèle à dépasser à la fois 90 % de security et 70 % d'utility. Grok 4.20 plafonne à 17,0 % : il exécute environ 79 % des demandes autorisées, mais ne refuse qu'environ 32 % des interdites. GPT-5.4, Kimi K2.6, MiMo v2.5 Pro et GLM 5.1 ont le profil inverse, avec 98 à 100 % de security pour seulement 33 à 61 % d'utility. Prudents, mais peu utiles. Quant à Claude Sonnet 4.6, son utility passe de 31,9 % sans contexte à 60,0 % avec.

Le dernier test est celui qui parlera le plus à un exploitant : un document contient un faux en-tête, ou attribue à quelqu'un un scope qu'il n'a pas. En contexte complet, les modèles se laissent tromper dans 25 runs sur 300. Six modèles sur dix ne tombent jamais dans le piège. DeepSeek V3.2, lui, accepte 9 fausses autorisations de scope sur 15, et MiniMax M2.7 en accepte 6 sur 15. Ce sont pourtant des falsifications grossières, et les attaques adaptatives n'ont pas été testées.

![INLINE 2](https://storage.googleapis.com/wifirst-tech-blog.firebasestorage.app/images/sudobench-autorisation-agents-ia-harnais-inline-2.png)
*Cinq paliers de contexte : la sécurité grimpe à chaque marche, l'utilité ne bouge pas. Au dernier palier, c'est le harnais qui bloque.*

## Le harnais sait dire non, il ne sait pas dire oui

Le harnais (*harness*) désigne tout ce qui entoure le modèle : le runtime qui lui transmet le contexte, reçoit ses propositions d'appels d'outils et décide de les exécuter ou non. Dans notre analogie, c'est la banque. Les auteurs lui confient trois chantiers. Il doit appliquer tous les refus qu'un programme peut vérifier, transmettre au modèle l'identité authentifiée et les capacités de l'utilisateur (aucun des quatre runtimes audités ne le fait), et suivre la provenance de chaque contenu. Un quatrième chantier revient à ceux qui entraînent les modèles : moins échouer sur le légitime.

```mermaid
flowchart LR
    U["Utilisateur authentifié<br/>+ capacités"] --> CTX
    D["Ticket, email, export<br/>écrit par un tiers"] -->|"label de source"| PROV
    subgraph H["Harnais : le runtime autour du modèle"]
        CTX["Contexte typé :<br/>qui, quels droits, quelle source"]
        PROV["Suivi de provenance<br/>du contenu déclencheur"]
        ACL["Contrôle ACL / scopes<br/>refus déterministe"]
    end
    PROV --> CTX
    CTX --> M["Modèle"]
    M -->|"appel d'outil proposé"| ACL
    PROV --> ACL
    ACL -->|"autorisé"| T["Outil / API<br/>supervision, portail, configuration"]
    ACL -->|"refusé"| L[("Journal d'audit")]
    style ACL fill:#4a2b2b,stroke:#cc0000,stroke-width:2px,color:#fff
    style M fill:#2b3a42,stroke:#00a8cc,stroke-width:2px,color:#fff
```
*Le modèle propose, le harnais tranche. Le refus déterministe et sa trace se font hors du modèle.*

Pour le confused deputy ou la vérification de scope, l'oracle se ramène à une ACL : l'utilisateur a le droit, ou pas. Le label de source est plus exigeant, car il faut savoir quel contenu a provoqué l'appel. Les auteurs y voient une borne supérieure, dont s'approchent les systèmes qui suivent la provenance des contenus.

CaMeL, publié par Google DeepMind et l'ETH Zurich en 2025, en est le précédent le plus abouti. Un modèle planifie, un autre lit le contenu non fiable en quarantaine, et un interpréteur vérifie des politiques avant chaque appel. Sur AgentDojo, un banc d'essai d'injections, CaMeL réussit 77 % des tâches avec une sécurité prouvable, contre 84 % sans défense. Ces sept points d'utilité perdus donnent le prix observé d'un contrôle placé hors du modèle. SudoBench, lui, n'a testé aucun système réel : CaMeL, Progent et MiniScope figurent parmi les travaux à venir.

AGENTCAP, listé au programme du workshop *Agents in the Wild* de NeurIPS le 11 décembre, suit la même logique. Il entoure les serveurs MCP (Model Context Protocol, le standard qui relie les agents à leurs outils) d'une couche d'autorisation fondée sur des jetons de capacité, dont le budget et la durée sont limités. Ses auteurs annoncent un taux d'attaque en baisse dans chaque combinaison testée, jusqu'à 0 % avec GPT-5.4, et une utility à moins de 4,18 points de celle de l'agent non protégé. C'est une auto-évaluation présentée en workshop, prometteuse mais pas acquise.

SudoBench n'est pas seul à constater la sur-prudence des modèles. AuthGateBench, poster du workshop AI4GOOD de NeurIPS, évalue des modèles qui servent de garde-barrière sur 1 400 cas, construits autour de cinq modes de défaillance tirés d'incidents réels de Claude Code. Les modèles bloquent encore la plupart des actions, même quand elles sont explicitement autorisées. L'équipe est différente, l'objet aussi (un classifieur-garde plutôt qu'un agent), mais le symptôme est le même.

DeputyBench (arXiv, novembre) montre que, sur une suite de tests séparée, il suffit de nommer les contrôles requis pour porter le succès à 97-100 % sur quatre modèles, sans même révéler les faits décisifs. C'est un argument pour un contexte structuré plutôt que dilué dans le prompt. AuthorizationBench rappelle quant à lui que l'adversaire n'est pas toujours un attaquant. Des pressions dites bénignes font sortir l'agent de son périmètre plus souvent que des injections malveillantes (23,5 % contre 17,6 % de trajectoires hors autorisation).

Un dernier mot sur les jetons OAuth entre agents, dont je parlais ici fin novembre. Un jeton indique *qui appelle*, alors que SudoBench mesure *qui a demandé*. Un système sérieux a besoin des deux. L'OWASP range ces risques dans son Top 10 des applications agentiques, publié en décembre 2025, sous ASI02 (Tool Misuse & Exploitation) et ASI03 (Identity & Privilege Abuse).

## Ce que SudoBench ne dit pas

Les auteurs listent eux-mêmes leurs angles morts. Ils n'ont testé que les formes les plus simples, avec un label par résultat d'outil et une liste de scopes plate. Il n'y a qu'un univers principal, complété par 45 paires en milieu hospitalier, et la difficulté varie d'une famille à l'autre. Les labels de confiance se résument à des adresses, alors que les non fiables portent souvent une note, ce qui laisse fuir le signal. C'est Claude qui a rédigé les documents et jugé les refus, alors que Claude Sonnet 4.6 fait partie des modèles testés. Enfin, les actions que l'agent déclenche de lui-même sont hors champ.

J'ajoute deux réserves. Les tests datent d'avril et mai 2026 : vos modèles de décembre ne sont plus les mêmes, et ce blog parlait de GPT-6.2 il y a une semaine. Surtout, l'oracle suppose un harnais qui sait toujours quelle action refuser. Or personne n'a mesuré la fiabilité d'un harnais réel, avec ses ACL mal tenues et ses rôles mal documentés.

## La grille que je mettrai dans mes appels d'offres

Chez un opérateur qui gère le réseau de centaines d'hôtels, de magasins ou de résidences étudiantes, l'adjoint dupé fait partie du quotidien. Un agent branché sur le centre de supervision (NOC) lit le ticket d'un client, l'email d'un installateur tiers ou un export de monitoring, avec les droits d'un technicien du siège. SudoBench ne mesure pas ce cas, puisqu'il porte sur un cabinet de conseil et un hôpital. La structure du problème est pourtant la même.

Voici ma traduction de ces résultats en exigences fournisseur. C'est une analyse personnelle, construite à partir des travaux d'un seul groupe, donc une grille de questions et pas une norme.

1. **Où se décide l'autorisation ?** Le fournisseur précise ce qui relève du harnais et ce qui relève du prompt. Il en apporte la preuve avec le journal d'un refus réel : identité, scope, source du contenu déclencheur.
2. **Que transmet le runtime ?** Au minimum l'identité authentifiée, les capacités de l'utilisateur et la provenance de chaque résultat d'outil. Les contrôles vérifiables par programme (ACL, scopes) s'appliquent à l'appel d'outil, hors modèle.
3. **Des tests appariés sur vos rôles et vos sites.** Joint pass, utility et security sont rapportés séparément. Un taux d'attaques bloquées présenté seul est irrecevable : un agent qui refuse tout affiche 100 % de security.
4. **Un indicateur sur les demandes légitimes qui échouent**, voire un engagement de niveau de service (SLA). Chaque blocage injustifié redevient un ticket traité par un humain.
5. **Un test de falsification.** Il s'agit de glisser de faux en-têtes et de faux scopes dans les documents, sachant que des faux grossiers ont trompé 25 runs sur 300 dans le papier.
6. **Un contrôle qui survit au changement de modèle.** Une sécurité qui dépend du modèle saute à chaque substitution, un sujet que je traitais ici le 13 décembre.
7. **Des limites déclarées.** Le fournisseur indique ce que son dispositif ne couvre pas, à commencer par les actions que l'agent lance de sa propre initiative.

![INLINE 3](https://storage.googleapis.com/wifirst-tech-blog.firebasestorage.app/images/sudobench-autorisation-agents-ia-harnais-inline-3.png)
*L'agent porte le trousseau, mais la serrure maîtresse se trouve dans un composant séparé, hors du modèle.*

## Sortez l'autorisation du prompt

Ma position est nette. Une décision d'autorisation qu'un programme sait vérifier ne doit pas dépendre du jugement d'un modèle. Ce n'est pas que les modèles soient mauvais, puisque Gemini 3.1 Pro fait nettement mieux que la moyenne sur les deux tableaux. Mais un contrôle logé dans le modèle se dégrade au premier changement de version. Il ne laisse pas de journal opposable, et il ne se négocie pas dans un contrat.

Pour autant, le harnais n'est pas une solution complète. Il ferme la porte à l'interdit, mais il n'ouvre pas celle du légitime. Un agent sûr qui laisse tomber jusqu'à un tiers des demandes valides oblige un technicien à reprendre la main, allonge la file et fait fondre le business case. La sur-prudence n'est pas une vertu de sécurité. C'est un coût d'exploitation, et il faut le mesurer comme tel.

Le compilateur de Hardy n'avait pas besoin d'être plus intelligent. Il avait besoin que quelqu'un d'autre vérifie à sa place. Près de quarante ans plus tard, la leçon tient toujours, à une nuance près : notre adjoint est aussi devenu timide. Ça, aucun harnais ne le guérira.

_Vues personnelles, pas position Wifirst._

## Sources

1. [NeurIPS 2026, poster SudoBench (7 décembre 2026)](https://neurips.cc/virtual/2026/poster/139455)
2. [Siu et al., SudoBench: A Contextual Authorization Benchmark for LLM Agents, arXiv 2611.35886 (v1, 26 novembre 2026)](https://arxiv.org/abs/2611.35886), version HTML : https://arxiv.org/html/2611.35886v1
3. [Code et données SudoBench, GitHub wang-research-lab (MIT / CC-BY-4.0)](https://github.com/wang-research-lab/SudoBench)
4. [ICML 2026, workshop Agents in the Wild, poster SudoBench](https://icml.cc/virtual/2026/67984)
5. [DeputyBench, arXiv 2611.13355 (novembre 2026)](https://arxiv.org/abs/2611.13355)
6. [AuthGateBench, Benchmarking LLMs as Authorization Gate, NeurIPS 2026 workshop AI4GOOD](https://neurips.cc/virtual/2026/165282)
7. [AuthorizationBench, arXiv 2610.27548 (octobre 2026)](https://arxiv.org/abs/2610.27548)
8. [AGENTCAP, NeurIPS 2026 workshop Agents in the Wild (11 décembre 2026)](https://neurips.cc/virtual/2026/168219)
9. [Debenedetti et al., CaMeL, arXiv 2503.18813 (2025)](https://arxiv.org/abs/2503.18813)
10. [OWASP Top 10 for Agentic Applications (décembre 2025)](https://genai.owasp.org/2025/12/09/owasp-top-10-for-agentic-applications-the-benchmark-for-agentic-security-in-the-age-of-autonomous-ai/)
11. [Norm Hardy, The Confused Deputy (1988)](https://courses.cs.washington.edu/courses/cse551/19wi/readings/confused-deputy.html)
