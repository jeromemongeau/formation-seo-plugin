# Domaine 4 — Technique

Rendre le site crawlable, indexable, rapide et compréhensible par la machine. Ce domaine débloque l'étape *crawl → index* des Fondations.

## Principes

### Principe : Crawlabilité — laisser le moteur découvrir
- **améliore** : Découvrabilité
- **amplifie** : [[crawl-index-classement]]
- **pourquoi** : si un robot ne peut pas atteindre une page (bloquée par robots.txt, orpheline, en boucle de redirection), elle n'existe pas pour la recherche. La crawlabilité est la condition d'entrée de tout le reste.
- **note** : topics/crawlabilite.md
- **ressource** : https://developers.google.com/search/docs/crawling-indexing

### Principe : Indexabilité — mériter d'être stocké
- **améliore** : Découvrabilité, Fiabilité
- **amplifie** : [[crawlabilité]]
- **pourquoi** : être crawlé ne garantit pas d'être indexé. Balises `noindex`, canonicals, contenu dupliqué ou pauvre décident si la page entre dans l'index. Contrôler l'indexabilité, c'est choisir ce que le Web retient de toi.
- **note** : topics/indexabilite.md
- **ressource** : https://developers.google.com/search/docs/crawling-indexing/valid-page-metadata

### Principe : La vitesse et l'expérience de page (Core Web Vitals)
- **améliore** : Vitesse, Accessibilité
- **pourquoi** : LCP, INP, CLS mesurent une expérience réelle : un site lent ou instable frustre l'utilisateur. Améliorer la vitesse, c'est *directement* améliorer le Web pour les humains, pas seulement un signal de classement.
- **note** : topics/core-web-vitals.md
- **ressource** : https://web.dev/articles/vitals

### Principe : Données structurées — parler la langue des machines
- **améliore** : Découvrabilité, Accessibilité
- **amplifie** : [[indexabilité]]
- **pourquoi** : le balisage Schema.org explicite le sens d'une page (produit, article, FAQ, avis) pour les moteurs et les agents IA, débloquant rich results et compréhension. C'est rendre le Web lisible par la machine sans nuire à l'humain.
- **note** : topics/donnees-structurees.md
- **ressource** : https://developers.google.com/search/docs/appearance/structured-data/intro-structured-data

### Principe : Architecture & maillage interne
- **améliore** : Découvrabilité, Accessibilité
- **amplifie** : [[les-topic-clusters-construisent-l-autorité-thématique]]
- **pourquoi** : une structure d'URL et un maillage clairs répartissent l'autorité, expriment la hiérarchie des sujets et aident l'utilisateur à naviguer. L'architecture est la carte que le site offre aux humains comme aux robots.
- **note** : topics/architecture-maillage.md
- **ressource** : https://developers.google.com/search/docs/crawling-indexing/links-crawlable

## Tâches

### Tâche : Lancer et lire un crawl du site
- **applique** : [[crawlabilité]], [[indexabilité]]
- **requiert** : [[crawl-index-classement]]
- **utilise** : Screaming Frog (gratuit ≤500 URL), navigateur
- **produit** : un inventaire des URL avec statuts, profondeur, balises d'indexation
- **critère** : repère les pages bloquées/orphelines/noindex et explique pourquoi chacune l'est.
- **runbook** : 1) crawler le site ; 2) trier par code de statut ; 3) repérer noindex/canonicals ; 4) lister les anomalies.

### Tâche : Auditer robots.txt et sitemap.xml
- **applique** : [[crawlabilité]]
- **requiert** : Tâche *Lancer et lire un crawl du site*
- **prévient** : le blocage accidentel de pages importantes
- **utilise** : navigateur, Google Search Console
- **produit** : un diagnostic des règles de crawl + sitemap propre
- **critère** : aucune page importante bloquée ; le sitemap ne liste que des URL indexables 200.
- **runbook** : 1) lire robots.txt ; 2) vérifier les directives ; 3) valider le sitemap dans GSC.

### Tâche : Mesurer et diagnostiquer les Core Web Vitals
- **applique** : [[la-vitesse-et-l-expérience-de-page]]
- **utilise** : PageSpeed Insights, Lighthouse, rapport CWV de GSC
- **produit** : un diagnostic LCP/INP/CLS avec causes et priorités
- **critère** : chaque métrique faible est reliée à une cause concrète (image lourde, JS bloquant, layout shift).
- **runbook** : 1) lancer PageSpeed sur mobile ; 2) lire les opportunités ; 3) prioriser par impact/effort.

### Tâche : Implémenter des données structurées
- **applique** : [[données-structurées]]
- **requiert** : [[indexabilité]]
- **utilise** : Schema.org, test des résultats enrichis de Google
- **produit** : un balisage JSON-LD valide pour le type de page
- **critère** : le balisage valide sans erreur et reflète fidèlement le contenu visible.
- **runbook** : 1) choisir le type Schema ; 2) écrire le JSON-LD ; 3) tester ; 4) déployer.

### Tâche : Auditer le maillage interne
- **applique** : [[architecture-maillage-interne]]
- **requiert** : Tâche *Lancer et lire un crawl du site*
- **amplifie** : [[les-topic-clusters-construisent-l-autorité-thématique]]
- **utilise** : Screaming Frog, feuille de calcul
- **produit** : carte des liens internes + pages sous-liées / orphelines
- **critère** : les pages stratégiques reçoivent des liens internes contextuels ; aucune orpheline.
- **runbook** : 1) extraire les liens internes ; 2) repérer pages à <2 liens ; 3) proposer des liens contextuels.
