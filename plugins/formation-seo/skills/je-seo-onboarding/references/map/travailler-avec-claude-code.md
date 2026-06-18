# Domaine phare — Travailler en SEO avec Claude Code

**Entrée recommandée.** On apprend son outil avant son métier. Claude Code est l'environnement de travail de l'Apprenant ; ce domaine enseigne la **méta-collaboration** avec l'Agent (layer 1). Les **workflows SEO concrets** (layer 2) sont décrits dans [../claude-code-crosscutting.md](../claude-code-crosscutting.md) et réutilisés par les Tâches des autres domaines.

> Périmètre : **Claude Code public et générique seulement**. On n'enseigne jamais d'outil/skill privé.

## Principes

### Principe : L'agent est un collaborateur, pas un oracle
- **améliore** : Fiabilité
- **amplifie** : [[vérifier-avant-de-faire-confiance]]
- **pourquoi** : Claude Code amplifie un bon jugement et amplifie aussi les mauvaises hypothèses. Le résultat dépend du contexte que tu fournis et de ta vérification. Traiter l'agent comme un oracle infaillible produit du contenu non fiable — l'inverse d'améliorer le Web.
- **note** : topics/agent-collaborateur.md
- **ressource** : https://docs.claude.com/en/docs/claude-code/overview

### Principe : Vérifier avant de faire confiance (anti-hallucination)
- **améliore** : Fiabilité, Utilité
- **amplifie** : [[le-contexte-fait-la-qualité]]
- **pourquoi** : un LLM peut produire une donnée, une citation ou un chiffre inventés avec assurance. En SEO, publier une affirmation non vérifiée nuit à l'utilisateur et au site. La discipline de vérification (recouper avec une source web ouverte) est le cœur d'un travail honnête.
- **note** : topics/verifier-avant-confiance.md
- **ressource** : https://developers.google.com/search/docs/fundamentals/creating-helpful-content

### Principe : Le contexte fait la qualité
- **améliore** : Utilité
- **pourquoi** : la qualité d'une sortie suit la qualité du prompt et du contexte fournis (objectif, audience, contraintes, exemples). Un prompt vague donne du générique ; du générique ne gagne ni rangs ni citations.
- **note** : topics/contexte-qualite-prompt.md
- **ressource** : https://docs.claude.com/en/docs/claude-code/overview

### Principe : Des outils agentiques publics élargissent le champ du faisable en SEO
- **améliore** : Utilité
- **pourquoi** : au-delà de Claude Code, des outils publics — agents de codage, fournisseurs de données via API ou MCP (ex. DataForSEO) — rendent faisables des analyses SEO autrefois hors de portée d'un solo. Connaître ce paysage, c'est savoir ce qu'on peut tenter. On ne nomme que des outils accessibles, jamais d'outil privé.
- **note** : topics/outils-agentiques-pour-seo.md
- **ressource** : https://dataforseo.com/

### Principe : L'agent se prolonge — skills, MCP, API — et tu peux bâtir les tiens
- **améliore** : Utilité
- **pourquoi** : un agent IA n'est pas figé. Des skills (commandes réutilisables), des serveurs MCP (connexion à des données et outils) et des APIs étendent ce qu'il sait faire. Le SEO qui comprend ces mécanismes assemble l'outillage existant — puis bâtit le sien plutôt que de dépendre d'un outil fermé.
- **note** : topics/etendre-agent-skills-mcp-api.md
- **ressource** : https://docs.claude.com/en/docs/claude-code/mcp

### Principe : L'IA aide sur des tâches SEO précises : exiger la preuve, se méfier de la promesse
- **améliore** : Fiabilité, Utilité
- **amplifie** : [[vérifier-avant-de-faire-confiance]]
- **pourquoi** : des cas d'usage documentés montrent où l'IA apporte vraiment en SEO — audit technique, lecture de données, idéation, automatisation. Mais beaucoup de promesses restent invérifiables : on distingue le démontré (étude, cas vécu) du discours promotionnel d'un vendeur d'outil.
- **note** : topics/cas-usage-ia-seo.md
- **ressource** : https://developers.google.com/search/docs/fundamentals/creating-helpful-content

## Tâches

### Tâche : Faire une recherche web/SERP avec Claude Code
- **applique** : [[le-contexte-fait-la-qualité]], [[vérifier-avant-de-faire-confiance]]
- **requiert** : [[l-agent-est-un-collaborateur]]
- **utilise** : Claude Code (recherche web), navigateur
- **produit** : une synthèse sourcée d'un sujet ou d'une SERP
- **critère** : chaque affirmation porte un lien vérifiable ; aucune donnée non sourcée.
- **runbook** : 1) cadrer la question + le contexte ; 2) lancer la recherche ; 3) recouper ≥2 sources ; 4) citer les liens ; 5) signaler ce qui reste incertain.

### Tâche : Faire lire un export de données par Claude Code (GSC/GA4/CSV de crawl)
- **applique** : [[le-contexte-fait-la-qualité]]
- **requiert** : [[l-agent-est-un-collaborateur]]
- **utilise** : Claude Code (lecture de fichiers), exports CSV/Excel
- **produit** : une lecture structurée + hypothèses à vérifier
- **critère** : les chiffres cités correspondent au fichier (pas d'invention) ; les hypothèses sont marquées comme telles.
- **runbook** : 1) fournir le fichier + son contexte (période, périmètre) ; 2) demander une lecture, pas une conclusion ; 3) vérifier 2-3 chiffres à la main ; 4) creuser.

### Tâche : Faire rédiger ou auditer du contenu avec Claude Code
- **applique** : [[vérifier-avant-de-faire-confiance]], [[le-contexte-fait-la-qualité]]
- **requiert** : [[l-agent-est-un-collaborateur]]
- **prévient** : la publication de « slop » (contenu générique non vérifié)
- **utilise** : Claude Code
- **produit** : un brouillon/audit, jamais publié sans relecture humaine
- **critère** : l'humain valide les faits et l'angle avant publication ; le contenu apporte quelque chose (cf. information gain, D3).
- **runbook** : 1) fournir brief + sources réelles ; 2) générer ; 3) vérifier faits & citations ; 4) juger l'apport vs le consensus ; 5) éditer.

## Note pédagogique pour l'Agent

Ce domaine se prête à l'apprentissage **par démonstration** : montre la bonne pratique en temps réel (cadrer, vérifier, citer) pendant que tu aides l'Apprenant. Un jugement « dois-je publier ceci ? » est un cas à **valider avec le consultant**.
