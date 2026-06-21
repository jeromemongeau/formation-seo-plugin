# Ontologie de compétences SEO — schéma (TBox)

Le squelette formel de la carte de compétences : le vocabulaire **curriculum**. Il vit dans **le même graphe** que la base de connaissance ([knowledge-ontology.md](knowledge-ontology.md)) — une seule ABox, deux TBox. La carte ([map/index.md](map/index.md)) en est la source d'édition en markdown, projetée dans le graphe ([topics/graph.json](topics/)) à la génération de l'archipel.

## Graphe unifié — ce que le curriculum partage avec la base

`Principe` et `Sujet` sont des **nœuds partagés**, possédés par la base de connaissance. Le curriculum **ne les recopie pas** : il sélectionne un Principe en lui **ajoutant le label `:Competence`** puis pose dessus ses arêtes pédagogiques (`requiert`, `améliore`…) et son `appartientÀ` vers un Domaine. C'est le sens de **`s'appuieSur` = identité** : pas un pont vers un nœud jumeau, mais le même nœud qui gagne un rôle. Le pont réel `S_APPUIE_SUR` ne sert que lorsqu'un nœud curriculum (Domaine, Tâche) pointe vers un nœud de base **non-Principe** (ex. une Tâche → un `Cas-vécu`).

| Élément | Appartenance | Labels |
|---|---|---|
| `Domaine`, `Tâche` | curriculum seul | `:Domaine`, `:Tache` |
| `Facette-du-Web` | curriculum seul (nœuds) | `:Facette` |
| `Principe`, `Sujet` | *partagés* avec la base | `:Savoir:Principe:Competence`, `:Sujet` |

Conventions du graphe (labels `PascalCase` sans accent, relations `UPPER_SNAKE`, `id` préfixé) : voir [knowledge-ontology.md](knowledge-ontology.md). Mapping des relations ci-dessous : `appartientÀ`→`APPARTIENT_A`, `applique`→`APPLIQUE`, `requiert`→`REQUIERT`, `amplifie`→`AMPLIFIE`, `prévient`→`PREVIENT`, `améliore`→`AMELIORE`, `utilise`→`UTILISE`, `produit`→`PRODUIT`.

## Classes

| Classe | Définition | Le… |
|---|---|---|
| **Domaine** | Aire thématique regroupant des Principes et des Tâches. | — |
| **Principe** | Un concept à comprendre. Porte toujours ≥1 relation `améliore`. | *pourquoi* |
| **Tâche** | Une action exécutable produisant un Livrable. | *quoi / comment* |

Les **attributs** (pas des classes) : `Critère` (de réussite), `Ressource`. (`Outil`, `Livrable` et `Risque` ont été **promus en nœuds** réutilisables, pour être cités par plusieurs Tâches : `:Outil` (`to:`) en couche *Outillage* partagée de [knowledge-ontology.md](knowledge-ontology.md) ; `:Livrable` (`li:`) et `:Risque` (`ri:`) côté curriculum. `Facette-du-Web` est le nœud `:Facette`.)

## Relations (vocabulaire contrôlé — synonymes interdits)

| Relation | Source → Cible | Sens |
|---|---|---|
| `appartientÀ` | Principe/Tâche → Domaine | rattachement thématique |
| `applique` | Tâche → Principe | la Tâche met en œuvre le Principe |
| `requiert` | Tâche → Tâche/Principe | prérequis à maîtriser avant |
| `amplifie` | Principe → Principe | synergie (≠ dépendance) |
| `prévient` | Tâche → Risque | la Tâche évite un problème (nœud `:Risque`) |
| `améliore` | Principe → Facette-du-Web | **fil conducteur** — ≥1 par Principe |
| `utilise` | Tâche → Outil/Méthode | mobilise un instrument/technique (nœud `:Outillage`, **partagé** avec la base) |
| `produit` | Tâche → Livrable | sortie concrète (nœud `:Livrable`) |

**Règles d'intégrité :**
- Tout `Principe` a **au moins une** arête `améliore`.
- On n'emploie que ces 8 relations ; pas de synonyme (toujours `requiert`, jamais « dépend de »).
- `amplifie` ≠ `requiert` : l'amplification est une synergie, pas un prérequis bloquant.

## Facettes-du-Web (cibles de `améliore`)

Vocabulaire fermé pour le fil conducteur — cinq nœuds `:Facette` (préfixe `fa:`) :
- **Utilité** (`fa:utilite`) — la page répond mieux au besoin réel de l'utilisateur.
- **Vitesse** (`fa:vitesse`) — l'expérience est plus rapide.
- **Fiabilité** (`fa:fiabilite`) — l'information est exacte, à jour, digne de confiance (EEAT).
- **Accessibilité** (`fa:accessibilite`) — plus de gens, plus d'agents (humains et IA), peuvent accéder et comprendre.
- **Découvrabilité** (`fa:decouvrabilite`) — le bon contenu est trouvable par ceux qui en ont besoin.

## Maîtrise & progression (rappel)

- **Nœud acquis** = un Principe/Tâche que **l'Apprenant a déclaré avoir compris** (à son rythme, sans examen) ; un learning-record le consigne. Pas de niveau.
- **Frontière ZPD** = nœuds non-acquis dont toutes les arêtes `requiert` pointent vers des nœuds acquis. L'Agent **suggère** d'enseigner à la frontière ; l'Apprenant garde la main sur le tempo.

## Format d'instanciation (dans les fichiers de `map/`)

Un **Principe** :
```md
### Principe : {nom}
- **id** : kn:{slug}   ← nœud partagé avec la base ([knowledge-ontology.md](knowledge-ontology.md))
- **améliore** : {Facette}, {Facette}
- **amplifie** : [[autre-principe]]
- **pourquoi** : {1-2 phrases — le fondement}
- **ressource** : {lien web ouvert}

> La substance didactique d'un Principe n'est plus une note `topics/{slug}.md` unique : c'est son **voisinage dans le graphe** (Mécanisme, Stratégie, Preuves, FAQ qui lui sont reliés). Le champ `note:` de la Phase 2 est supplanté par cette connectivité.
```

Une **Tâche** :
```md
### Tâche : {verbe + objet}
- **applique** : [[principe]], [[principe]]
- **requiert** : [[tâche-ou-principe]]
- **prévient** : [[risque]] (nœud `:Risque`)
- **utilise** : [[outil]] (nœud `:Outil` partagé) ou [[méthode]]
- **produit** : [[livrable]] (nœud `:Livrable`)
- **critère** : {comment juger que c'est bien fait}
- **runbook** : {étapes courtes, inline}
```

Les liens `[[…]]` sont des renvois logiques entre nœuds ; en navigation réelle, utiliser des liens markdown relatifs vers le fichier de domaine concerné.
