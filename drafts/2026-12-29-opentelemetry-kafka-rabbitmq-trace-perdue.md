## Vendredi, 22 heures, la trace s'arrête au milieu de la file

Vendredi, 22 heures, dans un hôtel de bord de mer. Un client vient de s'enregistrer, son accès Wi-Fi devrait être ouvert depuis un quart d'heure, et il ne l'est pas. L'ingénieur d'astreinte ouvre son outil d'observabilité, celui qui reconstitue le parcours d'une demande de service en service. Il voit la demande partir du logiciel de réservation. Il la voit déposée dans une file de messages. Puis plus rien.

Le service suivant a pourtant fait son travail. Mais sous un autre identifiant, sans le code du site, sans fil visible vers la demande d'origine. Un diagnostic de cinq minutes vient de se transformer en enquête.

Ce scénario est un cas type, pas un incident réel. Il parlera à quiconque exploite des chaînes de traitement asynchrones sur des centaines de sites : hôtellerie, retail, résidences étudiantes, campus d'entreprise. Provisioning, authentification, remontées d'équipements, ticketing : chacune de ces étapes peut passer par un broker, ce courtier qui stocke puis redistribue les messages entre services, comme Kafka ou RabbitMQ.

Pourquoi maintenant ? Le 25 décembre, la CNCF (Cloud Native Computing Foundation) a publié un billet sur OpenTelemetry, le standard ouvert devenu la référence du traçage applicatif, adossé à une matrice de tests publique. Sur le relevé du 28 décembre 2026, cinq des neuf configurations OpenTelemetry testées perdent le fil de la trace en traversant Kafka ou RabbitMQ. Le label « compatible OpenTelemetry » promet un format. Il ne promet pas que votre trace survive à la file d'attente.

## Trois gestes, et c'est le troisième qu'on oublie

Pensez à un colis suivi. L'expéditeur colle une étiquette portant un numéro de suivi et quelques consignes de livraison. Le centre de tri la scanne à l'arrivée. Reste un dernier geste, le plus banal : le livreur doit saisir ce numéro dans son terminal avant de partir en tournée. S'il l'oublie, le colis arrive quand même. Mais l'historique s'arrête au centre de tri, la livraison apparaît sous un nouveau numéro, et les consignes sont restées sur le quai.

![INLINE 1](https://storage.googleapis.com/wifirst-tech-blog.firebasestorage.app/images/opentelemetry-kafka-rabbitmq-trace-perdue-inline-1.png)
*Injecter, transporter, reprendre : la continuité d'une trace se joue au dernier geste, chez le consommateur.*

En traçage distribué, l'étiquette s'appelle le contexte. OpenTelemetry (OTel) le transporte principalement dans deux en-têtes définis par le W3C, le consortium qui standardise les technologies du web.

Le premier, `traceparent`, porte le numéro de suivi proprement dit : l'identifiant de la trace entière et celui de l'étape qui a émis le message. Le second, `baggage`, joue le rôle des consignes. Ce sont des paires clé-valeur libres, par exemple un identifiant de site ou de client, censées accompagner la demande jusqu'au bout de la chaîne.

Le billet de la CNCF pose les trois conditions de la continuité. Le producteur injecte le contexte dans les en-têtes du message. Le consommateur l'extrait. Puis il le rend courant pendant le traitement : il l'attache au fil d'exécution, pour que chaque appel sortant du handler (la fonction qui traite le message) en hérite. Extraire ne suffit pas. Un contexte lu mais jamais attaché, c'est une étiquette scannée puis jetée.

```mermaid
flowchart LR
    P["Producteur<br/>trace A + baggage"] -->|"1. injecte"| B[("Kafka / RabbitMQ<br/>en-têtes du message")]
    B -->|"2. extrait"| C{"3. Contexte rendu<br/>courant ?"}
    C -->|"oui"| T1["Appel aval<br/>trace A + baggage"]
    C -->|"non, lien seul"| T2["Appel aval<br/>trace B, sans baggage"]
    style T1 fill:#2a503a,stroke:#33cc33,stroke-width:2px,color:#fff
    style T2 fill:#5c3a3a,stroke:#cc3333,stroke-width:2px,color:#fff
```

On pourrait croire que le standard verrouille tout cela. Ce n'est pas le cas. La recommandation W3C Trace Context, publiée le 23 novembre 2021, normalise le transport du contexte sur HTTP et renvoie les autres protocoles à des extensions.

Le registre de ces extensions n'est qu'une Note de travail, datée de 2019. Il cite HTTP, un format binaire, AMQP et MQTT, deux protocoles de messagerie. Kafka n'y figure pas. Le broker sait transporter des en-têtes par message depuis la proposition d'évolution KIP-82, mais la façon d'y ranger le contexte relève d'une convention entre bibliothèques, pas d'une norme. Quant à la spécification W3C Baggage, elle reste une Candidate Recommendation (30 mai 2024), définie pour HTTP seulement.

## Le relevé du 28 décembre : neuf variantes, cinq ruptures

Commencez par le cas le plus troublant. Un développeur Python active l'instrumentation automatique, sans écrire une ligne de code. Avec RabbitMQ et la librairie pika, la trace traverse la file intacte. Avec Kafka et confluent-kafka, le même SDK (kit de développement) OTel, dans la même version, démarre une nouvelle trace chez le consommateur et perd le baggage. L'instrumentation pose un lien vers le message, sans jamais attacher le contexte du producteur.

Même langage, même outil, deux résultats opposés. La continuité ne dépend donc pas du couple langage-broker. Elle dépend d'une combinaison : langage, librairie cliente, version, broker et configuration.

Ces chiffres viennent de contextpropagation.io, et ils ont une date. Le relevé retenu ici (run-2026-12-28) s'est terminé le 28 décembre 2026 à 06:43 UTC, sur le commit `7067581` du harnais de test. Il a été mené face à Kafka 3.9.1 et RabbitMQ 3.13 en AMQP 0-9-1. Il couvre 47 variantes, dont 8 témoins sans instrumentation, réparties sur quatre outils et huit langages, soit 752 sauts et 3 008 cellules mesurées. Je n'en retiens que les neuf variantes OpenTelemetry et les en-têtes W3C `traceparent` et `baggage`.

| Variante (version) | Mode | Librairies Kafka / RabbitMQ | Kafka publication | Kafka consommation | RabbitMQ publication | RabbitMQ consommation |
|---|---|---|---|---|---|---|
| Java (agent 2.34.0) | zéro code | spring-kafka, kafka-clients 4.4.0 / spring-rabbit, amqp-client 5.37.1 | OK | OK | OK | OK |
| Node.js (0.85.0) | zéro code | kafkajs 2.2.4 / amqplib 2.4.4 | OK | OK | OK | OK |
| Python (0.67b2) | zéro code | confluent-kafka 2.16.2 / pika 1.5.1 | OK | **nouvelle trace, baggage perdu** | OK | OK |
| .NET (1.20.0) | zéro code | Confluent.Kafka 2.16.0 / RabbitMQ.Client 7.3.0 | OK | **nouvelle trace, baggage perdu** | OK | trace OK, **baggage perdu** |
| Ruby (SDK 1.14.0) | initialisation seule | rdkafka 0.31.0 / bunny 3.6.0 | OK | OK | OK | **nouvelle trace, baggage perdu** |
| PHP (SDK 1.15.0) | zéro code | ext-rdkafka 6.0.5 / php-amqplib 3.8.0 | **rien injecté** | OK vers HTTP seulement | **rien injecté** | **contexte perdu** |
| Go (otelc 1.3.0) | compilation | kafka-go 0.4.51 / amqp091-go 1.17.0 | OK | **nouvelle trace, baggage perdu** | OK | **nouvelle trace, baggage perdu** |
| Go (SDK 1.48.0) | câblé dans le code | franz-go + kotel / amqp091-go (manuel) | OK | OK | OK | OK |
| Rust (SDK 0.33.1) | câblé dans le code | rust-rdkafka / lapin | OK | OK | OK | OK |

*Source : contextpropagation.io, run-2026-12-28. « Publication » : en-têtes écrits quand la requête entre par HTTP. « Consommation » : message entrant par le broker.*

Le décompte est net : cinq variantes sur neuf perdent `traceparent` ou `baggage` sur au moins un broker. Parmi les sept qui ne demandent aucun câblage manuel, seules Java et Node.js remplissent toutes les cases. Une précision s'impose : ce « toutes » vaut pour les en-têtes W3C. L'ancien en-tête `ot-baggage`, hérité d'OpenTracing (l'ancêtre d'OTel), exige d'activer un propagateur dédié.

PHP ferme la marche. Dans le test, rien n'est injecté à la publication, ni vers Kafka ni vers RabbitMQ. Pour Kafka, c'est un piège signalé par le billet : l'injection n'a lieu que si `producev()` reçoit son argument optionnel d'en-têtes (headers), même vide. Pour RabbitMQ, php-amqplib n'a tout simplement pas d'instrumentation. Depuis Kafka, seule une sortie HTTP conserve le contexte ; les sorties gRPC (le protocole d'appel distant popularisé par Google), Kafka et RabbitMQ échouent. Le billet de la CNCF affiche ce cas en « Pass », en précisant que le résultat ne vaut que pour un appel HTTP sortant, le seul que cette instrumentation couvre. Depuis RabbitMQ, c'est une nouvelle trace vers HTTP et aucun contexte vers le reste.

Les autres ruptures sont plus ciblées. .NET coupe la trace côté Kafka ; côté RabbitMQ, il conserve la trace mais perd le baggage (ticket #3662, toujours ouvert). Ruby, où il suffit d'initialiser le SDK, passe Kafka mais rompt avec bunny. Si la requête entre par gRPC, la trace Ruby est même neuve dès le départ, faute de serveur gRPC instrumenté. Go instrumenté à la compilation (otelc) rompt sur les deux brokers.

Restent Go et Rust « câblés », qui passent tout. Ces lignes mesurent ce que permet l'API quand un développeur fait le travail à la main. Le site le dit lui-même : elles ne sont pas comparables à un résultat zéro code.

Un dernier point rassure, provisoirement. Le billet de la CNCF s'appuyait sur un relevé du 14 décembre (Node 0.84.1, Python 0.67b1). Celui du 28 est passé à Node 0.85.0 et Python 0.67b2, et aucune des cellules OpenTelemetry n'a bougé. Mais le site remesure à chaque nouvelle version. Ce tableau est une photo, pas un verdict.

![INLINE 2](https://storage.googleapis.com/wifirst-tech-blog.firebasestorage.app/images/opentelemetry-kafka-rabbitmq-trace-perdue-inline-2.png)
*Une matrice de compatibilité ne vaut qu'à sa date : chaque montée de version peut repeindre une case.*

## Qui tient le thermomètre, et ce qu'il ne mesure pas

Un mot sur la provenance, parce qu'elle compte. Le billet de la CNCF est un « Member Post », une tribune publiée par une entreprise membre, signée Joe Horsnell, de Signadot. Signadot construit et maintient à la fois le harnais de test et le site contextpropagation.io. Son produit, des environnements éphémères qui routent les requêtes selon leurs en-têtes, ne fonctionne que si le contexte se propage à chaque saut. La page « About » du site l'écrit noir sur blanc.

Autrement dit, le thermomètre est fourni par un vendeur de climatiseurs. Trois sources apparentes, une seule origine, et je n'ai trouvé aucune reproduction indépendante : les reprises en ligne recopient le billet. Le contrepoids est réel pour autant. Harnais et données sont sous licence Apache 2.0, les en-têtes bruts sont publiés, la méthode et ses limites sont décrites. Surtout, plusieurs des causes sont documentées dans les dépôts OpenTelemetry eux-mêmes. J'y reviens plus bas.

Ces limites méritent d'être lues. Le test couvre un seul saut, avec un appel sortant lancé directement depuis le handler. Pas de pool de threads, pas de batch, pas de tâche différée. Pas d'échantillonnage, pas d'export, pas de proxy ni de service mesh, aucune mesure de performance. Un « OK » ne vaut que dans ce cadre ; votre production, elle, cumule tout cela.

Autre nuance : le harnais lit les en-têtes en sortie, pas les spans (les étapes élémentaires d'une trace) exportés vers le backend. Une « nouvelle trace » ne prouve donc pas que votre outil d'APM (Application Performance Monitoring) est incapable de relier les deux morceaux. Elle prouve que l'identifiant de trace et le baggage ont disparu.

MQTT, AMQP 1.0, SQS, NATS et Pulsar n'ont pas été testés. N'extrapolez rien, en particulier vers l'IoT. Enfin, le problème dépasse OpenTelemetry : dans le même relevé, des variantes Datadog, Elastic et New Relic perdent elles aussi le contexte sur les brokers. N'en tirez aucun classement, les configurations diffèrent trop pour comparer.

## Pas toujours un bug : la parenté contre le lien

Imaginez un consommateur qui avale 500 messages d'un coup, chacun né d'une requête différente. Dans une trace, chaque span n'a qu'un seul parent. Laquelle des 500 requêtes choisir ? Aucune n'est plus légitime que les autres. La réponse d'OpenTelemetry consiste à ouvrir une nouvelle trace et à y accrocher des liens (span links), comme autant de renvois en bas de page vers chaque origine.

```mermaid
flowchart LR
    subgraph PAR["Parenté : un message, une seule trace"]
        A1["Requête HTTP<br/>trace A"] --> A2["Message publié"] --> A3["Traitement consommateur<br/>toujours trace A"]
    end
    subgraph LIEN["Lien : un lot, plusieurs origines"]
        M1["Message 1<br/>trace A"]
        M2["Message 2<br/>trace B"]
        M3["Message 3<br/>trace C"]
        L["Traitement du lot<br/>nouvelle trace D"]
        L -.->|"lien"| M1
        L -.->|"lien"| M2
        L -.->|"lien"| M3
    end
```

C'est pourquoi les conventions sémantiques d'OTel pour la messagerie, toujours au statut Development, font du lien le mécanisme par défaut. Le producteur DEVRAIT (SHOULD) attacher au message un « message creation context ». La parenté reste une option, prévue pour le traitement d'un message unitaire. Conséquence directe : une instrumentation peut être parfaitement conforme et produire quand même une nouvelle trace, sans baggage.

.NET avec Kafka en offre l'illustration. Depuis la version 1.7.0, l'instrumentation ne prend plus le contexte du message comme parent. C'est un choix assumé (ticket #3434), et le relevé l'annote « by-design ».

Ailleurs, le débat reste ouvert. Le ticket Ruby sur bunny attend depuis le 9 juin 2023 une décision entre lien et parenté. En Go compilé, la consommation ne rend pas le contexte au code applicatif. La proposition de mise en conformité (#74) prévoit d'aller vers les span links, derrière un drapeau : elle ne garantit donc pas une trace continue. En Python, sur le cas voisin d'aiokafka, un contributeur chargé du ticket conseille d'attacher le contexte à la main (#3465, clos). Message reçu : ce travail-là vous revient.

Java non plus n'est pas acquis par principe. L'option `otel.instrumentation.common.messaging.experimental.receive-telemetry.enabled`, désactivée par défaut, fait démarrer une nouvelle trace chez le consommateur, reliée par un simple lien. Le harnais ne l'a pas testée. Mais d'après la documentation, un seul booléen suffirait à faire démarrer une nouvelle trace côté Kafka, sur la ligne Java pourtant la plus propre du tableau.

Le plus inquiétant reste le silence. Un utilisateur a signalé qu'avec l'agent Java 2.11.0 et kafka-clients 4.x, aucun span Kafka n'apparaissait, sans erreur ni avertissement. L'agent était simplement antérieur à la prise en charge de cette version du client ; avec l'agent 2.28.1, les spans sont apparus (#21669). Côté Node, amqplib 2.x, sorti en mai 2026, n'a été instrumenté qu'à partir de la version 0.78.0 du paquet d'auto-instrumentation. Une montée de version peut donc éteindre votre traçage sans que rien ne clignote.

Ma position est nette : le lien n'est pas une faute. En batch ou en fan-in (plusieurs flux qui convergent vers un même traitement), c'est le bon modèle, et forcer la parenté y relèverait de la fiction. Sur un message unitaire dont l'aval dépend du baggage, en revanche, c'est une perte opérationnelle sèche. Le vrai problème n'est pas le lien. C'est qu'on le découvre en production, un vendredi soir.

## La continuité s'écrit dans le contrat, pas dans la plaquette

Revenons à l'hôtel du début, toujours comme cas type. Une demande de provisioning traverse plusieurs services reliés par des files. Une rupture au consommateur coupe le diagnostic entre la demande et son effet. Si l'identifiant de site ou de client voyage dans le baggage, il disparaît avec elle. Et avec lui, le routage ou le filtrage qui s'appuyaient dessus : le tableau de bord filtré par client se vide sans prévenir.

Cinq pratiques en découlent, et aucune ne coûte cher.

**Remplacer la clause.** « Compatible OpenTelemetry » dans un cahier des charges ne garantit rien sur ce point. Exigez une matrice : langage, librairie cliente, version, broker, mode d'instrumentation et configuration, avec une preuve d'essai pour chaque ligne qui vous concerne.

**Tester côté consommation.** Le test d'acceptation se décrit en quelques minutes et s'automatise en CI (intégration continue) :

1. publier, sans instrumentation, un message portant un `traceparent` et un `baggage` connus ;
2. faire appeler, par le handler qui le consomme, un service qui se contente de journaliser les en-têtes reçus ;
3. vérifier trois choses : même identifiant de trace (trace-id), nouvel identifiant d'étape (span-id), baggage intact.

Vérifiez sur les en-têtes, pas seulement dans le backend d'APM. Un backend sait afficher côte à côte deux traces reliées par un lien ; les en-têtes, eux, disent si la trace a réellement survécu.

**Rejouer à chaque montée de version**, de l'agent comme de la librairie cliente. L'épisode Java et kafka-clients montre qu'un agent en retard sur la librairie peut ne rien tracer, sans bruit.

**Choisir son modèle, consommateur par consommateur.** Le correctif tient en quelques lignes : extraire puis attacher le contexte autour du handler. Le billet de la CNCF en fournit un exemple en Python. Ces lignes restent à maintenir, et forcer la parenté n'est pas universel. Gardez les liens en batch ou en fan-in ; activez le contexte message par message là où l'aval en dépend.

**Gouverner le baggage.** Il n'a aucun contrôle d'intégrité et peut fuiter vers des tiers ; la documentation d'OTel rappelle qu'il ne doit jamais servir à l'autorisation. Liste blanche des clés, suppression aux frontières de confiance, ni donnée personnelle ni secret.

![INLINE 3](https://storage.googleapis.com/wifirst-tech-blog.firebasestorage.app/images/opentelemetry-kafka-rabbitmq-trace-perdue-inline-3.png)
*Sur des centaines de sites, une seule rupture au consommateur suffit à couper le lien entre une demande et son effet.*

## Une trace jamais testée n'est pas une trace

Les équipes d'exploitation connaissent l'adage : une sauvegarde qu'on n'a jamais restaurée n'est pas une sauvegarde. Le traçage à travers un broker obéit à la même logique. « Compatible OpenTelemetry » décrit un format et des API. La continuité, elle, est la propriété d'une combinaison précise, qui change à chaque montée de version, souvent en silence.

Je ne reproche pas aux mainteneurs d'avoir fait du lien le mode par défaut. C'est un choix défendable, que j'aurais probablement fait à leur place. Je reproche à l'écosystème de laisser croire que la conformité vaut continuité. Elle ne la vaut pas, et un ticket ouvert depuis juin 2023 sans décision le montre mieux que n'importe quel benchmark.

Quant à la matrice de Signadot, lisez-la pour ce qu'elle est : une carte des endroits où regarder, dressée par un acteur qui a intérêt à ce que vous regardiez. Ne la croyez pas sur parole. Ne croyez pas davantage la fiche produit de votre fournisseur d'APM. Le test tient dans un pipeline de CI. Écrivez-le, branchez-le, rejouez-le à chaque mise à jour. Ce sera toujours moins cher qu'un vendredi soir.

---

_Vues personnelles, pas position Wifirst._

## Sources

1. [CNCF, billet de Signadot (Member Post, Joe Horsnell), 25/12/2026](https://www.cncf.io/blog/2026/12/25/when-opentelemetry-context-survives-a-message-broker-and-when-it-doesnt/)
2. [contextpropagation.io, relevé run-2026-12-28](https://contextpropagation.io/results/runs/run-2026-12-28/), [méthodologie](https://contextpropagation.io/methodology/) et [page About](https://contextpropagation.io/about/)
3. [Signadot, harnais context-propagation-matrix (Apache 2.0)](https://github.com/signadot/context-propagation-matrix)
4. [OpenTelemetry, conventions sémantiques messaging spans (statut Development)](https://opentelemetry.io/docs/specs/semconv/messaging/messaging-spans/)
5. [W3C, Trace Context, Recommendation du 23/11/2021](https://www.w3.org/TR/trace-context/)
6. [W3C, Trace Context Protocols Registry, Working Group Note du 19/11/2019](https://www.w3.org/TR/trace-context-protocols-registry/)
7. [W3C, Baggage, Candidate Recommendation du 30/05/2024](https://www.w3.org/TR/baggage/)
8. [OpenTelemetry, documentation Baggage (sécurité)](https://opentelemetry.io/docs/concepts/signals/baggage/)
9. [OpenTelemetry Java, liste des instrumentations](https://raw.githubusercontent.com/open-telemetry/opentelemetry-java-instrumentation/main/docs/instrumentation-list.yaml)
10. [OpenTelemetry .NET instrumentation, ticket #3434](https://github.com/open-telemetry/opentelemetry-dotnet-instrumentation/issues/3434)
11. [OpenTelemetry .NET instrumentation, ticket #3662 (baggage RabbitMQ)](https://github.com/open-telemetry/opentelemetry-dotnet-instrumentation/issues/3662)
12. [OpenTelemetry Ruby contrib, ticket #526 (bunny)](https://github.com/open-telemetry/opentelemetry-ruby-contrib/issues/526)
13. [OpenTelemetry Python contrib, ticket #3465 (aiokafka)](https://github.com/open-telemetry/opentelemetry-python-contrib/issues/3465)
14. [OpenTelemetry Go compile-contrib, ticket #74](https://github.com/open-telemetry/opentelemetry-go-compile-contrib/issues/74)
15. [OpenTelemetry Java instrumentation, ticket #21669](https://github.com/open-telemetry/opentelemetry-java-instrumentation/issues/21669)
16. [Apache Kafka, KIP-82 Add Record Headers](https://cwiki.apache.org/confluence/display/KAFKA/KIP-82+-+Add+Record+Headers)
