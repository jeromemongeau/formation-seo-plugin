# Note transversale — Workflows SEO concrets avec Claude Code (layer 2)

Le Domaine phare [map/travailler-avec-claude-code.md](map/travailler-avec-claude-code.md) enseigne la **méta-collaboration** (layer 1 : l'agent est un collaborateur, vérifier avant de faire confiance, le contexte fait la qualité). Cette note décrit le **layer 2** : comment ces principes se traduisent en **gestes de travail concrets** que les Tâches des autres domaines réutilisent.

> Attention — périmètre strict : **Claude Code public et générique uniquement**. Aucun skill, MCP, ou outil privé n'est jamais nommé ni supposé. Si une capacité dépend d'un outil privé, on l'enseigne avec une alternative web ouvert (navigateur, GSC, Screaming Frog gratuit, PageSpeed, etc.).

## Comment cette note est utilisée

Quand une Tâche d'un autre domaine porte `utilise : Claude Code` ou bénéficie de l'agent, l'Agent peut s'appuyer sur le workflow correspondant ci-dessous. Chaque workflow est une **application** des trois principes du Domaine phare — l'enseigner, c'est renforcer la méta-collaboration en situation réelle.

## Workflows

### W1 — Recherche & synthèse sourcée
Pour : analyser une SERP (D2), étudier un sujet, comparer des concurrents.
- Cadrer la question **avec son contexte** (objectif, marché, langue) → applique *le contexte fait la qualité*.
- Lancer la recherche web, **recouper ≥2 sources** indépendantes → applique *vérifier avant de faire confiance*.
- Restituer une synthèse **où chaque affirmation porte un lien**, et signaler ce qui reste incertain.
- À proscrire : présenter une donnée non sourcée comme un fait.

### W2 — Lecture d'un export de données
Pour : lire GSC/GA4 (D6), un crawl CSV (D4), croiser des exports (D10).
- Fournir le fichier **et son contexte** (période, périmètre, unité).
- Demander une **lecture structurée + hypothèses**, pas une conclusion toute faite.
- **Vérifier 2-3 chiffres à la main** contre le fichier source avant de bâtir dessus.
- Les hypothèses restent marquées comme telles tant qu'elles ne sont pas testées.

### W3 — Rédaction / audit de contenu
Pour : brief & rédaction (D3), structuration pour l'extraction (D8).
- Fournir **brief + sources réelles** ; demander un brouillon, jamais un texte à publier tel quel.
- Vérifier **faits et citations**, puis juger l'**apport vs le consensus** (information gain, D3).
- Relecture humaine obligatoire avant publication → prévient le « slop ».

### W4 — Pattern matching & traitement à l'échelle
Pour : RegEx et nettoyage de données (D10), segmentation d'URL (D4).
- Décrire le motif **en mots** avant d'écrire la RegEx ; tester sur un échantillon.
- **Revue humaine d'un échantillon** avant toute application en masse → *garder l'humain dans la boucle*.

## Rappel pédagogique

Ces workflows s'enseignent **par démonstration en temps réel** : pendant qu'on aide l'Apprenant sur une vraie tâche, on montre le bon geste (cadrer → vérifier → citer → faire valider). Tout jugement « est-ce publiable / décidable ? » se **signale au consultant** plutôt que de se trancher seul.
