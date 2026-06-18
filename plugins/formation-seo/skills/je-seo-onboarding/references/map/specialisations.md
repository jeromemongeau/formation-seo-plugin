# Domaine 11 — Spécialisations

Les contextes où les principes généraux prennent une forme particulière : local, e-commerce, international. On n'apprend ici qu'après avoir solidifié les fondations — chaque spécialisation **réapplique** les principes du cœur.

## Principes

### Principe : Le SEO local sert la proximité réelle
- **améliore** : Utilité, Découvrabilité
- **amplifie** : [[la-recherche-sert-une-intention-humaine]]
- **pourquoi** : pour une requête locale, l'utilisateur veut un commerce proche, ouvert, fiable. Fiche d'établissement, cohérence des coordonnées (NAP) et avis répondent à un besoin physique concret — améliorer le Web jusque dans la rue.
- **note** : topics/seo-local.md
- **ressource** : https://developers.google.com/search/docs/appearance/business-location-and-hours

### Principe : Le SEO e-commerce gère l'échelle et la duplication
- **améliore** : Découvrabilité, Fiabilité
- **amplifie** : [[indexabilité]]
- **pourquoi** : catalogues, facettes et filtres génèrent des milliers d'URL quasi dupliquées. Maîtriser canonisation, indexabilité et données structurées produit (avis, prix) évite de noyer l'index et sert l'acheteur.
- **note** : topics/seo-ecommerce.md
- **ressource** : https://developers.google.com/search/docs/specialty/ecommerce

### Principe : Le SEO international cible langue et lieu
- **améliore** : Accessibilité, Utilité
- **amplifie** : [[crawlabilité]]
- **pourquoi** : servir la bonne langue/région à la bonne audience (hreflang, structure d'URL) rend le Web accessible au-delà d'un seul marché — sans créer de duplication entre versions.
- **note** : topics/seo-international.md
- **ressource** : https://developers.google.com/search/docs/specialty/international

## Tâches

### Tâche : Optimiser une fiche d'établissement Google
- **applique** : [[le-seo-local-sert-la-proximité-réelle]]
- **requiert** : [[la-recherche-sert-une-intention-humaine]]
- **utilise** : Google Business Profile, navigateur
- **produit** : fiche complète et cohérente (catégories, NAP, horaires, photos, avis)
- **critère** : les informations sont exactes, cohérentes avec le site, et répondent à l'intention locale.
- **runbook** : 1) compléter chaque champ ; 2) vérifier la cohérence NAP ; 3) gérer avis & photos.

### Tâche : Auditer la gestion des facettes e-commerce
- **applique** : [[le-seo-e-commerce-gère-l-échelle-et-la-duplication]]
- **requiert** : Tâche *Lancer et lire un crawl du site*, [[indexabilité]]
- **prévient** : l'explosion d'URL dupliquées dans l'index
- **utilise** : Screaming Frog, navigateur, GSC
- **produit** : diagnostic d'indexation des pages de facettes/filtres + recommandations
- **critère** : les combinaisons à faible valeur sont gérées (canonical/noindex) sans bloquer les pages utiles.
- **runbook** : 1) repérer les URL de facettes ; 2) juger leur valeur ; 3) choisir la stratégie d'indexation ; 4) vérifier.

### Tâche : Vérifier une implémentation hreflang
- **applique** : [[le-seo-international-cible-langue-et-lieu]]
- **requiert** : Tâche *Lancer et lire un crawl du site*
- **prévient** : le mauvais ciblage langue/région et la duplication inter-versions
- **utilise** : Screaming Frog, validateur hreflang, navigateur
- **produit** : rapport de cohérence hreflang (réciprocité, codes valides)
- **critère** : chaque page pointe correctement vers ses alternatives et les codes sont valides.
- **runbook** : 1) extraire les annotations hreflang ; 2) vérifier la réciprocité ; 3) valider les codes langue/région.
