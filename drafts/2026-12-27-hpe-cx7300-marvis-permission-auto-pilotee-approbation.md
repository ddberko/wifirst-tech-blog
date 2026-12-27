## Trente mille actions, zéro clic de validation

Trente mille. C'est, en ordre de grandeur, le nombre d'actions correctives que HPE affirme avoir laissées s'exécuter seules sur des réseaux de campus et d'agences au cours des deux derniers mois [4, 6]. Ce sont des corrections que le logiciel a appliquées quand il les jugeait utiles, sans qu'un ingénieur clique sur « valider ». C'est un chiffre d'éditeur, sans méthode publiée, sans taux d'annulation ni de récidive. Il dit pourtant une chose vraie : l'automatisation du réseau d'entreprise n'en est plus au stade de la démo.

Les premiers concernés sont ceux qui opèrent un réseau local pour le compte d'un client, sur des dizaines ou des centaines de sites : hôtels, magasins, résidences étudiantes, sièges. Chez eux, un port qui tombe, c'est un terminal de paiement muet un samedi midi, une borne Wi-Fi d'étage éteinte, une chambre sans Internet.

Pourquoi maintenant ? Le 3 décembre 2026, HPE a présenté le CX7300, un switch d'accès qui embarque son propre agent logiciel [1]. Huit jours plus tard, les agences de cybersécurité des Five Eyes (États-Unis, Royaume-Uni, Canada, Australie, Nouvelle-Zélande) ont révisé leur guide sur l'IA agentique, et ajouté les fournisseurs de services managés à la liste des dépendances critiques [11].

C'est HPE qui pose la question, par la voix de Rami Rahim : « Would you trust it to reconfigure your network, to change your security policies, to make decisions that could affect 1000s of users? » [5] Ma réponse tient en une ligne. La confiance n'est pas le sujet. Le sujet, c'est de savoir qui a déjà dit oui.

## Un agent dans le local technique

Poussez la porte du local technique d'un hôtel. Le switch d'accès, cette boîte où se branchent les bornes Wi-Fi, les caméras et les postes de la réception, a toujours été un exécutant. Il transmet. Il applique ce qu'on lui a configuré, rien de plus. Le CX7300 change la nature de la boîte : il observe, il interprète, il peut agir.

Concrètement, HPE annonce un switch doté d'un ASIC (un circuit intégré conçu pour une tâche précise) baptisé Vision VSN400, et de petits modèles de langage exécutés localement [1]. Le switch analyse les utilisateurs, les équipements, les sessions et les comportements au point de connexion. Il peut déclencher des captures de paquets et appliquer des politiques par identité. Il remonte ses constats à Marvis, la couche d'IA réseau de HPE.

HPE le présente comme le « premier switch d'accès agentique ». C'est une revendication de l'éditeur, que sa propre note de bas de page borne à une analyse maison : « Based on HPE analysis of publicly available information on managed wired Ethernet campus switches as of November 20, 2026 » [1]. Prenons-la pour ce qu'elle est. Un argument marketing, daté et auto-évalué.

Sur le calendrier, les sources divergent. Le CX7300 est annoncé pour 2027 : au premier trimestre selon Network World et Techzine, au premier semestre selon SiliconANGLE [2, 3, 4]. Aucune des sources disponibles ne donne de prix. Le nombre de ports, le débit et la consommation électrique ne sont pas communiqués [6]. Quant à la licence qui couvre les actions autonomes, elle n'est pas publiée : Futurum la range parmi les points à surveiller, SiliconANGLE conseille de la demander [4, 6].

L'autre moitié de l'annonce compte davantage : le harnais Marvis. Dans le vocabulaire agentique, le harnais est l'enveloppe logicielle qui entoure l'agent et fixe ce qu'il voit, ce qu'il touche, ce qu'il doit demander. Le terme est devenu assez central pour que le guide Five Eyes révisé en donne sa propre définition [11]. HPE décrit le sien comme un cadre commun aux agents assistés et autonomes, dans lequel « policy-based guardrails govern autonomous actions and operator approvals » [1]. Network World et Techzine le disent disponible dès maintenant [2, 3]. Le communiqué, lui, ne dit pas quelles actions exigent une approbation.

![INLINE 1](https://storage.googleapis.com/wifirst-tech-blog.firebasestorage.app/images/hpe-cx7300-marvis-permission-auto-pilotee-approbation-inline-1.png)
*Le switch d'accès ne se contente plus de transmettre : il observe ce qui se branche sur ses ports.*

## La subordonnée qui déplace l'approbation

Vous avez signé un jour un mandat de prélèvement pour votre facture d'électricité. Depuis, personne ne vous demande votre accord chaque mois. L'approbation n'a pas disparu : elle a été donnée une fois, à la signature, et elle couvre tous les débits à venir. Le jour où un montant vous surprend, ce n'est pas le débit que vous relisez. C'est le mandat.

Le harnais Marvis fonctionne exactement comme ça. Un billet de blog HPE, cité par Network World, explique qu'il demande la permission de corriger un problème « if not already a triggered self-driving action » [2]. Relisez la subordonnée. Quand l'action est auto-pilotée, il n'y a pas de demande. Par construction.

HPE ne s'en cache pas, il faut le lui reconnaître. Keerthi Venkat énumère les garde-fous : politiques, permissions et actions autorisées, « human approval where appropriate », traçabilité des actions, validation du résultat [2]. Tout y est, sauf l'essentiel. Qui décide de ce qui est « appropriate », et selon quel critère ? Je ne l'ai trouvé publié nulle part.

L'exemple que HPE met en avant rend la mécanique palpable. Un équipement pirate se met à distribuer des adresses sur le réseau via DHCP, le protocole qui attribue automatiquement une adresse IP à chaque appareil qui se connecte. Sanjoy Dey, pour HPE, décrit la suite : « If policy allows, the switch can block the rogue offers or quarantine the port ». Le switch vérifie ensuite l'effet obtenu, puis rapporte preuve, action et résultat à Mist ou à Aruba Central, les deux consoles cloud de HPE [2].

Transposez la scène, à titre d'illustration, dans une résidence étudiante. Un résident branche son routeur personnel, qui se met à distribuer des adresses à tout l'étage. Les voisins perdent leur connexion. Si la politique l'autorise, le port est mis en quarantaine sans intervention humaine, et un ticket part vers le résident. Personne n'a cliqué. Quelqu'un a pourtant approuvé.

```mermaid
sequenceDiagram
  participant R as Routeur pirate
  participant S as Switch
  participant C as Mist ou Aruba Central
  participant O as Opérateur
  R->>S: Offres DHCP non autorisées
  alt La politique autorise
    S->>S: Bloque les offres ou met le port en quarantaine
    S->>S: Vérifie le résultat
    S->>C: Preuve, action, résultat
    C-->>O: Information a posteriori
  else Sinon, comportement à confirmer
    S->>C: Constat
    C->>O: Demande une approbation
  end
```
*Le scénario du DHCP pirate tel que décrit par HPE : dans la branche autorisée, l'opérateur n'apprend l'action qu'après coup.*

Regardez où se trouve l'opérateur dans la branche du haut : en bout de chaîne, informé a posteriori. L'approbation a eu lieu avant, le jour où quelqu'un a écrit « la politique autorise ». Ce n'est pas un défaut de conception, c'est la promesse même de l'auto-pilotage. Mais cela déplace la question. On ne demande plus si l'agent fera le bon choix. On demande qui a signé le mandat, pour quel périmètre, et où c'est écrit.

Une nuance s'impose. Selon Futurum et Techzine, le DHCP, le DNS et l'accès sécurisé restent chez HPE des compétences « guidées », où l'humain exécute [3, 6]. La documentation Mist classe bien le DHCP pirate parmi les actions auto-pilotables, mais elle précise que les switches CX ne prennent pas en charge cette action [7]. Or le CX7300 est un CX. Le scénario décrit par HPE pour ce switch n'est donc pas couvert par la documentation actuelle, et le périmètre exact de ces étiquettes n'est pas publié. C'est précisément le problème.

## Ce que la famille Marvis fait déjà

Le CX7300 n'est pas livré, et ses permissions ne sont pas documentées. Mais la même famille Marvis pilote déjà des réseaux Mist, et sa documentation publique se lit comme un avant-goût. Précaution indispensable : ces pages décrivent les switches EX, les points d'accès Wi-Fi et les routeurs de site WAN Edge de Mist. Elles ne décrivent ni le CX7300, ni Aruba Central [7, 8, 9]. Rien ne permet d'affirmer que le nouveau switch en héritera.

Le catalogue des actions auto-pilotables couvre trois domaines [7]. Côté filaire : port bloqué, DHCP pirate, VLAN (réseau local virtuel) manquant, boucle. Côté radio : firmware de point d'accès non conforme, capacité dynamique, et DFS, le mécanisme qui fait quitter au Wi-Fi certains canaux quand un radar est détecté. Côté WAN, le lien qui relie le site au reste du monde : non-conformité et connectivité intermittente.

Première surprise. La documentation écrit noir sur blanc : « The self-drive permission is disabled by default ». Quelques lignes plus bas, trois actions sont pourtant activées par défaut [7] :

- **Port Stuck** : le port jugé bloqué est redémarré (« bounce »), jusqu'à trois tentatives ;
- **Intermittent WAN Connectivity** ;
- **DFS Optimization**, qui ne peut tout simplement pas être désactivée (la documentation la décrit comme une fonction de visibilité sur la gestion des événements radar).

Personne n'a donc à cocher quoi que ce soit pour que Marvis redémarre un port. Si personne n'a regardé, c'est le réglage par défaut de l'éditeur qui a approuvé. Sur un parc de magasins, cela peut vouloir dire le port d'un terminal de paiement qui rebondit en pleine affluence. Hypothèse d'école, mais elle se teste.

Deuxième point, la portée. Une permission se règle au niveau de l'organisation, où elle vaut pour tous les sites, ou au niveau du site, qui surcharge alors l'organisation [7]. Une case cochée au niveau organisation a donc le rayon d'impact de tout le parc. Si plusieurs clients aux usages différents partagent une même organisation, une seule décision les engage tous à la fois.

![INLINE 2](https://storage.googleapis.com/wifirst-tech-blog.firebasestorage.app/images/hpe-cx7300-marvis-permission-auto-pilotee-approbation-inline-2.png)
*Une permission activée au niveau organisation s'applique à tous les sites, sauf surcharge explicite site par site.*

Troisième point, l'arrêt. La permission se désactive à tout moment, mais les tâches en cours vont à leur terme [7]. Le bouton rouge existe. Il n'est pas instantané.

Les deux actions qui coupent un port durablement sont, elles, désactivées par défaut. Sur switch EX, l'action DHCP pirate exige que le DHCP snooping (le filtrage des serveurs DHCP non autorisés) soit en place ; une fois la permission ouverte, Marvis désactive le port (les switches CX ne prennent pas en charge cette action). Même logique pour la boucle : le port est désactivé, puis réactivable via « Enable Port » [8]. C'est le seul retour arrière explicite que j'ai trouvé. Rien de général.

Restent deux angles morts pour qui opère le réseau d'un tiers. Les actions visibles dépendent des abonnements souscrits [8]. Et le tableau Marvis Actions n'est visible que des Super users ; les autres rôles ne le voient que s'ils ne sont rattachés à aucun site [9]. Déduction directe de la règle, à tester : un compte client limité à son propre site ne voit pas les actions exécutées chez lui.

Quant au journal, les pages consultées montrent des statuts, des événements switch et un export CSV. Elles ne mentionnent pas de piste d'audit reliant chaque action à la permission qui l'a autorisée et à la personne qui l'a activée [9]. Non mentionné ne veut pas dire inexistant. Mais c'est à l'éditeur de le montrer, pas au client de le deviner.

## Trois signataires, une grille

Récapitulons. Sur un réseau managé, trois acteurs peuvent approuver une action auto-pilotée, chacun à un moment différent. L'éditeur, par ses réglages par défaut. L'opérateur, en activant une permission au niveau organisation ou site. Le client final, par une clause de contrat ou une fenêtre de changement. Sur Port Stuck, tant que personne n'a touché au réglage Mist, c'est l'éditeur qui signe pour les deux autres.

```mermaid
flowchart TD
  D["Détection par le switch ou Marvis"] --> P{"Permission auto-pilotée active ?"}
  P -->|"Oui"| A["Action exécutée"]
  P -->|"Non"| H["Proposition à un opérateur"]
  H -->|"Approuvée"| A
  H -->|"Refusée"| R["Ticket ouvert"]
  A --> V["Vérification du résultat"]
  V --> J["Journal : autorisation, action, résultat"]
  U["Qui a activé la permission ? Défaut éditeur, opérateur ou client"] -.-> P
```
*Pour une action auto-pilotée, l'approbation humaine se joue en amont, à l'activation de la permission. Quand elle est active par défaut, personne ne l'a donnée.*

Deux référentiels publics parus cet automne aident à répartir ces signatures. Ce sont des recommandations, pas des obligations. Et je ne prétends pas qu'un switch soit un système d'IA « à haut risque » au sens du règlement européen : la grille vaut pour sa logique, pas pour sa force juridique.

Le guide de l'ANSSI (Agence nationale de la sécurité des systèmes d'information), « Sécuriser un système IA agentique » (v1.0, octobre 2026), range chaque action dans l'une de trois catégories : exécution autonome, approbation humaine obligatoire, action interdite [10]. L'approbation humaine s'impose pour les actions critiques, l'accès aux données sensibles, les modifications d'identité ou de droits, les déploiements en production. Le mécanisme d'approbation doit rester hors de portée de l'agent. Et l'approbateur doit voir l'action exacte, qui sera la seule exécutée.

L'ANSSI demande aussi des journaux hors de portée de l'agent, capables de reconstituer la chaîne « demande → autorisation → action → résultat ». Elle ajoute un arrêt d'urgence avec révocation des accès et mode dégradé prédéfini, et des exigences de sécurité au cahier des charges de tout achat [10]. Le guide vise explicitement les produits sur étagère dont on maîtrise la configuration. C'est exactement la situation de qui règle des permissions Marvis.

Le guide Five Eyes « Careful adoption of agentic AI services », révisé le 11 décembre, tranche la question des rôles [11]. Les frontières d'approbation doivent être « enforced by the harness or surrounding infrastructure, not by model judgement alone ». La décision d'exiger une approbation revient aux concepteurs ou aux opérateurs, pas à l'agent. Il faut journaliser les décisions d'approbation, les actions refusées et les politiques actives au moment de l'action.

Une phrase de ce texte mériterait d'être affichée dans chaque centre de supervision : les risques « cannot be outsourced simply because the capability is consumed as a managed service » [11]. Le client qui achète un réseau managé ne se défait pas de sa responsabilité. L'opérateur qui le lui vend non plus.

Le même guide met en garde contre la fatigue d'approbation : un humain sollicité en permanence finit par valider sans lire. Il recommande de réserver la revue humaine aux actions à fort impact [11]. C'est la réponse à la tentation du « tout faire valider ». Tout valider, c'est ne plus rien valider.

Voici la grille que je propose comme point de départ, en appliquant les trois catégories de l'ANSSI aux actions qu'on voit apparaître chez HPE :

| Action | Catégorie proposée | Pourquoi |
|---|---|---|
| Capture de paquets | Autonome, avec règle de conservation et d'accès | Pas de coupure, mais des données de clients, de résidents, d'invités |
| Redémarrage d'un port bloqué | Autonome, sauf liste de ports critiques | Réversible, mais micro-coupure sur un terminal de paiement, une caméra, une borne |
| Désactivation de port (boucle, DHCP pirate) | Autonome sur les ports utilisateurs identifiés ; approbation sur les liens montants et les ports partagés | Coupure persistante jusqu'à réactivation |
| Ajout de VLAN, modification de configuration | Approbation | Changement en production |
| Changement de politique d'accès ou d'identité | Approbation | Modification de droits |
| Mise à jour firmware | Approbation, sur fenêtre de changement | Indisponibilité |
| Effacement de journaux, extension de sa propre permission | Interdite | Intégrité de la preuve |

Côté concurrence, Cisco décrivait dès juin une file d'approbation et une piste d'audit par action, et annonçait, au futur, des contrôles d'autonomie par type d'action, par domaine réseau et par fenêtre de changement. Aucun retour arrière n'y est décrit [12]. C'est un discours d'éditeur, pas une preuve. Mais c'est une barre de comparaison utile en appel d'offres : exigez au moins cela de HPE, et de tous les autres.

## Huit questions avant de signer

Le CX7300 arrive en 2027. Les questions, elles, se posent dès l'appel d'offres. Voici celles que je mettrais au cahier des charges :

1. La liste des actions auto-pilotables sur CX7300, avec l'état par défaut de chacune, en Mist et en Aruba Central.
2. Qui peut activer une permission (quel rôle), et l'activation est-elle journalisée avec son auteur ?
3. La portée : organisation, site, groupe de ports. Peut-on exclure un port précis ?
4. Un nouveau type d'action livré par une mise à jour SaaS arrive-t-il désactivé ?
5. Un journal exportable couvrant la demande, l'autorisation, la politique active, l'action, le résultat et les refus.
6. Le retour arrière et l'arrêt d'urgence, y compris pour les tâches déjà en cours.
7. Le comportement du switch quand il perd sa connexion au cloud.
8. Le niveau de licence qui couvre les actions autonomes, et le sort des permissions à son expiration.

La septième mérite qu'on s'y arrête. Le CX7300 exécute ses modèles localement, mais on ne sait pas si une action reste possible, bornée et journalisée quand le cloud est injoignable. La survie locale évoquée dans l'annonce concerne les appliances de contrôle d'accès Central NAC, pas le harnais. C'est à HPE de répondre, pas à nous de supposer.

Les questions un et trois touchent un point que Futurum invite à surveiller : l'écart entre actions guidées et actions autonomes côté Aruba Central [6]. Le CX7300 rapporte à Mist ou à Aruba Central. Rien ne garantit que les deux consoles offrent les mêmes permissions, les mêmes portées et les mêmes journaux.

La huitième n'a rien d'accessoire. Le prix moyen des switches campus a pris 18 % au troisième trimestre 2026 selon Dell'Oro [13], un mouvement [déjà analysé sur ce blog](/post?slug=record-wifi-entreprise-3t-2026-prix-licences). Payer une licence pour des actions autonomes dont on ignore les défauts serait une double peine.

![INLINE 3](https://storage.googleapis.com/wifirst-tech-blog.firebasestorage.app/images/hpe-cx7300-marvis-permission-auto-pilotee-approbation-inline-3.png)
*Une action autonome n'est défendable que si la chaîne demande, autorisation, action, résultat peut être reconstituée hors de portée de l'agent.*

Inutile d'attendre 2027 pour s'y mettre. Trois chantiers sont faisables dès janvier sur un parc Marvis existant :

- **Inventorier les permissions actives**, défauts compris. Port Stuck tourne peut-être déjà chez vous sans que personne l'ait décidé.
- **Descendre les décisions au niveau site** quand les clients diffèrent. Un hôtel et un magasin n'ont pas la même tolérance à un port qui rebondit.
- **Écrire dans le contrat** quelles classes d'action l'opérateur peut déclencher sans accord préalable du client. Le reste passe par une fenêtre de changement.

## Signez la permission comme un changement

Ma position est nette. Une permission auto-pilotée est une approbation permanente : signez-la comme telle. Nominative, bornée par site et par classe d'action, journalisée, écrite dans le contrat client. Son activation est un changement en production, avec un auteur, une date, un périmètre et une revue périodique. Et tant que HPE n'a pas documenté comment ces permissions s'appliquent au CX7300, en Mist comme en Aruba Central, on n'en présume rien.

Ce n'est pas une posture anti-automatisation. Je préfère un port redémarré par un agent à un ticket qui attend lundi matin, et la fatigue d'approbation est un risque bien réel. L'auto-pilotage bien borné en est le remède. Mais 30 000 actions annoncées sans taux d'annulation ni de récidive, c'est un argument commercial, pas une preuve. Demandez les chiffres pour votre parc.

Rami Rahim demandait si l'on ferait confiance à l'agent pour reconfigurer le réseau. La question est mal posée. Le droit d'agir, l'agent ne se le donne pas : quelqu'un le lui a donné, une fois, en amont. Le jour où une borne d'étage s'éteint un dimanche soir, le client ne demandera pas ce que pensait le modèle. Il demandera qui a signé.

_Vues personnelles, pas position Wifirst._

## Sources

1. HPE, communiqué de presse du 3 décembre 2026 (copie Business Wire sur FinancialContent) — https://www.financialcontent.com/article/bizwire-2026-12-3-hpe-accelerates-secure-self-driving-networking-with-new-agentic-ai-and-security-innovations
2. Network World, sur la mise à jour Marvis et le nouveau switch d'accès HPE, 3 décembre 2026 — https://www.networkworld.com/article/4255962/hpe-extends-autonomous-networking-options-with-marvis-update-new-access-switch.html
3. Techzine, sur le harnais agentique Marvis, décembre 2026 — https://www.techzine.com/blogs/infrastructure/146260/hpe-gives-marvis-an-agentic-harness-to-enable-self-driving-network/
4. SiliconANGLE, analyse de HPE Discover Barcelona, 4 décembre 2026 — https://siliconangle.com/2026/12/04/hpes-message-from-discover-barcelona-the-network-now-leads/
5. SDxCentral, sur le lancement du switch agentique HPE, décembre 2026 — https://www.sdxcentral.com/news/hpe-launches-first-agentic-switch-for-ai-networks/
6. Futurum Group, analyse des agents sur le switch d'accès HPE, décembre 2026 — https://futurumgroup.com/insights/hpe-puts-agents-on-the-access-switch-can-marvis-earn-the-keys/
7. HPE Mist, documentation Self-Driving Marvis Actions, consultée le 27 décembre 2026 — https://networkingdocs.hpe.com/documentation/us/en/software/mist/mist-aiops/topics/concept/self-driving-marvis-actions.html
8. HPE Mist, documentation Marvis Actions filaires (switches), consultée le 27 décembre 2026 — https://networkingdocs.hpe.com/documentation/us/en/software/mist/mist-aiops/topics/concept/marvis-actions-switches.html
9. HPE Mist, documentation Marvis Actions Overview, consultée le 27 décembre 2026 — https://networkingdocs.hpe.com/documentation/us/en/software/mist/mist-aiops/topics/concept/marvis-actions-overview.html
10. ANSSI, Les Essentiels, « Sécuriser un système IA agentique », v1.0, octobre 2026 — https://messervices.cyber.gouv.fr/documents-guides/anssi_essentiels_ia-agentique_v1.0.pdf
11. CISA et partenaires Five Eyes, « Careful adoption of agentic AI services », révision du 11 décembre 2026 — https://www.cisa.gov/resources-tools/resources/careful-adoption-agentic-ai-services et PDF NCSC-NZ : https://www.ncsc.govt.nz/assets/guidance/Documents/Careful-adoption-of-agentic-AI-services.pdf
12. Cisco Blogs, sur AgenticOps, 2 juin 2026 — https://blogs.cisco.com/networking/from-signal-to-action-the-next-step-in-cisco-agenticops
13. Dell'Oro Group, marché des switches campus, 2 décembre 2026 — https://www.delloro.com/newsroom/campus-switch-market-record-revenue-2027/
