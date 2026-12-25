## Un firmware transparent, ça se vérifie comment ?

Imaginez la scène. En pleine négociation, votre fournisseur de bornes Wi-Fi vous assure que son firmware est *transparent*. Vous hochez la tête, vous notez le mot. Puis une question vous rattrape : qu'est-ce que je peux exiger, concrètement, pour le vérifier ?

Pour qui exploite des bornes, des switches et des routeurs répartis entre des hôtels, des résidences étudiantes et des magasins, la question n'a rien d'académique. Chaque mise à jour poussée sur le parc s'exécute au cœur du réseau de clients qui ne verront jamais la baie technique. Une image piégée, et c'est tout un parc qui fait tourner du code que personne n'a choisi.

Pourquoi maintenant ? Parce que le 23 décembre 2026, à la veille du réveillon, l'IETF (l'organisme qui écrit les normes techniques d'Internet) a publié la RFC 10103. Vingt-deux pages qui donnent une interface commune aux registres de transparence de la chaîne d'approvisionnement logicielle. Et parce que le règlement européen sur la cyber-résilience oblige déjà les fabricants à donner l'alerte sous 24 heures quand une faille de leurs produits est activement exploitée.

Le texte de l'IETF est solide. Encore faut-il savoir ce qu'il garantit. Un reçu de transparence prouve qu'un émetteur a fait inscrire une déclaration précise sur un registre donné. Il ne prouve pas que le firmware qui tourne sur vos bornes est sain, ni que tout a été déclaré. C'est donc à l'appel d'offres, pas à la norme, de fixer trois choses : qui émet, sur quel registre, selon quelle politique d'enregistrement.

## Le notaire n'est pas le diagnostiqueur

SCITT (*Supply Chain Integrity, Transparency, and Trust*) désigne à la fois une architecture et le groupe de travail de l'IETF qui la porte. Pour la comprendre, pensez à un notaire.

Quand vous signez un acte devant lui, le notaire atteste que c'est bien vous qui avez signé, que l'acte dit exactement ceci, et qu'il est désormais consigné dans un registre qu'on ne réécrit pas en douce. Il ne vous dit pas si la maison a des termites. Pour ça, il faut un diagnostiqueur. Autre métier, autres outils.

SCITT reproduit ce montage avec trois rôles :

- **L'émetteur** (*Issuer*) : le fabricant, ou toute partie qui signe une déclaration (*Signed Statement*) sur un artefact. Par exemple un SBOM (*Software Bill of Materials*, la nomenclature des composants logiciels), un résultat de test ou un avis de vulnérabilité.
- **Le service de transparence** (*Transparency Service*), autrement dit le registre. Il applique sa politique d'enregistrement, inscrit la déclaration et renvoie un reçu.
- **La partie consommatrice** (*Relying Party*) : vous, l'opérateur, qui vérifiez signature et reçu avant de faire confiance à l'artefact.

Le reçu, c'est le tampon du notaire. Techniquement, il prouve qu'une entrée figure dans un arbre de Merkle, une arborescence d'empreintes cryptographiques où la moindre modification d'une feuille change la racine. Propriété précieuse pour un opérateur : ce reçu se vérifie sans accès en ligne au registre [3]. Un site isolé ou un banc de préproduction peut contrôler une image sans appeler personne, à condition d'avoir gardé la bonne clé.

Trois textes se partagent le travail, tous publiés en 2026 :

- **RFC 9943** (juin) : l'architecture, les rôles et les garanties [3].
- **RFC 9942** (juin) : le format des reçus [4], exprimé en COSE (*CBOR Object Signing and Encryption*), la couche de signature de CBOR, un encodage binaire compact cousin de JSON.
- **RFC 10103** (publiée le 23 décembre) : l'API HTTP pour dialoguer avec un registre [1][2]. Signée H. Birkholz (Fraunhofer SIT), J. Geater (Bowball Technologies) et A. Delignat-Lavaud (Microsoft Research), elle est issue du draft-ietf-scitt-scrapi-11 et se désigne elle-même par le sigle SCRAPI (*SCITT Reference APIs*).

Un mot de prudence sur le vocabulaire. Les trois textes ont le statut de *Proposed Standard* : une norme stable et implémentable, mais pas un *Internet Standard*, le niveau de maturité supérieur dans le processus de l'IETF. Parler de standard définitif serait aller trop vite.

![Le fabricant signe, le registre inscrit et rend un reçu, l'opérateur vérifie](https://storage.googleapis.com/wifirst-tech-blog.firebasestorage.app/images/rfc-10103-scitt-appel-offres-firmware-inline-1.png)
*Trois rôles, trois responsabilités : le fabricant signe, le registre inscrit et rend un reçu, l'opérateur vérifie avant de déployer.*

## Une API de dépôt, pas un moteur de recherche

Si SCITT est le notaire, la RFC 10103 décrit le guichet. Un guichet volontairement étroit : trois opérations, pas une de plus [1].

- **Découvrir les clés** du registre : `GET /.well-known/scitt-keys`, ou `/.well-known/scitt-keys/{kid}` pour une clé précise.
- **Déposer** une déclaration signée : `POST /entries`. Le registre répond 201 avec le reçu si l'inscription est immédiate, 202 si elle prend du temps.
- **Récupérer le reçu** : `GET /entries/{id}`. Code 200 quand il est prêt, 204 tant que l'inscription est en cours, 404 si elle est absente ou a échoué.

```mermaid
sequenceDiagram
  participant C as Client
  participant TS as Registre SCITT
  C->>TS: POST /entries (déclaration signée)
  TS-->>C: 202 + Location /entries/{id}
  loop tant que l'inscription est en cours
    C->>TS: GET /entries/{id}
    TS-->>C: 204 + Retry-After
  end
  C->>TS: GET /entries/{id}
  TS-->>C: 200 + reçu COSE
  C->>TS: GET /.well-known/scitt-keys/{kid}
  TS-->>C: clé publique du registre, à archiver
```
*Le flux asynchrone décrit par la RFC 10103 : dépôt, attente, récupération du reçu, puis de la clé qui permettra de le vérifier.*

Tout circule en CBOR et COSE, erreurs comprises, au format Concise Problem Details (RFC 9290). Une nuance compte pour les intégrateurs : la RFC qualifie elle-même les codes HTTP de ses exemples d'illustratifs. Un client doit donc gérer n'importe quel code et lire l'objet d'erreur, plutôt que de câbler sa logique sur le seul couple 202/204.

Ce qui frappe à la lecture, ce sont les absences. L'API ne définit ni recherche par produit ou par sujet, ni liste des entrées, ni ressource pour lire la politique du registre. Pas davantage de ressource de preuve de cohérence, celle qui montre qu'une version du registre prolonge la précédente sans rien effacer. En clair : on dépose, on récupère un reçu dont on connaît l'identifiant. On ne fouille pas.

Hors champ également : le contenu et l'évaluation des politiques d'enregistrement (l'API ne renvoie que le verdict, par exemple un refus en 400), la mécanique interne du registre, le format des déclarations et des reçus. Idem pour l'authentification des clients, avec une contrepartie ferme : sans authentification, une limitation de débit ou une autre protection contre le déni de service est obligatoire.

Trois règles d'exploitation méritent d'être affichées au mur du centre de supervision :

1. **Personne ne vous signalera un trou.** Un client qui veut détecter un enregistrement perdu ou retardé doit s'assurer lui-même que les reçus existent (§4.4.1.1).
2. **Archivez les clés, pas seulement les reçus.** Les clés publiques retirées devraient rester disponibles tant que des reçus signés avec elles doivent être vérifiés. Et celui qui détient un reçu doit conserver la clé de vérification aussi longtemps qu'il en a besoin (§2.1).
3. **Insistez poliment.** Respectez l'en-tête Retry-After, à défaut un backoff exponentiel avec gigue (§5.1).

## Ce que le tampon ne dit pas

Prenez un fabricant dont la chaîne de compilation a été compromise. Il signe son image, la déclare, obtient son reçu. Tout est conforme, tout est vert. Et l'image embarque une porte dérobée.

Dans ce scénario, SCITT n'a pas échoué. Il a fait exactement ce pour quoi il est conçu. La RFC 9943 l'écrit noir sur blanc, à sa section 4 : "Transparency does not prevent dishonest or compromised Issuers, but it holds them accountable." La transparence n'arrête pas l'émetteur malhonnête ou compromis. Elle le rend comptable de ce qu'il a déclaré.

Le texte décline ensuite ses propres limites, avec une franchise qu'on aimerait trouver dans plus de fiches produit [3] :

- **Exactitude** (§9.2) : un émetteur peut faire des déclarations fausses, volontairement ou non. L'enregistrement prouve seulement qu'elles viennent de lui.
- **Complétude** (§9.3) : un émetteur peut ne rien enregistrer, ou seulement une partie. D'où la consigne : ne pas accepter de déclaration sans reçu d'un registre de confiance.
- **Compromission** (§9.7) : émetteurs et registres peuvent être compromis. Des registres indépendants peuvent diverger, et c'est au consommateur de choisir.
- **Révocation** (§9.4.2) : la révocation des clés compromises est hors champ.

Un détail mérite un projecteur. Selon le §7.1, une partie consommatrice peut se contenter de vérifier un seul reçu acceptable, sans vérifier la signature de la déclaration. C'est permis, pas imposé. Mon conseil : ne vous en contentez pas. Signature et reçu, les deux.

Reste la politique d'enregistrement, le règlement intérieur du registre. La RFC 9943 n'en standardise ni le contenu ni l'encodage, laissés à l'opérateur du registre. Elle impose en revanche qu'il en tienne une, et que politiques et ancres de confiance soient elles-mêmes inscrites comme déclarations signées, donc transparentes (§5.1.1). Le contrôle minimal obligatoire est mince : vérifier, à partir d'une liste d'ancres de confiance, la signature COSE de l'émetteur et l'identité liée à la déclaration (§5.1.1.1). Un registre peut s'en tenir là. Et la RFC 10103 ne dit pas comment retrouver cette politique par l'API : les deux textes sont compatibles, mais le chemin de l'un à l'autre reste à tracer.

Ce qui suit relève de mon analyse, pas du texte des RFC. Face à une image firmware, un opérateur se pose en réalité quatre questions distinctes :

1. **Qui l'a déclarée ?** La signature y répond.
2. **Est-ce inscrit ?** Le reçu y répond.
3. **Est-ce vrai ?** Seuls l'audit et les tests y répondent.
4. **Est-ce bien ce qui tourne sur l'équipement ?** C'est le domaine de l'attestation à distance, couverte par une autre architecture : RATS (*Remote ATtestation procedureS*, RFC 9334, janvier 2023, statut informationnel) [15].

SCITT traite les deux premières. Les deux autres restent à votre charge.

```mermaid
flowchart LR
  I["Émetteur<br/>fabricant"] -->|"déclaration signée"| TS["Registre SCITT<br/>+ politique"]
  TS -->|"reçu"| T["Déclaration transparente"]
  T --> V{"Opérateur<br/>vérifie signature + reçu"}
  V --> D["Déploiement"]
  D -.->|"hors SCITT : attestation"| E["Firmware réellement exécuté"]
  I -.->|"hors SCITT : audit, tests"| Q["Exactitude et complétude"]
```
*En trait plein, ce que SCITT couvre. En pointillé, ce qui relève d'autres mécanismes : l'audit pour la véracité, l'attestation pour ce qui tourne réellement.*

Dernier piège, très concret. Le reçu porte souvent sur l'empreinte d'un fichier, pas sur le fichier lui-même. L'exemple de la RFC 10103 l'illustre : on y inscrit le SHA-256 d'un SBOM au format SPDX (un format courant de nomenclature logicielle), stocké ailleurs. Un reçu sans le fichier, c'est un ticket de vestiaire sans le manteau. Exigez que le lien entre SBOM, image firmware et version installée soit explicite, et conservez les fichiers.

![Un colis scellé dont le contenu révèle une carte électronique fissurée](https://storage.googleapis.com/wifirst-tech-blog.firebasestorage.app/images/rfc-10103-scitt-appel-offres-firmware-inline-2.png)
*Un colis parfaitement scellé ne dit rien de la carte qu'il contient : le reçu atteste l'inscription, pas l'intégrité du contenu.*

## Au 25 décembre, qui délivre vraiment des reçus ?

Une norme sans implémentation reste un plan. Inventaire à J+2.

**Microsoft** a une longueur d'avance. Son service Microsoft Signing Transparency (MST) a été annoncé en disponibilité générale le 15 juin 2026 [8]. Il repose sur un registre open source, microsoft/scitt-ccf-ledger, bâti sur CCF (*Confidential Consortium Framework*) et exécuté en enclave. Les services inscrits cités à l'annonce sont des services Microsoft : Azure Attestation, Managed HSM, confidential ledger et MST lui-même.

L'ouverture aux tiers a suivi le 16 novembre, avec une private preview de Signing Transparency dans Artifact Signing : clients sélectionnés, régions limitées [9]. Le firmware y est évoqué comme extension possible. Pas comme capacité supportée.

Deux détails comptent pour qui voudrait l'exiger demain. Le premier est le profil de reçu, c'est-à-dire la manière dont la preuve est construite. La RFC 9942 n'en normalise qu'un, RFC9162_SHA256, hérité de Certificate Transparency v2, le système qui journalise publiquement les certificats des sites web.

MST utilise un autre profil, CCF_LEDGER_SHA256 [7]. Celui-ci reste un draft (draft-ietf-scitt-receipts-ccf-profile-08), en IETF Last Call, l'ultime consultation avant approbation, jusqu'au 7 janvier 2027 [5]. Deux profils coexistent donc, et une API commune ne garantit pas qu'un vérificateur sache lire tous les reçus.

Le second détail est l'alignement sur le texte final. Au 25 décembre, la documentation d'alignement du dépôt cite SCRAPI draft-09 (et l'architecture en draft-11) [10]. Le code de la branche main suit le flux du draft-09 : 303 à l'enregistrement, 302 pendant l'attente, plus un mode hérité en 202 avec corps CBOR. La RFC 10103, elle, décrit 202 puis 204, un changement intervenu au draft-11.

Mon constat, établi en lisant le code sans l'exécuter : l'implémentation n'est pas encore alignée sur le texte final à J+2. Ce n'est pas un verdict de non-conformité : la RFC qualifie ses codes d'illustratifs, et je n'ai pas testé le chemin synchrone. La documentation Microsoft Learn renvoie d'ailleurs encore aux drafts. Un cran de retard deux jours après publication n'a rien d'anormal. Mais c'est à vérifier avant de signer.

**Sigstore** mérite une mention, comme analogue et non comme implémentation. Rekor v2, son journal de transparence à tuiles, a été annoncé en disponibilité générale le 10 octobre 2025 [11]. C'est un projet distinct, avec sa propre API, et son billet d'annonce ne porte pas sur SCITT.

**Les équipementiers réseau**, enfin. Nous avons cherché une annonce d'adoption de SCITT pour le firmware de bornes, de switches ou de routeurs chez Cisco, HPE/Aruba, Juniper, Arista, Ubiquiti et MikroTik. Nous n'en avons trouvé aucune. La recherche n'est pas exhaustive, cela ne prouve donc pas que personne ne s'y prépare. Mais rien de public, aujourd'hui, ne permet de supposer qu'un reçu SCITT accompagnera votre prochaine image firmware.

Quant à la vingtaine de drafts individuels SCITT qui touchent aux agents IA [6], ils n'ont aucun statut de norme. Ne les confondez pas avec les trois RFC.

## Le CRA n'exige pas SCITT, mais il fixe l'horloge

Écrivons-le noir sur blanc : le Cyber Resilience Act (CRA, règlement (UE) 2024/2847) n'exige ni SCITT ni aucun journal de transparence [12]. Le texte n'en fait aucune mention. Un fournisseur qui vous présenterait SCITT comme une obligation réglementaire se tromperait.

Le CRA fixe en revanche le calendrier. Les obligations de signalement de l'article 14 s'appliquent depuis le 11 septembre 2026 ; l'application générale tombe le 11 décembre 2027. Les produits mis sur le marché avant cette date ne relèvent des exigences qu'en cas de modification substantielle (art. 69(2)). L'article 14, lui, vaut pour tous les produits dans le champ, y compris ceux-là (art. 69(3)).

Pour une vulnérabilité activement exploitée, la mécanique est serrée : alerte précoce sous 24 heures, notification sous 72 heures, rapport final au plus tard 14 jours après la mise à disposition d'une mesure corrective (art. 14(2)). Pour un incident grave, le rapport final tombe un mois après la notification à 72 heures (art. 14(4)), ce que confirme la page de la Commission mise à jour le 23 novembre 2026 [13]. Et le fabricant informe les utilisateurs affectés, le cas échéant dans un format structuré et lisible par machine (art. 14(8)).

Côté SBOM, l'annexe I (partie II, point 1) exige un format couramment utilisé et lisible par machine, couvrant au minimum les dépendances de premier niveau. Il figure dans la documentation technique et se transmet à une autorité de surveillance sur demande motivée. Rien n'oblige à le publier pour l'utilisateur : l'annexe II ne l'envisage que si le fabricant décide de le mettre à disposition. La Commission peut en préciser le format par acte d'exécution (art. 13(24)) ; je n'en ai identifié aucun, sans pouvoir affirmer qu'il n'en existe pas.

Deux durées comptent pour un parc : au moins cinq ans de support, sauf durée d'usage attendue plus courte (art. 13(8)), et chaque mise à jour de sécurité disponible au moins dix ans, ou le reste de la période de support si elle est plus longue (art. 13(9)). Le CRA ne parle pas de reçus. Mais si vous en exigez, c'est l'horizon sur lequel il faudra savoir les vérifier, et donc conserver les clés.

L'annexe III range en classe I les routeurs, les modems destinés à la connexion à Internet et les switches. Les points d'accès Wi-Fi n'y sont pas nommés, et je ne m'aventurerai pas à les classer. Les articles 21 et 22 traitent comme fabricant, dans les conditions du texte, l'importateur ou le distributeur qui met un produit sur le marché sous son nom ou sa marque, ou qui modifie substantiellement un produit déjà sur le marché, ainsi que tout autre acteur qui apporte une telle modification et met le produit à disposition. CPE (*Customer Premises Equipment*, l'équipement installé chez le client) en marque propre, firmware modifié : la qualification se fait avec un juriste. Précision de méthode : j'ai lu le texte original du Journal officiel, pas une version consolidée.

Outre-Manche, le signal va dans le même sens. Le 29 juillet 2026, le NCSC, l'agence britannique de cybersécurité, a encouragé les fournisseurs d'équipements réseau à intégrer des capacités d'observabilité forensique, en notant que version et SBOM aident à savoir ce qu'un appareil exécute [14]. Le billet ne parle ni de SCITT ni d'attestation. Mais la tendance est nette : savoir ce qui tourne devient une attente, et non plus un luxe.

## Trois lignes à écrire dans l'appel d'offres

Ma position tient en deux phrases. SCITT est prêt à être écrit dans un cahier des charges comme exigence de preuve. Il n'est pas encore prêt à être supposé disponible chez un équipementier réseau.

Les deux ne se contredisent pas. C'est justement parce que l'offre n'existe pas encore que l'acheteur peut en dessiner la forme.

Première erreur à éviter : exiger *compatible SCITT* et s'arrêter là. Un registre tenu par le fournisseur lui-même, qui ne vérifie que la signature, avec un profil de reçu que votre outillage ne sait pas lire, pourrait revendiquer cette mention. Il ne vous protégerait de presque rien.

```mermaid
flowchart TB
  subgraph NORME["Ce que fixent les RFC"]
    A["RFC 10103<br/>API HTTP"] --- B["RFC 9943<br/>rôles et garanties"] --- C["RFC 9942<br/>format des reçus COSE"]
  end
  subgraph AO["Ce que l'appel d'offres doit fixer"]
    E["Émetteur<br/>identité, clés, composants tiers"]
    F["Registre<br/>opérateur, profil de reçu, version d'API"]
    G["Politique d'enregistrement<br/>publiée, versionnée, notifiée"]
  end
  NORME -.->|"laisse ouvert"| AO
```
*La norme fixe la plomberie commune. Le choix de l'émetteur, du registre et de la politique reste entièrement contractuel.*

Voici les trois lignes, et ce qu'elles doivent préciser. Ce sont des recommandations d'auteur, pas des obligations légales.

**1. L'émetteur.** Son identité, son ancre de confiance, sa procédure en cas de compromission de clé : la norme laisse la révocation hors champ, le contrat doit la couvrir. Et qui émet pour les composants tiers, du SDK fourni avec la puce (le SoC, système sur puce) jusqu'au noyau.

**2. Le registre.** Qui l'opère, le fournisseur ou un tiers. Votre droit d'audit. Le sort des données si le fournisseur disparaît. Le profil de reçu nommé (RFC9162_SHA256 ou autre) et la version d'API visée.

**3. La politique d'enregistrement.** Publiée, versionnée, communiquée au client, avec notification de chaque changement.

Autour de ces trois lignes, quatre exigences d'exécution séparent la clause décorative de la clause utile :

- **Déclarations** : les types attendus (SBOM, avis d'exploitabilité des vulnérabilités ou VEX, résultats de tests, fin de support) et le délai maximal entre une release et son enregistrement.
- **Complétude** : toute image livrée, correctifs d'urgence compris, a une déclaration enregistrée.
- **Preuve** : les reçus livrés avec le firmware, vérifiables hors ligne, et les clés archivées sur toute la durée de vie du parc.
- **Vérification côté opérateur** : signature et reçu contrôlés avant chaque déploiement par anneaux, avec un comportement défini si le reçu manque. Bloquer, alerter, ou accorder une dérogation tracée.

![Un portail vérifie les reçus avant que le firmware atteigne les bornes du parc](https://storage.googleapis.com/wifirst-tech-blog.firebasestorage.app/images/rfc-10103-scitt-appel-offres-firmware-inline-3.png)
*Le contrôle à l'entrée du parc : chaque image présente signature et reçu avant d'atteindre les bornes, et celle qui n'en a pas reste à quai.*

Rien n'interdit d'avancer dès maintenant. Sans attendre SCITT, vous pouvez exiger un SBOM lisible par machine, des images signées, des avis de sécurité structurés et une date de fin de support. Nous avons déjà abordé plusieurs briques de ce socle : SBOM et cadence de patch (6 octobre), preuve de patch chez Cisco (17 novembre), directive 2024/2853 et preuve firmware (11 décembre). Il sert dès aujourd'hui, et il facilitera l'arrivée des reçus.

Dernier point, peut-être le plus important : un registre n'est pas une surveillance. Quelqu'un doit lire les déclarations, les comparer, relever les absences. Sans auditeur, la transparence reste une archive. Le notaire tient ses registres ; il ne monte pas inspecter votre charpente.

L'IETF a livré la tuyauterie : sobre, bien bornée, honnête sur ses limites. Reste le travail qu'aucune RFC ne fera à votre place, décider à qui vous faites confiance, sur quel registre et selon quelles règles. Écrivez-le dans votre prochain appel d'offres. C'est le moment où vous avez le plus de levier.

_Vues personnelles, pas position Wifirst._

## Sources

1. RFC 10103, Supply Chain Integrity, Transparency, and Trust (SCITT) Reference APIs — https://www.rfc-editor.org/info/rfc10103 (décembre 2026)
2. Datatracker IETF, historique de la RFC 10103 — https://datatracker.ietf.org/doc/rfc10103/ (23 décembre 2026)
3. RFC 9943, An Architecture for Trustworthy and Transparent Digital Supply Chains — https://www.rfc-editor.org/info/rfc9943 (juin 2026)
4. RFC 9942, CBOR Object Signing and Encryption (COSE) Receipts — https://www.rfc-editor.org/info/rfc9942 (juin 2026)
5. CCF Profile for COSE Receipts, Internet-Draft -08 — https://datatracker.ietf.org/doc/draft-ietf-scitt-receipts-ccf-profile/ (17 décembre 2026)
6. IETF, documents du groupe SCITT — https://datatracker.ietf.org/group/scitt/documents/ (consulté le 25 décembre 2026)
7. Microsoft Learn, Signing Transparency Ledger concepts — https://learn.microsoft.com/en-us/azure/confidential-ledger/microsoft-signing-transparency-concepts (page datée du 14 juin 2026, consultée le 25 décembre 2026)
8. Microsoft, annonce de disponibilité générale de Signing Transparency — https://techcommunity.microsoft.com/blog/microsoft-security-blog/microsoft-leads-a-new-era-of-software-supply-chain-transparency/4528369 (15 juin 2026)
9. Microsoft, Signing Transparency dans Artifact Signing (private preview) — https://techcommunity.microsoft.com/blog/microsoft-security-blog/artifact-signing-with-signing-transparency-private-preview/4572667 (16 novembre 2026)
10. microsoft/scitt-ccf-ledger (docs/scitt.md, CHANGELOG.md, app/src/operations_endpoints.h) — https://github.com/microsoft/scitt-ccf-ledger/blob/main/docs/scitt.md (branche main au 25 décembre 2026)
11. Sigstore, Rekor v2 GA — https://blog.sigstore.dev/rekor-v2-ga/ (10 octobre 2025)
12. Règlement (UE) 2024/2847 (Cyber Resilience Act) — https://eur-lex.europa.eu/eli/reg/2024/2847/oj/eng (23 octobre 2024)
13. Commission européenne, CRA reporting — https://digital-strategy.ec.europa.eu/en/policies/cra-reporting (mise à jour 23 novembre 2026)
14. NCSC, forensic observability for network devices — https://www.ncsc.gov.uk/blogs/making-forensic-observability-the-norm-for-network-devices (29 juillet 2026)
15. RFC 9334, RATS Architecture — https://www.rfc-editor.org/info/rfc9334 (janvier 2023)
