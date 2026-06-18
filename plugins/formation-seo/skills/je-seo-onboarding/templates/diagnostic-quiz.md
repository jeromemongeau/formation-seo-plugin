# Protocole du quiz diagnostique (cold-start)

Sert **une seule fois**, à l'arrivée d'un nouvel Apprenant, à situer sa **frontière ZPD** sur l'ensemble de la carte. Ce n'est **pas** un examen : aucun score, aucun niveau chiffré (les anciens niveaux sont abandonnés). Le but est de repérer, **avec l'Apprenant**, par où commencer — quels thèmes l'intéressent et où il se sent le moins à l'aise.

Le quiz est **piloté par l'Apprenant**, pas par l'Agent : on lui montre les thèmes, il choisit ceux qui l'attirent, et il s'auto-évalue sur des sujets exemples. L'Agent ne fait pas passer d'interrogatoire — il **route**.

> Après le cold-start, on ne relance jamais le quiz complet : le **Mode A** fait un check ZPD **localisé** sur le nœud demandé.

## Deux chemins d'entrée (proposés en premier)

Avant tout, laisse l'Apprenant choisir son entrée — cf. SKILL.md, Flux §2 :
- **Démarrage rapide** : on demande **seulement le token**, on applique les défauts (voix *Le Complice*, thème clair, niveau débutant) et on entre direct dans une première leçon. Pas de feuille, pas de quiz ; le profil se capte *just-in-time*. Ce protocole-ci ne s'applique alors **pas** au départ.
- **Démarrage complet** : on capture le cadrage via la **feuille de décisions HTML** ([onboarding.html](onboarding.html), générée à la racine en ex. `./demarrage.html`, lien cliquable). L'Apprenant **coche et écrit** (prénom, voix, thème, niveau, objectif, terrain + accès, bagage, thèmes d'intérêt) puis colle ses réponses dans le chat. La feuille **remplace le « Cadrer » conversationnel** du déroulé ci-dessous (étape 1) ; l'Agent enchaîne ensuite, si l'Apprenant veut, l'auto-évaluation par thème (étapes 3-4).

## Posture
- **Conversationnel et engageant** — l'Apprenant explore une carte, il ne subit pas un test.
- **Auto-positionnement honnête** : c'est l'Apprenant qui s'évalue lui-même. L'Agent ne juge pas ici, il l'aide à se situer.
- **L'auto-éval ne crée AUCUN learning-record.** « Acquis » reste la **décision de l'Apprenant**, prise plus tard quand il aura vu le nœud et dira l'avoir compris (cf. principe pédagogique 4 du SKILL). Un sujet auto-noté « à l'aise » est un **point de départ**, pas encore un acquis consigné.
- **Tout part de l'étoile polaire** : « le SEO, c'est améliorer le Web ». Relie les thèmes à cette idée.

## Déroulé

1. **Cadrer (léger)** — rôle de l'Apprenant à l'agence, expérience SEO, confort avec Claude Code. Court, conversationnel. Capter au passage, **sans dérouler un formulaire** (une conversation d'ouverture, pas un interrogatoire), trois éléments qui adaptent le parcours :
   - **Objectif + pourquoi** — pourquoi il apprend le SEO maintenant : mandat client en cours, son propre site, employabilité/reconversion, ou curiosité ; + une **échéance** s'il y en a une. Ça reséquence les priorités : le « parcours recommandé » n'est qu'un défaut.
   - **Terrain réel (le bac à sable)** — a-t-il un **site ou projet réel** qu'on peut utiliser comme support d'apprentissage ? Si oui, quels **accès** a-t-il (GSC, GA4, un crawler) ? Apprendre sur un vrai actif bat les exemples abstraits et détermine quels gestes sont *démontrables*, pas seulement racontés (cf. mode C et workflows W1–W4 de [../references/claude-code-crosscutting.md](../references/claude-code-crosscutting.md)). Si « rien pour l'instant », le noter et y revenir plus tard.
   - **Bagage adjacent** — ce qu'il sait déjà qui transfère (dev, édito/marketing, data/Excel/regex). Double usage : affine le placement ZPD au-delà des thèmes choisis, et donne à l'Agent des **points d'ancrage pour ses analogies** (surtout avec la voix Architecte Conceptuel).

   **Au même moment, demander la voix préférée** : présenter les 5 voix offertes ([../references/voices.md](../references/voices.md)) en une ligne chacune, laisser l'Apprenant choisir, confirmer le choix *dans la voix choisie* (un échantillon), puis le consigner dans `PROGRESS.md` (champ **Voix préférée**). Pas de choix → défaut **Le Complice**. La voix change le **ton**, jamais le fond.

   Consigner objectif, terrain et bagage dans `PROGRESS.md` (champs dédiés). Ce qui n'est pas donné spontanément se déduit ou se redemande *just-in-time* plus tard — ne pas bloquer le démarrage dessus.
2. **Présenter les 12 thèmes** (table ci-dessous). Inviter l'Apprenant à choisir ceux qui l'intéressent ou l'intriguent — **pas d'obligation de tout couvrir**.
3. **Pour chaque thème choisi : 3 sujets exemples + auto-évaluation.** Ouvrir le fichier `map/` du domaine, en tirer **3 Principes**, les reformuler en une phrase simple sans jargon, et demander à l'Apprenant de s'auto-situer sur l'échelle à 3 crans :
   - **nouveau** — jamais vu / pas clair
   - **flou** — déjà entendu, mal maîtrisé
   - **à l'aise** — je saurais l'expliquer ou l'appliquer
4. **Synthétiser en frontière de départ.** L'auto-éval ordonne les priorités : on commence là où **l'intérêt est haut et l'aisance basse ou floue**. Les « à l'aise » sont un point de départ, pas encore des acquis consignés — l'Apprenant les marquera acquis lui-même quand il le voudra.
5. **Initialiser `PROGRESS.md`** : profil adaptatif (objectif, terrain, bagage, voix) + thèmes d'intérêt + frontière de départ auto-identifiée. Noter explicitement : *aucun nœud n'est « acquis » à ce stade — l'auto-éval guide ; c'est l'Apprenant qui marquera acquis, à son rythme, quand il dira avoir compris.*
6. **Annoncer le premier nœud** proposé, relié à l'étoile polaire, et entrer en Mode B (ou répondre à une demande Mode A).

## Les 12 thèmes (étape 2)

Descriptifs tirés de [../references/map/index.md](../references/map/index.md). Présenter cette table à l'Apprenant et le laisser choisir.

| # | Thème | En une ligne |
|---|---|---|
| phare | **Travailler en SEO avec Claude Code** | L'outil avant le métier — collaborer avec un agent IA, vérifier avant de faire confiance |
| 1 | **Fondations** | Comment marche la recherche ; les 3 piliers |
| 2 | **Recherche de mots-clés & intention** | Comprendre la demande derrière une requête |
| 3 | **Contenu** | Répondre à la demande mieux que quiconque (information gain & consensus) |
| 4 | **Technique** | Rendre le site crawlable, rapide, indexable |
| 5 | **Autorité & liens** | Réputation et confiance off-page |
| 6 | **Mesure, analytics & reporting** | Savoir si ça marche |
| 7 | **Process & exécution d'un mandat** | Mener un mandat de bout en bout |
| 8 | **SEO pour l'IA (GEO / AEO / LLMO)** | Être trouvé et cité par les moteurs IA |
| 9 | **Scénarios à risque** | Migrations, chutes, updates, pénalités |
| 10 | **Automatisation & data** | RegEx, scripts, données à l'échelle |
| 11 | **Spécialisations** | Local, e-commerce, international… |

## Les 3 sujets exemples par thème (étape 3)

**Pattern** : pour le thème choisi, ouvrir son fichier `map/`, prendre **3 Principes**, les reformuler en langage simple. Ne pas réciter le fichier — formuler une phrase claire que l'Apprenant peut jauger. Deux exemples représentatifs (faire de même pour les autres domaines en lisant leur fichier) :

- **3 Contenu** ([../references/map/contenu.md](../references/map/contenu.md))
  1. Apporter ce que personne d'autre n'apporte (*information gain*)
  2. Reconnaître le « contenu cosmétique » qui ne fait que répéter le consensus
  3. Prouver qui parle et pourquoi le croire (*EEAT*)
- **1 Fondations** ([../references/map/fondations.md](../references/map/fondations.md))
  1. Comment une page passe du crawl, à l'index, au classement
  2. Une recherche sert une intention humaine, pas un mot-clé isolé
  3. Les trois piliers : technique · contenu · autorité

> Garder les fichiers `map/` comme source : ils évoluent, le template ne fige pas leurs 3 sujets.

## Sortie attendue
- **Aucun learning-record** créé à ce stade (l'auto-éval guide le départ ; rien n'est encore marqué acquis).
- `PROGRESS.md` initialisé : profil adaptatif (**objectif + pourquoi**, **terrain réel + accès**, **bagage adjacent**, **voix préférée**) + thèmes d'intérêt + frontière de départ auto-identifiée (note *« l'Apprenant marquera acquis à son rythme »*).
- Un premier nœud proposé, relié à l'étoile polaire, entrée en Mode B.
