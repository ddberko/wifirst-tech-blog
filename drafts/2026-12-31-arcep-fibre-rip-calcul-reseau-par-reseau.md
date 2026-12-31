## Deux repères en octobre, plus aucun en décembre

En octobre, un directeur financier qui voulait provisionner la hausse de ses accès fibre en zone rurale disposait de deux repères. Un multiplicateur : 1,27. Une fourchette : de 50 centimes à 2 euros par accès actif et par mois. Le 18 décembre, les deux ont disparu.

Ce jour-là, l'Arcep, le régulateur des télécoms, a publié la version finale de ses lignes directrices sur le coût d'entretien des réseaux d'initiative publique (RIP). Ce sont les réseaux fibre bâtis à l'initiative des départements et des régions, là où les opérateurs privés ne voulaient pas investir seuls. Il aura fallu trois consultations depuis l'été 2025 pour dire comment calculer le tarif récurrent minimum qui permet aux exploitants de ces réseaux de couvrir leur maintenance auprès des opérateurs qui les louent.

Le sujet paraît lointain. Il ne l'est pas pour quiconque connecte des sites hors des métropoles : enseignes de distribution, hôtels du littoral et de la montagne, agences bancaires, réseaux de franchise, collectivités. Une partie de ces liens repose sur des réseaux publics, souvent à l'insu de l'acheteur quand il passe par un grossiste.

Lorsque les coûts d'entretien n'apparaissent pas couverts par les tarifs en vigueur, le communiqué de décembre recommande désormais que les parties « augmentent les tarifs ». Il ne dit plus de combien. La réponse se jouera réseau par réseau, et un acheteur qui ignore sur quels réseaux reposent ses accès ne peut ni provisionner ni contester. La première chose à produire n'est donc pas un budget. C'est une carte.

## Le coefficient 1,27 est mort, place au plan pluriannuel

Un peu de mécanique d'abord. L'exploitant d'un RIP, l'opérateur d'infrastructure (OI), loue ses lignes aux opérateurs commerciaux (OC) qui vendent l'abonnement au client final. Ce loyer mensuel doit couvrir, entre autres, le maintien en condition opérationnelle (MCO) : réparer un câble arraché, remplacer un boîtier, envoyer un technicien au bout d'une route départementale.

Le projet d'octobre proposait une règle de trois. On prenait le coût annuel du réseau à la cible, c'est-à-dire en régime de croisière, on le divisait par le nombre de lignes actives attendues à ce stade, puis on multipliait par 1,27. Un coefficient unique, le même de la Corse au Nord-Pas-de-Calais.

La [version finale](https://www.arcep.fr/uploads/tx_gspublication/lignes-directrices_mco-ftth-rip_dec2026.pdf) enterre ce raccourci. La méthode de référence consiste à dérouler, réseau par réseau, la chronique annuelle des coûts sur 25 ans, puis à en déduire le tarif récurrent qui donne une valeur actuelle nette (VAN) nulle. Traduction : le prix qui, une fois tous les flux actualisés, couvre exactement les dépenses de la période. Ni plus, ni moins. Pour justifier ce changement, le communiqué de l'Arcep évoque « en particulier le rythme de construction des immeubles neufs ».

C'est la différence entre une majoration nationale appliquée à toutes les copropriétés et un plan pluriannuel de travaux. La majoration dit : prenez vos charges de croisière et ajoutez 27 %, où que vous soyez. Le plan pluriannuel regarde votre immeuble, l'âge de sa toiture, le ravalement prévu dans huit ans, les copropriétaires qui arriveront avec les logements neufs, et fixe la cotisation qui finance tout sur la durée. Deux immeubles semblables sur le papier peuvent finir avec des charges très différentes.

Dans quel sens joue ce changement ? Personne ne le sait, et c'est tout le problème. Selon mon analyse, un réseau donné peut sortir au-dessus ou en dessous de ce que donnait 1,27, en fonction de sa trajectoire de raccordements et de constructions. L'Arcep ne publie aucun résultat par réseau. Quiconque affirme aujourd'hui que la nouvelle méthode fait mécaniquement monter les tarifs extrapole.

```mermaid
flowchart LR
    subgraph "Projet du 15 octobre 2026"
        A1["Coût annuel du réseau à la cible"] --> B1["Divisé par les lignes actives cibles"]
        B1 --> C1["Multiplié par 1,27 (coefficient unique)"]
        C1 --> D1["+ génie civil Orange + 1,11 € de portage"]
    end
    subgraph "Version finale du 18 décembre 2026"
        A2["Chronique des coûts sur 25 ans, réseau par réseau"] --> B2["Tarif récurrent qui donne une VAN nulle"]
        B2 --> D2["+ génie civil Orange + 1,11 € de portage"]
    end
```

Le coefficient unique avait ses partisans et ses adversaires, à en juger par les réponses à la consultation d'octobre, publiées le 18 décembre. Orange le soutenait et jugeait le modèle pertinent à la maille d'une maison mère, pas d'un RIP isolé. SFR trouvait son application uniforme insuffisamment justifiée. Les associations d'élus (Avicca, Départements de France, FNCCR) estimaient qu'il sous-estimait des réseaux dont le coefficient propre dépasserait 2. Ce sont des positions de parties intéressées, non auditées, qui portent sur le projet et non sur le texte final.

![Carte des réseaux fibre d'initiative publique, chacun avec son propre maillage](https://storage.googleapis.com/wifirst-tech-blog.firebasestorage.app/images/arcep-fibre-rip-calcul-reseau-par-reseau-inline-1.png)
*Avec la fin du coefficient unique, la méthode de référence calcule pour chaque réseau public sa propre chronique de coûts sur 25 ans.*

## Avant, après : neuf semaines de retouches

Entre le projet du 15 octobre et le texte du 18 décembre, voici ce qui a bougé, et ce qui est resté figé.

| | Projet du 15 octobre | Version finale du 18 décembre |
|---|---|---|
| Passage du coût au tarif | Coefficient unique 1,27 | Chronique sur 25 ans par réseau, tarif à VAN nulle |
| Interventions curatives : coefficient par boîtier de branchement | 0,028 | 0,045 |
| Départ des tournées des techniciens | Sous-préfectures | 50 % chef-lieu, 50 % sous-préfectures |
| Fourchette 0,50–2 € par accès actif et par mois | Dans le communiqué | Non reprise, aucune nouvelle simulation |
| Verbe du communiqué | « modifient les conditions tarifaires » | « augmentent les tarifs » |
| Texte des lignes directrices (point 3.1.7) | « adapter les conditions tarifaires » | Inchangé |
| Force contraignante | Aucune | Aucune |
| Date d'application | Aucune | Aucune |

Deux lignes méritent qu'on s'y arrête.

**La fourchette.** Les 0,50 à 2 euros par accès actif et par mois, et la mention d'« un peu plus de la moitié des RIP » qui les accompagnait, figuraient dans le communiqué d'octobre, pas dans le projet de lignes directrices. Ni le communiqué de décembre ni le texte final ne les reprennent. Aucune simulation chiffrée ne les remplace. Orange, dans sa contribution, disait d'ailleurs ne pas pouvoir reproduire cette fourchette faute d'hypothèses publiées.

Mon analyse : ce chiffre a été produit avec un modèle et une méthode qui ont changé depuis. Il ne vaut plus comme estimation courante. On peut le citer, mais pour ce qu'il est : le chiffre d'octobre. Univers Freebox, le 21 décembre, l'a repris en le datant d'octobre, et c'est la bonne pratique. Autre piège : la fourchette s'exprime par accès actif, pas par prise. La filière réclamait de son côté 1 à 2 euros par prise, une demande antérieure citée dans notre article d'octobre. Les deux ne se comparent pas.

**Le verbe.** En octobre, le communiqué indiquait que « l'Arcep recommande que les parties modifient les conditions tarifaires ». En décembre, toujours pour les seuls cas où les coûts ne sont pas couverts : « l'Arcep recommande que les parties augmentent les tarifs ». Le ton a durci. Le texte de référence, lui, n'a pas bougé : son point 3.1.7 parle toujours d'« adapter les conditions tarifaires ». Mon analyse : le signal politique s'est raidi, la lettre du texte non. Un OI qui brandit le communiqué en négociation s'appuie sur un document de presse, pas sur les lignes directrices.

D'autres retouches, absentes du projet, comptent pour un acheteur. Le texte affirme désormais qu'« un tarif peut être supérieur au niveau tarifaire minimum [...] et être pour autant raisonnable », là où le projet d'octobre écrivait qu'il « ne serait pas nécessairement déraisonnable ». Sur la part de financement du déploiement, estimée à 1,11 euro, l'Arcep précise que « cette estimation ne saurait constituer une fixation du portage financier » : elle peut évoluer en renégociation, au cas par cas. La maintenance de grande ampleur liée à des événements climatiques exceptionnels sort explicitement de la maintenance curative ; la facturation spécifique, déjà évoquée dans le projet, reste possible. L'activité au point de mutualisation « pourra être adaptée » pour les changements d'opérateur liés à une consolidation. Le texte ne nomme aucun acteur ; le rapprochement avec le dossier SFR, évoqué plus bas, est de mon fait. Enfin, les trajectoires de locaux raccordables et de pénétration sur 25 ans sont publiées en tableaux chiffrés, et non plus en figures (celle de l'activité au point de mutualisation reste une figure).

## Pannes plus chères, trajets plus longs : lire les chiffres sans se tromper

D'après ma comparaison des deux modèles, les seules valeurs d'entrée qui changent portent sur la panne. Combien il y en a. Et combien de temps il faut pour aller la réparer.

**Combien.** Le modèle estime le nombre d'interventions curatives à partir du nombre de points de branchement optique (PBO), ces boîtiers posés sur un poteau ou en façade, d'où part la fibre vers chaque logement. Le coefficient appliqué par PBO a fait les montagnes russes : 0,073 en mars, 0,028 en octobre, 0,045 en décembre. Motif de la remontée : selon l'Arcep, le nombre modélisé était « globalement sous-évalué » au regard des remontées de la majorité des OI.

Mon calcul : +61 % sur ce seul terme par rapport à octobre, mais toujours 38 % sous la valeur de mars. Le total des interventions progresse de moins de 61 %, car les autres termes de la formule ne bougent pas. Cette formule finale s'écrit : 0,045 × PBO + 0,055 × activité au point de mutualisation (PM) + linéaire aérien × (0,0012 × jours de vent fort + 0,0004 × hauteur de neige). Le vent et la neige sont dans l'équation, ce qui dit tout de la réalité des réseaux aériens ruraux. Ce nombre n'inclut pas les interventions réalisées par les opérateurs commerciaux en sous-traitance, le régime dit STOC.

**Combien de temps.** Le temps de trajet des techniciens est relevé. En octobre, le point de départ théorique des tournées était la sous-préfecture. Désormais, la moitié des tournées part du chef-lieu de département, où se trouve l'agence, et l'autre moitié des sous-préfectures, où habite le technicien.

J'ai comparé cellule à cellule les deux modèles Excel ([octobre](https://www.arcep.fr/uploads/tx_gspublication/Modele_couts_MCO-octobre2026.xlsx), [décembre](https://www.arcep.fr/uploads/tx_gspublication/modele_couts_mco-ftth-rip_dec2026.xlsx)). C'est mon calcul, reproductible, pas une affirmation de l'Arcep. Hors un libellé de réseau corrigé, les seules valeurs d'entrée modifiées sont le coefficient PBO et la colonne « Temps de trajet ». Sur les 57 réseaux préremplis, le trajet augmente partout : médiane +35 %, de +10 % pour la Régie Vienne Numérique à +89 % pour Deux-Sèvres Numérique, qui passe de 26 à 49 minutes.

Avant de crier à la facture qui double, une image. Votre plombier habitait à 26 minutes, il habite désormais à 49. Le déplacement vous coûte plus cher, c'est vrai. Mais il passe toujours deux heures et demie chez vous, et c'est ce temps-là qui pèse le plus lourd.

Le modèle fonctionne exactement ainsi. Une intervention, c'est 2,5 heures sur site plus 20 % de préparation, avec 1,75 technicien, à 79,25 euros de l'heure. Mon calcul : le temps technicien par intervention progresse en médiane de 4,1 %, dans une fourchette de +1,7 % à +11,2 % selon les réseaux. Au trajet médian, le coût direct d'une intervention passe d'environ 505 à 527 euros. Un trajet en hausse de 89 % ne fait pas un tarif en hausse de 89 %.

Le vrai levier est ailleurs : le nombre d'interventions. C'est là que pèse la hausse du coefficient PBO, et c'est là que chaque réseau se distinguera, selon son nombre de boîtiers, son linéaire aérien et son climat.

![Technicien fibre ouvrant un boîtier d'épissure sur poteau](https://storage.googleapis.com/wifirst-tech-blog.firebasestorage.app/images/arcep-fibre-rip-calcul-reseau-par-reseau-inline-2.png)
*Vent, neige, kilomètres de câble aérien : le modèle de l'Arcep fait entrer la météo dans le prix de la maintenance.*

## Ce qui n'a pas bougé, et pourquoi ça ne rassure qu'à moitié

Les lignes directrices restent « dépourvues de force contraignante ». Un OI qui retient une autre méthode doit la justifier. Le texte ne fixe aucune date d'application ni d'entrée en vigueur. Il vise les « contrats en cours », mais ne modifie par lui-même aucun contrat.

N'en concluez pas que rien ne bougera. Des hausses peuvent être notifiées selon les clauses existantes, et certaines l'ont déjà été. L'AOTA, qui fédère des opérateurs alternatifs servant surtout entreprises et collectivités, rapporte sur un RIP qu'elle ne nomme pas des notifications 2026 de +40 % sur le récurrent mensuel de cofinancement. Elle cite aussi +110 % sur la redevance de la liaison entre le nœud de raccordement optique et le point de mutualisation (NRO-PM), à peine plus de deux mois avant leur entrée en vigueur. Selon elle, une hausse du tarif passif se répercute aussi sur les acheteurs d'offres activées. Ces chiffres viennent d'une partie intéressée et n'ont pas été vérifiés de façon indépendante. C'est pourtant la source la plus proche de ce que vit un acheteur B2B.

Les plafonds restent dans le viseur. Les mécanismes qui maintiendraient les tarifs sous le niveau issu de l'analyse « ne seraient pas pertinents ». Le plafond fixé à 15 % au-dessus des tarifs de la zone privée « n'apparaît désormais plus justifié ». XpFibre, qui exploite les réseaux libellés « Altice France » dans le modèle, indique que ce plafond est « généralement appliqué » sur ses RIP. Mon analyse : si cette clause protège une partie de vos sites, c'est elle que l'OI cherchera à renégocier en premier.

Les paramètres financiers sont identiques. Le portage financier reste à 0,91 euro de 2015, soit 1,11 euro de 2026. Le taux de rémunération réel reste à 8 %. Les lignes cibles comptent 90 % des résidences principales, 25 % des résidences secondaires et 97 % des établissements d'au moins un salarié.

L'imposition forfaitaire sur les entreprises de réseaux (IFER) reste isolée et refacturée à chaque OC. Les enfouissements peuvent rester facturés sur devis, à détailler, le génie civil d'Orange en amont du PM reste renégociable, et le renouvellement des actifs fera l'objet d'un suivi puis d'une facturation spécifique, sans montant. Raccordements complexes et résilience restent hors MCO, l'outre-mer est traité au cas par cas, et les lignes directrices de 2015 restent applicables.

Surtout, plusieurs demandes n'ont pas été satisfaites. Ni publication des résultats réseau par réseau, demandée par l'AOTA et SFR. Ni préavis, ni lissage, ni réexamen des hausses déjà appliquées, réclamés par l'AOTA (SFR souhaitait aussi une trajectoire progressive). Ni renégociation obligatoire, exigée par les associations d'élus dans leur communiqué du 16 novembre. Dans le même lot de contributions, Bouygues Telecom jugeait le projet « manifestement illégal en l'état » et demandait sa suspension, invoquant des données d'OI non certifiées. Iliad estimait que les tarifs actuels couvraient les stricts coûts de MCO sur tous les projets « à l'exception du Jura ». Mais c'était sur le modèle d'octobre, avant la hausse des coûts de décembre.

Le calendrier politique reste chargé. Le 16 novembre, l'Avicca et Départements de France ont indiqué avoir décidé de saisir le Conseil d'État « dans les semaines à venir », avec le soutien annoncé de l'AMRF. Localtis, le 18, présentait ce recours comme conditionné à une publication en l'état. Au 31 décembre, je n'ai trouvé ni trace d'un dépôt, ni réaction de leur part à la version finale. Le 1er décembre, sept associations d'élus ont demandé au Premier ministre un comité de pilotage en janvier 2027, à l'Arcep de suspendre toute décision qui ne tiendrait pas compte des coûts réels, et un traitement du dossier avant toute restructuration du marché. Le 19 décembre, Bouygues Telecom, Free et Orange ont signé l'accord engageant de rachat de SFR (20,35 milliards d'euros), soumis notamment à l'autorisation de concurrence. Finalisation possible d'ici fin 2027 ; XpFibre est exclu du périmètre. La proposition de loi Chaize sur la péréquation, adoptée au Sénat le 8 avril 2026, a été transmise le 9 avril, sans date d'examen trouvée à l'Assemblée.

## La carte avant le budget : six gestes

On ne conteste pas une facture d'eau sans savoir combien de compteurs on possède. Avec la fin du coefficient unique, la maintenance des RIP fonctionne de la même manière : sans inventaire, pas de négociation. Voici, selon moi, la méthode.

1. **Cartographier.** Pour chaque site : la référence de la prise terminale optique (PTO), l'OI, le type d'accès. Fibre mutualisée achetée en direct (FttH), offre activée d'un grossiste, fibre entreprise sur réseau mutualisé (FttE) ou dédiée (FttO), lien dédié. En achat indirect, posez la question par écrit au fournisseur : quel RIP sous chaque lien, quelle clause de répercussion.
2. **Joindre.** Croisez cet inventaire avec la liste des 57 réseaux préremplis du modèle Arcep, via les colonnes Code OI, Code L.33-1 et Code Interop de l'onglet « Données par OI ». Ces 57 réseaux sont des RIP métropolitains financés par le Plan France Très Haut Débit. Ce n'est ni la liste des réseaux sous-tarifés, ni forcément une liste exhaustive.
3. **Qualifier la clause.** Plafond de 15 %, indexation, clause de rendez-vous, IFER facturée à part ou incluse, devis d'enfouissement, composante NRO-PM. Un détail compte : la comparaison au tarif minimum porte sur le récurrent entre PM et PTO. Une hausse sur la liaison NRO-PM ne se juge pas avec ce seul chiffre.
4. **Exiger le calcul du réseau.** Entrées du modèle, chronique sur 25 ans, tarif obtenu, facturations spécifiques déduites, puisque le double compte est explicitement à éviter. N'espérez pas le refaire seul : dans le modèle public, PBO, PM, lignes actives, locaux, linéaire aérien et appuis sont vides. Seuls le trajet, le vent, la neige et les constructions neuves sont préremplis.
5. **Provisionner en scénarios internes**, réseau par réseau, sans jamais présenter la fourchette d'octobre comme une prévision de l'Arcep.
6. **Surveiller** le recours annoncé au Conseil d'État, la suite donnée par Matignon à la demande des élus, le dossier SFR et, surtout, les clauses des nouveaux avenants.

Un indice pour l'étape 2 : l'identifiant de PTO suit le format OO-XXXX-XXXX, et la [recommandation de l'Arcep de 2013](https://en.arcep.fr/uploads/tx_gspublication/recommand-identification-lignes-FttH-avril2013.pdf) prévoit un préfixe propre au projet RIP. Mais la même recommandation précise que ce préfixe n'est pas un moyen fiable d'identifier l'exploitant. Je n'ai pas vérifié la correspondance code par code avec le Code OI du modèle. À confirmer avec l'OI ou le fournisseur.

```mermaid
flowchart LR
    A["Site client"] --> B["Référence PTO et fournisseur"]
    B --> C["RIP et OI (Code OI, L.33-1, Interop)"]
    C --> D["Clause : plafond, indexation, IFER, NRO-PM"]
    D --> E["Scénarios internes de provision"]
    C -.->|"Réseau absent des 57 préremplis"| F["Question écrite à l'OI ou au fournisseur"]
    F --> D
```

Deux zones d'exposition méritent une attention particulière. C'est ma lecture de la formule, pas un résultat publié.

La première concerne les territoires à forte proportion de résidences secondaires, littoral et montagne, là où se concentrent hôtellerie et résidences de tourisme. Au dénominateur, une résidence secondaire ne pèse que 0,25 ligne cible. À infrastructure égale, le coût par ligne y monte donc. Pour reprendre la copropriété : l'appartement occupé deux semaines par an ne compte que pour un quart de lot, et la cotisation de chacun s'en ressent.

La seconde concerne les commerces et agences, comptés parmi les 97 % d'établissements, mais dont le traitement des offres entreprise reste flou. En mars, l'Arcep excluait explicitement du champ les prestations entreprises régulées, comme le multi-accès FttH ou la garantie de temps de rétablissement (GTR) en 4 ou 10 heures. Ni le projet d'octobre ni la version finale ne reprennent cette phrase. Le texte final exclut seulement de la brique de commercialisation de gros les activités commerciales liées aux offres entreprise. Je ne tranche pas dans un sens ou dans l'autre : la question se pose contrat par contrat.

![Carte annotée d'épingles reliées à un switch et une calculatrice](https://storage.googleapis.com/wifirst-tech-blog.firebasestorage.app/images/arcep-fibre-rip-calcul-reseau-par-reseau-inline-3.png)
*Avant tout budget, savoir quel réseau public dessert chaque site.*

## Oui au principe, non à la boîte noire

Un réseau sous-financé se dégrade. Les poteaux ne se redressent pas seuls, les boîtiers arrachés par une tempête ne se remplacent pas gratuitement, et c'est l'utilisateur final qui paie l'addition en heures de coupure. Ma position n'a pas changé depuis octobre : si un RIP facture sa maintenance sous son coût réel, il faudra relever le tarif, et l'assumer.

Mais l'Arcep a fait un choix difficile à défendre. En neuf semaines, elle a retiré les deux repères qui permettaient de provisionner, relevé les coûts de panne modélisés et durci le verbe de son communiqué. Dans le même temps, elle a écarté la publication des résultats réseau par réseau, le préavis et le lissage. Elle a remplacé une règle discutable mais lisible par une méthode plus fine mais opaque. L'OI détient le calcul. L'acheteur détient la facture.

Ma ligne est simple : aucune hausse acceptée sans le calcul du réseau concerné, entrées et chronique comprises. Le texte s'y prête : toute méthode alternative doit être justifiée, et rien n'empêche de demander la méthode de l'Arcep appliquée, chiffres à l'appui, à votre réseau. Une hausse démontrée se paie. Une hausse affirmée se conteste.

D'ici là, faites la carte. En janvier, celui qui saura dire sur quels RIP reposent ses sites aura une longueur d'avance sur celui qui découvrira l'avenant dans sa boîte mail.

_Vues personnelles, pas position Wifirst._

## Sources

1. [Arcep, actualité du 18 décembre 2026 sur la fibre optique](https://www.arcep.fr/actualites/actualites-et-communiques/detail/n/fibre-optique-181226.html) — 18/12/2026
2. [Arcep, communiqué de presse (PDF)](https://www.arcep.fr/fileadmin/cru-1797516503/user_upload/65-26-version-francaise.pdf) — 18/12/2026
3. [Arcep, lignes directrices finales MCO FttH des RIP (31 p.)](https://www.arcep.fr/uploads/tx_gspublication/lignes-directrices_mco-ftth-rip_dec2026.pdf) — 18/12/2026
4. [Arcep, document d'accompagnement du modèle de coûts (final)](https://www.arcep.fr/uploads/tx_gspublication/document-accompagnement_modele_couts_mco-ftth-rip_dec2026.pdf) — 12/2026
5. [Arcep, modèle de coûts final (xlsx)](https://www.arcep.fr/uploads/tx_gspublication/modele_couts_mco-ftth-rip_dec2026.xlsx) — 12/2026
6. [Arcep, projet de lignes directrices soumis à consultation](https://www.arcep.fr/uploads/tx_gspublication/consultation-ld-mco-rip-octobre2026.pdf) — 15/10/2026
7. [Arcep, modèle de coûts d'octobre (xlsx)](https://www.arcep.fr/uploads/tx_gspublication/Modele_couts_MCO-octobre2026.xlsx) — 10/2026
8. [Arcep, communiqué d'octobre (PDF)](https://www.arcep.fr/fileadmin/cru-1790833284/user_upload/51-26-version-francaise.pdf) — 15/10/2026
9. [Arcep, réponses publiques à la consultation (zip)](https://www.arcep.fr/uploads/tx_gspublication/contributions-consultation-ld-mco-rip_dec2026.zip) — 11/2026
10. [Arcep, version anglaise du communiqué](https://en.arcep.fr/news/press-releases/view/n/optical-fibre-181226.html)
11. Contributions AOTA, Orange, SFR, Bouygues Telecom, Iliad, XpFibre et Avicca, disponibles dans l'archive de la source 9
12. [Univers Freebox, l'Arcep revoit ses calculs mais maintient le cap](https://www.universfreebox.com/article/603268/fibre-en-zone-rurale-free-orange-sfr-et-bouygues-telecom-pourraient-devoir-payer-plus-cher-larcep-revoit-ses-calculs-face-aux-critiques-mais-maintient-le-cap) — 21/12/2026 ; complément : [Alloforfait](https://alloforfait.fr/actualites/156418-fibre-arcep-tarifs-de-gros-entretien-reseaux-publics.html)
13. [Localtis, les élus veulent contester la grille de l'Arcep devant le Conseil d'État](https://localtis.banquedesterritoires.fr/bibliotheque-des-actualites/tarifs-des-rip-les-elus-veulent-contester-la-grille-de-larcep-devant-le-conseil-detat) — 18/11/2026 ; [communiqué de l'Avicca et des associations d'élus](https://avicca.org/article/les-associations-delus-denoncent-un-modele-de-couts-qui-vise-deteriorer-la-sante-financiere) — 16/11/2026
14. [Avicca, lettre des sept associations d'élus au Premier ministre](https://www.avicca.org/article/les-associations-delues-demandent-au-premier-ministre-de-sauver-la-fibre-optique-en-zone) — 01-02/12/2026
15. [Univers Freebox, rachat de SFR : signature des accords](https://www.universfreebox.com/article/603161/rachat-de-sfr-cest-officiel-free-orange-et-bouygues-telecom-signent-deux-accords-decisifs) — 19/12/2026
16. [Sénat, synthèse du rapport sur la proposition de loi Chaize](https://www.senat.fr/rap/l25-502/l25-502-syn.pdf) — 04/2026 ; [compte rendu de la séance d'adoption](https://www.senat.fr/cra/s20260408/s20260408_6.html) ; [dossier Assemblée nationale](https://www.assemblee-nationale.fr/dyn/17/dossiers/DLR5L17N53369)
17. [Arcep, recommandation sur l'identification des lignes FttH](https://en.arcep.fr/uploads/tx_gspublication/recommand-identification-lignes-FttH-avril2013.pdf) — 04/2013
18. [Arcep, consultation de mars 2026](https://www.arcep.fr/uploads/tx_gspublication/consultation-mco-rip_mars2026.pdf) — 24/03/2026
