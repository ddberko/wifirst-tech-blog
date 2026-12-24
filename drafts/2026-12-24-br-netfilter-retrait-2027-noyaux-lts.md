## Une mise à jour de routine, deux jours avant Noël

Le 23 décembre, la plupart des équipes d'exploitation ont vu passer deux mises à jour du noyau Linux sans lever un sourcil. Des correctifs stables comme il en tombe presque chaque semaine : 360 commits d'un côté, 336 de l'autre. Le genre de paquet qu'on valide en préproduction, qu'on pousse avant les congés, puis qu'on oublie.

Sauf que l'un de ces commits commence à démonter une fonction de filtrage réseau sur laquelle reposent, parfois sans que personne s'en souvienne, des piles de conteneurs et des passerelles. Officiellement, sa disparition est programmée pour 2027. Dans les faits, la première étape est déjà livrée dans les noyaux à support long (LTS) 6.18.71 et 7.3.11, publiés trois jours après la sortie de Linux 7.4 [1, 17].

Qui est concerné ? D'abord ceux qui font tourner des conteneurs sans privilèges root. Ensuite, à l'horizon 2027, quiconque isole des utilisateurs sur un même segment réseau avec des règles de pare-feu classiques : hôtellerie, retail, résidences étudiantes, sites d'entreprise. Le scénario à craindre n'est pas la panne bruyante. C'est le service qui redémarre normalement, les règles d'isolation qui se chargent sans erreur, et le trafic qui ne les traverse plus.

Je tranche d'entrée : ce n'est pas un sujet de montée de version majeure. C'est de la gestion de correctifs courante, à traiter avant le prochain redémarrage, pas dans un an.

## Un douanier posté au milieu d'un pont

Pour comprendre ce qui se joue, il faut revenir à l'objet. Un pont Linux (bridge) est un commutateur logiciel. Il relie des interfaces, celles de conteneurs, de machines virtuelles ou une carte réseau physique, et fait circuler les trames de l'une à l'autre selon leur adresse MAC. Tout se passe au niveau 2 : le trafic ponté ne monte jamais jusqu'à la couche IP, donc jamais jusqu'à iptables, le pare-feu historique de Linux.

Jamais, sauf si l'on charge et active le module br_netfilter. Celui-ci force les trames pontées à traverser les points d'accroche (hooks) IPv4 et IPv6, pour qu'iptables et ip6tables les filtrent comme du trafic routé [3]. Les paramètres `bridge-nf-call-iptables` qui l'activent sont recopiés depuis des années dans d'innombrables guides d'installation de Kubernetes ou de Docker.

Imaginez un pont entre deux quartiers d'une même ville. On y circule librement : c'est une rue, pas une frontière. br_netfilter, c'est un douanier qu'on aurait posté au milieu, avec l'ordre de contrôler chaque véhicule selon le code des douanes nationales. L'idée est commode, puisqu'on réutilise des règles que tout le monde connaît. Le problème, c'est que ce poste n'a jamais été pensé pour exister, et que le douanier trébuche sur des cas que plus personne ne sait corriger proprement.

L'auteur du commit de retrait, Florian Westphal, a résumé le motif en quelques mots le 31 août 2026 : « way too many bugs » [3]. Son message décrit une classe de bugs plutôt qu'un incident isolé. Un port du pont est reconfiguré pendant qu'une trame le traverse, une interface macvlan modifiée à chaud par exemple, et la réinjection de cette trame dans la pile fait planter le noyau. En cause, des ports qui échappent à la protection RCU (Read-Copy-Update, le mécanisme qui sécurise les lectures concurrentes dans le noyau).

Aucune CVE n'est associée à ce commit. Il ne porte ni tag `Fixes:` ni demande explicite de rétroportage vers les branches stables [3, 4]. Ce n'est pas une faille exploitée. C'est une dette technique que le noyau a décidé de solder.

Dernière précision, qui évitera bien des fausses alertes : br_netfilter n'a rien à voir avec ebtables ni avec la famille `bridge` de nftables. Ces deux outils filtrent le trafic ponté nativement, au niveau 2, sans passer par le module. Ils ne sont pas concernés [3, 7].

```mermaid
flowchart LR
  P1["Port A"] --> BR["Pont Linux"]
  BR --> NFT["nftables famille bridge ou ebtables"]
  NFT --> P2["Port B"]
  BR -.->|"br_netfilter, en retrait"| IPT["Chaines iptables et ip6tables"]
  IPT -.-> P2
```
*Deux façons de filtrer une trame pontée : le chemin natif, qui reste, et le détour par iptables, qui s'en va.*

## Qui casse le 23 décembre, qui a jusqu'en 2027

C'est ici que la nuance compte. Le noyau ne retire pas br_netfilter partout d'un coup. Il le coupe d'abord là où il est le plus fragile : dans les espaces de noms utilisateur (user namespaces).

Un user namespace permet à un utilisateur ordinaire d'apparaître comme root à l'intérieur d'un conteneur, sans l'être sur l'hôte. C'est la brique de base des conteneurs dits rootless : Docker rootless, Podman rootless, Kubernetes rootless via Usernetes. Chacun crée son propre espace de noms réseau, qui appartient à cet utilisateur non privilégié.

Le code livré est d'une sobriété brutale [6]. Si l'espace de noms réseau n'appartient pas au user namespace initial de la machine, le module sort avant même d'enregistrer ses paramètres. Il n'installe jamais ses hooks. Il écrit une seule fois dans les journaux « br_netfilter no longer supported in user namespaces », puis se tait. Sur les hôtes rootful, où les conteneurs tournent avec les privilèges root, il fonctionne encore, mais affiche désormais au chargement : « br_netfilter is slated for removal in 2027. »

Le piège le plus sournois est ailleurs. Dans un user namespace, l'option par pont `nf_call_iptables`, réglable par netlink ou sysfs, accepte toujours qu'on la modifie [3]. Elle n'a simplement plus aucun effet. Pour filer la métaphore : la guérite est toujours là, la lumière est allumée, la barrière se lève et s'abaisse. Il n'y a plus personne dedans.

Reste le calendrier, et c'est là que le discours public induit en erreur. Les tickets de Moby et de Flannel datent le changement de Linux 7.4-rc1, sans parler des branches stables. Or le commit 18e0372 figure noir sur blanc dans les journaux de modifications de 7.3.11 et de 6.18.71, publiés le 23 décembre [4, 5, 18]. Ces deux branches sont des noyaux longterm, maintenus respectivement jusqu'en octobre et décembre 2028 [1]. Ce sont précisément celles qu'on choisit pour leur stabilité.

Au 24 décembre, le commit est absent des dernières versions 6.12, 6.6 et 6.1 comme de leurs files d'attente stables, ce qui n'interdit pas un rétroportage ultérieur. Les branches 5.15 et 5.10 sont en fin de vie depuis le 1er décembre [1]. Quant aux noyaux de distribution, chaque éditeur a pu intégrer le commit, ou non. Lisez son changelog : personne ne peut le faire à votre place.

```mermaid
flowchart TD
  A["Hote a mettre a jour"] --> B{"Regles iptables sur du trafic ponte ?"}
  B -->|"Non"| C["Non concerne"]
  B -->|"Oui"| D{"Namespace reseau dans un user namespace ?"}
  D -->|"Oui"| E{"Noyau 7.4, 7.3.11+ ou 6.18.71+ ?"}
  E -->|"Oui"| F["Filtrage inoperant : corriger avant redemarrage"]
  E -->|"Non"| G["Fonctionne encore : verifier le prochain correctif"]
  D -->|"Non"| H["Fonctionne : migrer avant le retrait de 2027"]
```
*L'arbre de décision à dérouler hôte par hôte avant de valider le prochain redémarrage.*

| Périmètre | Exposition | Niveau de preuve |
|---|---|---|
| Docker rootless avec icc=false ou userland-proxy=false | Immédiate (7.4, 7.3.11, 6.18.71) | Confirmé |
| Kubernetes rootless (Usernetes) avec Flannel, sans le correctif Usernetes du 15 novembre | Immédiate | Confirmé |
| Podman rootless, LXC non privilégié, Docker imbriqué filtrant du trafic ponté | Probable | Déduit du code, à tester |
| Nœuds Kubernetes rootful, CNI bridge, kube-proxy iptables ou ipvs | Pas de coupure, échéance 2027 | Confirmé |
| Passerelles, hyperviseurs, appliances en pont transparent avec iptables | Pas de coupure hors user namespace, échéance 2027 | Déduit |
| Filtrage ebtables ou nftables famille bridge | Non concerné | Confirmé |

Les passerelles et hyperviseurs en pont transparent ne cassent pas aujourd'hui. Mais ce sont eux que l'échéance 2027 vise au premier chef.

## Docker rootless et Flannel : le faux confort du démarrage réussi

Commençons par Docker. Le 15 novembre, Akihiro Suda, l'un des mainteneurs de Moby (le projet open source derrière Docker Engine), a ouvert un ticket qui pose le constat sans détour : br_netfilter sera retiré en 2027, il est déjà désactivé en user namespace, et Moby est touché [9]. Le ticket est toujours ouvert.

Concrètement, deux options deviennent inutilisables en rootless. `icc=false` coupe la communication directe entre conteneurs d'un même réseau. `--userland-proxy=false` confie les ports publiés au noyau plutôt qu'à un processus relais. Sans br_netfilter, le démon refuse l'une comme l'autre avec un message explicite : « cannot restrict inter-container communication or run without the userland proxy » [10, 11].

Bonne nouvelle, l'échec est bruyant. Mauvaise nouvelle, il existe un interrupteur pour le faire taire. La variable `DOCKER_IGNORE_BR_NETFILTER_ERROR=1` supprime l'erreur, et les mainteneurs ont été clairs : l'isolation inter-conteneurs n'est alors pas appliquée [10]. Ce n'est pas un correctif. C'est débrancher le détecteur de fumée parce qu'il sonne. Si vous trouvez cette variable dans une unité systemd ou un rôle Ansible, considérez que l'isolation entre conteneurs de cet hôte n'existe que sur le papier.

![Conteneurs imbriqués dans un bac à sable translucide, des paquets franchissant une barrière dont le filtre a été retiré](https://storage.googleapis.com/wifirst-tech-blog.firebasestorage.app/images/br-netfilter-retrait-2027-noyaux-lts-inline-1.png)
*En rootless, la règle d'isolation se charge toujours. Le contrôle, lui, a disparu.*

Le vrai remède est en chantier. La pull request #54247, ouverte le 20 novembre et rattachée au jalon 29.11.0, propose de router le trafic entre conteneurs via l'hôte au lieu de le ponter [11]. Elle n'est pas fusionnée. Son auteur a chiffré le prix, mesuré avec iperf3 en TCP/IPv4 sur une VM reliée par des paires veth : environ 6 % de débit en moins de conteneur à conteneur, 30 µs de latence aller-retour en plus, et un TTL (durée de vie du paquet) décrémenté au passage. Sur les réseaux en icc=false, tout ce qui n'est pas de l'unicast IP ordinaire (broadcast, multicast, IPv6 link-local, protocoles non IP) cesse de circuler entre conteneurs. Les ports publiés, eux, ne bougent pas de façon significative.

Et non, basculer Docker sur son backend nftables ne règle pas le problème à lui seul. Ce backend reste expérimental et incompatible avec Swarm [15]. Surtout, la dépendance à br_netfilter pour icc=false subsiste : la PR #54247 doit justement traiter les deux backends [11].

Côté Kubernetes, Flannel montre l'autre visage du risque. Avec le délégué CNI (Container Network Interface, le standard des plug-ins réseau) « bridge » et kube-proxy en mode iptables ou ipvs, le trafic d'un pod vers un Service hébergé sur le même nœud dépend toujours de br_netfilter [12, 13]. L'alternative proposée par le projet : délégué « ptp » et kube-proxy en mode nftables.

Sauf qu'en fusionnant la PR #2647 le 10 décembre, Flannel a choisi d'avertir plutôt que de s'arrêter quand le module manque [12], comportement livré dans la version 0.29.0. Le nœud démarre. Les pods tournent. Le tableau de bord reste vert. J'en déduis qu'un défaut de filtrage peut passer longtemps inaperçu si personne ne lit les journaux de démarrage. Le cas d'un cluster rootless sous Usernetes avec Flannel s'est manifesté dès novembre sur Fedora Rawhide [13]. Usernetes a corrigé le 15 novembre en passant à nftables et au délégué « ptp » quand le module est indisponible [19] : vérifiez que votre déploiement embarque ce correctif.

Le calendrier de kube-proxy complique l'équation [14]. Le mode iptables reste le défaut en 1.38, avant une bascule annoncée vers nftables. Le mode ipvs, déprécié depuis 1.35, sera désactivé par défaut en 1.40 et supprimé en 1.43. Et le mode nftables a ses conditions : noyau 5.13 minimum, NodePort limités par défaut à l'adresse IP primaire, aucune règle d'ouverture de pare-feu automatique. C'est une migration, pas un changement de drapeau.

## Inventorier avant de redémarrer

Le seul livrable qui compte avant le prochain redémarrage, c'est une liste : quels hôtes filtrent du trafic ponté avec iptables, et dans quel contexte. Voici un point de départ, à prendre comme tel. Ces commandes n'ont pas été testées ici et devront être adaptées à vos distributions comme à votre outillage.

```bash
uname -r
dmesg | grep -i br_netfilter
lsmod | grep br_netfilter
sysctl net.bridge            # dans chaque namespace réseau concerné
ip -d link show type bridge  # nf_call_iptables par pont
{ iptables-save; ip6tables-save; } | grep -E 'physdev| -i ([^ ]+) -o \1 '
grep -rE 'br_netfilter|bridge-nf-call' /etc/modules-load.d /etc/sysctl.d /etc/sysctl.conf
```

La priorité va aux règles iptables utilisant `-m physdev`, qui filtrent selon le port d'entrée ou de sortie du pont. Elles dépendent de l'option de compilation `BRIDGE_NETFILTER` [8]. Le jour où le module disparaît, elles perdent leur fondation. Ne vous arrêtez pas à elles : une règle sans `physdev`, comme le `-i docker0 -o docker0 -j DROP` que Docker pose pour `icc=false`, ne voit elle aussi le trafic ponté que grâce à br_netfilter. Les filtres par adresse IP appliqués à ce trafic sont dans le même cas, et aucun motif de recherche ne les repère à coup sûr.

Pour migrer, le chemin natif existe déjà. La famille `bridge` de nftables filtre au niveau 2 sans le module et sait suivre l'état des connexions grâce à l'option noyau `NF_CONNTRACK_BRIDGE`, présente en 7.4 [8]. La documentation officielle de 7.4 ne laisse pas de place au doute : fonction vouée au retrait, indisponible en user namespace, préférez nftables [7]. Une limite à connaître : aucun équivalent natif du NAT de niveau 3 sur trafic ponté n'a été confirmé. Si vous en dépendez, la réponse passe par le routage, pas par le pont.

![Baie de serveurs dont les connexions de pont sont tracées et inventoriées par des faisceaux lumineux](https://storage.googleapis.com/wifirst-tech-blog.firebasestorage.app/images/br-netfilter-retrait-2027-noyaux-lts-inline-2.png)
*L'inventaire d'abord : savoir quel pont filtre quoi, et avec quel outil, avant de toucher au noyau.*

Pour les réseaux partagés (hôtels, magasins, résidences étudiantes, plateaux de bureaux), le cas typique à auditer est l'isolation entre clients d'un même segment. Deux voisins de chambre ne doivent pas se voir sur le réseau, et cette garantie peut reposer sur une règle de pare-feu posée quelque part sur un pont. Où exactement, avec quel outil, sur quel noyau : c'est la question à poser à vos équipes, et par écrit à vos éditeurs. L'exposition de Proxmox, Calico, Cilium, OpenShift ou des appliances du marché n'a pas été vérifiée à ce stade. Ne la supposez pas, demandez-la.

Enfin, changez de critère de recette. Un service qui démarre ne prouve rien. Le seul test valable est négatif : lancer, depuis un conteneur ou un poste client, un flux qui doit être bloqué, et constater qu'il l'est. Avant la mise à jour du noyau, puis après.

## Les gains de Linux 7.4, avec leurs conditions de test

Linux 7.4 arrive avec des gains réseau réels. Ils sont aussi plus étroits que les titres de presse ne le laissent croire.

Le cas d'école est BIG TCP, qui permet au noyau de manipuler en interne des paquets géants pour réduire le coût de traitement par paquet. Pensez à un convoi exceptionnel. Tant qu'il roule sur une autoroute prévue pour lui, tout va bien. Mais s'il doit emprunter une route qui refuse les chargements hors gabarit, il reste coincé à l'entrée. Linux 7.4 ajoute un poste de reconditionnement à la frontière : les paquets trop gros sont redécoupés (re-segmentés) avant d'entrer sur le tronçon qui ne les accepte pas.

La série de Wang Zhan, fusionnée le 13 octobre, a été mesurée sur un banc précis : un trafic qui sort d'un conteneur, traverse un pont puis entre dans une machine virtuelle (chemin veth, pont, TAP, virtio-net), avec BIG TCP actif côté conteneur et désactivé dans la VM [2]. Un seul flux iperf3, six exécutions alternées par configuration.

| Protocole | Sans BIG TCP | Mixte, sans re-segmentation | Mixte, avec re-segmentation (7.4) |
|---|---|---|---|
| TCP/IPv4 | 51,550 Gbps | 15,850 Gbps | 52,617 Gbps |
| TCP/IPv6 | 52,050 Gbps | 15,783 Gbps | 51,933 Gbps |

Network World a retenu le passage de 15,85 à 52,62 Gbps [16]. Le chiffre est exact, mais sans la première colonne il raconte une autre histoire. Linux 7.4 ne triple pas le débit réseau en général : il répare un effondrement de 69 % sur un chemin mixte. Face à un chemin sans BIG TCP du tout, la référence à 51,55 Gbps, le gain est d'environ 2 % en IPv4 et nul en IPv6. Précieux si vous avez activé BIG TCP d'un seul côté. Anecdotique sinon.

![Voies de données à haut débit, un goulet d'étranglement réorganisé en groupes de paquets de taille égale](https://storage.googleapis.com/wifirst-tech-blog.firebasestorage.app/images/br-netfilter-retrait-2027-noyaux-lts-inline-3.png)
*Re-segmenter les paquets géants à la frontière : une réparation, pas un triplement.*

Même lecture pour le transfert VLAN sur pont [2]. Le test utilise des trames de 64 octets et 4 000 entrées tirées au hasard dans la FDB (la table d'adresses MAC du pont). Avec 64 VLAN, le débit passe d'environ 2,38 à 2,64 millions de paquets par seconde, soit +11 % ; avec 1 024 VLAN, de 2,26 à 2,50 millions. Les cycles CPU baissent de 9 à 10 %. En débit absolu, on parle de 1,2 à 1,35 Gbps : du transfert logiciel en petits paquets, pas un gain applicatif.

Et il y a une contrepartie que l'article de Network World ne mentionne pas. La suppression de VLAN devient environ 20 % plus lente dans la VM de l'auteur : de 63 000 à 52 000 par seconde, soit 14 ms de plus pour 4 000 VLAN. Sur l'inondation (broadcast), les gains vont de +10 % à +189 % selon le ratio entre ports du pont et membres du VLAN, sur une VM à deux CPU. Le maximum correspond à un cas extrême : 64 ports, 2 membres, un seul VLAN.

Reste le nouvel attribut `pacing_offload`, qui délègue à la carte réseau le cadencement des envois. Il est désactivé par défaut et un seul pilote le prend en charge, Intel idpf, avec des prérequis exigeants (mode splitq, flow scheduling, horloge de la carte synchronisée par PTP, le protocole de synchronisation temporelle de précision). Aucun chiffre de performance n'accompagne les commits.

Mon verdict : de bonnes optimisations, dont aucune ne justifie à elle seule une migration précipitée vers 7.4.

## Geler ou appliquer ? Appliquer, après un test qui doit échouer

Face à ce genre de surprise, le réflexe est connu : geler les noyaux jusqu'à la rentrée. C'est une erreur. 7.3.11 embarque 360 commits, 6.18.71 en embarque 336 [4, 5]. Renoncer à toutes ces corrections pour préserver une fonction que le noyau lui-même juge trop boguée pour être maintenue, c'est échanger un risque connu contre une collection de risques inconnus.

Ma recommandation tient en trois temps.

**Avant le redémarrage.** Sur les hôtes rootful, appliquez les correctifs stables : br_netfilter y fonctionne toujours, avec un avertissement dans les journaux. Sur les hôtes rootless, et sur tout conteneur non privilégié qui filtre du trafic ponté, déroulez d'abord l'arbre de décision, puis le test négatif. Si la règle ne bloque plus rien, corrigez avant de redémarrer, pas après.

**Dès janvier.** Ouvrez le chantier 2027 : inventaire des règles physdev et des paramètres call-iptables, migration vers la famille bridge de nftables ou vers du routage, passage de kube-proxy en nftables là où c'est possible. L'année du retrait est annoncée, la version exacte du noyau ne l'est pas. Traitez donc 2027 comme une échéance glissante, pas comme une date de fin d'année.

**En continu.** Exigez de vos éditeurs une réponse écrite sur leur dépendance à br_netfilter. Et bannissez `DOCKER_IGNORE_BR_NETFILTER_ERROR` de vos dépôts de configuration.

Le noyau Linux a fait exactement ce qu'il fallait : il annonce, il avertit, il coupe d'abord là où le risque est le plus élevé. Le danger n'est pas dans sa décision, il est dans nos habitudes de recette. Un pare-feu qui démarre et affiche vert n'est pas un pare-feu qui filtre. Depuis le 23 décembre, cette différence n'a plus rien de théorique.

_Vues personnelles, pas position Wifirst._

## Sources

1. kernel.org, versions publiées : https://www.kernel.org/releases.json et https://www.kernel.org/category/releases.html
2. ChangeLog Linux 7.4 (BIG TCP, pont VLAN, pacing) : https://cdn.kernel.org/pub/linux/kernel/v7.x/ChangeLog-7.4
3. Commit 18e0372, Florian Westphal : https://github.com/torvalds/linux/commit/18e03721933c3193d7ac450976ca0e5e560b224f
4. ChangeLog 7.3.11 : https://cdn.kernel.org/pub/linux/kernel/v7.x/ChangeLog-7.3.11
5. ChangeLog 6.18.71 : https://cdn.kernel.org/pub/linux/kernel/v6.x/ChangeLog-6.18.71
6. Patch incrémental 7.3.10 vers 7.3.11 : https://cdn.kernel.org/pub/linux/kernel/v7.x/incr/patch-7.3.10-11.xz
7. Documentation noyau, bridge : https://docs.kernel.org/networking/bridge.html
8. Kconfig v7.4 : https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/plain/net/netfilter/Kconfig?h=v7.4 et https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/plain/net/bridge/netfilter/Kconfig?h=v7.4
9. Moby, ticket #54205 : https://github.com/moby/moby/issues/54205
10. Moby, ticket #52294 : https://github.com/moby/moby/issues/52294
11. Moby, pull request #54247 (non fusionnée) : https://github.com/moby/moby/pull/54247
12. Flannel, pull request #2647 : https://github.com/flannel-io/flannel/pull/2647
13. Flannel, ticket #2623 : https://github.com/flannel-io/flannel/issues/2623
14. Kubernetes, Virtual IPs and Service Proxies : https://kubernetes.io/docs/reference/networking/virtual-ips/
15. Docker, backend nftables : https://docs.docker.com/engine/network/firewall-nftables/
16. Network World : https://www.networkworld.com/article/4262743/linux-7-4-boosts-tcp-performance-and-advances-network-hardware-offload.html
17. Linuxiac : https://linuxiac.com/linux-kernel-7-4-released-with-rust-binder-driver-faster-ext4-writes/
18. LinuxCompatible : https://www.linuxcompatible.org/story/linux-kernel-7311-and-61871-released-security-update-mandates-lts-upgrade
19. Usernetes, pull request #423 : https://github.com/rootless-containers/usernetes/pull/423
