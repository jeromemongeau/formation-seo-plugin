# Domaine 6 — Mesure, analytics & reporting

Savoir si le travail SEO améliore réellement les choses. Sans mesure, on optimise à l'aveugle.

## Principes

### Principe : Mesurer ce qui sert l'objectif, pas ce qui rassure
- **améliore** : Utilité, Fiabilité
- **pourquoi** : les vanity metrics (impressions brutes, positions isolées) peuvent monter sans qu'aucune valeur réelle ne soit créée. Relier chaque métrique à l'objectif du mandat évite de célébrer du bruit et garde le SEO honnête.
- **note** : topics/metriques-vs-vanity.md
- **ressource** : https://learningseo.io/

### Principe : Corrélation n'est pas causalité
- **améliore** : Fiabilité
- **amplifie** : [[vérifier-avant-de-faire-confiance]]
- **pourquoi** : une hausse de trafic après un changement ne prouve pas que le changement l'a causée (saisonnalité, update d'algorithme, autre action). Garder cette prudence évite les fausses leçons et les recommandations bidon.
- **note** : topics/correlation-causalite.md
- **ressource** : https://developers.google.com/search/blog

### Principe : La donnée brute n'est pas une histoire
- **améliore** : Utilité
- **amplifie** : [[mesurer-ce-qui-sert-l-objectif]]
- **pourquoi** : un rapport utile interprète — il dit ce qui a changé, pourquoi probablement, et quoi faire. Empiler des chiffres sans récit ne sert ni le client ni la décision.
- **note** : topics/data-storytelling.md
- **ressource** : https://learningseo.io/

## Tâches

### Tâche : Lire un rapport Google Search Console
- **applique** : [[mesurer-ce-qui-sert-l-objectif]]
- **requiert** : [[crawl-index-classement]]
- **utilise** : Google Search Console
- **produit** : lecture de la performance (requêtes, pages, CTR, position) + indexation
- **critère** : distingue impressions/clics/CTR/position et en tire une observation actionnable.
- **runbook** : 1) ouvrir Performance ; 2) comparer deux périodes ; 3) croiser requêtes↔pages ; 4) noter une action.

### Tâche : Configurer le suivi dans GA4
- **applique** : [[mesurer-ce-qui-sert-l-objectif]]
- **utilise** : Google Analytics 4
- **produit** : vue du trafic organique + événements de conversion pertinents
- **critère** : le canal organique est isolé et relié à un objectif business clair.
- **runbook** : 1) isoler la source organic ; 2) définir les conversions ; 3) vérifier la collecte.

### Tâche : Construire un rapport SEO pour le client
- **applique** : [[la-donnée-brute-n-est-pas-une-histoire]], [[corrélation-n-est-pas-causalité]]
- **requiert** : Tâche *Lire un rapport Google Search Console*
- **prévient** : les rapports en vanity metrics sans récit
- **utilise** : GSC, GA4, feuille de calcul / présentation
- **produit** : un rapport qui relie chiffres → interprétation → prochaine action
- **critère** : chaque chiffre clé est interprété (pourquoi) et mène à une recommandation prudente.
- **runbook** : 1) choisir 3-5 métriques liées à l'objectif ; 2) expliquer le pourquoi ; 3) proposer la suite ; 4) noter les incertitudes.
