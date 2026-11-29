## Une ligne de cahier des charges que personne ne sait encore remplir

Imaginez un acheteur public qui glisse une ligne de plus dans son appel d'offres Wi-Fi, entre la couverture radio et les engagements de disponibilité : « Démontrer que les points d'accès, le contrôleur et le serveur d'authentification peuvent changer d'algorithmes de chiffrement par simple mise à jour, et joindre le plan de migration documenté. » Envoyez cette question à vos constructeurs ce matin. Je parie sur un échantillon prévisible : une feuille de route en slides, un « on y travaille », et un silence poli.

Cette ligne n'est plus une fiction de consultant. Le 25 novembre, la Commission européenne a publié sa proposition de Quantum Act. Les titres de presse ont parlé d'ordinateurs quantiques, de souveraineté et de milliards. Un article beaucoup moins commenté, l'article 21, fait pourtant entrer la cryptographie post-quantique (des algorithmes conçus pour résister aux attaques classiques comme à un futur ordinateur quantique) et la « crypto-agilité » dans les règles d'achat d'une partie du secteur public.

Mise en garde immédiate : c'est une proposition, pas une loi. Le Parlement européen et le Conseil doivent encore la discuter, l'amender, la voter. Rien ne garantit que l'article 21 survivra intact.

Mais pour qui vend du réseau à des hôtels, des enseignes, des campus, des résidences étudiantes ou des administrations, le signal mérite d'être pris au sérieux dès maintenant. Le sujet quitte les laboratoires de cryptographie pour atterrir sur le bureau des acheteurs. Et un acheteur ne lit pas les normes. Il coche des cases.

## Ce que Bruxelles a réellement écrit

Commençons par le texte, pas par les communiqués. La proposition porte la référence COM(2026) 965, procédure 2026/0365 (COD) : c'est la procédure législative ordinaire, où la Commission propose et où le Parlement et le Conseil disposent. Son intitulé parle d'un « cadre de mesures pour renforcer l'écosystème quantique de l'Union ». Tout ce qui suit est donc du droit en projet. À lire au conditionnel.

L'article 21(1) vise une population précise : les « entités de l'administration publique » au sens de la directive NIS2, le texte européen de 2022 sur la cybersécurité des entités essentielles et importantes. Pour les procédures de passation lancées à partir d'une date fixée à six mois après l'entrée en vigueur, les contrats portant sur certains produits et services « comportant des éléments numériques » ne pourraient être attribués qu'à des offres qui « supportent la cryptographie post-quantique et la crypto-agilité ». Pour la suite, j'abrège la cryptographie post-quantique en PQC (Post-Quantum Cryptography).

Quels produits ? L'article 21(3) renvoie à la criticité des systèmes, selon trois familles de critères : la sensibilité des données, l'importance fonctionnelle et la valeur pour un attaquant ; le temps et l'effort de migration ; l'impact sociétal et économique d'une compromission. Un réseau Wi-Fi qui porte l'authentification des agents d'une administration coche, à mon sens, plusieurs de ces critères. C'est une lecture d'auteur. Le texte ne dresse aucune liste de produits.

Viennent ensuite deux soupapes, et c'est là que le texte devient intéressant pour un acheteur.

- **Pas encore de solution PQC sur le marché pour une fonction donnée ?** L'article 21(4) autorise l'attribution si le produit est crypto-agile **et** s'accompagne d'un « plan de migration documenté ».
- **La crypto-agilité elle-même est techniquement impossible pour un composant ?** L'article 21(5) ouvre une dérogation étroite : évaluation technique et de risque documentée prouvant qu'aucune alternative sûre n'existe, mesures compensatoires, jalons de mise à niveau ou de remplacement si pertinent. Avec une phrase qui va faire grincer quelques directions commerciales : « Cost considerations alone shall not justify the exceptional award of a contract. » Le prix, à lui seul, ne justifie rien.

```mermaid
flowchart TD
  S["Appel d'offres lancé après T + 6 mois, produit identifié comme critique (art. 21(3))"] --> Q1{"Le produit supporte-t-il la PQC et la crypto-agilité ?"}
  Q1 -->|"Oui"| OK["Attribution possible (exigences techniques fixées par actes d'exécution, art. 21(2))"]
  Q1 -->|"Pas de solution PQC disponible"| Q2{"Crypto-agile et plan de migration documenté ?"}
  Q2 -->|"Oui"| OK2["Attribution possible (art. 21(4))"]
  Q2 -->|"Non"| Q3{"Crypto-agilité techniquement impossible ?"}
  Q3 -->|"Oui"| D["Dérogation limitée : évaluation documentée, mesures compensatoires, jalons (art. 21(5)). Le coût seul ne suffit pas"]
  Q3 -->|"Non"| KO["Offre non conforme"]
```
*Arbre de décision de l'acheteur public selon l'article 21 de la proposition COM(2026) 965 (schéma simplifié, lecture de l'auteur).*

Le reste de la mécanique tient en trois renvois. L'article 21(2) confie à la Commission le soin de préciser, par actes d'exécution, ce que « supporter » la PQC veut dire techniquement. L'article 24 oblige les États membres à notifier leur niveau de préparation post-quantique six mois après l'entrée en vigueur, puis chaque année, et permet à la Commission de fixer par actes délégués des jalons contraignants si elle les juge nécessaires. Enfin, l'article 37 prévoit une entrée en vigueur classique, vingt jours après publication au Journal officiel de l'Union européenne.

La FAQ de la Commission ajoute une précision utile : les systèmes existants n'ont pas à être remplacés, la règle porte sur les achats futurs. Personne ne viendra démonter vos bornes. La prochaine consultation, en revanche, pourrait trier.

## Brouillon fuité contre texte officiel : ce que la presse a mal cadré

Le 10 novembre, The Quantum Insider a décrit un brouillon obtenu avant publication. Ce brouillon parlait d'achats « PQC-ready » dans des « secteurs critiques désignés », pour les infrastructures, équipements et systèmes. De quoi laisser penser que tous les secteurs critiques allaient devoir acheter post-quantique dans les six mois suivant l'entrée en vigueur.

Le texte publié par la Commission le 25 novembre est nettement plus étroit. L'obligation de l'article 21(1) ne concerne que les administrations publiques entrant dans le champ de NIS2. Les autres administrations (article 21(6)), ainsi que les entités des secteurs hautement critiques et critiques listés aux annexes I et II de NIS2 (considérant 28, sans valeur normative), sont seulement encouragées par les États membres à appliquer les mêmes restrictions. Encourager n'est pas obliger. Pour une chaîne hôtelière ou une enseigne de distribution, cette proposition ne crée aucune obligation d'achat post-quantique.

Deuxième contresens : la préférence européenne. L'article 20(2) permet de réserver certaines procédures aux entités contrôlées par l'Union, ou autorisées au titre de l'article 31. Mais il vise les « produits et services de technologies quantiques », dont l'article 3(4) définit les technologies sous-jacentes, notamment le calcul et la simulation, les communications, la détection et la métrologie quantiques. Un point d'accès « PQC-ready » n'est pas un ordinateur quantique. Ma lecture, à faire valider par un juriste : la préférence UE de l'article 20 ne s'étend pas aux achats PQC de l'article 21. La FAQ de la Commission précise d'ailleurs que le texte n'impose pas que chaque composant soit fabriqué dans l'Union.

Troisième point, les chiffres et les dates. Les montants relayés par une partie de la presse ne figurent nulle part dans le texte de la proposition, et la FAQ indique qu'aucun budget fixe n'est alloué. Quant aux jalons 2030 et 2035 que l'on voit circuler, ils viennent de la feuille de route coordonnée des États membres de juin 2025, rappelée au considérant 31. Ce sont des recommandations. Pas des obligations.

```mermaid
flowchart TD
  QA["Quantum Act - proposition COM(2026) 965"]
  QA --> A20["Art. 20 : achats de technologies quantiques"]
  QA --> A21["Art. 21 : achats PQC et crypto-agilité"]
  A20 --> R20["Réservable aux entités contrôlées par l'UE ou autorisées (calcul, communication, capteurs quantiques)"]
  A21 --> PA["Administrations publiques au sens de NIS2 : obligatoire"]
  A21 --> OTH["Autres administrations, secteurs NIS2 des annexes I et II : simplement encouragé"]
  PA --> SUP["Chaîne fournisseurs : AP, contrôleurs, RADIUS, PKI"]
  OTH --> PRIV["Cahiers des charges privés qui s'alignent (hôtellerie, retail, entreprise)"]
  PA -.->|"imitation des clauses (inférence de l'auteur)"| PRIV
  R20 -.->|"aucun lien direct avec les AP ou RADIUS PQC (lecture de l'auteur)"| SUP
```
*Périmètre des articles 20 et 21 de la proposition : seule la commande publique des administrations NIS2 serait contrainte, le reste relève de l'incitation et de l'imitation.*

## Qui est vraiment visé : un ricochet en trois bandes

Si le texte est adopté en l'état, l'onde de choc se propagera comme une boule de billard. En trois bandes.

**Première bande : l'acheteur public NIS2.** La directive couvre les administrations centrales, telles que chaque État membre les définit, et les administrations régionales qui, après évaluation des risques, fournissent des services dont la perturbation aurait un impact significatif (article 2(2)(f)), et laisse aux États la faculté d'y ajouter les administrations locales (article 2(5)(a)). La définition de l'article 6(35) exclut notamment le judiciaire, les parlements et les banques centrales. Conséquence : le périmètre réel dépendra de la transposition nationale. En France, c'est l'un des enjeux de la loi Résilience, dont nous parlions le 21 novembre. Je me garderai d'affirmer qu'un client donné est visé. La réponse se qualifiera dossier par dossier, pays par pays.

**Deuxième bande : la chaîne de fournisseurs.** Un opérateur qui répond à cet appel d'offres ne vend pas une borne. Il vend un service qui empile des points d'accès (AP), un contrôleur, un serveur RADIUS (celui qui valide les identifiants des utilisateurs et des terminaux) et une infrastructure à clés publiques (PKI) pour les certificats, sans oublier le contrôle d'accès réseau et les firmwares. La clause s'appliquera à l'ensemble. L'opérateur n'aura pas d'autre choix que de la répercuter, presque mot pour mot, dans ses propres contrats d'achat. Les juristes appellent ça du back-to-back. Les ingénieurs appellent ça « le problème qui redescend ».

**Troisième bande : le privé, par imitation.** C'est ici que mon analyse devient une inférence assumée. Les grands comptes privés recopient volontiers les clauses des cahiers des charges publics : elles sont rédigées, juridiquement éprouvées, faciles à défendre devant un comité d'audit. Ajoutez la pression du considérant 28, qui demande aux États d'encourager les secteurs critiques, et la clause « PQC + crypto-agilité » a de bonnes chances de migrer vers les appels d'offres de groupes hôteliers, de foncières ou de réseaux de distribution. Juliana Kliesch, du cabinet Bird & Bird, résume l'intuition : la préparation quantique deviendra une question d'achats et de conformité bien avant l'arrivée d'ordinateurs quantiques capables de casser la cryptographie actuelle.

![INLINE 1](https://storage.googleapis.com/wifirst-tech-blog.firebasestorage.app/images/quantum-act-article-21-crypto-agilite-achats-publics-inline-1.png)
*De la grille de l'acheteur public au point d'accès, au contrôleur et au serveur d'authentification : la clause d'achat descend toute la chaîne.*

## « Supporter la PQC » : ce que la clause voudra probablement dire

Une image d'abord. Un équipement crypto-agile, c'est une porte dont on peut changer le barillet sans toucher au bâti. Un équipement qui ne l'est pas, c'est une porte blindée à la serrure soudée : le jour où la clé devient copiable, il faut changer la porte, le cadre et parfois le mur.

L'article 3(17) de la proposition dit la même chose en langage juridique. La crypto-agilité y est définie comme « la capacité de remplacer ou d'ajuster des algorithmes cryptographiques à travers les systèmes et composants, y compris protocoles, applications, logiciels, matériel, firmware et infrastructure, sans compromettre la sécurité et avec une perturbation nulle ou minimale des opérations ». Relisez la liste. Le matériel et le firmware y figurent. Une mise à jour du contrôleur ne suffira pas si la racine de confiance gravée dans l'AP ne sait vérifier qu'une signature classique.

Reste la question que tout le monde pose : quels algorithmes ? Réponse honnête, le texte n'en nomme aucun. Ni dans les articles ni dans les annexes on ne trouve les deux standards post-quantiques que le marché attend, ML-KEM pour l'échange de clés et ML-DSA pour les signatures. Le lien passe par un autre document.

L'article 21(2) renvoie en effet à des actes d'exécution qui fixeront les exigences techniques « en tenant compte » d'une liste baptisée Agreed Cryptographic Mechanisms (ACM), publiée par l'ENISA, l'agence européenne de cybersécurité. Aucun de ces actes n'existe aujourd'hui. Aucune échéance n'est fixée pour les adopter.

Faute de mieux, l'ACM est la meilleure boussole disponible. Sa version 2.0, publiée en avril 2025 par le sous-groupe Cryptographie du groupe européen de certification, classe comme recommandés ML-KEM (norme FIPS 203 du NIST, l'institut américain de normalisation, finalisée en août 2024) et ML-DSA (FIPS 204). Elle conseille les jeux de paramètres les plus robustes, ML-KEM-768 ou 1024 et ML-DSA-65 ou 87. Surtout, elle recommande le mode hybride, qui combine un algorithme post-quantique et un algorithme classique. Elle liste aussi d'autres mécanismes de signature, que l'on retrouvera dans la check-list plus bas.

Deux réserves. Une version 3 de l'ACM a été soumise à consultation publique de juin à fin juillet 2026, et je n'en ai pas analysé le contenu. Et l'ACM reste un référentiel de certification de produits : sa portée juridique pour l'article 21 dépendra entièrement des actes d'exécution. Mon inférence, signalée comme telle : si ces actes suivent l'ACM, le couple ML-KEM et ML-DSA en mode hybride est aujourd'hui la meilleure approximation de ce que la clause exigera.

Où cela se joue-t-il, concrètement, sur un réseau Wi-Fi d'entreprise ? Dans l'interface d'administration en TLS 1.3, dans les tunnels IPsec et les tunnels entre contrôleur et AP, dans les accès SSH. Mais aussi dans EAP-TLS (l'authentification par certificat des utilisateurs et des terminaux), dans RadSec (le transport chiffré des échanges vers le RADIUS) et dans la signature des firmwares au démarrage. Chacun de ces points deviendra une case de la grille.

Et chaque case a ses pièges. Les certificats post-quantiques sont nettement plus volumineux, ce qui pèse sur la fragmentation des échanges EAP : nous l'avions détaillé le 7 novembre à propos de la RFC 10073 et des chaînes composites ML-DSA en EAP-TLS. Une clause qui exige la PQC sans exiger de tests d'interopérabilité avec les terminaux réels achètera surtout des tickets d'incident.

Le considérant 28 parle lui-même de « cycles de mise à niveau lents et complexes ». C'est exactement le profil d'un parc de bornes. Un AP posé au plafond l'an prochain a toutes les chances d'y être encore dans sept ou huit ans : c'est une observation de terrain, pas une statistique. Ali El Kaafarani, de PQShield, plaide pour une PQC intégrée dès la conception, résistante aux attaques par canaux auxiliaires (les fuites d'information via la consommation électrique ou le temps de calcul) et crypto-agile. C'est un avis d'industriel, pas une exigence du texte. Mais c'est la bonne grille de lecture pour un équipement qui vivra une décennie.

![INLINE 2](https://storage.googleapis.com/wifirst-tech-blog.firebasestorage.app/images/quantum-act-article-21-crypto-agilite-achats-publics-inline-2.png)
*La crypto-agilité, c'est pouvoir remplacer les modules cryptographiques d'un équipement comme on change une cartouche, sans changer l'équipement.*

## La check-list à envoyer à vos constructeurs, avant que la loi ne le fasse

Précision de statut : ce qui suit est ma recommandation, pas le texte de loi. Chaque ligne se rattache néanmoins à une exigence de la proposition ou au référentiel ACM.

1. **Une preuve de crypto-agilité au sens de l'article 3(17).** Pas un argumentaire : une démonstration que les algorithmes se changent par mise à jour logicielle ou firmware, sans remplacement matériel, sur les protocoles, le firmware et la PKI.
2. **Une feuille de route datée et contractualisée** pour ML-KEM et ML-DSA sur chaque point cité plus haut (administration en TLS 1.3, IPsec, EAP-TLS et RadSec, SSH, tunnels contrôleur-AP), en mode hybride et avec les jeux de paramètres recommandés par l'ACM.
3. **Une racine de confiance matérielle et un démarrage sécurisé mettables à jour**, capables de vérifier des signatures post-quantiques sur le firmware : signatures dites « à état » LMS ou XMSS, ML-DSA, ou SLH-DSA (FIPS 205), toutes listées par l'ACM v2.0.
4. **Un inventaire cryptographique par produit et par version**, souvent appelé CBOM (Cryptographic Bill of Materials), avec la traçabilité des bibliothèques tierces et de leurs versions.
5. **Le plan de migration documenté de l'article 21(4)**, livré comme un document contractuel. Pas comme une slide.
6. **Des résultats de tests d'interopérabilité** sur chaînes de certificats composites, avec les terminaux réellement présents chez les clients.
7. **Une clause de mise à niveau sans surcoût** sur toute la durée de vie du matériel. L'article 21(5) refuse de faire du coût un motif de dérogation. Ne laissez pas votre fournisseur en faire un motif de facturation.

Un piège de pilotage, enfin : ne bâtissez pas votre stratégie PQC sur la préférence européenne de l'article 20. Selon ma lecture, elle ne s'applique pas à ces produits. La souveraineté des fournisseurs est un vrai sujet, mais c'est un autre sujet.

Ces questions ont un mérite immédiat, quel que soit le sort du texte. Elles trient. Un constructeur qui répond en deux semaines avec un inventaire cryptographique et un plan daté ne joue pas dans la même catégorie que celui qui renvoie vers une page marketing.

## Ce qu'on ignore encore

Avant les inconnues, un tri de statut. C'est le tableau que j'aimerais voir en tête de chaque note interne sur le sujet.

| Élément | Statut au 29 novembre 2026 |
|---|---|
| Recommandation (UE) 2024/1101 du 11 avril 2024 sur la transition PQC | Droit en vigueur, non contraignant |
| Feuille de route coordonnée de juin 2025, jalons rappelés au considérant 31 (plans nationaux fin 2026, haut risque fin 2030, risque moyen fin 2035) | Recommandation, non contraignante |
| FIPS 203 (ML-KEM), finalisée le 13 août 2024 | Norme américaine publiée, non citée par le Quantum Act |
| ACM v2.0 (avril 2025) | Référentiel de certification en vigueur, lien avec l'art. 21 à préciser par actes d'exécution |
| Quantum Act, articles 20, 21 et 24 | Proposition de la Commission, non adoptée |
| Entrée en vigueur « en 2028 » | Pronostic d'un acteur du secteur, aucune source officielle |

Les inconnues, maintenant. La liste est longue.

- **La date.** Adoption par le Parlement et le Conseil, publication au Journal officiel, vingt jours, puis six mois : aucune de ces étapes n'est datée. Weidt, d'Universal Quantum, cité par The Quantum Insider, anticipe une entrée en vigueur en 2028. C'est un pronostic individuel, pas un calendrier de la Commission. Toute date calendaire est aujourd'hui une spéculation, y compris celles que vous lirez sous ma plume.
- **Les exigences techniques.** Aucun acte d'exécution de l'article 21(2) n'existe, et aucune échéance n'encadre leur adoption.
- **Qui identifie les produits visés.** L'article 21(3) fixe des critères, sans dire clairement qui les applique : l'acheteur, ou un acte d'exécution. Zone grise.
- **Les textes satellites.** Plusieurs renvois du Quantum Act pointent vers d'autres propositions encore en discussion, notamment le Public Procurement Act présenté en septembre (COM(2026) 590) et la proposition sur le système de communication critique de l'Union (EUCCS, COM(2026) 1010). Certains renvois figurent même entre crochets, comme des emplacements réservés.
- **Le durcissement possible.** L'article 24(5) permet à la Commission de fixer par actes délégués des jalons et des échéances contraignants si elle les juge nécessaires au vu des rapports nationaux. Le texte pourrait donc se durcir après adoption, sans repasser par une procédure législative complète.

En attendant, deux chantiers ne dépendent d'aucun acte d'exécution. Le premier, c'est l'inventaire cryptographique de votre propre parc : savoir où vivent vos algorithmes avant qu'on vous demande de les changer. Le second, ce sont les questionnaires écrits à vos fournisseurs. Je m'attends par ailleurs à ce que les plans nationaux de transition, que la feuille de route recommandait pour fin 2026, commencent à nourrir les attentes des acheteurs publics. C'est une anticipation, pas une certitude.

![INLINE 3](https://storage.googleapis.com/wifirst-tech-blog.firebasestorage.app/images/quantum-act-article-21-crypto-agilite-achats-publics-inline-3.png)
*Une route longue et des jalons encore flous : recommandations en vigueur, proposition en discussion, actes d'exécution à venir.*

## Ma position : exiger par écrit dès aujourd'hui, sans crier à l'obligation

Il y a deux façons de rater ce texte. La première consiste à le brandir devant les clients comme une obligation déjà en vigueur. C'est faux, et un DSI bien informé vous le fera remarquer en trente secondes. La seconde consiste à le ranger dans la pile « Bruxelles, on verra ». C'est plus confortable. C'est aussi une erreur.

Pourquoi ? Parce que l'article 21 ne s'appliquerait qu'aux procédures lancées après une date future, alors que le matériel acheté d'ici là sera encore en service bien après cette date. Le parc que vous déployez l'an prochain est celui que vos clients publics, et peut-être leurs imitateurs privés, passeront un jour au crible de cette grille. Et l'article 21(4) dessine déjà la seule défense recevable quand la PQC n'est pas disponible : crypto-agilité plus plan de migration documenté. Pas une promesse orale. Un document.

Ma conviction, et c'est une conviction d'auteur : si le texte passe à peu près en l'état, la crypto-agilité deviendra un critère d'élimination avant d'être un critère de notation. Les offres ne seront pas départagées sur la qualité de leur PQC. Elles seront écartées faute de pouvoir la prouver.

Le bon réflexe consiste donc à demander dès maintenant, par écrit, à chaque constructeur d'AP, de contrôleur et de RADIUS, ce que la loi exigera peut-être demain. Ceux qui savent répondre seront vos partenaires de la prochaine décennie. Les autres vous répondront à leur manière, par un silence. Et ce silence vaut information.

_Vues personnelles, pas position Wifirst._

## Sources

1. [COM(2026) 965 – Proposal for a Regulation on a framework of measures for strengthening the Union's quantum ecosystem (Quantum Act)](https://ec.europa.eu/newsroom/dae/redirection/document/135324) — Commission européenne, 25 novembre 2026
2. [COM(2026) 965 – Annexes](https://ec.europa.eu/newsroom/dae/redirection/document/135322) — Commission européenne, 25 novembre 2026
3. [Proposal for a Quantum Act](https://digital-strategy.ec.europa.eu/en/library/proposal-quantum-act) — Commission européenne, 25 novembre 2026
4. [The Quantum Act explained (FAQ)](https://digital-strategy.ec.europa.eu/en/faqs/quantum-act-explained) — Commission européenne
5. [Coordinated Implementation Roadmap for the transition to Post-Quantum Cryptography](https://digital-strategy.ec.europa.eu/en/library/coordinated-implementation-roadmap-transition-post-quantum-cryptography) — États membres de l'UE avec le soutien de la Commission, 23 juin 2025
6. [ENISA / ECCG – Agreed Cryptographic Mechanisms v2.0](https://certification.enisa.europa.eu/document/download/a845662b-aee0-484e-9191-890c4cfa7aaa_en) — avril 2025 ; [avis de consultation publique sur le projet de nouvelle version](https://certification.enisa.europa.eu/news/participate-public-review-new-draft-agreed-cryptographic-mechanisms-2026-06-02_en) — 2 juin 2026
7. [NIST – FIPS 203, Module-Lattice-Based Key-Encapsulation Mechanism Standard (ML-KEM)](https://csrc.nist.gov/pubs/fips/203/final) — 13 août 2024
8. [Directive (UE) 2022/2555 (NIS2), EUR-Lex](https://eur-lex.europa.eu/legal-content/FR/TXT/?uri=CELEX:32022L2555) — texte officiel ; [articles 2 et 6, version consolidée non officielle](https://www.nis-2-directive.com/NIS_2_Directive_Article_2.html)
9. [Eunews – European Commission proposes the Quantum Act](https://www.eunews.it/en/2026/11/25/european-commission-proposes-the-quantum-act-a-target-of-50-billion-euros-for-strategic-technologies/) — 25 novembre 2026
10. [The Quantum Insider – European quantum community reacts to new quantum strategy](https://thequantuminsider.com/2026/11/26/european-quantum-community-reacts-to-new-quantum-strategy/) — 26 novembre 2026
11. [The Quantum Insider – Draft EU Quantum Act would favor European suppliers (brouillon non adopté)](https://thequantuminsider.com/2026/11/10/draft-eu-quantum-act-would-favor-european-suppliers/) — 10 novembre 2026
