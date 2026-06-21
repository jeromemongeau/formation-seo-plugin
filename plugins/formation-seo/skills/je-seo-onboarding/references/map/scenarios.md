# Domaine 9 — Scénarios à risque

Les moments où le SEO peut tout gagner ou tout casser : migrations, chutes de trafic, mises à jour d'algorithme, pénalités. Ce domaine demande de la prudence et du diagnostic.

## Principes

### Principe : Une migration se protège par la continuité
- **améliore** : Fiabilité, Découvrabilité
- **amplifie** : [[indexabilité]]
- **pourquoi** : changer de domaine, d'URL ou de CMS peut effacer des années d'équité si les redirections, le contenu et les signaux ne sont pas préservés. Protéger la continuité, c'est ne pas détruire ce que le Web a appris du site.
- **note** : topics/migration-continuite.md
- **ressource** : https://developers.google.com/search/docs/crawling-indexing/site-move-with-url-changes

### Principe : Diagnostiquer une chute avant de réagir
- **améliore** : Fiabilité
- **amplifie** : [[corrélation-n-est-pas-causalité]]
- **pourquoi** : une chute peut venir d'un update, d'un problème technique, d'une perte de liens, d'une saisonnalité ou d'un changement de SERP. Agir avant de diagnostiquer empire souvent les choses. Le calme et la preuve d'abord.
- **note** : topics/diagnostic-chute.md
- **ressource** : https://developers.google.com/search/blog

### Principe : Les updates récompensent la qualité durable
- **améliore** : Utilité, Fiabilité
- **amplifie** : [[information-gain]]
- **pourquoi** : les core updates réévaluent la qualité globale. Chercher des « trucs » pour récupérer rate la cause ; investir dans une utilité et une fiabilité réelles est la stratégie qui résiste dans le temps. C'est le fil conducteur à l'échelle d'un site.
- **note** : topics/core-updates.md
- **ressource** : https://developers.google.com/search/updates/ranking

## Tâches

### Tâche : Préparer un plan de migration SEO
- **applique** : [[une-migration-se-protège-par-la-continuité]]
- **requiert** : Tâche *Lancer et lire un crawl du site*, [[indexabilité]]
- **prévient** : la perte d'équité et les redirections cassées
- **utilise** : Screaming Frog, feuille de calcul, GSC
- **produit** : une cartographie des redirections 1:1 + checklist avant/après
- **critère** : chaque ancienne URL importante a une cible 301 pertinente ; rien d'orphelin.
- **runbook** : 1) crawler l'ancien site ; 2) mapper ancienne→nouvelle URL ; 3) plan de redirection ; 4) vérifier après bascule.

### Tâche : Diagnostiquer une chute de trafic organique
- **applique** : [[diagnostiquer-une-chute-avant-de-réagir]], [[corrélation-n-est-pas-causalité]]
- **requiert** : Tâche *Lire un rapport Google Search Console*
- **utilise** : GSC, GA4, historique des updates, navigateur
- **produit** : une hypothèse de cause étayée (technique / contenu / liens / update / saisonnalité)
- **critère** : la cause proposée est appuyée par des données datées, pas une intuition.
- **runbook** : 1) dater précisément la chute ; 2) croiser avec updates & déploiements ; 3) segmenter par page/requête ; 4) conclure prudemment.
