## Vingt-deux jours, et le jour de l'an au milieu

Vingt-deux jours. C'est ce qui reste, au moment où j'écris ces lignes, avant que l'un des annuaires les plus fréquentés d'internet cesse de répondre à tout un pays. Le samedi 2 janvier 2027, le résolveur public de Cloudflare, connu par son adresse 1.1.1.1, renverra selon l'entreprise « a DNS error instead of a valid answer » à toute requête venue d'une adresse qu'il situe en Belgique. Un résolveur traduit le nom d'un site en adresse joignable. Sans lui, plus rien ne charge.

Selon Cloudflare, ce service est utilisé en Belgique par des foyers de tous les grands fournisseurs d'accès, des administrations, des hôpitaux, des universités, des opérateurs ferroviaires et énergétiques, des banques, des institutions européennes. Ajoutez-y l'hôtel ou la résidence étudiante dont un boîtier a été réglé un jour sur cette adresse. Le 2 janvier, le Wi-Fi s'y allumera, les téléphones s'associeront, et les pages refuseront de charger.

Impression de déjà-vu ? Elle est fondée. [Il y a quinze jours, je décortiquais ici le départ de Quad9 de France](https://wifirst-tech-blog.web.app/post?slug=quad9-quitte-la-france-resolveur-code-en-dur). Le 17 novembre, Cloudflare qualifiait ce départ de « canary in the coal mine ». Trois semaines plus tard, il annonce le sien : le deuxième grand résolveur public à quitter un pays en moins de six semaines (24 novembre, puis 2 janvier).

Mais la Belgique raconte une histoire plus riche. Face à la même décision de justice, trois géants américains ont fait trois choix différents : Google bloque, Cisco oscille, Cloudflare s'en va. Tous trois reposent sur le même pari fragile : deviner d'où vient la question. Ce pari, bien plus que l'adresse 1.1.1.1, définit votre exposition.

## Une ordonnance de mars 2025, trois copies rendues

Remettons d'abord la chronologie à l'endroit, car elle circule souvent de travers. Le 10 décembre 2026 n'est pas la date d'une décision de justice. C'est le jour où Cloudflare a annoncé son départ. L'ordonnance qui l'y pousse remonte à mars 2025.

Elle a été rendue ex parte, c'est-à-dire sans que les intermédiaires visés soient entendus, par le tribunal de l'entreprise francophone de Bruxelles (l'équivalent belge d'un tribunal de commerce). Les demandeurs : le diffuseur sportif DAZN et la société The 12th Player. La cible : des sites pirates diffusant des compétitions de football belges, dont la Jupiler Pro League. Les destinataires : Google, Cloudflare et Cisco, sommés de bloquer ces sites au niveau de leurs résolveurs publics. Cloudflare, absent de la procédure, dit en avoir été informé quelques semaines plus tard, en avril.

Les trois sociétés ont contesté. Le 20 août 2026, le président du tribunal a rejeté l'essentiel de leurs arguments ; j'ai détaillé cette décision dans l'article sur Quad9 et je n'y reviens pas. Un seul ordre de grandeur suffit. Cloudflare évoque une astreinte de 100 000 EUR par jour de non-conformité. Selon le résumé de la décision publié par TorrentFreak, elle court jusqu'à 100 000 EUR par jour de match, plafonnée à 20 M EUR par société. Cloudflare a fait appel, mais affirme que les astreintes commenceront à courir en janvier, avant toute audience. Le 17 novembre, il espérait encore une issue d'ici la fin de l'année. Le 10 décembre, il a tiré les conséquences du calendrier.

### Sélectif, géolocalisé, dynamique

Le montant n'est pas le plus redoutable. La mécanique l'est davantage. Toujours selon TorrentFreak, la liste des domaines à bloquer est mise à jour chaque semaine, avec jusqu'à 100 nouveaux noms par livraison. Le résolveur dispose de cinq jours ouvrés pour les appliquer, et le blocage démarre 90 minutes avant chaque match. Depuis l'ordonnance initiale, la liste est passée de 58 à 258 domaines.

Cisco a résumé la difficulté devant le tribunal, rapporte TorrentFreak : un résolveur public ne peut pas absorber un blocage à la fois sélectif, géolocalisé et dynamique sans dégrader sa performance, sa stabilité et sa sécurité. Chaque adjectif, pris seul, se gère. Les trois ensemble transforment un service mondial et uniforme en moteur de règles par pays et par créneau horaire. Cette dernière phrase est ma lecture d'ingénieur, pas celle du tribunal.

Pour rendre la chose palpable, oubliez un instant les paquets. Imaginez trois grandes bibliothèques internationales, ouvertes à tous, sans carte de lecteur. Un juge belge leur ordonne de ne plus prêter certains livres aux lecteurs belges. La liste change chaque semaine, et certains titres ne sont interdits que les soirs de match. La première bibliothèque installe un guichet et refuse les titres listés. La deuxième a fermé sa porte aux Belges, l'a rouverte sur décision d'un juge, et laisse entendre qu'elle pourrait la refermer. La troisième annonce qu'elle fermera, point.

Un détail change tout : aucune ne demande de pièce d'identité. Elles devinent la nationalité du lecteur à son accent. En DNS, l'accent, c'est l'adresse IP d'où part la requête, comparée à une base de géolocalisation. Gardez cette image en tête : nous y reviendrons.

## Filtrer, hésiter, partir : les trois copies

Regardons chaque copie de près.

**Google, la conformité discrète.** Google Public DNS, le service derrière 8.8.8.8, reste disponible en Belgique parce qu'il a choisi de bloquer, résume The Register. Sa page de documentation « Blocking Behavior », consultée le 11 décembre, liste cinq juridictions où il filtre sur ordre exécutoire : Belgique, France, Inde, Italie, Portugal. Le client reçoit un refus net, le code REFUSED, parfois accompagné de l'erreur étendue 16 « Censored ». Ces codes étendus sont définis par la RFC 8914, le standard qui permet à un résolveur d'expliquer pourquoi il ne répond pas.

La page ne dit ni comment Google localise l'utilisateur, ni depuis quand chaque pays figure sur la liste. En mai 2025, TorrentFreak constatait déjà que Google refusait ces requêtes sans afficher la moindre page d'explication. Conformité réelle, donc, mais opaque pour celui qui la subit.

**Cisco, l'aller-retour.** Son résolveur OpenDNS connaît ce scénario mieux que personne. Il a quitté la France et le Portugal le 28 juin 2024, puis a été rétabli au Portugal après une décision de la cour d'appel de Lisbonne, selon un message publié par Cisco sur son forum communautaire en juillet 2024. Il s'est retiré de Belgique à la mi-avril 2025, quelques semaines après l'ordonnance. En juillet 2025, un tribunal bruxellois a suspendu l'exigence de blocage visant Cisco dans l'attente d'une décision définitive, et OpenDNS est revenu.

Puis le balancier est reparti. À l'audience, selon TorrentFreak, Cisco a présenté le retrait de Belgique comme la seule mesure techniquement possible, une sortie que l'administration belge accepte comme une forme de conformité. Cisco entend aussi faire appel. Au 17 septembre 2026, écrivait TorrentFreak, « OpenDNS currently remains available in Belgium ». The Register ajoute, en s'appuyant sur TorrentFreak, que Cisco aurait indiqué au tribunal s'attendre à se retirer de nouveau. Je n'ai trouvé ni date de départ annoncée, ni source indiquant qu'OpenDNS a quitté la Belgique à ce jour.

**Cloudflare, le départ.** Cloudflare affirme n'avoir jamais bloqué de contenu via 1.1.1.1. L'entreprise n'est pas hors-jeu pour autant. Elle applique les décisions de justice sur son CDN (réseau de diffusion de contenus, la couche qui sert les sites de ses clients), avec une page d'avertissement renvoyant le code HTTP 451, réservé aux contenus indisponibles pour raisons légales, selon TorrentFreak. Son rapport de transparence du second semestre 2025 recense 2 791 domaines géobloqués par ces services, contre 308 un an plus tôt.

Le résolveur, lui, est resté sanctuarisé. Pour le faire entrer dans le moule belge, il faudrait selon Cloudflare reconstruire le service autour de listes nationales, une refonte que Cloudflare juge bien plus perturbatrice que le départ. D'où une conclusion assumée : le retrait serait « our only viable option for avoiding substantial court-ordered penalties ».

Deux précisions comptent pour un DSI. Les offres Zero Trust et WARP de Cloudflare continueront de fonctionner en Belgique : seul le résolveur public est concerné. Et personne ne sera prévenu individuellement. « 1.1.1.1 is built to not know who its users are », rappelle Cloudflare. L'entreprise dit avoir alerté le Centre for Cybersecurity Belgium (CCB), l'agence nationale de cybersécurité, pour relayer le message.

Mettez les trois copies côte à côte, avec Quad9 pour mémoire :

| Résolveur | Stratégie en Belgique | Ce que voit le client | Rôle de la géolocalisation |
|---|---|---|---|
| Google Public DNS (8.8.8.8) | Bloque les noms listés | REFUSED, erreur étendue 16 possible | Indispensable, méthode non documentée |
| Cisco OpenDNS | Retrait en avril 2025, retour en juillet 2025, retrait présenté en septembre 2026 comme seule mesure possible | Service indisponible pendant le retrait de 2025, toujours disponible en septembre 2026 selon TorrentFreak | Indispensable, filtrage par pays |
| Cloudflare 1.1.1.1 | Retrait total le 2 janvier 2027 | Erreur DNS, code non précisé | Indispensable, imprécision assumée |
| Quad9, pour mémoire (France) | Refus de toute requête française depuis le 24 novembre 2026 | REFUSED | Indispensable |

Trois stratégies opposées, une dépendance commune, qui saute aux yeux dans la dernière colonne. Google a besoin de la géolocalisation pour savoir à qui refuser. Cisco et Cloudflare en ont besoin pour savoir à qui fermer. Le juge lui-même en a besoin pour tracer un périmètre. Personne, dans cette affaire, ne sait réellement où se trouve l'utilisateur. Tout le monde le suppose.

![INLINE 1](https://storage.googleapis.com/wifirst-tech-blog.firebasestorage.app/images/cloudflare-quitte-la-belgique-trois-strategies-resolveurs-inline-1.png)
*Trois résolveurs, trois réponses à la même injonction : filtrer les noms listés, se retirer puis revenir, ou fermer purement et simplement.*

## L'accent qui trahit : quand une base de données trace la frontière

Prenez un client qui se connecte au Wi-Fi d'un hôtel de Lille, de Tourcoing ou de Maastricht. Il n'a aucun lien avec le football belge, et aucun juge ne s'est prononcé sur lui. Le 2 janvier, il pourrait pourtant recevoir une erreur de 1.1.1.1. Ce n'est pas un scénario d'école : Cloudflare prévient lui-même que des utilisateurs du nord de la France et du sud des Pays-Bas peuvent être touchés, la géolocalisation n'étant pas infaillible. Entre un Lillois et un Tournaisien, l'accent est trompeur.

Le tribunal connaissait cette crainte. Selon TorrentFreak, l'argument du sur-blocage frontalier n'a pas changé l'issue de la décision d'août. La même décision prévoit en revanche qu'aucune astreinte n'est due pour un sous-blocage causé par une « exceptional geolocation error », autrement dit un internaute belge qui passerait entre les mailles. Ma lecture : l'imprécision de la géolocalisation est admise comme excuse dans un seul sens, celui qui protège le résolveur. Dans l'autre sens, celui du Lillois bloqué à tort, elle n'a pas pesé.

### Ce qui compte, c'est la porte de sortie

Pour un opérateur, la conséquence est concrète, et elle prolonge ce que j'écrivais sur Quad9. L'article précédent posait qu'une adresse codée en dur est un risque. Celui-ci va plus loin : même sans adresse codée en dur, votre architecture de résolution et votre chemin de sortie définissent votre exposition territoriale.

La localisation qui compte n'est pas l'adresse postale du site. C'est l'adresse IP publique par laquelle ses requêtes sortent vers internet, telle qu'une base de géolocalisation la classe. Trois cas, à examiner site par site :

- **Sortie locale en Belgique.** Le site est vu comme belge. S'il dépend de 1.1.1.1, il sera touché le 2 janvier.
- **Sortie centralisée à l'étranger**, via un SD-WAN (réseau étendu piloté par logiciel), un VPN d'entreprise ou un hub régional. Le client belge est vu comme étranger, donc épargné par le retrait de Cloudflare. Mais cela ne tient qu'au classement d'une base de données.
- **Site frontalier** en France ou aux Pays-Bas dont l'adresse peut être mal classée. C'est le cas que Cloudflare signale, et le plus difficile à anticiper.

```mermaid
flowchart LR
    S1["Site A en Belgique, sortie internet locale"] -->|"IP classée Belgique"| P["Résolveur public géolocalisé"]
    S2["Site B en Belgique, sortie via un hub à l'étranger"] -->|"IP classée hors Belgique"| P
    S3["Site C dans le nord de la France, IP mal classée"] -->|"IP classée Belgique par erreur"| P
    P --> D{"Base de géolocalisation"}
    D -->|"Belgique"| E["Erreur DNS chez Cloudflare à partir du 2 janvier 2027"]
    D -->|"Autre pays"| K["Réponse normale, selon les règles de ce pays"]
```

Le deuxième cas mérite une mise en garde. Un site belge dont le trafic sort par Paris échappe au retrait de Cloudflare, mais il entre dans un autre régime : Google bloque aussi en France sur ordre de justice, et Quad9 y refuse toute requête depuis le 24 novembre. Choisir son point de sortie, c'est choisir la règle que les résolveurs publics vous appliqueront.

Je ne présente pas cela comme une astuce de contournement. Un opérateur n'a pas vocation à jouer à cache-cache avec un juge. C'est un constat d'architecture : votre topologie pèse plus lourd que votre adresse postale.

Dernier piège, que je formule en ingénieur et non d'après une source sur cette affaire : une base de géolocalisation vit. Une plage d'adresses peut être reclassée d'un pays à l'autre sans que vous en soyez prévenu. Un site sain le 2 janvier peut basculer le 15. D'où l'intérêt d'une sonde permanente plutôt que d'un audit ponctuel.

![INLINE 2](https://storage.googleapis.com/wifirst-tech-blog.firebasestorage.app/images/cloudflare-quitte-la-belgique-trois-strategies-resolveurs-inline-2.png)
*Aux frontières, la nationalité d'une requête DNS se décide dans une base de données. Une erreur de classement peut suffire à priver un site lillois ou maastrichtois de réponse.*

## Paris épargne, Bruxelles maintient, Rome sanctionne

Même entreprise, même défense, deux capitales, deux issues. Le 17 septembre 2026, le tribunal judiciaire de Paris a refusé les astreintes réclamées par Canal+ contre Cloudflare, dans deux dossiers portant sur la Formule 1 et le MotoGP (RG 26/08243 et 26/08228). Selon TorrentFreak, le tribunal a pris acte que Cloudflare ne bloque rien via 1.1.1.1, mais a jugé ses blocages au niveau du CDN suffisants au titre d'une obligation de moyens raisonnables. Il s'appuie sur l'arrêt UPC Telekabel Wien de la Cour de justice de l'Union européenne (CJUE). Canal+ peut faire appel.

À Bruxelles, la même voie CDN existe, et l'obligation de bloquer au niveau du résolveur est pourtant maintenue. Je n'ai pas trouvé de motivation publique expliquant cet écart. Je constate une divergence d'issue, pas un raisonnement opposé.

Élargissez la focale, et le paysage devient un patchwork :

- **Italie, la voie administrative.** Le régulateur des communications, l'AGCOM, a infligé à Cloudflare une amende de 14 247 698 EUR, soit 1 % de son chiffre d'affaires mondial (le plafond légal est de 2 %). Motif : son refus de bloquer sur 1.1.1.1 dans le cadre de Piracy Shield, le dispositif anti-piratage lancé en février 2024. L'ordre initial date de février 2025 (49/25/CONS), la sanction porte la référence 333/25/CONS. Cloudflare conteste, et combat toujours Piracy Shield selon The Register.
- **France, la voie judiciaire.** Astreinte de 1 000 EUR par jour contre Quad9 le 21 octobre 2026, départ le 24 novembre ; Cloudflare épargné en septembre, sous réserve d'appel.
- **Allemagne, le refus.** Fin 2023, un tribunal de Cologne a rejeté le blocage via le résolveur de Cloudflare. Quad9 a gagné en appel dans un dossier comparable, rappelle The Register.
- **Portugal, la porte rouverte.** Retour d'OpenDNS après la cour d'appel de Lisbonne. Cloudflare écrit qu'une demande y a été rejetée pour un motif de procédure.
- **Belgique, le juge et l'administration.** Le tribunal ordonne, le SPF Économie (l'administration fédérale) exécute, comme avec sa décision du 7 septembre 2026.

Même en Belgique, la règle n'est pas uniforme. Selon TorrentFreak, une décision de février 2026 obtenue par RTL Belgium et la RTBF contre cinq services IPTV pirates (télévision par internet) vise le DNS des fournisseurs d'accès belges, le CDN de Cloudflare et le moteur de recherche de Google. Pas leurs résolveurs publics.

Il n'existe donc pas de régime européen du blocage de résolveur. Il existe des régimes nationaux, avec trois instruments différents (amende administrative, astreinte judiciaire, injonction exécutée par l'administration) et des issues contradictoires pour une même défense. Voilà pourquoi les retraits se font pays par pays. Et voilà pourquoi je ne conseillerai à personne de bâtir sa résolution de noms sur un pronostic jurisprudentiel. S'en remettre à un résolveur public, aujourd'hui, c'est parier sur la météo judiciaire de cinq pays à la fois.

## Vingt-deux jours : un plan de bascule

Ce qui suit est une proposition d'ingénieur, pas une norme. Elle vise un opérateur qui exploiterait des sites en Belgique ou près de la frontière, côté français ou néerlandais. Et elle intègre un calendrier hostile : la fenêtre recouvre les fêtes, pic d'activité pour l'hôtellerie et période de gel des changements dans la plupart des équipes. Les durées ci-dessous sont des propositions.

```mermaid
gantt
    title Bascule des résolveurs avant le 2 janvier 2027
    dateFormat YYYY-MM-DD
    section Découvrir
    Inventaire des flux et du provisioning :a1, 2026-12-11, 4d
    Cartographie des chemins de sortie :a2, 2026-12-11, 6d
    section Construire
    Résolveurs maîtrisés et annonce DHCP :b1, 2026-12-14, 10d
    Politique de repli et tests :b2, 2026-12-19, 7d
    Appareils figés et redirection port 53 :b3, 2026-12-21, 9d
    section Sécuriser
    Gel des changements et communication :c1, 2026-12-29, 4d
    Retrait Cloudflare samedi 2 janvier :milestone, c2, 2027-01-02, 0d
    Sondes sites belges et frontaliers :c3, 2027-01-02, 7d
```

**J0 à J3, l'inventaire.** Repérez les flux vers 1.1.1.1 et vers les autres adresses du service, à reprendre de la documentation officielle de Cloudflare, dans vos relevés de flux (NetFlow ou IPFIX) et vos journaux de pare-feu. Sur un poste par site, ouvrez la page de diagnostic one.one.one.one/help : la mention « Connected to 1.1.1.1 » trahit une dépendance directe. Pour les couloirs à visiter (options DHCP, équipements sur site, redirections, portail captif, objets connectés), la check-list de l'article Quad9 s'applique telle quelle.

**J0 à J5, la cartographie des sorties.** Pour chaque site, relevez l'adresse IP publique de sortie, puis son classement dans plusieurs bases de géolocalisation. Rangez ensuite le site dans l'un des trois cas décrits plus haut. Ce contrôle croisé est une précaution de ma part : aucune source ne dit quelle base Cloudflare utilise.

**J3 à J12, l'architecture cible.** Déployez un résolveur maîtrisé (Unbound, Knot Resolver ou PowerDNS Recursor) avec validation DNSSEC, c'est-à-dire la vérification des signatures cryptographiques des réponses. Deux formats possibles : deux à trois instances supervisées par zone, partageant la même adresse (anycast), ou un cache local sur les plus gros sites.

Le réseau annonce ce résolveur par DHCP, comme aujourd'hui. Sa version chiffrée s'annonce par DNR, le mécanisme de la RFC 9463 présenté dans l'article Quad9.

Reste le point qui fâche : l'amont. Idéalement, votre résolveur interroge lui-même la hiérarchie DNS, en partant des serveurs racine, sans aucun résolveur public derrière lui. À défaut, prévoyez deux amonts de fournisseurs distincts, joints en DoT (DNS over TLS, du DNS chiffré). Mais un autre résolveur public en amont déplace le risque sans le supprimer. Google bloque dans cinq pays, Quad9 a quitté la France, OpenDNS a quitté la France et fait deux allers-retours, au Portugal et en Belgique.

**J8 à J14, la politique de repli.** Testez le comportement des postes Linux, Windows, iOS et Android face à trois situations : un refus (REFUSED), un échec serveur (SERVFAIL) et le silence pur. L'article Quad9 donne la référence Linux : cinq secondes d'attente par tentative, deux tentatives. Règle d'or : jamais deux adresses du même fournisseur en *primaire* et *secondaire*. Puis chronométrez une vraie bascule sur un site pilote.

**J10 à J18, les appareils figés.** Pour les terminaux invités ou les objets connectés dont l'adresse est gravée, redirigez le port 53 (le DNS en clair) vers votre résolveur. C'est efficace. Cela change aussi la visibilité du trafic, et peut casser la validation DNSSEC côté client si c'est mal fait. Pour le DNS chiffré, l'arbitrage relève de la politique de sécurité, comme pour Quad9. Et quand le firmware ne se modifie pas, il reste le remplacement : Cloudflare prévient lui-même que certains équipements devront peut-être être changés.

**J18 à J21, le gel et la communication.** Gel des changements sauf correctifs, information des sites concernés (hôtels, résidences), astreinte planifiée pour le samedi 2 janvier. En pratique, beaucoup d'équipes gèlent dès le 23 décembre. Dans ce cas, comprimez les étapes précédentes plutôt que de les sauter.

**À partir du 2 janvier, la mesure.** Sondez 1.1.1.1 depuis chaque site belge et frontalier, et notez ce qu'il renvoie réellement : code d'erreur, délai, éventuel silence. Cloudflare n'a pas précisé le code ; ne bâtissez pas vos alertes sur une hypothèse. Suivez les tickets « Wi-Fi OK, internet KO ». Surveillez de près les sites français et néerlandais proches de la frontière, pour détecter un sur-blocage.

Un mot sur le revers de la médaille. Un opérateur qui exploite son propre résolveur peut devenir à son tour destinataire d'injonctions : en Belgique, les fournisseurs d'accès figurent déjà parmi les intermédiaires tenus de bloquer. Quelles obligations pèseraient exactement sur un opérateur Wi-Fi ? C'est une question pour les juristes, que ce billet ne tranche pas. Elle se traite avec une procédure et un conseil, pas avec un ticket d'incident un samedi matin.

![INLINE 3](https://storage.googleapis.com/wifirst-tech-blog.firebasestorage.app/images/cloudflare-quitte-la-belgique-trois-strategies-resolveurs-inline-3.png)
*Vingt-deux jours, des fêtes au milieu : un résolveur maîtrisé, deux chemins amont indépendants, et une astreinte planifiée pour le samedi 2 janvier.*

## Ma position : la seule frontière que vous maîtrisez est celle de votre réseau

Mon avis est tranché. Il tient en trois constats.

Premier constat : le résolveur public gratuit n'est plus un service sans frontières. Dans un seul pays, face à un seul texte, il adopte trois comportements. Un parc qui dépend de n'importe lequel des trois s'expose à un changement de politique unilatéral et daté, décidé entre un tribunal et un siège social. Sans vous.

Deuxième constat : la géolocalisation IP n'est plus un gadget de marketing. C'est un composant de fiabilité. Elle décide qui reçoit l'erreur : l'internaute belge visé, mais aussi, par ricochet, le voyageur de Lille ou de Maastricht. Un opérateur qui ignore comment ses propres sorties sont classées pilote à l'aveugle.

Troisième constat : la jurisprudence ne vous protégera pas. La même défense a suffi à Paris et n'a pas suffi à Bruxelles. Quand le droit est imprévisible, l'architecture doit être maîtrisée.

D'où ma position. Pour un opérateur Wi-Fi multisite, la seule réponse tenable avant le 2 janvier est de maîtriser son propre chemin de résolution, de bout en bout, frontières comprises. Un résolveur à soi, annoncé par le réseau, supervisé, avec des amonts choisis en connaissance de cause et des sorties dont on connaît le classement. Pas une adresse publique de plus dans un template.

Je ne prends pas parti sur le fond de la lutte contre le piratage sportif : protéger des droits de diffusion est un objectif légitime. Ce qui m'intéresse, c'est l'effet de bord. À force d'injonctions nationales appliquées à des services mondiaux, le DNS public se découpe en territoires, et chacun de ses exploitants invente sa propre façon d'en sortir.

Google filtre, Cisco hésite, Cloudflare s'en va. Aucun des trois ne vous consultera avant de changer d'avis. Le seul résolveur dont la politique ne bascule pas sans vous est celui que vous opérez, avec les obligations qui vont avec. Le 2 janvier tombe un samedi. Faites en sorte que ce soit un samedi ordinaire.

---

_Vues personnelles, pas position Wifirst._

## Sources

1. [Cloudflare, billet annonçant le retrait de 1.1.1.1 de Belgique (10/12/2026)](https://blog.cloudflare.com/1111-withdrawal-from-belgium/)
2. [The Register (Thomas Claburn), Cloudflare renonce à son service DNS belge (10/12/2026)](https://www.theregister.com/networks/2026/12/10/cloudflare-to-ditch-belgian-dns-service-rather-than-play-copyright-cop/5315913)
3. [Techzine, « Cloudflare withdraws 1.1.1.1 from Belgium following DNS blocking order » (10/12/2026)](https://www.techzine.eu/news/infrastructure/146494/cloudflare-withdraws-1-1-1-1-from-belgium-following-dns-blocking-order/)
4. [Dev48, republication du billet Cloudflare (10/12/2026)](https://dev48.org/en/articles/cloudflares-forced-withdrawal-of-1111-from-belgium)
5. [CircleID, retrait de 1.1.1.1 de Belgique (10/12/2026)](https://circleid.com/posts/cloudflare-to-withdraw-1.1.1.1-dns-resolver-from-belgium-over-court-ordered-blocking)
6. [Cloudflare, « Quad9's withdrawal from France: A canary in the coal mine » (17/11/2026)](https://blog.cloudflare.com/quad9-withdrawal-from-france/)
7. [TorrentFreak, « Court Upholds Belgian Pirate DNS Blocking Order, OpenDNS Exit Looms » (17/09/2026)](https://torrentfreak.com/court-upholds-belgian-pirate-dns-blocking-order-opendns-exit-looms/)
8. [TorrentFreak, « DAZN Pirate IPTV Action Coincided With Massive Public DNS Blockade » (07/04/2025)](https://torrentfreak.com/dazn-pirate-iptv-action-coincided-with-massive-public-dns-blockade-250407/)
9. [TorrentFreak, « DNS Piracy Blocking Orders: Google, Cloudflare, and OpenDNS Respond Differently » (11/05/2025)](https://torrentfreak.com/dns-piracy-blocking-orders-google-cloudflare-and-opendns-respond-differently-250511/)
10. [TorrentFreak, OpenDNS quitte la Belgique (16/04/2025)](https://torrentfreak.com/opendns-quits-belgium-under-threat-of-piracy-blocks-or-fines-of-e100k-per-day-250416/)
11. [TorrentFreak, OpenDNS suspend son service en France (29/06/2024)](https://torrentfreak.com/opendns-suspends-service-in-france-due-to-canal-piracy-blocking-order-240629/)
12. [Cisco Community, rétablissement d'OpenDNS au Portugal (23/07/2024)](https://community.cisco.com:443/t5/opendns/opendns-services-have-been-restored-in-portugal/m-p/5183970)
13. [Google Public DNS, « Blocking Behavior » (consultée le 11/12/2026)](https://developers.google.com/speed/public-dns/blocking)
14. [TorrentFreak, « Cloudflare Reports Surge in Geo-Blocked Pirate Site Domains » (23/03/2026)](https://torrentfreak.com/?p=277435)
15. [TorrentFreak, « Cloudflare Keeps 1.1.1.1 Out of Piracy Blocking, Escapes Penalties in France » (08/10/2026)](https://torrentfreak.com/cloudflare-keeps-1-1-1-1-out-of-piracy-blocking-escapes-penalties-in-france/)
16. [TorrentFreak, amende AGCOM de 14 M EUR contre Cloudflare (09/01/2026, mis à jour le 12/01/2026)](https://torrentfreak.com/italy-fines-cloudflare-e14-million-for-refusing-to-filter-pirate-sites-on-public-1-1-1-1-dns/)
17. [Cloudflare, décision de Cologne rejetant le blocage via les résolveurs DNS (05/12/2023)](https://blog.cloudflare.com/latest-copyright-decision-in-germany-rejects-blocking-through-global-dns-resolvers)
18. [TorrentFreak, « Belgian Pirate Site Blocking Order Targets Cloudflare and Google, But Not Their DNS » (février 2026)](https://torrentfreak.com/?p=276978)
19. [IETF RFC 8914, Extended DNS Errors](https://www.rfc-editor.org/rfc/rfc8914.html) ; [RFC 9463, DNR](https://www.rfc-editor.org/rfc/rfc9463.html)
20. [Wifirst Tech Blog, « Quad9 quitte la France » (26/11/2026)](https://wifirst-tech-blog.web.app/post?slug=quad9-quitte-la-france-resolveur-code-en-dur)
