# Glossaire SEO — vocabulaire de domaine

Vocabulaire **autoritaire** du skill, en cadrage web ouvert. Une fois un terme défini ici, l'Agent l'emploie de façon cohérente dans toutes les leçons. *(Les termes du dispositif de formation — acteurs et ontologie de compétences — sont rappelés en première section ci-dessous ; le schéma formel des compétences vit dans [ontology.md](ontology.md).)*

## Dispositif de formation

Rôles et ontologie de compétences. Schéma formel des classes/relations : [ontology.md](ontology.md) — on en rappelle ici l'essentiel pour que le glossaire soit autoporteur.

### Acteurs

- **Consultant** — Jérôme, le *teacher* qui possède la formation ; présent en asynchrone. _Éviter_ : formateur, prof, coach.
- **Apprenant** — l'employé d'une **Agence** cliente qui apprend le SEO. _Éviter_ : stagiaire, étudiant, élève, recrue.
- **Agence** — l'agence de marketing web qui emploie l'**Apprenant** ; le client du **Consultant**. _Éviter_ : client (réservé aux clients de l'agence), entreprise.
- **Agent** — Claude Code, aide pédagogique de première ligne qui supplée le **Consultant** absent. Dans les leçons et à l'oral, on le **nomme « Claude »** (préférence du Consultant) — pas « ton tuteur ». _Éviter_ comme nom de surface adressé à l'Apprenant : tuteur, IA, bot, assistant, l'outil. (« Tuteur de première ligne » reste correct pour *décrire son rôle* en interne, mais ne sert pas de nom.)

### Ontologie de compétences

- **Domaine** — aire thématique regroupant des Principes et des Tâches.
- **Principe** — un concept à comprendre (le *pourquoi*) ; porte toujours ≥1 relation `améliore`.
- **Tâche** — une action exécutable produisant un Livrable (le *quoi / comment*).
- **Facette-du-Web** — dimension par laquelle le Web s'améliore (utilité, vitesse, fiabilité, accessibilité, découvrabilité) — la cible de l'étoile polaire.
- **Nœud acquis** — un Principe/Tâche que **l'Apprenant a déclaré avoir compris** (à son rythme, sans examen ni preuve exigée) ; un learning-record le consigne.
- **Frontière ZPD** — les nœuds non-acquis dont tous les prérequis `requiert` sont déjà acquis : ce que l'Agent peut **suggérer** d'enseigner ensuite.

## Fondations

- **Crawl** — exploration des pages par un robot de moteur de recherche, en suivant les liens.
- **Index** — base de données des pages que le moteur a comprises et jugées stockables.
- **Classement (ranking)** — ordre dans lequel les pages indexées sont présentées pour une requête.
- **SERP** — *Search Engine Results Page* : la page de résultats d'une requête.
- **Intention de recherche** — le besoin réel derrière une requête (informationnel, commercial, transactionnel, navigationnel).
- **Trois piliers** — technique (accessible), contenu (utile), autorité (digne de confiance).

## Recherche de mots-clés

- **Mot-clé / requête** — ce qu'un utilisateur tape ; une requête est une instance, un mot-clé une cible.
- **Volume de recherche** — nombre approximatif de requêtes sur une période ; un ordre de grandeur, pas une vérité.
- **Keyword mapping** — attribution d'une intention/requête cible à une page unique.
- **Cannibalisation** — deux pages d'un même site se disputent la même intention, s'affaiblissant mutuellement.
- **Topic cluster** — un pilier thématique entouré de pages liées couvrant le sujet.
- **PAA** — *People Also Ask* : questions associées affichées dans la SERP.

## Contenu

- **Information gain** — apport d'information neuve qu'une page ajoute au-delà du consensus existant.
- **Consensus (contenu cosmétique)** — reformulation de ce que toutes les sources disent déjà, sans apport.
- **EEAT** — *Experience, Expertise, Authoritativeness, Trust* : signaux de qualité d'un contenu et de son auteur.
- **On-page** — éléments optimisables sur la page elle-même (title, meta description, Hn, URL, alt).
- **Title / meta description** — titre et résumé d'une page, souvent affichés dans la SERP.

## Technique

- **Crawlabilité** — capacité d'un robot à atteindre une page.
- **Indexabilité** — capacité et autorisation d'une page à entrer dans l'index.
- **robots.txt** — fichier indiquant aux robots ce qu'ils peuvent ou non explorer.
- **Sitemap XML** — liste d'URL fournie au moteur pour faciliter la découverte.
- **Canonical** — balise désignant la version de référence d'un contenu présent à plusieurs URL.
- **noindex** — directive demandant de ne pas indexer une page.
- **Core Web Vitals (LCP, INP, CLS)** — métriques d'expérience de page : chargement, réactivité, stabilité visuelle.
- **Données structurées / Schema.org** — balisage explicitant le sens d'une page pour les machines (souvent JSON-LD).
- **Maillage interne** — liens entre pages d'un même site.

## Autorité

- **Backlink** — lien entrant depuis un autre site.
- **Domaine référent** — site distinct qui pointe vers le nôtre.
- **Texte d'ancre** — texte cliquable d'un lien.
- **Link gap** — sources qui lient les concurrents mais pas nous.
- **Schéma de liens** — pratiques de liens artificiels contraires aux règles des moteurs.

## Mesure

- **Impressions / clics / CTR** — affichages dans la SERP, clics obtenus, ratio clics/impressions.
- **Position moyenne** — rang moyen d'une page/requête sur une période.
- **GSC** — *Google Search Console* : données de performance et d'indexation côté moteur.
- **GA4** — *Google Analytics 4* : analyse du comportement des visiteurs sur le site.
- **Vanity metric** — chiffre flatteur sans lien clair avec l'objectif.

## SEO pour l'IA

- **GEO / AEO / LLMO** — optimisation pour les moteurs génératifs, les réponses directes et les grands modèles de langage.
- **AI Overview** — réponse synthétisée par IA affichée en tête de certaines SERP.
- **Citabilité** — probabilité qu'une réponse IA cite une page comme source.
- **Clarté extractible** — qualité d'un contenu à fournir une réponse directe, autoporteuse, facile à extraire.

## Scénarios & échelle

- **Migration** — changement de domaine, d'URL, de protocole ou de CMS.
- **Redirection 301** — redirection permanente transférant l'équité d'une URL vers une autre.
- **Core update** — mise à jour majeure de l'algorithme réévaluant la qualité globale.
- **RegEx** — expression régulière : motif de filtrage de texte/URL à l'échelle.
- **hreflang** — annotation indiquant la langue et la région cibles d'une page.
- **NAP** — *Name, Address, Phone* : cohérence des coordonnées d'un établissement local.
