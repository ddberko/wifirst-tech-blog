## Des téléphones qui rendent leur adresse IPv4

Dans le hall d'un hôtel, un soir d'affluence, une bonne partie des terminaux qui rejoignent le Wi-Fi pourraient se passer d'adresse IPv4. Ils le disent eux-mêmes au réseau, dès leur toute première requête. Quand l'option n'est pas activée côté serveur, le réseau ne les écoute pas : il leur attribue une adresse quand même, comme à tout le monde.

Le 17 décembre, l'IESG (l'instance qui approuve les standards de l'Internet) a validé le mode d'emploi d'un autre fonctionnement, baptisé IPv6-mostly : des adresses IPv4 à la demande, et seulement à la demande. Le texte vise explicitement le Wi-Fi d'entreprise et le Wi-Fi public. Hôtels, résidences étudiantes, magasins, espaces invités : des parcs de terminaux qui changent chaque jour et que personne ne contrôle.

Le document est bon. Il dit quoi activer, dans quel ordre, et comment revenir en arrière. Mais il s'arrête net avant deux sujets qui font la vie d'un réseau invité : la page de connexion que voit le client en arrivant, et la capacité à retrouver qui se cachait derrière une adresse le jour où un enquêteur la réclame. L'un casse l'expérience client. L'autre engage la responsabilité de l'exploitant.

Ce sont ces deux angles morts qu'il faut traiter avant de basculer le moindre segment.

## Une réception, un groom et un texte presque normatif

Pour se représenter IPv6-mostly, pensez aux cartes-clés d'un hôtel. Pendant vingt ans, la réception en remettait une à chaque client : l'adresse IPv4. Désormais, elle demande d'abord si le client a la clé sur son téléphone. Si oui, pas de carte : il ouvre sa chambre en IPv6. Pour les quelques portes anciennes qui n'acceptent que la carte (les services restés en IPv4), un groom posté au bout du couloir ouvre à sa place. Ce groom, c'est le traducteur NAT64.

Le draft décrit très bien la réception et le groom. Il ne dit rien du vigile qui, à l'entrée, ne reconnaît que les cartes. Ni du registre où l'on note quelle porte le groom a ouverte, et pour qui.

Côté tuyauterie, [draft-ietf-v6ops-6mops-16](https://www.ietf.org/archive/id/draft-ietf-v6ops-6mops-16.txt), signé Nick Buraglio (ESnet), Ondřej Caletka (RIPE NCC) et Jen Linkova (Google), assemble trois briques qui existent depuis des années.

- **L'option 108** ([RFC 8925](https://www.rfc-editor.org/rfc/rfc8925), octobre 2020) est la question de la réception. Le terminal l'ajoute à sa demande d'adresse DHCP. Si le serveur répond avec la même option, il renonce à l'IPv4 et reste en IPv6 seul pendant un délai fixé par le réseau : 1800 secondes par défaut, 300 au minimum. Puis il repose la question.
- **PREF64** ([RFC 8781](https://www.rfc-editor.org/rfc/rfc8781)) est l'adresse du groom. Ce préfixe, annoncé dans les messages que le routeur diffuse sur le lien (les Router Advertisements, ou RA), indique au terminal comment fabriquer une adresse IPv6 pour joindre un serveur IPv4. Le draft demande de l'annoncer même si le réseau propose déjà DNS64, le résolveur qui synthétise ces adresses. RFC 9872 va dans le même sens.
- **Le CLAT** ([RFC 6877](https://www.rfc-editor.org/rfc/rfc6877)) est un second groom, logé dans le terminal, pour les applications qui ne parlent qu'IPv4. Le draft recommande de l'activer sur tout terminal qui envoie l'option 108. Il impose aux routeurs un préfixe autoconfigurable (SLAAC), pour que le CLAT dispose de sa propre adresse.

Sur DNS64, le texte reste nuancé : sous-optimal à long terme (il bute sur DNSSEC, les résolveurs personnalisés, les IPv4 codées en dur), mais utile pour faire apparaître tôt les dépendances IPv4 cachées. Côté pool, il conseille de réutiliser celui du NAT44 existant, en mode « sticky ». Toutes les sessions d'un même terminal sortent alors par la même IPv4 publique, parce que certains serveurs distants filtrent ou suivent leurs clients à l'adresse.

```mermaid
sequenceDiagram
    participant R as Routeur
    participant A as Terminal IPv6-only avec CLAT
    participant B as Terminal sans option 108
    participant D as Serveur DHCPv4
    R->>A: RA avec PREF64 et préfixe SLAAC
    R->>B: Même RA, IPv6 configuré aussi
    A->>D: DHCPDISCOVER avec option 108
    D->>A: DHCPOFFER avec option 108, attente 300 s
    Note over A: Aucun bail IPv4, le CLAT et le NAT64 prennent le relais
    B->>D: DHCPDISCOVER sans option 108
    D->>B: DHCPOFFER avec une adresse IPv4
    B->>D: DHCPREQUEST
    D->>B: DHCPACK, un bail IPv4 consommé
```
*Deux terminaux, un même réseau : seul celui qui envoie l'option 108 renonce à son bail IPv4. Les 300 secondes sont la valeur de démarrage recommandée par le draft.*

Sur la forme, le texte a quitté l'atelier. La révision 16, datée du 17 décembre, a été approuvée par l'IESG le jour même. Elle attend son tour dans la file du RFC Editor, sans numéro de RFC attribué. Elle dépend de la refonte du NAT64 stateful (draft-ietf-v6ops-rfc6146-bis-16), elle aussi en file d'attente, et l'ordre de publication des deux textes est inconnu. Notre article du 2 décembre sur RFC 10076 renvoyait encore à la révision 12 : la référence est désormais la 16.

Les relectures ont laissé des traces. Benjamin Kaduk, en revue sécurité, jugeait excessif de présenter un filtrage par adresse IP comme un mécanisme d'autorisation : le terme a disparu de la révision 16. Il demandait aussi de nommer les systèmes qui activent l'option 108 sans possibilité de refus. La révision 16 en dresse le tableau en annexe. Magnus Westerlund, en revue transport, pointait le pair-à-pair et les protocoles rétifs au NAT ; la section 7.3 cite SCTP, DCCP, IPsec sans encapsulation UDP et le multicast.

Dernier point, qui compte pour les achats : le statut visé est Informational. Pete Resnick, en revue applicative, s'est demandé si c'était le bon choix, tant le texte se lit comme un recueil de bonnes pratiques (BCP). Ses MUST et ses SHOULD n'ont donc pas force de norme. Un cahier des charges peut s'y référer, pas l'imposer comme un standard.

## Ceux qui ne demandent rien

Un réseau Wi-Fi invité (SSID) en IPv6-mostly accueille trois populations. Les terminaux IPv4-only font leur DHCPv4 comme avant. Les dual-stack qui n'envoient pas l'option 108 reçoivent IPv4 et IPv6. Seuls ceux qui envoient l'option renoncent à l'IPv4, CLAT en bandoulière.

Le 2 décembre, nous avions cité la part de terminaux qui demandent l'option sur le campus de la [Ruhr-Universität Bochum](https://www.dfn.de/wp-content/uploads/2023/10/IPv6-Mostly_DFNBT80_v2.pdf). L'autre colonne parle davantage à un exploitant. Sur neuf semaines de 2023, 3 022 adresses MAC ne l'ont pas demandée : 1 932 Windows, 243 Apple, 191 Android, 128 Samsung, 117 Huawei, 102 Linux. Et quatre aspirateurs Roomba. Windows pèse donc 64 % des non-demandeurs (calcul de l'auteur). Un site, un segment, des MAC distinctes plutôt que des appareils simultanés, des données de 2023 : c'est un ordre de grandeur, pas une prévision.

Windows bouge pourtant. [Microsoft annonce](https://techcommunity.microsoft.com/blog/networkingblog/windows-clat-is-now-generally-available/4566348) depuis le 27 octobre la disponibilité générale de son CLAT sur Windows 11 25H2, à partir du build 26200.9550, avec une découverte qui passe notamment par l'option 108 et PREF64. Rien n'est annoncé pour Windows Server. L'annexe du draft indique que Windows active l'option 108 si le CLAT est activé. Or un commentaire non officiel sous le billet affirme que le CLAT est désactivé par défaut. Je ne tranche pas sans test. Mais rien ne permet d'affirmer que les portables des clients d'un hôtel arrivent en IPv6-only : partez du principe inverse.

Les mobiles posent le problème opposé. Sur Android, iOS et macOS, l'option 108 n'est pas configurable : ces systèmes basculent dès que le serveur l'active. Seuls Linux (via NetworkManager) et ChromeOS laissent la main. La décision se prend donc côté réseau, sans opt-out par terminal. Excellent pour l'adoption, mauvais pour le retour arrière.

Reste le trafic entre voisins. Un hôte IPv4-only ne peut pas ouvrir de connexion vers un hôte IPv6-only sans règle de traduction explicite : un téléviseur IPv4-only et un téléphone IPv6-only ne se voient plus. Le draft estime que ce point « is not a concern » quand l'isolation client est active, ce qui est souvent le cas en Wi-Fi public. Sans isolation, tout le lien doit être dual-stack ou IPv6-only. Traduction hôtelière : la chambre où le client projette son téléphone sur la télé n'est pas une bonne candidate.

![INLINE 1](https://storage.googleapis.com/wifirst-tech-blog.firebasestorage.app/images/ipv6-mostly-6mops-portail-captif-journalisation-inline-1.png)
*Trois populations sur un même Wi-Fi invité : la majorité parle IPv6, quelques terminaux anciens restent attachés à IPv4.*

## Le portail captif, premier angle mort

Un client rejoint le Wi-Fi de l'hôtel et attend la page de connexion. Elle ne vient pas. Son téléphone a pourtant fait exactement ce que les standards lui demandent.

Cherchez le mot captive dans la révision 16 : zéro occurrence. [RFC 8910](https://www.rfc-editor.org/rfc/rfc8910), qui standardise la façon dont un réseau annonce son portail, n'est pas citée non plus. Cette RFC de septembre 2020 prévoit trois canaux : l'option DHCPv4 114, l'option RA de type 37 et l'option DHCPv6 103. En IPv4, le client est censé réclamer l'option 114 dans son DHCPREQUEST, le message qui confirme l'adresse proposée. Or RFC 8925 dit justement qu'un client à option 108 ne doit pas réclamer cette adresse (SHOULD NOT). En principe, pas de DHCPREQUEST, donc. Le serveur peut envoyer l'option 114 spontanément, mais rien ne l'y oblige.

**Analyse de l'auteur, à valider en laboratoire.** Un terminal IPv6-only risque de ne jamais recevoir l'adresse du portail par DHCPv4. La parade existe déjà dans RFC 8910, qui prévoit le cas des clients IPv6-only : annoncer aussi cette adresse dans les RA (type 37) ou en DHCPv6 (option 103). Le draft est muet, et je n'ai vu aucun retour terrain qui confirme ou infirme ce scénario.

Deux autres vérifications en découlent, toujours de mon fait. D'abord, la zone accessible avant authentification (le walled garden) doit laisser passer le préfixe NAT64 et le résolveur DNS64. Sinon, ni le portail ni les sondes de détection des systèmes d'exploitation ne répondent. À tester famille d'OS par famille d'OS, en IPv6-only.

Ensuite, la passerelle. Ici, le draft nomme le risque (§7.4.8) : les contrôles d'admission qui ont des « hard dependencies on the assignment of IPv4 addresses ». Certaines passerelles rattachent la session au couple IPv4 + MAC, appris en écoutant les échanges DHCP (DHCP snooping). Un terminal sans bail IPv4 leur échappe. Faute de documentation constructeur publique sur ce point, c'est une question à poser à chaque fournisseur, par écrit.

Dans l'image de départ, le vigile ne reconnaît que les cartes. Le client n'en a pas, parce que la réception lui a dit qu'il n'en avait pas besoin.

![INLINE 2](https://storage.googleapis.com/wifirst-tech-blog.firebasestorage.app/images/ipv6-mostly-6mops-portail-captif-journalisation-inline-2.png)
*Le portail captif reste pensé pour un monde où chaque client reçoit une IPv4. En IPv6-mostly, il faut lui ouvrir une autre porte.*

## Sur le lien, le PREF64 devient une cible

Un équipement malveillant qui annonce un faux PREF64 peut détourner le trafic IPv4 de tous les terminaux IPv6-only. Vers un trou noir, ou vers un traducteur qu'il contrôle. La section sécurité du draft le dit sans détour : déni de service ou interception. La parade tient en deux réflexes, PREF64 annoncé en RA et RA Guard (RFC 6105) activé sur les points d'accès (AP) et les switchs. J'y ajoute une règle d'hygiène : une seule source de RA légitime par VLAN.

Piège plus discret : le nombre d'adresses par terminal. Un appareil IPv6-only porte une adresse link-local, une temporaire (RFC 8981), une stable, plus celle de son CLAT. Or des AP et des switchs plafonnent le nombre d'adresses IPv6 suivies par MAC. Le draft suggère une alerte syslog quand la limite est atteinte (§7.4.3). Le symptôme probable, selon moi, est sournois : un terminal connecté dont seules certaines applications échouent.

Si vous avez suivi notre article sur RFC 10076 et annoncé un préfixe ULA (adresses privées IPv6) sur le même lien, notez que Bochum a vu macOS choisir au hasard le préfixe de son CLAT, ULA compris. Enfin, tout paquet IPv4 de plus de 1260 octets est fragmenté, ou rejeté si la fragmentation est interdite. À surveiller.

## Le registre du groom : la journalisation que personne n'a écrite

Une réquisition arrive : une adresse IPv4 publique, un port, une minute précise. C'est tout ce que le serveur distant a vu. Sur un Wi-Fi classique, l'exploitant remonte du journal NAT au bail DHCP, puis à l'adresse MAC. En IPv6-mostly, une partie des terminaux n'a jamais eu de bail IPv4.

Le draft 6mops ne traite aucune journalisation de traduction. Son seul syslog est l'alerte sur la limite d'adresses par MAC. Il faut chercher ailleurs. Le draft rfc6146-bis-16 (§6.7 et §6.8) renvoie au §4 de [RFC 6888](https://www.rfc-editor.org/rfc/rfc6888) et à RFC 8158, qui encadre l'export des événements NAT au format IPFIX (le standard d'export de flux). Il note qu'un NAT64 à ports mutualisés produit des journaux plus gros, un coût « to be balanced considering local logging regulations ».

RFC 6888 (BCP 127, avril 2013), écrite pour les NAT d'opérateurs (CGN, carrier-grade NAT), pose deux garde-fous. Son exigence REQ-12 : « A CGN SHOULD NOT log destination addresses or ports unless required to do so for administrative reasons ». Son exigence REQ-14 : « A CGN's port allocation scheme SHOULD minimize log volume ». On journalise la source et l'heure, pas la navigation.

Côté français, la [CNIL](https://www.cnil.fr/fr/fournir-un-acces-internet-public-quelles-obligations) range les hôtels, bars, restaurants et cafés parmi les organismes qui fournissent un accès internet au public. Données techniques (adresse IP et port associé, identifiants d'appareil) : un an. Données de sécurité des réseaux : trois mois au plus. Identité civile : cinq ans, et seulement si l'organisme a choisi d'identifier ses utilisateurs. Le [décret 2021-1361](https://arcep.fr/fileadmin/cru-1714402758/reprise/textes/decrets/2021/Decret_2021-1361_211021.pdf), article R. 10-13 IV 1°, vise « L'adresse IP attribuée à la source de la connexion et le port associé ». Le texte cité est la version d'origine de 2021 ; la version consolidée est à vérifier sur Légifrance.

**Analyse de l'auteur, à faire valider par un juriste.** La chaîne de preuve s'allonge. L'IPv4 et le port publics, plus l'horodatage, mènent à l'adresse IPv6 du terminal via le journal NAT64. L'adresse IPv6 mène à la MAC, la MAC à la session du portail. Le maillon fragile est le deuxième. Avec SLAAC et les adresses temporaires de RFC 8981, il n'existe aucun bail DHCPv6, donc aucun journal DHCP qui relie IPv6 et MAC. Il faut exporter, horodatées, les tables de voisins des routeurs ou les tables clients des AP.

```mermaid
flowchart LR
    A["Réquisition : IPv4 publique, port, horodatage"] --> B["Journal NAT64 : IPv4:port vers IPv6 du terminal"]
    B --> C["Table de voisins ou table clients de l'AP : IPv6 vers MAC"]
    C --> D["Session du portail captif"]
    D --> E["Identité civile, si collectée"]
    B -.- F["IP, port, identifiants d'appareil : 1 an selon la CNIL"]
    C -.- F
    C -.- G["Maillon fragile : SLAAC et adresses temporaires, aucun bail DHCPv6"]
    D -.- H["Durée à arbitrer avec un juriste"]
    E -.- I["5 ans, uniquement si l'exploitant identifie"]
    style A fill:#2b3a42,stroke:#00a8cc,stroke-width:2px,color:#fff
    style G fill:#4a2b2b,stroke:#cc0000,stroke-width:2px,color:#fff
```
*Remonter une réquisition en IPv6-mostly. Lecture de l'auteur, à valider juridiquement : le draft 6mops ne décrit aucun de ces maillons.*

Deux questions restent ouvertes. Quelle adresse est « attribuée à la source » au sens du décret : l'IPv6 du terminal, ou l'IPv4 traduite ? Dans le doute, je conserverais les deux maillons. Et la qualité d'opérateur au sens de l'article L34-1 pour un hôtel : la CNIL l'affirme, mais je n'ai pas relu le texte légal.

![INLINE 3](https://storage.googleapis.com/wifirst-tech-blog.firebasestorage.app/images/ipv6-mostly-6mops-portail-captif-journalisation-inline-3.png)
*Du bloc IPv4 public jusqu'au terminal : chaque maillon de la chaîne doit être journalisé, horodaté et conservé.*

## Moins de baux, pas forcément moins d'adresses publiques

On vous vendra IPv6-mostly comme une économie d'IPv4. Le draft lui-même tempère, en §5.1.1 : « reduction of public IPv4 address consumption is only realized if the network assigns public IPv4 addresses directly to endpoints ». Or un Wi-Fi invité distribue le plus souvent des adresses privées (RFC 1918) derrière un NAT. Le gain porte alors sur l'espace privé : « negligible » pour un petit réseau, significatif pour un grand campus ou un datacenter, selon le texte.

Le traducteur, lui, ne disparaît pas. Selon le draft, le NAT64 remplace essentiellement le NAT44 pour une partie des flux : il change de nom, pas de rôle. Pour réduire réellement les préfixes existants, il faut renuméroter. Le texte n'avance aucun chiffre d'économie, et Bochum mesure une intention (une option demandée), pas des adresses rendues.

**Analyse de l'auteur.** Ce qui baisse à coup sûr, c'est le nombre de baux DHCPv4 actifs par segment. L'effet sur les IPv4 publiques de sortie dépend du pool NAT, partagé entre NAT44 et NAT64 : il peut être nul. Le gain mesurable, c'est la taille des préfixes DHCPv4 après renumérotation. La formule à suivre sur chaque segment, avant toute promesse commerciale : baux évités au pic ≈ terminaux simultanés × part des DHCPDISCOVER portant l'option 108, mesurée chez vous et pas à Bochum.

Dernier paradoxe, relevé par Bochum : le pool DHCPv4 ne doit jamais être vide. Sans adresse libre, pas de DHCPOFFER, donc pas d'option 108 en retour. Pour économiser des IPv4, il faut en garder en réserve.

## Déployer segment par segment, marche arrière enclenchée

Le draft (§6.2) découpe le déploiement en trois étapes, sous-réseau par sous-réseau :

1. **Annoncer PREF64 et/ou activer DNS64.** En cas de problème, le retour arrière concerne tout le sous-réseau.
2. **Activer l'option 108 sur le serveur DHCPv4.** Android, iOS et macOS basculent aussitôt. Retour arrière, là encore, à l'échelle du sous-réseau.
3. **Activer l'option terminal par terminal**, sur les postes gérés.

Pour l'étape 2, le draft (§6.3) recommande de démarrer à 300 secondes, puis d'allonger. Concrètement : si vous retirez l'option 108 à 14 h 00, les derniers terminaux IPv6-only redemandent une IPv4 avant 14 h 05. Au défaut de 1800 secondes, le sous-réseau resterait bancal jusqu'à une demi-heure. Le prix : un DHCPDISCOVER par client toutes les 300 secondes, six fois la fréquence par défaut (calcul de l'auteur). « Administrators are advised to monitor this load », prévient le texte. Bochum, pour mémoire, tournait à 3600 secondes sur un serveur Kea.

Deux réglages serveur à vérifier au passage. RFC 8925 demande de ne pas honorer le Rapid Commit (l'échange DHCP raccourci) quand la réponse porte l'option 108. Et le pool, on l'a vu, ne doit jamais se vider.

Pour qui a réellement besoin d'IPv4 natif, le draft (§6.1) prévoit un SSID de repli dual-stack, masqué et authentifié, qu'il suggère de changer entre deux événements récurrents. Pour un hôtel qui accueille des séminaires, c'est l'outil naturel : on remet le repli à l'organisateur, pas à tout le hall.

Reste une zone grise pour les sites qui hébergent des services internes en adressage privé. Le draft privilégie le préfixe NAT64 standard (le WKP, well-known prefix, 64:ff9b::/96) pour sa lisibilité, tout en rappelant que RFC 6052 l'interdit pour traduire des IPv4 privées ou partagées. Bochum le déconseille aussi dans ce cas. Le draft qui assouplirait la règle (draft-ietf-v6ops-nat64-wkp-1918-14, daté du 20 décembre) arrive en fin d'approbation, sans être publié. Ma lecture : d'ici là, ne comptez pas sur le WKP pour joindre un serveur interne en RFC 1918.

Le reste est affaire de discernement par verticale. La grille ci-dessous est la mienne, pas celle du draft :

| Verticale | Segment candidat | Hors périmètre ou dual-stack | Indicateur d'acceptation |
|---|---|---|---|
| Hôtellerie | Wi-Fi clients avec isolation active | Chambres où le client projette vers la TV sans isolation | Taux d'affichage du portail par famille d'OS |
| Résidence étudiante | Wi-Fi résidents avec isolation | Consoles, VPN qui coupent IPv6, partage de connexion : SSID de repli | Tickets support par OS |
| Retail | Wi-Fi invité clients | TPE (terminaux de paiement), scanners et IoT IPv4-only | Zéro incident sur les segments exclus |
| Entreprise | Postes gérés, CLAT testé (étape 3) | Postes dont le VPN détourne IPv6, Windows Server | Part des postes gérés en IPv6-only sans ticket |

## Ma position : tester en janvier, sans attendre le numéro

Je n'attendrais pas le numéro de RFC. Le texte est approuvé, il n'appelle aucune action de l'IANA (le registre des paramètres d'Internet), et il a été relu par les directorats sécurité, transport, applications, DNS et Internet. Le fond ne devrait plus bouger. C'est un pari, pas une certitude.

En revanche, je n'activerais l'option 108 sur aucun segment invité sans trois preuves :

1. **Le portail s'affiche** sur chaque famille d'OS en IPv6-only, avec son adresse annoncée en RA (type 37) ou en DHCPv6 (option 103).
2. **Une réquisition simulée se remonte de bout en bout** : IPv4 et port, horodatage, IPv6, MAC, session.
3. **Le retour arrière est répété** à 300 secondes, charge DHCPv4 mesurée.

Pourquoi s'imposer tout ça si l'économie d'IPv4 est mince ? Parce que le vrai gain n'est pas comptable. IPv6-mostly fait d'IPv4 une exception mesurée plutôt qu'un défaut silencieux. Il fait remonter les dépendances IPv4 tant qu'IPv4 existe encore comme filet. Mieux vaut les découvrir sur un segment piloté, avec un délai de 300 secondes, que le jour où l'on n'aura plus le choix.

Côté achats, cinq exigences à écrire noir sur blanc :

- **Serveur DHCPv4** : option 108 réglable par segment, Rapid Commit maîtrisé, métriques de charge.
- **Contrôleur Wi-Fi et switchs** : RA Guard, plafond d'adresses IPv6 par MAC configurable avec alerte, isolation client.
- **Portail captif** : session sans bail IPv4, adresse annoncée par RA ou DHCPv6, walled garden compatible NAT64 et DNS64.
- **NAT64** : pool partagé avec le NAT44 en mode sticky, export IPFIX des événements, pas de journalisation des destinations hors obligation légale.
- **Traçabilité** : export horodaté des tables de voisins ou des tables clients des AP.

Le draft, Informational, n'imposera rien de tout cela à votre place : c'est au contrat de le faire. À surveiller en 2027 : le numéro de RFC, l'ordre de publication avec rfc6146-bis, le sort du draft sur le WKP et les adresses privées, et l'état réel du CLAT Windows sur les parcs que vous accueillez.

IPv6-mostly ne supprime pas le groom. Il le rend invisible. Et un traducteur invisible qu'on ne sait pas journaliser, ce n'est pas une économie : c'est une dette.

## Sources

1. draft-ietf-v6ops-6mops-16, IPv6-mostly Networks: Deployment and Operations Considerations (17 décembre 2026) — https://www.ietf.org/archive/id/draft-ietf-v6ops-6mops-16.txt — Datatracker : https://datatracker.ietf.org/doc/draft-ietf-v6ops-6mops/
2. Datatracker, API et historique du draft, consultés le 21 décembre 2026 — https://datatracker.ietf.org/api/v1/doc/document/draft-ietf-v6ops-6mops/ et https://datatracker.ietf.org/doc/draft-ietf-v6ops-6mops/history/
3. Revue ARTART, P. Resnick, révision 12 (11 novembre 2026) — https://datatracker.ietf.org/doc/review-ietf-v6ops-6mops-12-artart-lc-resnick-2026-11-11/
4. Revue SECDIR, B. Kaduk, révision 12 (15 novembre 2026) — https://datatracker.ietf.org/doc/review-ietf-v6ops-6mops-12-secdir-lc-kaduk-2026-11-15/
5. Revue TSVART, M. Westerlund, révision 12 (9 novembre 2026) — https://datatracker.ietf.org/doc/review-ietf-v6ops-6mops-12-tsvart-lc-westerlund-2026-11-09/
6. RFC 8925, IPv6-Only Preferred Option for DHCPv4 (octobre 2020) — https://www.rfc-editor.org/rfc/rfc8925
7. RFC 8781, Discovering PREF64 in Router Advertisements (avril 2020) — https://www.rfc-editor.org/rfc/rfc8781
8. RFC 6877, 464XLAT (avril 2013) — https://www.rfc-editor.org/rfc/rfc6877
9. RFC 8910, Captive-Portal Identification in DHCP and RAs (septembre 2020) — https://www.rfc-editor.org/rfc/rfc8910
10. RFC 10076, Prioritizing Known-Local IPv6 ULAs Through Address Selection Policy (novembre 2026) — https://www.rfc-editor.org/info/rfc10076
11. draft-ietf-v6ops-rfc6146-bis-16, Stateful NAT64 (4 septembre 2026) — https://datatracker.ietf.org/doc/draft-ietf-v6ops-rfc6146-bis/
12. RFC 6888 (BCP 127), Common Requirements for CGNs (avril 2013) — https://www.rfc-editor.org/rfc/rfc6888
13. draft-ietf-v6ops-nat64-wkp-1918-14 (20 décembre 2026) — https://datatracker.ietf.org/doc/draft-ietf-v6ops-nat64-wkp-1918/
14. RFC 9872, Recommendations for Discovering IPv6 Prefix Used for IPv6 Address Synthesis (septembre 2025) — https://www.rfc-editor.org/info/rfc9872
15. Ruhr-Universität Bochum (R. Därmann), Einsatz von IPv6-Mostly im Campus-Netz, slides DFN (données du 31 août au 1er novembre 2023) — https://www.dfn.de/wp-content/uploads/2023/10/IPv6-Mostly_DFNBT80_v2.pdf
16. Microsoft Tech Community, Windows CLAT is now generally available (27 octobre 2026) — https://techcommunity.microsoft.com/blog/networkingblog/windows-clat-is-now-generally-available/4566348
17. CNIL, Fournir un accès internet public : quelles sont vos obligations ? (17 juillet 2024) — https://www.cnil.fr/fr/fournir-un-acces-internet-public-quelles-obligations
18. Décret n° 2021-1361 du 20 octobre 2021 (JORF du 21 octobre 2021), copie ARCEP — https://arcep.fr/fileadmin/cru-1714402758/reprise/textes/decrets/2021/Decret_2021-1361_211021.pdf

_Vues personnelles, pas position Wifirst._
