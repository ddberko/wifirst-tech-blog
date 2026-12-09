## Un hôtel, un samedi soir, quatre gardiens pour la même porte

Un samedi soir de décembre, dans un hôtel de 200 chambres. Sur le même réseau circulent les smartphones des clients, les terminaux de paiement du bar, les caméras du parking, les tablettes du room service et le poste de la réception. Chacun de ces flux doit rester étanche aux autres. Dans beaucoup d'établissements, cette étanchéité se décide à quatre endroits distincts : dans la borne Wi-Fi au plafond, dans le switch du local technique, dans le boîtier pare-feu du site et, de plus en plus souvent, dans un service de sécurité hébergé dans le cloud.

Multipliez par quelques centaines d'hôtels, de magasins ou de résidences étudiantes. Vous obtenez le quotidien de tout opérateur qui exploite des réseaux multisites pour ses clients, et celui de toute DSI qui pilote un parc d'agences.

Le 8 décembre, le cabinet Dell'Oro Group a publié ses chiffres du troisième trimestre : le marché mondial de la sécurité réseau atteint 8,4 milliards de dollars, en hausse de 19 % sur un an. Le montant impressionne. Il n'est pourtant pas le plus intéressant. Le vrai message tient en une idée défendue par l'analyste du cabinet : la prochaine frontière n'est plus d'ajouter des points de contrôle, mais de les faire travailler ensemble.

Traduction pour un acheteur : le marché a recruté beaucoup de gardiens. Il lui manque une liste d'invités commune. C'est ce critère, bien plus que la fiche technique du prochain boîtier, qui devrait structurer vos prochains appels d'offres.

## Ce que Dell'Oro mesure vraiment

Une précaution d'abord, parce qu'elle conditionne tout le reste. Le rapport trimestriel de Dell'Oro est payant et je n'y ai pas eu accès. La page du communiqué sur le site du cabinet n'affiche que son titre et sa date. Les chiffres qui suivent viennent donc du communiqué tel que relayé par PR Newswire, par Communications Today et, pour la microsegmentation, par FinExus : trois reprises qui concordent. C'est solide pour un ordre de grandeur. Ce n'est pas une lecture de première main.

Le périmètre, ensuite. Dell'Oro range sous l'étiquette sécurité réseau six familles de produits : pare-feux, microsegmentation, sécurité d'accès délivrée depuis le cloud, passerelles web traditionnelles en boîtier, pare-feux applicatifs web et contrôleurs de distribution d'applications. Le cabinet les découpe aussi par forme : équipement physique, machine virtuelle, service en ligne. Ce dernier découpage compte, on va le voir.

Les lignes de croissance racontent une histoire cohérente :

- **Les pare-feux restent la colonne vertébrale.** Leur revenu progresse de 19 % sur un an, et ils apportent à eux seuls près de la moitié du revenu supplémentaire du marché sur le trimestre.
- **Le pare-feu sort de sa boîte.** Les versions virtuelles bondissent de 31 % sur un an, selon les relais du communiqué.
- **La microsegmentation entre dans le suivi trimestriel.** Le principe : découper l'intérieur d'un réseau en zones minuscules, souvent serveur par serveur, pour qu'une machine compromise ne puisse pas contaminer ses voisines. Dell'Oro l'estime à environ 1,5 milliard de dollars en rythme annualisé, en hausse de 21 %, et cite Illumio et Akamai comme principaux contributeurs à cette croissance.
- **La sécurité livrée en service progresse de 17 %.** Le SSE (Security Service Edge) désigne la sécurité d'accès fournie comme un service cloud : filtrage web, accès applicatif contrôlé, protection des données. Les services d'accès de base restent le premier moteur. Dell'Oro voit dans la sécurité des données et les contrôles liés à l'IA des leviers pour vendre davantage que l'abonnement par utilisateur.

Ce chiffre ne tombe pas du ciel. Au trimestre précédent, Dell'Oro situait déjà le marché autour de 8 milliards de dollars, en hausse de 18 %. La croissance des pare-feux avait alors doublé, passant de 9 % au premier trimestre à 18 % au deuxième. Le cabinet décrivait un cycle de modernisation ciblé : fins de vie, montées en capacité, modernisation des agences, application virtuelle des règles. Pas un remplacement généralisé du parc. Gardez cette nuance en tête, elle reviendra.

Deux autres signaux complètent le tableau. Le premier est industriel. Selon Dell'Oro, tel que rapporté par Communications Today, 83 % du revenu pare-feu provient désormais de produits capables de fonctionner en pare-feu maillé hybride (HMFW, pour Hybrid Mesh Firewall). Comprendre : une même famille de pare-feux déclinée en boîtier, en machine virtuelle et en service cloud, sous une gestion commune. Nous avons discuté en septembre [la lecture qu'en fait Gartner dans son Magic Quadrant](https://wifirst-tech-blog.web.app/post?slug=magic-quadrant-hybrid-mesh-firewall-2026-politique) ; on ne la rejoue pas ici.

Le second signal est le plus important. Mauricio Sanchez, directeur senior chargé de la sécurité et des réseaux d'entreprise chez Dell'Oro, porte le message central du communiqué, que je reformule : l'enjeu n'est plus d'ajouter des points d'application, mais de les faire fonctionner de concert. Un point d'application, c'est l'endroit où une règle est réellement exécutée, où un flux est autorisé, bloqué ou isolé. Le communiqué rattache ce mouvement à deux forces : l'adoption de l'IA et les exigences de la cryptographie post-quantique, qui poussent la sécurité hors du périmètre réseau traditionnel.

Ce que le communiqué ne dit pas mérite autant d'attention. Il ne fournit, dans les versions que j'ai pu lire, aucune part de marché par fournisseur : je n'en citerai donc aucune. Et il ne contient aucune donnée sur le Wi-Fi ou sur les bornes. Tout ce qui suit sur la couche radio relève de mon analyse d'auteur, pas des chiffres de Dell'Oro.

![Un plan de politique unique au-dessus de quatre points d'application](https://storage.googleapis.com/wifirst-tech-blog.firebasestorage.app/images/dell-oro-securite-reseau-3t-2026-plan-de-controle-inline-1.png)
*Plusieurs points d'application, une seule couche de politique au-dessus : la coordination que Dell'Oro désigne comme prochaine étape.*

## Quatre vigiles, quatre listes d'invités

Revenons à l'hôtel. Imaginez que la direction embauche un portier à l'entrée, un réceptionniste au comptoir, un agent au parking et un vigile devant la salle de séminaire. Quatre professionnels compétents. Mais chacun reçoit sa propre liste d'invités, imprimée à une date différente et tenue à jour par un service différent. Le jour où un prestataire est radié, trois listes sur quatre sont corrigées. La quatrième le laisse passer.

Personne n'a commis de faute. C'est l'organisation qui fuit.

Voilà, en creux, ce que décrit le chiffre de Dell'Oro. Pare-feu physique, pare-feu virtuel, microsegmentation, SSE : chaque ligne de croissance est un vigile de plus. Le point d'application, c'est le vigile. Le plan de contrôle, c'est la liste d'invités et le service qui la tient à jour. Le marché mesure très bien le recrutement des vigiles. Il ne dit rien de la qualité de la liste.

Je le répète pour être net : la grille qui suit est un jugement d'auteur, pas une donnée du rapport. Sur un site type d'hôtellerie, de commerce ou de résidence, je vois cinq endroits où une règle peut s'exécuter.

**La borne Wi-Fi.** C'est le point le plus proche de l'utilisateur, et celui qui existe en plus grand nombre. Elle peut appliquer une règle dès la radio : reconnaître l'appareil et le réseau Wi-Fi sur lequel il se connecte (le SSID), isoler les clients entre eux, poser une étiquette de groupe ou un VLAN (réseau local virtuel) dès le premier paquet. Sa limite est physique. Une borne n'a ni la puissance de calcul ni la mémoire pour inspecter le trafic en profondeur, et ses fonctions de sécurité dépendent entièrement de son fabricant.

**Le switch d'accès.** Il porte l'authentification 802.1X (l'appareil prouve son identité avant d'obtenir un port), le chiffrement MACsec du lien câblé et les listes de contrôle d'accès (ACL). C'est le bon endroit pour les terminaux de paiement, les caméras et les objets connectés filaires, qui ne passent jamais par la radio. Sa faiblesse du moment est économique, on y reviendra.

**Le service cloud de type SASE.** Le SASE (Secure Access Service Edge) marie le SD-WAN, qui orchestre les liens Internet du site, et le SSE évoqué plus haut. Il offre une politique d'accès web et applicative unique, sans matériel de sécurité dédié sur chaque site. En contrepartie, il dépend de la qualité du lien et du passage du trafic chez le fournisseur. Que se passe-t-il quand le lien tombe ? La question mérite une réponse écrite.

**Le boîtier central de site.** C'est le pare-feu classique, aujourd'hui souvent de la famille HMFW. Il fait ce que la borne ne sait pas faire : inspection profonde, filtrage entre VLAN, journalisation exigée par la conformité. En revanche, il coûte du matériel, de la maintenance et des mises à jour, site par site.

**La microsegmentation des charges de travail.** Pour un opérateur, elle vit surtout dans son propre data center ou son cloud : portail d'authentification des invités, serveurs RADIUS (qui valident les identifiants des utilisateurs), plateforme de supervision. Elle protège le cœur du service plus que le site lui-même.

```mermaid
flowchart TD
  Q{"Quel flux faut-il contrôler ?"}
  Q -->|"Isolation entre clients, réseau Wi-Fi, étiquette de groupe"| AP["Borne Wi-Fi"]
  Q -->|"Appareil filaire : paiement, caméra, objet connecté"| SW["Switch d'accès"]
  Q -->|"Accès web et applications SaaS"| SS["Service cloud SASE / SSE"]
  Q -->|"Inter-VLAN, inspection profonde, conformité"| FW["Boîtier central de site"]
  AP --> G["Garde-fou commun : une politique, un audit multisite"]
  SW --> G
  SS --> G
  FW --> G
  style Q fill:#2b3a42,stroke:#00a8cc,stroke-width:2px,color:#fff
  style G fill:#2a503a,stroke:#33cc33,stroke-width:2px,color:#fff
```
*Où poser la règle : une grille de décision d'auteur, pas une donnée Dell'Oro. Quel que soit le point d'application, tout remonte au même garde-fou.*

Le schéma est simple. Ce qui compte, c'est sa dernière boîte.

Les fabricants ont bien compris que la borne devient un point d'application à part entière. Cisco, par exemple, présente désormais le sans-fil comme la prochaine frontière de la sécurité. Le constructeur annonce une microsegmentation par étiquettes de groupe de sécurité appliquée directement sur la borne, et un MACsec automatique entre la borne et le switch. Ce chiffrement s'appuie sur des certificats et suivrait la borne quand elle change de port. Ce sont des affirmations commerciales, assorties de prérequis précis : la version IOS XE 26.2.1 et des switches de la gamme C9350.

Ce détail n'en est pas un. Une fonction de sécurité qui n'existe que lorsque toute la chaîne vient du même fabricant, à la bonne version logicielle, est un point d'application de plus. C'est aussi un levier de verrouillage de plus. Ce n'est pas un travers propre à Cisco : c'est la pente naturelle du secteur. Raison de plus pour exiger que la règle, elle, reste portable.

![Zones invités, staff, paiement et IoT segmentées sur un site](https://storage.googleapis.com/wifirst-tech-blog.firebasestorage.app/images/dell-oro-securite-reseau-3t-2026-plan-de-controle-inline-2.png)
*Invités, personnel, terminaux de paiement, objets connectés : sur un même site, chaque zone peut être isolée dès la borne, au switch ou au boîtier central.*

## Le piège de l'achat par couche

Le scénario est banal, et c'est ce qui le rend dangereux. Une enseigne renouvelle les pare-feux de ses magasins une année. L'année suivante, elle souscrit un service SSE pour ses équipes. Puis elle active la segmentation par groupe sur ses bornes, à l'occasion d'un renouvellement Wi-Fi. Trois projets, trois budgets, trois consoles. Chacun est réussi. L'ensemble ne l'est pas.

La règle *les terminaux de paiement ne parlent qu'à la plateforme monétique* existe désormais en trois exemplaires, dans trois syntaxes, maintenus par trois équipes. Le jour où la plateforme change d'adresse, il faut penser à trois mises à jour. On en oubliera une. C'est la dérive de politique : l'écart qui se creuse, site par site et couche par couche, entre la règle voulue et la règle réellement appliquée.

Relisez le chiffre de Dell'Oro avec cette grille. La croissance vient d'un empilement : pare-feux à +19 %, pare-feux virtuels à +31 %, microsegmentation à +21 %, SSE à +17 %. Un acheteur qui additionne ces lignes dans son budget n'achète pas mécaniquement une sécurité plus forte. Il achète plusieurs moteurs de règles, chacun avec sa console, son modèle d'objets et son calendrier de mises à jour. Le marché grossit. La surface de dérive aussi.

S'ajoute une contrainte de prix. Dell'Oro observe que le prix de vente moyen des switches campus a augmenté de 18 % au troisième trimestre, sous l'effet du renchérissement des composants lié aux pénuries tirées par l'IA. Le cabinet anticipe pour ce marché un revenu record en 2027, porté par la hausse des prix, tandis que les renouvellements motivés par la sécurité soutiennent la demande. Les bornes, elles, sortent avec des liaisons montantes plus rapides, et le 10 Gbit/s tire la croissance.

Conséquence directe : placer l'application des règles au switch coûte plus cher cette année que l'an dernier. Ce n'est pas une raison d'y renoncer. C'est une raison de le budgéter explicitement, au lieu de le découvrir au bon de commande.

La même dynamique touche le routeur d'agence. Dans ses prévisions publiées en août, Dell'Oro voit le SASE atteindre environ 24 milliards de dollars en 2030, avec une croissance annuelle moyenne de 15 %, soit plus du double de 2025. Le SD-WAN progresserait de 14 % par an. Le revenu des routeurs d'accès, lui, reculerait de 23 % par an entre 2025 et 2030, au profit de plateformes de site beaucoup plus riches en politique. Autrement dit, la boîte qui se contentait de router devient, elle aussi, un point d'application.

Faut-il tout remplacer pour autant ? Non. Un chiffre de marché dit ce que les entreprises achètent, pas ce qui convient à un parc multisite. Et Dell'Oro lui-même décrit un renouvellement ciblé, pas une vague générale. Le bon réflexe n'est pas d'arracher le parc existant. C'est de fixer dès maintenant les règles du jeu pour la prochaine échéance de contrat ou de parc.

## Ce qu'il faut écrire dans le prochain appel d'offres

La plupart des grilles de notation récompensent encore l'addition : un point par fonction cochée, un bonus pour le débit d'inspection le plus élevé. C'est précisément la logique qui produit des vigiles sans liste commune. Je propose d'inverser la pondération autour d'un principe, illustré ci-dessous, et de cinq exigences.

```mermaid
flowchart TB
  P["Plan de contrôle unique<br/>identités, groupes, règles"] -->|"API, objets de groupe portables"| A["Borne Wi-Fi<br/>isolation, étiquette de groupe"]
  P --> B["Switch d'accès<br/>802.1X, MACsec, ACL"]
  P --> C["Service cloud SASE / SSE<br/>accès applicatif, filtrage web"]
  P --> D["Boîtier central de site<br/>pare-feu HMFW, inspection profonde"]
  A --> U["Invités, personnel, objets connectés, paiement"]
  B --> U
  C --> W["Applications et web"]
  D --> W
  A -.-> R["Audit de cohérence multisite"]
  B -.-> R
  C -.-> R
  D -.-> R
  R -.->|"Écarts détectés et corrigés"| P
  style P fill:#2b3a42,stroke:#00a8cc,stroke-width:2px,color:#fff
  style R fill:#4a2b2b,stroke:#cc0000,stroke-width:2px,color:#fff
```
*Une règle écrite une fois, poussée vers quatre points d'application, et une boucle d'audit qui vérifie qu'elle s'applique partout.*

1. **Une règle écrite une fois, poussée partout.** Exigez que la politique s'exprime une seule fois, puis se déploie vers plusieurs points d'application via une API documentée et des objets de groupe portables. Le test est simple : en soutenance, demandez au candidat de créer une règle et de montrer son effet sur la borne, le switch et le service cloud, sans la ressaisir.

2. **L'interopérabilité du plan de contrôle avant le catalogue de fonctions.** Une fonction de plus vaut moins qu'un objet de groupe exportable vers un équipement tiers. Pondérez en conséquence, et annoncez-le dans le cahier des charges. Les fournisseurs optimisent ce que vous notez.

3. **La hausse du prix des switches, budgétée.** Avec un prix moyen en hausse de 18 % selon Dell'Oro, un chiffrage établi sur les tarifs de l'an dernier sera faux. Mieux vaut le savoir avant la négociation qu'après.

4. **La bonne charge au bon endroit.** Distinguez dans les spécifications ce que la borne peut porter, comme l'isolation et l'étiquetage, de ce qui exige un boîtier central, comme l'inspection profonde. Ne demandez pas l'impossible à une borne. Ne payez pas un boîtier surdimensionné dans chaque petit site si la borne et le service cloud suffisent.

5. **Une preuve de cohérence multisite.** Exigez un rapport qui compare, site par site et couche par couche, la politique attendue et la politique effectivement appliquée. Puis chiffrez ce que vous coûte aujourd'hui un audit manuel de votre parc. Ce chiffre est votre meilleur argument face au prix catalogue.

![Segments de marché empilés reliés par un fil d'intégration](https://storage.googleapis.com/wifirst-tech-blog.firebasestorage.app/images/dell-oro-securite-reseau-3t-2026-plan-de-controle-inline-3.png)
*Pare-feux, virtuel, microsegmentation, SSE : chaque segment grandit de son côté. Pour l'acheteur, la valeur est dans le fil qui les relie.*

## Ce qu'on ne sait pas encore

La prudence s'impose sur quatre points.

D'abord, la source. Tout ce qui précède repose sur des documents Dell'Oro, sur les relais d'un même communiqué et sur un blog de fabricant. Aucun autre cabinet d'analystes, aucun régulateur ne vient à ce stade confirmer ces chiffres trimestriels. Ce n'est pas une raison de les rejeter. C'est une raison de les lire comme une tendance, pas comme une vérité au point près.

Ensuite, les gagnants. Sans part de marché par fournisseur dans ce que j'ai pu lire, impossible de dire qui capte la croissance. Méfiez-vous de tout argumentaire commercial qui s'appuierait sur ce communiqué pour revendiquer un leadership.

Troisième point, le Wi-Fi. Dell'Oro ne publie ici aucune donnée sur les bornes. La place que je leur donne dans la chaîne d'application est une lecture d'exploitant, que chacun peut contester.

Enfin, les questions à poser aux fournisseurs, par écrit, avant toute signature :

- Vos objets de groupe sont-ils exportables, et vers quels équipements tiers ?
- Votre politique peut-elle être poussée vers un point d'application d'une autre marque, et par quelle API ?
- Quand le lien vers le service cloud tombe, quelle règle s'applique localement sur le site ?
- Comment prouvez-vous, à un instant donné, qu'un site applique la politique centrale ?
- Quelles versions logicielles et quelles gammes matérielles chaque fonction de sécurité exige-t-elle ?

La dernière question n'a rien de rhétorique. L'exemple Cisco le montre : une fonction annoncée peut dépendre d'une version précise du système et d'une gamme précise de switches.

## Achetez la liste, pas un vigile de plus

Le marché de la sécurité réseau va continuer à vendre des vigiles. C'est rentable, c'est mesurable, et Dell'Oro le mesure très bien. Les fournisseurs ont tout intérêt à multiplier les points d'application, puisque chacun devient une ligne de facture.

L'acheteur multisite a un intérêt exactement inverse. Il doit acheter la liste d'invités.

Ma position est nette. Au prochain renouvellement, qu'il s'agisse d'un contrat de service ou d'un parc d'équipements, le critère éliminatoire ne doit plus être le débit d'inspection du boîtier ni la longueur du catalogue. Ce doit être la capacité à exprimer une règle une seule fois, à la pousser vers la borne, le switch, le service cloud et le boîtier central, puis à prouver qu'elle s'applique partout.

Un plan de contrôle fermé coûte plus cher que n'importe quel boîtier. Il se paie à chaque site, chaque année, en heures d'audit et en dérives qu'on découvre trop tard. Dell'Oro le dit à sa manière : la prochaine frontière, c'est la coordination. Les acheteurs qui l'écriront noir sur blanc dans leur cahier des charges négocieront en position de force.

Les autres achèteront un vigile de plus.

---

_Vues personnelles, pas position Wifirst._

## Sources

1. Dell'Oro Group, via PR Newswire — communiqué sur le marché de la sécurité réseau au 3T 2026 (8,4 Md USD, +19 % sur un an), 2026-12-08 — https://www.prnewswire.com/news-releases/network-security-market-surges-19-percent-to-8-4-b-in-3q-2026--with-distributed-enforcement-the-next-frontier-according-to-delloro-group-302960079.html — même communiqué sur le site Dell'Oro (titre et date uniquement) : https://www.delloro.com/news/network-security-market-surges-19-to-8-4-b-in-3q-2026/
2. Communications Today — relais du communiqué Dell'Oro sur le marché mondial de la sécurité réseau au 3T 2026, 2026-12-09 — https://www.communicationstoday.co.in/global-network-security-market-grows-19-to-8-4b-in-q3-2026/
3. FinExus — relais boursier du communiqué (microsegmentation), 2026-12-08 — https://api.finexus.net/api/news/earnings/135063/html
4. Dell'Oro Group — croissance des pare-feux à 18 % au 2T 2026, portée par les renouvellements et la capacité, 2026-09-09 — https://www.delloro.com/newsroom/firewall-growth-doubles-to-18-percent-in-2q-2026-on-refresh-and-capacity-expansion/
5. Dell'Oro Group — prévisions SASE et SD-WAN à l'horizon 2030, 2026-08-11 — https://www.delloro.com/newsroom/stronger-sd-wan-and-sse-growth-lift-sase-forecast-to-24-b-by-2030/
6. Dell'Oro Group, via PR Newswire — hausse des prix et revenu record attendu en 2027 pour les switches campus, 2026-12-02 — https://www.prnewswire.com/news-releases/higher-prices-to-propel-campus-switch-market-to-record-revenue-in-2027-according-to-delloro-group-302954673.html
7. Cisco Blogs (Peter Lane) — le sans-fil comme frontière de la sécurité, affirmations commerciales, 2026-10-26 — https://blogs.cisco.com/networking/wireless-is-the-next-security-frontier-and-cisco-is-leading-the-way
