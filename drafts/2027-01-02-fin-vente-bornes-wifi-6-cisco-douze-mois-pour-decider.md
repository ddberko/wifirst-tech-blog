## Le 2 janvier, rien ne s'est éteint

Dans les couloirs d'hôtels, sur les plateaux de bureaux et au plafond des chambres étudiantes, les bornes Wi-Fi ont passé le réveillon comme n'importe quelle autre nuit. Elles ont diffusé, authentifié, encaissé le pic de connexions de minuit. Personne n'a rien remarqué.

Pourtant, depuis le 31 décembre 2026, Cisco ne vend plus ses bornes Wi-Fi 6 d'intérieur, qu'elles portent le nom Catalyst ou Meraki. Plus de matériel neuf, plus d'accessoires, plus de licences associées.

Rien ne s'éteint, et c'est précisément le piège. Une fin de vente ne coupe aucun service : le support constructeur court jusqu'au 31 décembre 2031. Mais elle lance un compte à rebours pour tous ceux qui exploitent du sans-fil sur des dizaines ou des centaines de sites : chaînes hôtelières, enseignes de retail, gestionnaires de résidences, DSI multisites. La prochaine borne ajoutée pour une extension, la prochaine borne grillée un samedi d'affluence, le prochain renouvellement de contrat : chacun de ces gestes banals change de nature à partir d'aujourd'hui.

Côté Catalyst, la gamme pilotée par un contrôleur, l'échéance qui compte tombe dans douze mois. Côté Meraki, la gamme administrée depuis le cloud, le calendrier publié tient en deux dates, et il faut le lire sans lui faire dire ce qu'il ne dit pas. Dans les deux cas, la bonne question n'est pas « quand dois-je remplacer ? ». C'est « que dois-je décider avant que le choix ne m'échappe ? ».

## Ce qui s'arrête, et quand

Une fin de vente ressemble à l'arrêt de fabrication d'un modèle de voiture. Votre voiture roule toujours, le garage la révise encore, le constructeur publiera des rappels de sécurité pendant des années. Mais la concession ne vous en vendra plus une neuve pour agrandir la flotte. Et le jour où il faudra la remplacer, vous découvrirez peut-être que le nouveau modèle ne rentre pas dans votre garage. Tout l'enjeu des mois qui viennent tient dans cette dernière phrase.

Le texte de référence est le bulletin de fin de vie EOL15855, publié par Cisco le 30 mars 2026 et mis à jour le 4 décembre [1]. Il couvre les Catalyst 9105AX, 9115AX, 9120AX et 9130AX, les Meraki MR36, MR36H, MR44, MR46 et MR46E, plus leurs antennes et fixations. La MR28 d'intérieur et les modèles d'extérieur en sont explicitement exclus.

| Jalon | Date |
|---|---|
| Fin de vente (matériel, accessoires, licences) | 31/12/2026 |
| Dernière expédition | 31/03/2027 |
| Fin des versions de maintenance logicielle (Catalyst) | 31/12/2027 |
| Fin de l'analyse de panne de routine (Catalyst) | 31/12/2027 |
| Dernier rattachement à un nouveau contrat de service (Catalyst) | 31/12/2027 |
| Dernier renouvellement de contrat de service (Catalyst) | 31/03/2031 |
| Dernier jour de support, correctifs de sécurité compris | 31/12/2031 |

```mermaid
gantt
    title Bornes Wi-Fi 6 Cisco, les échéances du bulletin EOL15855
    dateFormat YYYY-MM-DD
    axisFormat %Y
    section Achat
    Fin de vente                    :milestone, 2026-12-31, 0d
    Dernières expéditions           :2027-01-01, 2027-03-31
    section Catalyst
    Maintenance logicielle et nouveaux contrats :crit, 2027-01-01, 2027-12-31
    Renouvellement des contrats existants       :2027-01-01, 2031-03-31
    Correctifs de vulnérabilité     :2027-01-01, 2031-12-31
    section Catalyst et Meraki
    Support constructeur            :2027-01-01, 2031-12-31
```

Trois groupes de références sont sortis du catalogue plus tôt. Le bulletin amendé avance la fin de vente des C9120AXE et C9120AXP au 10 juillet 2026, du C9120AXI au 31 juillet et du C9130AXI au 23 novembre [1]. Motif invoqué par Cisco : des matériaux disponibles épuisés plus tôt que prévu. Leurs autres jalons ne bougent pas. Cisco n'en dit pas plus, et je ne relierai pas ces avances à la pénurie de mémoire qui agite le marché : le bulletin ne fait pas ce lien.

Reste une nuance capitale pour les parcs Meraki. Pour les références MR, le bulletin renvoie à la politique de fin de vie Meraki, dont la page ne publie que deux dates : fin de vente au 31 décembre 2026, fin de support au 31 décembre 2031 [2]. Aucun jalon intermédiaire d'arrêt du firmware n'y figure. Si l'on vous explique que vos MR44 perdront leurs correctifs fin 2027, c'est une extrapolation que rien ne confirme. La matrice de compatibilité Meraki n'assigne d'ailleurs, à ce jour, aucune version maximale aux MR36, MR44 et MR46 [17].

## Douze mois pour figer le logiciel et signer les contrats

Pour un parc Catalyst, le 31 décembre 2027 cumule plusieurs fins. Celle qui fait peur n'est pas la bonne.

Ce jour-là s'arrêtent les versions de maintenance logicielle : plus de nouvelles fonctions, plus de corrections de bugs non critiques. Les correctifs de vulnérabilité, eux, courent jusqu'au 31 décembre 2031. Cisco dit même continuer à publier du logiciel pour ces produits, à sa discrétion, jusqu'au dernier jour de support [1]. Vos bornes ne deviennent pas des passoires en 2028. Elles cessent d'évoluer.

Le même jour tombe l'échéance que personne n'a dans son tableur : la dernière date pour rattacher un nouveau contrat de service à un équipement non couvert, en même temps que la fin de l'analyse de panne [1]. Bornes achetées hors contrat, lots hérités du rachat d'un site, rechanges jamais déclarées : passé cette date, plus de rattrapage. Les contrats existants, eux, se renouvellent jusqu'au 31 mars 2031.

C'est aussi l'année pour choisir la branche d'IOS XE, le système des contrôleurs Catalyst 9800, sur laquelle le parc finira sa vie. La 26.2 est un train à support étendu : 48 mois de versions de maintenance à partir de la 26.2.1, et elle supporte toujours les 9105, 9115, 9120 et 9130 [15][16]. Tentant.

Sauf qu'elle ne laisse plus joindre les bornes Wave 2 (le Wi-Fi 5 de seconde vague), dont les Aironet 1800, 2800, 3800 et 4800. La 26.1, elle aussi à support étendu avec 48 mois de versions de maintenance, est le dernier train qui les accepte [15][16]. Sur un parc mélangé, monter en 26.2 pour sécuriser ses 9120 peut laisser sur le carreau les vieilles 2800 du même contrôleur. À l'autre bout, les successeurs imposent un plancher, de la 17.15.2 pour les 9176 et 9178 à la 17.18.2 pour les 9171I et 9174 [4][6][7][8].

Ma lecture : le train cible se choisit maintenant, à l'intersection de trois contraintes. Les bornes Wave 2 encore en service, les successeurs à venir, l'horizon 2031. Sur ce dernier point, demandez à Cisco par écrit quel train portera vos bornes jusqu'au bout. Les documents publics que j'ai lus ne le tranchent pas pour le 9800.

![INLINE 1](https://storage.googleapis.com/wifirst-tech-blog.firebasestorage.app/images/fin-vente-bornes-wifi-6-cisco-douze-mois-pour-decider-inline-1.png)
*Trois horizons : 88 jours pour les dernières livraisons, douze mois pour les contrats Catalyst, cinq ans avant la fin du support.*

## Étendre ou remplacer : décider par zone, pas par borne

Le réflexe est connu. Un hôtel ajoute une aile de vingt chambres, et l'on pose trois bornes Wi-Fi 7 flambant neuves au milieu d'un étage équipé en 9120. C'est, à mon sens, exactement ce qu'il ne faut pas faire.

Le guide de migration de Cisco explique pourquoi [13]. Les 9105, 9115 et 9120 ne gèrent pas GCMP-256, une suite de chiffrement 256 bits activable sur les réseaux Wi-Fi récents. Quand elle est configurée, le roaming (le passage d'une borne à l'autre) d'un terminal Wi-Fi 6E ou 7 entre ces bornes et des 9130, 9124, 916x ou 917x peut devenir impossible, prévient Cisco. Le même document rappelle que mélanger des générations différentes dans une même zone de couverture n'a jamais fait partie de ses recommandations.

Avec GCMP-256 activé, un terminal Wi-Fi 7 dans un couloir mixte, c'est un salarié dont le badge n'ouvre qu'une porte sur deux. Il avance, il bute, il rebrousse chemin, et l'utilisateur appelle le support pour un « Wi-Fi qui coupe ». Ma recommandation va plus loin que le texte de Cisco : migrer par bâtiment ou par zone de roaming entière, jamais borne par borne. Pour les MR36, MR44 et MR46, la question n'est pas documentée ; testez avant de généraliser.

Le Wi-Fi 7 impose aussi ses règles de sécurité : WPA3 ou Enhanced Open (le chiffrement des réseaux ouverts), plus la protection des trames de gestion et des balises [13]. Autrement dit, pas de Wi-Fi 7 sur un réseau resté en WPA2.

Côté Meraki, le piège est plus sournois. Des versions MR 31.1.x à 32.1.3, un seul SSID (nom de réseau) non conforme, par exemple un WPA2-Personal conservé pour des capteurs, ramène la borne Wi-Fi 7 en Wi-Fi 6E. Le réglage par groupe de SSID n'arrive qu'en 32.1.4 [18][13]. Le réseau WPA2 des imprimantes se traite donc avant la première borne Wi-Fi 7, pas après. Et même une fois tout aligné, c'est le terminal qui décide de son roaming, comme je l'expliquais [le 22 décembre](https://wifirst-tech-blog.web.app/post?slug=mlo-roaming-wifi-7-borne-propose-terminal-dispose).

Rester homogène suppose d'en avoir les moyens. Votre stock de rechange, d'abord. Le reconditionné ensuite : le programme Cisco Refresh peut en proposer jusqu'au dernier jour de support, mais en quantités limitées, dans certains pays et au premier arrivé [1]. Pour Meraki enfin, la MR28 n'est pas dans l'avis et n'a aucune date de fin de vie publiée [1][2]. Ce n'est pas pour autant une MR44 bis : 2x2, lien montant à 1G, alimentation 802.3af, pas de radio de scan dédiée [12]. Elle bouche un trou dans une zone calme, pas dans un lobby bondé.

```mermaid
flowchart TD
    A["Besoin : ajouter ou remplacer une borne"] --> B{"Rechange du même modèle en stock ?"}
    B -->|"Oui"| C["Poser la borne homogène, recompléter le stock"]
    B -->|"Non"| D{"Reconditionné ou MR28 acceptable pour la zone ?"}
    D -->|"Oui"| C
    D -->|"Non"| E["Migrer la zone de roaming entière"]
    E --> F["Vérifier PoE, vitesse de port, câble, SSID et licence"]
```

Quant à attendre le Wi-Fi 8 pour sauter une génération, le calendrier [détaillé le 19 décembre](https://wifirst-tech-blog.web.app/post?slug=wifi-8-calendrier-ratification-achats-ap-2027) ne règle rien pour les douze prochains mois. Vos pannes n'attendront pas la ratification.

## Le successeur n'est pas un clone

Revenons au garage trop étroit. Pour chaque borne retirée, Cisco désigne un successeur dans sa gamme Wi-Fi 7 [1]. Sur le papier, la correspondance est propre. Sur le terrain, elle dépend de trois choses que le catalogue ne voit pas : la puissance disponible sur le port du switch, la vitesse de ce port et le câble qui les relie.

Les bornes sont alimentées par le câble réseau lui-même, grâce au PoE (Power over Ethernet). Trois normes coexistent : 802.3af, la plus modeste, 802.3at, dite PoE+, et 802.3bt pour les appareils gourmands. Voici ce que deviennent les successeurs selon le port qui les alimente [4][5][6][7][8] :

| Borne retirée | Successeur | Lien max | Sur port 802.3at | Sur port 802.3af |
|---|---|---|---|---|
| C9105AXI | 9171I ou 9172I | 2,5G | Radios complètes | 2,4 GHz en 1x1 seulement |
| C9105AXW, MR36H | 9172H | 2,5G | Radios complètes, sortie PoE coupée | 2,4 GHz en 1x1, sortie PoE coupée |
| MR36 | 9172I | 2,5G | Radios complètes | 2,4 GHz en 1x1 seulement |
| C9115AXI, MR44 | 9174I | 5G | Chaînes radio complètes, lien limité à 2,5G, USB coupé | 2,4 GHz en 1x1 seulement |
| C9120AXI, MR46 | 9176I | 10G | 2,4 GHz réduit à 2x2, lien à 2,5G, USB coupé | Radios éteintes |
| C9130AXI | 9178I | 2 x 10G | Dégradé : radios réduites, USB coupé | Radios éteintes |

Les versions à antennes externes basculent vers la 9174E, ou vers la 9179F pour certaines 9130AXE à antenne stade [1].

Le cas qui devrait inquiéter l'hôtellerie et la résidence étudiante, c'est la borne murale. Prenez une chambre équipée d'une C9105AXW, branchée sur un switch d'étage en 802.3af. Elle y tourne aujourd'hui en 2x2 (deux chaînes radio) sur ses deux bandes, avec un lien à 2,5G [9]. Posez à sa place la 9172H, son successeur désigné, sur le même port. Il ne reste que la bande 2,4 GHz, en 1x1, avec une sortie PoE coupée (elle l'était déjà sur ce port avec la 9105AXW) [5][9]. Une borne neuve qui fait nettement moins bien que celle qu'elle remplace.

Si votre installation compte sur cette sortie PoE pour un téléphone ou un décodeur en chambre, notez que la fiche de la 9172H la donne coupée en 802.3at aussi. La MR36 suit la même pente : 802.3af et 15 W au maximum aujourd'hui [10], alors que la 9172I qui la remplace réclame du 802.3at pour ses radios complètes [5].

```mermaid
flowchart TD
    A["Port de switch en 802.3af"] --> B{"Successeur désigné posé sur ce port"}
    B -->|"9171I, 9172I, 9172H, 9174I"| C["Fonctionne, mais en 2,4 GHz 1x1 seulement"]
    B -->|"9176I, 9178I"| D["Radios éteintes, préconfiguration seulement"]
    C --> E["Switch ou injecteur plus puissant à budgéter"]
    D --> E
```

Plus haut dans la gamme, l'écart se creuse. La MR46 exige déjà du 802.3at [11], et sa remplaçante y perd de la capacité. Pour tout exploiter, il faut du 802.3bt : la fiche Cisco annonce 39 W côté borne pour la 9176 (classe 5) et 47 W pour la 9178I (classe 6) [7][8]. C'est la consommation de la borne ; ce que votre switch réserve par port peut différer, et se vérifie avant tout dimensionnement. Quant au câble, le 10G demande du Cat6 ou du Cat6A, le Cat5e plafonnant à 5G [7][8].

![INLINE 2](https://storage.googleapis.com/wifirst-tech-blog.firebasestorage.app/images/fin-vente-bornes-wifi-6-cisco-douze-mois-pour-decider-inline-2.png)
*Avant de chiffrer une borne, auditer le port : budget PoE, vitesse, catégorie de câble.*

Ma conclusion sur ce point : le successeur désigné est une indication de catalogue, pas un remplacement port pour port. L'ordre des opérations s'inverse. D'abord le budget PoE de chaque switch, la vitesse de chaque port, la catégorie de chaque câble. Ensuite seulement, le prix des bornes.

Un remplacement est aussi un changement contractuel. Les CW917x demandent une licence active pour toutes leurs fonctions : un abonnement Cisco Networking Subscription, en version Wireless Essentials ou Wireless Advantage [5][14]. À expiration, le trafic passe toujours, mais la gestion par les plateformes Cisco se restreint, les mises à jour se limitent aux correctifs de sécurité et aux bugs critiques, et l'accès au support Cisco via l'abonnement est coupé [14]. Pour les CW917x pilotées par Meraki, je n'ai trouvé aucune source officielle sur le mode de licence (co-terminaison ou abonnement) : faites-le confirmer par écrit. Le volet prix et licences a fait l'objet d'[un article le 10 décembre](https://wifirst-tech-blog.web.app/post?slug=record-wifi-entreprise-3t-2026-prix-licences), je n'y reviens pas.

Pour un opérateur de Wi-Fi managé, toute cette section se résume à une ligne du contrat de niveau de service (SLA) : quand la borne de remplacement exige un switch plus puissant, qui paie le switch ? Si la réponse n'est pas écrite, elle se négociera en pleine panne.

## Rechange et accessoires : l'inventaire que personne ne fait

Première urgence : les commandes passées avant le 31 décembre doivent être expédiées avant le 31 mars 2027 [1]. Il reste 88 jours. Vérifiez chaque ligne ouverte, pas seulement le bon de commande global.

Deuxième sujet, le retour matériel sous garantie (RMA). Les bornes Meraki d'intérieur bénéficient d'une garantie « à vie », mais cette vie s'arrête à la fin de support, le 31 décembre 2031 [19][2]. Les pages que j'ai lues ne précisent pas si la borne livrée en échange sera identique ou un successeur : posez la question. Si c'est un successeur, vous retrouvez le problème du port 802.3af, un soir, sur un site sans technicien. Côté Cisco, la politique générale prévoit des pièces de remplacement pendant cinq ans après la fin de vente [3]. Pour les Catalyst, la couverture contractuelle se vérifie avant fin 2027 [1].

Troisième sujet, le volume. Voici une règle pour raisonner, qui est une hypothèse pédagogique et non une donnée : rechanges = parc × taux de panne annuel × années restantes. Mille bornes, 1 % de pannes par an, cinq ans : 50 bornes. Remplacez ces chiffres par votre propre historique de RMA, puis ajoutez ce que tout le monde oublie, les extensions : chambres ajoutées, surfaces réaménagées. En retail multisite, gardez un modèle homogène par site et un stock central. Sinon, chaque panne devient un mini-projet.

Dernier sujet, les accessoires. Mon comptage du tableau 2 du bulletin, fait maison sur extraction du PDF, donne 350 références, dont 122 sans produit de migration, soit 35 % [1]. Toutes ne sont pas des accessoires : on y trouve aussi des conditionnements, des packs et des options de licence. Le noyau certain, ce sont 28 références Meraki d'antennes et de fixations sans successeur (14 MA-ANT-3, 12 MA-MNT, 2 MA-UMNT), auxquelles s'ajoutent notamment l'entretoise et le capot du C9105AX.

Pas de référence de migration ne veut pas dire incompatible. La fiche de la 9174 liste des antennes MA-ANT-3 parmi les antennes existantes supportées, adaptateurs éventuels compris [6]. Les fiches 9174, 9176 et 9178 déclarent réutilisables les supports d'anciennes bornes Cisco, sans liste de modèles [6][7][8]. Avant de jeter quoi que ce soit, testez sur site, surtout pour les fixations MR.

![INLINE 3](https://storage.googleapis.com/wifirst-tech-blog.firebasestorage.app/images/fin-vente-bornes-wifi-6-cisco-douze-mois-pour-decider-inline-3.png)
*Un stock de rechange se dimensionne sur son propre historique de pannes, extensions comprises.*

## Six mois de préavis « typique », et parfois bien moins

La politique publique de Cisco annonce les fins de vente « typiquement » six mois à l'avance, et Meraki dit la même chose [3][2]. Pour le cas général, l'avis a été généreux : 276 jours entre l'annonce du 30 mars et le 31 décembre.

Pour ces trois groupes avancés, le compte est tout autre. Entre l'annonce initiale et la nouvelle date, il s'est écoulé au plus 102 jours pour les C9120AXE et AXP, 123 jours pour le C9120AXI et 238 jours pour le C9130AXI. « Au plus », parce que les amendements sont forcément postérieurs à l'annonce initiale et que leur date de publication n'est pas établie. Le préavis réel a donc été plus court.

« Typiquement » n'est pas un engagement. Le marché croît vite : 3,3 milliards USD au troisième trimestre 2026 selon IDC, en hausse de 24,4 %, avec Cisco à 37,5 % de part. Les délais s'allongent et les prix montent sous l'effet de la pénurie mémoire [20][21]. Dans ce contexte, quelques mois de préavis valent moins qu'il n'y paraît.

Voici les clauses que je proposerais. C'est une recommandation personnelle, pas une pratique documentée :

- notification de tout changement de date sous un délai fixé au contrat ;
- fenêtre minimale de dernière commande après notification, par exemple 90 jours ;
- droit de dernier achat réservé, pour les pièces comme pour les extensions ;
- substitution soumise à équivalence de PoE, de lien montant, de fixation et de licence, les surcoûts d'infrastructure étant imputés au fournisseur ;
- validité des devis alignée sur les délais réels de livraison.

Côté exploitant, un geste gratuit : s'abonner aux notifications constructeur (cway.cisco.com/mynotifications), pour ne pas découvrir un amendement en passant commande.

## Ma position : une fin de vente se pilote comme un projet

Le pire scénario n'est pas la borne qui lâche en 2031. C'est celle qui lâche en 2028 sur un site sans rechange ni contrat, branchée sur un port 802.3af, et dont le remplacement transforme un ticket d'incident en chantier électrique. Ce scénario-là se prévient dans les douze prochains mois, pas après.

Je tranche donc : un avis de fin de vente ne se range pas dans un dossier, il ouvre un projet. Voici la feuille de route que je fixerais pour les 90 prochains jours.

1. **Inventaire par référence exacte.** Une MR36 n'est pas une MR36H, un C9120AXI n'est pas un C9120AXE, et leurs dates diffèrent parfois.
2. **Commandes ouvertes.** Confirmer l'expédition de chaque ligne avant le 31 mars 2027.
3. **Audit d'infrastructure.** Budget PoE par switch, vitesse de port, catégorie de câble, site par site.
4. **Contrats Catalyst.** Lister les équipements non couverts et les rattacher avant le 31 décembre 2027.
5. **Stock de rechange.** Dimensionné sur votre historique de pannes, extensions comprises.
6. **Socle logiciel.** Train IOS XE cible choisi, SSID WPA2 identifiés et traités.
7. **Contrat fournisseur.** Clauses de préavis et de substitution, abonnement aux notifications.

La fin de vente arrête les achats, pas le parc. Mais elle déplace la charge de la preuve. Jusqu'au 31 décembre, c'était au constructeur de fournir. Désormais, c'est à vous d'avoir prévu.

---

_Vues personnelles, pas position Wifirst._

## Sources

1. Cisco, EOL15855 (amendé), bulletin de fin de vente des bornes Wi-Fi 6 d'intérieur, 30/03/2026, mis à jour 04/12/2026 : <https://www.cisco.com/c/en/us/products/collateral/wireless/catalyst-9100ax-access-points/meraki-wi-fi-6-indoor-access-points-eol.html> ; PDF : <https://www.cisco.com/c/en/us/products/collateral/wireless/catalyst-9100ax-access-points/meraki-wi-fi-6-indoor-access-points-eol.pdf> ; version française : <https://www.cisco.com/c/en/us/products/collateral/wireless/catalyst-9100ax-access-points/meraki-wi-fi-6-indoor-access-points-eol-fr.pdf>
2. Meraki, produits et dates de fin de vie : <https://documentation.meraki.com/Platform_Management/Product_Information/End-of-Life_Notices/Meraki_End-of-Life_(EOL)_Products_and_Dates>
3. Cisco, politique de fin de vente et de fin de vie : <https://www.cisco.com/c/en/us/products/eos-eol-policy.html>
4. Cisco, fiche technique 9171 : <https://www.cisco.com/site/us/en/products/collateral/networking/wireless/access-points/wireless-9171-series-acc-point-ds.html>
5. Cisco, fiche technique 9172 : <https://www.cisco.com/c/en/us/products/collateral/wireless/catalyst-9100ax-access-points/wireless-9172-series-access-points-ds.html>
6. Cisco, fiche technique 9174 : <https://www.cisco.com/c/en/us/products/collateral/wireless/catalyst-9100ax-access-points/wireless-9174-series-access-points-ds.html>
7. Cisco, fiche technique 9176 : <https://www.cisco.com/c/en/us/products/collateral/wireless/wireless-9176-series-access-points-ds.html>
8. Cisco, fiche technique 9178 : <https://www.cisco.com/c/en/us/products/collateral/wireless/catalyst-9100ax-access-points/wireless-9178-series-access-point-ds.html>
9. Cisco, fiche technique Catalyst 9105 : <https://www.cisco.com/c/en/us/products/collateral/wireless/catalyst-9100ax-access-points/datasheet-c78-744062.html>
10. Meraki, fiche technique MR36 : <https://documentation.meraki.com/Wireless/Product_Information/Overviews_and_Datasheets/MR36_Datasheet>
11. Meraki, fiche technique MR46 : <https://documentation.meraki.com/Wireless/Product_Information/Overviews_and_Datasheets/MR46_Datasheet>
12. Meraki, fiche technique MR28 : <https://documentation.meraki.com/Wireless/Product_Information/Overviews_and_Datasheets/MR28_Datasheet>
13. Cisco, migrer vers le Wi-Fi 7 et le 6 GHz, rév. 10.0, 22/07/2026 : <https://www.cisco.com/c/en/us/support/docs/wireless/catalyst-9800-series-wireless-controllers/223061-migrate-to-wi-fi-7-and-6ghz.html>
14. Cisco, FAQ produits et licences Wi-Fi 7, 02/2026 : <https://www.cisco.com/c/en/us/products/collateral/wireless/wi-fi-7-products-licensing-faq.pdf>
15. Cisco, versions IOS XE recommandées pour les contrôleurs 9800, 18/12/2026 : <https://www.cisco.com/c/en/us/support/docs/wireless/catalyst-9800-series-wireless-controllers/214749-tac-recommended-ios-xe-builds-for-wirele.html>
16. Cisco, notes de version 9800, IOS XE 26.2.x, mises à jour le 17/12/2026 : <https://www.cisco.com/c/en/us/td/docs/wireless/controller/9800/26-2/release-notes/rn-26-2-x-9800.html>
17. Meraki, restrictions de versions firmware : <https://documentation.meraki.com/Platform_Management/Product_Information/Compatibility_and_Firmware/Firmware_Upgrades/Product_Firmware_Version_Restrictions>
18. Meraki, guide de configuration WPA3 : <https://documentation.meraki.com/Wireless/Design_and_Configure/Configuration_Guides/Encryption_and_Authentication/WPA3_Encryption_and_Configuration_Guide>
19. Meraki, RMA, garanties et fin de vie : <https://documentation.meraki.com/Platform_Management/Dashboard_Administration/Troubleshooting_and_Support/Support/Returns_(RMAs),_Warranties_and_End-of-Life_Information>
20. IDC, marché WLAN entreprise au 3T 2026, 10/12/2026 : <https://www.idc.com/resource-center/blog/enterprise-wlan-market-grows-24-4-to-3-3-billion-in-3q26-driven-by-accelerating-wi-fi-7-adoption/>
21. Dell'Oro, marché WLAN au 1T 2026, 04/06/2026 : <https://www.delloro.com/news/wlan-market-continues-double-digit-growth-in-1q-2026-despite-memory-shortage/>
