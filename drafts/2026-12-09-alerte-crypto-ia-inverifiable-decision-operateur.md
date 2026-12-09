## Une serrure défectueuse, et personne ne vous dit laquelle

Imaginez que votre serrurier vous appelle un samedi. Il a trouvé un défaut dans un modèle de serrure très répandu. Peut-être celui de votre porte, peut-être pas : il ne vous dira ni lequel, ni comment on l'ouvre. Pas d'urgence, précise-t-il. Mais il change les siennes avant l'été.

C'est, à peu de chose près, le message que le monde numérique a reçu la première semaine de décembre. En quatre jours, trois textes se sont succédé : un communiqué de trois organismes fédéraux américains le 2 décembre, un soutien signé par huit entreprises de la tech dans la foulée, puis, le samedi 5, une déclaration commune d'Anthropic et d'OpenAI. Sur le fond, des modèles d'IA ont mis au jour des faiblesses dans une partie de la cryptographie qui protège Internet. Point commun des trois textes : aucun ne dit quel algorithme est touché.

Pour un directeur des systèmes d'information, ou pour un opérateur qui fait tourner des milliers de sites (hôtels, enseignes, résidences étudiantes), cette cryptographie est partout. Certificats, tunnels chiffrés, consoles d'administration, authentification des équipements. L'alerte ne se laisse ni vérifier ni écarter. Et les deux laboratoires à l'origine des découvertes viennent d'avancer leur propre migration vers la cryptographie post-quantique (conçue pour résister aux futurs ordinateurs quantiques) au premier semestre 2027.

La bonne question n'est donc pas « est-ce vrai ? ». C'est : que décide-t-on quand on ne peut pas le savoir ?

## Ce qui est établi, ce qui ne l'est pas

Avant de décider, il faut trier. Le tri va vite : le stock d'informations publiques tient sur une page.

Le texte le plus solide est aussi le plus sobre. Le 2 décembre, l'ONCD (le bureau du directeur national de la cybersécurité, à la Maison Blanche), la NSA et la CISA (l'agence fédérale de cybersécurité) écrivent que des entreprises américaines « have disclosed discoveries that impact the security of some cryptography currently in use ». Leur évaluation, menée « in consultation with these technology companies », est que ces avancées « do not present an immediate and widespread threat ». Détail qui en dit long : le texte ne parle pas d'IA, mais de « SI », pour superintelligence.

Trois jours plus tard, Anthropic et OpenAI donnent leur version. En testant des modèles non publiés, leurs chercheurs ont trouvé ces faiblesses séparément. Ce n'est pas un bug qu'un correctif refermerait : « The weaknesses are in the underlying mathematics and have always existed. » Les deux sociétés les ont signalées « promptly » au gouvernement américain, avec lequel elles discutent de « what to disclose and when ».

Elles ajoutent trois précisions. Leurs résultats « do not affect NIST's post-quantum standards », car ces standards (publiés par le NIST, l'institut américain des normes) reposent sur d'autres principes mathématiques. Les faiblesses sont sans rapport avec les papiers d'Anthropic sur les réseaux euclidiens publiés fin novembre. Et sur les méthodes, la porte est fermée : les labos « are not publishing our methods or exact discovery timelines ».

| Affirmation | Qui l'avance | Statut |
|---|---|---|
| Des découvertes affectent « some cryptography currently in use » | ONCD, NSA, CISA (2 déc.) | Attesté par l'État, invérifiable par des tiers |
| Pas de menace immédiate et généralisée | ONCD, NSA, CISA, puis les labos | Évaluation officielle, sans données publiées |
| Standards post-quantiques du NIST non touchés | Anthropic et OpenAI (5 déc.) | Affirmation des labos |
| Algorithmes concernés | Personne | Inconnu |
| Méthodes et calendrier de découverte | Les labos | Délibérément non publiés |
| RSA et courbes elliptiques concernés | Matthew Prince (Cloudflare), sur X | Hypothèse d'un tiers |
| Courbe P-256 « broken » | Rumeur rapportée par Bruce Schneier | Source unique, non confirmée |
| P-256, X25519, Ed25519 affaiblies | Lecture de Filippo Valsorda | Interprétation personnelle |

Les trois dernières lignes méritent un mot, parce que ce sont elles qui ont fait le bruit. Matthew Prince, patron de Cloudflare, a conseillé sur X de supposer que tout ce qui utilise RSA ou la cryptographie à courbes elliptiques pouvait être concerné. Selon TechCrunch, il a ensuite supprimé un message qui disait « There are things worse than that ». La MIT Technology Review rapporte qu'il affirmait avoir été « briefed ».

Bruce Schneier, de son côté, a ajouté une mise à jour à son blog : « I just heard from a reliable source that ECC P-256 was broken ». Il prend soin de rappeler que les cryptographes ne donnent pas au mot « cassé » son sens courant. Quant au cryptographe Filippo Valsorda, cité par Network World, il lit la liste de courbes de l'avis de la NSA comme l'indice que P-256, X25519 et Ed25519 seraient probablement affaiblies, par une attaque classique plutôt que quantique.

Trois voix respectées. Trois lectures. Zéro confirmation. Aucune source primaire ne nomme RSA, ni P-256, ni quoi que ce soit d'autre.

Reste une contradiction apparente. Le même 2 décembre, la NSA publie un avis qui demande d'« immediately accelerate » la transition post-quantique des systèmes de sécurité nationale. Pas de menace immédiate, mais accélérez immédiatement ? La clé tient dans une phrase de l'avis, citée par Associated Press : « Adversaries are already collecting encrypted information to decrypt once the capabilities become available. » Un adversaire peut photocopier aujourd'hui des lettres scellées et attendre d'avoir le coupe-papier. L'urgence ne porte pas sur vos échanges de demain. Elle porte sur ce qui transite déjà et doit rester secret longtemps.

## Qui sait quoi : une divulgation sans CVE

Quand un chercheur trouve une faille dans un routeur, le rituel est rodé depuis des décennies. Il prévient le constructeur, un coordinateur neutre fixe un embargo daté, la faille reçoit un identifiant public (un CVE, pour Common Vulnerabilities and Exposures) et un score de gravité, puis le correctif sort. L'opérateur, en bout de chaîne, reçoit de quoi décider : un numéro, une gravité, une date, un patch.

Cette fois, rien de tout cela. Pas de CVE. Pas de coordinateur neutre. Pas de date de fin d'embargo publique. Pas même la description de l'actif touché. Le canal de divulgation relie trois types d'acteurs : l'État américain, les laboratoires d'IA et une poignée de grandes plateformes.

```mermaid
sequenceDiagram
    participant L as Anthropic et OpenAI
    participant G as Gouvernement US
    participant E as Huit entreprises tech
    participant R as Signaux indirects
    participant O as Opérateur ou DSI
    Note over L: Tests de modèles non publiés
    L->>G: Signalement rapide des faiblesses
    G-->>L: Consultation sur quoi divulguer et quand
    G->>O: 2 déc. Communiqué ONCD, NSA, CISA sans algorithme
    E->>O: 2-3 déc. Soutien aux consignes fédérales sans algorithme
    R->>O: Rumeurs Prince et Schneier, liste de courbes de la NSA
    R->>O: Chrome, fin de confiance P-256 au 15 mars 2027 (lien non confirmé)
    L->>O: 5 déc. Déclaration conjointe, méthodes non publiées
    Note over O: Ni CVE, ni algorithme, ni méthode
```

Côté savoir, la liste est courte. Anthropic et OpenAI, à l'origine des découvertes. Le gouvernement américain, informé et consulté. Matthew Prince, qui dit avoir été briefé. Et les huit signataires du communiqué industriel (Amazon, Anthropic, Apple, Cloudflare, Google, Microsoft, OpenAI, Oracle) ? Leur texte affirme « We strongly support the guidance issued by the U.S. government », sans rien détailler. Leur niveau de connaissance réel est inconnu.

Côté ignorance, la liste est longue : opérateurs télécoms et Wi-Fi, éditeurs de firmware non signataires, cryptographes indépendants, clients finaux. L'Union européenne partagerait les inquiétudes de la NSA, selon AP, sans plus de détail.

Faute d'information, chacun lit des signaux indirects. Selon Network World, l'avis de la NSA demande de signaler à l'inventaire les courbes elliptiques autres que P-384 et P-521. Cloudflare avance son échéance post-quantique de 2029 à 2027, parce que « AI-accelerated research has given us a second reason, and a reason to move faster ».

Puis il y a Chrome. Le 3 décembre, Google annonce qu'à partir du 15 mars 2027, son navigateur ne fera plus confiance aux clés d'autorités de certification en ECDSA P-256 (un algorithme de signature sur courbe elliptique). Attention : le billet de Google ne mentionne pas l'IA. Il justifie la mesure par le risque de collecte immédiate pour déchiffrement ultérieur et par la forge de signatures par un futur ordinateur quantique. Le lien avec les découvertes des labos est une inférence de BleepingComputer, pas un fait établi.

Ce silence n'est pas un incident. C'est un choix de gouvernance assumé. Les labos annoncent restreindre l'accès à leurs résultats, renforcer la sécurité autour de leurs modèles les plus capables, et installer des garde-fous pour que ces modèles n'aident pas à concevoir de nouvelles attaques contre la cryptographie répandue.

![INLINE 1](https://storage.googleapis.com/wifirst-tech-blog.firebasestorage.app/images/alerte-crypto-ia-inverifiable-decision-operateur-inline-1.png)
*L'information circule de haut en bas, et se brouille à chaque étage : ceux qui savent sont peu nombreux, ceux qui doivent décider voient des silhouettes.*

## Le secret est-il légitime ?

La question divise, et les deux camps ont de bons arguments.

Pour le secret d'abord. Publier le détail d'une faiblesse mathématique qu'aucun correctif ne peut refermer, c'est armer quiconque sait lire. La MIT Technology Review, pourtant sévère sur la communication de l'épisode, le concède : « there may be legitimate reasons to withhold certain discoveries from the public ». Et soyons honnêtes : un opérateur n'a pas besoin de la méthode. Il a besoin de deux choses, un niveau de confiance et un délai.

Contre le secret ensuite. Tout repose sur la parole des intéressés. CyberScoop l'écrit sans détour : « main reassurances come from the companies' own statement ». Zeynep Tufekci, chroniqueuse au New York Times, a parlé d'une fausse panique et résumé l'affaire d'une formule, « a maybe of a maybe of a maybe squared », rapportée par TechCrunch. Le cryptographe Vinod Vaikuntanathan (MIT), cité par la MIT Technology Review, ne décolère pas : « I was getting pretty mad at all the panic that people were throwing around without a shred of evidence. »

Il y a aussi un biais qui saute aux yeux. Des sociétés qui vendent des modèles de pointe annoncent que leurs modèles trouvent des failles que personne n'avait vues. Belle démonstration de puissance, invérifiable par construction. L'objection a ses limites : le gouvernement américain a confirmé par écrit l'existence des découvertes, ce qui écarte l'hypothèse du pur coup marketing. Mais cette confirmation est elle-même invérifiable pour un tiers.

Le débat se complique avec ce qui se dit en coulisses, et il faut ici avancer avec des pincettes. Selon le New York Times, la NSA aurait demandé à OpenAI et à Anthropic de suspendre leur recherche cryptographique et de la cantonner à une petite équipe coordonnée avec l'agence. Reuters, sur la foi de deux sources anonymes, évoque des mesures à l'étude : habilitations de sécurité pour des salariés des labos, limitation de la capacité des utilisateurs commerciaux à trouver des failles cryptographiques, droit de « first look » de l'agence sur les découvertes majeures. Google aurait suspendu ses travaux en novembre, Anthropic serait en attente depuis octobre. Rien de tout cela n'est confirmé officiellement, et Reuters ne sait pas si ces mesures deviendraient des obligations.

L'ironie n'échappera à personne. Dans leur déclaration, les labos reprennent une phrase de la cryptographe Shafi Goldwasser : « slowing legitimate research will not prevent adversaries from making similar discoveries ». Dans une tribune publiée par Fortune, Goldwasser distingue la prudence dans la divulgation du ralentissement de la recherche elle-même (en précisant être cofondatrice de Duality Technologies, une société de chiffrement).

Le technologue Christopher Soghoian, cité par Reuters, ferme la boucle par l'autre bout : « There is no way to maintain a monopoly over math. » Sur ce point, partisans et critiques du secret convergent. Et c'est l'information la plus utile de la semaine pour un opérateur : la fenêtre de secret est finie. Quelqu'un d'autre, ailleurs, refera la découverte. Nous disposons d'un délai dont personne ne connaît la durée.

Nous avons déjà décortiqué [la course entre correctif public, exploit et embargo](https://wifirst-tech-blog.web.app/post?slug=correctif-public-exploit-embargo-cadence-patch). Ici, le problème est inversé : ni correctif, ni embargo daté, et une découverte que d'autres finiront par refaire, bienveillants ou non.

## Décider sans savoir : trois scénarios, des actions sans regret

Un pilote qui entre dans un nuage ne cherche pas à deviner ce qu'il y a dedans. Il passe aux instruments, sait à quelles indications il se fie, et a décidé d'avance à quelle altitude il remonte. Face à une alerte invérifiable, le réflexe doit être le même. On remplace la question « est-ce vrai ? » par deux autres. Quelles décisions tiennent dans tous les scénarios ? Et quel signal public me fera changer de scénario ?

Trois scénarios suffisent pour couvrir l'éventail :

- **S1, le pétard mouillé** : rien d'exploitable en pratique avant des années. C'est la thèse du « maybe squared ».
- **S2, l'affaiblissement** : une famille de primitives classiques (les briques de base, signature ou échange de clés) perd une partie de sa marge de sécurité. L'attaque reste coûteuse, mais elle progresse.
- **S3, la cassure** : une primitive répandue devient attaquable en pratique, et un acteur hostile le sait avant le public.

```mermaid
flowchart TD
    A["Alerte attestée par l'État, non vérifiable"] --> B{"Trois scénarios"}
    B --> S1["S1 : rien d'exploitable en pratique"]
    B --> S2["S2 : une famille de primitives classiques affaiblie"]
    B --> S3["S3 : cassure pratique d'une primitive"]
    S1 --> NR["Actions sans regret : durée de vie des secrets, agilité contractuelle, propriétaire nommé, échéance Chrome"]
    S2 --> NR
    S3 --> NR
    S2 --> C1["Conditionnel : gel des nouvelles clés longues sur la famille visée"]
    S3 --> C2["Conditionnel : mode incident, rotation et remplacement accéléré"]
    T["Déclencheurs publics : texte officiel nommant un algorithme, politique navigateur, méthodes publiées, redécouverte académique"] -.->|"bascule de scénario"| B
    style NR fill:#1f4d2b,stroke:#2ecc71,stroke-width:2px,color:#fff
    style C1 fill:#4d3b1f,stroke:#f39c12,stroke-width:2px,color:#fff
    style C2 fill:#4a2b2b,stroke:#cc0000,stroke-width:2px,color:#fff
    style T fill:#2b3a42,stroke:#00a8cc,stroke-width:2px,color:#fff
```

Les actions sans regret sont celles que vous ne regretterez dans aucun des trois cas. J'en retiens quatre.

1. **Classer les données par durée de vie de leur confidentialité.** La session Wi-Fi d'un client d'hôtel n'intéresse plus personne au bout de quelques heures. Le dossier d'un patient ou les données d'un client public doivent rester secrets pendant des années. Le risque de collecte immédiate pour déchiffrement ultérieur est proportionnel à cette durée, pas au volume médiatique de l'alerte.
2. **Exiger l'agilité cryptographique par écrit.** Pouvoir changer d'algorithme par une mise à jour logicielle, sans remplacer le matériel, est la seule assurance qui vaille quel que soit l'algorithme désigné demain. Nous en avons parlé à propos [du Quantum Act et des achats publics](https://wifirst-tech-blog.web.app/post?slug=quantum-act-article-21-crypto-agilite-achats-publics).
3. **Nommer un propriétaire de la décision.** Une personne, pas un comité, avec une liste de déclencheurs et un délai de réaction fixé d'avance.
4. **Traiter l'échéance de Chrome comme un fait.** Quelle que soit sa cause réelle, la date du 15 mars 2027 est publique. Elle ne dépend d'aucune rumeur.

Les actions conditionnelles, elles, n'attendent que le changement de scénario. En S2 : geler l'émission de nouvelles clés longues sur la famille visée, raccourcir les durées de validité, traiter en priorité les équipements exposés sur Internet. En S3 : mode incident, rotation des clés, remplacement accéléré, communication aux clients.

Les lancer aujourd'hui, sans savoir quoi migrer, reviendrait à brûler du budget sur une cible inconnue. C'est l'objection classique selon laquelle agir sans savoir coûte cher. Elle est juste, et c'est précisément pour cela qu'on sépare les deux colonnes.

Restent les déclencheurs. Ils doivent être publics, observables, et ne pas dépendre d'un briefing auquel vous n'aurez jamais accès :

- un texte officiel (NIST, NSA, CISA ou agence européenne) qui nomme un algorithme ou une famille ;
- un éditeur de navigateur ou de système qui modifie sa politique de confiance en citant explicitement ces découvertes ;
- la publication, par les labos, de leurs méthodes ou de leur calendrier ;
- une redécouverte indépendante publiée par des chercheurs académiques ;
- un CVE ou un avis fournisseur qui s'y réfère.

![INLINE 2](https://storage.googleapis.com/wifirst-tech-blog.firebasestorage.app/images/alerte-crypto-ia-inverifiable-decision-operateur-inline-2.png)
*Trois chemins, un même tronc : les actions sans regret partent toutes du même endroit, seules les branches conditionnelles attendent un signal public.*

## Le registre de risques gagne une ligne inédite

Les registres de risques classiques croisent une probabilité et un impact. Ce cas les met en échec. La probabilité est inconnaissable par construction, et l'État se borne à dire que la menace n'est ni immédiate ni généralisée. Il faut une catégorie nouvelle : le risque dont l'existence est attestée par une autorité, mais dont la nature reste inconnue.

Pour la coter, trois axes valent mieux que la grille habituelle. La durée d'exposition des données concernées. La réversibilité : peut-on changer d'algorithme sans changer de matériel ? Et le délai de réaction entre un déclencheur et l'action. Un hôtel, une enseigne ou une résidence étudiante n'ont pas le profil d'un établissement de santé ou d'un client public. La même alerte n'appelle pas la même cote.

Côté contrats, quatre clauses deviennent indispensables avec les fournisseurs critiques (équipementiers, éditeurs, clouds) :

- **notification** : si le fournisseur apprend par un canal non public qu'un algorithme qu'il embarque est en cause, il s'engage à vous en notifier les conséquences opérationnelles, sans forcément le détail technique ;
- **délai** : un engagement chiffré entre la désignation publique d'un algorithme et la disponibilité d'une alternative ;
- **plan de remplacement** : la liste des algorithmes de repli déjà supportés ;
- **droit de sortie** : si l'agilité promise ne se matérialise pas dans le délai.

Gardez en tête que certains de vos fournisseurs se trouvent peut-être du bon côté de l'asymétrie. Vous ne le saurez pas. C'est exactement ce que la clause de notification doit compenser.

Dernière ligne, et pas la moindre : le reporting. Le cabinet d'avocats Foley note qu'aux États-Unis, le communiqué fédéral pourrait servir de référence de « reasonable security » pour les régulateurs, les assureurs et les contreparties. Il recommande d'intégrer le scénario d'un chiffrement compromis à la réponse à incident, à la cyber-assurance, aux clauses fournisseurs et à l'information du conseil. Le contexte juridique européen est différent. Mais je parie que la question viendra d'un assureur avant de venir d'un régulateur : qu'avez-vous fait après décembre 2026 ? Mieux vaut alors une ligne datée au registre et une décision tracée en comité de direction.

### Deux vérifications possibles dès cette semaine

Tout n'est pas invérifiable. Deux contrôles se font en quelques jours, sans se lancer dans un chantier d'inventaire complet.

D'abord, les chaînes de certificats publics : portails captifs, extranets, consoles exposées. Lesquelles passent par une autorité de certification dont la clé est en ECDSA P-256 ? Selon Help Net Security, Chrome affichera à partir du 15 mars 2027 une page d'erreur plein écran pour ces sites. Quand on sert des milliers de sites, un portail captif bloqué un lundi matin n'est pas un incident cryptographique. C'est un incident commercial.

Ensuite, les engagements écrits. Demandez à chaque fournisseur critique une réponse datée à deux questions. Quels algorithmes votre produit peut-il remplacer par simple mise à jour ? Et sous quel délai, si une autorité en désigne un demain ? Les réponses évasives sont elles-mêmes une information.

![INLINE 3](https://storage.googleapis.com/wifirst-tech-blog.firebasestorage.app/images/alerte-crypto-ia-inverifiable-decision-operateur-inline-3.png)
*Entre le couloir d'hôtel et la baie serveurs, une paroi de verre : la confiance du client tient à une cryptographie que personne, cette semaine, ne peut auditer.*

## Verdict : cesser de demander si c'est vrai

Remettons les choses à leur place. Aucune autorité ne reconnaît de menace immédiate et généralisée. Aucune preuve publique ne montre que RSA ou les courbes elliptiques sont cassés. Un porte-parole du gouvernement britannique, cité par AP, l'a dit simplement : « this isn't an attack. No data has been compromised. » Ceux qui vendent la fin du chiffrement vendent du vent.

Mais ceux qui haussent les épaules se trompent aussi. Le gouvernement américain a écrit noir sur blanc que des découvertes affectent une partie de la cryptographie en usage. Anthropic et OpenAI ont avancé leur propre migration au premier semestre 2027, Cloudflare la sienne de 2029 à 2027. Quand ceux qui savent accélèrent, ceux qui ne savent pas n'ont pas le luxe d'attendre la preuve.

Ma position tient en trois points.

La méthode prime sur le calendrier. Un opérateur qui sait ce qui tient dans tous les scénarios, et qui a écrit ses déclencheurs, n'a pas besoin de connaître l'algorithme visé pour être prêt.

Le secret, je l'accepte. L'absence de canal, non. La divulgation coordonnée a mis des décennies à inventer ses rites : identifiant public, embargo daté, coordinateur neutre. Cette affaire les contourne entièrement, et la MIT Technology Review a raison d'y voir une répétition générale. Il faudra un équivalent du CVE pour l'incertitude : un identifiant public, un niveau de confiance, un horizon, même sans un mot sur la méthode. Les modèles d'IA trouveront d'autres failles. La prochaine fois, le reste de l'écosystème ne peut pas apprendre la nouvelle par un message supprimé sur X.

Le temps, enfin, joue dans les deux sens. Personne n'a le monopole des mathématiques : la fenêtre de secret se refermera, par une fuite ou par une redécouverte. Ce jour-là, la question ne sera plus de savoir si le serrurier disait vrai. Ce sera de savoir si vos serrures se changent en un week-end.

---

_Vues personnelles, pas position Wifirst._

## Sources

1. Anthropic et OpenAI, déclaration conjointe sur la cryptographie (5 décembre 2026) — [anthropic.com](https://www.anthropic.com/news/joint-statement-cryptography) ; [openai.com](https://openai.com/index/joint-statement-recent-advances-cryptography/)
2. ONCD, NSA, CISA, *Joint Statement on Recent Advances in Cryptographic and Cybersecurity Capabilities* (2 décembre 2026) — [PDF Maison Blanche](https://www.whitehouse.gov/wp-content/uploads/2026/12/Encryption-Statement.pdf) ; [page CISA](https://www.cisa.gov/news-events/news/joint-statement-recent-advances-cryptographic-and-cybersecurity-capabilities)
3. [Communiqué des huit entreprises sur la cryptographie post-quantique, blog Google (3 décembre 2026)](https://blog.google/innovation-and-ai/technology/safety-security/post-quantum-cryptography-statement/)
4. [Cloudflare, Project Quantum Leap (3 décembre 2026)](https://blog.cloudflare.com/project-quantum-leap/)
5. [AP via NY1, Tech companies back US call to upgrade encryption systems (3 décembre 2026)](https://ny1.com/nyc/all-boroughs/ap-top-news/2026/12/03/tech-companies-back-us-call-to-upgrade-encryption-systems-as-cybersecurity-fears-mount)
6. [TechCrunch, OpenAI and Anthropic say newfound cryptography vulnerabilities aren't an immediate threat (5 décembre 2026)](https://techcrunch.com/2026/12/05/openai-and-anthropic-say-newfound-cryptography-vulnerabilities-arent-an-immediate-threat/)
7. [Fortune, Jason Ma (5 décembre 2026)](https://fortune.com/2026/12/05/anthropic-openai-post-quantum-cryptography-security-2027-nsa-cryptographic-research/)
8. [Fortune, tribune de Shafi Goldwasser (4 décembre 2026)](https://fortune.com/2026/12/04/ai-quantum-computing-cryptography-goldwasser-anthropic-lattice/)
9. [CyberScoop, Derek B. Johnson (6 décembre 2026)](https://cyberscoop.com/anthropic-openai-cryptography-weaknesses-post-quantum-migration/)
10. [BleepingComputer, Anthropic, OpenAI confirm flaws in cryptography securing the internet (5 décembre 2026)](https://www.bleepingcomputer.com/news/security/anthropic-openai-confirm-flaws-in-cryptography-securing-the-internet/)
11. [Network World, NSA urges immediate post-quantum shift (décembre 2026)](https://www.networkworld.com/article/4256431/nsa-urges-immediate-post-quantum-shift-after-ai-labs-report-cryptography-breakthroughs-2.html)
12. [Bruce Schneier, NSA Urging Rapid Transition to Post-Quantum Cryptography (3 décembre 2026)](https://www.schneier.com/blog/archives/2026/12/nsa-urging-transition-to-post-quantum-cryptography.html)
13. [Help Net Security, Google Chrome CA trust changes (4 décembre 2026)](https://helpnetsecurity.com/2026/12/04/google-chrome-ca-trust-changes)
14. [Reuters via Korea JoongAng Daily, NSA weighs curbs on AI codebreaking (7 décembre 2026)](https://www.koreajoongangdaily.com/business/nsa-weighs-curbs-on-ai-codebreaking/13009515)
15. [MIT Technology Review, AI's cryptography scare exposed a communication problem that isn't going away (7 décembre 2026)](http://www.technologyreview.com/2026/12/07/1151431/ais-cryptography-scare-exposed-a-communication-problem-that-isnt-going-away)
16. [Foley, What the new federal joint statement on AI-driven cryptographic advances means for your business (3 décembre 2026)](https://www.foley.com/insights/publications/2026/12/what-the-new-federal-joint-statement-on-ai-driven-cryptographic-advances-means-for-your-business/)
