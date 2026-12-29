## Le questionnaire qui ne parle pas de vos volumes

Imaginez un lundi matin de février. Votre fournisseur d'inférence, le service qui fait tourner pour vous les modèles d'IA de votre assistant client ou de vos tableaux de bord, vous envoie un formulaire de trois pages. Pas une question sur vos volumes. Pas une ligne sur vos temps de réponse. Seulement deux interrogations : qui vous possède, jusqu'à la société mère ultime ? Et pour qui calculez-vous ?

Ce scénario est une hypothèse. Le mécanisme qui le rend probable, lui, est bien réel. Depuis le 19 novembre 2026, une règle du département du Commerce américain incite les data centers du monde entier à savoir qui sont leurs clients, et pour qui ces clients travaillent. Les 20 et 21 décembre, le Congrès a adopté sans une seule voix contre un texte qui va durcir ce cadre.

Qui est concerné ? Toute entreprise européenne qui achète du calcul d'IA, de l'hôtel qui déploie un concierge virtuel à l'enseigne qui analyse la fréquentation de ses magasins. En première ligne, les opérateurs qui revendent de l'inférence à leurs propres clients professionnels.

Ma position tient en deux phrases. Pour l'immense majorité de ces entreprises, l'impact juridique direct sera faible. L'impact contractuel, lui, arrive dès le premier trimestre 2027, et le pire scénario n'est pas l'interdiction : c'est de découvrir le sujet le jour où un fournisseur gèle votre compte.

## 331 voix contre zéro, et un président qui ne signe pas

Le texte s'appelle l'Export Controls Modernization Act of 2026 (ECMA), référencé S.6088. Le Sénat l'a adopté par consentement unanime le 20 décembre, jour législatif du 19 [2][9]. La Chambre des représentants a suivi le 21, par 331 voix contre 0 [9]. À Washington, un tel score ne passe pas inaperçu.

Puis vient le feuilleton. Le 24 décembre, Donald Trump annonce qu'il signera [15]. Le 27, il se ravise : « I will allow this misguided Legislation to move forward, but will not sign it » [5]. Motif avancé : le texte serait « not necessary, and does serious damage to our relationship with China » [4].

Ce refus ne bloque rien. Un texte que le président ne signe pas et ne frappe pas de veto dans les dix jours, dimanches exclus, devient loi [4]. Les décomptes de la presse situent la bascule au 1er janvier 2027 [6][14]. Un calcul alternatif, présenté par son auteur comme une inférence, pointe le 2 [13]. Résumons sans extrapoler : adoptée par le Congrès, elle deviendra loi sans signature, avec une entrée en vigueur attendue début janvier 2027. Un veto formel reste théoriquement possible jusqu'au terme du délai [13], et les sources divergent sur ce risque [5][13].

Côté chinois, le ministère du Commerce a brandi la menace de contre-mesures les 22 et 25 décembre [15], et les valeurs asiatiques des semi-conducteurs ont reculé le 28 [6]. Je laisse la géopolitique à d'autres. Ce qui m'intéresse, c'est ce que voit l'acheteur depuis son service achats.

## Trois horloges, une seule question

Pendant des décennies, le contrôle export a fonctionné comme une douane. On inspectait la caisse au port, on vérifiait l'adresse du destinataire, on tamponnait. Le calcul, lui, ne passe pas la douane. Un processeur graphique (GPU) installé à Francfort peut servir un client à l'autre bout du monde sans qu'un seul carton ne bouge.

Washington en tire la conséquence. Pour filer l'image : l'État américain ne se contente plus de contrôler qui achète la voiture. Il demande désormais au loueur de vérifier qui prend le volant, et pour le compte de qui il conduit. Le loueur, ici, c'est votre cloud. Et le permis qu'on va vous demander de présenter, c'est votre table de capitalisation.

Le piège, c'est que ce contrôle avance sur trois horloges distinctes. Beaucoup de commentaires les mélangent. Les séparer, c'est déjà la moitié du travail.

```mermaid
flowchart TB
    subgraph R["Horloge 1 : règle BIS, déjà en vigueur"]
        R1["19 nov. 2026<br/>Entrée en vigueur, seuil 12M TPP"] --> R2["19 janv. 2027<br/>Fin des commentaires"]
        R2 --> R3["17 févr. 2027<br/>Licence des data centers<br/>servant déjà des sociétés D:5 ou Macao"]
    end
    subgraph L["Horloge 2 : loi S.6088, dès l'entrée en vigueur"]
        L1["Début janv. 2027 (attendu)<br/>Licences inscrites dans la loi,<br/>amendes relevées"]
    end
    subgraph F["Horloge 3 : règlements commandés par la loi"]
        F1["Vers le 2 mars 2027<br/>Règlement accès distant (60 j)"] --> F2["Fin sept. 2027<br/>Projet sécurité des puces (270 j)"]
        F2 --> F3["Début 2028<br/>Mécanisme de sécurité obligatoire (1 an)"]
    end
    L1 -.->|"déclenche"| F1
```
*Les trois calendriers à ne pas confondre. Les dates de l'horloge 3 sont indicatives, calculées pour une entrée en vigueur au 1er janvier 2027.*

### Horloge 1 : la règle du Commerce, qui tourne déjà

La première horloge n'a rien à voir avec le vote de décembre. C'est une règle intérimaire du Bureau of Industry and Security (BIS), le service du département du Commerce chargé du contrôle des exportations, en vigueur depuis le 19 novembre 2026 [3][10]. Son titre ne laisse pas de place au doute : « Addressing Remote Access to Advanced Semiconductors ».

Son principe tient en une phrase. Un fournisseur qui livre des puces avancées à un data center, « to or within any destination worldwide », doit obtenir une licence s'il sait que ce site sert beaucoup de calcul à certaines sociétés [3]. Lesquelles ? Celles dont le siège, ou celui de la maison mère ultime, se trouve à Macao ou dans un pays du groupe dit D:5, la liste américaine des pays sous embargo sur les armes, où figure la Chine.

« Beaucoup », c'est plus de 12 millions de TPP agrégés [3]. Le TPP (Total Processing Performance) est la métrique américaine qui combine débit de calcul et précision des opérations. Le seuil s'apprécie sur un site ou sur des « linked data centers », liens numériques compris.

Un ordre de grandeur, et c'est mon calcul, pas celui du BIS. Nvidia annonce pour le H100 SXM 3 958 téraflops en précision 8 bits « with sparsity » [17], soit environ 1 979 en calcul dense. Avec la formule rappelée par Paul Weiss [7], cela donne près de 15 800 TPP par carte. Douze millions de TPP, c'est donc environ 750 H100. Attention : ce seuil porte sur le calcul que le data center fournit aux sociétés visées, pas sur votre consommation. Et son mode de mesure, par client ou cumulé, contracté ou réel, n'est pas défini [7].

Le mécanisme le plus structurant se cache dans une note, la note 3 [3]. Le data center étranger y est censé conduire une diligence sur ses clients : qui les possède ou les contrôle, directement ou indirectement. S'il refuse de fournir l'information, ou ne le peut pas, c'est un « red flag ». Le fournisseur de puces est alors présumé savoir, sauf à lever le doute avant la transaction. Traduction opérationnelle : le silence d'un client ne protège plus le fournisseur.

Le préambule va plus loin, et c'est le passage que je recommande à tout revendeur d'inférence de lire deux fois. Il vise aussi le client qui n'a, lui, aucun lien avec un pays D:5, mais qui entraîne, aide à entraîner ou fournit des modèles à une société liée à ce groupe [3]. L'exception prévue pour les « systèmes de recommandation commerciaux » exclut expressément tout système génératif [3]. Votre assistant conversationnel n'en bénéficie pas.

Côté calendrier, les data centers qui servent déjà ces sociétés doivent obtenir leur licence sous 90 jours, soit le 17 février 2027 [3][7][8]. Les commentaires publics restent ouverts jusqu'au 19 janvier 2027 [3]. Et un fournisseur qui livre sans licence doit prévenir le destinataire de deux choses [3]. Si le matériel sert ensuite à fournir plus de 12 millions de TPP à ces sociétés, une autorisation du BIS sera nécessaire. Et le destinataire devra suivre le guide de vérification client de l'agence, dit guide KYC (know your customer). C'est vraisemblablement par ce canal que la diligence descendra jusqu'à vos contrats.

Point rassurant : la licence de destination que la règle crée pour l'Indonésie, la Malaisie, Singapour, la Thaïlande et le Brésil ne vise aucun pays de l'Union européenne [3].

### Horloge 2 : la loi, dès son entrée en vigueur

La deuxième horloge démarre début janvier, si le calendrier se confirme. Ce qui s'applique immédiatement concerne le matériel, pas encore l'accès distant.

Le cœur du texte : une licence devient obligatoire pour exporter, réexporter ou transférer à l'intérieur d'un pays une puce dite « covered » ou « restricted » vers une entité située dans un « country of concern », y ayant son siège, ou dont la maison mère ultime y a le sien [1]. Aucune licence générale n'est possible. La filiale européenne d'un tel groupe est donc dans le champ. Ce n'est pas entièrement nouveau : les règles d'exportation américaines (EAR, article 744.23) exigent déjà une licence pour les puces avancées destinées à une entité dont la maison mère ultime est dans un pays du groupe D:5 ou à Macao, où qu'elle soit installée [3]. La loi inscrit ce principe dans un texte législatif, avec ses propres catégories de puces et un périmètre étendu. Les pays visés sont ceux du groupe D:5 à la date d'entrée en vigueur, les pays sous embargo sur les armes, Hong Kong et Macao [1].

Les deux catégories de puces se distinguent par leur puissance. Une puce « covered » relève des classifications américaines les plus sensibles (3A090 et 4A090) ou atteint des seuils, dont 4 800 TPP [1]. Les produits qui ne sont ni conçus ni commercialisés pour le data center en sont exclus, tout comme les processeurs centraux qui ne sont pas des GPU. Si mon calcul tient, un H100 franchit largement la barre.

Une puce « restricted » atteint au moins 21 000 TPP ou 6 500 Go/s de bande passante mémoire [1]. Là, le refus est obligatoire si l'entité est située dans un pays préoccupant, ou si elle ou sa mère figure sur la liste dite 1260H (les entreprises liées à l'armée chinoise recensées par le Pentagone). Sinon, la licence est présumée refusée dès que le siège ou la mère se trouve dans un pays préoccupant. Cette présomption vaut aussi pour les puces simplement covered livrées à une telle entité hors de ces pays [1].

Le texte muscle aussi les sanctions. Le plafond des amendes civiles passe de 300 000 à 1 200 000 USD par violation, et le multiple de la valeur de la transaction de deux à quatre, pour les faits commis à compter de l'entrée en vigueur [1][9]. La prescription monte à dix ans [1][9]. Les seuils techniques, eux, sont gelés : ils ne pourront être modifiés qu'au bout de 18 mois [1].

Un contresens circule déjà, et je préfère le corriger tout de suite. La loi mentionne bien des « rigorous know your customer procedures ». Mais il ne s'agit pas d'un KYC général imposé aux clouds. C'est une certification exigée dans les demandes de licence pour exporter des puces couvertes vers une entité liée à un pays préoccupant [1]. La pression KYC qui pèse aujourd'hui sur les data centers vient de la règle BIS, pas de la loi.

![Trois horloges réglementaires reliées à des serveurs](https://storage.googleapis.com/wifirst-tech-blog.firebasestorage.app/images/controle-export-cloud-qui-vous-possede-inline-1.png)
*Une horloge tourne déjà, deux autres attendent : la règle BIS s'applique depuis novembre, la loi et ses règlements suivront.*

### Horloge 3 : les règlements que la loi commande

La troisième horloge est la plus floue, parce qu'elle mesure des textes qui n'existent pas encore. La loi ordonne de les écrire, avec des délais [1].

Le premier, et le plus attendu, est un règlement final sur l'accès distant, à publier sous 60 jours, donc vers le 2 mars 2027 [1]. Il devra soumettre à licence l'accès à une puce covered ou restricted « subject to the jurisdiction of the United States » par, au minimum, les personnes situées dans un pays préoccupant, ou dont le siège ou la mère ultime s'y trouve. L'accès inclut explicitement l'accès réseau, « such as through the internet or a cloud computing service ». Le seuil de calcul agrégé ? La loi n'en fixe aucun : il reviendra au sous-secrétaire au Commerce qui dirige le BIS de le déterminer. Et la mention « au minimum » lui laisse la latitude d'élargir le périmètre.

Le détail qui change tout tient en un adjectif. La règle BIS se déclenche quand le fournisseur « sait », au sens large des EAR, qui englobe la forte probabilité et l'aveuglement volontaire. La loi vise un accès « purposeful, knowing, reckless, or negligent » [1], et ce standard de négligence est plus sévère que celui de la connaissance [12]. Dit autrement : sous la règle actuelle, on vous reproche ce que vous saviez ou ne pouviez raisonnablement ignorer. Sous la loi, on pourra vous reprocher ce que vous auriez dû chercher à savoir. La diligence attendue n'est pas définie, et le texte ne précise pas qui devra demander la licence, du fournisseur ou de l'utilisateur [1].

Suivent un rapport sur les mécanismes de sécurité des puces sous 210 jours (fin juillet 2027) et un projet de règlement « chip security » sous 270 jours (fin septembre 2027) [1]. Sous un an, soit début 2028, viendront un règlement intérimaire final et l'obligation effective de mécanisme de sécurité. Une « American AI Victory Strategy » doit aussi être remise au Congrès sous 180 jours. Ces échéances sont indicatives : je les calcule pour une entrée en vigueur au 1er janvier, à décaler d'un jour si c'est le 2.

## Suis-je concerné ? Trois profils, trois expositions

Ramenons tout cela au terrain. J'y vois trois profils, du plus tranquille au plus exposé.

```mermaid
flowchart TD
    A["J'achète ou je revends de l'inférence"] --> B{"Mon groupe ou ma mère ultime<br/>a-t-il son siège dans un pays préoccupant ?"}
    B -->|"Oui"| C["Avis juridique maintenant :<br/>licence sur le matériel,<br/>accès distant sous condition"]
    B -->|"Non"| D{"Je fournis des modèles à des clients<br/>liés à D:5 ou Macao ?"}
    D -->|"Oui, ou je ne sais pas"| E["KYC clients + question écrite<br/>au fournisseur (seuil 12M TPP)"]
    D -->|"Non"| F["Attester son actionnariat,<br/>relire les clauses"]
```
*Un arbre de décision volontairement simplifié : il oriente la conversation, il ne remplace pas un avis juridique.*

**L'entreprise européenne sans attache dans un pays préoccupant.** Le groupe hôtelier, l'enseigne de distribution, le gestionnaire de résidences étudiantes, l'entreprise de services. Ni la règle BIS ni les licences de la loi ne les visent directement. L'échéance du 17 février est celle de leur fournisseur, pas la leur. Ce qu'ils verront, c'est de la paperasse : déclaration d'actionnariat, certification d'usage final, clauses d'audit, clauses de suspension. Mon analyse : pour eux, le vrai risque n'est pas juridique, il est opérationnel. Un fournisseur qui redoute le « red flag » préférera suspendre un dossier incomplet plutôt que d'en porter la présomption.

**La filiale européenne d'un groupe dont le siège est dans un pays préoccupant.** Ici, le sujet est déjà ouvert : se faire livrer des GPU avancés à Lyon exige d'ores et déjà une licence au titre des EAR, qui regardent la maison mère ultime, pas l'adresse [3]. La loi inscrit cette exigence dans un texte législatif, sans licence générale possible, avec une présomption de refus pour les puces covered comme restricted, et un refus pur et simple pour les puces restricted si le groupe figure sur la liste 1260H [1]. Côté accès distant, la règle BIS soumet déjà à licence les livraisons de puces aux data centers qui fournissent plus de 12 millions de TPP à ces sociétés [3]. Le régime propre à la loi, lui, attend son règlement.

Pour ce profil, l'avis juridique, c'est maintenant, pas en mars. D'autant que le BIS lit sa règle de 2023 sur les sièges sociaux (article 744.23 de son règlement) comme couvrant déjà certains usages distants, et invite à l'auto-déclaration [3][7]. L'exposition peut donc aussi concerner le passé.

**L'opérateur qui revend de l'inférence.** C'est le cas que je trouve le plus sous-estimé. Prenez un opérateur qui intègre un assistant conversationnel ou un module d'analytique bâti sur un modèle tiers, et le revend à ses clients professionnels. Parmi eux peuvent figurer des filiales européennes de groupes dont le siège est dans un pays préoccupant. Personne ne peut l'exclure a priori sans avoir regardé.

Or le préambule de la règle BIS vise précisément le client sans lien D:5 qui fournit des modèles à une société liée au groupe D:5 [3]. Pour le cabinet Paul Weiss, l'inférence générative et les API facturées au token paraissent dans le champ, sans certitude [7]. Jusqu'où remonte la chaîne « pour une société D:5 » reste une question ouverte [7].

Le flou s'étend aux définitions. Le terme « data center » n'est pas défini, et les revendeurs figurent parmi les cas ambigus [7]. Kirkland lit qu'un hébergeur « facility-only », qui ne détient ni n'alloue les puces, n'est pas visé [8]. Aucun seuil de participation au capital n'encadre la diligence, et « headquartered in » n'est pas défini [7].

Ma lecture : l'opérateur devient un maillon de la chaîne de diligence. Son fournisseur lui demandera, selon toute vraisemblance, pour qui il calcule. S'il ne sait pas répondre, c'est son propre dossier qui deviendra le signal d'alerte.

![Chaîne d'actionnariat examinée à la loupe](https://storage.googleapis.com/wifirst-tech-blog.firebasestorage.app/images/controle-export-cloud-qui-vous-possede-inline-2.png)
*La question qui remonte la chaîne : qui contrôle, au bout du compte, celui qui consomme le calcul ?*

## Héberger en Europe ne vous sort pas du champ

« Nous sommes hébergés à Paris, chez un cloud européen : pas concernés. » J'entends déjà la phrase en comité de direction. Elle est fausse, et c'est probablement le contresens le plus coûteux de ce dossier.

La règle BIS vise les data centers « to or within any destination worldwide » [3]. Le futur régime d'accès distant de la loi porte sur les puces « subject to the jurisdiction of the United States » [1]. Autrement dit, la juridiction suit le matériel, pas l'adresse. Un GPU soumis aux EAR (Export Administration Regulations, le règlement américain des exportations) le reste dans une salle serveurs lyonnaise.

La loi ajoute une couche, plus lointaine. Tout produit couvert exporté vers un pays étranger, ou transféré à l'intérieur de celui-ci, Union européenne comprise, devra porter un mécanisme permettant de vérifier qu'il n'a pas été détourné vers une « destination of concern » [1]. Les produits situés aux États-Unis en sont exemptés. Le texte cite des exemples : audits ou inventaires périodiques sur site, attestations d'entités à siège américain, vérification de localisation par « ping » vers un serveur de référence, ou d'autres mécanismes [1].

Restons précis, car c'est là que les résumés dérapent. Ce sont des exemples, pas des choix arrêtés. Rien ne sera obligatoire avant le règlement à un an, précédé d'un projet à 270 jours [1]. L'attestation de « continuous and sufficiently secure control, operation, repair, disposal » n'est qu'une option parmi d'autres, ouverte aux entités à siège américain et à leurs filiales [1]. Le texte ne commande ni coupe-circuit à distance ni géorepérage : il précise seulement que rien n'oblige le sous-secrétaire à les exiger, ce qui n'est pas une interdiction [1]. Le sort des parcs déjà installés n'est pas clairement traité. Je ne spéculerai pas.

Deux points méritent l'attention d'un Européen. Le sous-secrétaire pourra tenir un registre de la localisation et de l'utilisateur final de chaque produit, et exiger des informations des personnes impliquées dans la chaîne, jusqu'à celles chargées de la sécurité physique du matériel [1]. Le projet de règlement devra aussi s'accompagner d'indications sur son application dans les pays dotés de lois de localisation ou de protection des données [1]. Le Congrès a donc lui-même anticipé la collision avec le RGPD. Il ne l'a pas résolue.

![Vérification de localisation d'une carte GPU](https://storage.googleapis.com/wifirst-tech-blog.firebasestorage.app/images/controle-export-cloud-qui-vous-possede-inline-3.png)
*Vérifier qu'une puce n'a pas quitté son site : la loi cite la vérification de localisation parmi d'autres mécanismes possibles, sans en imposer aucun à ce stade.*

Mon analyse, et elle n'engage que moi. Parmi les exemples cités, la voie de l'attestation est réservée aux entités à siège américain et à leurs filiales. Si le BIS en fait la voie la plus simple, un hyperscaler américain pourra attester pour son propre compte, quand un cloud européen devra passer par l'audit sur site ou la vérification de localisation. À matériel identique, le cloud souverain porterait alors une charge de conformité plus lourde. C'est un « si », pas un fait. Et je n'ai trouvé aucune réaction publique de la Commission européenne ni d'un cloud européen sur l'accès distant, au terme d'une recherche que je reconnais limitée.

Le 12 décembre, j'écrivais ici que [la propriété de votre inférence sur Vera Rubin venait avec les conditions du fabricant](https://wifirst-tech-blog.web.app/post?slug=nvidia-vera-rubin-propriete-inference-sous-conditions). Cette fois, la condition est posée par l'État. Et rien ne dit que la seconde se satisfera des outils de la première.

## Ce que je ferais cette semaine

Pas de panique, pas d'attentisme non plus. Cinq actions, dans cet ordre.

1. **Cartographier l'actionnariat jusqu'à la mère ultime.** Le sien d'abord, celui de ses clients ensuite si l'on revend de l'inférence. Faute de seuil de participation et de définition de « headquartered in » [7], documentez large plutôt que d'attendre une définition.

2. **Écrire au fournisseur.** Quatre questions, par écrit. Quelles puces font tourner mes charges, et sous quelle juridiction ? Servez-vous des sociétés liées au groupe D:5 ou à Macao au-delà du seuil de 12 millions de TPP ? Avez-vous une demande de licence à déposer avant le 17 février 2027 ? La qualité de la réponse vous dira combien de temps votre fournisseur a réellement passé sur le sujet.

3. **Relire les contrats.** King & Spalding recommande d'y prévoir certification d'usage final, droits d'audit, partage d'information et résiliation en cas d'usage non conforme [11]. J'y ajouterais la suspension. Attendez-vous à voir ces clauses arriver côté fournisseur. Côté acheteur, exigez en miroir un préavis avant suspension et une réversibilité réelle.

4. **Prévoir une porte de sortie.** Un second fournisseur, ou un modèle open-weight (aux poids publiés) auto-hébergeable, pour les charges critiques. Sans illusion : auto-héberger sur des GPU soumis aux EAR ne vous sort pas de la juridiction américaine. On achète de la continuité de service, pas de l'immunité.

5. **Mettre trois dates au calendrier.** Le 19 janvier, fin des commentaires sur la règle BIS (dossier BIS-2026-0628) [3]. Le 17 février, échéance des licences pour les data centers déjà concernés [3]. Début mars, le règlement d'accès distant prévu par la loi, si le BIS tient son délai.

## Le calcul a changé de nature

Je ne crois pas à la panique. Pour l'hôtel, l'enseigne ou la résidence étudiante sans lien avec un pays préoccupant, ce texte ne changera presque rien sur le fond. Je crois en revanche à l'effet de cascade contractuelle. La diligence ne vous arrivera pas par le Federal Register. Elle arrivera par le formulaire de votre fournisseur, qui voudra se protéger d'une présomption de connaissance aujourd'hui, et d'un standard de négligence demain.

L'incertitude reste réelle. Le BIS doit réconcilier en 60 jours le standard de la loi et celui de sa règle, leurs périmètres, et décider s'il garde ou non le seuil de 12 millions de TPP [12]. Rien ne garantit qu'il tiendra le délai. C'est précisément pour cela qu'il faut préparer son dossier maintenant. Quand les règles bougent, celui qui a déjà sa cartographie d'actionnariat négocie. Celui qui ne l'a pas subit.

Pour un opérateur, la question de 2027 ne sera pas seulement combien coûte un million de tokens. Ce sera : qui êtes-vous, et pour qui calculez-vous ?

Le calcul avait un prix et une latence. Il a désormais une nationalité et un actionnariat.

_Vues personnelles, pas position Wifirst._

## Sources

1. Texte enrôlé S.6088, Export Controls Modernization Act of 2026 (GovInfo) : https://www.govinfo.gov/content/pkg/BILLS-119s6088enr/html/BILLS-119s6088enr.htm
2. S.6088, version adoptée par le Sénat, 20 décembre 2026, jour législatif du 19 (GovInfo) : https://www.govinfo.gov/content/pkg/BILLS-119s6088cps/xhtml/BILLS-119s6088cps.html
3. Federal Register 2026-23529, « Addressing Remote Access to Advanced Semiconductors », BIS, 19 novembre 2026 : https://www.govinfo.gov/content/pkg/FR-2026-11-19/html/2026-23529.htm
4. CNBC, 27 décembre 2026 : https://www.cnbc.com/2026/12/27/trump-chip-export-control-bill.html
5. Fox Business, 27 décembre 2026 : https://www.foxbusiness.com/politics/trump-says-he-wont-sign-ai-chip-export-bill-cites-damage-farmers-china-ties
6. Yahoo Finance, 28 décembre 2026 : https://finance.yahoo.com/technology/articles/asian-chip-stocks-slide-trump-094832999.html
7. Paul, Weiss, « From Chip to Compute », 23 novembre 2026 : https://www.paulweiss.com/media/zzlm3ine/from_chip_to_compute_bis_issues_remote_access_rule_for_overseas_data_centers_and_signals_potential_existing_exposure.pdf
8. Kirkland & Ellis, « BIS Closes the Remote Access Gap », novembre 2026 : https://www.kirkland.com/publications/kirkland-alert/2026/11/bis-closes-the-remote-access-gap
9. Baker McKenzie, décembre 2026 : https://sanctionsnews.bakermckenzie.com/the-export-controls-modernization-act-passes-congress-tighter-ai-chip-controls-chip-security-requirements-and-more/
10. Arnold & Porter, décembre 2026 : https://www.arnoldporter.com/en/perspectives/advisories/2026/12/bis-interim-final-rule-restricts-remote-access-to-advanced-semiconductors
11. King & Spalding, novembre 2026 : https://www.kslaw.com/insights/articles/bis-issues-interim-final-rule-addressing-remote-access-to-american-super-intelligence-technology
12. Legal 500, décembre 2026 : https://www.legal500.com/intelligence/global/government-public-sector/congress-codifies-ai-chip-export-controls-what-the-export-controls-modernization-act-of-2026-means-for-chip-exporters-data-centers-and-their-customers
13. Corp-Intl, 28 décembre 2026 : https://corp-intl.com/news/trump-chip-law-without-signature-effective-date
14. TechTarget, 21 décembre 2026 : https://www.techtarget.com/news/senate-passes-sweeping-expansion-of-ai-chip-export-controls/886481/
15. Al Jazeera / Reuters, 25 décembre 2026 : https://www.aljazeera.com/economy/2026/12/25/supply-chain-chaos-china-warns-us-against-signing-export-bill
16. FuturePrep, 18 novembre 2026 : https://futureprep.eu/news/us-remote-access-rule-cloud/
17. NVIDIA, fiche produit H100 : https://www.nvidia.com/en-us/data-center/h100/
