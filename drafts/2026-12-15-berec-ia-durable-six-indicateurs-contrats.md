## Une empreinte que personne n'affiche

Sur 754 modèles d'intelligence artificielle déployés entre 2010 et début 2025, 84 % ne publient aucune information sur leur impact environnemental. 14 % en donnent une idée indirecte. 2 % seulement fournissent un chiffre direct.

Ce décompte vient d'une étude académique (Luccioni et al., 2025). On le retrouve aujourd'hui dans un document beaucoup moins militant : un projet de rapport du BEREC, l'organe qui fédère les régulateurs télécoms européens, adopté pour consultation lors de sa 69e plénière, les 3 et 4 décembre 2026.

Pourquoi un CTO de réseau devrait-il s'en soucier ? Parce que l'IA s'est installée partout dans nos chaînes de services. Elle module la puissance radio la nuit, anticipe les pannes sur des parcs de plusieurs centaines de sites, trie les tickets d'incident avant qu'un humain ne les lise. Chaque fois qu'un opérateur, une DSI de la distribution ou un groupe hôtelier achète un de ces services, il achète aussi de l'électricité, de l'eau et du matériel dont il ne connaît ni la quantité, ni l'origine.

Ses propres clients, eux, finiront par poser la question.

Le BEREC ne crée aucune obligation. Mais il dresse l'inventaire de ce qu'il faudrait mesurer, et il admet qu'aujourd'hui personne ne peut vérifier grand-chose. Il laisse jusqu'au 29 janvier 2027 pour contester ou enrichir ce diagnostic. C'est maintenant que ça se discute.

## Un projet de rapport, pas une règle

Commençons par ce que ce texte n'est pas. Le document BoR (26) 187, *Sustainable AI for greener digital infrastructures*, n'impose rien à personne. C'est un projet de rapport soumis à consultation : ni règlement, ni recommandation. Le BEREC le dit lui-même au §6.1, où il qualifie sa présentation des leviers possibles de « descriptive and does not constitute an endorsement by BEREC of any regulatory measure, pending further assessment ». Le même §6.1 précise que toute mesure contraignante additionnelle relèverait des « competent policymakers », et sa conclusion ajoute qu'elle devrait être « evidence-based, proportionate and justified ».

La méthode est modeste, elle aussi. Une revue de littérature, complétée par douze entretiens avec des institutions européennes, des opérateurs, des équipementiers, des universitaires, des ONG et des organismes de normalisation. Le rapport prévient lui-même que ces entretiens ne sont pas représentatifs du secteur.

Alors pourquoi s'y attarder ? Parce que le périmètre, lui, est ambitieux. Le BEREC refuse de réduire l'empreinte de l'IA à des kilowattheures et à des tonnes de CO2. Il y ajoute l'eau, les ressources non renouvelables, la fabrication du matériel et sa fin de vie, en s'appuyant sur les seize indicateurs de la méthode européenne d'empreinte environnementale des produits (PEF, pour *Product Environmental Footprint*). C'est le bon cadre. C'est aussi celui que presque personne ne renseigne, ce que le rapport reconnaît en qualifiant l'information disponible de « scarce, fragmented and difficult to compare ».

> **Précision de méthode.** Le projet de rapport ne mentionne jamais le Wi-Fi. Il traite des réseaux mobiles et fixes, des data centres et de l'edge. Chaque fois que je transpose ses constats au Wi-Fi managé dans la suite de cet article, il s'agit de mon analyse, pas de celle du BEREC.

Le calendrier est court. Le document est daté du 3 décembre ; le projet est publié sur le site du BEREC le 8 et la consultation ferme le 29 janvier 2027 à 17h00 CET, sans prise en compte des contributions tardives. Les réponses passent par un formulaire EU Survey, en anglais de préférence, avec des renvois précis aux sections et paragraphes. Les contributions non confidentielles seront publiées.

```mermaid
flowchart TB
    A["3 juin 2026 : proposition CADA, COM(2026) 502"] --> B["21 sept. 2026 : étiquette data centres proposée par la Commission"]
    B --> C["3-4 déc. 2026 : BoR (26) 187 adopté pour consultation"]
    C --> D["8 déc. 2026 : publication du projet et appel à contributions"]
    D --> E["29 janv. 2027, 17h00 CET : clôture, aucune contribution tardive"]
    E --> F["2027 : premières étiquettes data centres attendues, sous réserve d'entrée en vigueur"]
    style C fill:#2b3a42,stroke:#00a8cc,stroke-width:2px,color:#fff
    style E fill:#4a2b2b,stroke:#cc0000,stroke-width:2px,color:#fff
```
*Une série de textes européens sur l'empreinte du numérique : à ce jour, aucun n'impose quoi que ce soit au fournisseur d'un service d'IA.*

## Le compteur général ne dit pas qui consomme

Prenez une copropriété. Le compteur électrique général vous dit si l'immeuble est bien isolé, si la chaudière tient la route, si les parties communes gaspillent. Il ne vous dit pas combien consomme l'appartement du troisième étage, ni pour faire quoi.

C'est exactement la limite des indicateurs de data centres. Le plus connu, le PUE (*Power Usage Effectiveness*), rapporte l'énergie totale du site à celle consommée par les équipements informatiques : il mesure le rendement du bâtiment. Ses cousins WUE et CUE font la même chose pour l'eau et pour le carbone.

Tous trois sont normalisés dans la série ISO/IEC 30134, et tous trois sont utiles. Mais le BEREC constate (§5.2) qu'ils ne permettent pas d'attribuer l'impact à l'IA. Un data centre exemplaire peut très bien héberger un modèle surdimensionné pour la tâche qu'on lui confie. Le PUE n'en saura rien.

Pour descendre au niveau de l'appartement, le projet recense au §5.4 six familles d'indicateurs propres au système d'IA :

- **l'énergie** consommée ;
- **l'intensité énergétique ou de calcul**, c'est-à-dire l'énergie rapportée à une unité de travail ;
- **le carbone**, en distinguant l'opérationnel, l'embarqué et le cycle de vie complet ;
- **l'utilisation du matériel** ;
- **l'eau** ;
- **les impacts de cycle de vie**.

Une méthode existe désormais pour ce dernier point. La recommandation ITU-T L.1801, approuvée le 6 février 2026 par l'Union internationale des télécommunications, définit une analyse de cycle de vie (ACV) dédiée aux systèmes d'IA. Elle a un équivalent à l'ETSI, l'organisme européen de normalisation des télécoms. Elle exclut l'agrégation à l'échelle nationale ou régionale : elle mesure un système, pas un pays.

Le §5.6 évoque « a layered assessment approach [...] rather than relying on a single environmental KPI ». Attention à ne pas surinterpréter : la phrase figure dans la partie consacrée aux lacunes et défis des organismes de normalisation, pas dans une recommandation propre au BEREC. L'idée n'en est pas moins juste, et je la reprends à mon compte. Aucun chiffre unique ne résumera l'empreinte d'un service d'IA.

```mermaid
flowchart TB
    A["Système d'IA : énergie, intensité, carbone, utilisation du matériel, eau, cycle de vie (ITU-T L.1801)"] --> D["Évaluation en couches (piste évoquée au §5.6)"]
    B["Infrastructure : PUE, WUE, CUE (ISO/IEC 30134), reporting EED annexe VII"] --> D
    C["Matériel : ACV, 16 indicateurs PEF, renouvellement des accélérateurs"] --> D
    D --> E["Ce qu'un acheteur peut exiger par contrat"]
    style D fill:#2b3a42,stroke:#00a8cc,stroke-width:2px,color:#fff
    style E fill:#2a503a,stroke:#33cc33,stroke-width:2px,color:#fff
```
*Trois couches de mesure : le système d'IA, le bâtiment qui l'héberge, le matériel qui le fait tourner. Aucune ne suffit seule.*

Pourquoi ne pas s'en tenir à l'électricité consommée en production ? Parce que le matériel pèse. Une ACV des puces TPU de Google (Schneider et al., citée par le BEREC) attribue environ 70 à 90 % des émissions du cycle de vie à l'exploitation, moins de 25 % à la fabrication et moins de 5 % à la construction du data centre. La fabrication n'est donc pas un détail. Et elle revient vite : d'après les entretiens du BEREC, les GPU d'entraînement sont renouvelés tous les trois à cinq ans.

![Plaques de verre superposées figurant les couches d'indicateurs au-dessus d'un serveur](https://storage.googleapis.com/wifirst-tech-blog.firebasestorage.app/images/berec-ia-durable-six-indicateurs-contrats-inline-1.png)
*Énergie, eau, cycle de vie du matériel : l'empreinte d'un service d'IA se lit en couches superposées, pas sur un seul cadran.*

## Qui voit les chiffres ? Pas l'acheteur

Votre réfrigérateur porte une étiquette énergie de A à G. Le data centre qui héberge vos services en aura peut-être une en 2027. Le modèle d'IA qui tourne dedans, aucune. Le BEREC note que les étiquettes énergie ou émissions pour l'IA n'existent pas encore ; la Commission a seulement signalé son intérêt par un appel d'offres.

Le cadre européen, tel que le rapport le décrit, ressemble à une tuyauterie dont aucune canalisation ne débouche chez le client.

Côté modèles, d'abord. L'AI Act (règlement (UE) 2024/1689) a été modifié par l'omnibus IA, le règlement (UE) 2026/1744 publié au Journal officiel le 24 juillet 2026. Il impose aux fournisseurs de modèles d'IA à usage général (GPAI) une documentation technique qui inclut la puissance de calcul et la consommation d'énergie, connue ou estimée (article 53, annexe XI). Cette documentation va à l'AI Office et aux autorités nationales, sur demande. Pas d'obligation générale de publication. Le reste relève d'un code de conduite volontaire (article 95), et la Commission n'évaluera les normes d'efficacité énergétique des modèles GPAI que d'ici le 2 août 2028 (article 112).

Côté data centres, la directive efficacité énergétique (UE) 2023/1791, dite EED, impose via son article 12 et son annexe VII la publication d'informations pour les sites d'au moins 500 kW de puissance informatique installée. Le règlement délégué (UE) 2024/1364 en fixe les indicateurs : énergie, PUE, WUE, part de renouvelables, chaleur fatale.

L'étiquette est l'étape suivante, et elle n'est pas acquise. Le 21 septembre 2026, la Commission a proposé un règlement délégué instaurant un schéma commun de notation : une note de A à G pour le PUE et le WUE des sites de 500 kW et plus, avec des obligations à la charge de l'exploitant. Le Parlement et le Conseil disposent de deux mois de contrôle ; ils peuvent objecter, pas amender. Les premières étiquettes sont attendues en 2027. Les cabinets Latham & Watkins et Arthur Cox évoquent une émission annuelle à partir du 15 août 2027, date que je n'ai pas retrouvée dans la communication de la Commission.

Dernier étage : le Cloud and AI Development Act (CADA), proposé le 3 juin 2026 (COM(2026) 502). Selon Norton Rose Fulbright, il prévoit des exigences de durabilité dans des zones d'accélération, mesurées avec les indicateurs du règlement 2024/1364 et sans seuils européens. Là encore, une simple proposition.

```mermaid
flowchart LR
    M["Fournisseur de modèle GPAI"] -- "documentation art. 53, sur demande" --> O["AI Office et autorités nationales"]
    DC["Exploitant de data centre de 500 kW et plus"] -- "reporting EED" --> DB["Base de données européenne"]
    DB --> L["Étiquette A à G proposée, non en vigueur"]
    M -. "pas d'accès direct" .-> C["Client B2B : opérateur, hôtel, enseigne"]
    C --> K["Clauses contractuelles à négocier"]
    style C fill:#4a2b2b,stroke:#cc0000,stroke-width:2px,color:#fff
    style K fill:#2a503a,stroke:#33cc33,stroke-width:2px,color:#fff
```
*Les données existent en partie, mais elles circulent entre fournisseurs et autorités. Le client final, lui, reste en bout de chaîne.*

Le constat est net. L'opérateur, l'hôtelier ou l'enseigne qui achète un service d'IA n'a aucun accès direct à la documentation de l'article 53. Il verra peut-être un jour l'étiquette du data centre. Il ne verra pas ce que consomme le modèle qui tourne dedans.

Le reporting extra-financier ne comble pas le trou. Le BEREC rappelle que l'alignement sur la taxonomie européenne ne vaut pas évaluation de l'empreinte de l'IA : la CSRD (la directive européenne sur le reporting de durabilité) ne suffit pas à répondre à la question.

## Le réseau paie la capacité, pas le volume

Les réseaux de télécommunications ont consommé environ 290 TWh en 2023, soit à peu près 1 % de l'électricité mondiale. Ce chiffre n'a progressé que de 12 % depuis 2019, alors que le trafic était multiplié par quatre. À titre de comparaison, l'Agence internationale de l'énergie (IEA) chiffre les data centres à 415 TWh en 2024, avec un possible doublement d'ici 2030.

Comment le trafic peut-il quadrupler quand la facture électrique bouge à peine ?

Le BEREC appelle ça le découplage (§3.3.2) : la consommation d'un réseau dépend de sa configuration et de sa capacité installée, pas du trafic instantané. Traduction : un octet de plus ne coûte presque rien. Une antenne de plus, une bande de fréquences de plus ou un équipement qui ne peut plus se mettre en veille, si.

C'est là que le rapport place le vrai risque. Pas dans le volume de trafic généré par l'IA, mais dans trois effets de bord : la densification des réseaux pour l'absorber, la croissance du trafic montant (uplink), et la disparition des périodes creuses qui permettent aujourd'hui les modes veille. Le BEREC reconnaît que l'impact électrique de l'uplink n'a pas encore été quantifié. Il le traite comme un risque de planification.

Les projections divergent. Dans le scénario le plus disruptif de la GSMA (l'association mondiale des opérateurs mobiles), où l'IA dépasse 50 % du trafic mobile, l'énergie de base du réseau augmenterait de 15 à 25 % sans optimisation efficace. Nokia projette un trafic IA égal ou supérieur au trafic humain d'ici 2028 ; le BEREC y voit un scénario plausible, pas une trajectoire établie. Je reprends ces deux chiffres du rapport, sans les avoir revérifiés à la source.

Sur un point, le projet est déjà daté. Il cite une mesure d'Ericsson d'avril 2025 : 0,06 % du trafic mobile lié à l'IA générative, observé sur une semaine, 21 applications et un seul réseau d'un marché mature. L'Ericsson Mobility Report de novembre 2026, sur 29 applications et une période fin septembre-début octobre 2026, mesure environ 0,31 %. Cinq fois plus en dix-huit mois.

Le plus intéressant est ailleurs. Selon Ericsson, le ratio descendant/montant de ce trafic est passé de 75:25 en 2025 à 70:30 en 2026. Le volume reste marginal, et la mesure porte sur un périmètre restreint. Mais la direction va dans le sens de l'inquiétude du BEREC sur l'uplink.

![Centre de supervision réseau, courbe de trafic montant qui s'épaissit](https://storage.googleapis.com/wifirst-tech-blog.firebasestorage.app/images/berec-ia-durable-six-indicateurs-contrats-inline-2.png)
*Plus de trafic montant, moins de creux nocturnes : la mise en veille des équipements radio devient plus difficile à programmer (hypothèse de l'auteur, à instrumenter).*

Voici ma transposition au Wi-Fi, que je signale comme telle : le rapport ne dit rien des réseaux sans fil d'entreprise, et les données Ericsson concernent le mobile. Une borne Wi-Fi dans un hôtel ou une résidence vit au rythme de ses occupants. La nuit, le trafic chute, et c'est dans ces creux que les mécanismes d'économie d'énergie trouvent leur marge.

Si des usages montants et un trafic agentique permanent (des agents logiciels qui dialoguent en continu avec des services distants) viennent remplir ces creux, la marge se réduit. C'est une hypothèse, pas un constat. Elle se vérifie avec des données que tout opérateur possède déjà : courbes horaires par borne, part montante du trafic, durée effective des périodes de veille. Il faut simplement commencer à les lire sous cet angle.

Même prudence pour l'edge. L'IEA estime que, sous certaines hypothèses, rapprocher l'inférence des utilisateurs peut produire des économies nettes. Le BEREC rappelle que l'edge a sa propre consommation, son propre refroidissement et son propre cycle de vie. Il cite au passage l'*European Edge Continuum*, démontré au MWC 2026 par Deutsche Telekom, Orange, Telefónica, TIM et Vodafone. Inférence locale ou dans le cloud, la conclusion ne change pas : il faut des indicateurs des deux côtés.

## Le gain vient du ML discret, pas du chatbot

C'est le passage le plus utile du rapport, et sans doute le moins commenté. Sur le *handprint* (l'empreinte positive, ce que l'IA permet d'économiser ailleurs), le BEREC est clair : les bénéfices les plus significatifs ne viennent pas de l'IA générative. Ils viennent de l'apprentissage automatique (ML) classique, de l'analytique prédictive et des systèmes experts (§4 et §4.5).

Les cas matures cités n'ont rien de spectaculaire : optimisation énergétique du réseau d'accès radio grâce aux modes veille, maintenance prédictive, pilotage du refroidissement, gestion des batteries, planification réseau. Pas de quoi remplir une keynote. De quoi remplir un tableau de bord énergétique, en revanche.

Le rapport pose lui-même deux bémols. Sa base probante repose sur des retours d'opérateurs, sans évaluation des effets rebond. Et quand un acteur interrogé cite environ 20 % de réduction du trafic sortant grâce à l'optimisation du CDN (réseau de diffusion de contenus) et du routage, le bénéfice environnemental n'est pas démontré. Logique, avec le découplage vu plus haut : moins d'octets ne signifie pas automatiquement moins de kilowattheures.

Plus largement, il n'existe pas de consensus scientifique sur l'impact net de l'IA (§3.4). Le BEREC renvoie à une évaluation au cas par cas, selon les méthodes ITU-T L.1480 et L.1801. En France, l'Arcep a publié en mai 2026, avec le PEReN (le pôle d'expertise de la régulation numérique), un rapport montrant que les plus grands modèles consomment le plus par requête, et que certains modèles plus sobres donnent des réponses aussi pertinentes. Le choix du modèle est déjà un levier.

Ma transposition au Wi-Fi, encore une fois signalée comme telle : les analogues sont évidents. Mise en veille radio des bornes aux heures creuses, prévision de charge, maintenance prédictive qui prolonge la durée de vie des équipements, pilotage de la climatisation des locaux techniques. C'est là que se trouve le gain plausible, bien plus que dans l'assistant conversationnel greffé sur la console de supervision.

Une règle en découle, que le rapport esquisse et que j'applique telle quelle à nos achats : mesurer aussi le coût de l'IA qui produit le gain. Un moteur qui fait économiser de l'énergie aux bornes doit déclarer ce qu'il consomme pour y parvenir. Sinon, on encaisse les économies et on oublie la facture.

Le rapport ouvre enfin une piste qui parlera aux ingénieurs réseau, le *network-efficient AI design* : des bonnes pratiques pour les motifs de trafic des applications d'IA, sur le modèle des *IoT Device Connection Efficiency Guidelines* de la GSMA. Moins de signalisation, regroupement des échanges non urgents, pas de rafales synchronisées. Applicabilité et bénéfices nets restent à valider, précise le BEREC. Mais quiconque a vu des centaines de terminaux se reconnecter à la même seconde après une coupure en comprend l'intérêt.

## Ma position : la clause avant la loi

Le BEREC ne tranche pas. Moi, si.

N'attendez pas un texte contraignant. Il viendra peut-être : le rapport note que le Digital Networks Act, aujourd'hui à l'état de proposition, pourrait offrir un cadre aux futurs travaux du BEREC sur les données environnementales, sous réserve de ses dispositions finales. Mais entre un projet de rapport, une étiquette proposée et une proposition de règlement, rien n'oblige aujourd'hui un fournisseur d'IA à dire à son client ce que consomme son service.

Le contrat, lui, peut l'y obliger.

Voici ce que je mettrais dans tout appel d'offres AIOps (exploitation informatique assistée par IA) ou de service d'IA, en m'inspirant des six familles du §5.4 :

1. **Énergie par inférence**, ou par volume de requêtes, avec la méthode de mesure.
2. **Localisation des calculs**, et donc le mix électrique associé.
3. **Eau** : WUE des sites concernés et, si possible, part attribuable au service.
4. **Taux de renouvellement du matériel** d'inférence et d'entraînement.
5. **Méthode déclarée** : ISO/IEC 30134 pour l'infrastructure, ITU-T L.1801 pour le système d'IA.
6. **Vérification indépendante** des chiffres fournis.

Ces exigences ne sortent pas de nulle part. Parmi les approches listées au §6 figurent la transparence fondée sur des méthodes normalisées et la vérification indépendante. Le BEREC note qu'une divulgation obligatoire exigerait d'en examiner la nécessité, la proportionnalité, la charge administrative et les enjeux de confidentialité. Entre un acheteur et son fournisseur, cet examen tient en une négociation.

![Signature d'un contrat d'achat à côté d'une tablette affichant des pictogrammes environnementaux](https://storage.googleapis.com/wifirst-tech-blog.firebasestorage.app/images/berec-ia-durable-six-indicateurs-contrats-inline-3.png)
*Tant qu'aucun texte n'impose la publication, l'empreinte de l'IA se négocie au moment de la signature.*

Le premier contrat qui exige ces chiffres obtiendra probablement des estimations grossières. Tant mieux. Une estimation écrite, datée, méthode à l'appui, vaut mieux qu'un silence, et elle donne au fournisseur une raison concrète d'instrumenter. Les clients hôteliers et retail soumis au reporting de durabilité finiront par demander l'empreinte de leurs services numériques. Mieux vaut avoir la réponse avant la question.

Second geste : répondre à la consultation. Une précédente consultation du BEREC sur la soutenabilité du numérique pour les utilisateurs finaux, BoR (24) 81, n'avait reçu que cinq réponses. Cinq. À ce niveau de participation, une contribution d'opérateur argumentée se lit. Trois pistes concrètes : signaler que le chiffre de trafic IA cité est dépassé, demander que les réseaux d'accès d'entreprise et le Wi-Fi entrent dans le champ des prochains travaux, et verser au dossier des données réelles sur l'évolution de la part montante.

La réglementation prendra son temps. Vos contrats, eux, arrivent à échéance bien plus tôt.

---

_Vues personnelles, pas position Wifirst._

## Sources

1. [BEREC, BoR (26) 187, Draft BEREC Report on Sustainable AI for greener digital infrastructures, 03/12/2026 (PDF)](https://www.berec.europa.eu/system/files/2026-12/BoR%20%2826%29%20187_Draft%20BEREC%20Report%20on%20Sustainable%20AI%20for%20greener%20digital%20infrastructures_0.pdf)
2. [BEREC, page de la consultation publique, clôture le 29/01/2027 à 17h00 CET](https://www.berec.europa.eu/en/public-consultations-calls-for-inputs/public-consultation-on-the-draft-berec-report-on-sustainable-ai-for-greener-digital-infrastructures-understanding-the-environmental-implications-of-ai-in-the-telecoms-and-ict-sector)
3. [BEREC, page document du projet de rapport, 08/12/2026](https://www.berec.europa.eu/all-documents/berec/reports/draft-berec-report-on-sustainable-ai-for-greener-digital-infrastructures-understanding-the-environmental-implications-of-ai-in-the-telecoms-and-ict-sector)
4. [BEREC, débriefing public de la 69e plénière, 09/12/2026](https://www.berec.europa.eu/index.php/en/events/public-debriefing-on-the-outcomes-of-the-69th-berec-ordinary-meetings)
5. [EU Survey, formulaire de contribution à la consultation](https://ec.europa.eu/eusurvey/runner/sustainable_AI)
6. [BEREC, résultats de la consultation sur le projet de rapport BoR (24) 81, 06/06/2024](https://www.berec.europa.eu/document-categories/berec/reports/berec-report-on-the-outcome-of-the-public-consultation-on-the-draft-berec-report-on-ict-sustainability-for-end-users)
7. [Ericsson Mobility Report, novembre 2026, GenAI traffic in network](https://www.ericsson.com/4ad590/assets/local/reports-papers/mobility-report/documents/2026/emr-november-2026-genai-traffic-in-network.pdf)
8. [Ericsson, GenAI data traffic today, juin 2025](https://www.ericsson.com/en/reports-and-papers/mobility-report/articles/genai-data-traffic-today-june-2025)
9. [Commission européenne, nouveau système de notation des data centres, 21/09/2026](https://commission.europa.eu/news-and-media/news/making-data-centres-energy-efficient-thanks-new-eu-rating-system-2026-09-21_en)
10. [Latham & Watkins, proposition d'étiquette de durabilité obligatoire pour les data centres, 09/2026](https://www.lw.com/en/insights/2026/09/European%20Commission%20Proposes%20Mandatory%20Sustainability%20Label%20for%20Data%20Centres)
11. [Commission européenne, proposition de Cloud and AI Development Act (CADA), 03/06/2026](https://digital-strategy.ec.europa.eu/en/library/proposal-cloud-and-ai-development-act-cada)
12. [Norton Rose Fulbright, The Cloud and AI Development Act et les permis de data centres, 11/2026](https://www.nortonrosefulbright.com/en/insights/publications/2026/11/the-cloud-and-ai-development-act-data-centre-permitting-and-the)
13. [Arcep, enjeux environnementaux de l'IA générative, 21/05/2026](https://en.arcep.fr/news/press-releases/view/n/environmental-challenges-generative-ai-210526.html)
14. [BEREC, page Sustainability](https://www.berec.europa.eu/en/berec/sustainability)
15. [UIT, recommandation ITU-T L.1801 (02/2026)](https://www.itu.int/dms_pubrec/itu-t/rec/l/T-REC-L.1801-202602-I!!SUM-HTM-E.htm)
16. [IEA via DatacenterDynamics, consommation des data centres à 945 TWh en 2030](https://datacenterdynamics.com/en/news/iea-data-center-energy-consumption-set-to-double-by-2030-to-945twh) ; [Cuatrecasas, publication de l'omnibus IA](https://www.cuatrecasas.com/en/global/intellectual-property/art/digital-omnibus-ai-has-been-published)
17. [Arthur Cox, Data centres: new regulation on rating scheme and consultation on minimum performance standards](https://www.arthurcox.com/insights/data-centres-new-regulation-on-rating-scheme-and-consultation-on-minimum-performance-standards/)
