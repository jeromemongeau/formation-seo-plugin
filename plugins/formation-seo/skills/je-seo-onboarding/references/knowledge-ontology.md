# Ontologie de connaissance SEO — schéma (TBox)

Le schéma formel de la **base de connaissance SEO**. Avec [ontology.md](ontology.md) (le *curriculum*), il décrit **un seul graphe** : deux vocabulaires (deux TBox), une seule ABox — matérialisée dans [topics/graph.json](topics/graph.json), générée depuis les sources versionnées. Les nœuds partagés (`Principe`, `Sujet`) ne sont pas dupliqués — ils portent les deux rôles à la fois.

## Principe directeur

La **base de connaissance est le territoire** ; le **curriculum est un chemin de lecture** projeté dessus. La base peut donc dépasser les Principes enseignés : un sujet SEO peut exister ici sans être (encore) une compétence du curriculum. Plusieurs parcours pourraient un jour projeter la même base.

## Décisions d'architecture (le *pourquoi*, en bref)

| Décision | Raison |
|---|---|
| **Support : property graph** (sérialisé en `graph.json`, fichiers versionnés comme source de vérité) | un nœud peut porter plusieurs *labels* et plusieurs types de relations → le nœud à double rôle (savoir + compétence) est trivial ; aucune base de données requise. |
| **Un store, deux vocabulaires** | `requiert` (prérequis pédagogique, ZPD) et `étaye` (support épistémique, provenance) sont deux natures d'arête ; les fondre gonflerait et brouillerait le vocabulaire. |
| **`Principe` et `Sujet` sont des nœuds partagés** | sinon on duplique chaque principe entre les deux graphes et on passe sa vie à resynchroniser. Un seul nœud, possédé par la base. |
| **`s'appuieSur` = identité pour les Principes** | le curriculum ne recopie pas le Principe : il lui **ajoute** le label `:Competence` + des arêtes pédagogiques. Le pont `S_APPUIE_SUR` ne survit que vers les nœuds *non-Principe*. |

## Le graphe unifié — qui possède quoi

| Élément | Appartenance | Labels |
|---|---|---|
| **Sujet**, **Principe** | *partagés* (base ⨯ curriculum) | `:Sujet` / `:Savoir:Principe` (+`:Competence` si sélectionné) |
| Mécanisme, Stratégie, Définition, Mythe | base seule | `:Savoir:Mecanisme`, `:Savoir:Strategie`, … |
| Déclaration-Google, Citation-Expert, Étude, Brevet, Cas-vécu | base seule | `:Preuve:DeclarationGoogle`, … |
| FAQ, Exemple, Analogie | base seule | `:Pedagogie:FAQ`, … |
| **Outil**, **Méthode**, **Métrique** | base seule (couche *Outillage*) | `:Outillage:Outil`, `:Outillage:Methode`, `:Outillage:Metrique` |
| **Domaine**, **Tâche**, **Livrable**, **Risque** | curriculum seul → [ontology.md](ontology.md) | `:Domaine`, `:Tache`, `:Livrable`, `:Risque` |
| Facette-du-Web | curriculum seul → [ontology.md](ontology.md) | `:Facette` |

**Convention de nommage** : *labels* en `PascalCase` **sans accent** (`Mecanisme`, `Tache`, `CasVecu`) et *types de relations* en `UPPER_SNAKE` sans accent — identifiants stables et requêtables sans échappement. Le français vit dans les **propriétés** (`titre`, `corps`, `citation`), pas dans les labels.

## Labels — les classes du graphe de connaissance

**Couche Savoir** (label de couche `:Savoir` + label spécifique) — *ce qui est affirmé*

| Label | Définition |
|---|---|
| `Sujet` *(hub, pas `:Savoir`)* | Point d'entrée thématique (« Liens internes », « Crawl budget »). Peut, ou non, être aussi `:Competence`. |
| `Principe` | Règle durable et généralisable. |
| `Mecanisme` | Le *pourquoi causal* — comment la chose fonctionne. |
| `Strategie` | Approche actionnable, dépendante du contexte ; découle d'un Principe. |
| `Definition` | Énoncé qualité-glossaire. Cohérent avec [glossary.md](glossary.md). |
| `Mythe` | Croyance répandue mais fausse/périmée. Toujours réfutée par ≥1 Preuve. |

**Couche Preuve** (label de couche `:Preuve`) — *ce qui appuie l'affirmation*

| Label | Définition |
|---|---|
| `DeclarationGoogle` | Citation officielle (doc Search Central, porte-parole nommé). |
| `CitationExpert` | Opinion attribuée à un praticien nommé. |
| `Etude` | Résultat empirique : corrélation, test, expérience documentée. |
| `Brevet` | Brevet pertinent. |
| `CasVecu` | Expérience terrain documentée. C'est l'**Experience** au sens EEAT. |

Toute Preuve porte les **propriétés obligatoires** : `source_qui`, `source_quand`, `source_ou`, `source_url` (web ouvert), `tag` (voir §Tags). *(Propriétés plates par convention → `source` est aplatie en quatre champs.)*

**Couche Pédagogie** (label de couche `:Pedagogie`) — *comment l'enseigner*

| Label | Définition |
|---|---|
| `FAQ` | Question récurrente d'apprenant, attachée à un Savoir/Sujet. |
| `Exemple` | Illustration concrète (ou contre-exemple) d'un Savoir. |
| `Analogie` | Dispositif reliant un Savoir à un domaine familier. |

**Couche Outillage** (label de couche `:Outillage`) — *avec quoi on opère* (instruments, pas vérités)

| Label | Définition |
|---|---|
| `Outil` | Logiciel, service ou bibliothèque réutilisable (Screaming Frog, Ahrefs, GSC, Advertools, spaCy, Plotly). Nœud transversal, cité par plusieurs Savoirs/Méthodes/Tâches — *pas* un attribut jetable. |
| `Methode` | Technique analytique nommée, réutilisable et **agnostique de l'outil** (NER, analyse N-gram, clustering SERP, analyse de corrélation, extraction d'entités). Une `Methode` `UTILISE` un ou plusieurs `Outil`. Le **code** qui l'implémente reste hors base. |
| `Metrique` | Indicateur mesurable, avec unité et sens de lecture (Domain Rating, AI Search Visibility, response latency, total result count, word count). Calculée par un `Outil`, elle `MESURE` un objet (Savoir/Sujet/Facette). |

*Frontière de portée :* la couche Outillage tient la **pratique instrumentée** du SEO (quoi mobiliser, quoi mesurer, quelle technique). Elle s'arrête au **savoir-faire nommé** ; l'implémentation (Python, pandas, regex) n'entre pas — elle vit dans le `runbook` d'une `Tâche` du curriculum ou hors graphe.

## Tags épistémiques (vocabulaire fermé — propriété `tag`)

Porté par toute Preuve, par une `Metrique` dont la valeur encode un jugement (ex. Domain Rating = `opinion-expert`), et optionnellement par un Savoir contesté. Détermine *comment* l'Agent enseigne le nœud.

| `tag` | Sens | Posture d'enseignement |
|---|---|---|
| `officiel-google` | énoncé par Google | « Google dit X » |
| `consensus-etabli` | accepté largement | enseignable comme acquis |
| `opinion-expert` | avis attribué, non prouvé | « la communauté observe… » |
| `resultat-etude` | issu d'une donnée empirique | « une étude de Z montre… » |
| `experience-terrain` | observé en pratique | « sur le terrain, on voit… » |
| `controverse` | experts en désaccord | présenter le débat, pas une réponse |
| `mythe-refute` | faux ou périmé | « mythe courant V ; en réalité… » |

## Relationship types — graphe de connaissance

| Type | Source → Cible | Sens |
|---|---|---|
| `APPARTIENT_A` | tout nœud → Sujet | rattachement au hub thématique |
| `ETAYE` | Preuve → Savoir | la preuve appuie l'affirmation |
| `REFUTE` | Preuve/Savoir → Savoir/Mythe | contredit l'affirmation |
| `NUANCE` | Savoir/Preuve → Savoir | ajoute une condition (« sauf si… ») sans réfuter |
| `DERIVE_DE` | Strategie → Principe | la stratégie découle du principe |
| `ILLUSTRE` | Exemple → Savoir | rend concret |
| `REPOND_A` | FAQ → Savoir/Sujet | la question porte sur ce nœud |
| `UTILISE` | Savoir(Stratégie/Mécanisme)/Méthode/Tâche → Outil/Méthode | mobilise un instrument ou une technique (chaîne : Stratégie→Méthode→Outil) |
| `MESURE` | Métrique → Savoir/Sujet/Facette | la métrique quantifie l'objet |
| `PRODUIT` | Outil/Tâche → Métrique/Livrable | l'outil calcule la métrique (ou la tâche produit le livrable) |
| `PRESUPPOSE` | Savoir → Savoir | dépendance **fonctionnelle** : la cible est le fondement (« pas d'indexabilité sans crawlabilité ») — épistémique, **≠ `REQUIERT` pédagogique** |
| `S_APPUIE_SUR` | Domaine/Tâche (curriculum) → Savoir/Sujet non-Principe | **pont** curriculum → base |

Les types **purement pédagogiques** (`REQUIERT`, `APPLIQUE`, `AMELIORE`, `AMPLIFIE`, `PREVIENT`) vivent dans [ontology.md](ontology.md) et se posent sur les nœuds `:Competence`. `UTILISE` et `PRODUIT` sont désormais **partagés** : le curriculum les pose sur `:Tache`→Outil/Livrable, la base les pose sur Savoir/Méthode→Outil et Outil→Métrique. `PRESUPPOSE` (dépendance fonctionnelle entre Savoirs) ne doit jamais être confondu avec `REQUIERT` (ordre d'apprentissage, ZPD) : on peut enseigner un Savoir avant son présupposé, mais le présupposé doit être *vrai* pour que le Savoir tienne.

## Règles d'intégrité

1. **Ancrage** : tout nœud `:Savoir` et `:Pedagogie` a ≥1 `APPARTIENT_A` → `:Sujet`.
2. **Provenance** : toute `:Preuve` a `source_url` + `tag` non nuls. Pas de preuve anonyme.
3. **Mythe réfuté** : tout `:Mythe` est la cible d'au moins un `REFUTE`.
4. **Pas d'affirmation nue** : un `:Principe`/`:Mecanisme` enseigné comme acquis est la cible d'au moins un `ETAYE`. Sinon il est taggé `controverse` ou reste à sourcer.
5. **Débat explicite** : si un Savoir reçoit à la fois `ETAYE` et `REFUTE` de Preuves différentes, il est taggé `controverse` ; l'Agent enseigne le débat.
6. **Vocabulaire fermé** : seuls ces types ; pas de synonyme (toujours `ETAYE`, jamais `CONFIRME`/`PROUVE`).
7. **Cohérence glossaire** : tout `:Definition` s'accorde avec [glossary.md](glossary.md) ; en conflit, le glossaire est autoritaire.
8. **Anti-fuite** : toute `source_url` pointe vers le **web ouvert** uniquement (cf. règle anti-fuite du [SKILL.md](../SKILL.md)).
9. **Instrumentation ancrée** : toute `Methode` et `Metrique` a ≥1 `APPARTIENT_A` → `:Sujet`. (Un `Outil`, transversal, n'y est pas tenu — il s'ancre par les `UTILISE` qui le pointent.)
10. **Métrique interprétable** : toute `Metrique` porte `unite` + `sens` (p. ex. « plus haut = mieux ») et ≥1 `MESURE`. Pas d'indicateur sans sens de lecture.
11. **Dépendance acyclique** : le sous-graphe `PRESUPPOSE` est sans cycle (un fondement ne se présuppose pas lui-même).
12. **Outil web ouvert** : tout `Outil` porte `nom` ; toute `url` d'outil pointe vers le web ouvert (anti-fuite, cf. R8).

Ces règles ne sont pas des contraintes de schéma : elles s'**auditent** mécaniquement (voir §Audits) — au gate de chaque extraction (`validate_extraction.py`) puis globalement sur le graphe assemblé (`audit_graph.py`).

## Identité & contraintes

Tout nœud porte un `id` stable, unique, kebab-case, préfixé par type. C'est la couche d'adressage et la cible des arêtes.

| Préfixe | Couche / classe | Exemple |
|---|---|---|
| `sj:` | Sujet | `sj:liens-internes` |
| `kn:` | Savoir (Principe/Mécanisme/Stratégie/Définition/Mythe) | `kn:liens-internes-distribuent-pagerank` |
| `ev:` | Preuve | `ev:google-mueller-2021-internal-links` |
| `q:` | Pédagogie | `q:faut-il-noindex-les-tags` |
| `to:` `me:` `mt:` | Outil / Méthode / Métrique (couche Outillage) | `to:spacy`, `me:ner`, `mt:domain-rating` |
| `do:` `ta:` `fa:` `li:` `ri:` | Domaine / Tâche / Facette / Livrable / Risque (curriculum) | `do:technique`, `ta:auditer-maillage`, `fa:decouvrabilite`, `li:brief-de-contenu`, `ri:cannibalisation` |

Un `id` ne change jamais une fois publié (les arêtes en dépendent). Renommage = nouvel `id` + redirection logique.

**Contrainte d'unicité globale** : l'`id` est unique sur tout le graphe. Elle est garantie mécaniquement : `validate_extraction.py` rejette les collisions contre le référentiel des ids connus, et l'assemblage de `graph.json` fusionne par `id` (le curriculum gagne tout conflit).

## Instanciation (graph.json)

Le graphe est sérialisé en deux tableaux plats `nodes` / `edges` :

```json
{
 "nodes": [
  {"id": "kn:liens-internes-distribuent-pagerank", "labels": ["Savoir", "Principe"],
   "props": {"titre": "Les liens internes distribuent le PageRank",
             "corps": "Un lien interne transmet du signal de pertinence et d'autorité à la page cible…"}},
  {"id": "sj:liens-internes", "labels": ["Sujet"], "props": {"titre": "Liens internes"}},
  {"id": "ev:google-mueller-2021-internal-links", "labels": ["Preuve", "DeclarationGoogle"],
   "props": {"citation": "Internal linking… helps us understand the structure of a site.",
             "source_qui": "John Mueller (Google)", "source_quand": "2021",
             "source_ou": "Google Search Central — SEO office-hours",
             "source_url": "https://developers.google.com/search/…", "tag": "officiel-google"}},
  {"id": "mt:domain-rating", "labels": ["Outillage", "Metrique"],
   "props": {"titre": "Domain Rating (DR)", "unite": "0–100",
             "sens": "plus haut = plus d'autorité de lien", "tag": "opinion-expert"}}
 ],
 "edges": [
  {"source": "kn:liens-internes-distribuent-pagerank", "type": "APPARTIENT_A", "target": "sj:liens-internes"},
  {"source": "ev:google-mueller-2021-internal-links", "type": "ETAYE", "target": "kn:liens-internes-distribuent-pagerank"},
  {"source": "mt:domain-rating", "type": "MESURE", "target": "sj:liens-internes"},
  {"source": "kn:indexabilite", "type": "PRESUPPOSE", "target": "kn:crawlabilite"}
 ]
}
```

La **sélection curriculum** ne duplique rien : le Principe partagé porte simplement le label additionnel `Competence` plus ses arêtes pédagogiques (`AMELIORE`, `AMPLIFIE`…) issues de la carte. Le pont `S_APPUIE_SUR` ne survit que vers les nœuds *non-Principe*.

## Audits d'intégrité (vérifications, pas contraintes)

Deux implémentations mécaniques, côté authoring :

- **Au gate** (chaque fichier d'extraction) : `validate_extraction.py` — ids, vocabulaires fermés, typage des extrémités d'arêtes, R1/R3/R4/R8/R10/R11, citations verbatim contre le cache.
- **Globalement** (graphe assemblé complet) : `audit_graph.py` — la vue inter-topics que le gate ne voit pas.

| Audit | Vérifie (doit être vide) |
|---|---|
| R1/R9 | Savoir, Pédagogie, Méthode ou Métrique sans `APPARTIENT_A` → `Sujet` |
| R2 | Preuve sans `citation`/`source_qui`/`source_quand`/`source_ou`/`source_url`/`tag` |
| R3 | Mythe sans `REFUTE` entrant |
| R4 | Principe/Mécanisme sans `ETAYE` ni tag `controverse` *(liste = reste à sourcer ; se vide topic par topic)* |
| R8 | `source_url` hors web ouvert |
| R10 | Métrique sans `unite`, `sens` ou arête `MESURE` |
| R11 | cycle dans le sous-graphe `PRESUPPOSE` |
| pendantes / typage | arête vers un id inexistant ; extrémités hors des labels admis (§Relations) |

## Rapport aux autres référentiels

- [ontology.md](ontology.md) — l'autre TBox du **même graphe** (Domaine/Tâche/Facette + relations ZPD). Nœuds partagés : `Principe`, `Sujet`. Pont : `S_APPUIE_SUR`.
- [glossary.md](glossary.md) — autoritaire sur les `:Definition`.
