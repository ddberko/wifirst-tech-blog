## Un week-end de rumeur, un lundi de mathématiques

Pendant plusieurs jours, fin novembre, des équipes sécurité ont vécu avec une rumeur qui ressemblait à une fin du monde numérique. Le chiffrement RSA-2048, celui qui protège encore une large part des échanges sur Internet, serait tombé. Elon Musk a relayé. Reuters annonçait une communication imminente sur la cryptographie post-quantique. L'agence fédérale allemande de cybersécurité a fait savoir qu'elle examinait ces affirmations non étayées. Et du côté des intéressés, personne ne démentait.

Le lundi 30 novembre au soir, la réalité est arrivée. Elle est moins spectaculaire que la rumeur, et beaucoup plus intéressante. RSA n'est pas concerné. Anthropic a publié sur GitHub quatre papiers de mathématiques, découverts par un modèle de recherche interne. Ils décrivent une attaque quantique contre la famille de problèmes sur laquelle reposent les deux standards post-quantiques que toute l'industrie est en train de déployer. Une attaque prouvée, mais « galactique » : pour reprendre l'image de Cloudflare, l'exécuter sur les paramètres réels demanderait plus de ressources que n'en contient notre galaxie.

Pour un DSI, pour un opérateur qui gère les réseaux d'hôtels, de magasins ou de résidences étudiantes, la tentation est de classer l'affaire. Ce serait une erreur de lecture. Rien ne casse aujourd'hui, et rien ne justifie de changer quoi que ce soit dans l'urgence. Mais une IA vient de montrer qu'elle sait raccourcir la durée de vie d'une hypothèse mathématique. Et ce risque-là, contrairement à l'ordinateur quantique, n'a pas de calendrier.

## Quatre papiers, une IA et une preuve vérifiée ligne à ligne

Le dépôt `anthropics/formal-math` contient, dans un dossier `lattices`, quatre papiers théoriques sur les réseaux euclidiens. Un réseau euclidien (*lattice* en anglais), c'est une grille régulière de points dans un espace à plusieurs centaines de dimensions. Y trouver certains points particuliers est réputé difficile, y compris pour un ordinateur quantique. C'est sur cette difficulté que reposent les principaux standards post-quantiques.

Le premier papier porte un titre qui résume l'affaire : *Galactic quasi-polynomial quantum algorithms for integral and module lattices*. Les trois autres établissent des réductions entre problèmes de réseaux, c'est-à-dire des preuves que savoir résoudre l'un permet de résoudre l'autre.

Deux détails distinguent ces travaux d'une prépublication ordinaire. Le premier tient en deux phrases du README : "The results were discovered by an internal research Claude model. The formalization was written by AI models." Le second, c'est justement cette formalisation. Les résultats ont été traduits en Lean 4, un assistant de preuve qui vérifie mécaniquement chaque étape d'un raisonnement. Au total, 132 énoncés principaux et 190 énoncés additionnels sont contrôlés par l'outil Comparator, et aucun théorème principal ne s'appuie sur une conjecture ou un résultat publié. Le tout se recompile en "a little over an hour on 12 cores". Le dépôt se présente sobrement comme un artefact de recherche, non maintenu et fermé aux contributions.

Autrement dit, ce n'est pas une IA qui *affirme* avoir trouvé quelque chose. C'est une IA qui a trouvé, des modèles qui ont rédigé la preuve formelle, et un vérificateur qui l'a contrôlée ligne à ligne.

Le processus de divulgation mérite aussi qu'on s'y arrête. Le 16 novembre, deux semaines avant publication, Anthropic a partagé ses résultats avec plusieurs membres du CIRG. Ce groupe indépendant réunit 21 chercheurs en cryptographie, parmi lesquels Dan Boneh, Matthew Green et Vinod Vaikuntanathan, qui s'expriment à titre personnel. Selon BleepingComputer, le gouvernement américain a lui aussi été informé en amont. Le CIRG a publié son évaluation le jour même de l'annonce, après avoir lui-même utilisé des modèles d'IA pour optimiser l'attaque et en estimer le coût.

## Un passe-partout pour des clés que personne n'utilise

Pour comprendre pourquoi les spécialistes ne paniquent pas, une image aide. Imaginez un serrurier qui invente un passe-partout d'autant plus efficace que la clé est longue. Sur une clé de deux mètres, il ouvre en un tour de main. Sur une clé de poche, il ne sert à rien. Or les deux standards visés ont choisi des clés de poche. Et pour monter en sécurité, ils ne rallongent pas la clé : ils ajoutent des serrures.

Traduisons. ML-KEM (le mécanisme qui sert à établir une clé de session) et ML-DSA (le schéma de signature numérique) reposent sur des réseaux dits « structurés ». Leur grille n'est pas quelconque : elle est bâtie sur un anneau de polynômes, ce qui la rend compacte et rapide à manipuler. Deux paramètres comptent. Le degré de l'anneau, noté n, joue le rôle de la longueur de la clé. Le rang, noté k, joue celui du nombre de serrures.

D'après l'évaluation du CIRG, l'algorithme découvert tourne en n^(poly(k)·log n) pour un réseau de rang k sur un anneau cyclotomique de degré n, une puissance de 2. À rang fixé, cela donne n^O(log n) : un temps dit quasi polynomial, à peine plus que polynomial. Le gain grandit donc avec le degré n. Mais ML-KEM et ML-DSA figent n à 256 et montent en sécurité en augmentant k. Sur cet axe-là, écrit IBM, le coût de l'attaque "still grows at an exponential rate".

```mermaid
flowchart LR
  A["Algorithme quantique quasi polynomial : n^(poly(k)·log n)"] --> B{"Le gain croît avec le degré n de l'anneau"}
  B -->|"Standards : n = 256, figé"| C["La sécurité monte via le rang k"]
  C --> D["Coût de l'attaque : croissance exponentielle en k"]
  D --> E["Bien au-delà de 2^1000 opérations pour ML-KEM-512 et ML-DSA-44"]
  B -->|"Schéma hypothétique à grand degré n"| F["Sécurité quantique plus faible que prévu"]
  F --> G["Confiance long terme dans les réseaux structurés réduite"]
  style E fill:#2a503a,stroke:#33cc33,stroke-width:2px,color:#fff
  style G fill:#5c4a2b,stroke:#cc9933,stroke-width:2px,color:#fff
```
*Pourquoi l'attaque ne mord pas sur les standards : elle progresse avec le degré n, que ML-KEM et ML-DSA ont figé à 256.*

Les chiffres circulent déjà hors contexte. Il faut les lire avec leur périmètre exact.

**2^1000 est un plancher, pas un prix.** Le CIRG indique qu'environ 2^1000 opérations quantiques reste "far below", c'est-à-dire très en dessous, du coût de l'attaque contre ML-KEM-512 et ML-DSA-44, les plus petits jeux de paramètres. Et ce, sous des hypothèses favorables à l'attaquant. Le coût réel est au-delà, sans qu'un chiffre exact soit avancé.

**2^840 est une étape, pas une attaque.** Tenable, qui a épluché le papier, en extrait un exemple : sur un réseau de rang 1 024, une seule étape de l'algorithme prépare environ 2^840 copies d'un état quantique. Une étape, donc, sur un rang qui ne correspond à aucun paramètre déployé. Tenable rappelle au passage que l'univers observable contient de l'ordre de 2^266 atomes.

**Des milliards de qubits logiques.** Cloudflare estime qu'une implémentation directe en demanderait des milliards, quand les machines actuelles se comptent en milliers de qubits. Contre ML-DSA, la méthode serait même plus lente de plusieurs ordres de grandeur que les meilleures attaques classiques connues. D'où la formule de Cloudflare : "This is known as a galactic algorithm". Le README d'Anthropic ne dit pas autre chose : "The results are asymptotic, and the algorithms are not practical for the parameter sets of ML-KEM and ML-DSA."

Ce qui n'a pas été trouvé compte autant. Aucune amélioration des attaques classiques contre les réseaux, structurés ou non. Aucune amélioration des attaques quantiques contre les réseaux non structurés. Et RSA ne figure nulle part dans le périmètre. Neil Shah, analyste chez Counterpoint, a trouvé le bon dosage : "This matters a great deal for AI-driven mathematics, and very little for anyone's encryption keys today".

![Un bloc fixe de 256 nœuds empilé en tours de plus en plus hautes](https://storage.googleapis.com/wifirst-tech-blog.firebasestorage.app/images/ia-cryptanalyste-reseaux-euclidiens-inventaire-crypto-inline-1.png)
*Les standards figent la taille de chaque bloc (n = 256) et empilent les blocs (le rang k) : c'est sur ce second axe que l'attaque reste exponentielle.*

## La phrase qui compte n'est pas celle qu'on a retenue

Si l'on s'arrêtait là, ce serait l'histoire d'un non-événement bien géré. Anthropic l'a d'ailleurs dit sans détour, dans des propos rapportés par MIT Technology Review : "The results do not have practical, real-world consequences for today's security systems." Et plus nettement encore : "We still believe that ML-KEM and ML-DSA are two of the strongest public key algorithms available."

Puis vient la phrase qui, à mes yeux, porte tout le dossier : "These results do, however, lower our long-term confidence in structured lattices, on which both schemes rely".

Les deux affirmations sont vraies en même temps. Les standards tiennent aujourd'hui. Mais la structure algébrique qui les rend efficaces vient de révéler une prise nouvelle, même lointaine. Le CIRG prévient d'ailleurs : "It is reasonable to expect that the attack will be improved in the near future." La vraie question n'est pas de savoir si l'attaque progressera. C'est de savoir si ces progrès finiront par mordre sur des paramètres pratiques. Personne ne le sait. « Galactique » décrit l'état de l'art au 30 novembre, pas une garantie à vie.

Les trois autres papiers vont plutôt dans l'autre sens. Selon SecurityWeek, CSO Online et Tenable, ils renforcent la confiance dans les réseaux non structurés. C'est le cas de ceux qu'utilise FrodoKEM, un schéma cité par le cryptographe Chris Peikert, membre du CIRG, d'après CSO. Moins de structure, plus d'octets à transporter, mais moins de surface algébrique. Scott Aaronson a posé, toujours selon CSO, la question que beaucoup ont en tête : l'industrie devra-t-elle se résoudre à des réseaux moins structurés, quitte à manipuler des clés plus grosses ?

Voici ma lecture. Il existe désormais deux risques distincts. Le risque quantique a un calendrier : il dépend de l'arrivée d'un CRQC (*cryptographically relevant quantum computer*, un ordinateur quantique assez puissant pour casser la cryptographie en service). On peut débattre de la date, mais on sait ce qu'on attend. Le second, que j'appelle le risque d'hypothèse, c'est une fondation mathématique qui s'effrite. Celui-là n'a aucun calendrier. Il peut ne jamais se matérialiser, ou tomber un lundi soir dans un dépôt GitHub. Neil Shah, encore : "AI is compressing the shelf life of cryptographic assumptions."

## L'IA s'installe dans la salle des cryptographes

Ce n'est pas un coup isolé. En juillet, Anthropic publiait déjà une page décrivant des faiblesses trouvées par Claude dans plusieurs algorithmes. Parmi eux, HAWK, un schéma de signature post-quantique candidat, dont la force de clé se trouvait, selon Anthropic, réduite de moitié. Mais aussi des versions d'AES réduites à 7 tours, et des chiffrements comme LEA et Serpent. La page précisait que l'attaque sur HAWK ne touchait ni les autres candidats post-quantiques, ni les réseaux en général. Quatre mois plus tard, le même type d'outil s'attaque aux fondations de ML-KEM et ML-DSA.

La tendance est nette, et elle est symétrique. Les découvreurs utilisent l'IA. Les évaluateurs aussi, puisque le CIRG s'en est servi pour optimiser l'attaque et chiffrer son coût. Ma projection, qui n'engage que moi : le métier de cryptanalyste va glisser de la découverte vers la vérification, face à des machines qui proposent des pistes à un rythme qu'aucune équipe humaine ne tient.

Le CIRG formule par ailleurs une demande que je tiens pour la plus importante du dossier. Il attend des laboratoires d'IA qu'ils partagent non seulement leurs succès, mais aussi ce qu'ils ont testé, ce qui a résisté et l'effort fourni. Un résultat négatif documenté est une donnée de sécurité. Savoir qu'un modèle a cherché pendant des semaines sans rien trouver sur tel jeu de paramètres, c'est précisément ce qui permet de calibrer la confiance. Sans ces données, on ne mesure que les fissures, jamais la solidité du mur.

Sur la forme, mon bilan est mitigé. Le partage préalable avec des pairs indépendants, puis la publication le jour même d'une évaluation externe : c'est exactement ce qu'il faut faire, et cela devrait devenir la norme. Laisser une rumeur sur RSA prospérer un week-end entier, au point qu'une agence nationale doive communiquer, c'est exactement ce qu'il ne faut pas faire. La prochaine découverte de ce type arrivera. Elle devra s'accompagner d'un démenti calibré dès la première fuite.

![Une silhouette d’IA trace des réseaux euclidiens au tableau devant des cryptographes](https://storage.googleapis.com/wifirst-tech-blog.firebasestorage.app/images/ia-cryptanalyste-reseaux-euclidiens-inventaire-crypto-inline-3.png)
*Une IA qui propose, des cryptographes qui vérifient : le partage préalable avec un groupe de pairs indépendants est la partie de cette affaire qui mérite de devenir la norme.*

## Où vit votre cryptographie, borne par borne

Un hôtelier qui apprend qu'un passe circule ne commence pas par commander de nouvelles serrures. Il commence par savoir quelles portes ont quel barillet, qui détient quelles cartes, et combien de temps il lui faut pour tout recoder. Pour un réseau managé, c'est la même discipline. Le volet réglementaire (le Quantum Act) et la mécanique des signatures composites dans EAP-TLS ont déjà été traités sur ce blog. Ici, la question est opérationnelle : où la cryptographie vit-elle réellement ?

**Le Wi-Fi d'entreprise par certificat (EAP-TLS).** C'est le cœur du sujet pour un opérateur Wi-Fi. L'IETF travaille sur un Internet-Draft (un projet de standard, pas encore une RFC), draft-ietf-emu-pqc-eap-tls-03, publié le 28 octobre par T. Reddy (Nokia) et valable jusqu'en mai 2027. Il couvre EAP-TLS et les autres méthodes d'authentification Wi-Fi bâties sur TLS. Les déploiements exigeant une confidentialité à long terme doivent utiliser TLS 1.3 et négocier un échange de clés post-quantique ou hybride. Aucun groupe n'est imposé, mais X25519MLKEM768, qui combine une courbe elliptique classique et ML-KEM, est le seul hybride marqué "Recommended" à ce stade. Côté authentification, il faut supporter au moins un schéma de signature post-quantique ou hybride, ML-DSA en tête. La justification tient en une phrase : "Traditional key agreement groups alone do not provide long-term confidentiality against an adversary equipped with a CRQC."

**RADIUS et RadSec.** Le serveur RADIUS est celui qui dit oui ou non à chaque connexion. RadSec, c'est RADIUS transporté dans un tunnel TLS entre la borne (ou le contrôleur) et ce serveur. Le draft IETF n'en parle pas. À vous de vérifier ce que négocie la pile TLS de chaque maillon, et la durée de vie des certificats qui la protègent.

**La PKI, l'infrastructure qui émet et révoque les certificats.** Une autorité racine valable 10 ou 20 ans est un engagement sur une hypothèse mathématique pour 10 ou 20 ans. Novembre a montré que l'hypothèse peut vieillir plus vite que le certificat. Le vrai coût n'est pas l'algorithme : c'est la rotation.

**Les VPN site-à-site.** Les protocoles savent déjà, sur le papier, combiner un échange de clés classique et un échange post-quantique. La question utile est ailleurs : pouvez-vous changer de profil cryptographique sans reconstruire les tunnels un par un ?

**WPA3-Enterprise en mode 192 bits.** Ce mode repose, à ma connaissance, sur des courbes elliptiques. Il n'offre pas aujourd'hui de réponse post-quantique, un point à confirmer auprès de vos constructeurs.

La tension la plus concrète se trouve là. Le CIRG recommande le niveau de sécurité le plus élevé que l'on supporte. Le draft EAP, lui, alerte sur la fragmentation, les retransmissions et l'allongement des échanges d'authentification. Les deux ont raison. Une signature ML-DSA se compte en kilo-octets, contre quelques dizaines d'octets pour une signature sur courbe elliptique (un ordre de grandeur, à mesurer sur vos propres chaînes). EAP transporte ces octets en fragments, de la borne au serveur RADIUS, avec un aller-retour à chaque fragment.

Multipliez par des centaines de terminaux qui se réauthentifient quand un amphithéâtre se vide ou qu'un hall d'hôtel se remplit. Le « niveau maximal » devient alors une question de capacité. C'est une inférence d'opérateur, pas une mesure publiée. Le draft propose des pistes : précharger les chaînes de certificats chez le client, et écarter SLH-DSA (la famille de signatures post-quantiques à base de fonctions de hachage), dont les signatures sont trop volumineuses.

```mermaid
flowchart TB
  S["Signal : nouvelle attaque publiée (IA ou humain)"] --> I["Inventaire crypto : EAP-TLS, RadSec, PKI, VPN, bornes"]
  I --> R{"Algorithme configurable centralement ?"}
  R -->|"Oui"| T["Rotation de profil : site pilote puis déploiement"]
  R -->|"Non"| V["Dette : fournisseur ou code, plan de remplacement exigé"]
  T --> M["Mesure : temps de rotation, fragmentation EAP, échecs d'authentification"]
  V --> M
  M --> D["Décision CTO : niveau de sécurité, hybride, diversification"]
  style R fill:#3a4b5c,stroke:#00a8cc,stroke-width:2px,color:#fff
  style V fill:#5c3a3a,stroke:#cc3333,stroke-width:2px,color:#fff
```
*De la découverte à la rotation : la question décisive est de savoir si l'algorithme se change en configuration ou dans le code.*

Je m'autorise un parallèle, qui n'engage que moi et que le CIRG ne fait évidemment pas. En mathématiques, la structure apporte l'efficacité, et elle offre une prise. En exploitation, c'est pareil. Un parc homogène avec une seule pile TLS partout, c'est l'équivalent opérationnel du réseau structuré : efficace, économique, mais une faille sur un maillon devient une faille partout. Deux familles d'algorithmes négociables, c'est plus de complexité à tester, mais un rayon d'explosion réduit.

![Salle d’exploitation réseau affichant une carte de certificats, de clés et de points d’accès Wi-Fi](https://storage.googleapis.com/wifirst-tech-blog.firebasestorage.app/images/ia-cryptanalyste-reseaux-euclidiens-inventaire-crypto-inline-2.png)
*L'inventaire cryptographique comme carte opérationnelle : savoir quels certificats, quelles clés et quelles bornes changer, et en combien de temps.*

## Cinq décisions à prendre avant d'en avoir besoin

Le consensus des évaluateurs est clair : continuer la migration. Pour IBM, sous la plume de Vadim Lyubashevsky, ces résultats "do not currently pose a practical threat to either standard". Et d'ajouter : "Delaying migration would thus prolong organizations' exposure to a much better understood quantum risk." Les attaques quantiques contre RSA et les courbes elliptiques demandent, rappelle IBM, bien moins de ressources. Le CIRG dit la même chose. Côté terrain, Cloudflare indique que 73 % du trafic humain vers son réseau est déjà protégé en post-quantique.

Gardons l'esprit critique : ce consensus est réel, mais pas désintéressé. IBM a contribué à concevoir les deux standards, et l'auteur de son billet cosigne l'évaluation préliminaire du CIRG. Cloudflare vend du post-quantique. Cela ne rend pas leur analyse fausse. Cela invite à juger sur pièces, ce que permettent justement des preuves formalisées en Lean.

Ma recommandation tient en cinq décisions. Aucune n'est une mesure d'urgence.

1. **Faire de l'inventaire un livrable trimestriel.** Un CBOM (*cryptographic bill of materials*, la nomenclature des algorithmes, clés et certificats en service) n'a de valeur que s'il est à jour. L'objectif : que chaque algorithme vive dans une configuration centrale, pas dans du code.
2. **Exiger l'agilité par contrat.** Bornes, contrôleurs, RADIUS hébergé : chaque fournisseur doit présenter un plan crédible de remplacement d'algorithme, comme le recommande Sakshi Grover (IDC) dans CSO. Le CIRG va dans le même sens et réclame des systèmes agiles "so that individual schemes can be replaced quickly".
3. **Tester la rotation, pas seulement la planifier.** Changez un profil cryptographique de bout en bout sur un site pilote. Mesurez le temps en heures-ingénieur et en jours calendaires, ainsi que les échecs d'authentification. Ce chiffre vaut plus que n'importe quelle slide de feuille de route.
4. **Monter au niveau le plus haut là où l'échange le permet.** Commencez par l'échange de clés hybride, plus léger. La signature post-quantique est un chantier plus lourd. Mesurez la fragmentation EAP avant de généraliser.
5. **Ne rien changer dans la précipitation.** Sakshi Grover, encore : "The finding warrants close scrutiny, not a change in the current risk assessment." Je souscris. Continuez la migration, ajoutez des hybrides aux fondements mathématiques différents comme le recommande le CIRG, et gardez une veille active.

## Planifier contre l'un, être prêt contre l'autre

Ma position est simple. Cette semaine ne change rien à la date à laquelle vous devez migrer. Elle change tout à la manière dont vous devez vous y préparer.

Le risque quantique, on le voit venir : on compte les qubits, on suit les feuilles de route, on débat d'une échéance. Le risque d'hypothèse arrive sans préavis, et une IA vient de démontrer qu'elle sait le débusquer, preuve formelle à l'appui. Contre le premier, on planifie. Contre le second, on ne peut qu'être prêt. La bonne nouvelle, c'est que la parade est la même : savoir où se trouve sa cryptographie, et pouvoir la changer vite.

L'opérateur qui finance aujourd'hui son inventaire et sa capacité de rotation sur EAP-TLS, RadSec, sa PKI et ses VPN se couvre contre les deux à la fois. Celui qui attend un calendrier pour agir attendra longtemps : le second risque n'en aura jamais.

L'attaque est galactique. La leçon, elle, se joue dans le local technique de chaque site.

_Vues personnelles, pas position Wifirst._

## Sources

1. [CIRG, Statement 1 : « Initial assessment of Anthropic's findings on lattice cryptography »](https://cirg.org/statements/1/) (30 novembre 2026)
2. [Anthropic, dépôt GitHub formal-math/lattices (README, 4 papiers, formalisation Lean 4)](https://github.com/anthropics/formal-math/tree/main/lattices) (annonce du 30 novembre 2026)
3. [IBM Research, V. Lyubashevsky, analyse des résultats d'Anthropic](https://research.ibm.com/blog/anthropic-pqc-security) (1er décembre 2026)
4. [Cloudflare, « Post-quantum cryptography is still safe »](https://blog.cloudflare.com/pq-is-still-safe/) (1er décembre 2026, mis à jour le 3 décembre)
5. [Tenable, « Anthropic's lattice cryptography papers: what they mean for post-quantum security »](https://www.tenable.com/blog/anthropics-lattice-cryptography-papers-what-they-mean-for-post-quantum-security) (1er décembre 2026, mis à jour le 3 décembre)
6. [SecurityWeek, E. Kovacs, « Amid encryption rumors, Anthropic reveals AI-found attack on PQC »](https://www.securityweek.com/amid-encryption-rumors-anthropic-reveals-ai-found-attack-on-pqc/) (1er décembre 2026)
7. [CSO Online, P. A. Thomas, crypto-agilité des entreprises à l'épreuve](https://www.csoonline.com/article/4255093/anthropics-ai-driven-cryptography-breakthrough-puts-enterprise-crypto-agility-to-the-test.html) (1er décembre 2026)
8. [MIT Technology Review, A. Katwala](http://www.technologyreview.com/2026/12/01/1150237/anthropics-bombshell-cryptography-breakthrough-is-kind-of-fine-actually) (1er décembre 2026)
9. [BleepingComputer, L. Abrams, la divulgation et la panique RSA](https://www.bleepingcomputer.com/news/security/anthropic-cryptography-disclosure-draws-backlash-after-rsa-panic) (1er décembre 2026)
10. [The Quantum Insider, attaque quantique théorique sur les mathématiques des standards américains](https://thequantuminsider.com/2026/11/30/anthropic-finds-theoretical-quantum-attack-on-math-behind-u-s-security-standards/) (30 novembre 2026)
11. [IETF, draft-ietf-emu-pqc-eap-tls-03](https://www.ietf.org/archive/id/draft-ietf-emu-pqc-eap-tls-03.html) (28 octobre 2026)
12. [Anthropic, « Discovering cryptographic weaknesses with Claude »](https://www.anthropic.com/research/discovering-cryptographic-weaknesses) (28 juillet 2026, contexte)
