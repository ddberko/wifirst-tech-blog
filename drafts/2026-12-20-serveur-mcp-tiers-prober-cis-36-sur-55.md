## « Oui, notre serveur est sûr. » Et après ?

Un lundi matin, l'équipe d'exploitation d'un infogérant veut brancher son agent IA de supervision sur l'outil de ticketing d'un éditeur en ligne. Le scénario est fictif, mais vous l'avez déjà vécu sous une autre forme. Le responsable sécurité pose la question d'usage : votre connecteur est-il sûr ? La réponse tient en un mot. « Oui. » Pas de rapport, pas de preuve, pas de date.

Ce dialogue va devenir banal. L'hôtel qui relie un agent à son logiciel de réservation, l'enseigne qui l'ouvre sur sa caisse, l'opérateur qui le branche sur la console d'un fournisseur de bornes Wi-Fi : tous passent par des connecteurs MCP (Model Context Protocol, le protocole qui permet à un agent d'appeler les outils d'un service extérieur). Ces connecteurs tournent chez l'éditeur, pas chez vous. Vous n'en voyez ni la configuration, ni les journaux.

Deux publications, à trois mois d'écart, changent la donne. En septembre, le CIS (Center for Internet Security, l'organisme derrière les guides de durcissement bien connus des équipes sécurité) a publié 55 recommandations pour sécuriser un serveur MCP. Le 18 décembre, des ingénieurs issus d'Astrix, désormais chez Cisco, ont publié un outil open source qui en vérifie une partie depuis l'extérieur, sans rien demander à l'éditeur. Pour la première fois, on peut répondre au « oui » autrement que par un acte de foi.

Reste à savoir ce que cet outil voit. Et surtout ce qu'il ne voit pas.

## Un référentiel écrit pour celui qui tient la cuisine

Pensez à l'inspection sanitaire d'un restaurant. La grille de l'inspecteur suppose qu'on lui ouvre la cuisine : chambre froide, fiches de traçabilité, registre de nettoyage. Le client mystère, lui, n'entre jamais en cuisine. Il juge l'accueil, la salle, l'assiette, l'addition. Il peut revenir trois semaines plus tard et constater que la carte a changé. Il ne saura jamais si la recette a changé sous un nom de plat identique.

Le CIS MCP Server Benchmark, c'est la grille de l'inspecteur. Publié le 16 septembre 2026 en v1.0.0, il aligne 55 recommandations de consensus réparties en dix domaines : gouvernance et versionnage, transport et connectivité, authentification et autorisation, configuration client/hôte, configuration serveur, protection des données, observabilité et audit, chaîne d'approvisionnement, isolation d'exécution, limites de ressources et cache. Chaque recommandation vient avec sa justification, sa procédure d'audit et sa remédiation. Gratuit, il couvre les déploiements locaux comme distants, passerelles et proxys compris. La page « AI benchmarks » du CIS affiche depuis une version 1.0.1, dont je n'ai pas lu le contenu.

Erin Haggerty, directrice de l'équipe Cloud du CIS, en résume l'intention : « As organizations continue adopting AI agents, securing the systems that connect them to enterprise resources is essential » Rien à redire.

Le hic est dans les procédures d'audit. Comme le relève le billet Cisco, elles supposent l'accès à la configuration du serveur, à ses journaux et à la passerelle d'entreprise de l'organisation. Elles sont donc écrites pour l'exploitant du serveur. L'opérateur qui consomme le serveur MCP d'un éditeur de logiciel hôtelier n'a rien de tout cela. Il est client, pas exploitant. Il est le client mystère.

C'est ce rôle que vient outiller le CIS MCP Benchmark Prober. Sur sa paternité, soyons précis : c'est un outil open source des équipes Astrix, désormais chez Cisco. Le dépôt est publié dans l'organisation GitHub `astrix-security` et signé Tal Skverer et Tomer Schwartz. Cisco a annoncé le rachat d'Astrix le 4 mai 2026, et une mise à jour du 29 juin indique que l'acquisition est finalisée. La licence est MIT, avec un copyright au nom des deux auteurs à titre personnel, ni Cisco ni Astrix. L'équipe connaît le terrain : en avril, Astrix cosignait avec le CIS et Cequence trois guides compagnons aux CIS Controls, dont un consacré aux intégrations MCP.

Dernière précision, qui compte : ce prober n'est pas un outil officiel du CIS. Le dépôt, dans sa version consultée, ne mentionne aucune affiliation avec l'organisme. L'outil d'évaluation maison du CIS reste CIS-CAT Pro, pour lequel le CIS liste une entrée MCP Server que je n'ai pas testée.

## 36 sur 55 : la fiche du client mystère

Le prober se présente comme n'importe quel client MCP. Il s'authentifie en OAuth 2.1 (le standard de délégation d'accès du web) via un login interactif dans le navigateur. Puis il liste ce que le serveur expose, appelle des outils, lit des ressources et confronte ce qu'il observe au benchmark. Pas de configuration, pas de journaux, pas de passerelle : seulement ce qui passe sur le fil.

Bilan : 36 contrôles pour 55 recommandations. Parmi eux, 24 rendent un verdict pass/fail, dont 18 entièrement observables sur le fil et 6 en partie. Les 12 autres se contentent d'enregistrer une observation. Les 19 recommandations restantes ne sont pas évaluables de l'extérieur, point.

Côté domaines, six sections sur dix sont couvertes : versionnage (1), transport (2), authentification (3), configuration serveur (5), observabilité (7), limites et cache (10). Les sections 4, 6, 8 et 9 n'ont aucun contrôle. La 4 audite l'hôte, donc votre côté de la table. La protection des données, la chaîne d'approvisionnement et l'isolation ne sont pas implémentées ou pas décidables depuis une connexion client.

```mermaid
flowchart LR
  B["CIS MCP Server Benchmark v1.0.0<br/>55 recommandations"] --> V["Vu de l'extérieur<br/>(prober : 36 contrôles)"]
  B --> H["Hors portée<br/>19 recommandations"]
  V --> PF["24 verdicts pass/fail<br/>(18 sur le fil + 6 partiels)"]
  V --> OBS["12 observations<br/>(reported only)"]
  H --> C["Contrat, preuves fournisseur,<br/>contrôles côté hôte"]
  OBS --> C
```
*Ce que le prober peut dire d'un serveur MCP tiers, et ce qui retombe sur le contrat.*

Le rapport distingue six verdicts. PASS, FAIL, ERROR et N/A se passent de commentaire. Les deux autres méritent qu'on s'y arrête.

UNKNOWN signale une observation qui ne tranche pas. Soit il manque une baseline, c'est-à-dire l'état de référence du serveur enregistré lors d'un premier passage. Soit il manque une entrée que l'opérateur doit fournir dans un fichier `probe-inputs.json` : une API aval, un outil à appeler pour tester les scopes (les périmètres de droits portés par un jeton), un chemin de ressource statique.

NO-REV signale que le contrôle vise un mécanisme d'une révision du protocole que le serveur ne parle pas. On ne reproche pas à un serveur d'ignorer la révision de juillet s'il ne la négocie pas.

Le README pose lui-même la limite, avec une honnêteté qu'on aimerait plus fréquente chez les vendeurs : un verdict est « one client's observation of one server at one moment, not a certification ». Un client, un serveur, un instant. Gardez cette phrase en tête pour la suite.

![Benchmark CIS : critères visibles et critères hors de portée depuis l’extérieur](https://storage.googleapis.com/wifirst-tech-blog.firebasestorage.app/images/serveur-mcp-tiers-prober-cis-36-sur-55-inline-1.png)
*Le benchmark CIS vu de l'extérieur : une moitié lisible, l'autre derrière le verre dépoli.*

## Cinq serveurs, cinq échecs : lire le score avant de s'affoler

Le billet Cisco a l'accroche qu'il faut. Cinq serveurs MCP hébergés et connus ont été testés, et « every one failed at least one check ». Le README du dépôt nomme cinq serveurs sondés le 8 octobre : DeepWiki, Linear, Sentry, Notion et Stripe. Que ce soient exactement les cinq du billet est plausible, mais Cisco ne le confirme pas : son texte ne nomme que DeepWiki.

Commençons par dégonfler le titre. Le contrôle 1.1 fixe un plancher de version de protocole, la révision 2025-06-18. Aucun des cinq ne le passe, parce que tous servent encore des révisions plus anciennes. DeepWiki, cité par Cisco, sert les révisions 2024-11-05 et 2025-03-26. C'est un contrôle d'hygiène de versionnage, pas une faille exploitable. Ma lecture : le « cinq sur cinq » est en bonne partie mécanique. Un serveur irréprochable partout ailleurs échouerait quand même.

Les échecs qui méritent l'attention d'un responsable sécurité sont ailleurs. Le README les liste :

- **Origine des requêtes.** Seuls deux serveurs sur cinq valident l'en-tête `Origin`, celui qui indique de quelle page web provient une requête et permet de refuser celles qui viennent d'ailleurs.
- **Chiffrement.** Un serveur sert du HTTP en clair et accepte des versions de TLS obsolètes.
- **Durée des jetons.** Seuls Sentry et Stripe émettent un jeton dont la durée de vie tient dans la baseline de 3 600 secondes. Le README ne qualifie pas davantage les trois autres, je ne le ferai pas non plus.
- **Cache.** Le contrôle 10.1 échoue sur quatre serveurs. Ils répondent `no-cache, no-transform`, ce qui n'interdit pas à un cache intermédiaire de conserver la réponse, là où la recommandation exige `no-store` ou `private`.
- **Révision récente.** Aucun ne négocie la révision 2026-07-28 de la spec, donc deux contrôles finissent en NO-REV sur les cinq.

Le README publie aussi un exemple de sortie sur DeepWiki 4.0.2, qui négocie la révision 2025-11-25 : 1 PASS, 8 FAIL, 2 NO-REV, 8 UNKNOWN, 17 N/A. Faites le compte. Sur 36 contrôles, 9 verdicts tranchés. Le reste est non applicable, ou attend une seconde passe et des entrées opérateur. Ma lecture : c'est le profil type d'un premier sondage, qui dit surtout ce qu'il reste à vérifier.

### La vraie nouvelle, c'est la dérive

Le chiffre le plus intéressant du billet n'est pas l'échec. C'est le mouvement. « All five had changed in the three weeks between our runs » : les cinq serveurs avaient changé entre deux passes espacées de trois semaines. L'un d'eux s'était mis à accorder un scope d'écriture (un droit de modifier des données, plus seulement de les lire) que ses jetons ne portaient pas auparavant.

Deux nuances avant d'en tirer des conclusions. Le billet ne dit pas ce qui a changé sur les quatre autres, ni si ces changements sont des dégradations. Une dérive n'est pas un incident, c'est un signal à revoir. Et le lien entre le sondage du 8 octobre publié dans le README et ces « trois semaines entre nos passes » n'est pas établi.

La mécanique est simple. Trois contrôles comparent l'état du serveur à une baseline enregistrée : 1.2 (capacités annoncées), 1.4 (nom et version), 3.3.4 (scopes accordés). Au premier passage, ils renvoient UNKNOWN. Ils ne tranchent qu'au second.

Ma lecture : un scope d'écriture qui apparaît sans prévenir est exactement l'événement qui doit déclencher une revue humaine avant que l'agent n'écrive en production. Transposez sur un logiciel hôtelier, à titre d'illustration fictive. C'est la différence entre un agent qui lit le taux d'occupation et un agent qui peut modifier une réservation.

![Cinq serveurs MCP sondés deux fois à trois semaines d’écart](https://storage.googleapis.com/wifirst-tech-blog.firebasestorage.app/images/serveur-mcp-tiers-prober-cis-36-sur-55-inline-2.png)
*Deux passes à trois semaines d'écart : les cinq serveurs ont changé, l'un d'eux s'est mis à accorder un droit d'écriture.*

## Ce que le client mystère ne verra jamais

Revenons en cuisine. Le billet Cisco résume la limite centrale : la baseline compare les noms des outils listés, pas leurs descriptions ni leur code. Le README est un peu plus large, puisqu'il compare aussi capacités, nom-version et scopes. La conclusion ne change pas. Un changement derrière une liste d'outils inchangée passe inaperçu. Même plat, même nom sur la carte, autre recette.

Ce n'est pas un détail. La spec MCP elle-même prévient que les descriptions d'outils et leurs annotations « should be considered untrusted, unless obtained from a trusted server ». L'analyse publiée fin septembre par al-ice.ai le formule autrement : une baseline de configuration ne règle ni l'empoisonnement des descriptions d'outils, ni le problème d'inventaire. Le texte qui guide l'agent est précisément ce que l'audit externe ne regarde pas.

S'ajoutent les angles morts de périmètre. Rien sur l'isolation d'exécution, la chaîne d'approvisionnement, le traitement des données ou la configuration côté hôte. L'observabilité et l'authentification ne sont couvertes qu'en partie. Pour un opérateur, ce sont pourtant les questions qui comptent le jour d'un incident : qu'a fait l'agent, avec quelles données, et qui d'autre partageait l'environnement d'exécution ?

Viennent enfin les limites déclarées par le README, à connaître avant d'interpréter un rapport :

- seul le transport Streamable HTTP est supporté, pas un serveur qui ne parle que SSE (Server-Sent Events, l'ancien mode de streaming) ;
- la découverte se limite aux endpoints `/mcp` et `/` ;
- seule la première page de chaque inventaire est lue, donc un long catalogue d'outils n'est vu qu'en partie ;
- derrière un proxy TLS d'inspection, le contrôle 2.2 refuse de noter. Sondez depuis un poste qui échappe à l'inspection de votre propre réseau.

Un second outil arrive à la même frontière. Cyberwatch audite à distance un serveur MCP déclaré comme actif réseau. Il évalue automatiquement 16 des 55 recommandations et renvoie les 39 autres à une vérification manuelle, avec un niveau 2 optionnel. Trois règles lisent un JWT (le format de jeton d'accès signé) sans en vérifier la signature. Certains résultats, comme un jeton valide plus d'une heure, sont marqués « à revoir » plutôt que tranchés.

Les définitions diffèrent, mais le constat converge : moins de la moitié du benchmark reçoit un verdict tranché de l'extérieur. C'est 24 recommandations sur 55 côté prober, 16 en automatique côté Cyberwatch.

Ce trou des descriptions et du code, c'est celui que la liste blanche à empreintes décrite dans notre article du 28 novembre sur les serveurs MCP tiers cherche à combler côté hôte. Je n'y reviens pas. Le point du jour est plus simple : ne demandez pas au client mystère d'inspecter la cuisine.

## Mode d'emploi : entrée, continu, contrat

Ce qui suit est une proposition d'auteur, pas une procédure CIS. Pour un opérateur ou un infogérant (MSP, Managed Service Provider) qui branche des agents sur des serveurs qu'il ne possède pas, l'audit externe se joue en trois temps.

```mermaid
sequenceDiagram
  participant Op as Opérateur / MSP
  participant P as Prober
  participant S as Serveur MCP tiers
  Op->>P: 1. Sondage d'entrée, baseline enregistrée
  P->>S: OAuth, appels réels sur outils et ressources
  S-->>P: Preuves observées sur le fil
  P-->>Op: Rapport JSON, PASS/FAIL et UNKNOWN au 1er passage
  Op->>Op: 2. Approbation et questions fournisseur (19 hors portée)
  Note over Op,S: Quelques semaines plus tard
  Op->>P: 3. Re-sondage planifié
  P-->>Op: Dérive sur capacités, nom/version, scopes
  Note over P,S: Angle mort, descriptions et code des outils non comparés
  Op->>Op: 4. Revue humaine avant toute écriture en production
```
*Le cycle de vie d'un serveur MCP tiers vu par l'opérateur, angle mort compris.*

**L'entrée.** On sonde avant l'onboarding, et le rapport rejoint le dossier d'approbation. L'outil demande Python 3.12 ou plus et le gestionnaire `uv` :

```bash
uv tool install git+https://github.com/astrix-security/CIS-MCP-Benchmark-Prober
cis-mcp-probe mcp.deepwiki.com --update-baseline
cis-mcp-probe mcp.deepwiki.com
```

L'option `--json` exporte preuves et remédiation, `--info` énumère ce que le serveur expose sans rien contrôler.

**Le continu.** On re-sonde à cadence fixe, et à chaque nouvelle révision de la spec. Les trois contrôles à baseline deviennent un détecteur de dérive. Ma proposition, sans chiffre sourcé derrière : hebdomadaire pour les serveurs qui ont un droit d'écriture, mensuelle pour ceux en lecture seule. La spec MCP s'est dotée d'une politique de dépréciation avec une fenêtre minimale de douze mois. Les serveurs, eux, bougent en semaines.

**Le contrat.** Les 19 recommandations hors portée et les angles morts du prober deviennent des questions au fournisseur.

### Quatre précautions avant de lancer la sonde

**L'autorisation.** Le prober n'est pas passif. Il appelle des outils, lit des ressources et envoie un corps de requête surdimensionné. Le README est explicite : « Point it at a server you are authorised to test ». Ma lecture : sur un SaaS tiers, un sondage non annoncé peut sortir des conditions d'utilisation, déclencher des alertes chez l'éditeur ou produire des effets de bord. Autorisation écrite, ou tenant de test.

**Le compte de sonde.** Les scopes OAuth accordés dépendent du compte utilisé pour le login. Un compte dédié, à privilèges minimaux, donne une mesure reproductible. Pour un MSP, sonder par serveur plutôt que par client mutualise l'effort. Gardez simplement en tête que le contrôle des scopes reflète le compte de sonde, pas celui de chaque client.

**Les jetons.** Jetons OAuth et baselines sont mis en cache dans `~/.cis-mcp-probe/`, le répertoire personnel de celui qui lance la sonde. Traitez ce dossier comme un secret : poste dédié ou conteneur jetable.

**L'automatisation.** Le login interactif exclut aujourd'hui un pipeline d'intégration continue. Cisco liste justement parmi les contributions bienvenues l'authentification sans navigateur, les formats CI et code scanning, l'intégration aux workflows d'approbation, la découverte depuis les plateformes d'agents, les webhooks de dérive et la comparaison des descriptions d'outils. Qui en a besoin maintenant l'écrit lui-même, ou attend.

Un mot de maturité. Au 20 décembre, le dépôt affiche 0 étoile, 2 forks et 88 commits. Le billet a deux jours, et je n'ai trouvé aucune couverture de presse indépendante à ce stade. C'est un point de départ sérieux, pas un standard de fait.

![Audit externe d’un serveur MCP tiers vu comme une boîte noire](https://storage.googleapis.com/wifirst-tech-blog.firebasestorage.app/images/serveur-mcp-tiers-prober-cis-36-sur-55-inline-3.png)
*Auditer une boîte noire qu'on ne possède pas : la loupe voit l'extérieur, le contrat doit couvrir l'intérieur.*

### Un questionnaire fournisseur indexé sur le CIS

Pas une nouvelle liste de clauses : elles figurent dans notre article du 23 novembre sur le jeton par saut. Plutôt six questions, rattachées aux sections du benchmark que le prober ne peut pas trancher seul. Joignez-y la demande d'autorisation de sondage, dans le même envoi.

1. **Global** : quelles recommandations du CIS MCP Server Benchmark satisfaites-vous, et lesquelles ne pouvez-vous pas satisfaire ? La suggestion vient d'al-ice.ai. Elle est simple et redoutable.
2. **Section 1, versionnage** : à quelle date abandonnez-vous les révisions de protocole antérieures à 2025-06-18, et quand négocierez-vous la 2026-07-28 ?
3. **Section 6, données** : quelles données issues de nos appels conservez-vous, où, et combien de temps ?
4. **Section 7, observabilité** : quels journaux tenez-vous sur nos appels, et sous quel délai nous les remettez-vous en cas d'incident ?
5. **Section 8, chaîne d'approvisionnement** : comment nous prévenez-vous d'un changement de description ou de code d'outil, même à nom constant ?
6. **Section 9, isolation** : comment l'exécution de nos appels est-elle isolée de celle de vos autres clients ?

## Verdict : un filtre d'entrée, pas un certificat

Ma position est nette. Le prober CIS donne à un opérateur le seul audit possible d'un serveur MCP qu'il ne contrôle pas : un instantané externe de 36 contrôles sur 55. C'est un bon filtre d'entrée. C'est surtout un bon détecteur de dérive, et la dérive est le vrai sujet que révèle le billet Cisco. Ce n'est jamais un certificat. Les 19 autres recommandations, et le contenu réel des outils, se négocient au contrat et se surveillent côté hôte.

Le premier éditeur qui vous enverra un rapport tout vert en guise de preuve de sécurité aura mal lu le README. Le premier RSSI qui l'acceptera aussi.

Le client mystère vous dit si la salle est propre et si la carte a changé. Pour la cuisine, il faut le contrat et vos propres contrôles. Ne confondez pas les deux.

Trois décisions à prendre ce trimestre, si vous avez des agents branchés sur des serveurs MCP tiers :

1. **Inventorier, puis sonder d'abord ce qui écrit.** Dressez la liste des serveurs MCP tiers, obtenez l'autorisation, lancez un premier sondage sur ceux qui ont un droit d'écriture. Les autres suivront.
2. **Envoyer le questionnaire indexé CIS.** Les réponses rejoignent le dossier fournisseur et sont revues à chaque renouvellement.
3. **Geler l'écriture sur dérive de scope.** Toute apparition d'un scope d'écriture entre deux passes suspend l'écriture de l'agent jusqu'à revue humaine. La règle tient en une ligne, et c'est exactement le type de changement que les passes de Cisco ont fait remonter.

Dernière chose. Le benchmark est en v1.0.0 et la spec MCP bouge vite. L'analyse d'al-ice.ai note qu'il opérationnalise des connaissances d'incident existantes plutôt que de découvrir de nouvelles menaces, et qu'il faudra le maintenir. Ma lecture : pour un opérateur, c'est une qualité. Il codifie ce que l'on sait déjà, sous une forme qu'on peut enfin opposer à un fournisseur.

Un audit de l'extérieur ne remplace pas la confiance. Il la rend vérifiable, trois semaines à la fois.

_Vues personnelles, pas position Wifirst._

## Sources

1. Cisco Blogs, Tal Skverer et Tomer Schwartz, billet sur le CIS MCP Benchmark Prober (18 décembre 2026) : https://blogs.cisco.com/security/do-your-agents-mcp-servers-pass-the-new-cis-benchmark-test-them-with-our-open-source-prober
2. CIS, communiqué CIS MCP Server Benchmark v1.0.0 (16 septembre 2026) : https://www.cisecurity.org/press-release/cis-releases-cis-mcp-server-benchmark-v1-0-0 (reprise EIN Presswire : https://www.einpresswire.com/article/942834622/cis-launches-ai-mcp-benchmark)
3. GitHub, astrix-security/CIS-MCP-Benchmark-Prober, README et résultats du 8 octobre 2026 (consulté le 20 décembre 2026) : https://github.com/astrix-security/CIS-MCP-Benchmark-Prober ; licence MIT : https://raw.githubusercontent.com/astrix-security/CIS-MCP-Benchmark-Prober/main/LICENSE
4. Spécification MCP révision 2026-07-28 et changelog : https://modelcontextprotocol.io/specification/2026-07-28/changelog ; https://modelcontextprotocol.io/specification/2026-07-28
5. Cisco, annonce de l'intention d'acquérir Astrix Security (4 mai 2026, mise à jour du 29 juin 2026) : https://blogs.cisco.com/news/cisco-announces-intent-to-acquire-astrix-security
6. CIS, Astrix et Cequence, guides compagnons sécurité IA (20 avril 2026) : https://www.cisecurity.org/about-us/media/press-release/cis-astrix-and-cequence-release-new-ai-security-companion-guides
7. GitHub, PR #14 du prober (tableau des 36 contrôles) : https://github.com/astrix-security/CIS-MCP-Benchmark-Prober/pull/14
8. Cyberwatch, documentation conformité CIS MCP : https://docs.cyberwatch.com/help/en/use_compliance/cis_mcp/
9. al-ice.ai Editorial, analyse du CIS MCP Server Benchmark v1 (27 septembre 2026) : https://al-ice.ai/posts/2026/09/cis-mcp-server-benchmark-v1-55-recommendations-ten-domains/
10. CIS, page AI benchmarks (version 1.0.1 listée) : https://www.cisecurity.org/benchmark/ai-benchmarks
