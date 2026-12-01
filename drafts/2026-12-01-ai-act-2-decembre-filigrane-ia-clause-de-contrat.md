## Demain, l'invisible devient obligatoire

Demain matin, un délai de quatre mois expire sans bruit. Aucune coupure de service, aucune alerte rouge : les visuels, les voix et les textes produits par l'IA continueront de circuler dans les portails clients, les campagnes marketing et les assistants de réservation. Ce qui change ne se voit pas à l'œil nu. C'est précisément le sujet.

À partir du 2 décembre 2026, le règlement européen sur l'intelligence artificielle (l'AI Act) ne laisse plus de sursis. Sauf exceptions ciblées, tout système d'IA générative proposé en Europe doit apposer sur ce qu'il produit une signature lisible par une machine, preuve que le contenu sort d'une IA. Les derniers à bénéficier d'un délai, ceux qui étaient sur le marché avant le 2 août 2026, le perdent demain.

Les hôtels, les enseignes de retail, les résidences étudiantes et les DSI qui ont branché un chatbot ou un générateur d'images sur leur parcours client sont en première ligne. Trois questions tombent sur la table. Qui doit poser cette signature : l'éditeur du modèle, l'intégrateur qui l'expose sous sa marque, ou l'entreprise qui s'en sert ? Comment vérifier qu'elle est bien là ? Et que se passe-t-il quand votre propre chaîne technique, celle qui compresse, redimensionne et met en cache, l'efface sans prévenir ?

Ma position est simple. Jusqu'ici, le marquage des contenus d'IA était une promesse de vendor, glissée dans un communiqué. À partir de demain, c'est une clause de contrat. Si vous ne l'exigez pas de vos fournisseurs, le régulateur finira par vous la réclamer, à vous.

## Un sursis taillé au scalpel

Premier malentendu à dissiper : le 2 décembre n'est pas la date d'entrée en application des règles de transparence de l'AI Act. Elles s'appliquent depuis le 2 août 2026, sans report général.

Ces règles sont regroupées dans l'article 50, qui contient quatre devoirs distincts. Informer l'utilisateur qu'il échange avec une IA : c'est le 50(1). Marquer les contenus générés de façon lisible par une machine : le 50(2). Prévenir les personnes exposées à un système de reconnaissance des émotions ou de catégorisation biométrique : le 50(3). Étiqueter de façon visible les deepfakes et les textes générés publiés pour informer le public sur des sujets d'intérêt général : le 50(4). Trois de ces quatre devoirs n'ont eu droit à aucune période transitoire [1][18].

Seul le marquage a obtenu un délai, et il est étroit. Il découle de l'« Omnibus numérique sur l'IA », le Règlement (UE) 2026/1744 [4]. Le Parlement européen l'a adopté le 16 juin 2026 par 423 voix pour, 57 contre et 174 abstentions [12]. Publié au Journal officiel le 24 juillet, il est entré en vigueur le 27 juillet [5][7]. D'après les analyses concordantes des cabinets qui l'ont décortiqué, il ne réécrit pas l'article 50 : il ajoute une disposition transitoire, le nouvel article 111(4) [5][6][14].

Le périmètre de ce sursis tient en trois conditions. Il ne vise que les fournisseurs. Il ne concerne que les systèmes d'IA générative mis sur le marché avant le 2 août 2026. Et il ne porte que sur le marquage et la détection. La FAQ de la Commission le dit sans détour : les fournisseurs de ces systèmes « must comply with those obligations only as from 2 December 2026 » [1]. Un système lancé le 3 août, lui, n'a jamais eu de délai. Et rien, à ma connaissance, ne prévoit de nouvelle rallonge.

L'addition, en cas de manquement, n'a rien de symbolique : jusqu'à 15 millions d'euros ou 3 % du chiffre d'affaires mondial annuel, le montant le plus élevé étant retenu (le plus bas des deux pour les PME) [1][18]. Ce sont les autorités nationales de surveillance du marché qui sanctionneront. Le Bureau de l'IA de la Commission (AI Office) n'intervient que dans des cas ciblés, par exemple quand le système repose sur un modèle à usage général du même fournisseur [5].

> **Le même jour, deux interdictions.** Le 2 décembre 2026 est aussi la date d'application de deux pratiques interdites ajoutées par l'Omnibus à l'article 5(1) de l'AI Act [5][6]. Le point (ba) vise la génération de contenus intimes ou sexuellement explicites représentant une personne identifiable sans son consentement. Le point (bb) vise les contenus pédocriminels. La presse parle d'interdiction des applications de « nudification », mais le mot ne figure pas dans le texte [14]. Selon Eunews, l'interdiction joue sauf garde-fous techniques appropriés et concerne aussi les utilisateurs [12]. Pour quiconque expose un générateur d'images au grand public, les filtres ne relèvent plus seulement de la réputation.

```mermaid
flowchart TD
  A["24-27 juillet 2026<br/>Règlement 2026/1744 publié puis en vigueur"] --> B["2 août 2026<br/>Article 50 applicable"]
  B --> C["2 décembre 2026<br/>Fin du sursis 50(2) + interdictions (ba) et (bb)"]
  C --> D["2 février 2027<br/>Interopérabilité de la détection (engagement du Code, pas du règlement)"]
  D --> E["2 décembre 2027<br/>Systèmes à haut risque, Annexe III"]
  E --> F["2 août 2028<br/>Systèmes à haut risque, Annexe I"]
  style C fill:#5c3a3a,stroke:#cc3333,stroke-width:2px,color:#fff
```
*La frise de l'AI Act après l'Omnibus : le 2 décembre 2026 ferme le seul sursis accordé à l'article 50.*

## Marquer un contenu, c'est graver un numéro de châssis

Suivez le parcours d'une photo de chambre d'hôtel générée par IA. Elle sort du modèle, entre dans votre outil de gestion de contenu, est redimensionnée pour le mobile, puis compressée par votre réseau de diffusion de contenu (CDN). Un client en fait une capture d'écran et la reposte sur un réseau social. À chaque étape, l'image perd un peu de sa mémoire. À la fin, plus rien ne dit d'où elle vient.

C'est ce problème que le Code de bonnes pratiques sur la transparence des contenus générés par IA cherche à résoudre. La Commission en a publié la version finale le 10 juin 2026 [2]. Il est volontaire et compte deux sections : l'une pour les fournisseurs (marquage et détection), l'autre pour les déployeurs (étiquetage). La Commission le 8 juillet, puis le Comité européen de l'IA le 9 juillet, l'ont jugé adéquat au regard des articles 50(2), 50(4) et 50(5) [8].

Nuance capitale : y adhérer ne vaut pas preuve concluante de conformité. C'est un facteur atténuant possible en cas d'amende, rien de plus. Les non-signataires doivent, eux, justifier leurs propres mesures [8][10]. Fin juillet, la Commission recensait plus de 250 signataires uniques ; la section fournisseurs comptait notamment Anthropic, Google, Meta, Microsoft, Mistral et OpenAI [3].

Que demande concrètement le Code aux fournisseurs ? Au moins deux couches de marquage, quand c'est applicable [9][11]. Pensez à une voiture. La première couche, ce sont les papiers du véhicule : des métadonnées signées numériquement et horodatées, riches et faciles à lire, mais faciles à égarer. La seconde, c'est le numéro de série frappé dans le châssis : un filigrane imperceptible, inscrit dans le contenu lui-même. On peut perdre la carte grise ou changer les plaques. Effacer un numéro gravé dans le métal demande un tout autre effort.

Le Code mentionne une troisième technique, optionnelle : l'empreinte numérique (fingerprinting) adossée à un registre. Elle ne peut pas suffire à elle seule [9]. Pour le texte libre, une seule couche est admise. Ma lecture : c'est l'aveu implicite que filigraner une phrase sans l'abîmer reste un problème ouvert.

Deux autres engagements comptent pour la suite. Préserver les métadonnées existantes et interdire, dans les conditions d'utilisation, le retrait volontaire des marques. Et offrir la détection gratuitement par défaut, via une spécification publique, un logiciel ou une API, avec un accès libre pour les régulateurs, les médias, les chercheurs et la société civile [9]. Les signataires se sont aussi engagés à proposer, d'ici le 2 février 2027, une solution d'interopérabilité pour la détection des filigranes [9][11]. Attention : c'est un engagement du Code, pas une échéance légale de l'AI Act.

Côté standards, la référence naturelle pour la couche « métadonnées signées » s'appelle C2PA (Coalition for Content Provenance and Authenticity), plus connue sous le nom de Content Credentials. Le Code ne la nomme pas : c'est l'IPTC, l'organisme qui gère les standards de métadonnées de la presse, qui fait le rapprochement [11]. Ces métadonnées restent fragiles par construction. Un réencodage ou une capture d'écran suffit à les faire disparaître [13]. D'où la couche filigrane.

Dernier point, souvent ignoré : les lignes directrices finales de la Commission sur l'article 50, publiées le 20 juillet 2026, sortent plusieurs cas du champ du marquage [1][8][10]. Les traductions, le code source, les sorties très courtes, les échanges de machine à machine, les fonctions standard d'aide à l'édition. Les sorties intermédiaires des boucles industrielles fermées aussi, à condition que la sortie finale reste marquée. Une dérogation B2B existe, sous trois conditions cumulatives : la sortie ne quitte pas l'organisation, l'environnement est contrôlé, des garde-fous empêchent le mésusage. Elle est exclue pour les systèmes grand public. À mon sens, un assistant consulté par les clients d'un hôtel ne remplit pas ces conditions : la sortie quitte l'organisation dès qu'un voyageur la lit.

![INLINE 1](https://storage.googleapis.com/wifirst-tech-blog.firebasestorage.app/images/ai-act-2-decembre-filigrane-ia-clause-de-contrat-inline-1.png)
*Deux couches complémentaires : des métadonnées signées, riches mais fragiles, et un filigrane imperceptible inscrit dans le contenu lui-même.*

## Fournisseur ou déployeur : la question que personne ne pose

Le rayon d'un supermarché aide à comprendre. Une enseigne qui vend une sauce sous sa marque de distributeur ne la fabrique presque jamais elle-même : un industriel la produit pour elle. Pourtant, si l'étiquette ment, c'est le nom de l'enseigne qui est imprimé sur le pot. C'est elle qu'on vient chercher.

L'AI Act raisonne d'une manière voisine. L'article 3(3) définit le fournisseur comme celui qui développe un système d'IA, ou le fait développer, et le met sur le marché ou en service sous son propre nom ou sa propre marque [1]. C'est sur lui que pèse l'article 50(2), qu'il s'agisse d'audio, d'image, de vidéo ou de texte. Le texte exige des solutions « effective, interoperable, robust and reliable as far as technically feasible » [1].

Selon les premières analyses des lignes directrices finales, dont celle de Bird & Bird, l'obligation vise le fournisseur du système qui génère le contenu, pas celui du modèle amont [17]. Le premier peut s'appuyer sur la solution de marquage du second si elle est conforme. Mais la responsabilité, elle, ne se transfère pas.

Le déployeur, c'est-à-dire l'entreprise qui utilise un système d'IA dans le cadre de son activité, n'a pas de devoir de marquage. Il hérite en revanche des articles 50(3) et 50(4). Et il ne peut pas compter sur le marquage du fournisseur pour se dispenser d'étiquetage visible : selon la Commission, les déployeurs « cannot simply rely on the machine-readable marking » [1][10]. Un hébergeur ou un diffuseur qui se contente de relayer des contenus tiers, sans autorité sur l'usage du système, n'est pas déployeur pour autant [8].

Appliquons cela à trois situations types, volontairement génériques. La qualification réelle dépend toujours du contrat et de l'architecture.

**L'utilisateur d'un outil tiers.** L'équipe marketing d'une enseigne génère des visuels de campagne avec un service du marché. Elle est déployeur. Pas de marquage à produire, mais un étiquetage visible au titre du 50(4) si le visuel est un deepfake, ou s'il s'agit d'un texte publié pour informer le public sur un sujet d'intérêt général.

**L'intégrateur sous sa propre marque.** Un groupe hôtelier, un gestionnaire de résidences ou un opérateur réseau expose à ses clients, sous son nom, un assistant voyageur, un chatbot sur la page de connexion Wi-Fi ou un générateur d'images dans son portail. Ma lecture : c'est très probablement un fournisseur au sens des articles 50(1) et 50(2). J'insiste sur le « ma lecture ». C'est une déduction de l'article 3(3), partagée par des praticiens, mais la FAQ de la Commission ne tranche pas explicitement le cas de l'intégrateur. Faites-la valider par vos juristes.

**Le revendeur en marque blanche.** Un acteur revend à ses clients un service d'IA générative habillé à ses couleurs. Même logique, à mon sens : sous-traiter la technologie ne sous-traite pas la responsabilité.

Pour ces deux derniers cas, une question de calendrier s'ajoute. Si le système a été mis sur le marché avant le 2 août 2026, le marquage est exigible demain. S'il a été lancé après, il l'est depuis son lancement. Dans les deux cas, il est temps de regarder ce que votre vendor marque réellement.

```mermaid
flowchart TD
  A["Votre usage de l'IA générative"] --> B{"Système exposé sous votre nom ou votre marque ?"}
  B -->|"Oui"| C["Fournisseur probable (art. 3(3)), à valider juridiquement"]
  B -->|"Non : outil tiers utilisé dans votre activité"| D["Déployeur"]
  C --> E["50(1) : informer qu'on échange avec une IA"]
  C --> F["50(2) : marquage + détection"]
  F --> G{"Système mis sur le marché avant le 2 août 2026 ?"}
  G -->|"Oui"| H["Exigible le 2 décembre 2026"]
  G -->|"Non"| I["Exigible depuis le 2 août 2026"]
  D --> J["50(3) : reconnaissance des émotions, biométrie"]
  D --> K["50(4) : étiquetage des deepfakes et du texte d'intérêt public"]
  style C fill:#3a4b5c,stroke:#00a8cc,stroke-width:2px,color:#fff
  style H fill:#5c3a3a,stroke:#cc3333,stroke-width:2px,color:#fff
```
*Qui est tenu de quoi : la marque apposée sur le service, plus que la technologie sous-jacente, détermine le rôle (lecture de l'auteur, à confirmer au cas par cas).*

## Sept clauses à poser sur la table du vendor

Ne demandez pas à votre fournisseur d'IA s'il est conforme. Il répondra oui. Demandez-lui de le prouver.

1. **La preuve, modalité par modalité.** Image, audio, vidéo, texte : quelles couches sont appliquées (métadonnées signées, filigrane), sur quels modèles, et sur quels endpoints réellement appelés par votre intégration. Pas sur la démo du site commercial.
2. **Le statut vis-à-vis du Code.** Signataire de la section fournisseurs ? Sinon, le document qui démontre l'équivalence de ses mesures.
3. **L'accès à la détection.** Un outil ou une API gratuite pour vérifier vos propres contenus, et l'engagement d'interopérabilité au 2 février 2027.
4. **La date de mise sur le marché.** Avant ou après le 2 août 2026 : elle dit si le sursis a joué, donc depuis quand le système doit être conforme.
5. **La notification des changements de modèle.** Un modèle remplacé en silence peut casser votre chaîne de marquage du jour au lendemain.
6. **La garantie et l'indemnisation.** Si une amende vous est imputée à cause d'un défaut de marquage en amont, qui paie ? Écrivez-le.
7. **La non-suppression des marques.** Un engagement réciproque, côté vendor comme côté client, de ne pas retirer les métadonnées ni altérer le filigrane.

![INLINE 2](https://storage.googleapis.com/wifirst-tech-blog.firebasestorage.app/images/ai-act-2-decembre-filigrane-ia-clause-de-contrat-inline-2.png)
*Du serveur du vendor à l'écran du client, chaque maillon de la chaîne peut préserver la provenance d'un contenu, ou l'effacer.*

Le piège le plus probable n'est pourtant pas chez le vendor. Il est chez vous. Votre chaîne technique a été conçue pour alléger les contenus, pas pour préserver leur provenance. Compression d'images, transcodage vidéo, portails captifs (ces pages de connexion Wi-Fi qui servent des visuels à des terminaux très hétérogènes), CDN : chacun de ces maillons peut faire disparaître les métadonnées C2PA sans laisser de trace. Votre conformité repose alors sur le filigrane, et sur une politique explicite de préservation des métadonnées dans vos pipelines. Le test est simple. Injectez un contenu signé en entrée, et regardez ce qu'il en reste à la sortie.

Côté interne, le chantier tient en quatre lignes. Un inventaire des usages d'IA générative. Une qualification fournisseur ou déployeur, cas d'usage par cas d'usage. Un étiquetage visible au titre du 50(4) quand il s'impose. Et un processus éditorial écrit : selon Paul Weiss, l'exception prévue pour les textes relus sous responsabilité éditoriale suppose des workflows documentés, pas une déclaration d'intention [10].

## Ce que le texte ne dit pas

On lit parfois que l'article 50 imposerait de conserver des journaux pendant une durée fixe. Je n'en trouve aucune trace. Selon Paul Weiss, ni les lignes directrices ni le Code n'exigent expressément de journalisation ou de conservation d'enregistrements [10]. Le Code ne parle de registre qu'à propos de l'empreinte numérique, couche optionnelle. Les durées de conservation chiffrées viennent des articles 19 et 26 de l'AI Act, qui visent les systèmes à haut risque [16]. Et l'Omnibus a repoussé ceux de l'Annexe III au 2 décembre 2027 [6]. Ne mélangez pas les deux régimes dans vos plans projet.

Deuxième non-dit : la rétroactivité. Selon Paul Weiss, les contenus générés avant le 2 août 2026 n'ont pas à être étiquetés après coup [10]. Lecture rassurante, mais isolée parmi les sources que j'ai consultées. Je ne bâtirais pas une stratégie dessus.

Troisième : l'interlocuteur. En France, le schéma des autorités compétentes présenté par la Direction générale des entreprises (DGE) en septembre 2025 était explicitement provisoire [15]. Il n'apparaît pas stabilisé à ce jour. N'attendez pas de savoir qui frappera à la porte pour vous préparer.

Une précaution de méthode, enfin. Les références d'articles citées ici, notamment le 111(4) et les points (ba) et (bb) du 5(1), s'appuient sur la FAQ de la Commission et sur des analyses concordantes de cabinets. Avant d'en faire une clause, faites relire le texte publié au Journal officiel [4].

![INLINE 3](https://storage.googleapis.com/wifirst-tech-blog.firebasestorage.app/images/ai-act-2-decembre-filigrane-ia-clause-de-contrat-inline-3.png)
*Le sursis se ferme : le tri entre contenus marqués et non marqués devient une affaire de contrats et de pipelines.*

## La provenance sera le TLS du contenu

Il y a une dizaine d'années, le chiffrement HTTPS était une option qu'on activait sur la page de paiement. Puis les navigateurs ont commencé à signaler les sites non chiffrés, et le sujet a quitté les comités de conformité pour entrer dans la tuyauterie. Plus personne ne débat de TLS. On le configure, on le supervise, on renouvelle les certificats.

La provenance des contenus suit, à mon avis, la même trajectoire. Les métadonnées signées jouent le rôle du certificat. La détection interopérable promise pour février 2027 jouera celui des autorités de certification : un service de confiance que tout le monde interroge sans y penser.

Les gagnants ne seront pas ceux qui auront signé le plus de documents de conformité. Ce seront ceux qui traitent la provenance comme une donnée de première classe dans leur pipeline média : préservée à chaque étape, testée en intégration continue, supervisée comme un certificat qui expire. Pour un acteur dont le métier consiste à faire transiter des contenus vers des milliers d'écrans, dans des halls d'hôtel, des magasins ou des chambres d'étudiants, c'est un sujet d'infrastructure. Pas un sujet juridique.

D'ici février 2027, le programme tient sur une page. Cartographier les usages. Qualifier chaque cas. Renégocier les contrats avec les sept clauses ci-dessus. Auditer la chaîne média. Brancher l'outil de détection du vendor dans les tests.

Le 2 décembre n'est pas une fin. C'est le jour où la question « d'où vient ce contenu ? » cesse d'être philosophique pour devenir contractuelle. Ceux qui l'auront compris négocieront leurs contrats. Les autres les subiront.

---

_Vues personnelles, pas position Wifirst._

## Sources

1. Commission européenne, FAQ « Transparency obligations under Article 50 AI Act » (2026) : https://digital-strategy.ec.europa.eu/en/faqs/transparency-obligations-under-article-50-ai-act
2. Commission européenne, Code of Practice on AI-generated content (10-12 juin 2026) : https://digital-strategy.ec.europa.eu/en/policies/code-practice-ai-generated-content ; annonce : https://digital-strategy.ec.europa.eu/en/news/commission-publishes-code-practice-marking-and-labelling-ai-generated-content
3. Commission européenne, « Strong backing for the Code of Practice on transparency of AI-generated content » (31 juillet 2026) : https://digital-strategy.ec.europa.eu/en/news/strong-backing-code-practice-transparency-AI-generated-content
4. Règlement (UE) 2026/1744, Journal officiel de l'UE (24 juillet 2026), texte de référence : https://eur-lex.europa.eu/legal-content/EN/TXT/HTML/?uri=OJ:L_202601744
5. NicFab, « Digital Omnibus on AI in the Official Journal » (juillet 2026) : https://www.nicfab.eu/en/posts/digital-omnibus-ai-official-journal/
6. Orrick, « EU AI Act Update: Digital Omnibus Finalizes 8 Compliance Changes » (juillet 2026) : https://www.orrick.com/en/Insights/2026/07/EU-AI-Act-Update-Digital-Omnibus-Finalizes-8-Compliance-Changes
7. Cuatrecasas, « Digital Omnibus on AI has been published » (juillet 2026) : https://www.cuatrecasas.com/en/global/intellectual-property/art/digital-omnibus-ai-has-been-published
8. Reed Smith, « Transparency obligations for AI-generated content: the Code of Practice adequacy » (juillet 2026) : https://www.reedsmith.com/our-insights/blogs/viewpoints/102nbz0/transparency-obligations-for-ai-generated-content-the-code-of-practice-adequacy/
9. DLA Piper, « What the EU's new Code of Practice means » (juillet 2026) : https://www.dlapiper.com/en-gb/insights/publications/2026/07/what-the-eus-new-code-of-practice-means
10. Paul Weiss, « EU finalises transparency rules for AI-generated content » (2026) : https://www.paulweiss.com/insights/client-memos/eu-finalises-transparency-rules-for-ai-generated-content
11. IPTC, lecture technique du Code of Practice (2026) : https://iptc.org/?p=9208
12. Eunews, vote du Parlement européen (16 juin 2026) : https://www.eunews.it/en/2026/06/16/ai-european-parliament-gives-the-green-light-to-a-ban-on-nudifier-apps-and-to-simplification-measures/
13. Cloud Security Alliance, Research Note « EU AI Act Article 50 watermarking deadline » (21 septembre 2026) : https://labs.cloudsecurityalliance.org/research/csa-research-note-eu-ai-act-article50-watermarking-deadline/
14. regulation-ai.eu, suivi des modifications de l'AI Act (2026) : https://www.regulation-ai.eu/en/changes/
15. Direction générale des entreprises, autorités compétentes en France, schéma provisoire (9 septembre 2025) : https://www.entreprises.gouv.fr/priorites-et-actions/transition-numerique/soutenir-le-developpement-de-lia-au-service-de-0
16. AI Act Service Desk, article 19 (journaux des systèmes à haut risque) : https://ai-act-service-desk.ec.europa.eu/en/ai-act/article-19
17. Bird & Bird, premières impressions sur les lignes directrices finales de l'article 50 (2026, consulté via résumé) : https://www.twobirds.com/en/insights/2026/european-commission-adopts-final-guidelines-on-ai-act-article-50-transparency-obligations-first-impr
18. The Innovation Attorney, « EU AI Digital Omnibus and Article 50 duties » (2026) : https://theinnovationattorney.com/eu-ai-digital-omnibus-and-article-50-duties/
