## Un demi-million de bornes changent de maison

Après-demain, un projet qui revendique plus d'un demi-million de bornes Wi-Fi installées dans le monde change de maison. Aucun rappel de matériel, aucune migration forcée, pas un câble à toucher dans les hôtels, les résidences ou les réseaux d'opérateurs qui l'utilisent. Au 1er janvier 2027, le Telecom Infra Project (TIP), qui incube OpenWiFi depuis 2021, le confiera à la Wireless Broadband Alliance (WBA), le consortium qui porte déjà la fédération OpenRoaming.

Vu de loin, c'est une affaire de gouvernance. Vu d'un DSI qui pilote des centaines de sites, ou d'un acheteur qui rédige en ce moment le cahier des charges de son prochain parc Wi-Fi, c'est autrement plus concret. OpenWiFi vend une promesse précise : acheter ses bornes chez un fabricant, le logiciel qui les pilote chez un autre, et pouvoir changer le second sans jeter les premières. Le dossier Cambium, évoqué ici récemment, l'a rappelé : le matériel survit souvent à la plateforme qui le gère.

Or ce qui bascule le 1er janvier touche précisément cette promesse. Le code reste ouvert. Mais le service qui délivre l'identité numérique des bornes, et l'annuaire qui leur indique à quel cloud se connecter, seront réservés aux membres de la WBA, une association à adhésion payante.

Ma position tient en deux phrases. L'Open Wi-Fi mérite sa place dans les appels d'offres 2027. Pas sur la seule étiquette « open », mais sur des preuves, modèle par modèle.

## Ce qui passe à la WBA, et ce qui ne bouge pas

Commençons par les faits, car l'annonce du 3 décembre se prête aux raccourcis [1]. TIP et WBA y officialisent le transfert de toute la famille OpenLAN : OpenWiFi pour les bornes, OpenLAN Switching pour les commutateurs, et OpenLAN Gateway, encore au stade de preuve de concept [4]. Le projet deviendra un groupe de travail de la WBA mené par ses membres. Le code reste open source, et la documentation résume l'esprit d'une formule : « The same community keeps leading it » [2].

Jusqu'au 31 décembre, rien ne change. Ensuite, trois choses bougent [2]. Les réunions et les outils de travail deviennent réservés aux membres. Les dépôts GitHub migrent vers une organisation WBA, avec redirection des anciens liens. Surtout, le service de PKI (Public Key Infrastructure, l'autorité qui délivre les certificats d'identité des équipements) et l'annuaire Cloud Discovery gardent leur nom sous le domaine open-lan.org, mais sont réservés aux membres de la WBA [2] [3].

La WBA promet dans sa FAQ la continuité des déploiements existants, du statut de certification et du support technique [13]. Une chose reste en revanche hors de portée du public : les notes de version complètes, les rapports de test, les résultats du labo et la roadmap détaillée sont réservés aux membres [4]. Retenez ce point, il reviendra dans la grille d'achat.

Le ticket d'entrée n'a rien de prohibitif. D'après la grille publiée par la WBA, à reconfirmer au moment de candidater, le niveau Principal coûte 14 000 USD d'entrée puis 19 000 USD par an, le niveau Contributor 9 000 USD puis 8 500 USD par an pour les organisations de moins de 50 M USD de revenu [14]. Pour un opérateur, c'est gérable. Pour un acheteur qui voulait justement « ne dépendre de personne », c'est une dépendance de plus à budgéter.

Côté gouvernance, le conseil d'administration de la WBA réunit notamment AT&T, Boingo, Charter, Cisco, Comcast, HPE, Intel, Reliance Jio et RUCKUS Networks [1] [15]. Des opérateurs, mais aussi trois grands noms du Wi-Fi propriétaire : Cisco, HPE et RUCKUS. Rien d'anormal : ils siègent dans toutes les instances du secteur. Raison de plus pour ne pas confondre gouvernance ouverte et neutralité garantie.

Reste le chiffre qui fait les titres : « plus de 500 000 bornes OpenWiFi déployées dans le monde », avec AT&T, Telus, Boingo, Ask4, Pavlov ou WorldVue parmi les adopteurs [1]. C'est un cumul déclaratif, sans méthode publiée, qui ne dit ni combien de bornes sont actives ni quand elles ont été posées. L'accroche du même communiqué parle d'ailleurs de « devices », un périmètre plus large. Quant au seuil des 100 000, annoncé en septembre 2024, le titre du communiqué parle d'équipements, bornes et commutateurs, mais son texte de bornes OpenWiFi seules [20] : trop flou pour en tirer un taux de croissance. Claus Hetting, chez Wi-Fi NOW, juge pour sa part le projet encore petit [16]. Ma lecture : OpenWiFi est sorti du laboratoire, il n'est pas encore un standard de fait.

## Ouvert jusqu'où ? Un passeport n'est pas un contrôle technique

« Open » est un mot qui rassure les comités d'achat. Il mérite d'être déplié, couche par couche.

L'architecture, d'abord, est lisible. Sur chaque borne tourne un agent, uCentral, qui dialogue avec une passerelle côté cloud par un canal chiffré. Autour de cette passerelle, quelques services gèrent l'authentification, la configuration et les mises à jour [8] [19]. Le tout se déploie en conteneurs, via Docker Compose ou Helm [9]. On peut donc l'héberger soi-même, ou l'acheter en service : NetExperience, Shasta Cloud, RG Nets ou Join Digital figurent parmi les offres commerciales de l'écosystème [17] [18].

Le code de gestion est réellement ouvert : les fichiers de licence des principaux dépôts, firmware des bornes compris, portent la BSD 3-Clause, une licence permissive [6] [8]. Mais « BSD-3 » décrit les dépôts OpenLAN, pas l'image qui tourne dans la borne. Ce firmware est une distribution dérivée d'OpenWrt, le Linux embarqué de référence pour les routeurs [4] [6]. Le noyau reste sous GPL-2.0, chaque paquet OpenWrt garde sa licence, les composants du fondeur de puces aussi. D'où une exigence déjà défendue sur ce blog le 25 décembre : une nomenclature logicielle (SBOM, Software Bill of Materials) par image livrée.

Tout en bas de la pile, il y a la radio. Dans la version 5.1.1, le paquet du firmware Wi-Fi 7 de Qualcomm n'est pas compilé à partir de sources : il installe des fichiers binaires livrés tout prêts [6]. Ce n'est pas un reproche, c'est la pratique courante du Wi-Fi. Mais cela fixe la limite exacte de la promesse. Le cerveau de la borne est ouvert ; sa voix ne l'est pas.

![Vue éclatée d’une borne Wi-Fi : couches logicielles ouvertes, puce radio opaque](https://storage.googleapis.com/wifirst-tech-blog.firebasestorage.app/images/openwifi-wba-code-ouvert-cles-changent-de-main-inline-1.png)
*Code de gestion ouvert, radio fermée : la promesse « open » s'arrête juste au-dessus de la puce.*

Reste le label. « OpenLAN Certified » a une définition officielle, et elle est étroite : l'équipement supporte la racine PKI OpenLAN et le protocole uCentral, si bien que n'importe quel cloud OpenLAN peut le trouver, l'authentifier et le gérer [3]. C'est un passeport, pas un contrôle technique. Il garantit que la borne peut passer d'un cloud à l'autre ; il ne dit rien de ses freins. La page ne décrit ni test radio, ni audit de sécurité, ni conformité CE. Si l'on vous vend une borne « certifiée sécurité » sur cette base, méfiez-vous.

Même prudence pour le catalogue. Le projet revendique plus de 100 modèles interopérables, bornes et commutateurs confondus ; côté bornes, on y trouve Edgecore, Zyxel, HFCL, Senao, CIG et une demi-douzaine d'autres fabricants [4]. Son laboratoire, opéré par Candela Technologies, ne passe pourtant les tests de régression, de performance et de radio que sur 12 bornes et 6 commutateurs à chaque version, choisis par vote des membres [4]. La seule question qui compte : le modèle proposé est-il dans le labo, pour la version proposée ?

Et une compatibilité peut s'arrêter. La version 5.0, en mai 2026, a retiré deux bornes Edgecore Wi-Fi 6E, les OAP101-6E et OAP101e-6E, restées sur la branche 4.2 [4]. Au 30 décembre cohabitent une 5.1.1 courante, une 5.2 en release candidate et une 4.2.9 de maintenance, limitée aux correctifs [4]. Rien de public ne garantit qu'un modèle acheté sur une version majeure sera porté sur la suivante.

## La porte de sortie tient dans une clé

Imaginez une voiture dont n'importe quel garage peut ouvrir le capot, lire les schémas et remplacer les pièces. Mais dont seule une concession agréée peut programmer une nouvelle clé. Vous êtes libre de choisir votre mécanicien ; vous l'êtes beaucoup moins de changer de serrure. C'est, en simplifiant à peine, la situation d'OpenWiFi au 1er janvier.

![Une borne, deux plateformes cloud possibles, une voie verrouillée](https://storage.googleapis.com/wifirst-tech-blog.firebasestorage.app/images/openwifi-wba-code-ouvert-cles-changent-de-main-inline-2.png)
*Changer de contrôleur ressemble à un aiguillage : encore faut-il savoir qui tient la barrière.*

La mécanique est la suivante [3] [5]. Chaque borne reçoit en usine un certificat de naissance, signé par une racine de confiance qui appartient à la communauté et qu'une autorité accréditée opère. Ce certificat lui permet d'obtenir ses certificats opérationnels, renouvelés automatiquement par le protocole EST (Enrollment over Secure Transport, RFC 7030). Depuis la refonte dite PKI 2.0, racine créée le 14 mai 2025 et exploitation confiée à Insta, les durées sont fixées : dix ans pour la naissance, cinq ans pour l'opérationnel, trois ans pour le contrôleur, vingt ans pour l'autorité [5]. Cette PKI est à ne pas confondre avec celle d'OpenRoaming, une infrastructure distincte.

Pour trouver son contrôleur, la borne a deux chemins. Le premier est l'annuaire Cloud Discovery, où les fabricants enregistrent les équipements dès l'usine, un service réservé aux membres de la WBA [3] [4]. Le second est local : des options DHCP (138 et 224) depuis la 4.1.1, ou un enregistrement DNS depuis la 4.2 [4]. Pour la réversibilité, c'est une excellente nouvelle. Un opérateur qui maîtrise son DHCP peut, en principe, rediriger un site vers un autre contrôleur sans demander la permission à personne.

En principe seulement, car il reste un second verrou. Le contrôleur, lui aussi, doit présenter un certificat issu de cette PKI : pour un contrôleur auto-hébergé, la procédure de déploiement demande un paquet de certificat serveur obtenu via les outils PKI OpenLAN [9]. La page d'adhésion demande par ailleurs que les certificats de naissance des équipements proviennent de la PKI OpenLAN, et non d'une PKI privée [4].

D'où une question que je n'ai vue tranchée nulle part. Un opérateur non membre qui veut héberger son propre contrôleur pour des bornes d'origine peut-il obtenir ce certificat sans adhérer, ou devra-t-il passer par un fournisseur membre ? Qui renouvellera les certificats d'équipement d'un parc exploité par un non-membre ? Aucune source publique ne répond. La réponse est peut-être simple, peut-être déjà prévue. Mais c'est exactement le point à faire trancher par écrit, par la WBA ou par le soumissionnaire, avant toute signature.

L'inquiétude n'a rien de théorique : la chaîne de confiance d'OpenWiFi a déjà changé une fois. L'ancienne PKI, opérée par DigiCert, voyait ses certificats arriver à expiration et son service de redirection promis à l'arrêt en mars 2026 ; des outils de secours, dont un kit hors ligne, ont été prévus pour les bornes non migrées [5]. Transition bien gérée. Mais la leçon demeure : la dépendance la plus critique d'un parc ouvert n'est pas le code, c'est la clé, et son gardien peut changer pendant la vie du parc.

```mermaid
flowchart LR
    U["Usine : certificat de naissance<br/>signé par la racine OpenLAN"] --> B["Borne OpenWiFi"]
    B -->|"chemin 1"| D["Annuaire Cloud Discovery<br/>réservé aux membres WBA"]
    D -->|"redirection"| C["Contrôleur uCentral<br/>cloud fournisseur ou auto-hébergé"]
    B -.->|"chemin 2 : options DHCP ou DNS"| C
    B -->|"renouvellement EST"| P["PKI OpenLAN<br/>réservée aux membres WBA"]
    P -->|"certificat serveur"| C
    C -->|"mise à jour firmware"| R{"Borne restreinte ?"}
    R -->|"oui"| S["Signature vérifiée"]
    R -->|"non"| G["Validation générique<br/>de l'image"]
    style D fill:#4a2b2b,stroke:#cc0000,stroke-width:2px,color:#fff
    style P fill:#4a2b2b,stroke:#cc0000,stroke-width:2px,color:#fff
```
*La chaîne de confiance d'une borne OpenWiFi : deux services réservés aux membres de la WBA, un chemin de découverte qui reste local, une signature conditionnelle.*

Dernier point, souvent oublié : changer de cloud ne transporte pas tout. Les modèles de configuration propres à chaque contrôleur, l'historique de télémétrie, les clés Wi-Fi individuelles par chambre ou par logement, les intégrations avec le PMS (Property Management System, le logiciel de gestion hôtelière) restent à migrer. La portabilité de la borne n'est pas la portabilité du service.

## Firmware : qui signe, qui corrige, jusqu'à quand

Précision de méthode : rien de ce qui suit n'a été testé sur banc. C'est une lecture de la documentation et du code publics, pas un audit.

Le protocole uCentral prévoit une signature du firmware, mais la définit comme optionnelle, avec un code d'erreur dédié, « Missing signature » [8]. Dans le script de mise à jour livré avec la 5.1.1, la signature n'est vérifiée que si la borne a été placée en mode restreint, via le paramètre restrict.sysupgrade [7]. Sinon, le système fait une validation générique de l'image (format, compatibilité matérielle), puis la flashe.

Lisons ce constat pour ce qu'il est. Le mécanisme existe, côté borne comme côté contrôleur [7] [8] ; il n'est simplement pas universel. Cela ne veut pas dire qu'une borne accepte le premier firmware venu : il faudrait d'abord prendre la main sur le canal de gestion. Pour un acheteur, la question devient en revanche très concrète. Les bornes sont-elles livrées restreintes ? Qui détient la clé de signature ? Comment est-elle renouvelée, et révoquée ?

Et qui signe, au juste ? Aucune source publique ne désigne un signataire unique des images [4] [6]. Le projet publie des binaires, des ODM (Original Design Manufacturers, ces usines qui conçoivent du matériel vendu sous d'autres marques) fabriquent les bornes, des intégrateurs les déploient. Chacun tient un maillon, personne n'est désigné de bout en bout. ABI Research pointait ce trou dès fin 2023 : pas de responsable unique du support [21]. L'analyse a trois ans ; la question n'a pas pris une ride.

Les valeurs par défaut pèsent autant que le code. En mars 2026, la note de version de la 4.2.3 annonçait « Security fix: insecure controller mode is no longer on by default », et corrigeait la vérification du nom d'hôte du contrôleur [4]. Le projet corrige, tant mieux. Mais une borne restée sur une version antérieure garde son comportement d'avant : la sécurité d'un parc OpenWiFi se juge version par version.

Reste la durée. Je n'ai trouvé dans la documentation publique aucune date de fin de support, ni par modèle ni par branche. Les notes complètes étant réservées aux membres, je n'en conclus pas qu'elle n'existe pas ; j'en conclus qu'il faut la demander par écrit. Pour un réseau multi-sites, la conséquence est directe : une mise à jour se qualifie par couple modèle × version, jamais au nom d'« OpenWiFi » en général.

![Banc de test de bornes et checklist d’appel d’offres](https://storage.googleapis.com/wifirst-tech-blog.firebasestorage.app/images/openwifi-wba-code-ouvert-cles-changent-de-main-inline-3.png)
*Une mise à jour se qualifie sur banc, modèle par modèle et version par version, pas sur la foi d'une étiquette.*

## Europe : une conformité sans nom ne prouve rien

Le communiqué du 3 décembre glisse une phrase qui fera mouche en soutenance : la communauté aurait atteint la conformité « for relevant EU cybersecurity regulation » [1]. Quel texte ? Quel périmètre de produits ? Quel organisme, quelle preuve ? Rien n'est précisé.

Le calendrier européen aide à deviner, sans trancher. Depuis le 1er août 2025, l'acte délégué (UE) 2022/30, qui complète la directive RED (Radio Equipment Directive), impose des exigences de cybersécurité à certaines catégories d'équipements radio [11]. Les normes harmonisées correspondantes, la série EN 18031, ont été publiées au Journal officiel avec des restrictions [23]. Cet acte sera abrogé avec effet au 11 décembre 2027, par le règlement délégué (UE) 2026/339 [11] [22].

La date n'est pas anodine, à mon sens : c'est aussi celle de l'application générale du Cyber Resilience Act (CRA), le règlement (UE) 2024/2847 [10]. Mon hypothèse est que la conformité revendiquée vise RED et les normes EN 18031. Ce n'est qu'une hypothèse. Ce qui est sûr, c'est qu'elle ne peut pas se lire comme « OpenLAN est conforme au CRA ». Ce texte fait peser l'essentiel de ses obligations sur le fabricant qui met un produit sur le marché. Une organisation qui soutient un projet open source peut relever du statut d'intendant de logiciel ouvert (article 24), aux obligations plus légères, qui ne vaut pas conformité d'un produit. Et l'application générale du texte n'interviendra que dans moins d'un an. La seule pièce qui compte reste la déclaration UE de conformité du modèle proposé, avec les normes qu'elle cite.

Une partie du CRA s'applique pourtant déjà. Depuis le 11 septembre 2026, les fabricants doivent signaler les vulnérabilités activement exploitées et les incidents graves : alerte précoce sous 24 heures, notification sous 72 heures, puis rapport final [10]. Cette obligation vaut aussi pour les produits déjà sur le marché [12]. Les autres exigences ne s'appliqueront qu'aux produits mis sur le marché à partir du 11 décembre 2027 ; ceux vendus avant n'y seront soumis qu'en cas de modification substantielle [12]. Parmi ces exigences : une période de support d'au moins cinq ans en principe, et une date de fin de support affichée à l'achat [12].

J'en tire deux conséquences, à faire valider par vos juristes. Première conséquence : des bornes achetées en 2027, avant le 11 décembre, pourraient échapper à l'obligation légale de période de support. Si vous voulez cinq ans de correctifs, écrivez-le au contrat. Seconde conséquence : l'open source rend facile un geste lourd de sens. Selon le CRA, un importateur ou un distributeur qui commercialise un produit sous son nom ou sa marque, ou un tiers qui le modifie substantiellement avant de le mettre à disposition, endosse les obligations du fabricant [12]. Un opérateur qui compile son propre firmware ou rebadge des bornes pourrait donc devenir fabricant au sens du texte, sans vraiment l'avoir décidé.

## Ma position : neuf preuves et un test de sortie

Faut-il fuir l'Open Wi-Fi ? Non. L'intérêt est réel, et rare : découpler l'achat des bornes du cloud de gestion, doubler une source matérielle, lire le code qui pilote son parc. Sur des parcs qui durent plusieurs cycles de contrat, c'est un levier de négociation que peu de constructeurs propriétaires offrent. L'arrivée à la WBA, fondée en 2003, apporte en prime une structure établie, des opérateurs au conseil et une proximité naturelle avec OpenRoaming [1].

Mais l'ouverture déplace le coût, elle ne le supprime pas. Quelqu'un doit intégrer, tester, qualifier les versions, signer, corriger et tenir les engagements de service. Dans un modèle propriétaire, ce quelqu'un a un nom sur le contrat. Dans un modèle ouvert, il faut l'y écrire. Voici la grille que je mettrais dans un cahier des charges 2027.

| # | Question à poser | Preuve exigée |
|---|---|---|
| 1 | Le couple modèle + version proposé est-il publié, et testé dans le labo OpenLAN ? | Lien de release et rapport de test |
| 2 | Les bornes sont-elles livrées restreintes ? Qui détient la clé de signature, comment est-elle renouvelée et révoquée ? | Démonstration du refus d'une image non signée |
| 3 | Qui suit les correctifs d'OpenWrt, du noyau et de la radio, et sous quel délai contractuel jusqu'à une image livrée pour nos modèles ? | Historique des douze derniers mois |
| 4 | Quelle date de fin de support, par modèle et par branche ? | Engagement écrit, mois et année |
| 5 | Qui est le fabricant au sens du droit européen, et sur quelles normes s'appuie-t-il ? | Déclaration UE de conformité du modèle |
| 6 | Qui détient le certificat serveur du contrôleur ? Que se passe-t-il si le fournisseur, ou nous, ne sommes pas membres de la WBA ? | Réponse écrite, idéalement confirmée par la WBA |
| 7 | Qui peut modifier l'enregistrement Cloud Discovery de nos bornes ? La bascule par DHCP ou DNS est-elle supportée ? | Procédure documentée |
| 8 | Un site pilote peut-il basculer vers un second contrôleur sans intervention physique, configuration et clés par utilisateur comprises ? | Procès-verbal de test |
| 9 | Quelle politique d'identifiants par défaut et de correctifs amont ? Quels outils d'assistance à distance l'image embarque-t-elle (le profil 5.1.1 inclut rtty et tmate [6]), et comment sont-ils encadrés ? | Configuration durcie, livrée et documentée |

Et un test, un seul, qui vaut toutes les plaquettes commerciales. Avant la commande, une borne de chaque modèle proposé change de cloud, puis revient. Sans intervention physique, sans ticket au fabricant, sans adhésion improvisée. Si le soumissionnaire ne sait pas le démontrer, l'ouverture ne vaut pas un point dans la notation.

Mon verdict : oui à OpenWiFi en lot pilote, sous ces conditions. Non à un référencement sur la seule foi de l'étiquette « open ». Le 1er janvier, le code ne changera pas de licence. Ce qui change de main, c'est le trousseau. Un acheteur avisé ne demande pas si la porte est ouverte ; il demande qui garde les clés.

_Vues personnelles, pas position Wifirst._

## Sources

1. Communiqué TIP / WBA (EIN Presswire), 03/12/2026 — https://www.einpresswire.com/article/960295401/tip-s-openlan-graduates-to-wireless-broadband-alliance-for-accelerated-global-adoption
2. Documentation OpenLAN, « Moving to WBA » et annonce du transfert, 12/2026 — https://docs.open-lan.org/news/moving-to-wba ; https://docs.open-lan.org/news/openlan-joins-wba
3. Documentation OpenLAN, « OpenLAN Certified and PKI » — https://docs.open-lan.org/openlan-pki
4. Documentation OpenLAN : versions, labo de test, matériel, adhésion — https://docs.open-lan.org/releases/releases ; https://docs.open-lan.org/releases/releases/openwifi-5 ; https://docs.open-lan.org/releases/releases/openwifi-4 ; https://docs.open-lan.org/learn-more/test-and-validation ; https://docs.open-lan.org/learn-more/openlan-hardware ; https://docs.open-lan.org/membership/join-openlan ; https://github.com/wireless-broadband-alliance/openlan-docs
5. Telecom Infra Project, « The OpenLAN Community's Journey to PKI 2.0 » — https://www.telecominfraproject.com/post/the-openlan-community-s-journey-to-pki-2-0
6. Code wlan-ap v5.1.1 (profils, paquet radio, correctifs, licence) — https://github.com/wireless-broadband-alliance/wlan-ap/tree/v5.1.1 ; https://github.com/wireless-broadband-alliance/wlan-ap/blob/v5.1.1/profiles/ucentral-ap.yml ; https://github.com/wireless-broadband-alliance/wlan-ap/blob/v5.1.1/feeds/qca-wifi-7/ath12k-firmware/Makefile ; https://github.com/wireless-broadband-alliance/wlan-ap/tree/v5.1.1/patches-25.12
7. Script de mise à jour et schéma uCentral — https://github.com/wireless-broadband-alliance/wlan-ucentral-schema/blob/e2934931479fe732f076e8e32d551b4042bd06d6/command/cmd_upgrade.uc ; https://github.com/wireless-broadband-alliance/wlan-ucentral-schema/blob/main/schema/unit.yml
8. Passerelle OWGW : protocole et gestion des commandes — https://github.com/Telecominfraproject/wlan-cloud-ucentralgw/blob/master/PROTOCOL.md ; https://github.com/Telecominfraproject/wlan-cloud-ucentralgw/blob/master/src/RESTAPI/RESTAPI_device_commandHandler.cpp
9. Déploiement du Cloud SDK, README PKI 2.0 — https://github.com/Telecominfraproject/wlan-cloud-ucentral-deploy/blob/main/README.PKI2.0.md
10. Commission européenne, Cyber Resilience Act : résumé et obligations de signalement — https://digital-strategy.ec.europa.eu/en/policies/cra-summary ; https://digital-strategy.ec.europa.eu/en/policies/cra-reporting
11. Conseil de l'UE, document ST-6429/26 (abrogation de l'acte délégué RED), 02/2026 — https://data.consilium.europa.eu/doc/document/ST-6429-2026-INIT/en/pdf
12. Règlement (UE) 2024/2847 (Cyber Resilience Act), texte officiel — https://eur-lex.europa.eu/eli/reg/2024/2847/oj ; reproduction consultée (Springlex) : https://www.springlex.eu/en/packages/cra/cra-regulation/article-13/ ; https://www.springlex.eu/en/packages/cra/cra-regulation/article-21/ ; https://www.springlex.eu/en/packages/cra/cra-regulation/article-22/ ; https://www.springlex.eu/en/packages/cra/cra-regulation/article-69/
13. WBA, page OpenLAN et FAQ — https://wballiance.com/openlan/
14. WBA, types d'adhésion — https://wballiance.com/join-us/type-of-membership/
15. SecurityBrief UK et IT Brief, 12/2026 ; WBA, conseil d'administration — https://securitybrief.co.uk/story/wireless-broadband-alliance-to-take-over-openlan-in-2027 ; https://itbrief.co.uk/story/wireless-broadband-alliance-to-take-over-openlan-in-2027 ; https://wballiance.com/board-of-directors/
16. Wi-Fi NOW (Claus Hetting), 07/12/2026 — https://wifinowglobal.com/news-blog/roundup-eeros-new-enterprise-offering-openwifi-moves-to-wba-solums-halow-consortium-halow-for-europe/
17. Telecom Infra Project, compte rendu du sommet mondial OpenLAN 2026, 04/2026 — https://www.telecominfraproject.com/post/proof-in-production-inside-the-2026-openlan-global-summit
18. Telecom Infra Project, compte rendu HiTEC 2026 (hôtellerie), 07/2026 — https://www.telecominfraproject.com/post/hitec-2026-recap-openwifi-is-emerging-as-the-blueprint-for-hospitality-networking
19. PLVision, « How OpenWiFi Works », 17/06/2026 — https://plvision.eu/blog/networking/how-openwifi-works
20. Telecom Infra Project, seuil des 100 000 équipements, 09/2024 — https://newswire.telecomramblings.com/2024/09/tip-openlan-exceeds-100000-enterprise-grade-devices-including-openwifitm-access-points-and-openlan-switches-showcasing-market-growth-and-scalability/
21. ABI Research, note d'analyse sur OpenWiFi, 21/12/2023 — https://abiresearch.com/market-research/insight/7782944-openwifis-disruptive-potential-will-remain
22. Secure by Design Handbook, abrogation de l'acte délégué RED, 29/04/2026 — https://www.securebydesignhandbook.com/blog/2026/04/29/red-cybersecurity-act-repealed
23. Décision d'exécution (UE) 2025/138 (normes EN 18031) — https://eur-lex.europa.eu/eli/dec_impl/2025/138/oj/eng
