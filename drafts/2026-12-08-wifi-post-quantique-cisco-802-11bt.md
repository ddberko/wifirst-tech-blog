## Une poignée de main que l'on pourra relire plus tard

Chaque fois qu'un voyageur ouvre son ordinateur dans une chambre d'hôtel, une poignée de main invisible se joue entre sa machine et la borne fixée au plafond du couloir. En une fraction de seconde, les deux appareils s'accordent sur une clé secrète, puis tout le trafic radio part chiffré. Ce rituel se répète à chaque connexion, dans les hôtels, les résidences étudiantes, les magasins et les bureaux. Il repose sur des mathématiques dont le groupe de travail Wi-Fi de l'IEEE (l'organisme qui écrit les standards du Wi-Fi) anticipe lui-même l'affaiblissement face aux progrès de l'informatique quantique.

Le 4 décembre, Cisco a annoncé vouloir prendre de l'avance. À partir de janvier 2027, selon le constructeur, une mise à jour logicielle de ses bornes Wi-Fi 7 activera une cryptographie dite « post-quantique », conçue pour résister à ces futures machines. Microsoft, Intel et Qualcomm sont cités comme partenaires. Le calendrier n'a rien d'un hasard : d'après Cisco, les nouveaux déploiements des systèmes de sécurité nationale américains doivent respecter dès le 1er janvier 2027 le référentiel cryptographique CNSA 2.0 de la NSA.

Pour qui exploite des milliers de bornes chez des hôteliers, des gestionnaires de résidences ou des enseignes, la question tombe vite : faut-il l'activer ? Ma réponse est non, pas encore. L'annonce est une vraie avance de phase, mais elle repose sur un standard encore à l'état de brouillon et sur une chaîne d'appareils très étroite. C'est un engagement de roadmap à graver dans les contrats, pas une protection à promettre aux invités en 2027.

## Le coffre-fort et sa combinaison

Pour mesurer ce que le quantique menace vraiment, il faut séparer deux choses que l'on confond souvent. Imaginez un coffre-fort blindé dont la combinaison serait convenue à voix haute, devant la porte, à chaque ouverture. Le blindage, c'est le chiffrement symétrique qui protège les données une fois la session ouverte : l'AES, en GCMP-256 dans les configurations les plus exigeantes. La combinaison, c'est l'échange de clés du début. D'après l'analyse de Q-Day Countdown [10], le blindage n'est pas le point faible. C'est la combinaison prononcée à voix haute qui pose problème.

Pourquoi ? Parce que cet échange initial s'appuie sur la cryptographie à clé publique, précisément la famille que l'algorithme de Shor saurait casser s'il tournait un jour sur un ordinateur quantique assez puissant. Selon la même source, tous les modes de WPA3 sont exposés : le mode personnel à mot de passe (SAE), le réseau ouvert chiffré (OWE, pour Opportunistic Wireless Encryption) et le mode entreprise 802.1X, où un serveur d'authentification valide chaque utilisateur [10]. La spécification WPA3 v4.0, publiée le 21 octobre 2026, ne contient encore aucun mécanisme post-quantique [10].

D'où la menace que Cisco met en avant, baptisée « harvest now, decrypt later » : récolter maintenant, déchiffrer plus tard [1]. Un attaquant patient enregistre aujourd'hui la poignée de main et le trafic qui suit. Il attend ensuite de disposer de la machine pour retrouver la combinaison, puis rejoue l'enregistrement. Le vol a lieu aujourd'hui ; l'ouverture du coffre, le jour où la machine existe.

Il faut pourtant ramener la menace à sa juste taille. Le chiffrement Wi-Fi ne protège que le saut radio, entre l'appareil et la borne [10]. Une session bancaire ou une messagerie consultée depuis la chambre voyage dans son propre tunnel TLS, que la cassure de la clé Wi-Fi n'ouvre pas à elle seule. Le risque réel porte sur ce qui circule en clair au-dessus de la radio : protocoles internes non chiffrés, objets connectés bavards, applications métier vieillissantes, données à longue durée de vie.

Le quantique n'est donc pas à la porte. Cisco le reconnaît lui-même sur sa page consacrée au sujet : il n'existe « no agreed arrival date » pour un ordinateur quantique capable de casser la cryptographie actuelle [7]. Le NIST, dans son document IR 8547, prévoit toutefois de déprécier la cryptographie à clé publique vulnérable après 2030 et de l'interdire après 2035 [10]. Ce sont ces dates-là, plus que la peur, qui doivent guider un plan d'équipement.

![INLINE 1](https://storage.googleapis.com/wifirst-tech-blog.firebasestorage.app/images/wifi-post-quantique-cisco-802-11bt-inline-1.png)
*L'accord sur la clé, plus que le chiffrement des données : c'est ce moment de la poignée de main que l'informatique quantique menace.*

## Ce que Cisco annonce, et ce que le billet tait

Si tout se passe comme Cisco le décrit, voici la scène de 2027 : un portable Windows équipé d'une puce Wi-Fi Intel négocie une clé résistante au quantique avec une borne Cisco Wi-Fi 7, sans que personne ait touché au matériel. C'est la promesse du billet publié le 4 décembre par Peter Lane, vice-président Product Management Wireless de Cisco [1]. Le constructeur parle de PQC (Post-Quantum Cryptography) « over the air » : de la cryptographie post-quantique appliquée à la liaison radio.

Les rôles sont répartis ainsi. Les bornes Cisco reposent sur du silicium Qualcomm, Intel fournit la puce et le pilote Wi-Fi côté client, Microsoft le logiciel système Windows [1][2]. La base technique est explicitement « the IEEE 802.11bt draft specification ». Selon Cisco, la fonction renforce « over-the-air authentication and key establishment » : exactement la combinaison du coffre-fort. Les mises à jour arriveront « beginning January 2027 » pour « our entire Wi-Fi 7 portfolio ». Argument massue : ajouter des communications résilientes au quantique « without having to rip and replace equipment » [1].

Maintenant, les trous. Le billet ne nomme aucun algorithme : ni ML-KEM (l'échange de clés post-quantique normalisé par le NIST sous la référence FIPS 203), ni algorithme de signature, ni mode hybride. Seulement des algorithmes « NIST-approved » [1]. Aucun numéro de version firmware, aucune release logicielle, aucune liste de modèles de bornes. Le « sans remplacement » vaut pour les bornes, via le firmware ; il ne dit rien des terminaux clients. Et la date de janvier 2027 n'est, à ce jour, confirmée que par Cisco.

Côté contrôleurs, le texte reste flou. Les « Cisco 9800 Series Wireless LAN Controllers and Campus Gateways » seront « refreshed » à partir de janvier 2027, avec « the same quantum-resilient security capabilities » que la nouvelle borne CW9176ISEC [1][2]. Nouvelle génération matérielle ou simple mise à jour logicielle ? Le billet ne tranche pas. Tant que ce n'est pas écrit noir sur blanc, personne ne devrait budgéter ces contrôleurs comme « sans remplacement ».

C'est d'ailleurs là que le récit de Cisco mêle deux sujets qu'il faut séparer. La CW9176ISEC, lancée fin octobre [2][8], dérive de la CW9176I et vise les clients de sécurité nationale ou à forte exigence de conformité. Cisco la présente comme « the only Wi-Fi 7 access point in the industry with quantum-resilient secure boot » [1], et ailleurs comme « industry's first with quantum-resilient capabilities » [2]. Ce sont des revendications de vendeur, non vérifiées de manière indépendante. Son atout est un démarrage sécurisé (secure boot) qui vérifie l'intégrité du logiciel au boot, grâce à des ancres de confiance matérielles et à des algorithmes approuvés par le NIST, en ligne avec CNSA 2.0 [1][2].

Le secure boot vérifie que la serrure n'a pas été trafiquée pendant la nuit. Le PQC « over the air » protège la conversation qui passe par la porte. Le premier est l'atout d'une borne spécialisée ; le second est une fonction firmware destinée, selon Cisco, à tout le parc Wi-Fi 7. Et les capacités mises en avant pour les contrôleurs 9800 relèvent elles aussi du secure boot : rien n'indique explicitement qu'elles touchent à la liaison radio.

Pour compléter la chaîne, Cisco ajoute l'Auto MACsec, qui chiffre le câble entre borne et commutateur. Il est disponible avec IOS XE 26.2.1 sur les commutateurs C9350 et les bornes Wi-Fi 7, et sa protection post-quantique suppose une configuration adaptée [1][2]. Le serveur d'authentification et la PKI qui se trouvent derrière ont déjà été traités sur ce blog ; je n'y reviens pas.

Dernier point, et il pèse : tout ce qui précède vient de Cisco. Nous n'avons trouvé aucun communiqué de Qualcomm, d'Intel ou de Microsoft sur ce partenariat, ni aucune analyse d'analyste indépendant ou de presse spécialisée sur l'annonce du 4 décembre. Une annonce à quatre voix dont une seule s'est exprimée, cela se lit avec prudence.

```mermaid
flowchart LR
    W["PC Windows + puce et pilote Intel"] -->|"PQC radio, draft 802.11bt"| AP["Borne Cisco Wi-Fi 7 (silicium Qualcomm, firmware dès janv. 2027 selon Cisco)"]
    M["iPhone, Android, macOS"] -.->|"non annoncé : repli classique ?"| AP
    I["TV, consoles, objets connectés"] -.->|"non annoncé : repli classique ?"| AP
    AP -->|"Auto MACsec (IOS XE 26.2.1)"| SW["Commutateur C9350"]
    SW --> WLC["9800 Series WLC / Campus Gateway (« refreshed »)"]
    WLC --> AAA["RADIUS / PKI"]
    classDef ok fill:#1f4d3a,stroke:#33cc77,color:#fff
    classDef ko fill:#3a3a3a,stroke:#999,stroke-dasharray:5 5,color:#ddd
    classDef neutral fill:#2b3a42,stroke:#00a8cc,color:#fff
    class W,AP ok
    class M,I ko
    class SW,WLC,AAA neutral
```
*En vert, la seule chaîne annoncée par Cisco ; en pointillé, les clients dont rien ne dit qu'ils suivront en 2027.*

## Un plan d'architecte couvert de crayon rouge

Graver un brouillon de standard dans un firmware, c'est un peu comme couler les fondations d'une maison sur un plan d'architecte encore annoté de 650 remarques au crayon rouge. Les murs seront sans doute au bon endroit. Sans doute.

Le chiffre n'est pas une image. Le projet IEEE P802.11bt est né d'un groupe d'étude dont les comptes rendus remontent à mai 2025 [4]. Son PAR (Project Authorization Request, le mandat officiel) a été approuvé en juillet 2025, et le groupe de travail dédié, le TGbt, s'est formé autour de la session de septembre 2025 [3][10]. Premier brouillon D0.1 en janvier 2026, version D1.0 à l'été 2026. Le vote interne sur cette D1.0 a produit 650 commentaires ; 232 étaient résolus en septembre, et l'éditeur a été chargé de démarrer une D1.1 [3]. Q-Day Countdown avance un taux d'approbation de 89 % lors du vote du 3 septembre, un chiffre que la page IEEE ne reprend pas [10].

Le mandat est large : suites d'authentification et de gestion de clés post-quantiques, algorithmes de signature et d'établissement de clé, un PAKE post-quantique (échange de clés authentifié par mot de passe, appelé à succéder à SAE) et modifications des poignées de main existantes [3][6]. Les contributions déposées donnent la température : ML-KEM dans PASN (la négociation de sécurité avant association), PSK post-quantique (clé partagée), OWE post-quantique, preuve de travail contre le déni de service, fragmentation des trames d'authentification, crypto-agilité [3]. Ce sont des titres de contributions, pas des fonctions actées.

Reste la question de savoir qui tient le crayon. Le TGbt est présidé par Stephen Orr, de Cisco, avec une secrétaire elle aussi issue de Cisco ; les vice-présidences reviennent à Samsung et à CommScope/Ruckus, l'édition du texte à ZTE [3]. Le groupe de travail 802.11 dans son ensemble est présidé par Robert Stacey, d'Intel, et son officier de liaison avec la Wi-Fi Alliance utilise une adresse Cisco [3][5]. Autrement dit, le fournisseur de l'annonce préside le groupe qui rédige le brouillon sur lequel elle repose, et l'un de ses partenaires préside l'instance parente. Rien d'illégitime : la standardisation fonctionne ainsi. C'est même ce qui explique la vitesse d'alignement entre le produit et le texte. Mais tout acheteur doit l'avoir en tête.

Côté calendrier, l'IEEE ne publie aucune date d'approbation. Les lettres de liaison adressées à la Wi-Fi Alliance en mai 2026, puis à la WAA (une organisation distincte) en juillet, ouvrent le dialogue sans fixer ni calendrier de ratification ni exigence de certification. Elles précisent exprimer les vues du groupe de travail, pas celles de l'IEEE [5][6]. L'horizon 2028 qui circule vient d'un tiers [10], et Dotstar présentait 2027-2028 comme une hypothèse optimiste [9]. À ne pas confondre avec 802.11bn, le futur Wi-Fi 8, dont Cisco attend la ratification vers 2028 [13] : ce sont deux chantiers distincts.

```mermaid
flowchart LR
    A["Mai 2025 : groupe d'étude PQC"] --> B["Juil. 2025 : mandat PAR approuvé"]
    B --> C["Sept. 2025 : Task Group TGbt formé"]
    C --> D["Janv. 2026 : brouillon D0.1"]
    D --> E["Été 2026 : brouillon D1.0"]
    E --> F["Sept. 2026 : vote sur D1.0, 650 commentaires"]
    F --> G["D1.1 en chantier"]
    F --> H["4 déc. 2026 : annonce Cisco"]
    H --> I["Janv. 2027 : firmware, date annoncée par Cisco"]
    G -.-> J["Ratification : aucune date IEEE, 2028 selon un tiers"]
    classDef ieee fill:#2b3a42,stroke:#00a8cc,color:#fff
    classDef vendor fill:#4a2b2b,stroke:#cc3333,color:#fff
    classDef unknown fill:#3a3a3a,stroke:#999,stroke-dasharray:5 5,color:#ddd
    class A,B,C,D,E,F,G ieee
    class H,I vendor
    class J unknown
```
*Le produit avance plus vite que le texte : le firmware est promis alors que le brouillon digère encore 650 commentaires.*

## Ce que pèse une poignée de main post-quantique

Une trame qui tenait en deux cents octets en pèse soudain plus de mille quatre cents. C'est, sur un prototype de laboratoire, le prix des clés post-quantiques : elles sont bien plus volumineuses que les clés à courbes elliptiques d'aujourd'hui.

Aucune mesure publique n'existe sur du matériel Cisco. Pour se faire une idée, il faut croiser deux sources indirectes. La première est une analyse de Dotstar rédigée en juin 2026 sur le brouillon D0.2, donc potentiellement dépassée [9]. Elle décrit deux nouveaux modes d'authentification post-quantiques pour le 802.1X entreprise, avec et sans itinérance rapide entre bornes (Fast BSS Transition). Le chiffrement GCMP-256 y devient obligatoire, et trois profils ML-KEM sont prévus, dont deux options hybrides associant des courbes elliptiques classiques.

Détail parlant : la clé d'encapsulation ML-KEM-1024, l'équivalent de la clé publique, pèse 1568 octets. Elle voyage donc dans les trames d'authentification, pour contourner la limite de taille des trames EAPOL-Key qui portent habituellement la poignée de main [9]. Le brouillon prévoyait aussi une preuve de travail anti-déni de service, dont l'opérateur réglerait la difficulté. Surtout, à cette date, il ne couvrait que les modes entreprise 802.1X. Le remplaçant de SAE pour les réseaux à mot de passe n'avait encore aucun texte.

Le second éclairage est un prototype académique publié en novembre sur arXiv par des chercheurs de l'université de Cantabrie et de l'université Rey Juan Carlos [11]. Il ne teste pas le 802.11bt mais une variante hybride d'OWE, combinant l'échange classique et ML-KEM-768. La demande d'association passe de 223 à 1419 octets, la réponse de 206 à 1306 : environ 2,3 ko de plus par poignée de main. Aucun aller-retour supplémentaire, et une latence d'association médiane qui glisse de 1,17 à 1,41 milliseconde. Avec ML-KEM-1024, le surcoût grimpe à 3168 octets et impose d'agrandir un tampon dans wpa_supplicant, le client Wi-Fi open source de référence.

Ces chiffres valent comme ordre de grandeur, rien de plus. Ils sortent d'un banc d'essai sur pilote radio virtuel (mac80211_hwsim), sur trente essais, sans aucune mesure radio réelle ni de débit. Mais ils pointent déjà le vrai sujet opérationnel : la fragmentation. Le prototype ne fragmente pas avec un seuil à 1500 octets ; il coupe en deux fragments à 1024 octets, en trois à 512. Dans un couloir d'hôtel saturé, ou pendant qu'un résident passe d'une borne à l'autre, multiplier les fragments sur une liaison bruitée revient à multiplier les occasions d'échec. La présentation de Cisco au Mobility Field Day de mai le reconnaissait déjà : les clés et certificats plus grands du 802.11bt « add complexity and packet fragmentation » [12].

Les auteurs du prototype identifient un autre risque, plus sournois : le downgrade, ou retour forcé au mode classique. Un attaquant actif peut effacer la capacité hybride des annonces de la borne (beacons et réponses aux sondes), et le client retombe sagement sur l'échange classique [11]. C'est à mes yeux le risque principal de toute cette transition. Une sécurité post-quantique affichée sur la fiche produit, et une session qui, en silence, ne l'est pas. Cisco ne décrit d'ailleurs ni le comportement de repli, ni la possibilité d'imposer le post-quantique sur un réseau donné.

## Le réseau invités reste au bord du chemin

Regardez qui se connecte un soir de semaine dans un hôtel. Des iPhone, des smartphones Android, des tablettes, des MacBook, une télévision connectée, une console de jeu, parfois une enceinte. Le PC Windows à puce Intel existe, bien sûr. Il est loin d'être le centre de gravité du parc invités.

Or c'est la seule chaîne cliente annoncée par Cisco : puce et pilote Intel, logiciel système Windows [1]. Pas de version de Windows, pas de références de puces. Aucune mention d'Apple, de Google, de Linux ou de ChromeOS, ni des fondeurs MediaTek et Broadcom. L'absence de mention ne prouve pas l'absence de projet. Mais rien, aujourd'hui, ne permet d'affirmer que ces écosystèmes suivront en 2027.

![INLINE 2](https://storage.googleapis.com/wifirst-tech-blog.firebasestorage.app/images/wifi-post-quantique-cisco-802-11bt-inline-2.png)
*Dans un couloir d'hôtel, seule une petite partie des appareils pourrait négocier une clé post-quantique en 2027.*

Les modes réseau les plus répandus en hôtellerie ne sont pas mieux lotis. Le réseau ouvert avec portail captif, l'OWE, la clé partagée ou la clé individuelle par chambre (PPSK) : aucun n'est confirmé comme couvert par le PQC « over the air » de Cisco. Au dernier état public du brouillon, le remplaçant post-quantique de SAE était même le chantier le moins avancé [9]. Par déduction, et c'est une inférence, pas une information Cisco, la fonction vise d'abord les SSID (noms de réseau) entreprise en 802.1X : le réseau du personnel, le back-office, les terminaux de gestion.

| Réseau type | Mode courant | Couverture post-quantique radio en 2027 |
|---|---|---|
| Personnel, back-office | 802.1X entreprise | Cible la plus plausible (inférence), clients Windows + Intel seulement |
| Invités en accès libre | Ouvert + portail captif, ou OWE | Non confirmée ; OWE hybride au stade du prototype académique |
| Résidences, logements | Clé partagée (PSK) ou individuelle (PPSK) | Non confirmée ; volet « mot de passe » le moins avancé du brouillon |
| Objets connectés, TV, consoles | Variable selon l'équipement | Aucun client annoncé |

Il reste une tension que je ne trancherai pas. En juin, Dotstar relevait l'absence de contributions de Qualcomm, Broadcom, MediaTek et Intel aux travaux de standardisation, et estimait des bornes entreprise certifiées entre 2028 et 2030 [9]. L'annonce de décembre contredit en partie le premier constat, puisque Qualcomm et Intel sont désormais partenaires déclarés. Elle devance aussi nettement le second. Les deux lectures peuvent être vraies en même temps : un firmware non certifié sur du silicium existant d'un côté, un écosystème certifié et multi-fournisseurs de l'autre. Pour un réseau qui doit accueillir n'importe quel appareil, c'est le second qui compte.

## Contractualiser maintenant, activer plus tard

Ma position est nette. Cisco a raison d'ouvrir la voie, et la méthode (pousser une capacité par firmware sur des bornes déjà posées) est la bonne pour un parc installé. Mais en 2027, ce sera une capacité à piloter sur une chaîne étroite, pas une protection pour les invités. La vraie valeur de l'annonce est ailleurs : elle donne aux acheteurs un levier de négociation, dès maintenant.

Le contexte réglementaire ne justifie pas la précipitation. L'échéance du 1er janvier 2027 citée par Cisco concerne les systèmes de sécurité nationale américains, avec une fin de transition des équipements déployés visée fin 2030 [2][14]. Elle ne s'applique pas telle quelle à un hôtel européen. Le repère plus parlant, ce sont les dates du NIST évoquées plus haut : 2030, puis 2035. Une borne achetée en 2027 a toutes les chances d'être encore au plafond à la première de ces dates. C'est donc dans les contrats signés aujourd'hui que se joue la sécurité radio de la décennie.

Voici ce que je mettrais sur la table de tout fournisseur de bornes, Cisco ou non. Sous forme de questions, puisque rien de tout cela n'est publié :

1. **Une date de firmware par modèle**, écrite, plutôt qu'un « beginning January 2027 » valable pour tout un portefeuille.
2. **Le passage au standard final sans remplacement matériel.** Que se passe-t-il si la version ratifiée du 802.11bt diverge du brouillon embarqué ? Cisco ne dit rien de sa politique sur ce point.
3. **Un repli visible et journalisé.** Quel mode a été négocié, par quel client, et peut-on exiger le post-quantique sur un SSID donné ? C'est la seule parade au downgrade silencieux.
4. **Le coût.** Fonction incluse dans la souscription existante ou licence supplémentaire ? À faire confirmer par écrit.
5. **L'interopérabilité multi-fournisseurs**, avec une clause de réversibilité si l'écosystème client ne suit pas.

Côté exploitation, deux chantiers sans regret. D'abord, inventorier le parc client réel, par système et par puce, pour savoir quelle part des connexions pourrait seulement négocier une clé post-quantique ; côté invités, elle sera probablement mince. Ensuite, prévoir après janvier 2027 une fenêtre de validation en préproduction plutôt qu'un déploiement immédiat. On parle d'un firmware aligné sur un brouillon en D1.x, pas d'un correctif de sécurité urgent.

![INLINE 3](https://storage.googleapis.com/wifirst-tech-blog.firebasestorage.app/images/wifi-post-quantique-cisco-802-11bt-inline-3.png)
*Après janvier 2027 : une fenêtre de validation en préproduction, pas un déploiement le lendemain de la sortie du firmware.*

Cisco travaille déjà au sein de l'IEEE sur des « security profiles » pour le Wi-Fi 8, afin de simplifier les choix cryptographiques. L'objectif affiché est une architecture résistante au quantique de bout en bout, compatible avec les clients anciens [12]. C'est la bonne direction, et c'est probablement là que l'écosystème convergera. D'ici là, le PQC « over the air » ressemble à une option sur l'avenir. Une option, ça se négocie au moment de l'achat. Ça ne s'active pas un lundi matin de janvier.

---

_Vues personnelles, pas position Wifirst._

## Sources

1. Cisco Blogs, Peter Lane — « Hit fast-forward on Wi-Fi security for the quantum era » (4 décembre 2026) — https://blogs.cisco.com/networking/hit-fast-forward-on-wi-fi-security-for-the-quantum-era
2. Cisco Blogs, Peter Lane — « Wireless is the next security frontier, and Cisco is leading the way » (26 octobre 2026) — https://blogs.cisco.com/networking/wireless-is-the-next-security-frontier-and-cisco-is-leading-the-way
3. IEEE 802.11 TGbt — Meeting update — https://grouper.ieee.org/groups/802/11/Reports/tgbt_update.htm
4. IEEE 802.11 PQC Study Group update — https://grouper.ieee.org/groups/802/11/Reports/pqc_update.htm
5. Liaison IEEE 802.11 WG vers la Wi-Fi Alliance, objet PQC (mai 2026) — https://www.ieee802.org/11/Liaisons/2026-05-18%20Liaison%20communication%20to%20WFA%20regarding%20PQC.pdf
6. Liaison IEEE 802.11 WG vers la WAA, objet PQC (juillet 2026) — https://www.ieee802.org/11/Liaisons/2026-07-17%20Liaison%20response%20to%20WAA%20regarding%20PQC.pdf
7. Cisco — page « Post-quantum cryptography » — https://www.cisco.com/site/us/en/about/why-cisco/secure-networking/post-quantum-cryptography.html
8. Dutch IT Channel — « Cisco lanceert eerste kwantumbestendige Wi-Fi 7 access point » (27 octobre 2026) — https://www.dutchitchannel.nl/news/763629/cisco-lanceert-eerste-kwantumbestendige-wi-fi-7-access-point
9. Dotstar Systems — « Your Wi-Fi WPA3 network has a quantum problem. Here's the fix coming in IEEE 802.11bt. » (8 juin 2026) — https://dotstarsystems.com/blog/wpa3-quantum-problem-802-11bt/
10. Q-Day Countdown (Secria) — « Is WPA3 Quantum Safe? SAE, Enhanced Open and 802.11bt » — https://qdaycountdown.com/is-wpa3-quantum-safe/
11. Abascal, Gómez, Gómez-Pérez — « Post-Quantum Migration of Wi-Fi Key Establishment: A Hybrid ML-KEM Design for OWE and FILS, Validated on OWE with hostapd », arXiv 2611.21528 (novembre 2026) — https://arxiv.org/abs/2611.21528
12. Tech Field Day — Cisco at Mobility Field Day 14, « Extending Secure Networking to Wireless with Cisco » (mai 2026) — https://techfieldday.com/appearance/cisco-presents-at-mobility-field-day-14/
13. Cisco Blogs — « Wi-Fi 8: The next evolution in enterprise connectivity » (20 octobre 2026) — https://blogs.cisco.com/networking/wi-fi-8-the-next-evolution-in-enterprise-connectivity
14. postquantum.com — « 2027 procurement gate » (CNSA 2.0) — https://postquantum.com/cnsa-2-0/2027-procurement-gate/
