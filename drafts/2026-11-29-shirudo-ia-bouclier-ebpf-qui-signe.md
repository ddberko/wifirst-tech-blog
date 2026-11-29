## Le correctif existe, le redémarrage attendra

Un hôtel de trois cents chambres ne redémarre pas son portail Wi-Fi un samedi soir parce qu'une faille a été publiée le mardi. Une résidence étudiante non plus, la veille des partiels. Une enseigne de distribution encore moins, en plein rush de fin d'année. Tous les responsables d'exploitation connaissent ce moment : le correctif est sorti, il est même téléchargé, et pourtant les serveurs resteront exposés plusieurs jours. Le temps de caler une fenêtre de maintenance, de prévenir les clients, de croiser les doigts au redémarrage.

Cet intervalle entre « la faille est connue » et « le parc est corrigé » est le terrain de jeu favori des attaquants. Greg Brockman, cofondateur d'OpenAI, l'a résumé en une phrase : « finding a bug today doesn't mean you can patch every system tomorrow ».

Le 23 novembre, OpenAI et Cisco ont publié Shirudo, un projet open source qui vise précisément ce trou. L'idée : laisser une IA rédiger une protection temporaire, puis la poser sur un serveur Linux en marche, sans l'arrêter. La démonstration est séduisante et le projet est sérieux. Il déplace pourtant la question plus qu'il ne la règle. Si une machine sait écrire le correctif, qui a le droit de l'appliquer ? Avec quelle preuve, pour combien de temps, avec quelle clé ?

Toute la valeur de Shirudo se joue là. Pas dans le code que l'IA génère, mais dans la chaîne d'approbation, de signature et d'expiration qui l'entoure.

## Un bouclier provisoire, pas un correctif

La nuit d'un cambriolage, personne ne remplace la vitrine brisée. On cloue une plaque de contreplaqué et on appelle le vitrier le lendemain. Shirudo veut être ce contreplaqué. Ses « shields » (boucliers) ne réparent pas le code vulnérable : ils bloquent le comportement exploité, le temps que le vrai correctif soit déployé. OpenAI le dit sans détour : un shield ne remplace pas un patch permanent, Shirudo n'est qu'un « first step », et ses capacités sont décrites comme « conçues », pas comme des fonctions abouties.

Sous le capot, le projet repose sur eBPF (extended Berkeley Packet Filter), le mécanisme qui permet de charger de petits programmes dans le noyau Linux, vérifiés avant exécution, sans recompiler ni redémarrer. Shirudo ne part pas de zéro. Il est enraciné dans Tetragon, la plateforme de sécurité eBPF qu'Isovalent a ouverte en 2022 et qui alimente déjà la fonction « Live Protect » de produits Cisco. Thomas Graf (CTO d'Isovalent, aujourd'hui CTO et VP Engineering de Cisco Security) et Liz Rice, qui signent l'annonce côté Cisco, parlent d'un Tetragon « réécrit pour les agents ».

Concrètement, un shield peut faire trois choses : bloquer le chemin d'exploitation, remplacer le code vulnérable par du code corrigé, ou simplement ajouter de la visibilité. Le scénario type décrit par Isovalent tient en quatre temps. L'agent ingère l'avis de vulnérabilité. Il fabrique la mitigation : un reproducteur d'exploit, une validation, puis le choix du point d'intervention, dans le noyau via eBPF ou dans la machine virtuelle Java. Le shield est signé, puis déployé. Enfin, des compteurs mesurent les tentatives d'exploitation qui viennent s'y écraser. Codex, l'agent de programmation d'OpenAI, orchestre l'ensemble.

Côté tuyauterie, les choix sont sobres. Pas de démon qui tourne en permanence : une ligne de commande exécutée ponctuellement, chez l'opérateur comme sur le serveur cible. Les shields voyagent sous forme de paquets signés, que les serveurs vont chercher eux-mêmes dans un registre OCI (Open Container Initiative, le format standard des registres d'images de conteneurs). Le tout est publié sous licence BSD 2-Clause.

La confiance repose ensuite sur le matériel. Une fois l'initialisation passée, le noyau n'accepte plus que des chargeurs BPF signés. Chaque changement est inscrit dans le TPM (Trusted Platform Module), la puce de sécurité (souvent dédiée, parfois émulée en firmware), et l'opérateur vérifie la preuve signée hors ligne. Les signatures utilisent ML-DSA-87, un algorithme conçu pour résister aux futurs ordinateurs quantiques.

```mermaid
flowchart TD
    A["Avis de vulnérabilité (CVE)"] --> B["Agent Codex : reproducteur d'exploit + shield"]
    B --> C["Tests : exploit rejoué, validation"]
    C --> D{"Qui décide du déploiement ?"}
    D -->|"Approbation par l'opérateur (version OpenAI)"| E["Signature avec la clé opérateur"]
    D -->|"Autonomie configurable (version Isovalent)"| E
    E --> F["Registre OCI"]
    F --> G["Serveur cible : pull + vérification par le noyau"]
    G --> H["Inscription dans le TPM"]
    H --> I["Attestation vérifiée hors ligne"]
    I --> J["Retrait du shield ? Aucune expiration imposée"]
    style D fill:#4a2b2b,stroke:#cc0000,stroke-width:2px,color:#fff
    style J fill:#4a2b2b,stroke:#cc0000,stroke-width:2px,color:#fff
```
*Le cycle de vie d'un shield Shirudo, d'après les annonces et la documentation. Les deux cases rouges sont celles que le projet laisse à l'exploitant.*

## Java4Shell : la démo, lue à la loupe

Un moteur de recherche Elasticsearch en pleine activité. Un exploit tout frais qui frappe à la porte, et qui rebondit sans que le service ne s'arrête. Voilà la scène mise en avant par OpenAI et Isovalent. Codex a généré un shield qui contrôle les données envoyées au décodeur Base64 de Java, l'a attaché à un Elasticsearch en cours d'exécution (version 9.5.5 selon Isovalent), et l'attaque a été rejetée.

La faille visée, baptisée Java4Shell (CVE-2026-114938), a été divulguée le 17 novembre côté OpenJDK. Elastic a communiqué dès le lendemain. Six jours plus tard, Shirudo était en ligne. Le calendrier est impeccable. Trop pour ne pas regarder de près.

Techniquement, il s'agit d'une écriture hors limites dans un fragment de code que la machine virtuelle Java (JVM) génère à la volée pour accélérer le décodage Base64. Ce fragment n'existe que sur les processeurs x86-64 dotés des instructions AVX-512 VBMI. Trois éléments tempèrent sérieusement la démonstration.

- **C'est un cas unique.** Isovalent écrit prudemment que la mitigation « appears to be effective ». Aucune reproduction indépendante n'a été publiée, aucun déploiement en flotte non plus.
- **Ce n'est pas le noyau qui a bloqué l'exploit.** Selon Isovalent, le shield du test est du bytecode Java injecté, pas un programme eBPF noyau. Le README précise en outre que les JVM configurées chargent les correctifs Java « au démarrage », ce qui cadre mal avec un shield attaché sans redémarrage. Les sources publiques ne permettent pas de trancher.
- **Le terrain était favorable.** La faille ne touchait qu'une famille de processeurs, et un contournement existait : l'option JVM `-XX:-UseBASE64Intrinsics`, qui désactive l'accélération fautive. Son seul défaut : elle impose de redémarrer le nœud.

L'intérêt réel de l'approche apparaît ailleurs. Selon Computing for Geeks, OpenSearch n'avait toujours pas de correctif le 23 novembre. Voilà le cas d'usage qui compte : celui où le vitrier ne passera pas avant longtemps, et où le redémarrage n'est pas une option.

Je ne dis pas que la démo est arrangée. Elle prouve une chose précise : un agent sait produire une mitigation ciblée et testable sur une faille bien documentée. Elle ne prouve pas qu'il saura le faire sur une faille noyau retorse, un dimanche, sur un parc hétérogène. Ses auteurs ne prétendent d'ailleurs pas le contraire.

## Qui appuie sur le bouton ?

Lisez les deux annonces côte à côte et une différence saute aux yeux. Chez OpenAI, le shield se déploie « after an operator approves it », et ce sont les équipes de sécurité qui « decide what gets deployed ». Chez Isovalent, le scénario type ne mentionne aucune étape d'approbation humaine : le déploiement « peut être conçu pour être plus ou moins autonome ». La page d'accueil de la documentation, elle, ne décrit aucun circuit de validation.

Rien dans les sources publiques ne permet donc d'affirmer qu'un humain est techniquement obligatoire dans la boucle. Ce n'est pas une nuance de communication. C'est le cœur du sujet.

![INLINE 1](https://storage.googleapis.com/wifirst-tech-blog.firebasestorage.app/images/shirudo-ia-bouclier-ebpf-qui-signe-inline-1.png)
*L'agent rédige, un humain signe : la porte entre les deux est la vraie décision d'architecture.*

Un détail du talk donné le 6 octobre à la Linux Plumbers Conference de Prague éclaire l'enjeu. Daniel Borkmann et John Fastabend (Isovalent) y décrivent une plateforme volontairement dépourvue de langage de configuration, pour que les agents écrivent directement du code. C'est cohérent avec l'ambition. Mais relire une règle de pare-feu prend trente secondes. Relire un programme BPF ou du bytecode Java produit par une IA, c'est une revue de code, avec les compétences et le temps que cela suppose. L'agent écrit plus vite que l'humain ne relit.

Reste à savoir ce que la pile technique garantit vraiment. Trois couches, trois promesses distinctes :

- **La signature prouve la provenance.** Ce shield vient bien de quelqu'un qui détient la clé. C'est le tampon sur l'ordonnance : il identifie le médecin, pas la justesse de la posologie.
- **Le vérifieur BPF garantit la sûreté d'exécution.** Le programme se termine, n'accède pas à une mémoire interdite, respecte les types de pointeurs. C'est le contrôle technique : il certifie que les freins fonctionnent, pas que le conducteur prend la bonne route.
- **Le TPM garantit l'intégrité de l'historique.** On sait exactement ce qui a été chargé, et dans quel ordre.

Aucune de ces couches ne vérifie qu'un shield bloque l'attaque sans casser l'application. Le modèle de menace de Shirudo l'écrit noir sur blanc : la signature établit la provenance, pas la correction d'un upatch (le paquet de mitigation). Que le shield soit juste reste hors périmètre.

D'où ma conviction. L'écriture du correctif n'est plus le goulot d'étranglement. Le goulot, c'est la gouvernance du shield : qui l'approuve, sur quelle preuve, pour quelle durée, avec quelle clé.

## Le modèle de menace avoue ses angles morts

Il faut reconnaître aux auteurs une qualité rare : leur modèle de menace est d'une franchise exemplaire. L'adversaire principal y est clairement défini, un attaquant déjà root sur la machine cible mais privé de la clé de signature. L'accès physique et le déni de service sont exclus. Surtout, les risques résiduels sont publiés, numérotés, assumés. Plusieurs mériteraient d'être affichés au mur de tout centre d'opérations :

- **Ni date d'expiration, ni version plancher (R16).** Un vieil upatch vulnérable, ou une version de debug, peut être rechargé. Seule la révocation de la clé le retire du jeu.
- **Un retour arrière de configuration reste possible (R14),** et le registre peut retenir ou rejouer d'anciens index (R8).
- **Un démarrage raté laisse la machine sans protection (U11/R6).** Le système boote quand même, simplement sans bouclier.
- **Un upatch Java n'est pas une frontière contre root (R24).** C'est une mitigation applicative, que contourne quiconque contrôle la machine.
- **Le mot de passe propriétaire du TPM reste lisible par root** dans l'image d'exécution (R20).

R16 est celui qui devrait le plus inquiéter un exploitant. Revenons à la vitrine. Le contreplaqué sans date de retrait, c'est la boutique qui a toujours ses planches trois ans plus tard, sans que personne ne sache plus pourquoi. Le blog MSBiro pointe exactement ce risque : sans discipline d'audit, les mitigations temporaires risquent de devenir permanentes. Avec un agent capable d'en produire une par faille publiée, l'empilement peut aller très vite.

![INLINE 2](https://storage.googleapis.com/wifirst-tech-blog.firebasestorage.app/images/shirudo-ia-bouclier-ebpf-qui-signe-inline-2.png)
*Le TPM garantit l'historique de ce qui a été chargé. Il ne dit pas si ce qui a été chargé était juste.*

## Pas pour la production, mais déjà pour vos procédures

Le slogan « sans redémarrage » mérite une précision : il vaut pour l'application des shields, pas pour l'adoption de Shirudo. Le dépôt GitHub affiche environ 2 500 étoiles et près de 1 900 commits, mais son README se déclare explicitement « pre-release ». Et les prérequis ressemblent à un cahier des charges de laboratoire :

- un noyau bpf-next, la branche de développement où atterrissent les nouveautés BPF avant le noyau officiel, enrichi de plusieurs patches spécifiques ;
- un TPM 2.0 obligatoire (« no mode without a TPM ») ;
- systemd 256 ou plus, et un noyau empaqueté en UKI (unified kernel image : noyau et environnement de démarrage réunis dans un seul fichier signé) ;
- aucune distribution nommée, aucune version minimale, et « no compatibility mode and no fallback ».

Côté poste opérateur, il faut OpenSSL 3.5 et clang/LLVM 23. Traduction : un noyau sur mesure, une chaîne de démarrage refaite, et donc au moins un redémarrage pour entrer dans le système.

Le site Beri.net ajoute une mise en garde, non recoupée à ce jour dans la documentation officielle. Une fois le mode strict activé, les outils eBPF déjà en place (Cilium, Falco, Tetragon lui-même) cesseraient de fonctionner. Seuls BPF et Java seraient couverts : rien pour Python, Node ou Go. Et le surcoût n'aurait été mesuré que sur une seule machine virtuelle. À vérifier avant tout pilote.

Face à ces contraintes, gardons en tête ce qui existe déjà : le livepatch du noyau, qui remplace des fonctions à chaud, et les mitigations classiques, comme un flag JVM, une règle de pare-feu applicatif (WAF) ou une liste de contrôle d'accès réseau (ACL).

| | Livepatch noyau | Shield Shirudo | Mitigation classique |
|---|---|---|---|
| **Où il agit** | Remplace des fonctions du noyau, via le traceur ftrace | Aux points d'attache BPF, ou dans la JVM | À côté du code vulnérable (flag JVM, WAF, ACL) |
| **Redémarrage** | Non pour appliquer | Non pour appliquer, oui pour adopter | Oui pour un flag JVM, non pour un WAF ou une ACL |
| **Contrôle de justesse** | Aucun | Aucun : le vérifieur garantit la sûreté, pas la justesse | Celui de la personne qui écrit la règle |
| **Limites** | Fonctions traçables uniquement, mode « force » risqué | Noyau bpf-next patché, TPM 2.0, pre-release | Granularité grossière, souvent tout ou rien |
| **Statut** | Documenté dans le noyau officiel | Pre-release, aucune distribution annoncée | Outillage déjà en production |

*Trois façons de gagner du temps sur une faille. Aucune ne vérifie à votre place que la mitigation est juste.*

### Ce qui se transpose chez un opérateur Wi-Fi

Sur le papier, Shirudo aurait sa place sur les serveurs Linux du cœur de réseau : contrôleurs, portails captifs, serveurs RADIUS (le protocole qui authentifie les utilisateurs sur le réseau), collecte de logs, bases de données. Ce sont précisément les machines où un patch noyau ou JVM impose une fenêtre de maintenance. Ce sont aussi celles où l'exposition entre la publication d'une faille et le déploiement du correctif se mesure, et se paie.

Et les box et passerelles installées chez les clients ? Le talk de Prague cite bien les équipements embarqués ou isolés du réseau parmi les cibles. Mais, et c'est une inférence de ma part, pas un constat publié, ces équipements disposent rarement d'un TPM 2.0, d'un noyau récent doté des crochets de sécurité BPF, ou d'une chaîne de démarrage mesurée. Pour eux, ce qui se transpose, c'est le concept, pas le code.

![INLINE 3](https://storage.googleapis.com/wifirst-tech-blog.firebasestorage.app/images/shirudo-ia-bouclier-ebpf-qui-signe-inline-3.png)
*Des boucliers temporaires sur une flotte : sans date de retrait, le provisoire finit par devenir le paysage.*

Le runtime n'est pas prêt. Le modèle de contrôle, lui, peut s'écrire dès maintenant. Avant de laisser le moindre agent générer des boucliers, voici ce que je poserais sur la table :

1. **Un périmètre d'autonomie par classe d'hôte** : observer, proposer, canari, flotte (voir le schéma ci-dessous).
2. **Des preuves avant approbation** : reproducteur d'exploit, tests de charge réalistes, surcoût mesuré, période d'observation avant blocage.
3. **Une durée de vie maximale et un propriétaire du retrait**, puisque Shirudo n'impose aucune expiration (R16).
4. **Une séparation stricte entre l'agent qui écrit et l'entité qui signe**, des clés gérées comme des clés de signature de code, une révocation testée et pas seulement documentée.
5. **Une attestation après chaque démarrage**, puisqu'une initialisation ratée laisse la machine nue (U11), **et une piste d'audit** : qui a approuvé, sur quel test, qui a retiré.
6. **Une mesure de la fenêtre d'exposition réelle** par classe d'hôte, de la publication de la faille au parc corrigé. Sans ce chiffre, impossible de savoir ce qu'un shield ferait gagner.

```mermaid
flowchart TB
    subgraph AUTO["Niveaux d'autonomie de l'agent"]
        N1["Niveau 1 : observer, compter les tentatives sans rien bloquer"]
        N2["Niveau 2 : proposer, shield + reproducteur + tests soumis à un humain"]
        N3["Niveau 3 : canari, quelques hôtes, durée de vie courte, surcoût mesuré"]
        N4["Niveau 4 : flotte, signataire distinct, retrait daté, audit complet"]
        N1 --> N2 --> N3 --> N4
    end
    LAB["Lab et préproduction"] -.->|"jusqu'au niveau 4"| N4
    CORE["Portails captifs, RADIUS, bases de données"] -.->|"niveau 2 pour commencer"| N2
    EDGE["Box et passerelles clients"] -.->|"niveau 1 au mieux"| N1
    style N4 fill:#2a503a,stroke:#33cc33,stroke-width:2px,color:#fff
    style N1 fill:#2b3a42,stroke:#00a8cc,stroke-width:2px,color:#fff
```
*Une échelle d'autonomie à fixer par classe d'hôte avant de brancher le moindre agent générateur de shields. Proposition de l'auteur, pas une fonctionnalité de Shirudo.*

## L'outil au labo, la politique dès maintenant

Shirudo est un projet sérieux, honnêtement documenté, techniquement élégant. Il est aussi inutilisable en production aujourd'hui, et ses auteurs ne disent pas autre chose. Ma position est simple : l'outil va au laboratoire, sur un cluster isolé. La politique de gouvernance, elle, s'écrit maintenant.

Parce que la bascule viendra. Le jour où un agent saura poser des mitigations fiables sur un noyau de distribution standard, que ce soit Shirudo ou un concurrent, les équipes qui auront déjà défini leurs niveaux d'autonomie, leurs durées de vie et leur séparation des clés gagneront des semaines. Les autres découvriront qu'un agent qui produit des boucliers sans date de péremption fabrique surtout de la dette technique, certifiée par signature.

Trois chantiers pour cette fin d'année. Monter un pilote isolé pour mesurer les contraintes réelles, outils eBPF compris. Rédiger la grille de gouvernance avant d'avoir l'outil. Et interroger votre fournisseur de distribution Linux : quand un noyau compatible sera-t-il supporté, comment cohabitera-t-il avec vos outils eBPF existants, quelle gestion du TPM sera prise en charge ?

« Finding a bug today doesn't mean you can patch every system tomorrow », rappelait Brockman. J'ajouterais : écrire un bouclier aujourd'hui ne dit pas quand il faudra l'enlever. C'est cette date-là, bien plus que le code, qui fera la différence entre une IA qui réduit le risque et une IA qui l'ajoute.

## Sources

1. OpenAI — Introducing Shirudo (23 novembre 2026) : https://openai.com/index/introducing-shirudo/
2. Isovalent — Cisco and OpenAI introduce Shirudo (23 novembre 2026) : https://isovalent.com/blog/post/cisco-openai-shirudo/
3. GitHub — shirudo-dev/shirudo, README (consulté le 29 novembre 2026) : https://github.com/shirudo-dev/shirudo
4. Documentation Shirudo — System requirements (consulté le 29 novembre 2026) : https://docs.shirudo.dev/operate/plan/system-requirements.html
5. Documentation Shirudo — Threat model (consulté le 29 novembre 2026) : https://docs.shirudo.dev/security/threat-model.html
6. Linux Plumbers Conference 2026 — shirudo: BPF live-patching infra for the agentic era (6 octobre 2026) : https://lpc.events/event/20/contributions/2437/
7. kernel.org — Livepatch : https://docs.kernel.org/livepatch/livepatch.html
8. kernel.org — BPF verifier : https://docs.kernel.org/bpf/verifier.html
9. Beri.net — Keep Shirudo in the Lab : https://www.beri.net/article/openai-cisco-shirudo-ebpf-runtime-shields-pre-release-bpf-next-kernel-tpm-2-0-codex-generated-mitigations-patch-window-pilot
10. MSBiro — Shirudo: eBPF Shields for the Linux Kernel : https://www.msbiro.net/posts/shirudo-ebpf-linux-kernel-live-mitigations/
11. Shattered.io — Cisco, OpenAI Launch Shirudo (24 novembre 2026) : https://shattered.io/cisco-openai-shirudo-ebpf-shields-no-reboot-patching/
12. Computing for Geeks — Patch Java4Shell in Elasticsearch/OpenSearch : https://computingforgeeks.com/patch-java4shell-elasticsearch-opensearch/

---

_Vues personnelles, pas position Wifirst._
