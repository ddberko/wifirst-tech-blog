## La veille de Noël, un e-mail que personne ne veut recevoir

Le 24 décembre, pendant que les équipes techniques bouclaient leurs plannings d'astreinte de fin d'année, une partie des utilisateurs de Vibe a reçu un message sobre et inquiétant. Vibe, c'est l'agent de Mistral AI, pour le code comme pour les tâches de bureau. Côté code, il clone vos dépôts, écrit, teste et propose des modifications à votre place, depuis une machine hébergée chez Mistral. Certains de ces espaces de travail, créés les 3 et 4 novembre, avaient été visités par un tiers non autorisé. Code source, fichiers déposés, historique des échanges, mots de passe oubliés : tout ce qui s'y trouvait a pu être exposé.

L'affaire dépasse les seuls clients de Mistral. En un an, les DSI ont laissé leurs développeurs brancher des dépôts sur des agents qui travaillent dans le cloud du fournisseur, chez GitHub, Anthropic, OpenAI ou Mistral. Or chez un opérateur, une enseigne de retail ou un groupe hôtelier, un dépôt se limite rarement au code applicatif. On y trouve des scripts de déploiement pour des centaines de sites, la configuration d'un portail invité, parfois une clé d'accès oubliée.

Le plus instructif n'est pas l'intrusion. Selon Mistral, elle a été contenue « en quelques heures ». Le plus instructif, c'est le calendrier : l'alerte est arrivée une cinquantaine de jours après la création des espaces touchés, quand certains journaux côté GitHub Enterprise Cloud, qui auraient pu aider à mesurer les dégâts, avaient déjà expiré faute d'export. Après chaque incident, deux horloges tournent, celle des preuves et celle de la notification. Cette fois, l'horloge des preuves a sonné la première.

## Ce que l'on sait, et tout ce que l'on ignore

Les faits établis tiennent en quelques lignes. Des sandboxes Vibe (des bacs à sable : les machines isolées où l'agent clone le code et exécute ses commandes) ont été accédées par un tiers non autorisé. Seules celles qui étaient actives pendant l'attaque étaient atteignables. Les 3 et 4 novembre sont leurs dates de création, pas la date de l'attaque, que Mistral n'a pas publiée. Pouvaient s'y trouver du code source issu de GitHub, des fichiers déposés, le contenu et l'historique des sessions, des identifiants ou des secrets. Le vol, lui, n'est pas établi.

Dans une déclaration transmise à l'[AFP](https://www.sudradio.fr/societe/incident-de-securite-en-novembre-chez-mistral-qui-a-depuis-renforce-sa-plateforme) le 27 décembre, l'entreprise indique que « l'accès non autorisé de tiers a été contenu en quelques heures » et que « les clients concernés ont été notifiés directement ». Elle précise que « les identifiants systèmes volés ont été révoqués et tous les environnements sandbox concernés décommissionnés ». L'e-mail du 24, révélé par [Cyberattaque.org](https://www.cyberattaque.org/cyberattaque-mistral-ai-confirme-une-intrusion-dans-vibe/) et cité par [ActuIA](https://www.actuia.com/actualite/mistral-ai-previent-des-utilisateurs-de-vibe-dune-intrusion-survenue-debut-novembre/), se montre plus prudent : « Nous ne pouvons confirmer précisément quelles données étaient présentes dans chaque sandbox ». Mistral y recommande de révoquer et remplacer les secrets possiblement présents, puis de surveiller les comptes.

La liste de ce que l'on ignore est plus longue. La date de détection. Le vecteur d'entrée. L'auteur. Le nombre de clients touchés. La nature et l'origine des « identifiants systèmes volés ». Rien n'établit qu'une donnée a été copiée, ni qu'un jeton GitHub a servi. Au 27 décembre, la page des [avis de sécurité](https://docs.mistral.ai/resources/security-advisories) de Mistral ne mentionnait pas l'incident ; nous n'y avons pas trouvé d'entrée en la relisant le 28. Le sujet que nous abordions le 9 novembre [à propos de Mistral Studio](https://wifirst-tech-blog.web.app/post?slug=mistral-studio-managed-agents-etat-session-souverainete), l'endroit où vit l'état des sessions, prend ici un relief très concret.

Le contexte appelle la prudence. En octobre, selon Wiz, au moins neuf plateformes d'IA ou d'hébergement ont déclaré des incidents impliquant la recherche de variables d'environnement et de clés d'IA : c'est le « Black October » résumé par la [Cloud Security Alliance](https://labs.cloudsecurityalliance.org/research/csa-research-note-black-october-ai-dev-platform-breaches-202/). Aucun lien n'est établi avec Mistral. Mais la cible se dessine : les environnements où les développeurs posent leurs clés.

## Un job CI dont vous ne possédez pas le runner

Mistral ne maquille pas la nature de sa sandbox. [Sa documentation de Vibe Code Web](https://docs.mistral.ai/vibe/code/web/sandbox-environment) l'écrit en toutes lettres : « Treat the sandbox like a CI job. Use test or least-privileged credentials only. Do not expose production secrets to the sandbox. » Le conseil est juste. Prenons-le au mot. Un job CI (intégration continue : la chaîne qui compile et teste le code à chaque modification) tourne d'ordinaire sur une infrastructure dont vous réglez le réseau et lisez les journaux. Ici, le runner, la machine qui exécute le job, appartient à quelqu'un d'autre.

Une image d'hôtelier aide à voir le problème. La sandbox ressemble au coffre-fort d'une chambre d'hôtel. Pendant le séjour, il n'est qu'à vous : une sandbox par session, un seul locataire, détruite à la fin. Vous décidez de ce que vous mettez dans le coffre. Mais l'hôtel garde un passe, le registre des ouvertures reste à la réception, et rien dans votre réservation ne dit sous combien de jours on vous préviendrait si le passe disparaissait.

Mistral évoque des « identifiants systèmes volés » sans dire lesquels. Rien ne prouve qu'il s'agissait d'un passe. C'est pourtant exactement le scénario sur lequel le client n'a aucune prise.

Ce que contient le coffre est mieux documenté. La sandbox reçoit un [jeton d'accès utilisateur](https://docs.mistral.ai/vibe/code/web/github-repositories-permissions) de l'App GitHub de Mistral, limité aux dépôts sélectionnés. Ses droits correspondent à l'intersection des vôtres et de ceux de l'application, donc à la plus étroite des deux. Les commits et les pull requests (demandes de fusion) sont attribués à l'utilisateur, et le jeton ne contourne pas les protections de branche. Conception propre, avec un revers : un usage abusif de ce jeton porterait l'identité du développeur. Dans vos journaux, l'intrus aurait votre visage.

Viennent ensuite les manques. Le premier concerne le réseau. La sortie Internet de la sandbox est gérée par Mistral, avec des limites de débit, et la documentation l'assume : « User-configurable internet allowlists and sandbox network controls are not available yet. » Ailleurs, ce filtrage existe, avec des limites que les éditeurs documentent eux-mêmes.

Le [pare-feu de l'agent cloud de GitHub Copilot](https://docs.github.com/en/copilot/how-tos/use-copilot-agents/coding-agent/customize-the-agent-firewall) est actif par défaut, mais ne couvre ni les serveurs MCP (les connecteurs qui donnent des outils à l'agent), hormis le serveur Playwright intégré dans les sandboxes cloud, ni les étapes de préparation. [Claude Code en mode cloud](https://code.claude.com/docs/en/cloud-environments) démarre en réseau « Limited » et tient les identifiants GitHub hors de la machine virtuelle via un proxy, avec des exceptions (GitHub, connecteurs, API d'Anthropic) et sans limiter les branches poussées. [Codex Cloud](https://learn.chatgpt.com/docs/cloud/internet-access), page marquée « Legacy », coupe par défaut Internet pendant la phase agent mais l'ouvre pendant la préparation.

Attention au contresens. Rien n'indique que la sortie réseau ait servi à cette attaque, et une liste d'autorisation réglable par le client n'aurait pas forcément arrêté un tiers muni d'identifiants système côté fournisseur. Elle protège surtout contre l'agent détourné, celui qu'une injection de prompt (des instructions malveillantes cachées dans un fichier que l'agent lit) pousse à envoyer vos secrets ailleurs. C'est le périmètre que nous défendions le 28 septembre, [à propos d'OpenAI et du DNS](https://wifirst-tech-blog.web.app/post?slug=openai-deuxieme-pause-agents-dns-egress). Face à une compromission du fournisseur, deux choses comptent : ce que vous avez mis dans la sandbox, et les preuves dont vous disposez après coup.

Le deuxième manque touche justement aux preuves. Le [référentiel public des journaux d'audit](https://docs.mistral.ai/admin/monitor-comply/audit-logs/reference) de Mistral, réservé à l'offre Enterprise, ne liste aucun événement d'accès aux fichiers d'une sandbox ou d'une session, d'après notre recherche du 28 décembre. Vous savez qui s'est connecté et qui a créé ou supprimé une conversation Vibe. Vous ne savez pas qui a lu ce qu'une sandbox contenait. Le troisième manque, le délai de notification, oblige à suivre les horloges une à une.

![INLINE 1](https://storage.googleapis.com/wifirst-tech-blog.firebasestorage.app/images/intrusion-mistral-vibe-horloge-des-preuves-inline-1.png)
*Une sandbox jetable ne protège que si les clés qu'on y dépose meurent avec elle.*

## L'horloge des preuves tourne plus vite que l'alerte

Imaginez la scène, le 24 décembre, dans une entreprise cliente de GitHub Enterprise Cloud. Le RSSI lit l'e-mail de Mistral, ouvre l'audit de son organisation et cherche qui a cloné tel dépôt début novembre. Il ne trouvera rien. Pas forcément parce que rien ne s'est passé : la trace, s'il y en avait une, a disparu depuis six semaines.

La raison tient en une phrase de la [documentation GitHub](https://docs.github.com/en/enterprise-cloud@latest/organizations/keeping-your-organization-secure/managing-security-settings-for-your-organization/reviewing-the-audit-log-for-your-organization) : « The audit log retains Git events for seven days. » Sur GitHub Enterprise Cloud, les événements Git d'une organisation (clone, fetch, push) restent consultables sept jours, uniquement par export JSON, API REST ou streaming, jamais dans l'interface web. Pour des sandboxes créées les 3 et 4 novembre, la fenêtre s'est refermée vers le 10 ou le 11 novembre. Soit environ six semaines avant l'e-mail, sauf si vous exportiez déjà ces événements en continu. Deux réserves : ces exports omettent les actions faites depuis le navigateur ou l'API, et nous n'avons pas vérifié ce qu'il en est sur les offres Free et Team.

Les autres horloges sont plus clémentes, mais elles tournent. Les autres événements d'audit d'organisation restent 180 jours : pour le 3 novembre, jusque vers le 2 mai 2027. Le [journal de sécurité personnel](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/reviewing-your-security-log) de chaque développeur garde 90 jours. Ses entrées du 3 novembre commenceront donc à disparaître vers le 1er février 2027. Si vos équipes ont utilisé Vibe ces jours-là, c'est l'export à lancer en premier. Maintenant.

```mermaid
graph TD
    A["3-4 novembre 2026<br/>Création des sandboxes touchées"] --> B["10-11 novembre<br/>Fin de la fenêtre de 7 jours des événements Git<br/>(GitHub Enterprise Cloud, sans export préalable)"]
    B --> C["24 décembre<br/>E-mail de Mistral aux clients concernés"]
    C --> D["Vers le 1er février 2027<br/>Le journal de sécurité personnel (90 jours) perd le 3 novembre"]
    D --> E["Vers le 2 mai 2027<br/>L'audit d'organisation (180 jours) perd le 3 novembre"]
    style A fill:#2b3a42,stroke:#00a8cc,stroke-width:2px,color:#fff
    style B fill:#4a2b2b,stroke:#cc0000,stroke-width:2px,color:#fff
    style C fill:#3a4b5c,stroke:#00a8cc,stroke-width:2px,color:#fff
    style D fill:#5c4a2b,stroke:#cc8800,stroke-width:2px,color:#fff
    style E fill:#5c4a2b,stroke:#cc8800,stroke-width:2px,color:#fff
```
*Les horloges de preuve côté GitHub face au calendrier de l'alerte : la fenêtre la plus utile, celle des clones Git, s'est refermée six semaines avant l'e-mail.*

Nous ignorons quand Mistral a détecté l'intrusion. Le délai entre détection et notification a peut-être été court, rien ne permet d'affirmer le contraire. Mais pour le client, une seule distance compte : celle qui sépare l'usage de la sandbox de l'alerte. Ici, 50 à 51 jours, contre une fenêtre de sept jours pour la trace la plus utile.

Reste la question des clés. Un [jeton d'accès utilisateur d'une GitHub App](https://docs.github.com/en/apps/creating-github-apps/authenticating-with-a-github-app/generating-a-user-access-token-for-a-github-app) expire par défaut au bout de huit heures, mais son jeton de rafraîchissement vit six mois. Mistral ne publie pas la durée de vie des siens. Une clé d'API ou un mot de passe copié dans un fichier, lui, n'expire généralement pas tout seul. Sauf échéance fixée d'avance, il vit jusqu'à ce que quelqu'un le révoque chez l'émetteur.

Dernier piège, le plus contre-intuitif. Lire une copie déjà clonée dans la sandbox ne génère aucune requête vers GitHub. Un journal GitHub propre ne prouve donc pas que votre code n'a pas été lu, inférence que formule aussi [The Hacker News](https://thehackernews.com/2026/12/intruder-breached-mistral-ais-vibe.html). Si un témoin de cette lecture existe, il se trouve chez le fournisseur, hors de votre portée.

Pour qui a utilisé Vibe Code ou Vibe Work les 3 et 4 novembre, e-mail reçu ou non, voici ce que nous ferions cette semaine :

- **Inventorier** les sessions, dépôts, fichiers et connecteurs utilisés ces jours-là.
- **Remplacer** les secrets chez leur émetteur, puis vérifier que les anciens sont bien morts.
- **Exporter** les journaux GitHub (audit d'organisation, sécurité personnelle) et ceux des services dont les clés étaient exposées.
- **Examiner** branches, commits, workflows et clés de déploiement depuis le 3 novembre.

Révoquer l'App Mistral dans GitHub est une précaution que nous ajoutons : l'e-mail, tel que rapporté, ne la demande pas. Elle n'efface pas ce qui a déjà été poussé.

## Ce qui entre dans la sandbox doit mourir avec elle

Nous avons posé le principe le 17 octobre, [à propos de Modal](https://wifirst-tech-blog.web.app/post?slug=modal-sandboxes-agents-louer-capacite-garder-les-cles) : louez le bac à sable, gardez les clés. Les autorités convergent. Dans le [texte](https://www.ncsc.gov.uk/sites/default/files/2026-06/Thinking-carefully-before-adopting-agentic-AI.pdf) qui accompagne le guide conjoint « Careful adoption of agentic AI services », le NCSC (l'agence britannique de cybersécurité) recommande : « avoid long-lived credentials – use temporary credentials where possible and revoke elevated access when tasks are complete ». Il y ajoute le moindre privilège, la surveillance des comportements et un plan de réponse à incident.

Côté français, le [CERT-FR](https://cert.cyber.gouv.fr/actualite/CERTFR-2026-ACT-016) (le centre gouvernemental de veille et de réponse aux attaques informatiques) réclame des bacs à sable « sans aucune données sensibles (données de production, secrets, données personnelles, données bancaires, etc.) ». Une limite à garder en tête : ce bulletin d'avril 2026 vise l'automatisation agentique sur le poste de travail, pas les agents de code hébergés dans le cloud. Le principe, lui, se transpose sans peine.

L'incident Vibe ajoute deux leçons concrètes. La première : le secret le plus dangereux est celui que personne n'a déposé exprès. Un fichier `.env` versionné par erreur entre dans la sandbox avec le clone, sans que quiconque l'ait décidé. La seconde : tous les dépôts ne se valent pas. Chez un opérateur qui exploite des milliers de sites en hôtellerie, en retail ou en résidences étudiantes, un dépôt d'automatisation réseau peut suffire à atteindre l'infrastructure de nombreux clients à la fois.

D'où notre règle, valable pour tout agent de code cloud, quel que soit le fournisseur :

- **Secrets** : émis par tâche, durée de vie inférieure ou égale à la session, lecture seule par défaut. Aucun secret de production. Les dépôts sont scannés avant d'être connectés.
- **Droits** : dépôts sélectionnés un par un, protections de branche, revue humaine obligatoire. Les dépôts de configuration réseau, de portail captif, de serveurs d'authentification RADIUS ou de provisioning ne se branchent pas sans revue dédiée.
- **Réseau** : liste d'autorisation réglable, ou exécution de l'agent dans votre propre périmètre. C'est une défense contre l'agent détourné, pas contre le fournisseur compromis.
- **Journaux** : streaming continu vers votre SIEM (la plateforme qui centralise et corrèle les journaux de sécurité), avec une conservation calée sur le délai réaliste de découverte d'un incident. Douze mois nous semblent un point de départ raisonnable.

Le dernier point est celui que l'incident rend non négociable. L'export continu des journaux n'est pas un raffinement. Sur GitHub, le streaming natif suppose un compte Enterprise ; à défaut, vérifiez ce que votre offre permet d'exporter, et à quelle fréquence. La trace doit être chez vous avant que l'alerte n'arrive.

![INLINE 2](https://storage.googleapis.com/wifirst-tech-blog.firebasestorage.app/images/intrusion-mistral-vibe-horloge-des-preuves-inline-2.png)
*Un journal qu'on n'exporte pas a une date de péremption : les traces de début novembre s'effritaient bien avant l'alerte.*

## La clause qu'il faut écrire avant l'incident

Posons une question simple. Si votre code source a été copié sans la moindre donnée personnelle dedans, quelle clause oblige le fournisseur à vous prévenir, et sous quel délai ? Dans les documents publics de Mistral, nous n'avons trouvé aucune réponse chiffrée.

L'avenant de traitement des données ([DPA](https://legal.mistral.ai/terms/data-processing-addendum/), pour Data Processing Addendum), en vigueur depuis le 27 juillet 2026, prévoit en son article 6.1 une notification des violations de données personnelles « without undue delay after becoming aware ». Aucun délai en heures. L'article 6.2 autorise à livrer les informations par étapes. Les [conditions commerciales](https://legal.mistral.ai/terms/commercial-terms-of-service/), en vigueur depuis le 25 septembre 2026, ne contiennent dans leur version publique aucune clause de notification d'incident de sécurité, d'après notre recherche textuelle. La responsabilité y est plafonnée, en principe, aux montants payés sur douze mois, avec des exceptions comme la faute lourde ou intentionnelle. Un contrat Enterprise négocié peut prévoir autre chose.

Deux trous en découlent. Le vol de code source sans donnée personnelle n'entre pas dans la clause du DPA. Et un délai qui court depuis la « connaissance » de l'incident ne protège en rien contre une détection tardive.

Le droit ne les comble pas. L'[article 33 du RGPD](https://gdpr-info.eu/art-33-gdpr/) impose au responsable de traitement de notifier l'autorité sans retard injustifié et, si possible, sous 72 heures après en avoir eu connaissance. Le sous-traitant, lui, doit prévenir le responsable sans retard injustifié. Soyons clairs : aucune violation du RGPD n'est démontrée ici, puisque ce délai part d'une date de connaissance qui n'a pas été communiquée. Une éventuelle saisine de la CNIL ou de l'ANSSI n'est pas documentée non plus.

Quant à NIS2 (la directive européenne qui fixe les obligations de cybersécurité des entités essentielles et importantes), son [article 23](https://www.nis-2-directive.com/NIS_2_Directive_Article_23.html) prévoit une alerte précoce à l'autorité sous 24 heures. Il demande aussi aux entités concernées d'informer, « where appropriate », les destinataires de leurs services des incidents importants. La France l'a transposée par la [loi n° 2026-1234 du 23 décembre 2026](https://www.legifrance.gouv.fr/jorf/id/JORFTEXT000055332485), publiée le 24, dont l'article 19 prévoit aussi d'informer sans retard injustifié les destinataires des services. Des décrets d'application sont attendus, et son applicabilité à Mistral n'est pas vérifiée. Ce cadre donne un délai à l'autorité, guère au client. Il faut donc l'écrire soi-même.

Voici ce que nous proposerions en achat, pour tout agent de code cloud :

- **Périmètre** : tout accès non autorisé aux environnements d'exécution déclenche la notification, pas seulement les violations de données personnelles.
- **Délai** : première notification sous 24 heures après détection, 72 heures au maximum.
- **Contenu** : dates d'intrusion et de détection, liste des sessions et des comptes touchés.
- **Preuves** : conservation des journaux du fournisseur et remise sur demande.

Reste la règle de dimensionnement, la plus importante : **le délai de notification doit être plus court que la plus courte rétention dont dépend votre enquête, sinon vous exportez en continu.** Avec sept jours de traces Git d'un côté et aucune clause chiffrée de l'autre, l'équation de novembre était perdue d'avance pour qui n'exportait rien. Même une clause à 24 heures court depuis une détection que vous ne maîtrisez pas : elle réduit le risque sans le supprimer. Seul le streaming de vos propres journaux ne dépend pas de la vigilance d'un tiers.

![INLINE 3](https://storage.googleapis.com/wifirst-tech-blog.firebasestorage.app/images/intrusion-mistral-vibe-horloge-des-preuves-inline-3.png)
*La clause de notification se négocie avant l'incident : un délai chiffré, qui court depuis la détection et couvre bien plus que les données personnelles.*

## Garder l'agent, réécrire le contrat

Rien dans cet épisode ne justifie de bannir les agents de code, ni de tourner le dos à Mistral. Sur la gestion de crise elle-même, la réaction annoncée est celle qu'on attend : confinement en quelques heures, identifiants révoqués, environnements décommissionnés, clients prévenus directement. Sa documentation disait honnêtement ce qui manquait. Le silence de la page d'avis de sécurité l'est moins. Choisir un fournisseur européen reste un choix de souveraineté défendable, mais la souveraineté ne remplace pas une horloge écrite au contrat.

Ce qui doit changer, c'est notre manière d'acheter et d'exploiter ces outils. La sandbox d'un agent de code est un job CI dont vous ne possédez pas le runner. Vous n'y mettez que des secrets à droits minimaux, qui meurent avec la tâche. Vous gardez les preuves chez vous, en continu, aussi longtemps qu'il faut réellement pour découvrir un incident. Et vous écrivez au contrat un délai de notification chiffré, plus court que vos propres rétentions.

Le reste suivra, à condition de le demander. La documentation de Mistral écrit « not available yet » à propos des listes d'autorisation réseau, ce qui n'est pas un refus. Les journaux d'accès aux sandboxes pourraient apparaître côté client le jour où les acheteurs en feront une condition de signature. Dans un incident chez un fournisseur, la vraie question n'est pas seulement de savoir qui a eu accès à vos données. C'est de savoir si vous aurez encore de quoi le vérifier le jour où l'on vous prévient.

---

_Vues personnelles, pas position Wifirst._

## Sources

1. Mistral, *Sandbox environment* (documentation Vibe), consultée le 28/12/2026 — https://docs.mistral.ai/vibe/code/web/sandbox-environment
2. Mistral, *GitHub repositories and permissions*, consultée le 28/12/2026 — https://docs.mistral.ai/vibe/code/web/github-repositories-permissions
3. AFP via Sud Radio, *Incident de sécurité en novembre chez Mistral*, 27/12/2026 — https://www.sudradio.fr/societe/incident-de-securite-en-novembre-chez-mistral-qui-a-depuis-renforce-sa-plateforme
4. ActuIA, *Mistral AI prévient des utilisateurs de Vibe d'une intrusion survenue début novembre*, 27/12/2026 — https://www.actuia.com/actualite/mistral-ai-previent-des-utilisateurs-de-vibe-dune-intrusion-survenue-debut-novembre/ (version anglaise : https://www.actuia.com/en/news/mistral-ai-warns-some-vibe-users-of-an-intrusion-in-early-november/)
5. Cyberattaque.org, *Mistral AI confirme une intrusion dans Vibe*, 27/12/2026 — https://www.cyberattaque.org/cyberattaque-mistral-ai-confirme-une-intrusion-dans-vibe/
6. GitHub Docs, *Reviewing the audit log for your organization* (Enterprise Cloud), consultée le 28/12/2026 — https://docs.github.com/en/enterprise-cloud@latest/organizations/keeping-your-organization-secure/managing-security-settings-for-your-organization/reviewing-the-audit-log-for-your-organization
7. GitHub Docs, *Reviewing your security log*, consultée le 28/12/2026 — https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/reviewing-your-security-log
8. GitHub Docs, *Generating a user access token for a GitHub App*, consultée le 28/12/2026 — https://docs.github.com/en/apps/creating-github-apps/authenticating-with-a-github-app/generating-a-user-access-token-for-a-github-app
9. Mistral AI, *Data Processing Addendum* (en vigueur au 27/07/2026) — https://legal.mistral.ai/terms/data-processing-addendum/
10. Mistral AI, *Commercial Terms of Service* (en vigueur au 25/09/2026) — https://legal.mistral.ai/terms/commercial-terms-of-service/
11. Mistral, *Security advisories*, consultée le 28/12/2026 — https://docs.mistral.ai/resources/security-advisories
12. Mistral, *Limits and lifecycle* (Vibe), consultée le 28/12/2026 — https://docs.mistral.ai/vibe/code/web/limits-and-lifecycle
13. Mistral, *Audit logs reference*, consultée le 28/12/2026 — https://docs.mistral.ai/admin/monitor-comply/audit-logs/reference
14. The Hacker News, *Intruder breached Mistral AI's Vibe*, 28/12/2026 — https://thehackernews.com/2026/12/intruder-breached-mistral-ais-vibe.html
15. RGPD, article 33 — https://gdpr-info.eu/art-33-gdpr/ (texte officiel : https://eur-lex.europa.eu/legal-content/FR/TXT/?uri=CELEX:32016R0679)
16. Directive NIS2, article 23 — https://www.nis-2-directive.com/NIS_2_Directive_Article_23.html (texte officiel : https://eur-lex.europa.eu/legal-content/FR/TXT/?uri=CELEX:32022L2555)
17. NCSC, *Thinking carefully before adopting agentic AI*, 2026 — https://www.ncsc.gov.uk/sites/default/files/2026-06/Thinking-carefully-before-adopting-agentic-AI.pdf
18. CERT-FR, *CERTFR-2026-ACT-016*, 13/04/2026 — https://cert.cyber.gouv.fr/actualite/CERTFR-2026-ACT-016
19. GitHub Docs, *Customize the agent firewall* (Copilot), consultée le 28/12/2026 — https://docs.github.com/en/copilot/how-tos/use-copilot-agents/coding-agent/customize-the-agent-firewall
20. Claude Code, *Cloud environments*, consultée le 28/12/2026 — https://code.claude.com/docs/en/cloud-environments
21. OpenAI Codex, *Internet access*, consultée le 28/12/2026 — https://learn.chatgpt.com/docs/cloud/internet-access
22. Cloud Security Alliance, *Research note: Black October, AI dev platform breaches*, 04/11/2026 — https://labs.cloudsecurityalliance.org/research/csa-research-note-black-october-ai-dev-platform-breaches-202/
23. Loi n° 2026-1234 du 23 décembre 2026 relative à la résilience des infrastructures critiques et au renforcement de la cybersécurité, JO du 24/12/2026 — https://www.legifrance.gouv.fr/jorf/id/JORFTEXT000055332485
