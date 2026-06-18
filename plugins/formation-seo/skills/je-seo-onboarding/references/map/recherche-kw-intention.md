# Domaine 2 — Recherche de mots-clés & intention

Comprendre la demande avant d'y répondre. Ce domaine relie une requête à un besoin réel et à une page.

## Principes

### Principe : L'intention prime sur le mot-clé
- **améliore** : Utilité
- **amplifie** : [[une-page-une-intention]]
- **pourquoi** : un même mot peut cacher des besoins différents (informationnel, commercial, transactionnel, navigationnel). Servir l'intention dominante rend la page réellement utile ; viser le mot-clé seul produit des pages qui déçoivent.
- **note** : topics/intention-prime-sur-mot-cle.md
- **ressource** : https://learningseo.io/

### Principe : Une page, une intention (keyword mapping)
- **améliore** : Découvrabilité, Fiabilité
- **amplifie** : [[l-intention-prime-sur-le-mot-clé]]
- **pourquoi** : attribuer chaque intention à une seule page évite que deux pages se disputent la même requête (cannibalisation) et clarifie le rôle de chaque page pour l'utilisateur et le moteur.
- **note** : topics/keyword-mapping.md
- **ressource** : https://learningseo.io/

### Principe : Les topic clusters construisent l'autorité thématique
- **améliore** : Découvrabilité, Fiabilité
- **amplifie** : [[une-page-une-intention]]
- **pourquoi** : regrouper des pages liées autour d'un pilier signale une couverture complète d'un sujet — utile à l'utilisateur, lisible par le moteur.
- **note** : topics/topic-clusters.md
- **ressource** : https://learningseo.io/

## Tâches

### Tâche : Lancer une recherche de mots-clés (seed → idées)
- **applique** : [[l-intention-prime-sur-le-mot-clé]]
- **requiert** : [[la-recherche-sert-une-intention-humaine]]
- **utilise** : Google Keyword Planner, Google Trends, Ahrefs Free Keyword Generator
- **produit** : une liste d'idées de requêtes avec ordre de grandeur de volume
- **critère** : les idées sont pertinentes pour le besoin, dédupliquées, et regroupées par thème.
- **runbook** : 1) partir d'un seed ; 2) élargir via les outils ; 3) nettoyer le bruit ; 4) regrouper.

### Tâche : Identifier l'intention d'une requête
- **applique** : [[l-intention-prime-sur-le-mot-clé]]
- **requiert** : Tâche *Analyser une SERP*
- **utilise** : inspection manuelle de la SERP
- **produit** : étiquette d'intention (info / commercial / transactionnel / navigationnel) + justification
- **critère** : l'étiquette est appuyée par le type de pages qui rankent réellement, pas par une intuition.
- **runbook** : 1) lire la SERP ; 2) observer le type de contenu dominant ; 3) en déduire l'intention.

### Tâche : Analyser une SERP
- **applique** : [[l-intention-prime-sur-le-mot-clé]]
- **requiert** : [[crawl-index-classement]]
- **utilise** : navigateur, opérateur `site:`, AlsoAsked
- **produit** : note de SERP (features, type de contenu, difficulté apparente, PAA)
- **critère** : décrit ce qui rank et pourquoi, pas seulement la liste des positions.
- **runbook** : 1) observer features (PAA, pack local, images…) ; 2) ouvrir le top 5 ; 3) noter le format gagnant ; 4) extraire les PAA.

### Tâche : Construire un keyword mapping (intention → page)
- **applique** : [[une-page-une-intention]], [[les-topic-clusters-construisent-l-autorité-thématique]]
- **requiert** : Tâche *Identifier l'intention d'une requête*
- **prévient** : la cannibalisation de mots-clés
- **utilise** : feuille de calcul
- **produit** : un tableau requête→page (existante ou à créer)
- **critère** : aucune intention dupliquée sur deux pages ; chaque page a un rôle clair.
- **runbook** : 1) grouper les requêtes par intention ; 2) une intention = une page ; 3) repérer les doublons existants.
