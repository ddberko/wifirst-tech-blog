## Une porte blindée, un vigile qui lit encore les vieux tampons

Aujourd'hui, près de trois connexions humaines sur quatre qui arrivent chez Cloudflare franchissent une porte blindée, conçue pour résister aux ordinateurs quantiques de demain. À l'entrée, pourtant, le vigile vérifie toujours les papiers du serveur avec un tampon d'une autre époque. Le chiffrement avance vite. L'authentification, côté visiteurs, n'a pas encore bougé.

Le 3 décembre, Cloudflare a décidé de régler cette seconde moitié du problème deux ans plus tôt que prévu. Son objectif d'une infrastructure entièrement post-quantique (résistante aux futurs ordinateurs quantiques) passe de 2029 à 2027, huit mois après la publication de la feuille de route qui fixait 2029. La veille, la NSA exhortait les propriétaires de systèmes de sécurité nationale américains à accélérer. Le jour même de l'annonce de Cloudflare, Google fixait au 15 mars 2027 une échéance qui déclenchera des pages d'alerte dans Chrome.

Qui est concerné ? Tous ceux dont les sites remontent vers un SASE (la sécurité réseau livrée depuis le cloud) et dont le Wi-Fi reconnaît chaque terminal par un certificat : chaînes hôtelières, enseignes, résidences étudiantes, campus, DSI qui pilotent des centaines de sites. Pour eux, la date de Cloudflare n'est pas la bonne question. La bonne est plus inconfortable : entre le cloud et le smartphone d'un client dans le hall, qui tient réellement la date ? Indice : ni Cloudflare, ni tout à fait vous.

## La serrure et la carte d'identité

Toute connexion sécurisée fait deux choses. Elle pose une serrure : les deux parties fabriquent une clé secrète qui chiffre la conversation. Puis elle contrôle une carte d'identité : le serveur prouve qu'il est bien celui qu'il prétend être, grâce à un certificat signé par une autorité de certification. Deux gestes, deux chantiers, deux calendriers.

La serrure était l'urgence. Un attaquant peut enregistrer votre trafic aujourd'hui et le déchiffrer dans dix ans, quand il disposera de la machine adéquate. La parade est normalisée : un échange de clés hybride qui combine une courbe elliptique classique (X25519) et ML-KEM, l'algorithme post-quantique publié par le NIST (l'institut américain des normes) en 2024. Sous le nom de X25519MLKEM768, il est devenu la RFC 10024 en août 2026, et il équipe déjà les navigateurs.

C'est ce que mesure le chiffre phare de [Cloudflare](https://blog.cloudflare.com/project-quantum-leap/) : « Today, 73% of human connections to Cloudflare's network use post-quantum encryption. » Le billet parle ailleurs de connexions générées par un navigateur, sans jamais définir *human*. Ma lecture : 73 % du trafic de type navigateur selon une métrique maison, contre 65 % en avril. Et ces connexions présentent toujours un certificat classique pour authentifier le serveur.

La carte d'identité passait pour moins pressante ; Cloudflare l'écrivait encore en février. Une signature ne se falsifie pas rétroactivement : pour usurper un serveur, il faut casser sa clé pendant la connexion, pas dix ans après. Elle coûte en revanche cher en octets. Les signatures post-quantiques sont environ 40 fois plus volumineuses que les classiques : pour ML-DSA-44, la variante la plus légère de l'algorithme de signature normalisé par le NIST (FIPS 204), comptez de l'ordre de 2 400 octets par signature et 1 300 par clé publique.

Pourquoi accélérer ? Cloudflare invoque son analyse de risque interne, une déclaration conjointe de la NSA, de la CISA (l'agence américaine de cybersécurité) et de la Maison-Blanche, et un argument nouveau : « AI-accelerated research has given us a second reason ». Datée du 2 décembre, la déclaration évoque des découvertes touchant certains algorithmes en usage, tout en jugeant qu'elles « do not present an immediate and widespread threat ». Elle ne nomme aucun algorithme.

Bruce Schneier dit tenir d'une source fiable que la courbe P-256 serait cassée, sans en connaître les détails. Bitsight rappelle qu'aucune cassure publique n'existe et qu'aucun organisme ne l'a déclarée. Le billet de Cloudflare ne parle ni de X25519, ni de désactiver quoi que ce soit. Je m'en tiens donc à ceci : rien ne prouve que vos courbes elliptiques sont tombées, tout justifie d'en faire un sujet de planification. Pas de panique.

Voici ce que Cloudflare a réellement daté.

| Échéance | Ce que Cloudflare annonce | Point d'attention |
|---|---|---|
| Fin 2026 | Composants clés compatibles post-quantique, dont l'autorité de certification interne | Jalon interne |
| 1er trimestre 2027 | Prêt à émettre des Merkle Tree Certificates post-quantiques | Prêt à émettre ne veut pas dire tous les clients protégés |
| 2e trimestre 2027 | Interfaces internes et clients compatibles avec des jetons JWT post-quantiques ; TLS et SSH chiffrés et authentifiés post-quantique | Aucune date propre à la suite SASE |
| 2027 | Tous les produits et l'infrastructure interne post-quantiques ; mandat imposé aux fournisseurs critiques | Ni définition de *critical*, ni modalités |

Le jalon du premier trimestre cache l'idée la plus astucieuse du dossier. Plutôt que de tendre au vigile un épais classeur de pièces justificatives, on lui montre un numéro de registre qu'il connaît déjà. C'est le principe des Merkle Tree Certificates (MTC) : une preuve d'appartenance à un grand registre, moins d'un kilo-octet dans le cas courant. Le [brouillon IETF](https://datatracker.ietf.org/doc/draft-ietf-plants-merkle-tree-certs/) chiffre à 7 260 octets le surcoût du schéma classique (une signature et deux preuves de journalisation) transposé en ML-DSA-44.

« We plan to issue our first MTCs in early 2027, which, as all post-quantum upgrades, will be free », promet Cloudflare. Trois bémols. Les MTC restent un brouillon IETF, pas une RFC. L'entrée de Cloudflare dans le magasin de racines post-quantique de Chrome est visée début 2027, sous réserve d'évaluation. Et les serveurs devront garder un certificat de secours pour tout client « newly installed, offline, or missing the relevant landmark update ». Le dispositif vise les navigateurs à jour ; le [billet technique](https://blog.cloudflare.com/pq-ca-with-mtcs/) ne traite pas les autres clients. Retenez ce détail pour le Wi-Fi.

![INLINE 1](https://storage.googleapis.com/wifirst-tech-blog.firebasestorage.app/images/cloudflare-post-quantique-2027-authentification-radius-inline-1.png)
*Chiffrement post-quantique largement déployé d'un côté, contrôle d'identité encore classique de l'autre : c'est ce décalage que Cloudflare veut combler en 2027.*

## SASE : le cloud est prêt, la passerelle de site beaucoup moins

Sur le papier, Cloudflare One, la suite SASE de l'entreprise, est au rendez-vous : elle « supports post-quantum key agreement on every on-ramp and off-ramp, including IPsec ». L'agent WARP des postes, le filtrage web et les tunnels applicatifs négocient bien leurs clés en ML-KEM hybride. Mais d'après le [billet technique de février](https://blog.cloudflare.com/post-quantum-sase), l'IPsec post-quantique, celui qui raccorde vos sites, est en bêta fermée. Seule l'appliance maison contourne l'obstacle, via un tunnel TLS 1.3 hybride dont elle réinjecte le secret dans IPsec.

Les pare-feux tiers, eux, attendent. Cloudflare accepte des tunnels IPsec venant de Cisco, Juniper, Palo Alto, Fortinet ou Aruba, sans dire que le post-quantique fonctionne avec eux. L'interopérabilité viendra quand ces constructeurs supporteront ML-KEM dans IKEv2 (le protocole qui négocie les clés d'un tunnel IPsec), dont la spécification est encore un brouillon, en cours de traitement chez l'éditeur des RFC.

Traduction : si vos agences remontent en IPsec depuis un pare-feu tiers, votre chemin post-quantique dépend d'une bêta et du firmware de votre constructeur. Chez un fournisseur cloud, *partout* veut dire partout où il termine la session. Pas partout où passent vos paquets. Vu d'un réseau multi-sites, le vrai chemin critique ressemble plutôt à ceci.

```mermaid
flowchart LR
    A["Edge Cloudflare (chiffrement post-quantique livré, 73 % des connexions humaines)"] --> B["Accès SASE (échange de clés hybride livré)"]
    B --> C["Tunnel IPsec vers le site (bêta fermée, pare-feux tiers non annoncés)"]
    C --> D["Passerelle et firmware du site (calendrier constructeur)"]
    D --> E["Borne Wi-Fi (annonces constructeur, rien de normalisé)"]
    E --> F["RADIUS / RadSec (TLS 1.3 hybride possible, normes en brouillon)"]
    F --> G["Supplicant du terminal (Windows, Android, iOS, IoT : calendrier inconnu)"]
    F --> H["PKI privée EAP-TLS (toute la chaîne de signatures à migrer)"]
    style A fill:#2a503a,stroke:#33cc33,stroke-width:2px,color:#fff
    style B fill:#2a503a,stroke:#33cc33,stroke-width:2px,color:#fff
    style C fill:#5c4a2a,stroke:#cc9933,stroke-width:2px,color:#fff
    style G fill:#5c3a3a,stroke:#cc3333,stroke-width:2px,color:#fff
    style H fill:#5c3a3a,stroke:#cc3333,stroke-width:2px,color:#fff
```
*Du cloud au terminal : plus on s'éloigne de Cloudflare, plus les dates deviennent floues. Et les derniers maillons sont les vôtres.*

Côté authentification, le brouillard s'épaissit. « We are in the process of adding support for post-quantum certificates in Cloudflare One », écrit l'entreprise, sans date. Même silence pour l'accès SSH aux infrastructures et pour l'authentification des tunnels, promise « soon ». La [feuille de route d'avril 2026](https://blog.cloudflare.com/post-quantum-roadmap) était pourtant précise : authentification post-quantique dans la suite SASE début 2028. Le billet de décembre avance l'objectif global à 2027 sans redonner de date pour Cloudflare One.

Ma lecture : tant que ce n'est pas écrit noir sur blanc, la seule date publique pour l'authentification SASE reste début 2028. Une feuille de route interne qui table sur un Cloudflare One post-quantique en 2027 confond l'entreprise et le produit. Demandez la date du produit, par écrit.

Dernier enseignement, tiré de l'authentification post-quantique vers les serveurs d'origine, livrée en juillet : Cloudflare y recommande de n'importer que des autorités de certification post-quantiques, pour éviter un retour forcé aux algorithmes classiques. La protection contre ce *downgrade* dépend de ce que vous configurez, pas de ce que le fournisseur annonce.

## Wi-Fi multi-sites : trois canaux, trois horloges

Quand un collaborateur ouvre son portable dans un hôtel, une agence ou un campus équipé d'un Wi-Fi d'entreprise (WPA-Enterprise), trois échanges protégés s'enchaînent. Chacun obéit à sa propre horloge post-quantique.

```mermaid
sequenceDiagram
    participant T as Terminal
    participant AP as Borne Wi-Fi
    participant R as Serveur RADIUS
    participant CA as PKI privée
    T->>AP: Canal 3 - lien radio (WPA3, ou OWE hybride au stade preprint)
    T->>AP: Canal 1 - EAP-TLS, chaîne de certificats fragmentée
    AP->>R: Canal 2 - EAP relayé dans RADIUS (UDP historique ou TLS 1.3)
    R->>CA: Vérification de la chaîne complète, racine incluse
    R-->>AP: Accès accepté, clés de session
    AP-->>T: Liaison radio chiffrée
```
*Une seule connexion Wi-Fi d'entreprise, trois canaux cryptographiques, trois états de normalisation.*

**Premier canal, l'authentification EAP-TLS.** Le terminal et le serveur RADIUS, celui qui dit oui ou non à chaque connexion, s'échangent des certificats pour se reconnaître. Le [brouillon de l'IETF](https://www.ietf.org/archive/id/draft-ietf-emu-pqc-eap-tls-03.html) qui transpose ce mécanisme au post-quantique, publié fin octobre, est net : TLS 1.3 et groupe post-quantique ou hybride pour les déploiements qui ont besoin d'une confidentialité longue, ML-DSA pour les signatures.

Puis vient la phrase qui change tout pour un exploitant : un certificat feuille post-quantique ne suffit pas, toute signature jusqu'à l'ancre de confiance doit être post-quantique ou hybride. Réémettre les certificats des terminaux ne sert donc à rien si la racine et les intermédiaires de votre infrastructure de clés privée (PKI) restent classiques.

Le prix figure dans le même texte : des chaînes volumineuses, donc fragmentées, donc des retransmissions et des délais « over the air in Wi-Fi networks ». La compression de certificats aide peu ; le brouillon propose plutôt de pré-charger les intermédiaires sur les terminaux via le protocole d'enrôlement EST. Calcul de coin de table à partir de FIPS 204 : deux ou trois certificats ML-DSA pèsent plusieurs kilo-octets, bien au-delà des 1 500 octets d'une trame : la chaîne devra être fragmentée en de nombreux échanges EAP, chaque paquet RADIUS étant plafonné à 4 096 octets.

Combien de millisecondes en plus ? Personne ne peut honnêtement vous le dire. Des chercheurs (Köder et al., janvier 2026) ont modifié FreeRADIUS et hostapd, briques open source de référence côté serveur et côté borne. Le post-quantique ajoute bien de la latence ; ML-DSA-65 ou Falcon-1024 avec ML-KEM offrent un « favorable trade-off », et la reprise de session atténue le surcoût. Mais leurs correctifs vivent sur GitHub, a priori hors des versions officielles, et je n'ai aucun chiffre de latence fiable à vous donner.

Côté serveur, un FreeRADIUS lié à OpenSSL 3.5, qui préfère l'échange hybride ML-KEM en TLS 1.3, en héritera probablement. C'est une hypothèse de ma part, pas une note de version. Le vrai verrou est le supplicant, le composant du terminal qui mène la négociation EAP : pour Windows, Android, iOS ou les objets connectés, je n'ai trouvé aucun calendrier public d'EAP-TLS post-quantique. Cisco annonce du post-quantique « over the air » dès janvier sur sa gamme Wi-Fi 7, avec Qualcomm, Intel et Microsoft côté client. Mais sans nommer les algorithmes, ni traiter RADIUS ou EAP.

![INLINE 2](https://storage.googleapis.com/wifirst-tech-blog.firebasestorage.app/images/cloudflare-post-quantique-2027-authentification-radius-inline-2.png)
*Terminal, borne, passerelle, serveur RADIUS, autorité de certification privée : chaque maillon de l'authentification Wi-Fi avance à son propre rythme.*

**Deuxième canal, le transport entre la borne et le serveur RADIUS.** Historiquement, il circule en UDP, protégé par un secret partagé et par MD5, une fonction de hachage dépréciée de longue date. La RFC 9765 (avril 2025) retire l'un et l'autre quand RADIUS passe dans TLS, et impose TLS 1.3, mais elle reste expérimentale. La révision de RadSec (RADIUS sur TLS) n'est encore qu'un brouillon. Je n'ai trouvé aucune norme de *RADIUS post-quantique* : le chemin passe par TLS 1.3 et les groupes hybrides. Mon avis : si votre RADIUS traverse encore le réseau étendu en UDP, votre problème n'est pas quantique, et il est à régler avant 2027.

**Troisième canal, le lien radio.** WPA3 protège les réseaux sécurisés ; OWE (Opportunistic Wireless Encryption) chiffre les Wi-Fi ouverts sans mot de passe, notamment les réseaux invités. Rien n'y est normalisé côté post-quantique. Un preprint de novembre propose un OWE hybride ML-KEM validé sur hostapd, avec moins de 0,5 ms de surcoût. Prometteur, mais c'est de la recherche. Quant au CW9176ISEC de Cisco, présenté comme le « first Wi-Fi 7 access point with quantum-resilient capabilities », il reste une annonce constructeur, pas un standard IEEE.

**Reste le portail captif, seul front doté d'une date ferme.** La page qui accueille le client de l'hôtel ou du magasin est servie en HTTPS, avec un certificat public. Or, à partir du 15 mars 2027, [Chrome](https://blog.google/security/keeping-https-connections-safe-in-chrome/) cessera de faire confiance aux clés d'autorité de certification en ECDSA P-256 et affichera une alerte pleine page pour tout site dont la chaîne en contient une. Bitsight relève que P-256 est le type de clé de 43,05 % des certificats d'un échantillon de 100 millions (émis d'avril à mai 2026), sans distinguer clés feuilles et clés d'autorité : ce chiffre montre la place de la courbe, pas le nombre de sites touchés, car Chrome vise les clés d'AC et pas la clé du site. Vérifiez la chaîne de vos portails maintenant, pas en février.

Deux précisions pour ne pas sur-réagir. Ne lisez pas cette échéance comme une date limite pour votre PKI EAP-TLS privée : Chrome n'est pas le client EAP, et Google ne précise pas le sort des racines privées. Et ne comptez pas sur les MTC pour le portail : ils visent les navigateurs à jour, et rien de ce que j'ai lu ne traite les mini-navigateurs de détection de portail des systèmes d'exploitation.

## Le mandat « critical vendors » va descendre la chaîne

« Cloudflare will mandate that critical vendors use post-quantum cryptography to protect our data. » La phrase occupe une ligne du tableau 2027. Elle ne définit pas *critical*, ne décrit aucune modalité, ne prévoit aucune pénalité. On pourrait la ranger au rayon communication. Ce serait, à mon sens, une erreur.

J'y lis un signal de ruissellement contractuel. Ce que les grands donneurs d'ordre exigent de leurs fournisseurs finit presque toujours chez les fournisseurs de ces fournisseurs, en questionnaire sécurité ou en clause d'appel d'offres. L'[avis de la NSA du 2 décembre](https://www.csoonline.com/article/4256210/nsa-urges-immediate-post-quantum-shift-after-ai-labs-report-cryptography-breakthroughs.html), tel que le rapporte la presse spécialisée, pousse dans ce sens : inscrire les exigences CNSA 2.0 (le référentiel cryptographique de la NSA) dans les achats, car omettre la résistance quantique « could create persistent vulnerabilities and require costly hardware replacement ».

Les calendriers constructeurs suivent. D'après la FAQ CNSA 2.0 relayée par la presse, toute nouvelle acquisition pour les systèmes de sécurité nationale américains doit supporter CNSA 2.0 dès le 1er janvier 2027, et le matériel non conforme doit être retiré au 31 décembre 2030. Ce n'est pas votre réglementation. Mais Cisco reprend ces deux dates, et c'est sur elles, à mon avis, que se calent les feuilles de route matérielles. Côté civil, le NIST prévoit, selon la presse spécialisée, de déprécier les algorithmes vulnérables après 2030 et de les interdire après 2035. Dès janvier, la CISA constatait, d'après Infosecurity Magazine, que les produits TLS disposaient d'un échange de clés post-quantique mais que les certificats restaient en transition.

Le NCSC britannique (l'agence nationale de cybersécurité) écrivait en 2025 : « Where you rely only on commodity platforms, upgrades to PQC will be delivered by your service provider ». Il plaçait en 2028 l'étape « Communicate your needs to your suppliers ». Ma lecture : quand le fournisseur de commodité passe lui-même à 2027, ce jalon est dépassé par le marché. Et vos bornes, vos passerelles et votre PKI privée ne relèvent pas de la commodité.

L'inventaire cryptographique et la crypto-agilité dans les achats ont été traités ici fin novembre et début décembre ; je n'y reviens pas. Voici ce que j'exigerais d'un fournisseur qui se dit post-quantique :

- **Une date par composant**, pas une date d'entreprise : passerelle, firmware de borne, contrôleur, serveur RADIUS, terminaux supportés.
- **Des algorithmes nommés** (X25519MLKEM768, ML-DSA-44 ou ML-DSA-65) plutôt qu'un label *quantum-ready*.
- **Le sort des algorithmes classiques** : date de désactivation et protection contre le retour forcé.
- **Une interopérabilité testée** avec vos équipements tiers, notamment ML-KEM dans IKEv2.
- **Un engagement matériel** : ce qui passera par mise à jour logicielle, et ce qui exigera un remplacement.

![INLINE 3](https://storage.googleapis.com/wifirst-tech-blog.firebasestorage.app/images/cloudflare-post-quantique-2027-authentification-radius-inline-3.png)
*Calendrier fournisseur, calendrier constructeur, calendrier réglementaire : ces pistes convergent rarement sur la même année.*

## Ne courez pas derrière 2027, imposez un ordre

2027 est la date de Cloudflare. Ce n'est pas la vôtre. Un fournisseur à 2027 ne rend pas un parc à 2027, et courir derrière l'annonce du moment est le meilleur moyen de bâcler l'ordre des chantiers. Voici celui que je défends.

**D'abord, fermer la serrure partout où c'est gratuit.** L'échange de clés hybride est normalisé et déjà présent dans les navigateurs, les agents SASE et OpenSSL 3.5. Activez-le sur vos serveurs, vos origines et, là où vos équipements le permettent, sur vos liens RADIUS en TLS 1.3. Puis vérifiez qu'il est réellement négocié. C'est le chantier qui ferme dès aujourd'hui la porte au scénario *enregistrer maintenant, déchiffrer plus tard*.

**Ensuite, faire de la PKI privée EAP-TLS le premier chantier d'authentification.** Pas parce que c'est le plus urgent en théorie. Parce que c'est la seule autorité de certification de toute la chaîne que vous contrôlez de bout en bout. Reconstruire racine et intermédiaires, tester la fragmentation sur un site pilote avec vos vraies bornes et vos vrais terminaux : cela prend du temps, et cela ne dépend que de vous.

**Enfin, transformer chaque promesse en clause datée.** Pas de post-quantique sans date par composant, sans algorithme nommé, sans politique de désactivation. Et d'ici là, une échéance ferme à cocher : le 15 mars 2027, pour la chaîne de vos portails captifs.

Cloudflare vient de montrer qu'une entreprise peut avancer son échéance de deux ans en huit mois. La leçon, pour qui exploite des centaines de sites, n'est pas d'avancer la sienne au même rythme. Elle est de savoir, maillon par maillon, qui tient la date, et d'obtenir qu'il l'écrive.

---

_Vues personnelles, pas position Wifirst._

## Sources

1. [Cloudflare — Project Quantum Leap (2026-12-03)](https://blog.cloudflare.com/project-quantum-leap/)
2. [Cloudflare — Post-quantum roadmap (2026-04-07)](https://blog.cloudflare.com/post-quantum-roadmap)
3. [Cloudflare — Building a PQ CA with Merkle Tree Certificates (2026-09-29)](https://blog.cloudflare.com/pq-ca-with-mtcs/)
4. [Cloudflare — Cloudflare One, post-quantum SASE (2026-02-23)](https://blog.cloudflare.com/post-quantum-sase)
5. [Cloudflare — Post-quantum authentication to origins (2026-07-29)](https://blog.cloudflare.com/post-quantum-authentication-to-origins/)
6. [ONCD / NSA / CISA — Joint Statement (2026-12-02)](https://www.whitehouse.gov/wp-content/uploads/2026/12/Encryption-Statement.pdf)
7. [CSO Online — NSA urges immediate post-quantum shift (2026-12-03)](https://www.csoonline.com/article/4256210/nsa-urges-immediate-post-quantum-shift-after-ai-labs-report-cryptography-breakthroughs.html)
8. [The Next Web — NSA encryption guidance flags elliptic curves (2026-12-03)](https://thenextweb.com/news/nsa-encryption-guidance-elliptic-curves-rsa-bitcoin)
9. [Schneier on Security — NSA Urging Transition to Post-Quantum Cryptography (2026-12-03)](https://schneier.com/blog/archives/2026/12/nsa-urging-transition-to-post-quantum-cryptography.html)
10. [Bitsight — Is NIST P-256 broken? (2026-12-04)](https://www.bitsight.com/blog/is-nist-p-256-elliptic-curve-broken)
11. [Google Security Blog — Keeping HTTPS connections safe in Chrome (2026-12-03)](https://blog.google/security/keeping-https-connections-safe-in-chrome/)
12. [IETF PLANTS — draft-ietf-plants-merkle-tree-certs-09 (2026-12-02)](https://datatracker.ietf.org/doc/draft-ietf-plants-merkle-tree-certs/)
13. [IETF — RFC 10024, hybrid ECDHE-MLKEM for TLS 1.3 (2026-08)](https://datatracker.ietf.org/doc/draft-ietf-tls-ecdhe-mlkem/)
14. [IETF EMU — draft-ietf-emu-pqc-eap-tls-03 (2026-10-28)](https://www.ietf.org/archive/id/draft-ietf-emu-pqc-eap-tls-03.html)
15. [IETF IPsecME — draft-ietf-ipsecme-ikev2-mlkem-09 (2026-07-05)](https://datatracker.ietf.org/doc/draft-ietf-ipsecme-ikev2-mlkem/)
16. [IETF — RFC 9765, RADIUS/1.1 (2025-04)](https://datatracker.ietf.org/doc/rfc9765/)
17. [Help Net Security — NIST post-quantum cryptography migration roadmap (2026-10-28)](https://www.helpnetsecurity.com/2026/10/28/nist-post-quantum-cryptography-migration-roadmap/)
18. [Cloud Security Alliance — Research note, NIST IR 8547 (2026-10-30)](https://labs.cloudsecurityalliance.org/research/csa-research-note-nist-ir8547-pqc-transition-20261030-csa-st/)
19. [NCSC — Timelines for migration to post-quantum cryptography (2025-03-20)](https://www.ncsc.gov.uk/guidance/pqc-migration-timelines)
20. [postquantum.com — NSA CNSA 2.0 FAQ v2.1 update](https://postquantum.com/security-pqc/nsa-cnsa-2-0-faq-v2-1-update/)
21. [Infosecurity Magazine — CISA product categories for post-quantum cryptography (2026-01-23)](https://www.infosecurity-magazine.com/news/cisa-post-quantum-cryptography/)
22. [arXiv 2601.22892 — Post-quantum cryptography in WPA-Enterprise (2026-01)](https://arxiv.org/abs/2601.22892)
23. [arXiv 2611.21528 — Hybrid ML-KEM for OWE and FILS (2026-11-16)](https://arxiv.org/abs/2611.21528)
24. [Cisco Blogs — Wireless is the next security frontier (2026-10-26)](https://blogs.cisco.com/networking/wireless-is-the-next-security-frontier-and-cisco-is-leading-the-way)
25. [InfoQ — Cloudflare Merkle Tree Certificates (2026-11-09)](https://infoq.com/news/2026/11/cloudflare-merkle-certificates)
26. [Red Hat — Post-quantum cryptography algorithms in OpenSSL (RHEL 10)](https://docs.redhat.com/en/documentation/Red_Hat_Enterprise_Linux/10/html/securing_networks/post-quantum-cryptography-algorithms-in-openssl)
