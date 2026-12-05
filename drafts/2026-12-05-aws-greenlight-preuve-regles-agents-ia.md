## Le jour où AWS a promis de prouver ses agents

Un agent IA qui se trompe dans une conversation produit une phrase fausse. Un agent IA qui se trompe dans un centre de supervision réseau redémarre le mauvais contrôleur, un samedi soir, dans un hôtel complet. Toute la distance entre l'IA qui parle et l'IA qui agit tient dans ces deux phrases.

C'est précisément ce terrain qu'Amazon Web Services a choisi le 1er décembre, à Las Vegas, en dévoilant Greenlight. Le service, encore en préversion, promet de garder les agents « dans les limites et sur la tâche » grâce à des preuves mathématiques plutôt qu'à de bonnes intentions statistiques. La cible est claire : les DSI, les équipes cloud, les opérateurs qui gèrent des centaines de sites et hésitent encore à confier des actions réelles à un agent. Changer une configuration. Redémarrer un équipement. Engager une dépense. Après les premiers pilotes, la question n'est plus « l'agent est-il intelligent ? » mais « qu'est-ce qui l'empêche de faire une bêtise ? ».

Nous avons déjà parlé ici de la dette des harnais d'agents et des limites du bouton d'arrêt d'urgence. Greenlight joue un autre registre : la prévention déterministe, en amont. Il sort les règles du modèle, et c'est une bonne idée. Mais une preuve ne vaut que ce que vaut la spécification qu'on lui donne. Et de cette spécification, ce n'est pas AWS qui répond. C'est vous.

## Un portique à la sortie plutôt qu'un sermon au modèle

Jusqu'ici, la sécurité d'un agent reposait surtout sur le modèle lui-même. Un prompt système soigné, quelques garde-fous dans le code, et l'espoir que le grand modèle de langage (LLM) respecte la consigne. C'est demander au conducteur de souffler lui-même dans l'éthylotest et de vous lire le résultat. Greenlight change de logique : il installe un portique à la sortie, que l'agent ne voit pas et ne peut pas débrancher.

Selon l'annonce d'Amazon [1], les organisations écrivent leurs règles en langage naturel ; Greenlight les traduit en représentation mathématique, puis en règles déterministes. Ces règles tournent dans un moteur d'application placé hors du harnais de l'agent, c'est-à-dire hors du code qui l'orchestre. L'agent ne peut ni les lire ni les modifier. Marc Brooker, ingénieur émérite chez AWS, résume la mécanique au Register [4] : « The actual enforcement happens at a tool call. » Le point de contrôle, c'est l'appel d'outil, le moment précis où l'agent appuie sur un vrai bouton.

Deux points d'application sont proposés [3]. D'un côté, Amazon Bedrock AgentCore Gateway, la passerelle managée d'AWS qui intercepte chaque appel. De l'autre, Strands Box, un bac à sable open source publié en octobre [9]. Les deux ne se comportent pas exactement de la même façon. On y reviendra : le diable s'y cache.

Le langage des règles s'appelle Dogwood. Il étend Cedar, le langage de politiques d'autorisation d'AWS, avec ce qui manquait aux agents : la mémoire. Des conditions temporelles comme `formerly` ou `count_within` permettent d'écrire « un agent qui a lu des données clients confidentielles ne peut plus sortir sur Internet » [4][10]. Le refus reste la règle par défaut, et une interdiction l'emporte toujours sur une autorisation.

Autour, l'écosystème s'aligne, sur le papier. Datadog branche sa passerelle IA pour appliquer des plafonds de dépense cumulée, ServiceNow promet de repérer les lacunes de règles, Salesforce de vérifier que ses agents respectent les règles métier [1]. Delta et LoanLogics « prévoient » d'utiliser Greenlight, Paylocity « explore ». Aucun déploiement en production n'est annoncé. Aucun chiffre public non plus sur la précision, la latence, le taux de faux refus ou le prix.

Shawn Bice, vice-président des services IA d'AWS, a eu l'honnêteté de le dire à Fortune [7] : « There is no silver bullet in anything that I'm saying right now. » Dans son cadre « trust in depth », Greenlight ne couvre qu'une couche, celle des limites, à côté de l'identité, du périmètre et de la supervision.

Sur l'architecture, AWS a raison, et je le dis sans réserve. Sortir le contrôle du modèle, c'est ce que les réseaux ont fait il y a longtemps en cessant de demander aux postes clients de filtrer leur propre trafic. On a mis le pare-feu ailleurs. Mais tout ingénieur réseau sait qu'un pare-feu applique exactement la règle qu'on lui a donnée. Y compris la mauvaise.

## Rédacteur, prouveur, approbateur : qui tient quel stylo

Le parcours décrit sur la page produit [3] tient en quatre étapes. Il mérite d'être lu lentement.

1. **Départ en refus total.** Greenlight recommande des sources de règles : procédures, standards de sécurité, graphes issus d'AWS Context, appels d'outils passés. C'est vous qui choisissez lesquelles il utilise.
2. **Un LLM rédige les règles.** Le moteur de raisonnement automatisé analyse ensuite outils, permissions et chemins réseau, puis signale les conflits. Avant validation, Greenlight montre les scénarios et appels enregistrés qui seraient bloqués.
3. **Les règles approuvées sont déployées** sur AgentCore Gateway ou Strands Box. Rien n'est appliqué sans votre accord.
4. **La boucle continue.** Vous renvoyez de nouvelles traces d'exécution, Greenlight propose des règles mises à jour, vous comparez, vous approuvez.

```mermaid
flowchart LR
  subgraph SRC["Sources choisies par l'opérateur"]
    A["Procédures et runbooks NOC"]
    B["Standards sécurité et FinOps"]
    C["Graphes AWS Context"]
    D["Traces d'agents passées"]
  end
  subgraph AWSZ["Greenlight (côté AWS)"]
    E["LLM : rédige les règles"]
    F["Prouveur : conflits, lacunes, atteignabilité"]
  end
  G{{"Humain : résout les conflits et approuve"}}
  subgraph RUN["Application hors harnais"]
    H["AgentCore Gateway ou Strands Box"]
    I["Agent NOC / FinOps"]
  end
  J[("Outils : contrôleur WiFi, API cloud")]
  A --> E
  B --> E
  C --> E
  D --> E
  E --> F --> G --> H
  I -->|"appel d'outil"| H
  H -->|"autorise ou bloque"| J
  I -.->|"HTTP brut, texte libre, accès réseau direct"| J
  H -->|"nouvelles traces"| E
  style G fill:#4a2b2b,stroke:#cc0000,stroke-width:2px,color:#fff
  style H fill:#2b3a42,stroke:#00a8cc,stroke-width:2px,color:#fff
```
*Cycle de vie d'une règle : le bloc rouge est le seul point où la responsabilité humaine s'exerce ; la flèche pointillée signale les chemins d'action qui échappent au contrôle.*

Trois acteurs, donc. Un LLM rédige. Un prouveur vérifie. Un humain approuve. Et la preuve porte uniquement sur le jeu de règles approuvé, pas sur l'intention qui l'a précédé.

Relisez la formule de Shawn Bice [7] : « So we know LLMs are probabilistic. Automated reasoning is deterministic. » C'est exact, mais incomplet. Dans Greenlight, le probabiliste n'a pas disparu, il est remonté d'un étage. Le LLM ne décide plus de l'action ; il rédige la loi qui encadrera l'action. Le déterminisme commence après l'approbation humaine, jamais avant.

AWS affirme que l'on peut créer ses règles « en quelques heures, voire quelques minutes », sans expertise en raisonnement automatisé [1]. C'est l'argument commercial. C'est aussi le problème.

Chez Amazon même, Marvin Theimer reconnaît que la preuve ne couvre que les règles écrites par l'entreprise, lesquelles peuvent ne pas refléter toute son intention (propos rapportés par Fast Company et GeekWire, relayés par TheOutpost.ai [11]). André Platzer, chercheur en méthodes formelles à Karlsruhe, est plus sec. « There's no formal way to go from the informal to the formal », a-t-il déclaré à IEEE Spectrum (citation relayée par la même source [11]). La recherche académique fait le même constat : générer des spécifications formelles à partir du langage naturel reste le défi central [12]. Ni l'annonce ni la presse ne décrivent comment Greenlight contrôle l'exactitude de cette traduction.

Le quatrième temps du parcours est le plus sensible. AWS affirme qu'à mesure que Greenlight écrit plus de règles, l'agent escalade moins et gagne en autonomie [1], sans avancer le moindre chiffre. Traduisez : chaque proposition approuvée est un cran d'autonomie supplémentaire. Au centième diff de règles proposé un vendredi à 18 h, qui le relit vraiment ? Le vrai risque de ce modèle, c'est la fatigue d'approbation. Pas le prouveur.

![Chaîne rédaction, preuve et approbation humaine des règles d'agent](https://storage.googleapis.com/wifirst-tech-blog.firebasestorage.app/images/aws-greenlight-preuve-regles-agents-ia-inline-1.png)
*Un LLM rédige, un prouveur vérifie, un humain approuve : la preuve ne porte que sur ce qui sort de la troisième station.*

## « Verified » ne veut pas dire « juste »

Cami Novelli-Killeen, qui dirige l'IA neurosymbolique chez AWS, parle de définir une « enveloppe de sécurité » autour de l'agent [4]. L'image est bonne. Une enveloppe a exactement la forme qu'on lui donne.

Prenons-en une autre. La preuve formelle fonctionne comme un contrôle technique impitoyable : elle certifie que la voiture est conforme au cahier des charges, boulon par boulon. Si le cahier des charges a oublié les freins, le certificat sera impeccable. Et la voiture n'aura pas de freins.

eWeek [6] en donne une version très concrète. Une équipe écrit : « tout remboursement de plus de 200 USD nécessite une approbation ». Le moteur bloque bien un remboursement de 201 USD. Reste le cas de deux remboursements de 150 USD sur la même commande, que la règle telle qu'écrite ne vise pas. Le prouveur n'a rien raté : il a prouvé ce qu'on lui a demandé. Dogwood offre l'outil pour couvrir le fractionnement (`sum_within`). Encore faut-il qu'un humain pense à l'écrire.

Ensuite, la preuve elle-même n'est pas binaire. La documentation [2] distingue six verdicts : *Verified*, *Verified, assuming*, *Verified, not replayed*, *Holds only for these spellings*, *Not verified* et *Inconclusive*. Ce dernier ne signifie ni réussite ni échec : le délai d'analyse a expiré, ou une politique sort de la portée de l'analyseur.

Les conditions temporelles sont justement un terrain délicat. En août, InfoQ [10] relevait que les outils de raisonnement automatisé de Cedar ne les prenaient pas en charge. AWS décrit aujourd'hui un analyseur dédié à Dogwood ; ses limites exactes restent à documenter.

```mermaid
flowchart TD
  Q["Question posée à l'analyseur"] --> R{"Verdict"}
  R -->|"Verified"| V1["Vrai pour toute séquence d'appels autorisée par les politiques"]
  R -->|"Verified, assuming"| V2["Vrai si l'appel précédent a fait ce qu'il devait (hypothèse nommée)"]
  R -->|"Holds only for these spellings"| V3["Vrai pour les écritures testées, non rapporté comme vérifié"]
  R -->|"Not verified"| V4["Trace fournie, qui peut être impossible en pratique"]
  R -->|"Inconclusive"| V5["Ni réussite ni échec : délai dépassé ou politique hors de portée"]
  V2 --> H1{{"Décision humaine : accepter l'hypothèse ou réécrire la règle ?"}}
  V3 --> H1
  V4 --> H1
  V5 --> H1
  style V1 fill:#2a503a,stroke:#33cc33,stroke-width:2px,color:#fff
  style H1 fill:#4a2b2b,stroke:#cc0000,stroke-width:2px,color:#fff
```
*Cinq des six verdicts de l'analyseur (« Verified, not replayed » omis pour la lisibilité) : dès qu'on quitte le « Verified » pur, la décision revient à un humain.*

L'analyseur travaille enfin avec des hypothèses que la documentation énonce noir sur blanc. Il ne sait pas ce que l'agent enverra, qui sont les utilisateurs, ce que renvoie réellement un outil, ni quels contrôles existent en dehors des politiques. Une trace « Not verified » montre que les politiques n'empêchent pas une séquence, pas qu'elle se produira.

L'annonce parle d'une preuve mathématique ne laissant « aucune chance de mauvaise interprétation » [1]. C'est une affirmation de vendeur, sans test indépendant publié à ce jour. La documentation, elle, est d'une honnêteté remarquable. Lisez la documentation.

## Les angles morts, traduits en langage de NOC

Transposons sur un cas que tout opérateur multi-sites reconnaîtra. Les exemples qui suivent sont illustratifs : ce ne sont pas des déploiements Wifirst, et Greenlight n'est qu'en préversion.

Imaginez un agent de NOC (centre d'opérations réseau) chargé de pousser des configurations sur un parc d'hôtels, de magasins et de résidences étudiantes. Trois règles viennent naturellement. Pas plus de 20 sites reconfigurés par heure. Pas de redémarrage de contrôleur WiFi sur un site hôtelier en plage d'occupation. Un agent qui a lu des journaux du portail invité perd tout accès Internet sortant, sur le modèle de l'exemple cité par le Register. Confrontons-les à la page « Limitations » de la documentation [2].

**La mémoire qui flanche.** Sur Strands Box, l'historique des appels est sauvegardé par lots, environ une fois par seconde. En cas de crash ou d'arrêt, les derniers appels sont perdus. Une politique qui dépend de l'historique, typiquement une limite de nombre d'appels, peut alors laisser passer un appel de trop. Votre plafond de 20 sites devient 21, au pire moment. Acceptable pour une règle de confort, pas pour une règle de sûreté.

**Les centimes qui débordent.** Sur une gateway AgentCore, les montants sont arrondis à quatre décimales : une limite « > 500.0 » laisse passer 500.00004. Strands Box, lui, lit des flottants 64 bits sans arrondi. Même règle, deux comportements selon le point d'application. La documentation recommande d'écrire « 500.0 ou plus », ou de manipuler des entiers en centimes.

Autre seuil à connaître : au-delà de 92 233,7204 pour Strands Box et de 274 877 906 944 pour une réponse d'outil sur gateway, une limite n'est plus rapportée comme vérifiée. Pour un agent FinOps (pilotage des coûts cloud), ce n'est pas un détail.

**Le réseau à moitié vu.** Le Network Access Analyzer, qui sert à Greenlight pour contrôler les chemins réseau, ne traite que TCP et UDP en IPv4, avec au plus 10 000 résultats. Pour un opérateur dont les réseaux invités passent en IPv6, l'angle mort se voit d'ici.

**Ce qui ne passe pas par un outil.** Le contrôle porte sur les appels d'outils. Unite.ai [8] relève que les requêtes HTTP brutes, les actions en texte libre (une requête SQL, une ligne de commande) et un environnement d'exécution disposant d'un accès réseau direct peuvent échapper à la gateway. « L'agent ne peut ni voir ni modifier les règles » reste vrai. Mais il peut parfois passer par une autre porte. Pour un agent de NOC à qui l'on aurait laissé un accès SSH aux équipements, la question n'a rien de théorique.

![Périmètre de la preuve Greenlight et chemins qui le contournent](https://storage.googleapis.com/wifirst-tech-blog.firebasestorage.app/images/aws-greenlight-preuve-regles-agents-ia-inline-2.png)
*Le portique contrôle les appels d'outils ; les chemins qui le contournent (HTTP brut, texte libre, accès réseau direct) restent hors du périmètre prouvé.*

**Un agent à la fois.** Le multi-agents n'est pas pris en charge : il figure sur la feuille de route [1][4]. Or un NOC agentique sérieux en aligne plusieurs, un qui diagnostique, un qui propose, un qui exécute. Si l'agent A lit les journaux sensibles et que l'agent B sort sur Internet, aucune règle `formerly` ne relie les deux. La composition d'agents reste hors du périmètre de la preuve.

## Gouverner les règles comme une base de règles firewall

Tout ingénieur réseau a hérité un jour d'un pare-feu de 4 000 lignes. Des règles sans auteur connu, un « permit any » ajouté en urgence et jamais retiré, des objets baptisés « test-temp-NE-PAS-SUPPRIMER ». Personne n'a jamais accusé le pare-feu : il appliquait les règles à la lettre. C'est exactement ce qui attend les règles d'agents si on les traite comme un paramétrage produit plutôt que comme un actif.

Avec Greenlight, la règle devient le code le plus critique de votre système d'information agentique, et c'est un LLM qui en écrit le premier jet. La discipline à appliquer existe déjà. Nous la pratiquons sur nos listes de contrôle d'accès depuis des années.

- **Un propriétaire nommé** par famille de règles. Pas « l'équipe IA » : une personne.
- **Une revue à quatre yeux** pour toute approbation, propositions post-déploiement comprises. La page produit ne dit pas si des rôles distincts de rédacteur et de relecteur sont exigés [3]. Organisez-le vous-même.
- **Un versionnage dans votre dépôt**, hors de la console. Une politique Dogwood est du texte : elle se compare et se relit comme du code.
- **Le mode observation d'abord.** Sur AgentCore Gateway, l'approbation n'active pas à elle seule le blocage ; un mode « log-only » permet d'observer avant d'interdire [8]. Strands Box n'a pas ce mode. Le choix du point d'application est donc aussi un choix de méthode.
- **Des tests de non-régression sur traces réelles**, avec un suivi maison du taux de faux refus et de la latence, puisque personne ne les publie.
- **Un découpage modulaire.** La préversion simule au plus 40 politiques à la fois, vérifie doublons et propriétés sur 200 au maximum, et plafonne chaque politique à 10 000 caractères [2]. LoanLogics évoque des « milliers de politiques » par prêt [1] : pas forcément contradictoire, mais c'est un écart qu'un pilote devra mesurer.
- **Une revue périodique et des critères de sortie.** Dogwood étant sous licence Apache 2.0, vos règles sont portables. Mais AWS n'accepte pas encore de contributions externes au langage [10], et l'application tourne chez AWS. Portabilité du texte, oui. Maîtrise de la feuille de route, non.

![Opérateur multi-sites gouvernant les règles de ses agents IA](https://storage.googleapis.com/wifirst-tech-blog.firebasestorage.app/images/aws-greenlight-preuve-regles-agents-ia-inline-3.png)
*Sur un parc multi-sites, chaque règle d'agent devient un actif à part entière : un propriétaire, une version, une date de revue.*

Avant tout pilote, cinq questions à poser à AWS, et à vous-même :

1. Quelles voies d'action de nos agents échappent aux appels d'outils, et comment les fermons-nous ?
2. Que deviennent nos règles à mémoire si l'historique est perdu ?
3. Quel taux de faux refus et quelle latence mesurons-nous sur nos propres traces ?
4. Qui approuve, avec quelle délégation, et qui relit les propositions de la boucle ?
5. Comment sortons-nous, règles et historique compris, si le service ne nous convient plus ?

## Prouvé, mais par rapport à quoi ?

Greenlight est la proposition la plus sérieuse que j'aie vue cette année pour encadrer des agents qui agissent. Je la testerais, en mode observation, sur un périmètre FinOps avant de l'approcher d'un équipement réseau. L'architecture est juste : contrôle hors du modèle, refus par défaut, langage temporel ouvert. AWS a même publié une page de limitations précise et chiffrée, ce que beaucoup de vendeurs n'osent pas faire.

Mais le vocabulaire de la « preuve mathématique » fait un travail marketing dangereux. Il déplace le risque sans le supprimer. Le risque quitte le modèle pour s'installer dans la spécification : rédigée par un LLM, approuvée par un humain pressé, enrichie chaque semaine par une boucle qui pousse vers plus d'autonomie.

La bonne question n'est donc pas « est-ce prouvé ? ». C'est : prouvé par rapport à quelle spécification, rédigée par qui, approuvée par qui, et réexaminée quand ? Ceux qui répondront à ces quatre questions avec des noms et des dates tireront de Greenlight ce qu'il promet. Les autres auront un certificat impeccable. Et une voiture sans freins.

---

_Vues personnelles, pas position Wifirst._

## Sources

1. [Amazon News — AWS Greenlight : automated reasoning for AI agents](https://aboutamazon.com/news/aws/aws-greenlight-automated-reasoning-ai-agents) — 2026-12-01
2. [AWS Docs — Limitations of AWS Greenlight for Agents](https://docs.aws.amazon.com/greenlight/latest/userguide/limitations.html) — consultée le 2026-12-05
3. [AWS — page produit Greenlight](https://aws.amazon.com/greenlight/) — consultée le 2026-12-05
4. [The Register — AWS Greenlight](https://www.theregister.com/a/5313531) — 2026-12-01
5. [The Next Web — AWS Greenlight](https://thenextweb.com/news/aws-greenlight-automated-reasoning-ai-agents) — 2026-12-01
6. [eWeek — re:Invent 2026 keynote](https://www.eweek.com/news/aws-reinvent-2026-keynote-ai/) — 2026-12-01
7. [Fortune — Shawn Bice et AWS Greenlight](https://fortune.com/2026/12/01/aws-greenlight-automated-reasoning-ai-agents-shawn-bice-doctor-strange/) — 2026-12-01
8. [Unite.ai — analyse de Greenlight](https://www.unite.ai/?p=543070) — 2026-12-01
9. [AI Weekly — AWS previews Greenlight](https://aiweekly.co/alerts/aws-previews-greenlight-uses-automated-reasoning-and-lean-proofs-to) — 2026-12-01, mis à jour le 2026-12-02
10. [InfoQ — AWS Dogwood agent policy language](https://infoq.com/news/2026/08/aws-dogwood-agent-policy) — 2026-08-16
11. [TheOutpost.ai — AWS says math can make AI agents trustworthy, experts see the catch](https://theoutpost.ai/news-story/aws-says-math-can-make-ai-agents-trustworthy-experts-see-the-catch-34366/) — 2026-12-01 (agrégat citant IEEE Spectrum, Fast Company, GeekWire)
12. [arXiv 2507.14330 — Beg, O'Donoghue, Monahan](https://arxiv.org/abs/2507.14330) — 2025-07-18, v3 2025-08-28
