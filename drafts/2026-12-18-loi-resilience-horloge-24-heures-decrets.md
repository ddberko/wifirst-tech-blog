## Un samedi, 23 h 40 : à quelle minute avez-vous su ?

Un samedi soir, 23 h 40. Dans un centre de supervision réseau, l'ingénieur d'astreinte voit des bornes Wi-Fi décrocher dans un hôpital, puis dans deux hôtels, puis dans une résidence étudiante. Coupure électrique, firmware défaillant, attaque ? Il ne le sait pas encore. Jusqu'ici, une seule question comptait : combien de temps pour rétablir le service.

Depuis le 15 décembre, une seconde question est sur la table : à quelle minute avons-nous su ? Ce jour-là, le Sénat a adopté définitivement le projet de loi dit Résilience, par 342 voix contre 1. Il transpose notamment la directive européenne NIS 2 (sécurité des réseaux et des systèmes d'information). Et il fait de la prise de connaissance d'un incident important le top départ d'un compte à rebours : 24 heures pour prévenir l'Agence nationale de la sécurité des systèmes d'information (ANSSI).

Le périmètre change d'échelle : environ 500 organisations régulées hier, environ 15 000 demain selon Le Monde Informatique, près de 18 000 selon La Chaîne parlementaire. Hôpitaux, opérateurs télécoms, établissements de recherche. Et, par ricochet, ceux qui opèrent leurs réseaux.

La France arrive en retard : la transposition était due le 17 octobre 2024, et la Commission européenne a décidé en juillet de saisir la Cour de justice de l'Union européenne. Mais adoptée ne veut pas dire applicable. Ma thèse : la vraie échéance n'est pas la fin 2028 qui circule, c'est la parution des décrets qui diront ce qu'est un incident important. D'ici là, l'avantage ira à ceux qui ont déjà une procédure d'astreinte testée et des contrats prêts.

## Trois horloges, un seul top départ

D'abord, la chronologie, qui circule parfois déformée. La commission mixte paritaire (CMP), qui réunit députés et sénateurs pour bâtir un compromis, a trouvé un accord sur un texte commun le 10 décembre, enregistré au Sénat sous le n° pjl26-267 [1][5]. Chaque chambre a ensuite voté ce texte en séance : l'Assemblée nationale le 14 décembre, par 230 voix contre 58, puis le Sénat le lendemain [2][3].

```mermaid
flowchart TD
    subgraph ACQUIS["Acquis au 18 décembre 2026"]
        A["12 mars 2025 : Sénat, 1re lecture"] --> B["17 novembre 2026 : Assemblée, 1re lecture"]
        B --> C["10 décembre 2026 : accord de la CMP sur un texte commun"]
        C --> D["14 décembre 2026 : l'Assemblée adopte le texte, 230 voix contre 58"]
        D --> E["15 décembre 2026 : le Sénat adopte, 342 voix contre 1"]
    end
    subgraph ATTENTE["Conditionnel, sans date confirmée"]
        F["Promulgation : date à confirmer"] --> G["Décrets : incident important, enregistrement, référentiel"]
        G --> H["Fin 2028 : objectif annoncé, pas échéance légale"]
    end
    E -.-> F
    style E fill:#12324a,stroke:#00a8cc,stroke-width:2px,color:#fff
    style F fill:#3a2b2b,stroke:#cc6600,stroke-dasharray: 5 5,color:#fff
    style G fill:#3a2b2b,stroke:#cc6600,stroke-dasharray: 5 5,color:#fff
    style H fill:#3a2b2b,stroke:#cc6600,stroke-dasharray: 5 5,color:#fff
```

Pour un centre de supervision réseau (NOC, pour Network Operations Center), l'article qui compte est le 17. Il installe trois horloges [1] :

- **24 heures.** Notification initiale à l'ANSSI « sans retard injustifié et au plus tard vingt-quatre heures après avoir eu connaissance de l'incident important ».
- **72 heures.** Notification intermédiaire, comptée depuis la même prise de connaissance : première évaluation de la gravité et de l'impact, indicateurs de compromission s'ils sont disponibles.
- **Un mois.** Rapport final « au plus tard un mois après la notification intermédiaire », si l'incident est traité. Sinon, rapport d'avancement à un mois, puis rapport final dans le mois qui suit le traitement.

Deux détails pèsent plus lourd que les chiffres. Les horloges de 24 et 72 heures partent de la prise de connaissance, pas du début de l'incident : l'horodatage de ce moment devient une pièce du dossier. Et le rapport final se compte depuis la notification intermédiaire. Le raccourci du rapport final à un mois de l'incident est donc approximatif. En consommant toute la marge des 72 heures, on arrive à un mois et trois jours.

Le texte ne s'arrête pas au régulateur. L'article 17 III impose de prévenir sans retard injustifié les destinataires des services quand un incident important les touche directement : extraction de données sensibles, accès non autorisé susceptible de leur causer une perturbation grave. En cas de vulnérabilité critique, il faut aussi leur communiquer les mesures ou corrections à appliquer. Pour un opérateur, ces destinataires ont un nom : l'hôpital, la chaîne hôtelière, le gestionnaire de résidences.

Troisième flux, souvent oublié : il n'y a pas de guichet unique. L'article 17 V prévoit que l'ANSSI informe la Commission nationale de l'informatique et des libertés (CNIL) des incidents susceptibles d'entraîner une violation de données personnelles. Mais, comme le souligne Leto, notifier l'ANSSI ne vaut pas notification à la CNIL [6]. Deux déclarations distinctes, donc.

Enfin, le texte a des dents. La loi distingue entités essentielles et entités importantes, selon le secteur et la taille. L'article 37 plafonne les amendes à 10 M€ ou 2 % du chiffre d'affaires annuel mondial hors taxes pour les premières, 7 M€ ou 1,4 % pour les secondes, le plus élevé des deux montants étant retenu. Pour les seules entités essentielles, une interdiction temporaire d'exercer des responsabilités de direction est possible si les mesures d'exécution restent sans effet. Deux garde-fous tempèrent le tableau : si les mêmes manquements valent aussi une amende de la CNIL au titre du RGPD, la commission des sanctions ne peut pas prononcer d'amende administrative en plus, et la sanction est modulée selon la gravité, le comportement et la bonne foi [1].

## Une alarme dont on n'a pas encore réglé le détecteur

Imaginez un règlement incendie qui fixe à la minute près le délai d'évacuation, mais renvoie à plus tard le réglage du détecteur de fumée. Vous savez combien de temps vous aurez pour sortir. Vous ignorez quelle quantité de fumée fera sonner l'alarme. C'est exactement la situation de la loi Résilience.

L'article 17 définit l'incident important en termes généraux : perturbation opérationnelle grave des services ou pertes financières significatives, ou bien dommages matériels, corporels ou moraux considérables causés à d'autres personnes. Mais son paragraphe VI renvoie à un décret en Conseil d'État les critères d'appréciation et la procédure [1]. Le seuil qui déclenche l'horloge n'est donc pas encore connu.

Traduisez en exploitation. Une coupure de quarante minutes sur trente hôtels est-elle *grave* ? Un accès non autorisé à un contrôleur Wi-Fi, sans exfiltration constatée, déclenche-t-il le chrono ? Personne ne peut répondre aujourd'hui avec certitude.

Ce n'est pas le seul renvoi. Les articles 7 III (sous-secteurs et types d'entités), 12 (informations à transmettre à l'ANSSI pour établir la liste des entités), 14 et 15 (objectifs de sécurité, référentiel, équivalences) dépendent eux aussi de décrets [1]. Clubic évoque une trentaine de décrets au total [2]. Aucune date de publication n'a été annoncée, relèvent Le Monde Informatique et IT-Connect [3][4].

Reste la fameuse fin 2028. Selon Clubic, c'est l'horizon de conformité complète évoqué par le gouvernement [2]. Un objectif annoncé, donc, pas une échéance légale : je n'ai trouvé dans le texte de la CMP aucune date d'entrée en vigueur propre au titre consacré à NIS 2. Attention au piège. Le texte contient bien un 2028, mais il concerne le volet DORA (Digital Operational Resilience Act, la résilience opérationnelle numérique du secteur financier) : 1er janvier 2028 pour les sociétés de financement [1]. Rien à voir avec votre NOC.

Même la promulgation n'est pas acquise à l'heure où j'écris. Clubic l'attend dans la quinzaine, sauf saisine du Conseil constitutionnel [2] ; au 18 décembre, aucune source ne confirme ni l'une ni l'autre. Et la durée du temps d'adaptation que l'ANSSI laissera aux assujettis n'est pas connue.

![INLINE 1](https://storage.googleapis.com/wifirst-tech-blog.firebasestorage.app/images/loi-resilience-horloge-24-heures-decrets-inline-1.png)
*Une loi votée, des décrets en pointillé : tant qu'ils ne sont pas publiés, le seuil qui déclenche l'horloge reste inconnu.*

## Opérateur Wi-Fi : l'obligation entre par deux portes

> Lecture d'ingénieur, pas avis juridique : chaque qualification se valide avec un juriste, et souvent après les décrets.

Première porte : le statut d'opérateur. L'article 7 range l'infrastructure numérique et la gestion des services TIC (technologies de l'information et de la communication) parmi les secteurs hautement critiques. Pour les opérateurs de communications électroniques, la règle est nette (articles 8 3° et 9 2°) : entité essentielle à partir de 50 personnes, ou si le chiffre d'affaires annuel et le total du bilan dépassent chacun 10 M€ ; entité importante dans tous les autres cas [1]. À ma lecture, la petite taille ne fait donc pas sortir un opérateur du périmètre. Elle le fait changer de catégorie. Je ne me prononce pas ici sur la qualification d'une entreprise en particulier, Wifirst comprise.

L'article 39 envoie un second signal, plus discret. Il modifie l'article L. 33-1 du code des postes et des communications électroniques : retrait de la mention des obligations de notification d'incident, ajout d'un renvoi aux prescriptions de sécurité de la nouvelle loi [1]. Ma lecture, à faire confirmer : le régime de notification des opérateurs télécoms bascule sur la loi Résilience, et les procédures existantes sont à réaligner sur l'article 17.

Seconde porte : les clients, et là, la carte est contrastée. L'hôtellerie, le commerce de détail et les résidences étudiantes n'apparaissent pas dans les listes sectorielles de l'article 7. Deux réserves tout de même : le décret qui précisera les sous-secteurs, et le pouvoir du Premier ministre de désigner une entité quelle que soit sa taille (article 10).

La santé, elle, y figure en toutes lettres. Les établissements publics de santé sont visés au-delà de seuils d'effectifs ou financiers (essentiels à partir de 250 personnes, importants dès 50), tout comme les établissements de santé privés d'intérêt collectif [1]. Le sort des cliniques privées à but lucratif dépendra, à mon sens, du décret de l'article 7 III. Les établissements d'enseignement menant des activités de recherche entrent aussi dans le champ, sans qu'on puisse en déduire quoi que ce soit pour une résidence étudiante.

D'où ma conclusion : pour un opérateur de Wi-Fi managé, l'obligation arrive autant par son propre statut que par les contrats de ses clients régulés. Un hôpital soumis à la loi devra encadrer ses sous-traitants dont l'intervention touche à la sécurité, et il le fera par écrit. La chaîne hôtelière ne vous demandera peut-être rien. Le centre hospitalier, si.

## Le runbook s'écrit avant le décret

Personne ne répète l'évacuation le jour où le détecteur de fumée est enfin réglé. On la répète avant, avec un seuil provisoire, et on ajuste ensuite. C'est l'état d'esprit à adopter pour le runbook, cette procédure pas à pas que suit l'équipe d'astreinte quand l'écran passe au rouge.

![INLINE 2](https://storage.googleapis.com/wifirst-tech-blog.firebasestorage.app/images/loi-resilience-horloge-24-heures-decrets-inline-2.png)
*24 heures, 72 heures, un mois : les deux premières horloges partent de la prise de connaissance, la troisième de la notification intermédiaire.*

Voici le socle minimal que je recommande. Rien de tout cela n'est exigé tel quel par le texte ; tout cela sert à tenir ses délais.

1. **Un T0 horodaté et incontestable.** Puisque l'horloge part de la prise de connaissance, il faut une trace immuable de qui a su quoi, et quand : un champ obligatoire du ticket, pas un commentaire libre.
2. **Une grille de pré-qualification interne.** En attendant le décret, traduire la définition de l'article 17 I en seuils maison : sites touchés, durée, nature des clients (santé en tête), indices de compromission. Elle sera imparfaite. Une grille qu'on recalibre vaut mieux qu'un débat improvisé à minuit.
3. **Trois gabarits prêts à l'emploi**, pour les notifications initiale et intermédiaire et pour le rapport final, pré-remplis avec tout ce qui ne change pas : contacts, périmètre, architecture.
4. **Une cartographie services, clients, contacts**, qui alimente l'information des clients (article 17 III) et la liste des destinataires que l'article 17 IV permet de communiquer à l'ANSSI.
5. **Un flux CNIL séparé**, déclenché dès qu'une donnée personnelle peut être en jeu.
6. **Une chaîne de décision nocturne.** Qui valide l'envoi à 3 h du matin un dimanche ? Si la réponse est *le DG, quand il sera joignable*, vous avez un problème de 24 heures.
7. **Un exercice à blanc chronométré**, avec au moins un sous-traitant dans la boucle.

Le schéma ci-dessous traduit l'article 17 en logique d'astreinte. La détection peut venir du NOC comme du SOC (Security Operations Center, le centre de supervision sécurité) ; l'important est que les deux convergent vers un T0 unique.

```mermaid
flowchart TD
    A["Détection NOC / SOC"] --> B{"Incident important ?<br/>grille interne en attendant le décret"}
    B -->|"Non"| C["Traitement standard et traçabilité"]
    B -->|"Oui"| D["T0 : prise de connaissance horodatée"]
    D --> E["24 h max : notification initiale à l'ANSSI"]
    D --> F["Sans retard injustifié : information des clients directement touchés, art. 17 III"]
    D --> G["Flux CNIL séparé si données personnelles"]
    E --> H["72 h max après T0 : notification intermédiaire<br/>gravité, impact, indicateurs de compromission"]
    H --> I{"Incident traité ?"}
    I -->|"Oui"| J["1 mois max après la notification intermédiaire : rapport final"]
    I -->|"Non"| K["1 mois : rapport d'avancement<br/>puis rapport final 1 mois après traitement"]
    style D fill:#12324a,stroke:#00a8cc,stroke-width:2px,color:#fff
    style E fill:#4a2b2b,stroke:#cc0000,stroke-width:2px,color:#fff
```

L'étape la plus sous-estimée, c'est la marche des 72 heures. Fournir une évaluation de gravité et d'impact, avec des indicateurs de compromission, suppose que les journaux des contrôleurs Wi-Fi, des serveurs d'authentification et des pare-feux soient déjà centralisés et interrogeables. Si votre premier réflexe en cas d'incident consiste à demander un accès à la console d'un fournisseur, vous avez déjà perdu une demi-journée.

## Sous-traitance : chaque maillon mange une part des 24 heures

Un service de Wi-Fi managé est lui-même une chaîne : un opérateur de collecte pour la connectivité, une plateforme cloud pour piloter les bornes, un constructeur pour le matériel et son firmware. Parfois aussi un installateur, ou un prestataire de supervision de nuit.

Le législateur l'a vu. L'article 14 exige des mesures qui assurent la protection et la résilience des réseaux et des systèmes d'information, « y compris en cas de recours à la sous-traitance lorsque celle-ci a une implication sur la sécurité », « les rôles et les responsabilités de chacun devant être précisés au préalable » [1]. Au préalable. Pas pendant l'incident, et certainement pas au débrief.

Mon analyse : chaque heure qu'un sous-traitant met à vous prévenir est une heure de moins pour qualifier, décider et notifier. Quatre clauses me paraissent prioritaires :

- **Remontée d'incident en quelques heures**, bien en deçà des 24 heures, avec un contenu minimal défini à l'avance : périmètre, premiers indicateurs, actions engagées.
- **Contacts d'astreinte nominatifs**, joignables jour et nuit, des deux côtés du contrat.
- **Signalement des vulnérabilités critiques par le constructeur** : l'article 17 III prévoit de communiquer aux clients les mesures ou corrections à appliquer, et on ne relaie pas ce qu'on ignore.
- **Répartition des rôles avec le client régulé.** Quand l'incident de l'opérateur devient aussi celui de l'hôpital, qui notifie quoi, et à qui ? Deux déclarations contradictoires au régulateur, c'est le pire scénario.

![INLINE 3](https://storage.googleapis.com/wifirst-tech-blog.firebasestorage.app/images/loi-resilience-horloge-24-heures-decrets-inline-3.png)
*De l'opérateur de collecte au constructeur de bornes, chaque maillon doit savoir, avant l'incident, qui prévient qui et en combien de temps.*

Un mot sur ce que la CMP a retiré. Selon Leto, elle a supprimé l'énumération des politiques à mettre en place et le réexamen annuel de la politique de sécurité de la chaîne d'approvisionnement, jugés comme de la surtransposition [6]. L'article 14 bis figure d'ailleurs comme supprimé dans le texte final [1]. Ne vous y trompez pas : moins de formalisme dans la loi ne signifie pas moins d'exigences dans les contrats de vos clients régulés. L'hôpital qui doit montrer qu'il encadre ses sous-traitants vous enverra probablement ses propres annexes.

## Une feuille de route à jalons, pas à dates

Le calendrier dépend de textes non publiés : je raisonne donc en jalons conditionnels, toutes dates à confirmer au Journal officiel.

| Jalon | Déclencheur | Action |
|---|---|---|
| Maintenant | Aucun, rien à attendre | Runbook v1, grille interne, premier exercice à blanc, revue des contrats de sous-traitance, pré-enregistrement volontaire auprès de l'ANSSI |
| Promulgation | Publication au Journal officiel, date à confirmer | Relire la version promulguée, vérifier une éventuelle décision du Conseil constitutionnel |
| Décret de l'article 17 VI | Critères de l'incident important et procédure | Recaler la grille, mettre à jour les gabarits, rejouer l'exercice |
| Décrets des articles 7 III et 12 | Sous-secteurs, informations à transmettre | Confirmer la qualification avec un juriste, s'enregistrer |
| Décrets des articles 14 et 15 | Référentiel et équivalences | Mesurer l'écart, choisir un référentiel équivalent ou viser un label |
| Fin 2028 | Objectif annoncé, pas échéance légale | Conformité complète visée |

Le pré-enregistrement auprès de l'ANSSI est ouvert depuis le 24 novembre 2025 [4], sur une base volontaire, aujourd'hui via MesServicesCyber ; l'agence précise que les textes peuvent encore évoluer [7]. L'enregistrement deviendra obligatoire avec la publication des décrets, ce que l'article 12 rend cohérent [1][4].

Pour le référentiel, on n'avance pas à l'aveugle. L'ANSSI a publié le 17 mars 2026 le ReCyF (Référentiel Cyber France), en version de travail 2.5 [7]. Elle le présente comme destiné à devenir le socle de la réglementation cyber française, avec des ajustements possibles après les débats parlementaires. Ses moyens restent par défaut facultatifs, mais les futurs assujettis qui l'appliquent pourront s'en prévaloir lors d'un contrôle, selon Le Monde Informatique [3]. L'article 15 va dans le même sens : on pourra se prévaloir du référentiel ou d'un équivalent, et un label de confiance vaudra présomption de conformité jusqu'à preuve du contraire [1]. Un document de travail, donc. Mais la meilleure boussole disponible.

## Ma position : n'attendez pas le décret pour décrocher

Le décret dira quand l'alarme doit sonner. Il ne dira pas qui décroche.

Regardez ce qui prend du temps dans tout ce qui précède. Renégocier des contrats de sous-traitance, ce sont des mois de cycles juridiques et achats. Centraliser des journaux sur un parc multi-constructeurs, c'est un chantier d'architecture. Installer une chaîne de décision qui fonctionne un dimanche à 3 h, c'est de l'organisation, et surtout de la culture. Aucun de ces chantiers ne dépend des seuils du décret. Le seul élément qui en dépend vraiment, la grille de qualification, est aussi le moins coûteux à recalibrer.

Ceux qui attendent la fin 2028 confondent un horizon politique avec une échéance opérationnelle. Ceux qui attendent les décrets font un pari plus subtil, mais tout aussi risqué : ils misent sur un délai d'adaptation dont personne ne connaît la durée. Dans les deux cas, ils découvriront leurs angles morts pendant un vrai incident, avec un vrai chrono.

342 voix contre 1, c'est un consensus politique. Le consensus opérationnel, lui, se construit dans un NOC, pendant un exercice que personne n'a envie de faire un mardi après-midi. Faites-le maintenant, tant qu'une erreur ne coûte qu'un débrief.

---

_Vues personnelles, pas position Wifirst._

## Sources

1. Sénat, texte élaboré par la commission mixte paritaire (pjl26-267), 10 décembre 2026 : https://www.senat.fr/leg/pjl26-267.pdf
2. Clubic, « Loi NIS 2 adoptée : incident ANSSI en 24 heures, amendes… », 16 décembre 2026 : https://www.clubic.com/actualite-644665-loi-nis-2-adoptee-incident-anssi-24-heures-amendes.html
3. Le Monde Informatique, « NIS 2 : la France adopte enfin son projet de loi sur la cybersécurité », 16 décembre 2026 : https://www.lemondeinformatique.fr/it-direction/nis-2-la-france-adopte-enfin-son-projet-de-loi-sur-la-cybersecurite
4. IT-Connect, « NIS 2 : loi Résilience adoptée », décembre 2026 : https://www.it-connect.fr/nis-2-loi-resilience-adoptee/
5. LCP, « Cybersécurité : vers l'adoption définitive du projet de loi cyber-résilience », mis à jour le 14 décembre 2026 : https://lcp.fr/actualites/cybersecurite-vers-l-adoption-definitive-du-projet-de-loi-cyber-resilience-446624
6. Leto, « NIS 2 : la loi Résilience sort de la CMP… », décembre 2026 : https://www.leto.legal/news/nis-2-loi-resilience-cmp-texte-adopte-assemblee-14-decembre-2026
7. ANSSI, MesServicesCyber, page NIS 2 : https://messervices.cyber.gouv.fr/nis2
