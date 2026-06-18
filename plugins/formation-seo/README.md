# Formation SEO — plugin

Tuteur d'onboarding SEO pour les employés d'agences de marketing web. Le harnais pédagogique
(carte du curriculum, gabarits de leçons, orientation) est local ; le **savoir sourcé** est
livré à la demande par un serveur distant dont l'accès est protégé par un token personnel.

## Prérequis

Un **token de formation** fourni par Jérôme. Il ouvre l'accès à la base de connaissance et
peut être révoqué à tout moment.

## Installation (aucune commande de terminal)

1. **Installe le plugin** `formation-seo`.
2. **Lance la formation** : ouvre Claude et écris « *Commence ma formation SEO* ».
3. Après le cadrage, **Claude te demandera ton token** — colle-le dans la conversation. Il
   configure tout seul l'accès à la base, puis te demande de **recharger la fenêtre**
   (Palette de commandes → *Developer: Reload Window*) et d'**approuver** le serveur `kb`.
4. C'est fait — et **permanent**. Les sessions suivantes retrouvent l'accès automatiquement.

Tout se passe **en discutant avec Claude** : aucune variable d'environnement, aucune commande
à taper dans un terminal.

## En cas de souci

- **Claude dit ne pas avoir accès à la base** après le rechargement : relance « *connecte la
  base de connaissance* » et suis ses instructions (il réécrit la config et te refait recharger).
- **Erreur 401 / accès refusé** : ton token a probablement été révoqué — contacte Jérôme pour
  en obtenir un nouveau.
