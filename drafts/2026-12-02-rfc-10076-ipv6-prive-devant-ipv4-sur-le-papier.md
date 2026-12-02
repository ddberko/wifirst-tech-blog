## Une imprimante, trois adresses, et un choix que personne ne pilote

Dans le hall d'une résidence étudiante, une imprimante partagée attend ses travaux du soir. Dans les étages, plusieurs centaines d'ordinateurs portables, de téléphones et d'enceintes connectées vont chercher à la joindre, et chacun choisira seul le chemin qu'il emprunte. Ni le gestionnaire du site ni l'opérateur qui fournit le Wi-Fi n'ont la main sur ce choix : il est codé dans le système d'exploitation de chaque terminal, selon une table de préférences dont la version standard date de 2012.

Cette table avait un défaut gênant. Elle classait les adresses IPv6 privées (les ULA, l'équivalent IPv6 des 10.x.x.x et 192.168.x.x d'IPv4) derrière n'importe quelle adresse IPv4. Impossible, dans ces conditions, de s'appuyer sur elles pour organiser la sortie progressive d'IPv4 : les terminaux qui suivaient la norme leur préféraient le vieux protocole.

Fin novembre 2026, l'IETF, l'organisme qui normalise les protocoles d'Internet, a publié le [RFC 10076](https://www.rfc-editor.org/rfc/rfc10076.txt) pour corriger cette incohérence. Pour qui opère des réseaux partagés (hôtels, résidences, campus, magasins, flottes d'objets connectés), c'est une bonne nouvelle de fond. C'est aussi un bénéfice différé, et le texte l'admet lui-même : le correctif vit dans les terminaux, pas dans le réseau.

Ma position tient en deux phrases. Préparez le réseau dès maintenant. Ne bâtissez aucun plan de sortie d'IPv4 qui suppose que vos clients se comportent déjà ainsi.

## 2012 : le standard qui composait le numéro public pour appeler la chambre voisine

Quand un terminal veut joindre un service, le DNS lui renvoie souvent plusieurs adresses : une IPv4, une IPv6 publique, parfois une IPv6 privée. Il doit choisir sa destination, puis l'adresse source qu'il utilisera pour y aller. Depuis septembre 2012, c'est le RFC 6724 qui encadre ce choix, avec une table de politique par défaut.

Chaque famille d'adresses y reçoit deux valeurs. La précédence classe les destinations : plus elle est haute, plus l'adresse est préférée. Le label sert à apparier une source et une destination de même nature, pour éviter par exemple de partir d'une adresse privée vers une adresse publique.

Imaginez le standard téléphonique d'un hôtel. Pour joindre la chambre 214, il dispose de deux options : le poste interne à trois chiffres, ou le numéro public de l'hôtel, qui sort sur le réseau national avant de revenir dans le bâtiment. N'importe quel réceptionniste composerait le poste interne. La table de 2012, elle, composait le numéro public.

Les chiffres d'origine parlent d'eux-mêmes. L'IPv6 publique (GUA, pour Global Unicast Address) est à 40. IPv4 est à 35. Le vieux mécanisme 6to4, qui transporte de l'IPv6 dans des tunnels IPv4, est à 30. Les ULA (préfixe fc00::/7) sont à 3. Trois : sous IPv4, et même sous 6to4.

Une paire IPv4-IPv4 battait donc une paire ULA-ULA, y compris entre deux machines du même étage. Le RFC 10076 le formule sans détour dans sa section 1.1 : avec cette table, les ULA ne sont « not a viable option for dual-stack networking transition planning ». Autrement dit, impossible de les utiliser pour planifier une transition sur un réseau qui fait tourner IPv4 et IPv6 en parallèle.

```mermaid
flowchart LR
  subgraph AVANT["RFC 6724 (2012)"]
    direction TB
    a1["::1 = 50"] --> a2["GUA ::/0 = 40"] --> a3["IPv4 = 35"] --> a4["6to4 = 30"] --> a5["ULA fc00::/7 = 3"]
  end
  subgraph APRES["RFC 10076 (novembre 2026)"]
    direction TB
    b1["::1 = 50"] --> b2["ULA known-local = 45 (label 14)"] --> b3["GUA ::/0 = 40"] --> b4["ULA générique = 30 (label 13)"] --> b5["IPv4 = 20"] --> b6["6to4 / Teredo = 5"]
  end
```
*Précédence par défaut des destinations, avant et après : plus la valeur est haute, plus l'adresse est préférée par un terminal conforme.*

## Une nouvelle marche en haut de l'échelle

Le RFC 10076 est un texte de Standards Track signé par N. Buraglio (ESnet), T. Chown (Jisc) et J. Duncan (Tachyon Dynamics). Il met à jour le RFC 6724 en modifiant trois lignes de la table et en ajoutant une quatrième :

- les ULA génériques passent de 3 à 30, soit dix fois plus ;
- IPv4 descend de 35 à 20 ;
- 6to4 chute de 30 à 5, au niveau de Teredo, un autre tunnel historique (le RFC 7526 de 2015 avait déprécié l'anycast des relais 6to4, pas le préfixe 2002::/16 lui-même) ;
- une ligne apparaît pour les ULA dits known-local : précédence 45, label dédié 14.

Le détail qui compte : ce n'est pas seulement l'ULA qui monte, c'est IPv4 qui descend. C'est la combinaison des deux qui place fc00::/7 (30) au-dessus d'IPv4 (20). Symboliquement, la table par défaut dit enfin qu'IPv4 est un repli, pas un choix naturel.

![INLINE 1](https://storage.googleapis.com/wifirst-tech-blog.firebasestorage.app/images/rfc-10076-ipv6-prive-devant-ipv4-sur-le-papier-inline-1.png)
*Une marche insérée au sommet, une autre remontée au-dessus d'IPv4 : le RFC 10076 réordonne l'échelle de préférence des adresses.*

### Qu'est-ce qu'un ULA known-local ?

C'est la vraie nouveauté du texte. Un ULA known-local est un préfixe privé que le terminal a des raisons concrètes de considérer comme local. Le RFC ne s'intéresse qu'à la moitié de l'espace ULA réservée aux préfixes générés localement, fd00::/8. Le terminal déduit ces préfixes de trois sources : ses propres adresses d'interface, les préfixes annoncés sur le lien, et les routes ULA annoncées explicitement.

Ces deux dernières sources passent par les annonces de routeur (RA, Router Advertisements), les messages par lesquels un routeur IPv6 se présente aux terminaux. Elles transportent des PIO (Prefix Information Options, les préfixes servant à l'autoconfiguration) et parfois des RIO (Route Information Options, définies par le RFC 4191, qui annoncent une route vers un préfixe).

Les règles d'insertion de la section 3.3, résumées dans le schéma ci-dessous, sont strictes. Le RIO est la source préférée, mais il ne compte que s'il fait /40 ou plus et si l'hôte est de Type C, c'est-à-dire capable de traiter les RIO. Un PIO ou une adresse d'interface ajoutent un /48 supposé. Les RIO et PIO d'une annonce qui porte le flag SNAC Router (RFC 10075, octobre 2026), signe d'un petit routeur d'extrémité auto-configuré, sont ignorés pour ce calcul. Enfin, le retrait suit la validité des RIO et PIO : le RFC ne fixe aucune durée de vie propre.

Côté terminal, l'insertion « MUST default to on ». Sa désactivation « SHOULD be supported », et les outils d'affichage de la table « MUST show all currently inserted known-local ULA prefixes ». Bonne nouvelle pour le support : on saura au moins ce que le terminal croit local.

```mermaid
flowchart TD
  RA["RA reçu"] --> S{"Flag SNAC Router ?"}
  S -->|"oui"| X["RIO/PIO ignorés (règle 1)"]
  S -->|"non"| R{"Option portée par le RA"}
  R -->|"RIO fd00::/8, /40 ou plus (hôte Type C)"| L["Ajout du préfixe annoncé (règle 3)"]
  R -->|"PIO fd00::/8"| P["Ajout avec /48 supposé (règle 4)"]
  ADR["Adresse ULA fd00::/8 sur l'interface"] --> P2["Ajout avec /48 supposé (règle 5)"]
  L --> T["Table de politique : précédence 45, label 14 (règle 6)"]
  P --> T
  P2 --> T
  T --> E["Retrait si RIO/PIO invalide ou adresse retirée (règle 7)"]
```
*Comment un terminal conforme construit sa liste de préfixes known-local, d'après la section 3.3 du RFC 10076.*

### Ce que la nouvelle table ne fait pas

Le RFC illustre son intention avec des exemples (sections 5.3 à 5.5). Entre deux hôtes A et B qui possèdent chacun une ULA known-local et une GUA, la paire ULA gagne : labels identiques, précédence 45 contre 40. Mais si A parle à un hôte C dont l'ULA n'est pas known-local, c'est la paire GUA qui l'emporte.

Retenez donc ceci. La préférence de l'ULA sur l'IPv6 publique ne vaut que vers des destinations known-local, et seulement sur un client conforme. Pour un ULA quelconque, la GUA reste devant (30 contre 40). Et pour l'accès Internet de vos clients, rien ne change : la GUA et la traduction NAT64 (qui permet à un client IPv6 de joindre un serveur resté en IPv4) restent le chemin principal, les ULA ne l'aident en rien.

Le piège de la section 5.5 mérite d'être affiché au mur de l'équipe d'exploitation. Un hôte qui n'a qu'une source ULA face à une destination GUA préfère encore IPv4 s'il en dispose, parce que les labels ne s'apparient pas. Un site en NAT44 (le NAT IPv4 classique) doté d'un IPv6 uniquement privé reste donc un site IPv4 pour tout ce qui vise une adresse publique. Et Happy Eyeballs (RFC 8305), qui bascule silencieusement vers le protocole qui répond, masquera l'échec, et avec lui vos erreurs de configuration.

### La Rule 5.5, ou la mémoire du routeur

Deuxième changement, plus discret : la Rule 5.5. Attention, elle ne concerne pas la destination mais la sélection de l'adresse source. Un terminal qui possède plusieurs adresses doit préférer celle dont le préfixe a été annoncé par le routeur qu'il utilise comme prochain saut.

Le RFC 6724 en exemptait les hôtes. Le RFC 10076 supprime l'exception : il « elevates the requirement to prefer addresses in a prefix advertised by a next-hop router to a requirement for all nodes ». Chaque hôte doit donc mémoriser quel routeur a annoncé quel préfixe (RFC 8028), ce que les modèles d'hôte classiques n'exigeaient pas. Sur un lien servi par deux routeurs, c'est la condition pour qu'un paquet sorte avec une source cohérente avec la passerelle empruntée.

## Le correctif vit dans le terminal, pas dans le réseau

Un opérateur peut tout faire correctement (préfixes propres, annonces impeccables, filtrage en bordure) et voir ses clients continuer à passer par IPv4 pendant des années. Ce n'est pas du pessimisme. C'est écrit dans le RFC.

Section 8 : « the updates defined in this document will likely take several years to become common enough for consistent behavior within most operating systems. » Les auteurs enfoncent le clou : « At the time of writing, it has been over 10 years since [RFC6724] has been published, but we continue to see existing commercial and open source operating systems exhibiting behavior defined in [RFC3484] or other behavior. » Autrement dit, la table de 2012 elle-même n'est toujours pas universelle.

Le réseau n'a aucun levier pour accélérer. Le RFC le reconnaît : « policy table changes cannot be signaled by any currently deployed network mechanism ». L'option DHCPv6 du RFC 7078, conçue pour pousser une table aux terminaux, compte « few if any implementations ». Et le texte met à part les équipements industriels (OT/ICS), dont les cycles de vie sont très longs.

Côté éditeurs, le constat est net. Au 2 décembre 2026, je n'ai trouvé aucune implémentation documentée du RFC 10076 par un système d'exploitation : ni note de version, ni ticket, ni test indépendant. Côté Apple, les seuls échanges publics trouvés, sur les forums développeurs, portent sur Happy Eyeballs. Le RFC ne nomme d'ailleurs ni Windows, ni macOS, ni Linux, ni Android. La version d'octobre 2023 du draft évoquait des « demonstrated and easily repeatable operational examples », sans nommer de système ni fournir de mesure. Je n'en tire donc aucune conclusion sur tel ou tel OS : la seule réponse honnête aujourd'hui, c'est le test.

### Deux générations de conducteurs au même carrefour

Le RFC 10076 ressemble à une réforme du code de la route qui ne s'appliquerait qu'aux voitures sorties d'usine après sa publication. Pendant des années, deux générations de conducteurs vont se croiser au même carrefour avec des règles de priorité différentes.

La section 10 nomme les deux faces du problème. D'un côté, la précédence mixte du RFC 6724 est « a potential security issue, given that an operator may expect ULAs to be used when in practice private addresses are used instead » : l'exploitant croit que ses ULA circulent, alors que ce sont des adresses IPv4 privées. De l'autre, des hôtes qui suivent des tables différentes produisent un « inconsistent behavior for communications initiated in each direction ». Quand un client à jour initie vers un service local, le trafic passe par l'ULA known-local. Quand le service ou un client ancien initie dans l'autre sens, il peut passer par la GUA ou par IPv4. Même réseau, deux chemins, et un dépannage qui dépend de qui a parlé en premier.

Éric Vyncke, alors directeur de secteur à l'IESG (l'instance qui valide les standards de l'IETF), l'avait pointé en juin 2025. Son vote d'abstention, non bloquant, contient cette phrase : « I still cannot support it ». Il n'était convaincu ni par la préférence ULA sur IPv4 ni par l'usage d'ULA quand une GUA est disponible, et soulignait la difficulté de dépanner un échange entre un hôte RFC 6724 et un hôte à table mise à jour. Il s'est abstenu pour ne pas aller contre le groupe de travail et le Last Call (la consultation finale de l'IETF). Mohamed Boucadair, qui demandait notamment de justifier l'exception SNAC, a retiré son objection bloquante le même mois.

Pour mesurer l'hétérogénéité d'un parc réel, un des rares jeux de données publics vient de la [Ruhr-Universität Bochum](https://www.dfn.de/wp-content/uploads/2023/10/IPv6-Mostly_DFNBT80_v2.pdf). Sur un segment Wi-Fi de campus à portail captif, entre fin août et début novembre 2023 (neuf semaines), 10 794 appareils distincts ont été observés. 7 772 d'entre eux (72 %) demandaient l'option DHCP 108, par laquelle un terminal signale qu'il sait fonctionner sans IPv4 (RFC 8925). Selon l'empreinte des appareils (Fingerbank), les 3 022 autres (28 %) mêlaient PC Windows, terminaux Apple et Android, machines Linux… et quatre aspirateurs Roomba.

Ces chiffres ne mesurent pas le comportement vis-à-vis des ULA : un seul site, un seul segment, des données de 2023. Rien ne permet de les extrapoler à un hôtel en 2026. Ils rappellent seulement une évidence de terrain. Sur un réseau ouvert, on ne choisit pas son parc : il arrive avec les valises.

## Réseaux partagés : le known-local que vous n'avez pas annoncé

![INLINE 2](https://storage.googleapis.com/wifirst-tech-blog.firebasestorage.app/images/rfc-10076-ipv6-prive-devant-ipv4-sur-le-papier-inline-2.png)
*Deux portées pour deux familles d'adresses : l'ULA doit rester dans le bâtiment, la GUA sort vers Internet, et la bordure filtre ce qui ne doit pas fuir.*

Ce qui suit est mon analyse du texte, pas une affirmation du RFC. Elle mérite d'être validée en labo avant d'être traitée comme une certitude.

Un résident branche dans sa chambre un routeur personnel qui annonce un préfixe ULA. Sur un client conforme au RFC 10076 connecté au même segment, ce préfixe peut devenir known-local, à précédence 45, au-dessus de l'IPv6 publique. Personne ne l'a décidé.

Le mécanisme est dans la règle 4 de la section 3.3 : tout PIO fd00::/8 reçu est ajouté à la liste, avec un /48 supposé, quel que soit l'émetteur. Sur un segment de couche 2 partagé, un routeur tiers (box personnelle, passerelle domotique Thread ou Matter, équipement mal configuré) participe donc à la définition de ce qui est local pour vos clients. L'exception SNAC ne protège que si l'émetteur positionne lui-même le flag.

Gardons la mesure. La précédence 45 ne joue que vers des destinations situées dans le préfixe concerné : le trafic Internet continue de passer par la GUA. Le risque n'est pas un détournement massif. Il est plus insidieux : votre diagnostic devient dépendant d'annonces que vous ne contrôlez pas.

Les auteurs eux-mêmes ont dû colmater ce coin du texte. En juin 2025, Lorenzo Colitti a souligné sur la liste de 6man (le groupe de travail IPv6 de l'IETF) qu'un PIO fd00::/8 trop large rendrait tout l'espace ULA known-local, ruinant l'intérêt du mécanisme. N. Buraglio a relayé le point en juillet 2025. Le texte a été corrigé pour s'en tenir à ce que le groupe avait convenu : un /48 par défaut, rien sous /40. Le même mois, la revue Intdir de T. Winters (les relecteurs techniques de l'Internet Area) concluait « Ready with issues ». Elle relevait que la formule « regardless of how the PIO flags are set » autorise une lecture où l'hôte fusionnerait tous les ULA vus sur toutes ses interfaces.

Les parades sont classiques, et indépendantes du RFC. RA Guard, qui filtre sur les ports et les SSID les annonces de routeur non autorisées. Un seul émetteur d'annonces légitime par segment. L'isolation des clients ou le private VLAN. Si votre réseau partagé ne les applique pas encore, le RFC 10076 vous donne une raison de plus.

Un dernier signal vient du deck de Bochum. Sur une slide intitulée « Fallstricke » (les pièges), on lit : « Nicht mehrere IPv6-Präfixe auf dem Link benutzen ! » En clair : n'utilisez pas plusieurs préfixes IPv6 sur le même lien. L'orateur y affirme que macOS choisirait pour son CLAT (le traducteur embarqué qui permet aux applications IPv4 de tourner sur un réseau IPv6-only) un préfixe au hasard, sans tenir compte d'un statut deprecated ou ULA. C'est le témoignage d'un praticien, non daté à la version d'OS près. Je le cite comme tel : un panneau *chaussée glissante* posé par quelqu'un qui a roulé dessus, pas un fait vérifié. Il pèse pourtant, parce que le RFC 10076 encourage justement à faire cohabiter plusieurs préfixes (ULA et GUA) sur un même lien.

## Lundi matin : ce qu'on fait, ce qu'on attend

L'essentiel du travail côté réseau ne dépend d'aucun éditeur d'OS, et le RFC n'y identifie aucun risque. Voici ma liste.

**À faire maintenant**

1. **Un ULA /48 par site, tiré au sort.** Global ID pseudo-aléatoire de 40 bits, selon le RFC 4193 (section 3.2.2), jamais un fd00::/48 trop facile à retenir. L'exemple de la section 3.2.3 chiffre la probabilité de collision à 1,81e-12 pour deux connexions. Restez sur /48 : le /40 toléré pour économiser des RIO se paie en unicité.
2. **Annoncer l'ULA proprement.** Un PIO dans les RA, et un RIO couvrant votre /48 pour les hôtes Type C. Comptez vos RIO : le RFC 4191 indique qu'un routeur « SHOULD NOT send more than 17 Route Information Options », et le RA doit tenir dans la MTU. Gardez des durées de vie cohérentes, puisque le retrait des known-local suit la validité des RIO et PIO.
3. **Appliquer l'hygiène RFC 4193.** Route de rejet et ICMPv6 Destination Unreachable en bordure de site, pour accélérer le repli. Aucun enregistrement AAAA ou PTR ULA dans le DNS public, et un DNS interne en split-horizon.
4. **Durcir la couche 2.** RA Guard, un émetteur d'annonces par VLAN, isolation des clients.
5. **Monter un banc de test du parc.** Pour chaque OS et version cible : une destination qui publie A, AAAA ULA et AAAA GUA, une capture de paquets, avec et sans RIO. Vérifiez la Rule 5.5 avec deux routeurs annonçant des préfixes différents. Relevez la table de politique : sous Windows, `netsh interface ipv6 show prefixpolicies` ; sous Linux, la page de manuel gai.conf(5) ne cite que le RFC 3484, ce qui ne dit rien du comportement réel, donc testez getaddrinfo(). Datez chaque mesure et notez la version d'OS.
6. **Continuer le chantier IPv6-mostly.** Option 108, PREF64 (l'annonce aux terminaux du préfixe de traduction NAT64) et DNS64 (la synthèse d'adresses IPv6 pour les sites restés en IPv4), selon le RFC 8925 et le draft-ietf-v6ops-6mops-12 d'octobre 2026, qui vise les Wi-Fi publics « where operators cannot guarantee device compatibility ». Mesurez la part de clients qui demandent l'option 108, à la manière de Bochum.

![INLINE 3](https://storage.googleapis.com/wifirst-tech-blog.firebasestorage.app/images/rfc-10076-ipv6-prive-devant-ipv4-sur-le-papier-inline-3.png)
*Un banc de test par OS et par version : la seule source de vérité tant qu'aucun éditeur n'a documenté son implémentation.*

**À attendre**

- Tout plan qui suppose que les clients préfèrent un ULA known-local à la GUA ou à IPv4 : couper l'IPv4 local, retirer le NAT44 en comptant sur la nouvelle table.
- Toute sortie d'IPv4 sur des segments où subsistent objets connectés et équipements industriels anciens ; le RFC lui-même désigne l'OT/ICS comme le cas à très long cycle de vie.
- Toute stratégie qui pousserait la table via DHCPv6 (RFC 7078), une option qui ne compte que peu ou pas d'implémentations.

Une action, en revanche, ne coûte rien : inscrivez dans vos appels d'offres et vos échanges avec les fournisseurs de firmware le support du RFC 10076, la bascule d'activation (un SHOULD) et l'affichage des entrées known-local (un MUST).

## Un bon RFC, un mauvais levier de planning

Je tranche : le RFC 10076 est un bon standard. Il corrige une incohérence vieille de quatorze ans, et la rétrogradation d'IPv4 dans la table par défaut a une portée qui dépasse la technique. Le repli devient enfin un repli.

Mais regardons le calendrier. Premier draft en juin 2023, adoption par 6man en octobre 2023, approbation de l'IESG en septembre 2025, publication fin novembre 2026. Environ trois ans et cinq mois du premier draft au RFC, dont une quinzaine de mois en file d'attente, le temps qu'aboutisse la dépendance SNAC. L'horloge qui compte vraiment démarre seulement maintenant, dans les backlogs des éditeurs d'OS. Et pour la table de 2012, les auteurs constatent qu'elle n'est toujours pas généralisée après plus de dix ans.

Le texte a d'ailleurs rétréci en route. Une version de 2023 s'intitulait « Prefer ULAs over IPv4 addresses » ; le RFC publié ne priorise plus que les ULA connus comme locaux. Prudence bienvenue, qui rend le mécanisme plus sûr, mais aussi plus étroit.

L'abstention d'Éric Vyncke n'est pas une note de bas de page. Le dépannage de chemins asymétriques, c'est le quotidien d'un exploitant de réseaux partagés, et ce coût-là arrive avant le bénéfice.

Ma recommandation est donc double. Traitez le RFC 10076 comme une échéance d'hygiène réseau : ULA /48 aléatoire, annonces propres, filtrage RFC 4193, RA Guard. Tout cela vaut la peine même si aucun OS ne l'implémentait jamais. En revanche, ne le traitez pas comme un levier de sortie d'IPv4. Ce levier existe déjà, il s'appelle option 108, et il se mesure sur votre propre parc.

Le standard sait enfin composer le poste interne. Reste à attendre que chaque téléphone de l'hôtel apprenne à le faire.

## Sources

1. RFC 10076, *Prioritizing Known-Local IPv6 ULAs Through Address Selection Policy*, Standards Track, novembre 2026 — https://www.rfc-editor.org/rfc/rfc10076.txt (page info : https://www.rfc-editor.org/info/rfc10076/)
2. IETF Datatracker, RFC 10076 et historique de draft-ietf-6man-rfc6724-update — https://datatracker.ietf.org/doc/rfc10076/ et https://datatracker.ietf.org/doc/draft-ietf-6man-rfc6724-update/history/
3. RFC 6724, *Default Address Selection for Internet Protocol Version 6 (IPv6)*, septembre 2012 — https://www.rfc-editor.org/rfc/rfc6724.txt
4. RFC 4193, *Unique Local IPv6 Unicast Addresses*, octobre 2005 — https://www.rfc-editor.org/rfc/rfc4193.txt
5. RFC 3484, mars 2003 (obsolété par le RFC 6724), cité par le RFC 10076 comme comportement hérité — https://www.rfc-editor.org/rfc/rfc3484.txt
6. IESG, positions de ballot sur draft-ietf-6man-rfc6724-update (dont É. Vyncke et M. Boucadair), juin 2025 — https://datatracker.ietf.org/doc/draft-ietf-6man-rfc6724-update/ballot/
7. T. Winters, revue Intdir de la version -23, juillet 2025 — https://datatracker.ietf.org/doc/review-ietf-6man-rfc6724-update-23-intdir-telechat-winters-2025-07-23/
8. N. Buraglio, message sur la liste ipv6 (6man), juillet 2025 — https://mailarchive.ietf.org/arch/msg/ipv6/TqQPM_7cWefIKhdFzA9mwwciYyY/
9. RFC 10075, flag SNAC Router, octobre 2026 — https://www.rfc-editor.org/rfc/rfc10075.txt
10. RFC 8925, *IPv6-Only Preferred Option for DHCPv4*, octobre 2020 — https://www.rfc-editor.org/rfc/rfc8925.txt
11. draft-ietf-v6ops-6mops-12 (travail en cours), octobre 2026 — https://datatracker.ietf.org/doc/html/draft-ietf-v6ops-6mops-12
12. Ruhr-Universität Bochum, *IPv6-Mostly im Campus-Netz*, DFN, 2023-2024 — https://www.dfn.de/wp-content/uploads/2023/10/IPv6-Mostly_DFNBT80_v2.pdf
13. gai.conf(5), Linux man-pages 6.19, février 2026 — https://www.man7.org/linux/man-pages/man5/gai.conf.5.html
14. draft-ietf-6man-rfc6724-update-01, octobre 2023 — https://www.ietf.org/archive/id/draft-ietf-6man-rfc6724-update-01.html
15. Apple Developer Forums, réponses DTS sur Happy Eyeballs — https://developer.apple.com/forums/thread/765830 (voir aussi https://developer.apple.com/forums/thread/744062)

---

_Vues personnelles, pas position Wifirst._
