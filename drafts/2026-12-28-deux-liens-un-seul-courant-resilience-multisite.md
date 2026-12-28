## Trente et un jours sur la courbe, des mois sans retour

Trente et un jours. C'est la durée qu'affiche le bilan 2026 de Cloudflare Radar, l'observatoire public du trafic Internet de Cloudflare, pour la région cloud d'Amazon aux Émirats arabes unis. Le chiffre est exact. Il est aussi trompeur.

Ces 31 jours correspondent à une annotation que Radar classe en action militaire, du 31 mars au 30 avril [2]. Ce n'est pas la durée de la panne. Côté Amazon, l'incident s'ouvre le 1er mars. Le 15 septembre, le tableau de bord d'AWS (Amazon Web Services) reconnaît qu'il ne pourra pas restaurer les ressources et données hébergées exclusivement dans l'une des zones de la région [5]. Ce dernier message n'annonce aucun rétablissement.

Pourquoi un DSI qui exploite cent hôtels, un parc de résidences ou un réseau de magasins en France devrait-il s'en soucier ? Parce que le bilan Radar raconte autre chose qu'une guerre lointaine. Sur 137 pannes Internet recensées en 2026, 102 relèvent de trois tendances : le courant et les intempéries, les conflits, les coupures décidées par des gouvernements [1][2]. Aucune ne se règle en tirant un câble de plus.

Ma thèse, que Radar ne démontre pas à lui seul : un second lien opérateur achète de la diversité réseau, pas de la continuité. Tant que les deux liens partagent le même courant, des antennes au secours limité et les mêmes dépendances cloud, la résilience d'un site se prouve disjoncteur baissé et lien coupé. Pas avec un deuxième contrat.

## Un sismographe, pas un inspecteur en bâtiment

Avant de tirer quoi que ce soit de ces chiffres, il faut savoir ce que Radar compte. Pour Radar, une panne est une baisse notable de trafic, repérée de façon algorithmique par rapport à l'historique et généralement corroborée par des sources tierces [4].

Autrement dit, Radar fonctionne comme un sismographe. Il enregistre les secousses assez fortes pour faire plonger le trafic d'une région ou d'un pays. Il ne voit pas la fissure dans votre local technique, ni le switch d'étage qui a grillé dans la nuit.

Les chiffres 2026 [1][2] :

- **137 pannes**, dont 130 réparties sur 54 localisations et 7 sur des régions cloud ;
- **102** relèvent de trois tendances : réseaux électriques et événements naturels (41), coupures gouvernementales (40), conflits (21) ;
- dans les 41, **30** défaillances de réseau électrique ou de centrale (23 pays, dont 24 pannes de portée nationale) et **11** coupures de courant dues à des tempêtes, typhons, séismes ou inondations.

Un piège de lecture, au passage. La page Radar propose aussi une ventilation par cause codée, où la coupure de courant pèse 37 [2]. Ces 37 et les 30 ci-dessus ne mesurent pas la même chose. Ne les additionnez pas, ne les comparez pas.

Soyons francs sur ce que ce bilan ne dit pas. Résumer l'année en affirmant que trois pannes sur quatre ne viennent pas des réseaux, c'est mélanger des coupures volontaires et des zones de guerre, deux catégories qui pèsent peu pour un parc de sites en France. Le ratio 102/137 n'est pas la probabilité qu'une panne de site soit d'origine électrique, et rien ne permet de l'extrapoler à un parc. Quant aux 35 pannes restantes, elles ne sont pas toutes des fautes de réseau : on y trouve des coupures de câbles, des causes inconnues, des cyberattaques.

Ce qui se transpose, c'est le courant, la météo et la dépendance à une région cloud. En Europe, Radar annote une tempête au Portugal, dans les districts de Santarém et Leiria, du 28 janvier au 17 février : 21 jours [2]. En France, Radar annote le 21 octobre une panne nationale du réseau mobile d'Orange, due à la défaillance d'un équipement de cœur de réseau [2]. Sa fenêtre va de 11 h 30 à 18 h 30, heure de Paris ; Orange n'a annoncé le rétablissement que peu après 21 h [16]. C'est le type de panne qu'un second opérateur peut couvrir : la diversité réseau sert, elle ne suffit pas. La Guyane, qui a son propre code, a elle aussi une annotation, pour une coupure électrique régionale les 20 et 21 novembre.

## Deux liens, un seul courant

Un bimoteur dont les deux moteurs boivent dans le même réservoir n'est pas plus sûr qu'un monomoteur le jour où le réservoir est vide. C'est la situation de beaucoup de sites à double raccordement. La fibre d'un opérateur, le secours 4G/5G d'un autre : sur le papier, deux chemins indépendants. Dans le local technique, une seule prise.

```mermaid
flowchart LR
    P["Alimentation du site<br/>un seul tableau"] --> ONT["ONT fibre"]
    P --> CPE["Routeur / SD-WAN"]
    P --> SW["Switches PoE"]
    F["Collecte fibre"] -->|"lien 1"| ONT
    A["Antenne 4G/5G<br/>secours limité"] -->|"lien 2"| CPE
    ONT --> CPE
    CPE --> SW --> AP["Bornes et terminaux"]
    CPE --> C["Région cloud<br/>portail, authentification, supervision"]
```
*Deux liens indépendants sur le papier, mais un tableau électrique, une antenne sur batterie et une région cloud en commun.*

Suivez le courant plutôt que le paquet. Pour qu'un client du Wi-Fi d'un hôtel atteigne Internet, tout le chemin doit rester alimenté : l'ONT (le boîtier qui termine la fibre), le routeur opérateur, puis le pare-feu ou l'équipement SD-WAN (la brique qui orchestre les deux liens). Derrière viennent le switch de distribution, les switches d'étage, les bornes, parfois des serveurs locaux. Les switches d'étage alimentent eux-mêmes les bornes par le câble réseau, en PoE (Power over Ethernet).

Un seul maillon non secouru sur ce chemin, et le second lien ne sert à rien.

Le scénario de fausse sécurité le plus évident, que je décris comme une hypothèse d'architecture et non comme une statistique : un onduleur posé sous la box, qui tient le routeur et l'ONT, pendant que les switches PoE des étages s'éteignent avec le reste du bâtiment. La bascule sur le lien de secours se fait proprement. Plus personne ne peut s'y connecter.

L'autonomie, ensuite. Une étiquette constructeur ne vaut pas une mesure. Ce qui compte, c'est l'autonomie mesurée sous la charge PoE réelle, l'âge des batteries et le nom de la personne chargée de les remplacer.

Les données de l'Uptime Institute rappellent pourquoi il faut tester. Dans les datacenters et l'IT, l'électricité pèse 45 % des dernières pannes à fort impact déclarées pour 2025, contre 54 % en 2024 [10]. Parmi les causes les plus citées des pannes électriques majeures (129 répondants, trois réponses possibles) : l'onduleur (39 %), l'inverseur de source (34 %), le groupe électrogène (28 %). Le secours est lui-même une cause de panne.

Une précaution : il s'agit d'une enquête déclarative sur des datacenters. Ces taux ne se transposent pas au placard technique d'un hôtel de 80 chambres. Le principe, lui, se transpose très bien.

![INLINE 1](https://storage.googleapis.com/wifirst-tech-blog.firebasestorage.app/images/deux-liens-un-seul-courant-resilience-multisite-inline-1.png)
*Un onduleur sous la box ne sauve rien si les switches d'étage s'éteignent avec le bâtiment.*

### L'antenne de secours vit aussi sur batterie

Le second point commun est moins visible. L'antenne mobile qui porte votre lien 4G/5G fonctionne elle aussi sur batterie quand le secteur tombe. Le 28 janvier 2026, la tempête Kristin a privé plus d'un million de clients portugais d'électricité ; environ 200 000 accès fixes et 300 000 utilisateurs mobiles ont été affectés [12]. Le courant n'explique pas tout, la tempête a aussi abîmé les réseaux eux-mêmes, mais l'instabilité électrique comptait parmi les principales causes. Quand le courant tombe sur une région, il tombe aussi sur les pylônes.

Le blackout ibérique du 28 avril 2025 montre la mécanique dans la durée. Selon une analyse d'Ookla reprise par la presse, la disponibilité mobile s'est dégradée à mesure que les batteries des sites se vidaient [13]. Chez Digi au Portugal, plus de 90 % des clients sont restés sans service pendant plus de 24 heures. MEO a mieux tenu grâce à ses secours, la plupart de ses sites disposant d'au moins six heures d'autonomie selon l'opérateur. Deux réserves : je n'ai lu que la reprise presse, pas le rapport d'origine, et le chiffre de MEO est déclaratif.

Ajoutez un constat de l'Arcep (mai 2025) : le cuivre apportait sa propre alimentation par la ligne, ce que ses successeurs ne font pas, et le réseau mobile peut dépendre en partie de la fibre pour sa collecte [8]. Nous l'avons détaillé dans [notre article sur la fin du cuivre](/post?slug=fin-du-cuivre-2027-migrer-usages-lignes-b2b), je n'y reviens pas.

La conséquence pratique tient en une phrase : un second lien se juge au nombre de points qu'il partage avec le premier. Même TGBT (tableau général basse tension) ? Même gaine ? Même NRO (nœud de raccordement optique) ? Même pylône pour le secours, même collecte ? Chaque point partagé est un mode commun de panne. C'est le raisonnement que nous appliquions aux [câbles sous-marins faussement diversifiés](/post?slug=fake-diversity-cables-sous-marins-srlg), ramené à l'échelle d'un sous-sol.

![INLINE 2](https://storage.googleapis.com/wifirst-tech-blog.firebasestorage.app/images/deux-liens-un-seul-courant-resilience-multisite-inline-2.png)
*Pendant un blackout régional, le lien 4G/5G de secours dure ce que dure la batterie du pylône.*

## La région cloud, l'autre prise commune

Revenons aux Émirats : la chronologie complète est plus instructive que les 31 jours. Radar a en réalité deux lignes pour la région me-central-1 d'AWS [2]. La première, du 1er au 13 mars, signale un problème électrique sur une zone de disponibilité, mec1-az2. La seconde est l'annotation militaire du 31 mars au 30 avril. Et dès les 1er et 2 mars, l'observatoire cloud de Cloudflare mesurait des échecs de connexion élevés vers les deux régions du Golfe, bien avant la fenêtre des 31 jours [15].

Le tableau de bord d'AWS donne la vraie mesure [5]. Incident ouvert le 1er mars. Le 30 avril, la région est déclarée incapable de faire tourner les applications de façon fiable, avec plusieurs mois de remise en état annoncés. Le 15 septembre, AWS indique ne pas pouvoir restaurer les ressources et données hébergées exclusivement dans mec1-az2. À Bahreïn (me-south-1), les données hébergées uniquement dans la région sont jugées irrécupérables ; prochain point annoncé début 2027.

La leçon est double. D'abord, la durée d'une courbe de trafic n'est pas un temps de reprise. Le RTO (Recovery Time Objective, le délai de reprise visé) se lit chez le fournisseur et se construit chez soi.

Ensuite, répartir ses ressources entre plusieurs zones de disponibilité (le multi-AZ) ne protège pas d'un sinistre régional. À Bahreïn, AWS écrit que les dégâts ont touché plusieurs zones et dépassé ce que ses services régionaux et multi-AZ sont conçus pour supporter [5]. Le multi-AZ est une assurance contre l'incendie d'un immeuble. Pas contre la perte de la ville.

Troisième étage, plus discret : même hébergé en Europe, on peut dépendre d'ailleurs. AWS documente que le plan de contrôle de son service d'identité IAM, celui qui crée et modifie les droits, est hébergé, pour les régions commerciales standard, dans une seule région : us-east-1. Son plan de données, qui vérifie les accès au quotidien, est distribué [6]. AWS recommande d'ailleurs de ne pas dépendre d'un plan de contrôle global pour sa reprise. Être hébergé en Europe ne supprime donc pas toute dépendance hors région.

Pour un parc de sites, la transposition (c'est mon analyse) est une question de rayon d'impact, notion que nous avions creusée à propos de [la panne de la FAA](/post?slug=panne-faa-17-centres-disjoncteur-qui-manquait). Listez ce qui tourne hors site : portail captif, authentification, DNS, supervision, facturation, sauvegardes. Pour chaque service, trois questions. Dans quelle région ? Où est la sauvegarde, et est-elle hors de cette région ? Que se passe-t-il sur le site à 30 minutes, à 8 heures, à 31 jours ?

![INLINE 3](https://storage.googleapis.com/wifirst-tech-blog.firebasestorage.app/images/deux-liens-un-seul-courant-resilience-multisite-inline-3.png)
*Chaque site relié à une même région cloud hérite de son sort, sauf s'il sait vivre seul quelques heures.*

## Ouvrir, fermer, ou redémarrer à 8 heures

Un cloud injoignable ne coupe pas forcément le Wi-Fi. Il en change les règles. La documentation de Cisco Meraki est précieuse ici parce qu'elle est précise [11]. Je la prends comme exemple des questions à poser à tout fournisseur de Wi-Fi piloté depuis le cloud, pas comme un défaut propre à cet éditeur.

Ce qu'elle décrit en cas de perte du cloud :

- les clients continuent en général d'utiliser le réseau sans fil, mais les changements de configuration ne s'appliquent plus ;
- avec un contrôle d'accès restreint s'appuyant sur l'authentification hébergée par Meraki, les nouveaux clients ne s'authentifient pas ; en mode ouvert, ils passent ;
- avec un portail captif hébergé par Meraki, les nouveaux clients ne le voient plus, et leur accès dépend du même réglage ;
- les bornes Wi-Fi 6, 6E et 7 en firmware 28.1 ou ultérieur redémarrent après **8 heures** sans contact avec la console cloud, quelle que soit la configuration.

La page ne donne que des indications partielles sur l'état après redémarrage (un SSID en mode pont avec adressage IP statique, par exemple, reste diffusé). Je n'y ai pas trouvé ce que deviennent alors l'authentification et le portail. Je ne le suppose pas. Je le teste. Aucun contrat de second lien ne couvre ce genre de comportement.

Le vrai sujet est un arbitrage. Ouvrir, c'est privilégier la continuité : les nouveaux arrivants se connectent, au prix de la traçabilité et du contrôle. Fermer, c'est privilégier la sécurité : rien d'inconnu n'entre, mais le client qui arrive à 23 heures reste dehors. Mon parti pris : il n'existe pas de bonne réponse universelle, mais il existe une mauvaise méthode, celle qui laisse le réglage par défaut décider. L'arbitrage se tranche par SSID (le nom de réseau diffusé), par écrit, avec le client.

Les terminaux métier se traitent à part des invités. Le PMS (le logiciel de gestion hôtelière), les TPE (terminaux de paiement), les serrures et le contrôle d'accès, la téléphonie : aucun de ces usages ne devrait découvrir en pleine panne qu'il dépendait d'une authentification hébergée à l'autre bout du continent. C'est une recommandation d'auteur, pas une norme. Dans le retail, la même question devient : la caisse sait-elle encaisser hors ligne, et pendant combien de temps ?

## Ce que dit le droit, et ce qu'il ne dit pas

Côté européen, le texte le plus précis est le règlement d'exécution (UE) 2024/2690, pris en application de NIS 2, la directive européenne sur la cybersécurité. Il couvre plusieurs catégories d'acteurs numériques, dont les fournisseurs de services gérés, et le point 13.1 de son annexe traite des services support, électricité comprise [7]. Ces acteurs doivent prévenir les interruptions dues à leur défaillance. Pour cela, lorsque c'est approprié, ils protègent leurs installations contre les coupures d'électricité, envisagent la redondance, contractualisent un approvisionnement de secours et testent l'alimentation et la connectivité (point 13.1.2). Écarter l'une de ces mesures suppose de documenter pourquoi. Les mesures de protection se testent et se réexaminent régulièrement (point 13.1.3).

Le même règlement fixe un seuil qui devrait parler à tout exploitant. Pour un fournisseur de services gérés, un incident est notamment significatif si le service géré est totalement indisponible plus de 30 minutes [7]. Trente minutes : un chiffre à poser en face de l'autonomie mesurée de chaque maillon. Prudence toutefois, savoir si un opérateur Wi-Fi donné entre dans cette catégorie au sens de NIS 2 relève d'une qualification juridique, et la loi de transposition française, promulguée le 23 décembre (loi n° 2026-1234), attend encore ses décrets (voir [notre point du 18 décembre](/post?slug=loi-resilience-horloge-24-heures-decrets)).

En France, cette recherche, qui n'est pas exhaustive, n'a pas trouvé d'obligation chiffrée d'autonomie pour les antennes mobiles. L'Arcep rappelle une obligation générale de sécurité, proportionnée au risque [8]. Sur le délestage, l'arrêté du 5 juillet 1990 est en refonte. Le Gouvernement indiquait le 11 juin 2026 viser une publication avant fin 2026, avec une protection renforcée des installations stratégiques des opérateurs, notamment pour les appels au 112 et les services de secours [9]. À la date où j'écris, je n'ai pas trouvé de publication. Surtout, cette annonce ne vise pas le courant d'un site client : votre local technique reste votre affaire.

L'Espagne va plus loin, sur le papier. Un projet de décret annoncé le 25 juin 2026 imposerait 4 heures de couverture mobile pour 75 % de la population, avec une montée à 50, 65 puis 75 % sur trois ans. Il prévoit 12 heures pour des installations intermédiaires et 24 heures pour les plus critiques [14]. C'est un projet, dont je n'ai pas trouvé l'adoption. Mais il dit quelque chose d'utile, à mon sens : même un régulateur ambitieux raisonne en heures d'autonomie, pas en jours.

## La recette en trois coupures

Remplacez la question « avons-nous deux liens ? » par quatre questions, site par site : le courant, les modes communs, la région cloud, le mode dégradé. Elles ne valent que vérifiées sur le terrain. Voici la recette que je recommande. C'est une recommandation d'auteur, pas un texte réglementaire.

1. **Couper au tableau électrique, pas à la box.** Débrancher le routeur ne teste rien. Baisser le disjoncteur du local teste toute la chaîne.
2. **Couper le lien Internet en laissant le courant.** On vérifie la bascule, les services locaux, les terminaux métier.
3. **Bloquer les services cloud** (portail, authentification, supervision) sans toucher au reste.

À chaque étape, tenez la coupure au-delà des seuils qui comptent : 30 minutes, et 8 heures si le matériel embarque un minuteur. Et connectez un **nouveau** terminal. Un téléphone déjà associé qui continue de naviguer ne prouve rien ; c'est le client qui arrive pendant la panne qui révèle le vrai comportement.

```mermaid
flowchart TD
    T["Recette d'un site"] --> A{"Coupure A : secteur au tableau"}
    T --> B{"Coupure B : lien Internet, courant présent"}
    T --> C{"Coupure C : services cloud bloqués"}
    A --> A1["Autonomie mesurée de chaque maillon sous charge PoE"]
    B --> B1["Bascule, services locaux, terminaux métier"]
    C --> C1["Un nouveau terminal entre-t-il ?"]
    A1 --> D["Tenir au-delà des seuils : 30 min, 8 h"]
    B1 --> D
    C1 --> D
```
*Trois coupures distinctes, un nouveau terminal à chaque étape, et des durées qui dépassent les minuteurs du matériel.*

Le livrable est un tableau d'audit par site, tenu à jour :

| Site | Maillon | Secouru | Autonomie mesurée | Dépendance cloud | Comportement attendu | Date de test | Responsable |
|---|---|---|---|---|---|---|---|
| Hôtel A | Switch PoE étage 2 | oui / non | à mesurer sous charge | supervision | bornes actives | à planifier | client ou opérateur |

Pour l'exploitant du réseau, deux chantiers en découlent (analyse d'auteur). En supervision, distinguer un site sans courant d'un lien tombé : une alarme de présence secteur et la télémétrie de l'onduleur changent le diagnostic, et l'interlocuteur à appeler. Au contrat, écrire noir sur blanc ce qui relève du client, à commencer par l'électricité des locaux, et ce qui relève de l'opérateur. Sans ce partage, le premier blackout régional finit en litige.

## Ce que ces chiffres ne prouvent pas

Restons honnêtes sur les limites. Radar mesure de grandes baisses de trafic vues depuis le réseau de Cloudflare, pas la panne d'un site. Le ratio 102/137 ne dit rien de la probabilité qu'une panne de votre parc soit électrique. La méthode de calcul des durées Radar n'est pas expliquée sur la page que j'ai lue. Et je n'ai trouvé aucune statistique fiable sur l'autonomie réelle des locaux techniques d'hôtels ou de résidences : je n'en invente pas.

Ce que je défends ne dépend d'aucune de ces statistiques. C'est une inférence d'architecture : deux chemins qui partagent une source d'énergie partagent une panne. Radar fournit le déclencheur. Kristin et le blackout ibérique fournissent le mécanisme. AWS montre qu'une région entière peut rester inutilisable pendant des mois.

La question « avons-nous deux liens ? » rassure les comités. Elle ne protège personne. La seule qui compte pour 2027 : qu'est-ce qui reste debout quand on baisse le disjoncteur ? Si vous ne l'avez jamais vu de vos yeux, vous ne le savez pas.

---

_Vues personnelles, pas position Wifirst._

## Sources

1. Cloudflare, *Radar 2026 Year in Review* (billet de blog, 16/12/2026) — https://blog.cloudflare.com/radar-2026-year-in-review/
2. Cloudflare Radar, page annuelle 2026 et données des pannes — https://radar.cloudflare.com/year-in-review/2026 et https://radar.cloudflare.com/year-in-review/2026/data/outages.json
3. InfoQ, relais presse du bilan Radar 2026 (26/12/2026) — https://infoq.com/news/2026/12/cloudflare-radar-2026/
4. Cloudflare, glossaire Radar (consulté le 28/12/2026) — https://developers.cloudflare.com/radar/glossary/
5. AWS Health Dashboard, incidents me-central-1 et me-south-1 (01/03 au 15/09/2026) — https://health.aws.amazon.com/health/status (historique : https://health.aws.amazon.com/public/currentevents) ; recoupement presse W.Media (17/09/2026) — https://w.media/aws-cant-recover-resources-and-data-stored-in-uae-region-hit-during-us-iran-conflict/
6. AWS, *Fault Isolation Boundaries*, services globaux (consulté le 28/12/2026) — https://docs.aws.amazon.com/whitepapers/latest/aws-fault-isolation-boundaries/global-services.html
7. Règlement d'exécution (UE) 2024/2690 (17/10/2024) — https://eur-lex.europa.eu/eli/reg_impl/2024/2690/oj/eng
8. Arcep, note de synthèse sur la résilience des réseaux (mai 2025) — https://www.arcep.fr/uploads/tx_gspublication/reseaux-du-futur_note-synthese_resilience-des-reseaux_mai2025.pdf
9. Sénat, question écrite n° 08105 et réponse du Gouvernement (11/06/2026) — https://www.senat.fr/questions/base/2026/qSEQ260308105.html
10. Uptime Institute, *Annual Outage Analysis 2026* (mai 2026) — https://datacenter.uptimeinstitute.com/rs/711-RIA-145/images/2026.AnnualOutageAnalysis.pdf
11. Cisco Meraki, comportement en cas de perte de connexion au cloud (consulté le 28/12/2026) — https://documentation.meraki.com/Platform_Management/Dashboard_Administration/Troubleshooting_and_Support/Troubleshooting/Behavior_during_Connection_Loss_to_Cisco_Meraki_Cloud
12. Jornal de Negócios, tempête Kristin et dépendance entre réseaux essentiels (17/12/2026) — https://www.jornaldenegocios.pt/sustentabilidade/ambiental/detalhe/tempestade-kristin-expos-dependencia-entre-redes-essenciais
13. Broadband Breakfast, analyse Ookla du blackout ibérique (2025) — https://broadbandbreakfast.com/iberian-blackout-highlights-gaps-in-telecom-network-resiliency/
14. LegalToday, projet de décret espagnol sur la résilience des réseaux (26/06/2026) — https://www.legaltoday.com/actualidad-juridica/noticias-de-derecho/el-real-decreto-de-seguridad-y-resiliencia-de-las-redes-y-servicios-de-comunicaciones-electronicas-y-determinadas-infraestructuras-digitales-obligara-a-mantener-cuatro-horas-la-cobertura-movil-en-2026-06-26/
15. Cloudflare, revue des perturbations Internet du premier trimestre 2026 (28/04/2026) — https://blog.cloudflare.com/q1-2026-internet-disruption-summary/
16. Journal du Geek, panne nationale du réseau mobile Orange (22/10/2026) — https://www.journaldugeek.com/2026/10/22/panne-geante-chez-orange-apres-dix-heures-sans-reseau-que-sest-il-reellement-passe/
