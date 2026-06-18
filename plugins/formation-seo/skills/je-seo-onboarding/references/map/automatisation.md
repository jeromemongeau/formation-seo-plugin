# Domaine 10 — Automatisation & data

Traiter le SEO à l'échelle : RegEx, formules, scripts légers, traitement de données. Ce domaine démultiplie les autres — souvent via l'Agent (domaine phare).

## Principes

### Principe : Automatiser ce qui est répétitif et vérifiable
- **améliore** : Vitesse, Fiabilité
- **amplifie** : [[l-agent-est-un-collaborateur]]
- **pourquoi** : les tâches répétitives (nettoyer des exports, classer des URL, repérer des patterns) gagnent à être automatisées — à condition de pouvoir vérifier le résultat. Automatiser sans contrôle propage les erreurs à l'échelle.
- **note** : topics/automatiser-repetitif.md
- **ressource** : https://learningseo.io/

### Principe : Le pattern matching révèle la structure
- **améliore** : Découvrabilité, Utilité
- **pourquoi** : RegEx et filtres exposent des familles d'URL, des gabarits de pages, des groupes de requêtes. Voir la structure d'un site à grande échelle permet des décisions qu'on ne verrait jamais page par page.
- **note** : topics/pattern-matching.md
- **ressource** : https://support.google.com/webmasters/answer/9690112

### Principe : Garder l'humain dans la boucle
- **améliore** : Fiabilité
- **amplifie** : [[vérifier-avant-de-faire-confiance]]
- **pourquoi** : l'échelle amplifie autant les bonnes décisions que les mauvaises. Une revue humaine sur un échantillon avant d'appliquer en masse est la garde-fou qui empêche un script de dégrader tout un site.
- **note** : topics/humain-dans-la-boucle.md
- **ressource** : https://learningseo.io/

## Tâches

### Tâche : Filtrer des données SEO avec RegEx
- **applique** : [[le-pattern-matching-révèle-la-structure]]
- **requiert** : Tâche *Lire un rapport Google Search Console*
- **utilise** : RegEx dans GSC / feuille de calcul, navigateur
- **produit** : segments d'URL ou de requêtes isolés par motif
- **critère** : le motif capture l'intention voulue sans faux positifs notables.
- **runbook** : 1) décrire le motif en mots ; 2) écrire la RegEx ; 3) tester sur un échantillon ; 4) ajuster.

### Tâche : Nettoyer et croiser des exports de données
- **applique** : [[automatiser-ce-qui-est-répétitif-et-vérifiable]], [[garder-l-humain-dans-la-boucle]]
- **requiert** : [[l-agent-est-un-collaborateur]]
- **prévient** : les conclusions tirées de données sales ou mal jointes
- **utilise** : feuille de calcul ou Claude Code (lecture de fichiers)
- **produit** : un jeu de données propre, dédupliqué, joint (ex. crawl × GSC)
- **critère** : les jointures sont correctes et un échantillon est vérifié à la main.
- **runbook** : 1) inspecter chaque source ; 2) normaliser les clés ; 3) joindre ; 4) vérifier un échantillon.
