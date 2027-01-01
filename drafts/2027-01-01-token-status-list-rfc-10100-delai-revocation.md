## Vendredi, 18 heures : l'accès est révoqué, il fonctionne encore

Un prestataire termine sa mission un vendredi à 18 heures. Les achats clôturent le contrat, l'équipe sécurité clique sur le bouton de révocation, et tout le monde part en week-end l'esprit tranquille. Reste une question que personne ne pose. À quelle heure ses jetons d'accès à la console d'exploitation cessent-ils vraiment de fonctionner ? À 18 h 01 ? À minuit ? Lundi matin ?

Cette question concerne toute organisation qui distribue des droits numériques en masse. L'hôtel qui gère des milliers d'accès invités. La résidence étudiante dont les occupants rendent leurs clés fin juin. La DSI qui ouvre ses API à des dizaines de partenaires. Elle devient pressante maintenant, pour deux raisons. Fin décembre 2026, l'IETF, l'organisme qui écrit les standards d'Internet, a publié la RFC 10100, baptisée Token Status List : une façon compacte de dire, pour des millions de jetons d'un coup, lesquels sont encore bons [1][2]. Et l'Union européenne s'appuie déjà sur une version préliminaire de ce texte pour son portefeuille d'identité numérique [5].

La promesse tient la route : moins d'appels à l'émetteur, plus de confidentialité, des vérifications possibles même sans connexion. Mais elle a un coût que les fiches produit ne mentionnent jamais. Entre l'instant où vous révoquez et l'instant où l'accès tombe, il existe une fenêtre. La RFC ne la chiffre pas. Elle vous laisse la régler. Autant savoir où se trouvent les boutons.

## Le vigile et la feuille punaisée

Imaginez un site industriel gardé par un vigile. Première méthode : à chaque visiteur, il appelle le siège pour savoir si le badge est toujours valide. C'est fiable, mais le siège croule sous les appels, apprend qui entre où et quand, et si la ligne tombe, la barrière reste baissée. Seconde méthode : chaque matin, le siège envoie une feuille qui donne l'état de tous les badges. Le vigile la punaise dans sa guérite et ne téléphone plus. C'est rapide, discret, insensible aux coupures. Mais un badge désactivé à 10 heures reste bon jusqu'à la feuille suivante.

La première méthode ressemble à l'introspection de jeton, définie par la RFC 7662 pour OAuth, le cadre d'autorisation qui protège la plupart des API [8]. La seconde, c'est Token Status List. Une nuance tout de suite, pour ne pas caricaturer : le vigile de la première méthode a lui aussi le droit de noter les réponses et de ne pas rappeler pendant un moment. On y reviendra, parce que c'est là que se loge la vraie différence.

La RFC 10100 décrit donc la feuille [1]. C'est un Proposed Standard, signé par des auteurs de MATTR, de la Bundesdruckerei et de SPRIND, et issu de la version 22 du brouillon de travail [3]. Chaque jeton émis embarque deux informations : l'adresse de la liste qui le concerne (`uri`) et sa position dans cette liste (`idx`). La liste elle-même est un grand tableau où chaque jeton occupe 1, 2, 4 ou 8 bits. Ce tableau est compressé avec l'algorithme des archives zip, puis emballé dans un jeton de liste signé ou scellé par un code d'authentification.

Ce jeton de liste existe en deux formats : JWT (JSON Web Token, le format texte qui circule partout dans OAuth) et CWT, son équivalent binaire. Les jetons qu'il couvre vont des access tokens ordinaires aux documents mobiles au format ISO, dits mdoc. Détail révélateur : le premier cas d'usage cité par la RFC n'est pas l'identité numérique. Ce sont les access tokens OAuth, avec deux bénéfices revendiqués face à l'introspection : moins d'échanges avec l'émetteur, et un émetteur qui ne sait plus quel jeton est vérifié.

La feuille parle un langage minimal. Trois valeurs sont définies : 0x00 pour VALID, 0x01 pour INVALID (révoqué), 0x02 pour SUSPENDED. Avec un seul bit par jeton, on ne distingue que valide et révoqué ; la suspension en demande au moins deux. Un garde-fou complète le tout : l'expiration propre du jeton prime. Un statut VALID ne ressuscite jamais un jeton expiré.

Le gain de place, lui, est net. L'annexe B de la RFC fait le calcul :

| Cas | Liste de statuts | Tableau compressé d'UUID |
|---|---|---|
| 1 million d'entrées, 1 % révoquées | 13,7 Ko | 157,7 Ko |
| 1 million d'entrées, 10 % révoquées | 67,6 Ko | 1,5 Mo |
| 1 million d'entrées, 50 % révoquées | 122,1 Ko | 7,6 Mo |
| 100 millions d'entrées, 1 % révoquées | 1,3 Mo | 15,3 Mo |

Deux réserves s'imposent. Ces tailles excluent signatures, métadonnées et certificats. Et la colonne de droite n'est qu'une approximation d'une liste de révocation classique à base d'identifiants uniques (UUID), pas la mesure d'une vraie CRL (liste de révocation de certificats). L'ordre de grandeur, lui, ne se discute pas : selon mon calcul, un facteur de dix à plus de soixante sur ces quatre cas.

![INLINE 1](https://storage.googleapis.com/wifirst-tech-blog.firebasestorage.app/images/token-status-list-rfc-10100-delai-revocation-inline-1.png)
*Un million de statuts qui tiennent en quelques dizaines de kilo-octets : la compression est le cœur de la RFC 10100.*

Le parallèle avec le web est parlant. Let's Encrypt a fermé en 2025 son service OCSP, le protocole d'interrogation en ligne du statut d'un certificat [12]. Dans les deux mondes, on cesse d'appeler le siège à chaque contrôle.

Reste l'argument le plus élégant : la vie privée. Tous les vérificateurs téléchargent la même feuille, donc l'émetteur ignore quel jeton est contrôlé. La RFC parle d'anonymat de groupe, d'autant plus fort que la liste est longue (§12.1). Limite : l'émetteur voit quand même l'adresse IP du vérificateur. D'où deux parades, un relais (RFC 9458) ou un hébergement par un tiers, réseau de diffusion de contenu (CDN) compris, la signature garantissant l'authenticité (§12.6). Et un émetteur peu scrupuleux peut tout annuler avec une liste par jeton (§12.2).

## Onze heures de sursis, en toute conformité

Prenons la valeur que la RFC utilise dans son propre exemple : une durée de cache de 12 heures. Un vérificateur récupère la liste à 9 heures. À 10 heures, vous révoquez un jeton, et l'émetteur publie dans la foulée une liste corrigée. Le vérificateur ne la relira qu'à 21 heures. Pendant onze heures, il accepte un jeton que vous tenez pour mort. Et il reste dans les clous de la norme. Le scénario est le mien ; la mécanique est celle du texte.

```mermaid
sequenceDiagram
    participant E as Émetteur du statut
    participant H as Hébergeur CDN
    participant V as Vérificateur
    E->>H: Liste N publiée, jeton VALID, ttl 12 h
    V->>H: À 9 h, GET liste
    H-->>V: Liste N mise en cache
    Note over E: À 10 h, décision de révocation
    E->>H: Liste N+1 publiée, jeton INVALID
    Note over V: ttl non échu, le jeton est encore accepté
    V->>H: À 21 h, GET liste car ttl échu
    H-->>V: Liste N+1
    Note over V: Rejet à la vérification suivante
```

Deux paramètres, portés par la liste elle-même, gouvernent cette horloge. Le premier, `ttl` (time to live), fixe la durée maximale pendant laquelle une copie peut rester en cache avant qu'il faille en récupérer une fraîche, au niveau SHOULD du vocabulaire normatif de l'IETF. Le second, `exp`, marque la date au-delà de laquelle la liste ne doit plus servir du tout : là, c'est un MUST NOT (§13.7).

Le point que beaucoup rateront : ces deux champs sont RECOMMENDED, pas obligatoires (§5.1 et §5.2). Une liste sans `exp` est parfaitement conforme. Elle n'offre simplement aucun plafond.

La RFC ne fixe d'ailleurs aucune valeur. Le §11.5 renvoie au cas d'usage et conseille au client de borner des deux côtés, pour éviter une avalanche de requêtes, accidentelle ou malveillante. L'exemple non normatif du §5.1 associe un `ttl` de 12 heures à un écart de 7 000 jours entre émission (`iat`) et expiration, soit plus de dix-neuf ans. C'est une illustration de syntaxe. Pas un réglage à recopier en production.

Autre surprise pour les équipes d'exploitation : les en-têtes de cache HTTP passent après `exp` et `ttl`, et c'est un MUST (§8.2). Régler finement votre CDN ne remplace donc pas ces deux champs.

Reste à savoir quand le compte à rebours démarre. La RFC décrit trois politiques (§13.7). La première compte le `ttl` depuis la récupération de la liste : c'est la méthode recommandée, parce qu'elle étale la charge. La deuxième le compte depuis l'émission (`iat`), pour les usages critiques. La troisième, faute de `ttl`, consiste à revérifier au plus tard à `exp`. Et le texte conclut que la fréquence de mise à jour revient, au bout du compte, à la partie qui vérifie.

Dernier élément : le statut lu vaut à la date d'émission de la liste, pas à l'instant de la lecture (§8.4). Interroger l'état passé reste optionnel, et déconseillé sauf raison forte (§12.7).

### Le calcul que la RFC ne fait pas

Ce qui suit est mon analyse, déduite du texte. Ce n'est pas une formule de la RFC. Appelons L l'écart entre `iat` et `exp` d'une liste. Dans le pire cas, un vérificateur conforme peut s'appuyer sur la dernière liste émise avant la révocation jusqu'à son `exp`. Le plafond de la fenêtre vaut donc L, compté depuis l'inscription de la révocation. Sans `exp`, la liste n'apporte aucun plafond : seule une limite d'âge locale, calculée sur `iat` (§8.3), peut alors en fixer un.

Dans le cas courant, avec la politique recommandée, la fenêtre tourne autour du plus petit de deux nombres : L, ou la période de publication de l'émetteur augmentée du `ttl`. Ajoutez le retard éventuel du CDN. Une liste republiée toutes les heures et lue avec un `ttl` de 12 heures peut ainsi laisser passer un jeton révoqué pendant treize heures environ.

### L'introspection n'est pas du temps réel non plus

La tentation est forte d'opposer une introspection instantanée à une liste en différé. Ce serait faux. La RFC 7662 autorise elle aussi le vérificateur à mettre en cache la réponse du serveur d'autorisation (§4), avec exactement le même risque : tant que le cache vit, un jeton révoqué passe.

La vraie différence est ailleurs. En introspection, le vérificateur peut vider son cache et obtenir l'état courant sur-le-champ. Avec une liste, vider le cache ne suffit pas : il récupère la dernière liste publiée, et dépend donc aussi de la cadence de l'émetteur. La fraîcheur n'est plus entre les mains d'un seul acteur. Elle se partage. Et ce qui se partage doit se contractualiser.

## Fraîcheur, charge, disponibilité : il faut choisir

Vouloir une fenêtre courte a un prix, et il se calcule. Reprenons la liste d'un million d'entrées à 10 % de révocations, soit 67,6 Ko compressés. Voici ce qu'un seul vérificateur télécharge par jour selon le `ttl` choisi. C'est de l'arithmétique, hors enveloppe signée et surcoût HTTP, pas une mesure de terrain.

| `ttl` | Volume quotidien par vérificateur |
|---|---|
| 60 secondes | environ 95 Mo |
| 5 minutes | environ 19 Mo |
| 1 heure | environ 1,6 Mo |
| 12 heures | environ 135 Ko |

Multipliez par le nombre de points de vérification. Sur quelques centaines de sites équipés chacun de leur passerelle, la minute de fraîcheur se compte, toujours en arithmétique simple, en dizaines de gigaoctets par jour. Un CDN sait absorber ce volume. Encore faut-il l'avoir prévu, et budgété.

Le deuxième arbitrage est plus subtil, et plus dangereux. Un `exp` long tolère une panne du fournisseur de statut : les vérificateurs continuent avec la dernière liste. Mais il allonge d'autant le plafond de la fenêtre. Un `exp` court resserre ce plafond, avec un effet de bord brutal : si la liste devient injoignable, des jetons parfaitement valides se font rejeter.

Du moins si le vérificateur suit la recommandation. Quand une vérification échoue, aucune conclusion sur le statut n'est possible, et le jeton SHOULD être rejeté (§8.3). Le refus par défaut, le fameux fail-closed, est recommandé. Il n'est pas imposé. À ma lecture, le texte laisse aussi une zone grise entre l'échéance du `ttl` et celle de l'`exp` : si la liste fraîche n'arrive pas, continuer avec l'ancienne copie ou refuser relève d'une politique locale. Si personne ne l'a écrite, c'est le comportement par défaut du logiciel qui tranchera.

Les sites isolés illustrent bien le dilemme. Bonne nouvelle : une liste en cache permet de vérifier des jetons sans aucun lien vers l'émetteur, jusqu'à son `exp`. Mauvaise nouvelle, que SpruceID rappelle dans son analyse du hors-ligne : une liste pré-téléchargée reflète l'état au moment du dernier téléchargement [11]. Pas celui de l'instant présent. Un lien internet coupé six heures, ce sont six heures pendant lesquelles aucune révocation n'atteint le site. La panne réseau devient un paramètre de sécurité.

![INLINE 2](https://storage.googleapis.com/wifirst-tech-blog.firebasestorage.app/images/token-status-list-rfc-10100-delai-revocation-inline-2.png)
*Chaque relais de la chaîne de révocation a son propre sablier, et on ne peut pas tous les raccourcir à la fois.*

## Le dernier maillon n'est pas dans la RFC

Remettons bout à bout la chaîne complète, de la décision à la coupure effective. Chaque flèche a son délai. Et chaque délai a un propriétaire différent.

```mermaid
flowchart LR
    A["Décision de révocation"] -->|"fournisseur : délai d'inscription"| B["Statut mis à jour"]
    B -->|"émetteur : cadence de publication"| C["Liste publiée"]
    C -->|"hébergeur ou CDN"| D["Liste diffusée"]
    D -->|"vérificateur : ttl, plafond exp"| E["Cache rafraîchi"]
    E -->|"application"| F["Nouvelle vérification"]
    F -->|"réseau : CoA ou Disconnect, hors RFC 10100"| G["Session coupée"]
    style A fill:#2b3a42,stroke:#00a8cc,stroke-width:2px,color:#fff
    style G fill:#4a2b2b,stroke:#cc0000,stroke-width:2px,color:#fff
```

Le dernier maillon est aussi le plus oublié. Token Status List s'évalue au moment d'une vérification. Elle ne notifie rien, ne pousse rien, ne ferme aucune session. Une session Wi-Fi ouverte avec un jeton valide reste ouverte après la révocation, tant que rien ne vient la couper.

Prenons un scénario : une résidence étudiante dont le droit d'accès réseau doit tomber au départ du résident. Même avec une liste à jour à la minute, son ordinateur resté connecté ne sera pas débranché par magie. Couper une session en cours relève d'un tout autre mécanisme : les messages Disconnect et CoA (Change of Authorization) de RADIUS, le protocole d'authentification des réseaux d'accès, décrits par la RFC 5176 [13].

Côté applications, un signal transmis d'un service à l'autre, comme l'événement de révocation de session d'OpenID CAEP (Continuous Access Evaluation Profile), peut compléter le dispositif [14]. Aucun des deux n'appartient à la RFC 10100. C'est un autre étage, qui se conçoit, se contractualise et se teste à part.

Cette revérification crée une tension avec la vie privée, que la RFC signale elle-même. Conserver `uri` et `idx` permet de suivre un porteur dans le temps ; le texte recommande de les supprimer dès qu'ils ne sont plus nécessaires au traitement (§12.3, §13.8). Or revérifier une session ouverte impose justement de les garder. Les deux exigences ne sont compatibles que si cette revérification est un traitement nécessaire, et documenté comme tel.

Même logique pour la preuve. L'historique n'est pas servi par défaut, et la RFC recommande de supprimer les listes périmées. Si vous devez un jour démontrer qu'un accès était légitime à une date précise, décidez dès maintenant de ce que vous conservez. Ma recommandation : journaliser, pour chaque décision, l'`iat` de la liste qui a servi et le statut lu. Rien de plus.

Dernier angle mort : les observateurs extérieurs. Une liste publique peut révéler le volume de jetons émis et le taux de révocation (§12.4). Pour un groupe hôtelier ou un réseau de résidences, cela peut devenir un indicateur d'activité téléchargeable par n'importe qui. La RFC cite ses parades : index aléatoires, entrées leurres, listes multiples.

![INLINE 3](https://storage.googleapis.com/wifirst-tech-blog.firebasestorage.app/images/token-status-list-rfc-10100-delai-revocation-inline-3.png)
*L'anonymat de groupe : tout le monde télécharge la même feuille, et l'émetteur ne sait pas quel jeton est contrôlé.*

## Bruxelles a déjà choisi, mais à moitié

Pour le portefeuille européen d'identité numérique (EUDI Wallet), le cadre technique est posé par le règlement d'exécution (UE) 2026/1731 du 15 juillet 2026, publié au Journal officiel le 22 juillet [5]. La Token Status List y devient-elle le mécanisme unique de révocation ? Le texte répond en deux temps.

Oui pour les attestations du portefeuille lui-même. L'annexe III (exigence R_GEN-1) impose aux fournisseurs de portefeuille d'utiliser des Token Status Lists pour révoquer l'attestation d'instance de portefeuille (WIA) et l'attestation de clés (KA). Une réserve : l'annexe IV (EAA-6.2.10.1-14) mentionne aussi la liste d'identifiants pour ces deux attestations ; à ma lecture, l'acte n'est pas parfaitement cohérent sur ce point. Le même texte demande des listes d'au moins 10 000 attestations, lorsque c'est possible et sauf option particulière pour les attestations de clés (R_WIA-5, R_KA-3) : un plancher d'anonymat de groupe que la RFC, elle, ne fixe pas.

Non pour l'ensemble des attestations. Pour les données d'identification de la personne (PID), les attestations qualifiées et celles des organismes publics au format mdoc, l'annexe IV ouvre trois voies (EAA-6.2.10.1-02). Pas de révocation si la validité ne dépasse pas 24 heures ; une liste de statuts ; ou une liste d'identifiants révoqués. Une partie utilisatrice qui doit contrôler la révocation est tenue de supporter les deux mécanismes (EAA-6.2.10.1-05.1). Détail parlant : pour ces documents mdoc, vérifier la liste de révocation reste optionnel pour elle (EAA-6.2.10.1-05). Pour ce texte technique, vérifier ou non est donc là encore un réglage ; cela ne décharge pas la partie utilisatrice de la validation des attestations, qu'eIDAS met à sa charge (art. 5 ter, § 9) [6].

Sur les durées, le règlement impose que ces listes mdoc portent un `exp` (EAA-6.2.10.1-08), là où la RFC se contente de le recommander ; le `ttl` reste facultatif. À ma lecture, l'acte ne fixe aucune durée maximale, ni pour l'un ni pour l'autre. Pas de suspension non plus pour ces attestations : valide ou révoquée, et la révocation est définitive (EAA-6.2.10.1-03). La seule borne explicite de revérification vise un cas précis : un fournisseur de PID valides plus de 24 heures contrôle le statut des attestations WIA et KA au moins toutes les 24 heures, et révoque le PID en conséquence (LC_GEN-4).

Attention à ne pas confondre deux horloges. Le règlement eIDAS impose, pour les attestations électroniques qualifiées, de publier le statut de révocation dans les 24 heures suivant la demande, avec effet à la publication (art. 24, § 3 et § 4 bis) [6]. Le délai eIDAS s'arrête à la publication. Le cache du vérificateur commence après : les deux s'additionnent. Ne pas confondre non plus avec le règlement d'exécution 2024/2977, qui oblige les fournisseurs de PID à informer le porteur dans les 24 heures d'une révocation [7] : ce délai-là porte sur l'information du porteur, pas sur la mise à jour de la liste.

Reste le piège des versions. Le règlement 2026/1731 ne cite pas la RFC 10100 : sa référence bibliographique n° 25 renvoie au draft-ietf-oauth-status-list-20 du 20 avril 2026 [4]. La spécification ETSI TS 119 472-1 V1.2.1, publiée par l'institut européen de normalisation des télécoms, s'appuie sur le draft-13 [9]. Le profil d'interopérabilité haute assurance d'OpenID (HAIP 1.0) cite le draft-14 [10]. Il rend la liste de statuts obligatoire dès qu'une attestation SD-JWT VC (jeton JSON à divulgation sélective) déclare un statut. La RFC, enfin, correspond au draft-22.

Entre le draft-20 et la RFC, les règles sur `ttl` et `exp` sont équivalentes. Il existe pourtant des écarts ailleurs : le draft-20 imposait le rejet d'un index hors bornes, quand la RFC exige un index dans les bornes mais ne fait que recommander le rejet en cas d'échec. Les drafts 13 et 14 n'ont pas été comparés ici, et je n'en déduis aucune incompatibilité. La question à poser à un fournisseur est simple : quelle version implémentez-vous, exactement ?

Pourquoi s'en soucier dès maintenant ? L'article 5 septies d'eIDAS vise les parties utilisatrices privées tenues, par le droit ou par contrat, à une authentification forte [6]. Les télécommunications, les infrastructures numériques et l'éducation sont citées ; les micro et petites entreprises sont exemptées. Ces acteurs devront accepter le portefeuille à la demande de l'utilisateur, au plus tard 36 mois après l'entrée en vigueur des premiers actes d'exécution, soit vers fin 2027 selon mon calcul. Être concerné dépend du service, de l'exigence d'authentification forte et de la taille : un portail Wi-Fi invité n'entre pas d'office dans le périmètre.

## Ma position : sans chiffres, le support de Token Status List ne dit rien

Je tranche. Un fournisseur qui annonce le support de Token Status List vous dit quel format il sait lire. Il ne vous dit rien du délai de coupure. Sans valeurs pour `exp`, `ttl`, le délai de publication et le comportement en panne, l'argument est vide. Pire : il rassure.

Le délai de révocation est un paramètre de service, au même titre qu'une disponibilité ou un temps de rétablissement. Il s'écrit dans les contrats et les appels d'offres, avec des chiffres. Voici la grille que j'exigerais d'un fournisseur :

1. Le délai maximal entre la décision de révocation et la publication de la liste corrigée.
2. L'écart maximal entre `iat` et `exp`, autrement dit le plafond dur.
3. La valeur du `ttl` et la politique de cache retenue parmi les trois de la RFC.
4. Le comportement quand la liste est injoignable ou expirée : rejet ou tolérance, et qui en décide.
5. L'action sur les sessions déjà ouvertes, son mécanisme et son délai.
6. La taille minimale des listes et leur mode d'hébergement.
7. La version exacte de la spécification implémentée.
8. Des journaux prouvant quelle liste, identifiée par son `iat`, a fondé chaque décision, sans conserver plus de données que nécessaire.

Deuxième conviction : un `ttl` unique pour tout le monde est une erreur de conception. Le compte administrateur d'un prestataire en fin de mission, le résident qui rend sa chambre et l'invité d'un soir n'appellent pas la même fenêtre. Fixez le délai par classe d'accès. Deux listes distinctes autorisent deux rythmes de rafraîchissement, au prix d'un anonymat de groupe plus faible sur la plus petite. C'est un arbitrage à assumer, pas un défaut à cacher.

La RFC 10100 est un bon standard, justement parce qu'elle ne promet pas le temps réel. Elle expose ses compromis, nomme ses angles morts et renvoie la décision à celui qui vérifie. À nous d'avoir la même honnêteté dans nos contrats. Une révocation n'est pas un instant. C'est une durée, et c'est vous qui la signez.

---

_Vues personnelles, pas position Wifirst._

## Sources

1. RFC 10100, Token Status List (IETF, décembre 2026) — https://www.rfc-editor.org/rfc/rfc10100.html
2. Annonce de publication du RFC Editor sur la liste OAuth (30 décembre 2026) — http://www.mail-archive.com/oauth@ietf.org/msg27700.html
3. IETF Datatracker, draft-ietf-oauth-status-list (historique et statut) — https://datatracker.ietf.org/doc/draft-ietf-oauth-status-list/
4. draft-ietf-oauth-status-list-20 (20 avril 2026), version citée par le règlement 2026/1731 — https://www.ietf.org/archive/id/draft-ietf-oauth-status-list-20.txt
5. Règlement d'exécution (UE) 2026/1731 du 15 juillet 2026 — https://eur-lex.europa.eu/eli/reg_impl/2026/1731/oj
6. Règlement (UE) n° 910/2014 (eIDAS), version consolidée du 18 octobre 2024 — https://eur-lex.europa.eu/eli/reg/2014/910/2024-10-18
7. Règlement d'exécution (UE) 2024/2977 — http://publications.europa.eu/resource/celex/32024R2977
8. RFC 7662, OAuth 2.0 Token Introspection (octobre 2015) — https://www.rfc-editor.org/rfc/rfc7662
9. ETSI TS 119 472-1 V1.2.1 (février 2026) — https://www.etsi.org/deliver/etsi_ts/119400_119499/11947201/01.02.01_60/ts_11947201v010201p.pdf
10. OpenID4VC High Assurance Interoperability Profile 1.0 Final — https://openid.net/specs/openid4vc-high-assurance-interoperability-profile-1_0-final.html
11. SpruceID, What does offline-capable mean when it comes to verifiable digital credentials (27 avril 2026) — https://blog.spruceid.com/digitalidentity-what-does-offline-capable-mean-when-it-comes-to-verifiable-digital-credentials/
12. Let's Encrypt, OCSP service has reached end of life (6 août 2025) — https://letsencrypt.org/2025/08/06/ocsp-service-has-reached-end-of-life
13. RFC 5176, Dynamic Authorization Extensions to RADIUS (janvier 2008) — https://www.rfc-editor.org/rfc/rfc5176.html
14. OpenID Continuous Access Evaluation Profile (CAEP) 1.0 — https://openid.net/specs/openid-caep-1_0.html
