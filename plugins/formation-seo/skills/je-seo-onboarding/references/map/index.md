# Carte de compétences SEO — index (ABox)

Instancie le schéma de [../ontology.md](../ontology.md). Un fichier par **Domaine**. Les nœuds (**Principe** / **Tâche**) et leurs arêtes vivent dans chaque fichier ; les arêtes cross-domaine sont listées ici.

## Domaines

| # | Domaine | Fichier | Rôle |
|---|---|---|---|
| phare | **Travailler en SEO avec Claude Code** | [travailler-avec-claude-code.md](travailler-avec-claude-code.md) | **Entrée recommandée** — l'outil avant le métier |
| 1 | Fondations | [fondations.md](fondations.md) | Comment marche la recherche ; les 3 piliers |
| 2 | Recherche de mots-clés & intention | [recherche-kw-intention.md](recherche-kw-intention.md) | Comprendre la demande |
| 3 | Contenu | [contenu.md](contenu.md) | Répondre à la demande (dont information gain & consensus) |
| 4 | Technique | [technique.md](technique.md) | Rendre le site crawlable, rapide, indexable |
| 5 | Autorité & liens | [autorite-liens.md](autorite-liens.md) | Réputation et confiance off-page |
| 6 | Mesure, analytics & reporting | [mesure-analytics.md](mesure-analytics.md) | Savoir si ça marche |
| 7 | Process & exécution d'un mandat | [process-execution.md](process-execution.md) | Mener un mandat de bout en bout |
| 8 | SEO pour l'IA (GEO / AEO / LLMO) | [seo-ia-geo.md](seo-ia-geo.md) | Être trouvé et cité par les moteurs IA |
| 9 | Scénarios à risque | [scenarios.md](scenarios.md) | Migrations, chutes, updates, pénalités |
| 10 | Automatisation & data | [automatisation.md](automatisation.md) | RegEx, scripts, données à l'échelle |
| 11 | Spécialisations | [specialisations.md](specialisations.md) | Local, e-commerce, international… |

## Parcours recommandé (frontière de départ)

Phare : Travailler avec Claude Code → 1 Fondations → 2 Recherche & intention → 3 Contenu → 4 Technique → 6 Mesure → puis 5 / 7 / 8, et 9 / 10 / 11 selon le mandat. **Ce n'est pas un calendrier** : l'Agent suit la frontière ZPD réelle de l'Apprenant.

## Arêtes cross-domaine notables

- *Analyser une SERP* (D2) `requiert` *Comprendre comment marche la recherche* (D1).
- *Rédiger un brief* (D3) `requiert` *Identifier l'intention* (D2) et `applique` *Information gain* (D3).
- *Auditer le maillage interne* (D4) `amplifie` *Topic clusters* (D3).
- *Configurer la canonisation* (D4) `prévient` la cannibalisation, qui naît du *Keyword mapping* (D2).
- *Optimiser pour l'IA* (D8) `requiert` *Information gain* (D3) et *Structured data* (D4).
- *Lire un export GSC* (D6) alimente *Analyse de chute de positions* (D9).
- Toute Tâche peut `utilise` **Claude Code** (domaine phare) comme environnement — voir [../claude-code-crosscutting.md](../claude-code-crosscutting.md).

## Note

La substance didactique de chaque **Principe** vit désormais dans la **base de connaissance en graphe** [../topics/](../topics/) (schéma : [../knowledge-ontology.md](../knowledge-ontology.md)) — pas dans une note plate. Tant qu'un nœud n'est pas étayé, l'Agent enseigne depuis l'entrée de la carte + les ressources, et peut le sourcer via `deep-research`. Cette carte markdown reste la **source d'édition** du curriculum ; elle est projetée dans le graphe de l'archipel ([../topics/](../topics/)) à la génération.
