## Un portable, un Wi-Fi d'hôtel et une question que personne n'entend

Un ordinateur portable d'entreprise s'allume dans une chambre d'hôtel. Il rejoint le Wi-Fi et, avant même d'ouvrir une page, pose une question discrète : par quel relais faire passer mon trafic web ? Ce relais s'appelle un proxy. Celui qui le désigne voit passer les connexions du terminal, et peut parfois les altérer.

Pendant longtemps, c'est le réseau qui répondait. Sur les postes où l'autodétection reste activée, il répond encore. Hôtels, résidences étudiantes, magasins, campus : chaque réseau d'accueil voit défiler des terminaux de passage, dont certains suivent la consigne d'un équipement qu'ils n'ont aucune raison de croire.

Le 2 décembre 2026, l'IETF (l'organisme qui normalise les protocoles d'Internet) a publié le RFC 10088. Son objet affiché est sobre : permettre au propriétaire d'un proxy de le décrire proprement. Sa portée va plus loin. Le texte acte un renversement des rôles. Le réseau peut décrire un proxy, il ne peut pas l'imposer. Le terminal, s'il a été configuré pour cela, décide.

Le moment compte, car le proxy voyage désormais avec le terminal : relais chiffrés intégrés au système, tunnels poussés par la flotte de l'entreprise, agents de sécurité cloud. Ma position : pour qui exploite un Wi-Fi d'accueil, ce RFC n'ouvre aucun levier de pilotage. Sa valeur est défensive. Ne pas casser ces signaux, et savoir exactement ce qu'on ne contrôle plus.

## Quand le réseau choisissait le proxy à votre place

Il suffisait d'enregistrer le bon nom de domaine. En mai 2016, l'alerte TA16-144A du CERT gouvernemental américain, aujourd'hui hébergée par la CISA, décrivait le scénario. Un portable d'entreprise, réglé pour chercher automatiquement son proxy, quitte le réseau du bureau. Sa requête de découverte fuit vers le DNS public. Si le nom demandé tombe dans un domaine qu'un attaquant peut enregistrer, c'est l'attaquant qui répond. Il sert un fichier de configuration piégé et s'installe au milieu des échanges.

Les plus exposés, selon l'alerte ? Les portables d'entreprise branchés sur des Wi-Fi publics. Sa recommandation tenait en une ligne : « consider disabling automatic proxy discovery/configuration » dans les navigateurs et systèmes d'exploitation, sauf pour les postes qui ne sortent jamais d'un réseau interne. Autrement dit, envisager de couper l'autodécouverte.

Le mécanisme en cause s'appelle WPAD (Web Proxy Auto-Discovery). Le réseau y annonce, par DHCP ou par DNS, l'emplacement d'un fichier PAC (Proxy Auto-Config). Ce fichier est un petit programme JavaScript que le navigateur exécute pour décider, adresse par adresse, s'il doit passer par un proxy. Le réseau désigne le programme. Le terminal l'exécute.

Le RFC 10088 dresse lui-même le constat dans sa section 1.1. WPAD passe par l'option DHCPv4 252, une valeur « reserved for Private Use ». Le couple PAC/WPAD se limite à un nom d'hôte et un port, sans modèle d'URI (URI template), alors que les proxys HTTP récents en ont besoin. Les auteurs veulent une alternative « that avoids dependencies on executing JavaScript scripts, which are prone to implementation inconsistencies and security vulnerabilities ».

Prenez le hall d'un hôtel. Avec WPAD, le voyageur demande au comptoir par où sortir, et la personne derrière le comptoir l'installe d'autorité dans une navette. Concierge ou imposteur en uniforme : impossible pour lui de faire la différence. Le RFC 10088 change la scène. Chaque compagnie de navettes affiche désormais sur sa propre porte, sous scellé, ses destinations et ses conditions. Le concierge peut toujours indiquer une porte. Mais le voyageur ne monte que dans les navettes inscrites sur la feuille de route que son employeur lui a remise avant le départ.

Les signataires disent d'où vient le texte : T. Pauly (Apple), D. Damjanovic (Microsoft) et Y. Rosomakho (Zscaler). Deux éditeurs de systèmes d'exploitation, un fournisseur de sécurité cloud, aucun exploitant de réseau d'accès. Issu du groupe de travail intarea, le document a connu quinze versions de brouillon entre mai 2024 et mai 2026 avant de devenir Proposed Standard.

## Une fiche d'identité publiée par le proxy lui-même

Tout part d'un terminal qui connaît déjà le nom d'un proxy, parce que son entreprise, son outil de gestion de flotte ou son agent de sécurité le lui a fourni. Le RFC 10088 lui dit où trouver la fiche descriptive de ce proxy : à l'adresse `https://<nom-du-proxy>/.well-known/pvd`, au format JSON (type `application/pvd+json`). Toujours en HTTPS. Toujours sur le port 443, même si le proxy lui-même écoute sur le port 8080.

Cette fiche est un PvD, pour Provisioning Domain : un ensemble cohérent de paramètres réseau rattaché à un identifiant. La notion n'est pas neuve. Le RFC 8801 (juillet 2020) permettait déjà d'annoncer un PvD dans les RA (Router Advertisements, les messages par lesquels un routeur IPv6 se présente aux terminaux), puis d'en récupérer le contenu à la même adresse. Le RFC 10088 y ajoute un chapitre consacré aux proxys.

Trois règles verrouillent l'ensemble. L'identifiant du PvD doit être exactement le nom d'hôte du proxy. Le certificat TLS présenté doit correspondre à ce même nom. Et tous les proxys hébergés sous un même nom partagent forcément la même fiche : deux politiques différentes exigent deux noms d'hôte différents.

Pour éviter des requêtes inutiles, le DNS peut signaler qu'une fiche existe. Le RFC crée un paramètre `pvd` dans les enregistrements HTTPS et SVCB, ces entrées DNS récentes (RFC 9460) par lesquelles un service annonce ses capacités de connexion. Le paramètre porte le numéro 11, sa valeur est obligatoirement vide, et l'IANA (le gardien des registres de numéros de l'IETF) l'a inscrit dans son registre. L'exemple du RFC tient en une ligne :

```
proxy.example.org. 3600 IN HTTPS 1 . alpn="h3,h2" pvd
```

C'est un indice, pas une condition. Un client peut tenter de récupérer la fiche même en l'absence du paramètre.

![INLINE 1](https://storage.googleapis.com/wifirst-tech-blog.firebasestorage.app/images/rfc-10088-reseau-decrit-proxy-terminal-decide-inline-1.png)
*Un drapeau dans le DNS, une fiche servie en HTTPS par l'hôte du proxy : la découverte selon le RFC 10088 tient en deux temps.*

La fiche contient deux blocs. Le premier, `proxies`, liste les proxys disponibles. Chaque entrée porte obligatoirement un protocole et une adresse, plus trois champs facultatifs, dont `alpn` pour les protocoles applicatifs acceptés et `identifier` pour référencer le proxy depuis les règles. Le second bloc, `proxy-match`, est une liste ordonnée de règles : la première qui correspond l'emporte. Chaque règle peut cibler des domaines, des sous-réseaux ou des ports.

Un détail mérite l'attention. Une règle dont la liste de proxys est vide (`proxies: []`) interdit d'envoyer le trafic concerné à tout proxy de la fiche. C'est l'exclusion explicite, celle qui garde par exemple un intranet hors du tunnel.

Six protocoles sont reconnus au départ. Trois sont des classiques du proxy d'entreprise : `socks5`, `http-connect` et `https-connect`.

Les trois autres encapsulent le trafic dans HTTP. Deux sont issus des travaux MASQUE, la famille de protocoles de l'IETF qui relaie de l'UDP ou de l'IP dans une connexion HTTP chiffrée : `connect-udp` (RFC 9298) et `connect-ip` (RFC 9484). Le troisième, `connect-tcp`, n'est encore qu'un brouillon (draft-ietf-httpbis-connect-tcp-18 au 2 novembre 2026). Un standard qui référence un protocole pas encore normalisé : on voit d'où souffle le vent.

Le texte est conservateur jusque dans ses détails. Une clé propriétaire doit contenir un tiret bas (`_`). Une règle qui contient une clé inconnue est ignorée en entier plutôt qu'appliquée à moitié. Un client incapable de traiter toute la liste de proxys doit ignorer toute la configuration. L'IANA a créé trois registres et ajouté deux clés à celui des PvD : tout était en place le 4 décembre.

```mermaid
sequenceDiagram
    participant T as Terminal géré
    participant R as Résolveur DNS
    participant P as Hôte du proxy
    T->>R: Requête HTTPS RR pour proxy.example.org
    R-->>T: alpn h3,h2 et clé pvd vide, simple indice
    T->>P: GET /.well-known/pvd en HTTPS sur le port 443
    P-->>T: Fiche JSON avec proxies et proxy-match
    Note over T: Contrôle identifier = nom du proxy = certificat TLS
    Note over T: Usage seulement si la politique locale fait confiance à cet hôte
    T->>P: Trafic autorisé par les règles, via connect-udp par exemple
```
*Le parcours d'un terminal géré : indice DNS facultatif, fiche servie par l'hôte du proxy, puis arbitrage par la politique locale.*

## Décrire, jamais imposer : le verrou de la section 5

Le cœur du RFC tient en une phrase de sa section 5. Les clients « MUST NOT automatically use these proxy configurations, unless the device has been explicitly provisioned to trust this configuration from the network for specific proxy hosts ». Traduction : un terminal n'utilise une configuration de proxy venue du réseau que s'il a été préparé à l'avance pour faire confiance à des proxys nommés. L'exemple retenu par le texte est un appareil géré, sur un réseau d'entreprise authentifié.

La section 6 ferme les portes latérales. Une configuration reçue par une annonce de routeur ne doit pas servir automatiquement à commencer à proxifier du trafic. Et les règles `proxy-match` ne peuvent que restreindre ce que la politique locale autorise, jamais l'élargir. Une fiche peut dire « pas ce trafic-là ». Elle ne peut pas dire « ce trafic-ci aussi ».

![INLINE 2](https://storage.googleapis.com/wifirst-tech-blog.firebasestorage.app/images/rfc-10088-reseau-decrit-proxy-terminal-decide-inline-2.png)
*D'un côté, un script exécuté à l'aveugle derrière une porte ouverte ; de l'autre, une fiche structurée, chiffrée, soumise à une liste de contrôle. Le passage de PAC/WPAD au PvD tient dans cette image.*

Ce verrou n'a pas toujours été aussi serré. La version -10 du brouillon, en janvier 2026, autorisait l'usage d'un proxy annoncé par le réseau moyennant « explicit configuration, policy, or user permission ». Elle présentait même le mécanisme comme « an alternative to PAC files ». Le texte final supprime la permission de l'utilisateur et recentre tout sur les appareils explicitement provisionnés.

Ce n'est pas un détail de rédaction. Imaginez la fenêtre qui aurait pu s'afficher sur le Wi-Fi d'un hôtel : « Ce réseau propose un proxy. L'utiliser ? » Le voyageur pressé de lire ses mails clique sur Oui. On aurait reconstruit WPAD avec un bouton de consentement en façade. C'est ma lecture, pas celle du RFC, mais je crois que le groupe a bien fait de fermer cette porte.

La prudence vise aussi le transport. Le RFC 8801, qui achemine les PvD dans les annonces de routeur, l'écrit sans détour : « This specification does not improve the Neighbor Discovery Protocol security model ». Pour s'en protéger, il renvoie à 802.1X et à RA-Guard (le filtrage des annonces de routeur non autorisées). Le RFC 10088 en tire la conséquence côté terminal : par défaut, rien de ce qui arrive par ce chemin ne mérite confiance.

Le contraste avec le RFC 10076, que [j'analysais sur ce blog le 2 décembre](https://wifirst-tech-blog.web.app/post?slug=rfc-10076-ipv6-prive-devant-ipv4-sur-le-papier), est instructif. Même terrain : des annonces de routeur sur un segment partagé, des terminaux qui décident seuls. Réponse opposée. Dans ma lecture du 10076, tout préfixe IPv6 privé annoncé par un routeur, même tiers, peut enrichir ce que le terminal considère comme local. Le 10088 refuse, lui, toute confiance automatique à ce qui emprunte le même chemin. Deux groupes de travail, deux philosophies, publiées à quelques jours d'intervalle.

## Le proxy voyage désormais avec la valise

Ce qui suit est mon analyse. Le RFC 10088 ne parle ni de Wi-Fi invité, ni d'hôtellerie, ni de portail captif : tout ce qui touche à ces contextes est une déduction, à valider en labo.

Sur un Wi-Fi d'hôtel ou de résidence étudiante, le proxy est de plus en plus apporté par le terminal. iCloud Private Relay, le relais chiffré d'Apple, est intégré au système. Les relais réseau qu'une entreprise pousse par MDM (Mobile Device Management, la gestion centralisée de flotte) reposent sur MASQUE, à partir d'iOS et iPadOS 17, macOS 14 et tvOS 17. Apple les présente comme une alternative moderne au VPN pour accéder aux ressources internes, avec des listes de domaines inclus et exclus. Les agents SASE (Secure Access Service Edge, la sécurité réseau livrée depuis le cloud) ramènent, eux, le trafic du poste vers l'infrastructure de leur éditeur.

Face à ces relais, le réseau d'accueil n'a que deux options : laisser passer, ou refuser proprement. Apple l'a formalisé pour Private Relay. Un réseau qui doit auditer son trafic peut répondre NXDOMAIN (« ce nom n'existe pas ») ou une réponse vide sans erreur aux requêtes visant `mask.icloud.com` et `mask-h2.icloud.com`. Apple demande d'éviter les délais d'expiration et les rejets silencieux. L'utilisateur est alors invité à désactiver Private Relay pour ce réseau, ou à en changer.

Personne ne reconfigure personne. Le RFC 10088 généralise cette répartition des rôles.

Le texte vient d'ailleurs du monde des relais, pas de celui du Wi-Fi. En janvier 2026, sur la liste d'intarea, F. Darling, qui travaille sur des relais dont le second saut d'iCloud Private Relay, a soutenu le brouillon. Il y retrouvait les structures de son propre plan de contrôle. Il réclamait aussi un ordre déterministe pour les identifiants partagés, utile aux bascules de type blue-green. Des préoccupations d'exploitant de proxys, pas de gestionnaire de bornes.

```mermaid
flowchart LR
  subgraph T["Terminal"]
    POL["Politique locale (MDM, SASE, configuration explicite)"]
  end
  subgraph R["Réseau d'accueil (Wi-Fi hôtel, résidence)"]
    RA["RA avec option PvD (RFC 8801)"]
    DNS["DNS : enregistrement HTTPS avec clé pvd (n°11)"]
  end
  subgraph P["Hôte du proxy"]
    WK["/.well-known/pvd (JSON, TLS)"]
  end
  RA -->|"décrit, n'impose pas"| POL
  DNS -->|"indice consultatif"| POL
  POL -->|"GET sur 443, identifier = hostname = certificat"| WK
  WK -->|"proxies + proxy-match (restreint seulement)"| POL
  RA -.->|"pas d'usage automatique (§5, §6)"| X["Trafic client via un proxy imposé par le réseau"]
```
*Le réseau peut décrire, le terminal décide.*

Pour un exploitant de réseaux d'accueil, j'en tire quatre conséquences.

- **Aucun levier sur les invités.** Publier un proxy sur un Wi-Fi invité en espérant que les terminaux l'adoptent ne fonctionnera pas, et c'est voulu. Le seul cas légitime : un client entreprise dont les postes sont gérés, sur son propre SSID authentifié en 802.1X ou son propre VLAN, avec une flotte provisionnée pour faire confiance à ses proxys.
- **Un hôte par politique.** Si vous hébergez des proxys pour plusieurs clients, chaque politique exige son propre nom d'hôte, puisque tous les proxys d'un même hôte partagent la même fiche.
- **Une nouvelle question de support.** On ne demande plus « quel proxy le réseau annonce-t-il ? », mais « quel proxy le terminal a-t-il déjà, qui l'a provisionné, et que voit le réseau ? ». La réponse engage les politiques d'audit et la responsabilité contractuelle.
- **La couche 2 reste votre affaire.** Le RFC 10088 compense côté terminal la faiblesse des annonces de routeur. Il ne la supprime pas. RA-Guard et isolation des clients restent indispensables.

![INLINE 3](https://storage.googleapis.com/wifirst-tech-blog.firebasestorage.app/images/rfc-10088-reseau-decrit-proxy-terminal-decide-inline-3.png)
*Dans une résidence, chaque terminal emporte son propre tunnel : le réseau d'accueil transporte et observe les flux, il ne choisit plus leur destination.*

## Un pari d'éditeurs, débattu jusqu'à l'IESG

Soyons précis sur l'état des lieux. La seule trace publique d'implémentation est un message de Y. Rosomakho sur la liste intarea, le 13 novembre 2025 : « Apple has an implementation of both client and server side ». Il ajoutait : « Few other vendors have implementations of the server side », sans citer de nom. La documentation d'Apple sur les relais réseau, que j'ai lue, ne mentionne pas les PvD.

Quant au billet de Zscaler publié le 2 décembre, il ne nomme ni système, ni navigateur, ni produit, et ne donne aucune feuille de route. Il fait dépendre l'adoption du support des systèmes, des applications, des logiciels de poste et des proxys. Et il reconnaît que les déploiements PAC ne disparaîtront pas du jour au lendemain.

Le vote de l'IESG (l'instance qui valide les standards de l'IETF) donne la température : deux Yes, dix No Objection, une abstention, aucune objection bloquante. L'abstention vient de Mohamed Boucadair. En substance, il juge le mécanisme redondant avec l'existant, sans besoin opérationnel réel pour le justifier, et adossé aux PvD, une brique qu'il considère comme non déployée aujourd'hui.

Je n'ai trouvé, au 7 décembre, aucune analyse indépendante du RFC : ni presse spécialisée, ni cabinet d'analystes. Les voix disponibles sont celles de l'IESG et d'acteurs impliqués, Zscaler en tête. Quant aux chiffres de déploiement, il n'en existe aucun, ni en terminaux ni en serveurs.

Les deux camps ont en partie raison. Boucadair pointe une fragilité réelle : tout repose sur une brique que lui-même juge absente du terrain. Mais les auteurs ont un argument solide. Les relais MASQUE existent déjà dans les systèmes d'Apple, et un format commun pour décrire qui passe par où vaut mieux qu'une collection de profils propriétaires.

Le texte assume aussi ses limites. Passer un proxy HTTP ou SOCKS en clair à TLS protège des observateurs sur le chemin, mais « does not prevent the proxy itself from observing the traffic ». Les exclusions par sous-réseau supposent que l'application résolve le nom avant de choisir son proxy. Le tout-ou-rien sur les listes trop longues privilégie la sûreté sur la souplesse. C'est un dessin prudent, et c'est sa qualité.

## Lundi matin : ne pas casser ce qu'on ne pilote pas

Les points qui suivent sont des hypothèses de travail, non vérifiées dans les sources. Testez-les sur un banc avant d'en faire une politique.

1. **Laisser passer les enregistrements HTTPS et SVCB intacts.** Vérifiez que vos résolveurs et vos filtres DNS ne réécrivent ni ne suppriment ces enregistrements, et qu'ils transmettent sans broncher une clé qu'ils ne connaissent pas, comme la n°11.
2. **Auditer l'inspection TLS.** Toute interception qui substitue son propre certificat casse la chaîne nom du proxy, identifiant du PvD, certificat. Sur un réseau d'accueil, c'est une raison de plus de ne pas intercepter.
3. **Ne pas bloquer la fiche par accident.** Des règles sortantes trop zélées vers des hôtes de proxy sur le port 443 empêcheraient le terminal de récupérer sa configuration.
4. **Refuser proprement plutôt que couper.** Si un site doit auditer, appliquez la consigne d'Apple pour Private Relay : réponse DNS négative, ni délai d'expiration, ni rejet silencieux.
5. **Un nom d'hôte par politique client** dans toute offre de proxy hébergé pour plusieurs locataires.
6. **Réviser le contrat et les scripts de support.** Qui a provisionné le proxy du terminal, et qui en répond en cas d'incident ?

Et une chose à ne pas faire : promettre à un client une migration de PAC vers PvD. Rien dans l'état actuel des implémentations ne permet de la dater.

## Montrer la porte, ne plus pousser dans la navette

Je tranche. Le RFC 10088 est un bon standard, et sa meilleure ligne n'est pas dans le format JSON. Elle est dans la section 5 : un terminal ne fait confiance à un proxy annoncé par le réseau que si quelqu'un l'a décidé avant lui. L'alerte de 2016 sur WPAD a montré ce que coûte le contraire.

Pour qui exploite un Wi-Fi d'accueil, la conclusion est nette. Ce texte ne donne aucun pouvoir nouveau au réseau. Il lui retire même l'illusion d'en avoir un. Le proxy appartient au terminal et à ceux qui le gèrent : employeur, éditeur du système, fournisseur de sécurité. Notre rôle est de transporter leurs signaux sans les abîmer, de refuser proprement quand il faut refuser, et de documenter ce que nous voyons comme ce que nous ne voyons plus.

N'annoncez pas pour autant la fin de PAC. Le standard est publié, les registres de l'IANA sont à jour, mais aucune documentation d'éditeur que j'ai consultée n'annonce son support. Le calendrier d'adoption appartient aux systèmes d'exploitation, pas aux réseaux.

Le concierge peut toujours montrer la porte. Il ne fait plus monter personne dans la navette. Le réseau y perd un pouvoir qu'il n'aurait jamais dû avoir, et tout le monde y gagne en sécurité.

## Sources

1. RFC 10088, *Communicating Proxy Configurations in Provisioning Domains*, Standards Track, décembre 2026 — https://www.rfc-editor.org/rfc/rfc10088.txt
2. IETF Datatracker, RFC 10088 et historique de draft-ietf-intarea-proxy-config — https://datatracker.ietf.org/doc/rfc10088/history/
3. IESG, positions de ballot sur draft-ietf-intarea-proxy-config — https://datatracker.ietf.org/doc/draft-ietf-intarea-proxy-config/ballot/
4. draft-ietf-intarea-proxy-config-10, janvier 2026 — https://www.ietf.org/archive/id/draft-ietf-intarea-proxy-config-10.txt
5. RFC 8801, *Discovering Provisioning Domain Names and Data*, juillet 2020 — https://www.rfc-editor.org/rfc/rfc8801.txt
6. IANA, registre DNS SVCB (Service Parameter Keys) — https://www.iana.org/assignments/dns-svcb/dns-svcb.xhtml
7. Zscaler, *Beyond PAC files: modernising proxy configuration with RFC 10088* (Y. Rosomakho, coauteur du RFC), 2 décembre 2026 — https://www.zscaler.com/blogs/product-insights/beyond-pac-files-modernising-proxy-configuration-rfc-10088
8. Liste int-area, état des implémentations, 13 novembre 2025 — http://www.mail-archive.com/int-area@ietf.org/msg08501.html
9. Liste int-area, message de F. Darling, 7 janvier 2026 — http://www.mail-archive.com/int-area@ietf.org/msg08584.html
10. CISA (US-CERT), alerte TA16-144A, *WPAD Name Collision Vulnerability*, 23 mai 2016 — https://www.cisa.gov/news-events/alerts/2016/05/23/wpad-name-collision-vulnerability
11. Apple, *Prepare your network for iCloud Private Relay* — https://developer.apple.com/support/prepare-your-network-for-icloud-private-relay/
12. Apple Platform Deployment, relais réseau — https://support.apple.com/guide/deployment/dep91a6e427d
13. RFC 10076, *Prioritizing Known-Local IPv6 ULAs Through Address Selection Policy*, novembre 2026 (et notre analyse du 2 décembre 2026) — https://www.rfc-editor.org/rfc/rfc10076.txt

---

_Vues personnelles, pas position Wifirst._
