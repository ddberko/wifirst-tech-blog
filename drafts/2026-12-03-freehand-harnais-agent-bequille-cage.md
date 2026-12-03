## Le paradoxe de l'agent trop bien encadré

Depuis deux ans, les entreprises achètent leurs agents d'intelligence artificielle comme elles achetaient autrefois leurs progiciels : par couches. Une consigne de plusieurs milliers de mots pour cadrer le modèle, une boîte à outils spécialisés, des règles de mémoire, des délais d'attente réglés à la main, et un contrat pluriannuel pour tenir l'ensemble. Chaque couche promet un agent plus fiable. Personne ne se demande ce qui arrive quand le modèle devient meilleur que la couche censée le guider.

Le 1er décembre, une équipe de Microsoft a publié une étude qui pose exactement cette question. Son outil, Freehand, retire presque tout : une description de 200 mots, un terminal, un compteur. Selon ses auteurs, sur les modèles les plus puissants, il fait mieux en moyenne que les outils officiels d'OpenAI, d'Anthropic et de Google, pour un coût moyen presque divisé par deux.

Le sujet dépasse la querelle de développeurs. Toute DSI qui fait tourner des agents en production, pour trier des tickets, diagnostiquer un incident ou automatiser du back-office, paie aujourd'hui cette couche d'orchestration. Chez un opérateur comme Wifirst, qui exploite le Wi-Fi d'hôtels, de magasins, d'entreprises et de résidences étudiantes, c'est le centre de supervision réseau qui est en première ligne. La question est désagréable : et si une partie de ce qu'on paie était une dette qui se déprécie à chaque nouvelle génération de modèles ?

L'étude contient aussi son propre contre-argument. C'est lui qui la rend vraiment utile.

## Un harnais, c'est le classeur qu'on remet à l'intérimaire

Un modèle de langage, seul, ne fait rien : il produit du texte. Pour qu'il agisse, qu'il lance une commande, lise un fichier ou ouvre une page web, il faut un programme autour de lui. Ce programme décrit son rôle au modèle, lui fournit des outils, exécute ce qu'il demande et gère sa mémoire. On l'appelle le harnais (*agent harness*). Codex chez OpenAI, Claude Code chez Anthropic et Gemini CLI chez Google en sont les versions officielles, celles que livre l'éditeur du modèle.

Pensez au classeur de procédures qu'on remet à un intérimaire le premier jour. Où sont les outils, dans quel ordre procéder, combien de temps attendre avant de relancer, quoi noter, quoi oublier. Pour un débutant, ce classeur est une bénédiction : il lui évite les erreurs grossières. Pour un ingénieur senior avec quinze ans de maison, c'est une camisole. Il passe sa journée à cocher des étapes inutiles, et parfois à contourner celles qui l'empêchent de bien travailler.

Les auteurs condensent cette intuition en une phrase : « For weaker models these presets are a crutch; for frontier models they become a cage. » Béquille pour les modèles modestes, cage pour les modèles de pointe.

Freehand pousse donc le curseur à l'extrême. D'après [le dépôt GitHub](https://github.com/microsoft/FreeHand) et le papier, le modèle reçoit quatre choses, et rien d'autre :

- **une description d'environ 200 mots**, factuelle, sans consigne de méthode ;
- **un seul outil, `bash`**, le terminal Unix. Le modèle fixe lui-même le délai d'expiration de chaque commande et peut lancer des tâches en arrière-plan ;
- **un historique qu'il élague lui-même**, au lieu d'une compression automatique déclenchée quand la mémoire atteint un seuil ;
- **un compteur affiché à chaque tour** : taille du contexte, tokens consommés (dont la part servie depuis le cache), coût cumulé, temps écoulé.

Avant d'attaquer la tâche, le modèle n'a lu qu'environ 350 tokens et ne connaît qu'un outil. Pour comparaison, la page du projet indique que le prompt de Codex dépasse à lui seul 3 000 mots. Le papier insiste sur la nature du compteur : il dit au modèle où il en est, jamais ce qu'il doit faire. La formule des auteurs tient en une ligne, « give the model a shell, its own memory, and a meter » : un terminal, sa propre mémoire, un compteur.

```mermaid
flowchart TB
    A["Harnais classique : fixé avant la tâche<br/>Prompt de méthode de plusieurs milliers de mots<br/>Outils spécialisés<br/>Délais d'expiration fixes<br/>Compression de mémoire à seuil"]
    B["Freehand : décidé par le modèle<br/>Description d'environ 200 mots<br/>Un seul outil, bash<br/>Délai choisi commande par commande<br/>Historique élagué par le modèle<br/>Compteur : contexte, tokens, coût, temps"]
    H["Reste à l'hôte dans les deux cas<br/>Isolation, identifiants à portée limitée<br/>Budget total, journal d'audit indépendant"]
    A --> H
    B --> H
    style A fill:#4a2b2b,stroke:#cc6633,stroke-width:2px,color:#fff
    style B fill:#2a503a,stroke:#33cc33,stroke-width:2px,color:#fff
    style H fill:#2b3a42,stroke:#00a8cc,stroke-width:2px,color:#fff
```
*Qui décide quoi : Freehand transfère au modèle les choix de méthode, pas le contrôle de l'environnement.*

Ce que le schéma montre en creux est le vrai sujet. La case du bas ne bouge pas. Freehand retire tout ce que le harnais prescrit au modèle ; il ne retire rien de ce que l'environnement doit contrôler.

## Les chiffres, avec leur périmètre exact

Commençons par une image. Une tâche de réservation sur OSWorld 2.1, un banc d'essai où l'agent pilote un ordinateur par son interface graphique. Avec le modèle GPT-6-astra sous Codex, l'agent enchaîne 430 appels, tourne 76 minutes, consomme 50,7 millions de tokens et coûte 57,45 USD, pour finalement rater la réservation. Le même modèle sous Freehand s'en tire en 139 appels, 21 minutes, 2,86 millions de tokens et 9,95 USD. Réservation réussie.

C'est un essai unique, mis en avant par les auteurs sur [la page du projet](https://microsoft.github.io/FreeHand/). Une anecdote, pas une distribution. Elle donne pourtant l'ordre de grandeur de ce que coûte un agent qui s'enlise. Les résultats agrégés sont moins spectaculaires, et c'est tant mieux : ils sont plus crédibles. Tous les chiffres qui suivent sont ceux des auteurs.

**Le périmètre.** Freehand est évalué sur 11 configurations, et non quinze comme un calcul rapide le laisserait croire. Cinq benchmarks sont passés chacun avec deux modèles de pointe, GPT-6-astra (nous reprenons l'orthographe du papier) et Claude Opus 5.5 : cela fait dix. La onzième est Gemini 4 Carbon, testé sur le seul Terminal-Bench 4. Trois familles de modèles, donc, mais une couverture Google minimale. Les cinq bancs d'essai mêlent code, ligne de commande, interface graphique et automatisation de bureau : Terminal-Bench 4 (63 tâches), Terminal-Bench Science (70 tâches), Agents' Last Exam, OSWorld 2.1 et AutomationBench. Au total, 191 rounds, de deux à cinq par benchmark, tous en effort de raisonnement *high*.

**La précision : +5,1 points en moyenne** face au harnais officiel du même modèle. C'est une moyenne macro, où chaque configuration pèse autant que les autres. Pondérée par le nombre de tâches, elle passe à +5,4 points. Sans la configuration Gemini, elle descend à +4,8 points (63,2 % contre 58,4 %). L'écart va de +0,9 point (Terminal-Bench Science avec Opus 5.5) à +7,9 points (OSWorld 2.1 avec GPT-6-astra).

**Le coût : -49 %.** C'est le rapport entre deux coûts moyens par tâche, aux tarifs catalogue : 3,73 USD pour Freehand contre 7,34 USD pour les harnais officiels, sur les 11 configurations. Ce n'est pas la moyenne des réductions configuration par configuration, qui tombe à -46 %. Les économies vont d'environ 30 % à plus de 70 % selon les cas. Les benchmarks les plus chers, OSWorld et Terminal-Bench, tirent le chiffre global vers le haut.

![INLINE 1](https://storage.googleapis.com/wifirst-tech-blog.firebasestorage.app/images/freehand-harnais-agent-bequille-cage-inline-1.png)
*Empiler des couches de contrôle, ou confier au modèle une simple barre d'acier et un compteur : c'est l'opposition que mesure Freehand.*

**Le temps, à manier avec précaution.** On lit que les harnais concurrents seraient 17 à 62 % plus lents. Le périmètre est étroit : une réexécution de contrôle sur 44 tâches communes (440 essais), avec GPT-6-astra et Opus 5.5, sur la même machine, le même point d'accès API et dans la même fenêtre horaire. Selon l'annexe du papier, en temps relatif moyen, Pi met 1,17 fois le temps de Freehand, Codex et Claude Code 1,22 fois, DeepSeek Harness 1,28 fois, OpenCode 1,62 fois. Ce sont des moyennes, pas une garantie tâche par tâche.

**La solidité.** Les auteurs recourent à des tests de permutation appariés et à un bootstrap à deux niveaux, deux techniques classiques de rééchantillonnage. Ils déclarent significatifs les gains agrégés de score et de coût (p < 0,001). Mais ils reconnaissent que Terminal-Bench 4 et Terminal-Bench Science, avec 63 et 70 tâches, manquent de puissance pour trancher isolément des écarts de 2 à 6 points. Le +0,9 point sur Terminal-Bench Science ne se distingue donc pas du bruit. Le *onze sur onze* est vrai en comptage, pas en preuve configuration par configuration.

Deux réserves encore. Certains relevés de coût manquent côté concurrents, notamment pour Gemini CLI sur Terminal-Bench 4. Les auteurs les traitent comme des bornes basses, ce qui introduit dans la comparaison un biais dont le sens n'est pas tranché. Surtout, aucune réplication indépendante n'existe à ce jour. Au relevé de [Ground Truth](https://groundtruth.day/news/microsoft-freehand-agent-harness-paper.html), le dépôt affichait 26 étoiles, aucune release, et une issue demandant aux auteurs de vérifier les métadonnées du papier.

## Le gain vient de ce qu'on retire

Devant un tel résultat, le réflexe est de chercher l'ingrédient magique. La mémoire auto-gérée ? Le compteur ? Les ablations des auteurs, ces expériences où l'on retire ou ajoute un composant pour mesurer son poids, pointent ailleurs. Elles ont été menées sur GPT-6-astra uniquement.

**Retirer la mémoire auto-gérée** ne change presque rien au score : deux ou trois dixièmes de point d'écart sur Agents' Last Exam comme sur Terminal-Bench 4, soit des résultats indiscernables. Le coût, lui, grimpe de 19 % sur le premier (2,28 USD par tâche contre 1,92 USD) et de 7 % sur le second. La mémoire éditable optimise la facture, pas la précision.

**Greffer sur Freehand le prompt et les outils de Codex** fait mal. Le score tombe à 63,7 % sur Agents' Last Exam, contre plus de 67 % sans la greffe, et le coût passe à 3,23 USD par tâche. Sur Terminal-Bench 4, le score tombe à 54,6 %, contre environ 57 %, pour 4,78 USD. Ajouter de la prescription dégrade à la fois la qualité et la facture.

**Le minimalisme rigide ne suffit pas non plus.** mini-swe-agent, un autre harnais réduit au seul terminal, impose un déroulé figé et un délai d'expiration fixe de 30 secondes. Il obtient 53,7 % sur Terminal-Bench 4, pour 4,21 USD par tâche. Moins bien que Freehand.

La leçon est plus fine qu'un simple *moins, c'est mieux*. Le nombre d'outils n'est pas la variable. La variable, c'est qui décide. Un harnais minuscule qui impose sa méthode reste une cage ; un harnais minuscule qui laisse le modèle choisir son rythme, ses délais et sa stratégie le libère. Une limite toutefois : à notre lecture, le papier n'isole pas l'effet du compteur par une ablation dédiée. On ignore donc ce qu'il pèse seul.

## Ce que l'hôte ne délègue jamais

Retirer les garde-fous du prompt ne veut pas dire retirer les garde-fous. Cela veut dire les déplacer.

Le README du dépôt est d'une franchise salutaire. Freehand est en version alpha. Il n'a ni bac à sable (*sandbox*), ni demande d'approbation avant exécution : les commandes tournent avec les droits de l'utilisateur. Le dépôt conseille un conteneur ou une machine virtuelle et traite le contenu du code analysé comme une entrée non fiable. Les fichiers d'instructions comme `AGENTS.md` ne sont chargés que dans des dossiers déclarés de confiance.

Le papier, lui, précise que toutes les expériences ont tourné en conteneur ou en machine virtuelle, avec des identifiants à portée limitée. Il renvoie explicitement à l'hôte les permissions, l'isolation et les budgets totaux. Les deux affirmations sont vraies en même temps : l'outil n'impose pas d'isolation, l'expérience l'imposait. C'est toute la distance entre un résultat de laboratoire et une mise en production.

Pour un exploitant, c'est là que la valeur se déplace, et la responsabilité avec elle. Quatre éléments ne doivent jamais dépendre du modèle :

- **l'isolation** : une machine virtuelle jetable par intervention, détruite à la fin ;
- **les identifiants** : une portée limitée au site ou au client concerné, une durée de vie courte ;
- **les commandes** : une liste blanche (*allowlist*) des commandes autorisées, comme le suggère [explainx](https://explainx.ai/blog/microsoft-freehand-bitter-lesson-agent-harness-december-2026) ;
- **le budget** : un plafond appliqué par l'hôte. Le compteur de Freehand est une idée à reprendre telle quelle dans n'importe quel harnais maison, mais il reste consultatif. Un modèle qui le voit peut décider de l'ignorer ; un coupe-circuit ne négocie pas.

Reste l'audit, que le papier traite peu. Un modèle qui élague et réécrit son propre historique ne peut pas servir de registre. Nous l'écrivions en octobre à propos des agents qui effacent leurs traces : le journal doit être tenu hors du modèle, par l'hôte, commande par commande. Ce journal suffit à tracer les actions. Couper la mémoire auto-gérée n'a d'intérêt que si l'on veut, en plus, conserver le contexte tel que le modèle l'a vu, sans réécriture de sa part. L'ablation en donne le prix : un score quasi inchangé, pour 7 à 19 % de coût en plus. Un exploitant soumis à des exigences d'audit strictes peut payer ce surcoût en connaissance de cause.

![INLINE 2](https://storage.googleapis.com/wifirst-tech-blog.firebasestorage.app/images/freehand-harnais-agent-bequille-cage-inline-2.png)
*Le bac à sable appartient à l'hôte, pas au modèle : c'est la partie du dispositif qui ne se déprécie pas.*

## Béquille pour les petits modèles

Si l'histoire s'arrêtait là, elle plaiderait pour jeter tous les harnais à la benne. Le papier lui-même l'interdit.

Sur Terminal-Bench 4, les auteurs ont refait l'exercice avec des modèles de gamme inférieure, en moyenne sur cinq rounds. Le résultat s'inverse. Codex devance Freehand de 5,7 points avec GPT-6 Sol (34,9 % contre 29,2 %). Claude Code le devance de 6,7 points avec Claude Sonnet 5.5, et le harnais de DeepSeek de 5,1 points avec DeepSeek V4.1 Flash. Attention, ce 5,1 n'a aucun rapport avec le gain moyen de 5,1 points cité plus haut : la coïncidence est fortuite. Sur les trois configurations de pointe du même benchmark, c'est Freehand qui mène, de 2,5 à 7,6 points.

Freehand reste nettement moins cher sur ces petits modèles. Mais il réussit moins de tâches, et un ticket mal qualifié coûte souvent plus cher que les tokens économisés.

Pour vérifier que ce basculement n'est pas un artefact, les auteurs ont utilisé une méthode de différence-de-différences. Le principe : comparer l'écart entre harnais sur le petit modèle et sur le grand modèle d'une même famille. L'effet *béquille puis cage* atteint +13,7 points côté Claude (p < 0,001). Côté GPT-6, il atteint +8,3 points, à la limite de la significativité (p = 0,053). Les deux familles regroupées donnent +11,0 points (p < 0,001).

C'est, à mes yeux, la partie du papier qui compte le plus pour un exploitant. Les petits modèles sont ceux qu'on fait tourner à volume : tri de tickets, qualification d'alertes, premières réponses. Nous avions creusé en octobre le coût par tâche de Haiku 5.5 : à volume, c'est lui qui fait l'économie. Or c'est précisément la zone où le harnais officiel, avec son classeur de procédures, garde l'avantage. L'intérimaire a besoin de son classeur.

Où se situe la bascule entre les deux régimes ? Personne ne le sait. Les auteurs rangent la localisation de ce point de croisement parmi leurs pistes futures, et un commentaire sur Hugging Face pose déjà la question pour les modèles intermédiaires.

![INLINE 3](https://storage.googleapis.com/wifirst-tech-blog.firebasestorage.app/images/freehand-harnais-agent-bequille-cage-inline-3.png)
*Les mêmes rails guident le petit modèle et entravent le grand : c'est l'inversion mesurée par les auteurs sur Terminal-Bench 4.*

## La politique que je défendrais

Une précaution d'abord. Aucun des cinq benchmarks ne touche au réseau, aux télécoms ou à l'exploitation d'infrastructure. Terminal-Bench est ce qui se rapproche le plus du quotidien d'un centre de supervision. Ce qui suit est mon analyse, pas une conclusion du papier.

**Deux étages, deux politiques, un seul hôte.** Les tâches ouvertes, comme un diagnostic multi-sources sur un incident Wi-Fi qui touche plusieurs sites, vont au modèle de pointe avec un harnais fin. Le tri à volume va au petit modèle avec un harnais cadré. Et les procédures stables et répétitives n'ont besoin d'aucun des deux : comme nous l'écrivions à propos de ReTrace en novembre, elles se compilent en code déterministe. Ce n'est pas contradictoire avec Freehand. On compile ce qui se répète, on allège ce qui s'explore.

```mermaid
flowchart LR
    T["Tâche du centre de supervision"] --> R{"Procédure stable et répétitive ?"}
    R -->|"Oui"| C["Runbook compilé en code déterministe"]
    R -->|"Non"| Q{"Gamme du modèle ?"}
    Q -->|"Frontière : tâche ouverte"| F["Harnais fin : shell, mémoire, compteur"]
    Q -->|"Gamme inférieure : volume"| P["Harnais officiel cadré"]
    C --> H["Hôte : VM jetable, identifiants limités, budget plafonné, journal d'audit"]
    F --> H
    P --> H
    style F fill:#2a503a,stroke:#33cc33,stroke-width:2px,color:#fff
    style P fill:#4a2b2b,stroke:#cc6633,stroke-width:2px,color:#fff
    style H fill:#2b3a42,stroke:#00a8cc,stroke-width:2px,color:#fff
```
*La politique proposée : le harnais varie selon la tâche et le modèle, le contrôle de l'hôte ne varie jamais.*

**N'achetez pas de prescription sur trois ans.** En octobre, nous relevions un sondage VentureBeat auprès de 109 répondants volontaires : 62 % des entreprises interrogées avaient déjà remplacé un modèle en production, et 59 % d'entre elles avaient vu la performance baisser. La dépendance se loge dans la couche d'orchestration. Freehand donne une raison de plus de s'en méfier, puisque la partie prescriptive d'un harnais se déprécie à chaque génération de modèle. La payer en licence pluriannuelle revient à amortir sur trois ans un actif dont la durée de vie est celle d'un modèle. Exigez la réversibilité. Payez l'orchestration à l'usage.

**Mesurez à chaque montée de version.** Le test est simple, et je l'imposerais avant toute décision d'achat. Prenez vingt tickets types de votre centre de supervision. Rejouez-les avec le harnais actuel, puis avec un harnais minimal, sur le modèle de pointe et sur le petit modèle. Mesurez taux de résolution, coût et temps. Recommencez à chaque nouveau modèle, à la manière du test A/B contre le harnais en place que recommande explainx. Vingt tickets ne font pas une étude. Ils suffisent à savoir de quel côté de la bascule vous vous trouvez.

## Le harnais est une dette, l'hôte est un actif

Les auteurs ont une formule : « As models grow stronger, the best harness is the one that decides the least. » À mesure que les modèles progressent, le meilleur harnais est celui qui décide le moins. Je la signe, avec un amendement : le meilleur hôte, lui, ne délègue rien.

Tout ce qu'un harnais prescrit au modèle, méthode, outils, délais, mémoire, est une dette qui se déprécie à chaque génération. Tout ce que l'hôte garde, isolation, identifiants, budget, journal, est un actif qui conserve sa valeur quel que soit le modèle de demain. La bonne politique consiste à investir dans le second et à louer le premier à court terme, en le remesurant à chaque montée de version.

Une dernière chose. Tous ces chiffres viennent des auteurs, sur des benchmarks qui ne sont pas les nôtres, sans réplication indépendante à ce jour. C'est une hypothèse de travail sérieuse, pas une vérité d'exploitation. La bonne nouvelle, c'est qu'elle se teste en une semaine.

## Sources

1. Z. Zeng, Y. Zhao, M. Tian et al., arXiv:2612.02442, résumé (soumis le 1er décembre 2026) — https://arxiv.org/abs/2612.02442
2. Texte intégral HTML du papier (tables, annexes G et H) — https://arxiv.org/html/2612.02442
3. Dépôt GitHub microsoft/FreeHand (README, résultats par configuration, licence MIT, avertissements de sécurité) — https://github.com/microsoft/FreeHand
4. Page du projet Freehand (cas d'étude, comparaison gamme inférieure et frontière sur Terminal-Bench 4) — https://microsoft.github.io/FreeHand/
5. Hugging Face Papers, fiche du papier — https://huggingface.co/papers/2612.02442
6. Ground Truth, analyse du papier et réserves — https://groundtruth.day/news/microsoft-freehand-agent-harness-paper.html
7. explainx.ai, lecture orientée entreprise — https://explainx.ai/blog/microsoft-freehand-bitter-lesson-agent-harness-december-2026
8. MLQ.ai, couverture presse — https://mlq.ai/news/microsofts-minimalist-freehand-harness-beats-claude-code-and-codex-at-49-lower-cost/

---

_Vues personnelles, pas position Wifirst._
