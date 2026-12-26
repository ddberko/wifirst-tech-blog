## Un contrat à 171 millions, et son chiffre clé sous un bandeau noir

Le 23 décembre, pendant que l'Amérique bouclait ses valises de fin d'année, un contrat de location est apparu sur le site du régulateur boursier américain. Huit armoires de serveurs remplies de processeurs graphiques (GPU), à installer à Buffalo, louées pour cinq ans. Valeur : 171,6 millions de dollars. Le locataire, Modal Labs, revend du calcul d'IA à des développeurs. Le bailleur, Neocloudz, est une filiale de Digi Power X.

Ce qui devrait intéresser un directeur informatique, ce n'est pas le montant. C'est ce qui manque. Objectifs de disponibilité, tarif horaire, seuils de résiliation : tout est caviardé. Le fameux pourcentage, celui qu'on négocie à la décimale en comité d'achat, a disparu sous un bandeau noir.

Et pourtant, le texte dit l'essentiel. Ce qui compte comme une panne. Ce qui est remboursé, et à quelle maille. Quelles portes de sortie existent, et lesquelles se referment. Qui garde l'argent en attendant. Tout ce que la plupart d'entre nous survolent dans nos propres accords de niveau de service (SLA), qu'il s'agisse de cloud, d'IA ou de réseau.

Ma thèse tient en une phrase : un SLA se lit par ses recours, pas par son pourcentage. Ce contrat en fait la démonstration idéale, justement parce qu'on lui a retiré son pourcentage. Wifirst ne loue pas de racks GPU. Mais un opérateur achète des SLA en amont et en promet en aval, et la grille qui sort de ce texte s'applique telle quelle à nos contrats.

## Ce que Modal a signé, et ce qu'il paie quoi qu'il arrive

Pensez à la garantie d'une voiture neuve. « Sept ans » en lettres géantes sur l'affiche. Ce qui compte pourtant est dans le livret : quelles pièces sont couvertes, qui décide qu'une pièce est en panne, et si l'on vous rend une voiture ou un bon d'achat. Le pourcentage de disponibilité, c'est l'affiche. Ici, on a décroché l'affiche et laissé le livret. L'occasion est rare de le lire en entier.

Le livret, donc. Signé le 17 décembre 2026, l'accord donne à Modal un accès dédié à huit racks Vera Rubin NVL72 de Nvidia. Dans chacune de ces armoires, 72 GPU sont reliés par NVLink, une interconnexion propriétaire à très haut débit, au point de se comporter comme une seule grosse machine. Au total : 576 GPU répartis sur 144 serveurs (les « nœuds »), pour 60 mois à compter de la recette. Le communiqué annonce 1,6 MW de charge informatique pour l'ensemble du déploiement.

La valeur totale, 171 555 840 USD, est présentée par le 8-K, arrondie à 171,6 millions, comme « subject to » le respect par le fournisseur de ses obligations et d'éventuelles réductions. C'est un plafond théorique, pas un chiffre d'affaires garanti. Précision de portée : le service ne démarre qu'en 2027. On lit des clauses, pas un historique de pannes.

La mécanique financière est celle d'un engagement ferme. La redevance est due « whether or not Customer actually uses the Equipment » (§4.1), facturée mensuellement à l'avance (§4.2). Pas de compensation ni de retenue (§4.7), sauf trois exceptions : crédits approuvés, remboursements dus, montants contestés de bonne foi. Modal paie la capacité, pas l'usage.

S'y ajoute un acompte de 25 % : 42 888 960 USD, versé en deux moitiés de 21 444 480 USD. La seconde tombe après les avis de mise à disposition du cluster complet, dans des délais caviardés. L'acompte est ensuite imputé sur les redevances.

Un dernier chiffre, qui n'est écrit nulle part dans le contrat. Divisez la valeur totale par 576 GPU et par 43 800 heures (cinq années pleines) : on tombe sur 6,80 USD par GPU-heure, au centime près. C'est une simple division, pas un tarif. Le vrai est caviardé, comme la redevance mensuelle et l'hypothèse d'heures retenue. En moyenne, la redevance pèse environ 2,86 M USD par mois, et un nœud (1/144 du parc) environ 19 856 USD. Je m'en servirai comme ordre de grandeur, rien de plus.

## Avant la première heure : une date butoir solide, une sortie étroite

Projetons-nous en septembre 2027. Un rack sur huit est livré, testé, validé. Les sept autres attendent des pièces. Modal veut-il tout résilier pour retard ? Il ne peut plus.

Voici pourquoi. La mise à disposition est visée pour le 15 juin 2027, avec une date butoir 90 jours plus tard, vers le 13 septembre. Le §2.3 est le « sole and exclusive remedy » du retard : ni crédits, ni dommages et intérêts. Le seul levier, c'est la sortie.

Or le 8-K, la déclaration d'événement significatif déposée par Digi Power X, résume cette sortie sans sa condition. Le contrat, lui, n'ouvre la résiliation totale que si aucun rack n'est entièrement recetté. « If all nodes in at least one rack have been accepted », il ne reste que le retrait des nœuds non livrés, au prorata. Un rack sur huit, soit 12,5 % de la capacité, suffit à fermer la porte de la résiliation totale pour retard.

Ce n'est pas un piège, et le même article contient une vraie protection. Les retards du constructeur sont qualifiés d'« Excused Delay ». Ils allongent le délai de correction, mais l'Excused Delay « does not extend the Longstop Date » (§2.3(h)). Seuls les retards imputables au client repoussent la butée. Dans un marché où chaque génération de GPU arrive avec son lot de glissements, beaucoup d'acheteurs aimeraient obtenir cette clause.

Reste la recette, qui mérite qu'on s'y arrête. Elle est réputée acquise au premier de trois événements : acceptation écrite, expiration de la fenêtre de test sans rejet valable (délai caviardé), ou mise en production du nœud. Tests et benchmarks ne comptent pas comme production. Et seul un manquement significatif aux critères de recette justifie un rejet.

Traduction : brancher une vraie charge de production sur un nœud, c'est signer le procès-verbal. Chaque nœud accepté rapproche du fameux rack complet qui referme la sortie.

## Un GPU tombe, le job s'arrête, le crédit ne suit pas

![INLINE 1](https://storage.googleapis.com/wifirst-tech-blog.firebasestorage.app/images/contrat-gpu-modal-sla-recours-inline-1.png)
*Un GPU en panne, soixante et onze à l'arrêt : le contrat n'en rembourse qu'un.*

Imaginez un entraînement réparti sur les 72 GPU d'un rack. Une seule puce lâche. Le job s'arrête net, les 71 autres GPU attendent, l'équipe relance depuis le dernier point de sauvegarde. Une heure perdue sur tout le rack.

Ce que le contrat rembourse : une heure d'un GPU. L'unité de crédit est le GPU indisponible, et le texte prend la peine de le préciser : « A GPU is not down merely because another GPU has failed », même si un job couvrant les deux s'est arrêté. Au tarif moyen dérivé plus haut (une hypothèse, je le rappelle), cela fait environ 6,80 USD de crédit pour 489,60 USD de capacité immobilisée. Un rapport de 1 à 72.

C'est l'hôtel qui vous rembourse la chambre dont la climatisation a lâché, pas le séminaire de soixante-douze personnes que vous avez dû annuler.

Le contrat reconnaît toutefois que le rack forme un tout. Une panne de switch NVLink qui coupe le domaine entier compte pour tout le rack. SemiAnalysis faisait le même constat en novembre 2025 sur les GB200 NVL72, une génération antérieure : le rack y est le vrai domaine de panne. Le contrat Modal accepte cette logique pour l'interconnexion. Pas pour la puce isolée qui fige le travail de ses voisines.

Deuxième question : qu'est-ce qu'une panne ? Le §6.2 exclut la dégradation. Bande passante NVLink réduite, réseau d'interconnexion ralenti, chemins redondants perdus, latence accrue tant que la connectivité tient : rien de cela n'ouvre de crédit. Une exception, précieuse : le bridage thermique ou électrique imputable au fournisseur compte comme panne au-delà d'un nombre d'heures caviardé. Et une coupure électrique que le secours standard aurait dû absorber reste une panne (§6.2(e)). Peu de SLA publics vont aussi loin sur le bridage.

Troisième point, le mécanisme. Le crédit vaut GPU indisponibles × heures × tarif. Il s'applique automatiquement, sans réclamation à déposer, et il est plafonné à la redevance du mois (§6.3-6.4). L'automatisme est un vrai progrès. La page SLA d'EC2 chez AWS (version du 25 mai 2022) exige une réclamation avant la fin du deuxième cycle de facturation. Celle de Baseten (15 septembre 2026) demande une notification sous 24 heures, avec un plafond à 40 % du mois.

Dernier verrou. Rater un objectif « is not, by itself, a breach » (§6.1). Et le §9.2 sort l'indisponibilité de la résiliation pour manquement grave : elle relève « exclusively » de la section 6. Tout se joue donc là.

## Le pire nœud ne compte pas

En patinage artistique, on écarte la note la plus haute et la plus basse du jury pour lisser le résultat. C'est logique pour juger un patineur. Beaucoup moins pour juger une infrastructure, où l'extrême est précisément l'information.

Le §6.7 organise la sortie pour défaillance chronique. La disponibilité qui la déclenche est calculée « excluding Downtime of the single most-affected node ». Le nœud le plus touché du parc est retiré du calcul. Sont aussi écartées les heures d'attente d'une pièce du fabricant au-delà d'un délai caviardé, ainsi que l'indisponibilité d'un nœud que Modal a le droit de retirer au titre du §6.8. Cette autre clause permet le retrait au prorata d'un nœud resté en panne plus de N jours consécutifs sans remplacement, N étant caviardé.

Pour un nœud mort, l'articulation se tient. Un fournisseur ne veut pas qu'une seule machine défectueuse fasse tomber un contrat de 171 millions, et le retrait règle le problème proprement. Le cas qui m'intéresse est l'autre : le nœud intermittent. En panne six heures, de retour, à nouveau en panne deux jours plus tard. Le pire du parc, mais jamais assez longtemps d'affilée pour le §6.8, et exclu par construction du calcul du §6.7.

Ma lecture, et c'est une lecture, pas une jurisprudence : un tel nœud peut n'ouvrir aucune des deux portes et ne produire que des crédits. Les seuils étant caviardés, impossible de dire si l'interstice est étroit ou béant.

Ces crédits et droits de sortie sont les recours exclusifs (§6.5), sauf fraude ou faute intentionnelle. La faute lourde (« gross negligence ») fait bien sauter le plafond de responsabilité et l'exclusion des dommages indirects (§11.5). Mais elle ne rouvre pas les recours d'indisponibilité. Pour une panne, même négligente, on reste dans la section 6.

Dernier filet, la force majeure (§13.1). Elle inclut « supply-chain disruptions, including delays or failures of the original equipment manufacturer », ainsi que les pannes du réseau électrique. Aucun crédit ne court, mais la redevance est réduite au prorata pour tout nœud indisponible au-delà d'une durée caviardée, et une interruption prolongée de tout ou quasi-tout le parc permet à Modal de résilier. Avec la nuance déjà vue : la coupure que le secours standard aurait dû absorber reste une panne.

```mermaid
flowchart TD
  A["Une défaillance"] --> B{"Avant la mise en service ?"}
  B -- "Oui" --> C{"Tout recetté à la date butoir ?"}
  C -- "Non, aucun rack complet" --> D["Résiliation ou retrait des nœuds manquants"]
  C -- "Non, au moins un rack complet" --> E["Retrait des nœuds manquants seulement"]
  B -- "Non" --> F{"GPU indisponible au sens du 6.2 ?"}
  F -- "Non : dégradation, latence" --> G["Aucun crédit"]
  F -- "Oui" --> H["Crédit par GPU, automatique, plafonné au mois"]
  H --> I{"Seuil chronique atteint, pire nœud exclu ?"}
  I -- "Oui" --> J["Résiliation possible"]
  H --> K{"Nœud en panne plus de N jours d'affilée ?"}
  K -- "Oui" --> L["Retrait du nœud au prorata"]
  I -- "Non" --> M["Crédits seulement"]
  K -- "Non" --> M
  style G fill:#4a2b2b,stroke:#cc0000,stroke-width:2px,color:#fff
  style M fill:#4a2b2b,stroke:#cc0000,stroke-width:2px,color:#fff
  style J fill:#2a503a,stroke:#33cc33,stroke-width:2px,color:#fff
```
*L'arbre des recours du contrat Neocloudz-Modal. La case « Crédits seulement » est celle du nœud intermittent.*

## Qui tient l'argent pendant cinq ans

![INLINE 2](https://storage.googleapis.com/wifirst-tech-blog.firebasestorage.app/images/contrat-gpu-modal-sla-recours-inline-2.png)
*D'un côté, le solde de soixante mois de redevances ; de l'autre, un crédit plafonné au mois.*

Posez les deux défaillances côte à côte. Si Neocloudz résilie pour défaut de Modal, toutes les redevances restantes deviennent exigibles, moins l'acompte non imputé et un crédit de mitigation. Si Neocloudz faillit, Modal touche des crédits plafonnés, chaque mois, à la redevance du mois (environ 2,86 M USD en moyenne), puis peut sortir si les seuils sont atteints. D'un côté, un solde qui peut atteindre des dizaines de millions d'un coup. De l'autre, au plus une redevance par mois de panne. L'asymétrie est banale dans un engagement ferme. Elle mérite quand même d'être chiffrée avant de signer.

Vient l'acompte. Le contrat dit 42,9 M USD ; le communiqué parle d'environ 45 M USD de dépôts clients. Je n'ai pas d'explication à l'écart et je retiens le chiffre du contrat. Le communiqué précise surtout l'usage : ces dépôts doivent financer plus de la moitié du coût d'acquisition des GPU, le reste venant de ressources propres ou d'un nouveau financement. Autrement dit, l'acompte du client paie en partie le matériel dont il attend la livraison.

Rien d'anormal à cela, c'est ainsi que se financent beaucoup de déploiements neufs. La question est la sûreté. Le texte organise bien le remboursement : si le contrat prend fin pour une autre raison qu'un défaut de Modal ou une résiliation par le fournisseur au titre du §9.3, la part non imputée de l'acompte doit être restituée dans un délai caviardé (§4.4). Mais un droit au remboursement n'est pas une sûreté. Je n'ai trouvé dans le texte publié ni séquestre ni garantie couvrant ce remboursement tant que le fournisseur ne cède ni le contrat ni cette obligation. Les annexes sont omises, et elles peuvent changer la donne. La garantie de la maison mère, Digi Power X, n'intervient qu'en cas de cession du contrat ou de délégation du remboursement à un tiers (§4.9). Si le fournisseur devenait insolvable avant la livraison, Modal aurait, à ma lecture, une créance à faire valoir, pas un acompte mis à l'abri.

En face, Modal tient de vraies cartes. Il peut revendre la capacité sans accord préalable (§7.4), tout en restant débiteur. Ses crédits sont automatiques. Sa date butoir ne glisse pas avec les retards du constructeur. Le bridage compte comme panne, et un nœud mort peut être retiré.

Selon une analyse de beri.net, aucun des cinq fournisseurs de capacité GPU qu'elle a passés en revue ne publie de remède au retard de livraison. Sur ce point, ce contrat négocié se situe donc au-dessus du standard public. Ses bords n'en sont que plus instructifs.

## Sept questions à poser à tous vos SLA

J'ai évoqué il y a quelques jours l'obligation de continuer à payer même quand on a décidé de partir. Ce contrat permet d'aller plus loin, en grille. Un opérateur réseau est au milieu de la chaîne : il achète des SLA à ses fournisseurs et en vend à ses clients, hôtels, enseignes, résidences étudiantes. Voici les sept questions que je pose désormais avant toute discussion de pourcentage.

**1. Qu'est-ce qui compte comme panne ?** Chez Modal, la dégradation n'en est pas une. Chez Amazon Bedrock (page datée du 4 octobre 2023), la disponibilité ne se mesure que sur les erreurs HTTP 500 : la latence et les autres problèmes de performance n'ouvrent rien. Transposé au réseau, un Wi-Fi poussif mais « up », une API qui répond en 40 secondes, un lien dégradé : souvent, rien.

**2. Quelle unité est remboursée ?** Le composant ou le service rendu ? Un GPU et non le job ; un équipement et non le site. Or ce que perd le client, c'est la réception d'un hôtel, l'encaissement d'un magasin, une résidence étudiante un soir d'examens.

**3. Sur quelle moyenne ?** Une disponibilité moyennée sur un parc, c'est le thermomètre du couloir d'un hôtel de 300 chambres : il affiche 21 °C pendant que la chambre 412 gèle. Le contrat Modal pousse la logique plus loin : sa sortie chronique ignore carrément le pire nœud. Il faut demander l'inverse : un seuil par site, et le pire site compté.

![INLINE 3](https://storage.googleapis.com/wifirst-tech-blog.firebasestorage.app/images/contrat-gpu-modal-sla-recours-inline-3.png)
*Le tableau de bord reste vert pendant qu'un site est noir : tout le problème d'une disponibilité moyennée sur un parc.*

**4. Quelle sortie, à quels seuils, et quelle porte se referme quand ?** Sortie chronique, sortie pour retard, recette réputée acquise par la mise en production. Dans un déploiement multisite, ouvrir un site au public avant de signer la recette peut valoir acceptation. Chez Modal, un rack sur huit suffit à fermer la résiliation totale pour retard.

**5. Quels autres recours le contrat éteint-il ?** Cherchez « sole and exclusive » ou « seul et unique recours ». On le trouve chez Modal, et chez AWS pour EC2 comme pour Bedrock. Puis lisez ce que les exceptions rouvrent vraiment.

En droit français, le paysage diffère, et rappelons que le contrat Modal relève du Delaware. L'article 1170 du Code civil répute non écrite la clause qui vide de sa substance l'obligation essentielle du débiteur. L'article 1231-3 lève la limitation aux dommages prévisibles en cas de faute lourde ou dolosive. Et selon les commentaires d'un arrêt de la chambre commerciale de la Cour de cassation du 26 juin 2024 (n° 23-14.306), une faute lourde, même non intentionnelle, peut suffire à écarter un plafond contractuel. Là où Modal ne rouvre ses recours que pour fraude ou faute intentionnelle, le droit français vise aussi la faute lourde. Ce que cela donne face à une clause « crédits SLA, seul recours » est une question pour votre juriste, pas pour un CTO.

**6. Où va l'argent ?** Acompte sécurisé ou non. Avoir ou remboursement : le SLA EC2 crédite, sans ouvrir de droit au remboursement. Crédit automatique ou sur réclamation. Et en cas d'insolvabilité du fournisseur, quelle sûreté ? Un exemple extrême, à prendre avec sa date : dans les conditions Cisco de novembre 2020 pour le réseau étendu piloté par logiciel (SD-WAN) revendu par des fournisseurs de services, version dont je n'ai pas vérifié qu'elle est toujours en vigueur, les crédits sont des jours ajoutés au terme. Quinze au maximum, non convertibles en argent.

**7. Le SLA amont couvre-t-il la promesse aval ?** C'est la question de l'intermédiaire. Les conditions Meraki pour les services managés (janvier 2025, offre pilote à disponibilité limitée) le disent sans détour : « Your end users are not eligible to receive service credits », et le support de premier niveau revient au prestataire. Ce que l'opérateur doit à ses clients peut donc dépasser ce qu'il récupère. Parametrix, un assureur qui vend justement de la couverture SLA (intérêt à garder en tête), décrit une structure de SLA qu'il a examinée, entre un neocloud (ces loueurs de GPU spécialisés) et son data center. En cas de coupure électrique, les pénalités dues aux clients pourraient y dépasser de plus de quatre fois la compensation obtenue en amont. Quant à ce que Modal promet à ses propres clients, je n'ai rien trouvé de public. Ce qui ne veut pas dire que rien n'existe.

## Négocier les recours avant la décimale

Je vais être direct : le débat entre 99,95 % et 99,99 % est le moins utile de toute une négociation de SLA. Le contrat Neocloudz-Modal le démontre par l'absurde. On a pu caviarder tous les objectifs de disponibilité sans masquer ce qui compte vraiment pour le client.

Ce qui compte tient en quelques demandes, que je ferais à n'importe quel fournisseur, qu'il vende du GPU, du cloud ou du réseau. Une définition de la panne qui inclut la dégradation au-delà d'un seuil, comme Modal l'a obtenu pour le bridage. Une unité de remboursement alignée sur le service rendu : le site, le job, le rack. Un seuil par site où le pire est compté, pas écarté. Une sortie après N incidents sur une fenêtre glissante, sans exclusion. Des crédits automatiques. Une sûreté sur tout argent versé avant livraison. Et un alignement explicite entre ce qu'on achète en amont et ce qu'on promet en aval.

Aucune de ces demandes n'est exotique. Modal en a obtenu plusieurs, preuve qu'elles se négocient. Celles qui lui manquent dessinent la carte des risques qu'il a acceptés, en connaissance de cause ou non.

Le pourcentage reste utile : il fixe le niveau d'ambition. Mais c'est la seule ligne d'un SLA qu'on peut noircir sans rien perdre d'essentiel. Lisez le reste d'abord.

---

_Vues personnelles, pas position Wifirst._

## Sources

1. Exhibit 10.1, GPU Rental Agreement Neocloudz / Modal Labs (17/12/2026, déposé le 23/12/2026) — https://www.sec.gov/Archives/edgar/data/1854368/000121390026132452/ea031607401ex10-1.htm
2. Formulaire 8-K, Digi Power X (décembre 2026) — https://www.sec.gov/Archives/edgar/data/1854368/000121390026132452/ea0316074-8k_digi.htm
3. Exhibit 99.1, communiqué Digi Power X (décembre 2026) — https://www.sec.gov/Archives/edgar/data/1854368/000121390026132452/ea031607401ex99-1.htm
4. Data Phoenix, Digi Power X / Neocloudz / Modal Labs (24/12/2026) — https://dataphoenix.info/news/digi-power-x-neocloudz-modal-labs-gpu-rental
5. AWS, Amazon EC2 Service Level Agreement (version du 25/05/2022) — https://aws.amazon.com/ec2/sla/
6. AWS, Amazon Bedrock Service Level Agreement (page du 04/10/2023) — https://aws.amazon.com/bedrock/sla/
7. Baseten, Service Level Agreement (15/09/2026) — https://www.baseten.co/service-level-agreement/
8. Cisco, SD-WAN, termes MSLA (v1.4, 11/2020) — https://cisco.com/c/dam/en_us/about/doing_business/legal/msla_direct/sd-wan.pdf
9. Cisco Meraki, termes MSLA Cloud Service (01/2025) — https://cisco.com/c/dam/en_us/about/doing_business/legal/msla/Meraki-Cloud-Service.pdf
10. SemiAnalysis, ClusterMAX 2.0 (06/11/2025) — https://newsletter.semianalysis.com/p/clustermax-20-the-industry-standard
11. Parametrix, The SLA mismatch at the center of the neocloud model (20/07/2026) — https://www.parametrixinsurance.com/blog/the-sla-mismatch-at-the-center-of-the-neocloud-model
12. beri.net, GPU capacity contract terms: SLA credits, take-or-pay, delivery risk (03/12/2026) — https://www.beri.net/article/gpu-capacity-contract-terms-sla-credits-take-or-pay-delivery-risk
13. Code civil, article 1170 (ordonnance n° 2016-131) — https://www.legifrance.gouv.fr/jorf/id/JORFTEXT000032004939
14. Code civil, article 1231-3 — https://www.legifrance.gouv.fr/codes/article_lc/LEGIARTI000032010127
15. Lefebvre Dalloz, commentaire de Cass. com., 26 juin 2024, n° 23-14.306 — https://open.lefebvre-dalloz.fr/actualites/droit-affaires/ecarter-clause-limitative-responsabilite-suffit-faute-lourde-intentionnelle_f190c679c-55df-434b-8391-0ad456966257 (arrêt : https://www.legifrance.gouv.fr/juri/id/JURITEXT000049857416)
