## Le seul équipement que l'opérateur ne choisit pas

Dans un hôtel, l'opérateur Wi-Fi choisit presque tout. Les bornes, leur place au plafond, le contrôleur, le firmware, le plan de fréquences. Tout, sauf ce que le client tient dans sa main : le téléphone de l'année, le PC portable prêté par son employeur, la console de ses enfants.

Ce parc-là, personne ne le maîtrise. Il se renouvelle chaque jour à la réception d'un hôtel, à chaque rentrée dans une résidence étudiante, à chaque admission dans un hôpital. Et c'est précisément sur lui que repose la promesse vedette du Wi-Fi 7 : le MLO (Multi-Link Operation), la capacité d'un appareil à se connecter sur plusieurs bandes de fréquences à la fois, pour passer de l'une à l'autre quand la qualité se dégrade.

Pourquoi en parler maintenant ? Le 15 décembre, la Wi-Fi Alliance a publié le bilan de son premier événement d'interopérabilité incluant du Wi-Fi 8. Vingt-sept entreprises, trois sites, 444 tests, dont une nette majorité sans problème. Mais deux phrases du compte rendu devraient faire réfléchir quiconque va signer un engagement de service. L'usage du MLO « variait selon les terminaux Wi-Fi 7 », reflet de capacités et de configurations différentes. Et les réponses des clients aux demandes de changement de borne « continuent de produire une expérience utilisateur incohérente ».

Ma position tient en une phrase. Sur un parc qu'on ne contrôle pas, on ne peut promettre ni le MLO ni un temps de bascule entre bornes : on peut promettre un plancher de service tenu sur un seul lien, et des résultats mesurés par famille de terminaux.

## Offert, négocié, utilisé : trois promesses qu'on confond

Imaginez que le MLO soit un pass de métro valable sur trois lignes. L'opérateur ouvre les trois lignes et les entretient. Il peut vérifier que le voyageur a bien le pass en poche. Ce qu'il ne peut pas faire, c'est l'obliger à changer de ligne quand la sienne est bloquée en plein tunnel.

Cette image sépare trois niveaux de promesse que les propositions commerciales mélangent volontiers :

1. **Offert.** Le réseau, ou plus exactement le SSID (le nom de réseau que voient les clients), annonce le MLO. Cela dépend de choix qui appartiennent à l'opérateur : bandes activées, sécurité, firmware. Ce niveau se garantit.
2. **Négocié.** Le terminal s'associe effectivement sur plusieurs liens. Cela dépend du couple réseau-terminal. Ce niveau se mesure.
3. **Utilisé, avec bénéfice.** Le trafic passe sur le bon lien au bon moment. Cela dépend de la puce, du pilote, du système d'exploitation. Ce niveau s'observe, au mieux.

Le roaming, ce passage d'une borne à l'autre quand on se déplace, obéit à la même logique : la borne propose, le terminal dispose. Un SLA (Service Level Agreement, l'engagement contractuel de qualité) honnête porte donc sur le niveau 1 et sur un plancher mesuré. Jamais sur le niveau 3.

### Le pass ne dit pas comment on voyage

Même une fois le multi-liens négocié, tous les terminaux ne voyagent pas de la même façon. Le standard prévoit plusieurs modes. Trois suffisent ici (il en existe d'autres, dont le NSTR, où l'appareil ne peut pas émettre sur un lien pendant qu'il reçoit sur l'autre) :

- **MLSR** (Multi-Link Single Radio) : un seul lien actif à la fois. C'est le socle. Le voyageur prend une ligne et, pour en changer, doit marcher jusqu'à un autre quai.
- **EMLSR** (Enhanced MLSR) : une seule radio écoute plusieurs liens mais n'en utilise qu'un. Le voyageur attend sur une mezzanine d'où il voit tous les quais, et descend vers la première rame qui arrive.
- **STR** (Simultaneous Transmit and Receive) : émission et réception simultanées sur plusieurs liens. Deux rames à la fois, les bagages répartis entre les deux.

Ces capacités varient d'une puce à l'autre. Le relevé présenté à [Cisco Live EMEA en février 2025](https://www.ciscolive.com/c/dam/r/ciscolive/emea/docs/2025/pdf/BRKEWN-2025.pdf), avec les pilotes de l'époque, en donne une idée. Intel BE200 : deux liens, EMLSR mais pas STR. Qualcomm 7850 : deux liens, STR en 5 et 6 GHz mais pas EMLSR. Pixel 8 et suivants : les deux. Galaxy S24 Ultra : trois liens, STR sans EMLSR. Ce tableau a presque deux ans. C'est une photo d'époque, pas l'état du marché.

Pour Apple, je ne m'avancerai pas. La marque annonce le MLO sur ses iPhone récents sans en préciser le mode. Les descriptions publiées depuis début 2025 sur ses terminaux, iPhone comme Mac, par Cisco, HPE Juniper Mist, un blog technique indépendant et l'intégrateur Enlayer, font état de comportements différents, parfois contradictoires. Quand quatre sources sérieuses ne s'accordent pas, la seule position défendable est de mesurer soi-même.

Android ajoute sa propre couche d'incertitude. [Ce sont les fabricants de puces](https://source.android.com/docs/core/connect/wifi-7) qui écrivent les algorithmes d'usage des liens. Des applications disposant de privilèges système peuvent ensuite les faire basculer entre plusieurs modes : défaut, faible latence, haut débit, basse consommation. Deux téléphones Android posés sur la même table, face à la même borne, peuvent donc faire des choix différents.

```mermaid
flowchart TD
    A["SSID en WPA3 ou OWE ?"] -->|"Non : WPA2 ou ouvert"| X1["Lien unique, Wi-Fi 6 au mieux"]
    A -->|"Oui"| B{"Terminal associé en multi-liens ?"}
    B -->|"Non"| X2["Lien unique"]
    B -->|"Oui"| C["Mode : MLSR, EMLSR ou STR"]
    C --> D["Liens réellement utilisés"]
    D --> E["Service mesuré par cohorte"]
    X1 --> E
    X2 --> E
    subgraph roam["Roaming : la borne propose, le terminal dispose"]
        R1["Borne envoie une requête BTM"] --> R2{"Réponse du terminal"}
        R2 -->|"Accepte"| R3["Réassociation constatée ?"]
        R2 -->|"Refuse, avec code de statut"| R4["Reste sur sa borne"]
        R2 -->|"Ne répond pas"| R4
    end
    R3 --> E
    R4 --> E
    style A fill:#1f3b5c,stroke:#00a8cc,stroke-width:2px,color:#fff
    style R1 fill:#1f3b5c,stroke:#00a8cc,stroke-width:2px,color:#fff
    style E fill:#1f3b5c,stroke:#00a8cc,stroke-width:2px,color:#fff
    style B fill:#4a4a4a,stroke:#cccccc,stroke-width:2px,color:#fff
    style X1 fill:#4a4a4a,stroke:#cccccc,stroke-width:2px,color:#fff
    style X2 fill:#4a4a4a,stroke:#cccccc,stroke-width:2px,color:#fff
    style C fill:#5c431f,stroke:#e0a030,stroke-width:2px,color:#fff
    style D fill:#5c431f,stroke:#e0a030,stroke-width:2px,color:#fff
    style R2 fill:#5c431f,stroke:#e0a030,stroke-width:2px,color:#fff
    style R3 fill:#5c431f,stroke:#e0a030,stroke-width:2px,color:#fff
    style R4 fill:#5c431f,stroke:#e0a030,stroke-width:2px,color:#fff
```
*En bleu, ce que l'opérateur maîtrise ; en ambre, ce que décide le terminal ; en gris, ce qui dépend des deux.*

## Deux liens établis, un seul qui travaille

Prenez un PC portable Windows récent, dans un bureau équipé de bornes Wi-Fi 7 haut de gamme. Il établit deux liens, l'un en 6 GHz, l'autre en 5 GHz. On l'éloigne volontairement de la borne. Le 6 GHz, qui porte moins loin, s'affaiblit. Le PC reste pourtant accroché dessus jusqu'à environ -84 dBm, un niveau où presque plus rien ne passe, et perd le ping pendant 5 à 8 secondes. Pendant tout ce temps, le lien 5 GHz est là. Négocié, disponible, inutilisé.

Ce n'est pas une fiction. C'est ce qu'a [documenté l'intégrateur Enlayer](https://enlayer.com/wi-fi-7-reality-check/) le 10 décembre, à partir de captures réalisées en octobre sur une infrastructure Cisco récente (contrôleur 9800 en IOS-XE 17.18, bornes CW9176I). Les deux PC embarquaient des puces Intel BE201 et Qualcomm FastConnect 7800. Le Qualcomm s'annonce capable de STR, mais aucun usage simultané des deux liens n'a été observé. Un MacBook Air, lui, bascule entre 6 et 5 GHz sans la moindre trame de gestion dans les captures : d'après Enlayer, il met simplement un lien en veille et reprend sur l'autre, sans rompre la session.

Il faut lire ce retour avec la rigueur qu'on exige des vendeurs. Sur une journée de suivi, le contrôleur a vu le PC Intel utiliser parfois le 5 GHz. Les auteurs reconnaissent que leurs tests ne suffisent peut-être pas à déclencher le STR. Un bureau, une poignée de terminaux, un contrôleur : c'est une observation, pas un taux. Mais il suffit d'une observation de ce genre pour rendre intenable une clause contractuelle sur le niveau 3.

### Les beaux chiffres viennent de parcs homogènes

Les résultats flatteurs existent aussi. Ils sortent d'essais menés sur des parcs choisis. L'[essai de terrain de la Wireless Broadband Alliance](https://tmt.knect365.com/media/82d63d8e/WBA-Wi-Fi-7-Phase2-MLO-Enterprise-Field-Trials-Report-ATT-Ruckus-Intel-v1.0.0-FInal-5da9cf04cfc8eff5bab7a5347dd30ee2.pdf) (WBA) avec AT&T, Ruckus et Intel portait sur des PC équipés de la même puce Intel BE200, en EMLSR : cinq pour les débits, deux pour la latence. Sous interférence, la latence aller d'un flux RTP (le protocole qui transporte voix et vidéo en temps réel) passe de 9 à 5 ms en descendant, et de 3 à 1 ms en montant. C'est un vrai gain.

Côté débit, le tableau est plus contrasté. En canal propre, le gain descendant atteint 42 % avec deux canaux de 40 MHz, mais tombe à 2,87 % avec un couple de 40 et 160 MHz. La valeur de l'EMLSR dépend donc de la largeur de canal et du bruit ambiant. Quant à ce que donne un parc mélangé, je n'ai rien trouvé de publié.

Retenez la leçon dans les deux sens. Le MLO aide surtout quand la capacité manque, par interférence ou par canaux étroits, apporte parfois très peu quand un seul lien suffit, et rien du tout quand le terminal ne s'en sert pas.

![Entonnoir des liens radio : offerts, négociés, utilisés](https://storage.googleapis.com/wifirst-tech-blog.firebasestorage.app/images/mlo-roaming-wifi-7-borne-propose-terminal-dispose-inline-1.png)
*Offert, négocié, utilisé : à chaque étage de l'entonnoir, des liens radio disparaissent.*

## Avant le terminal, le cadenas du réseau

Un hôtel qui garde un réseau invité ouvert, avec sa page d'accueil où l'on coche les conditions d'utilisation, vient de renoncer au Wi-Fi 7 pour tous ses clients. Il ne le sait probablement pas. Ses bornes affichent « Wi-Fi 7 » sur la fiche technique, et aucun client n'en profitera.

La règle est nette, et Cisco la rappelle dans son [guide de migration](https://www.cisco.com/c/en/us/support/docs/wireless/catalyst-9800-series-wireless-controllers/223061-migrate-to-wi-fi-7-and-6ghz.html) mis à jour en juillet. Pas de Wi-Fi 7 ni de MLO pour un client connecté en WPA2, la génération de sécurité précédente. Pas davantage sur un réseau ouvert, le cas du portail captif classique. Il faut soit du WPA3, soit de l'OWE (Opportunistic Wireless Encryption), un chiffrement sans mot de passe pensé pour les réseaux publics.

Pour les intégrateurs, le détail compte : en WPA3-Personal, la variante exigée est la plus récente, avec la méthode d'authentification SAE-EXT-KEY (AKM 24 ou 25) et le chiffrement GCMP-256.

Sur les réseaux invités, Cisco juge prématuré de basculer vers un SSID uniquement en OWE. Sa recommandation : deux SSID aux noms distincts, l'un ouvert en 5 GHz, l'autre en OWE sur 5 et 6 GHz. Je partage ce choix, et il faut en tirer la conséquence. Le MLO devient un bonus réservé à ceux qui rejoignent le bon réseau avec un terminal qui sait s'en servir. Un bonus, pas une promesse.

Le mode de compatibilité a son propre piège. Le « WPA3-Personal Compatibility » permet de garder les anciens terminaux sur le même réseau. Mais pour y faire du Wi-Fi 7, un terminal doit comprendre de nouveaux éléments d'annonce de sécurité, dits RSNO. [CableLabs note en août](https://www.cablelabs.com/blog/wi-fi-7-wpa3-security-compatibility-device-manufacturers) que beaucoup d'appareils ne les prennent pas encore en charge : ils restent en Wi-Fi 6 et en WPA2. Le filet de sécurité des anciens terminaux devient un plafond pour une partie des nouveaux.

Les résidences étudiantes ont leur problème à elles. Quand elles reposent sur des clés individuelles (DPSK, Dynamic Pre-Shared Key), chaque résident a la sienne, ce qui permet de cloisonner les appareils de chacun. Or [chez Zyxel](https://community.zyxel.com/en/discussion/30419/nebula-19-10-ap-fw-7-20-security-methods-for-802-11be-wifi-7-radios), le firmware 7.20 a écarté en 2025 ce type de clés des radios en mode Wi-Fi 7. Le constructeur [annonçait leur retour avec la version 7.40](https://community.zyxel.com/en/discussion/28852/heads-up-latest-wi-fi-7-enforces-new-mlo-change-zyxel-implement-in-7-20), dont la [note de version de juillet 2026](https://community.zyxel.com/en/discussion/33699/release-note-zyxel-be-series-access-point-v7-40-patch-1-firmware-has-been-released) les prend en charge sur les SSID WPA3. Avec des conditions : une licence Pro Pack et la [liaison obligatoire de chaque clé à des adresses MAC déclarées](https://community.zyxel.com/en/discussion/33835/enhancing-wi-fi-security-with-dppsk-support-for-wpa3), ce qui oblige à désactiver l'adresse aléatoire sur les appareils personnels. Ce n'est qu'un constructeur, et la vérification doit se faire marque par marque. Mais l'arbitrage existe : entre la segmentation par clé, telle que les résidents la connaissent, et les exigences du Wi-Fi 7. Il faut le dire au bailleur avant la signature, pas après la première réclamation.

### « Compatible » ne veut pas dire « même comportement »

Le [rapport de compatibilité H3C](https://www.h3c.com/en/Support/Resource_Center/EN/Home/Public/00-Public/Technical_Documents/Product_Literature/Endpoints_Test_Reports/H3C_WLAN_Wi_Fi_7_Endpoints-25089/?CHID=1133850) de juillet, mené sur des versions logicielles figées, commence par une bonne nouvelle. Sur les terminaux Wi-Fi 7 Intel, Qualcomm, Apple, Samsung et Pixel examinés, le roaming rapide (802.11r) et l'aide au roaming (802.11k/v) sont notés compatibles.

Le même rapport relève que 23 terminaux ne négocient pas le MLO en WPA2 : rien d'anormal, c'est la règle ci-dessus, même si H3C parle de « limite du terminal ». Plus gênant, le roaming entre services de chiffrements différents, de WPA2 vers WPA3 et inversement, échoue sur plusieurs terminaux, dont des iPhone 17. H3C teste sur ses propres bornes et ne mesure ni l'usage des liens ni les temps de roaming.

Même sur un parc géré, la version de pilote fait la loi. Microsoft conditionne le Wi-Fi 7 en entreprise à un Windows 11 24H2 à jour, des pilotes certifiés et du WPA3-Enterprise. Un blog technique indépendant a relevé en septembre que les puces Intel BE2xx demandent le pilote 24.70 ou plus pour y faire du MLO. Si un DSI qui maîtrise ses postes doit suivre les pilotes à la décimale près, imaginez le parc d'un hôtel.

## Roaming : la borne propose, le terminal dispose

Reprenons le métro. Le roaming piloté par le réseau, c'est l'annonce au haut-parleur qui suggère de changer de quai. Le voyageur l'entend ou pas. Il obéit ou pas.

Dans un couloir d'hôtel, un client marche en plein appel vidéo. Il passe sous une borne toute proche. Son téléphone reste pourtant accroché à celle du bout du couloir, de plus en plus lointaine. Le réseau peut lui suggérer de changer. Il ne peut pas l'y obliger, sauf à le déconnecter.

![Couloir d'hôtel équipé de deux bornes au plafond](https://storage.googleapis.com/wifirst-tech-blog.firebasestorage.app/images/mlo-roaming-wifi-7-borne-propose-terminal-dispose-inline-2.png)
*La borne voisine est plus proche, mais c'est le terminal qui décide quand partir.*

Le mécanisme s'appelle BTM (BSS Transition Management, défini par la norme 802.11v). La borne envoie une requête qui recommande une autre borne ; le terminal la suit ou l'ignore. Seule l'option « disassociation imminent » force la sortie, au prix d'une déconnexion, comme le rappelle la [documentation Cisco](https://www.cisco.com/c/en/us/support/docs/wireless/catalyst-9800-series-wireless-controllers/221671-understand-802-11r-11k-11v-fast-roams-on.html) sur le 9800.

Le terminal répond avec un code de statut : accepté, ou motif de refus. Le logiciel open source de point d'accès hostapd le journalise sous la forme `BSS-TM-RESP ... status_code=`. En Wi-Fi 7, la requête peut même viser le retrait d'un seul lien, via un bit « Link Removal Imminent ». Plus fin : le terminal reste associé sur ses autres liens.

Soyons justes avec la Wi-Fi Alliance. Son bilan est globalement rassurant : sur l'ensemble de l'événement, seuls 3 des 22 terminaux certifiés participants ont montré des problèmes, dont la nature n'est pas détaillée. Il s'agissait de tests exploratoires, sans verdict. Et sa phrase sur le steering (le pilotage des clients par les bornes) ne vise pas spécifiquement le Wi-Fi 7. Elle dit quelque chose de plus structurel : même dans un événement consacré aux dernières générations, ce problème ancien est toujours là.

Les décisions de roaming restent côté client, et certains constructeurs l'écrivent noir sur blanc. [Apple documente ses seuils](https://support.apple.com/guide/deployment/wi-fi-roaming-support-dep98f116c0f/web). Un iPhone ou un iPad commence à chercher une autre borne quand le signal passe sous -70 dBm, un Mac sous -75 dBm. La cible doit être meilleure de 8 dB pour un appareil iOS en train de transmettre, de 12 dB au repos et sur macOS. La page date de 2024 et ne mentionne pas le MLO. Ces seuils se décident à Cupertino, pas dans votre contrôleur.

### Ce que vit l'utilisateur n'est pas ce que mesure la borne

Retour chez Enlayer. Avec FT (Fast Transition, le roaming rapide de la norme 802.11r), l'échange de clés entre le MacBook et la nouvelle borne dure 17 à 20 ms. Excellent sur le papier. Mais le MacBook reste injoignable 195 à 199 ms à chaque changement de borne, dont environ 179 ms passés à scanner d'autres canaux. Le ping est retardé, pas perdu.

Les PC Windows du même bureau n'utilisaient pas FT et mettaient plus de 500 ms. Après activation du PMK caching (la mise en cache de la clé d'authentification) dans leur profil Wi-Fi, ils passaient sous les 10 ms. Ce réglage résume le sujet : il se fait sur le poste. Possible sur un parc géré, impossible sur le téléphone d'un client d'hôtel.

Reste l'honnêteté sur l'état des connaissances. Je n'ai trouvé aucun taux publié d'acceptation des requêtes BTM par famille de terminaux. Aucune mesure publique de roaming entre bornes en MLO sur smartphone. Aucune statistique sur un parc réel multi-sites. Quiconque vous promet un temps de roaming MLO sur smartphone avance un chiffre pour lequel je n'ai trouvé aucune mesure publiée.

## Ce qu'un contrat peut honnêtement porter

Tout n'est pas incertain partout. Le degré de maîtrise du parc varie selon les métiers, et la promesse doit suivre. Voici la grille que je propose.

| Verticale | Parc | Point dur | Promesse tenable |
|---|---|---|---|
| Hôtellerie | Invités, inconnu, renouvelé chaque jour | Réseau ouvert avec portail = pas de Wi-Fi 7 ; OWE encore inégal | Couverture et plancher en lien unique ; MLO en bonus, sur SSID OWE ou WPA3 |
| Résidences étudiantes | Personnel, très hétérogène, consoles et objets connectés | Clés individuelles (WPA2, DPSK) face aux exigences Wi-Fi 7 | Choix dit au bailleur : clé individuelle en WPA2 sans Wi-Fi 7, ou en WPA3 sous contraintes, MLO à vérifier |
| Retail | Terminaux métier maîtrisés, plus le public | Deux politiques à faire cohabiter | SLA possible sur la flotte métier qualifiée |
| Santé | Chariots et PDA maîtrisés ; appareils des patients non | Continuité voix et applicative pendant le roaming | SLA par modèle et version logicielle qualifiés ; rien de contractuel sur les appareils patients |

Le retail montre la voie : quand le terminal est choisi, on peut contractualiser. Zebra annonce par exemple, dans son [guide de bonnes pratiques](https://www.zebra.com/content/dam/support-dam/en/documentation/unrestricted/guide/software/cisco-wlan-bpg-en.pdf) de mars, un fonctionnement STR multi-radio (STR-MLMR, deux liens actifs au plus) sur ses terminaux ET401, TC501 et TC701. Un engagement constructeur de ce type, vérifié sur banc, permet un SLA sérieux sur la flotte métier. Le smartphone du client qui passe en caisse reste, lui, dans la catégorie bonus.

### Mesurer par cohorte plutôt que promettre au jugé

En octobre, je recommandais ici même une mesure de référence et un inventaire des terminaux. C'était le point de départ. Avec le Wi-Fi 7, sept mesures deviennent indispensables :

1. **La part des clients Wi-Fi 7 réellement associés en multi-liens** (MLD, Multi-Link Device), par SSID et par site, avec la cause quand ce n'est pas le cas : WPA2, réseau ouvert, méthode de sécurité, pilote.
2. **Le mode remonté par le contrôleur** (MLSR, EMLSR, STR) et la répartition des octets par lien, dont la part des clients multi-liens dont la quasi-totalité du trafic reste sur un seul.
3. **Un test de marche en bord de cellule** : durée des trous de connectivité, MLO activé puis désactivé.
4. **Le roaming vu du client** : le trou applicatif scan compris, pas seulement l'échange FT, et la répartition entre FT, PMK caching et authentification complète.
5. **Le BTM de bout en bout** : requêtes envoyées, réponses par code de statut, absences de réponse, réassociation effective et vers quelle borne, déconnexions forcées.
6. **Le plancher** : latence au 95e percentile et taux de perte en lien unique, par cohorte.
7. **Un banc de référence** (iPhone, Galaxy, Pixel, PC Intel, PC Qualcomm, Mac, terminal métier), rejoué à chaque mise à jour d'OS, de pilote ou de firmware de borne.

Deux précautions. On agrège par cohorte, jamais par personne : le RGPD ne pardonne pas un tableau de bord qui suit un résident à la trace. Et les adresses MAC aléatoires des terminaux rendent l'identification du modèle imparfaite. Il faut l'assumer dans les rapports, pas le masquer.

![Banc de mesure par cohorte de terminaux](https://storage.googleapis.com/wifirst-tech-blog.firebasestorage.app/images/mlo-roaming-wifi-7-borne-propose-terminal-dispose-inline-3.png)
*Un banc de référence rejoué à chaque mise à jour d'OS, de pilote ou de firmware : la seule façon de suivre un parc qui bouge.*

## Vendre le plancher, pas le plafond

Le discours commercial du Wi-Fi 7 met le MLO en vitrine, et je comprends pourquoi. Mais sur un parc ouvert, le bénéfice du MLO dépend d'Intel, de Qualcomm, d'Apple, de Google et de Samsung, pas de l'opérateur. Le contractualiser, c'est signer un chèque tiré sur le compte d'un autre.

Ce qu'on peut vendre reste solide. Un réseau qui offre le MLO dans les règles : WPA3 ou OWE, bonnes bandes, firmware tenu à jour. Un plancher garanti en lien unique, avec des seuils de latence et de perte mesurés par cohorte, qui ne dépendent pas de la bonne volonté d'un pilote. Et la transparence sur le reste : ce qui est négocié, ce qui est utilisé, ce qui est refusé.

Mon pari : dans un an, afficher le MLO ne différenciera plus personne, tout le monde l'aura sur sa fiche produit. La différence se fera entre l'opérateur qui promet et celui qui montre, cohorte par cohorte, ce que son réseau délivre réellement. Le jour où un client demandera pourquoi son téléphone reste sur un seul lien, la bonne réponse ne sera pas « c'est la faute du constructeur ». Ce sera un graphique.

## Sources

1. Wi-Fi Alliance, The Beacon, bilan de l'événement d'interopérabilité (15/12/2026) : https://www.wi-fi.org/beacon/the-beacon/wi-fi-8-interoperability-testing-gets-early-start
2. Cisco Live EMEA 2025, session BRKEWN-2025 (février 2025) : https://www.ciscolive.com/c/dam/r/ciscolive/emea/docs/2025/pdf/BRKEWN-2025.pdf
3. Enlayer, The Wi-Fi 7 reality check (10/12/2026) : https://enlayer.com/wi-fi-7-reality-check/
4. H3C, WLAN Wi-Fi 7 Endpoint Compatibility Test Report 6W103 (16/07/2026) : https://www.h3c.com/en/Support/Resource_Center/EN/Home/Public/00-Public/Technical_Documents/Product_Literature/Endpoints_Test_Reports/H3C_WLAN_Wi_Fi_7_Endpoints-25089/?CHID=1133850
5. Cisco, Migrate to Wi-Fi 7 and 6 GHz, Catalyst 9800 (mis à jour le 22/07/2026) : https://www.cisco.com/c/en/us/support/docs/wireless/catalyst-9800-series-wireless-controllers/223061-migrate-to-wi-fi-7-and-6ghz.html
6. Cisco, Understand 802.11r/k/v Fast Roams on 9800 (mis à jour le 20/05/2026) : https://www.cisco.com/c/en/us/support/docs/wireless/catalyst-9800-series-wireless-controllers/221671-understand-802-11r-11k-11v-fast-roams-on.html
7. Android Open Source Project, Wi-Fi 7 (consulté le 22/12/2026) : https://source.android.com/docs/core/connect/wifi-7
8. Wireless Broadband Alliance, Wi-Fi 7 Phase 2 MLO Enterprise Field Trials, AT&T, Ruckus, Intel (2026) : https://tmt.knect365.com/media/82d63d8e/WBA-Wi-Fi-7-Phase2-MLO-Enterprise-Field-Trials-Report-ATT-Ruckus-Intel-v1.0.0-FInal-5da9cf04cfc8eff5bab7a5347dd30ee2.pdf
9. Apple, Wi-Fi roaming support (2024) : https://support.apple.com/guide/deployment/wi-fi-roaming-support-dep98f116c0f/web
10. Apple, spécifications Wi-Fi des appareils Apple (03/11/2026) : https://support.apple.com/guide/deployment/wi-fi-ethernet-specifications-apple-devices-dep268652e6c/web
11. hostapd, src/ap/wnm_ap.c (consulté le 22/12/2026) : https://w1.fi/cgit/hostap/plain/src/ap/wnm_ap.c
12. Zebra, Wi-Fi best practices with Cisco WLAN, MN-005596-01EN Rev. A (10/03/2026) : https://www.zebra.com/content/dam/support-dam/en/documentation/unrestricted/guide/software/cisco-wlan-bpg-en.pdf
13. HPE Juniper Mist, Wi-Fi 7 Guide (14/08/2026) : https://networkingdocs.hpe.com/documentation/us/en/software/mist/wi-fi-7-guide/wi-fi-7-guide.pdf
14. CableLabs, Wi-Fi 7 and WPA3 security compatibility (18/08/2026) : https://www.cablelabs.com/blog/wi-fi-7-wpa3-security-compatibility-device-manufacturers
15. Zyxel Community, security methods for 802.11be radios, firmware 7.20 (22/08/2025) : https://community.zyxel.com/en/discussion/30419/nebula-19-10-ap-fw-7-20-security-methods-for-802-11be-wifi-7-radios
    - Zyxel Community, annonce du changement en 7.20 et du support prévu en 7.40 : https://community.zyxel.com/en/discussion/28852/heads-up-latest-wi-fi-7-enforces-new-mlo-change-zyxel-implement-in-7-20
    - Zyxel, note de version 7.40 patch 1 des bornes BE (juillet 2026) : https://community.zyxel.com/en/discussion/33699/release-note-zyxel-be-series-access-point-v7-40-patch-1-firmware-has-been-released
    - Zyxel Community, DPPSK avec WPA3 : https://community.zyxel.com/en/discussion/33835/enhancing-wi-fi-security-with-dppsk-support-for-wpa3
16. mrncciew, Apple N1 chip and Wi-Fi 7 MLO (18/09/2026) : https://mrncciew.com/2026/09/18/apple-n1-chip-and-wi-fi-7-mlo/
17. mrncciew, Intel BE2xx Wi-Fi 7 MLO fix for WPA3-Enterprise (14/09/2026) : https://mrncciew.com/2026/09/14/intel-be2xx-wi-fi-7-mlo-fix-for-wpa3-enterprise/
18. Microsoft, Introducing Wi-Fi 7 for enterprise connectivity (29/09/2025) : https://techcommunity.microsoft.com/blog/windows-itpro-blog/introducing-wi-fi-7-for-enterprise-connectivity/4456751

_Vues personnelles, pas position Wifirst._
