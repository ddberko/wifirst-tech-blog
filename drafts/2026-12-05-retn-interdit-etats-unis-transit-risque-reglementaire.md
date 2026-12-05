## Trente et un jours, et pas une ligne d'explication

Trente et un jours. C'est l'écart entre la publication d'un avis officiel américain, le 1er décembre 2026, et l'heure à laquelle un opérateur international de fibre et de transit doit avoir cessé de servir ses clients américains. L'opérateur s'appelle RETN. Il revendique plus de 1 000 clients, environ 142 000 kilomètres de fibre et plus de 1 010 points de présence dans 45 pays et territoires. Le texte qui le vise dit quoi couper, quand, et ce qu'il en coûte de ne pas le faire. Il ne dit pas pourquoi.

Pour un DSI de la distribution, de l'hôtellerie ou de la santé, RETN est sans doute un nom inconnu. C'est exactement le sujet. Les opérateurs de transit, ces réseaux de gros qui relient les fournisseurs d'accès au reste d'Internet, forment l'étage invisible de la connectivité. On les choisit sur la latence, la capacité et le prix. On les surveille sur la disponibilité. Presque personne ne les inscrit dans un registre des risques réglementaires.

C'est ce réflexe que la décision américaine rend obsolète. Un fournisseur d'amont (un « upstream », dans le jargon des opérateurs) peut désormais sortir d'un marché en un mois, sur décision d'une autorité, sans motif public. La question utile n'est donc pas « RETN est-il fiable ? ». Elle est plus inconfortable : si mon propre fournisseur de transit tombait demain sous le coup d'un tel avis, saurais-je seulement mesurer ma dépendance à son égard ?

## Ce que dit l'avis, et ce qu'il tait

Les faits d'abord, parce qu'ils sont nets. Le vendredi 27 novembre 2026 à 16h15, heure de Washington, le Bureau of Industry and Security (BIS) dépose un avis au Federal Register, le journal officiel fédéral. Le BIS est l'agence du département du Commerce chargée des contrôles technologiques. Son bureau ICTS (Information and Communications Technology and Services) peut interdire les transactions qu'il juge dangereuses pour les réseaux américains.

L'avis, une « Notice of Final Determination » référencée ICTS-2025-006, vise RETN US LLC. Il est signé par Jeffrey I. Kessler, Under Secretary for Industry and Security, et publié le 1er décembre ([Federal Register, FR Doc 2026-24367](https://public-inspection.federalregister.gov/2026-24367.pdf)). Son périmètre dépasse la seule filiale américaine : il couvre RETN US LLC « ainsi que tous ses affiliés, filiales et sociétés mères », de même que ses successeurs et ayants droit. Quatre familles de services deviennent interdites aux États-Unis ou avec des « personnes américaines » :

1. **La connectivité Internet** : transit IP, peering, accès distant à des points d'échange (IX), services BGP.
2. **Les réseaux privés** : liaisons point-à-point, Ethernet privé.
3. **Le cloud et l'interconnexion de datacenters**, colocation comprise.
4. **L'atténuation des attaques par déni de service distribué (DDoS)**, y compris le filtrage et la surveillance du trafic.

Le calendrier ne laisse aucune marge. RETN devait prévenir ses clients « personnes américaines » au plus tard le mercredi 2 décembre à 00h00, heure de l'Est américain. Au 1er janvier 2027 à 00h00, tout s'arrête : services, nouvelles transactions, intégration des produits RETN visés dans une offre américaine. Les équipements fournis ou installés sur un réseau américain, « directement ou via des tiers », doivent avoir été retirés, preuves de conformité à remettre au BIS par RETN le jour même, avant 10h00. Seule exclusion, glissée en note de bas de page : les éventuels câbles sous-marins de RETN qui relèvent de la FCC, le régulateur américain des télécoms.

```mermaid
flowchart LR
    A["27 nov. 2026, 16h15<br/>Dépôt de l'avis<br/>FR Doc 2026-24367"] --> B["1er déc. 2026<br/>Publication au Federal Register"]
    B --> C["2 déc. 2026, 00h00<br/>RETN notifie ses clients<br/>personnes américaines<br/>(copie au BIS sous 1 jour)"]
    C --> D["1er janv. 2027, 00h00<br/>Fin des transactions visées<br/>Retrait des équipements<br/>Fin des services"]
    D --> E["1er janv. 2027, 10h00<br/>Preuves de conformité<br/>remises au BIS"]
```
*Le calendrier de l'avis ICTS-2025-006, en heure de l'Est américain (l'avis écrit « EDT », alors que Washington est en heure d'hiver, EST, le 2 décembre et le 1er janvier). Entre la publication et la coupure : trente et un jours.*

Reste ce que le texte ne dit pas. La base légale est citée : l'IEEPA (International Emergency Economic Powers Act), le décret présidentiel 13873 de mai 2019 et l'article 791.109 du titre 15 du Code of Federal Regulations. Le BIS estime que les transactions impliquant RETN présentent des « risques indus et inacceptables » au sens de ce décret. Point final. Aucun fait, aucun incident, aucun pays n'est nommé ([SDxCentral](https://www.sdxcentral.com/news/us-bars-retn-from-transit-peering-and-data-center-interconnections/)). Les hypothèses qui circulent dans la presse restent des hypothèses. Je n'en reprendrai aucune ici.

Ce silence n'est pas un accident de procédure. Le règlement qui encadre le dispositif ([15 CFR part 791](https://www.ecfr.gov/current/title-15/subtitle-B/chapter-VII/subchapter-D/part-791)) autorise le secrétaire au Commerce à s'appuyer sur des informations classifiées, tout en exigeant une décision finale publiée non classifiée. En cas de contentieux, un juge peut examiner ces éléments à huis clos. Un avis sans motif public n'est pas un raté : c'est une possibilité prévue par le cadre.

RETN conteste. L'opérateur juge la décision « wrongful », fondée sur des « inexactitudes factuelles » à la « motivation inconnue », et annonce qu'il usera de toutes les voies de droit tout en respectant l'obligation de notification ([W.Media](https://w.media/?p=45755), [Next](https://next.ink/271036/les-etats-unis-ordonnent-a-loperateur-retn-de-debrancher-ses-equipements-reseaux/)). Il se présente comme une société britannique respectueuse des sanctions américaines, britanniques et européennes, aux opérations américaines « très limitées » ([Developing Telecoms](https://developingtelecoms.com/telecom-technology/optical-fixed-networks/21208-retn-required-to-cease-operations-in-us.html)) : des points de présence à Ashburn, Los Angeles, Miami et New York ([SDxCentral](https://www.sdxcentral.com/news/us-bars-retn-from-transit-peering-and-data-center-interconnections/)).

Le précédent Kaspersky aide à calibrer. En juin 2024, la première décision finale de ce dispositif visait l'éditeur antivirus. Le BIS avait alors publié des motifs détaillés, laissé plus de trois mois de transition et précisé que l'usage interne continu ne serait pas pénalisé ([BIS](https://www.bis.gov/press-release/commerce-department-prohibits-russian-kaspersky-software-u.s.-customers)). Pour RETN : aucun motif publié, un mois entre publication et coupure, et un retrait physique d'équipements. On peut constater l'écart. On ne peut pas en déduire les raisons.

## Qui est lié, qui est seulement exposé

Le texte engage deux catégories d'acteurs. RETN et ses successeurs, d'abord. Ses contreparties « personnes américaines », ensuite : le règlement prohibe le fait d'être partie à une transaction interdite, d'y prêter la main ou de chercher à la contourner. Les sanctions peuvent être civiles ou pénales. Au civil, le plafond est le plus élevé de deux montants : 250 000 USD (somme revalorisée chaque année) ou le double de la transaction. Au pénal, pour une violation délibérée, l'amende peut atteindre 1 million USD et, pour une personne physique, vingt ans d'emprisonnement.

Un opérateur européen sans attache américaine n'est pas, à notre lecture, visé par le texte. Mais la notion de « personne américaine » est plus large qu'on ne le croit. Elle englobe les citoyens et résidents permanents américains, les entités de droit américain, et toute personne se trouvant sur le sol des États-Unis. Un client dont la maison mère est américaine, une filiale outre-Atlantique, une baie en colocation à Ashburn : chacun de ces points de contact peut transformer une affaire « américaine » en dossier de conformité pour une entreprise française. Dès qu'une exposition réelle apparaît, l'avis d'un juriste n'est pas une option.

Le piège le plus sérieux se cache dans trois mots : « via des tiers ». Un fournisseur d'accès distant à un IX, un revendeur de longueurs d'onde optiques ou un prestataire d'interconnexion de datacenters (DCI) peut très bien s'appuyer sur des liaisons RETN sans que votre contrat le mentionne. Vous n'avez rien signé avec RETN. RETN est pourtant dans votre chaîne.

```mermaid
flowchart TD
    A["Votre réseau"] --> B{"Contrat direct avec une entité du groupe RETN ?<br/>transit, IX distant, DCI, waves, colocation, DDoS"}
    B -- oui --> C{"Vous ou la contrepartie<br/>êtes une personne américaine ?"}
    C -- oui --> D["Transaction visée au 1er janvier 2027<br/>Plan de sortie et avis juridique"]
    C -- non --> E["Pas visé par le texte, à notre lecture<br/>Risque commercial et contractuel à évaluer"]
    B -- non --> F{"Groupe RETN dans vos AS paths<br/>via un upstream ou un IX ?"}
    F -- oui --> G["Dépendance indirecte<br/>Observer, documenter, clause upstream"]
    F -- non --> H["Vérifier l'underlay des tiers<br/>revendeurs de waves, IX distant, DCI"]
```
*Arbre d'exposition proposé à titre d'analyse : il ne remplace ni le texte officiel ni un avis juridique.*

Une hypothèse, assumée comme telle : « utilisez-vous RETN, directement ou indirectement ? » va devenir une ligne standard des questionnaires de sécurité envoyés par les clients liés aux États-Unis. Mieux vaut avoir la réponse avant la question.

## Lire son AS path comme un bordereau de suivi

Une image aide à saisir le problème. Vous confiez vos colis à un transporteur national. Celui-ci sous-traite le trajet Lyon–Milan à un routier dont vous ignorez le nom. Le jour où ce routier perd sa licence, vos colis prennent un détour ou restent à quai, et vous découvrez son existence par le retard. Le transit IP fonctionne exactement ainsi. Votre fournisseur vous vend l'accès à Internet ; derrière lui, d'autres réseaux portent vos paquets, et leurs noms ne figurent sur aucun bon de commande.

Ils figurent en revanche dans vos tables de routage. Chaque réseau d'Internet porte un numéro, l'ASN (Autonomous System Number). Chaque route échangée via BGP (Border Gateway Protocol, le protocole par lequel les réseaux s'annoncent mutuellement leurs destinations) transporte la liste des ASN traversés : l'AS path. C'est votre bordereau de suivi.

Côté RETN, les registres établissent deux faits. AS9002 appartient à RETN Limited et relève du RIPE NCC, le registre européen des ressources Internet ([RIPEstat](https://stat.ripe.net/data/as-overview/data.json?resource=AS9002)). AS14947 appartient à RETN US LLC, l'entité nommée par l'avis, et relève de l'ARIN, son homologue nord-américain. Ce second réseau origine le bloc 209.46.48.0/22, et son unique voisin IPv4 observé est AS9002 ([HE, AS14947](https://bgp.he.net/AS14947)).

Les volumes donnent l'échelle. Au 5 décembre, l'outil BGP de Hurricane Electric voyait AS9002 originer seulement 27 préfixes, mais en annoncer ou en relayer 74 058 (65 937 en IPv4, 8 121 en IPv6). Il recensait 3 008 pairs BGP et une présence sur 25 points d'échange ([HE BGP Toolkit](https://bgp.he.net/AS9002)). Ces compteurs bougent chaque jour : prenez-les comme un instantané daté. L'ordre de grandeur, lui, est parlant. RETN pèse peu comme origine, beaucoup comme transporteur.

La même base recense 15 ASN au nom de RETN, dont six au Royaume-Uni, un aux États-Unis et les autres du Caucase au Japon ([HE, recherche « retn »](https://bgp.he.net/search?search%5Bsearch%5D=retn&commit=Search)). Le MANRS (Mutually Agreed Norms for Routing Security, programme communautaire de bonnes pratiques de routage) rattache de son côté AS9002, AS29470 et AS198947 à RETN ([MANRS](https://manrs.org/participant/1488)). Or l'avis ne liste aucun ASN. Savoir quels numéros relèvent des « affiliés » au sens du texte est une question juridique, pas une question de routage.

D'où une règle de prudence : constituez une liste de travail « groupe RETN » à partir des registres régionaux, de PeeringDB et des correspondances AS-organisation publiées par le CAIDA, et étiquetez-la explicitement comme telle. Liste de travail, pas périmètre légal.

Mesurez ensuite deux choses distinctes. La première : AS9002 est-il un voisin direct, avec une session BGP chez vous, chez votre IX ou chez votre prestataire DCI ? La seconde : apparaît-il n'importe où dans l'AS path des routes que vous recevez ? Les commandes varient selon les plateformes :

```text
# FRR / Cisco IOS XE
show bgp ipv4 unicast regexp _9002_

# Juniper Junos
show route aspath-regex ".* 9002 .*"

# BIRD
show route where bgp_path ~ [= * 9002 * =]
```

Complétez par une vue externe (RIPEstat, bgp.tools) pour voir comment le reste d'Internet atteint vos propres préfixes. La dépendance peut se loger dans le trafic retour, celui que vous ne contrôlez pas.

![INLINE 1](https://storage.googleapis.com/wifirst-tech-blog.firebasestorage.app/images/retn-interdit-etats-unis-transit-risque-reglementaire-inline-1.png)
*Un AS path est une chaîne de réseaux. Quand un maillon change de statut juridique, c'est toute la chaîne qu'il faut relire.*

## Observer, étiqueter, dé-préférer, et seulement ensuite rejeter

Face à une liste d'ASN sensibles, le réflexe d'ingénieur est connu : un filtre, un `deny`, et l'on n'en parle plus. C'est une erreur. Un ASN présent dans les chemins de dizaines de milliers de préfixes ne se retire pas sans effet de bord. Le rejeter brutalement revient à fermer une autoroute parce qu'un des péages appartient à une société frappée d'interdiction dans un autre pays : le trafic se reporte sur des départementales, certaines destinations s'éloignent, d'autres deviennent injoignables.

Surtout, le texte ne le demande pas. L'avis interdit des transactions avec RETN. À notre lecture, il ne dit rien des chemins que vos paquets empruntent à travers son réseau. Les injonctions à « purger » les ASN de RETN qui circulent en ligne ne s'appuient sur aucune ligne de la notice.

La réponse proportionnée tient en quatre marches, que je propose comme méthode et non comme obligation :

1. **Observer.** Déclencher une alerte dès qu'un ASN de la liste apparaît dans l'AS path de routes servant des clients liés aux États-Unis.
2. **Étiqueter.** Marquer ces routes d'une « community » interne, une étiquette numérique que BGP transporte avec la route.
3. **Dé-préférer.** Abaisser leur local-pref, la priorité que vous attribuez en interne à un chemin, plutôt que les supprimer, tant qu'aucune sortie n'est juridiquement imposée.
4. **Rejeter.** Uniquement là où une contrepartie « personne américaine » ou une instruction juridique l'exige, et seulement avec un chemin alternatif éprouvé.

Chaque marche doit laisser une trace écrite : qui a décidé, quand, sur quelle base. Le jour où un client ou un auditeur pose la question, une décision documentée vaut infiniment mieux qu'un filtre posé à la hâte un vendredi soir.

La leçon la plus durable concerne pourtant la diversité de transit. Compter ses sessions BGP ne suffit pas. Deux upstreams adossés au même réseau physique ne font pas deux fournisseurs, et deux fournisseurs soumis à la même juridiction ne font pas deux risques indépendants. Comptez des familles d'organisations et de juridictions, pas des numéros d'AS.

Puis jouez le scénario que vivent en ce moment les clients américains de RETN : un upstream disparaît dans trente jours. Quelle capacité vous reste-t-il ? Combien de temps pour livrer un remplaçant, cross-connects compris ? Que deviennent vos ports de peering distants, votre interconnexion de datacenters, votre protection anti-DDoS ? Cette dernière est le maillon le moins surveillé : on la pense comme une assurance, rarement comme un fournisseur qui voit passer votre trafic au pire moment.

La grille est la même que pour le [démantèlement de Cambium](/post?slug=cambium-demantele-bornes-tiennent-gestion-vacille) ou le [départ de Quad9 de France](/post?slug=quad9-quitte-la-france-resolveur-code-en-dur). Ce qui coûte cher, ce n'est pas la rupture. C'est la dépendance qu'on n'avait pas inventoriée.

![INLINE 2](https://storage.googleapis.com/wifirst-tech-blog.firebasestorage.app/images/retn-interdit-etats-unis-transit-risque-reglementaire-inline-2.png)
*Sortir d'un fournisseur en trente jours, c'est d'abord une affaire de jarretières optiques, de délais de livraison et d'étiquetage rigoureux.*

## La clause qui manque à vos contrats de transit

Les clients américains de RETN devaient être prévenus au plus tard dans la nuit suivant la publication officielle. Personne ne négocie un préavis dans ces conditions. C'est à froid, aujourd'hui, que s'écrivent les clauses qui comptent. Voici celles que je demanderais à tout fournisseur de transit au prochain renouvellement :

- **Déclaration de l'underlay.** La liste des sous-traitants de réseau physique et de collecte sur lesquels repose le service, avec obligation de notifier tout changement.
- **Notification des procédures d'autorité.** Un délai court, exprimé en jours, pour signaler toute décision ou procédure visant le fournisseur, ses affiliés ou ses actionnaires : ICTS et BIS, OFAC (l'office américain des sanctions financières), FCC, loi britannique sur la sécurité nationale et l'investissement, autorités européennes.
- **L'« événement réglementaire » comme cas de sortie.** Résiliation sans pénalité, préavis de transition, assistance à la migration, maintien du service pendant N jours quand la loi le permet.
- **Garanties sanctions et contrôle des exportations**, avec obligation de les répercuter aux revendeurs.
- **Transparence de routage** : AS path annoncé, validation RPKI (la certification cryptographique de l'origine des routes), filtres fondés sur les registres de routage IRR, adhésion au MANRS.
- **Droit d'audit documentaire** sur la localisation des équipements et la structure capitalistique.

Un mot sur l'avant-dernier point. RETN figure parmi les participants du MANRS. Sa politique de routage publique rejette les annonces RPKI invalides et s'appuie sur les registres IRR pour filtrer ses clients ([RETN](https://retn.net/network/routing-policy)). C'est une hygiène de routage sérieuse. Elle ne dit strictement rien du risque réglementaire. Les deux axes sont orthogonaux, et un questionnaire fournisseur qui ne vérifie que le premier passe à côté du second.

![INLINE 3](https://storage.googleapis.com/wifirst-tech-blog.firebasestorage.app/images/retn-interdit-etats-unis-transit-risque-reglementaire-inline-3.png)
*La clause « événement réglementaire » se négocie à froid, jamais dans la nuit qui suit un avis officiel.*

## RPKI, ASPA, NIS2 : trois outils, aucun ne connaît les sanctions

La tentation sera grande de chercher la réponse dans la sécurité du routage. Elle n'y est pas. La RPKI (Resource Public Key Infrastructure) permet, via la validation d'origine décrite par la RFC 6811, de vérifier qu'un préfixe est annoncé par le réseau autorisé à le faire. Elle valide l'expéditeur, pas les transporteurs. Elle ne vous protège en rien d'un risque réglementaire, et RETN applique d'ailleurs lui-même ce filtrage. Pour le détail du mécanisme, voir notre analyse de la [RFC 10097 sur les ancres de confiance RPKI](/post?slug=rfc-10097-rpki-trust-anchor-tiebreaking).

ASPA (Autonomous System Provider Authorization) va plus loin : chaque réseau y déclare ses fournisseurs, ce qui permet de détecter les fuites de routes et les manipulations d'AS path. Ce n'est toujours pas une RFC. À la date où j'écris, la révision -32 du draft de vérification, datée du 1er décembre, est en évaluation à l'IESG, l'instance qui approuve les standards de l'IETF, et inscrite à sa téléconférence du 17 décembre ([IETF datatracker](https://datatracker.ietf.org/doc/draft-ietf-sidrops-aspa-verification/)).

Son intérêt ici est indirect mais réel : publier un objet ASPA oblige à tenir à jour la liste officielle de vos upstreams. Corollaire opérationnel : si vous changez de fournisseur, l'objet doit déclarer le nouveau avant la bascule, sous peine de voir vos annonces jugées invalides par les réseaux qui appliquent la vérification. Mais ni la RPKI ni ASPA n'ont de notion de « fournisseur interdit ». Ce contrôle-là vit dans votre politique de routage et dans vos contrats. Nulle part ailleurs.

Reste NIS2, la directive européenne sur la cybersécurité. Elle ne rend pas la décision américaine applicable en Europe, et nous n'avons trouvé aucune autorité européenne ayant visé RETN. Ce qu'elle demande, en revanche, est concret : traiter la sécurité de la chaîne d'approvisionnement, y compris les relations avec chaque fournisseur direct (article 21, paragraphe 2, point d), et tenir compte des vulnérabilités propres à chacun d'eux (article 21, paragraphe 3) ([NIS2, art. 21](https://www.nis-2-directive.com/NIS_2_Directive_Article_21.html)). Une décision d'une autorité tierce, même sans motif public, est un signal à consigner dans votre registre fournisseur. Avec la décision prise (maintien, dé-préférence, sortie) et sa justification.

Attention au raccourci inverse : aucune source n'affirme que RETN serait « non conforme NIS2 », et ce n'est pas la question. Côté français, la [loi Résilience](/post?slug=loi-resilience-votee-464-voix-souverainete-en-sursis), qui doit transposer NIS2, a été adoptée en première lecture à l'Assemblée le 17 novembre. Le texte n'est pas définitif et ses décrets restent à venir.

## Le transit est une dépendance réglementée

Ma position est simple : le transit IP doit désormais se gérer comme une dépendance réglementée, au même titre qu'un hébergeur de données ou un éditeur de logiciel critique. Pas parce que RETN serait coupable de quoi que ce soit : nous n'en savons rien. Parce qu'un upstream peut sortir d'un marché en un mois, sans explication publique, et que ni BGP, ni la RPKI, ni un SLA ne vous préviendront.

Trois actions tiennent dans la semaine. Un inventaire : les ASN qui traversent vos chemins, tous les services concernés (transit, IX distant, longueurs d'onde, colocation, anti-DDoS) et l'underlay de vos prestataires. Une clause : l'événement réglementaire, à inscrire au prochain renouvellement de chaque contrat d'upstream. Un exercice : la sortie en trente jours, sur papier d'abord, puis en réel sur un flux non critique.

Restons honnêtes sur les limites. Les motifs du BIS sont inconnus. RETN conteste et annonce des recours dont nous ignorons le calendrier comme l'issue. Le texte peut encore évoluer. Autour du 1er janvier, des chemins passant par Ashburn, Los Angeles, Miami ou New York changeront peut-être : mesurez-le sur vos propres sondes plutôt que de le prédire. Next rappelle le précédent de la FCC face à China Telecom en 2021 et évoque un risque de fragmentation des interconnexions le long des frontières nationales ([Next](https://next.ink/271036/les-etats-unis-ordonnent-a-loperateur-retn-de-debrancher-ses-equipements-reseaux/)). À notre connaissance, c'est la première fois que cette procédure vise du transit IP. Rien ne dit que ce sera la dernière.

Le routage ignore les frontières. Le droit, non. Votre politique BGP et vos contrats doivent maintenant parler la même langue.

## Sources

1. [Federal Register — Notice of Final Determination, Case No. ICTS-2025-006, RETN US LLC (FR Doc 2026-24367)](https://public-inspection.federalregister.gov/2026-24367.pdf) — dépôt le 27 novembre 2026, publication le 1er décembre 2026
2. [eCFR — 15 CFR Part 791](https://www.ecfr.gov/current/title-15/subtitle-B/chapter-VII/subchapter-D/part-791)
3. [SDxCentral — US bars RETN from transit, peering and data center interconnections](https://www.sdxcentral.com/news/us-bars-retn-from-transit-peering-and-data-center-interconnections/) — 30 novembre 2026
4. [W.Media — réaction de RETN](https://w.media/?p=45755) — 1er décembre 2026
5. [Developing Telecoms — RETN required to cease operations in US](https://developingtelecoms.com/telecom-technology/optical-fixed-networks/21208-retn-required-to-cease-operations-in-us.html) — 30 novembre 2026
6. [Next — Les États-Unis ordonnent à l'opérateur RETN de débrancher ses équipements réseaux](https://next.ink/271036/les-etats-unis-ordonnent-a-loperateur-retn-de-debrancher-ses-equipements-reseaux/) — 1er décembre 2026
7. [RIPEstat — AS9002](https://stat.ripe.net/data/as-overview/data.json?resource=AS9002) et [AS14947](https://stat.ripe.net/data/as-overview/data.json?resource=AS14947) — consultés le 5 décembre 2026
8. [Hurricane Electric BGP Toolkit — AS9002](https://bgp.he.net/AS9002), [AS14947](https://bgp.he.net/AS14947), [recherche « retn »](https://bgp.he.net/search?search%5Bsearch%5D=retn&commit=Search) — consultés le 5 décembre 2026
9. [MANRS — participant RETN](https://manrs.org/participant/1488)
10. [RETN — Routing policy](https://retn.net/network/routing-policy)
11. [BIS — communiqué sur la décision finale ICTS visant Kaspersky](https://www.bis.gov/press-release/commerce-department-prohibits-russian-kaspersky-software-u.s.-customers) — 20 juin 2024
12. [IETF datatracker — draft-ietf-sidrops-aspa-verification](https://datatracker.ietf.org/doc/draft-ietf-sidrops-aspa-verification/) — révision -32, 1er décembre 2026
13. [Directive NIS2 — article 21 (texte consolidé)](https://www.nis-2-directive.com/NIS_2_Directive_Article_21.html)

_Vues personnelles, pas position Wifirst._
