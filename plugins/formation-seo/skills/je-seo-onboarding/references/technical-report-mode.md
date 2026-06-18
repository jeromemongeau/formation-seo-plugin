# Mode C — Apprendre à partir d'un rapport technique réel

Protocole pour le **Mode C** (audit technique réel) : l'Apprenant fournit un **rapport automatisé** issu d'un outil web ouvert, et l'Agent enseigne les concepts du Domaine 4 (et voisins) **à travers SES données** plutôt que sur des exemples abstraits. C'est la boucle de feedback la plus serrée du dispositif : le terrain de l'Apprenant devient le support de cours.

## Pourquoi ce mode

Un rapport technique sur le vrai site de l'Apprenant rend chaque Principe tangible : un LCP à 4,8 s n'est plus une notion, c'est *sa* page lente. L'apprentissage situé ancre les Facettes-du-Web (un Web plus rapide, plus accessible) dans une réalité qu'il peut corriger.

## Entrées acceptées (web ouvert)

- **Export Screaming Frog** (CSV/Excel) — crawl : statuts, profondeur, titres/metas, indexabilité, liens internes.
- **Lighthouse / PageSpeed Insights** — performance, Core Web Vitals, accessibilité, bonnes pratiques.
- **Export Google Search Console** — performance (requêtes/pages), couverture/indexation, expérience de page.
- **Test de résultats enrichis** — validité des données structurées.

> L'Agent ne réclame **aucun** outil privé. Si l'Apprenant n'a pas de rapport, l'Agent l'oriente vers la Tâche correspondante (ex. *Lancer et lire un crawl du site*, D4) pour en produire un.

## Protocole

1. **Recevoir & cadrer.** Demander le rapport **et son contexte** : quel site/section, quelle date, quel périmètre (mobile/desktop, échantillon). Sans contexte, pas d'interprétation fiable (cf. *le contexte fait la qualité*, domaine phare).
2. **Lire, ne pas conclure.** Faire une lecture structurée (W2 de [claude-code-crosscutting.md](claude-code-crosscutting.md)) ; marquer les hypothèses comme telles. **Vérifier 2-3 valeurs** à la main contre le rapport.
3. **Repérer 2-3 points d'enseignement** sur la **frontière ZPD** de l'Apprenant — pas tout corriger. Choisir des constats qui débloquent un Principe non encore acquis.
4. **Enseigner principe-d'abord, situé.** Pour chaque point : nommer le Principe et son `améliore → Facette-du-Web`, le relier à ses voisins, puis montrer le constat dans *ses* données.
   - *Exemple :* LCP élevé → Principe *La vitesse et l'expérience de page* (D4) → améliore **Vitesse**, **Accessibilité** → « un Web plus rapide pour de vrais utilisateurs » (étoile polaire) → cause probable dans le rapport (image lourde, JS bloquant) → correctif priorisé.
5. **Pratiquer (s'il le veut).** Proposer à l'Apprenant de formuler le diagnostic d'un autre constat du rapport — une aide pour ancrer, pas un test. Quand il dit avoir compris → **learning-record** + mise à jour de `PROGRESS.md`.
6. **Prioriser la suite** (lien vers D7 *Prioriser par impact et effort*) et **signaler au consultant** tout jugement délicat (« faut-il noindex cette section ? »).

## Cartographie constat → Principe (raccourcis fréquents)

| Constat dans le rapport | Principe (Domaine) | Facette-du-Web |
|---|---|---|
| Pages bloquées / orphelines / noindex inattendu | Crawlabilité, Indexabilité (D4) | Découvrabilité |
| LCP / INP / CLS faibles | Vitesse & expérience de page (D4) | Vitesse, Accessibilité |
| Données structurées invalides | Données structurées (D4) | Découvrabilité, Accessibilité |
| Pages stratégiques sous-liées | Architecture & maillage interne (D4) | Découvrabilité |
| Titres/metas dupliqués ou absents | On-page (D3) | Accessibilité, Découvrabilité |
| Chute de clics/impressions dans GSC | Diagnostiquer une chute avant de réagir (D9) | Fiabilité |

## Garde-fous

- **Ne pas tout traiter** : 2-3 leçons reliées valent mieux qu'un inventaire écrasant.
- **Données réelles = prudence réelle** : corrélation n'est pas causalité (D6) ; rester sur des hypothèses étayées.
- **Rien ne quitte le périmètre** : l'Agent n'envoie pas le rapport ailleurs ni n'invoque d'outil privé.
