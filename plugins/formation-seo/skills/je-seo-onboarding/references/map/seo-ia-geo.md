# Domaine 8 — SEO pour l'IA (GEO / AEO / LLMO)

Être trouvé, compris et **cité** par les moteurs génératifs et les réponses IA (AI Overviews, ChatGPT, Perplexity). Une extension du fil conducteur : améliorer le Web pour un nouveau type de lecteur — la machine qui résume.

## Principes

### Principe : Être citable, pas seulement classé
- **améliore** : Découvrabilité, Fiabilité
- **amplifie** : [[information-gain]]
- **pourquoi** : un moteur génératif synthétise plusieurs sources et cite les plus fiables et les plus distinctives. Ce qui n'apporte rien de neuf est absorbé sans attribution. La citation se mérite par l'apport — exactement comme l'information gain.
- **note** : topics/etre-citable.md
- **ressource** : https://learningseo.io/

### Principe : La clarté extractible
- **améliore** : Accessibilité, Utilité
- **amplifie** : [[on-page-structurer-pour-l-humain-et-la-machine]]
- **pourquoi** : une réponse directe, une structure nette et des faits autoporteurs se laissent extraire et citer. L'écriture noyée se fait ignorer par le résumé. Être clair pour la machine, c'est aussi être clair pour l'humain pressé.
- **note** : topics/clarte-extractible.md
- **ressource** : https://developers.google.com/search/docs/appearance/ai-features

### Principe : La confiance reste le socle
- **améliore** : Fiabilité
- **amplifie** : [[eeat-prouver-qu-on-sait]]
- **pourquoi** : les systèmes IA privilégient des sources fiables pour limiter leurs propres erreurs. EEAT, exactitude et sources nommées comptent encore plus quand une machine décide qui citer. Le fond ne change pas : on bâtit un Web digne de confiance.
- **note** : topics/confiance-socle-ia.md
- **ressource** : https://developers.google.com/search/docs/fundamentals/creating-helpful-content

### Principe : Gérer les crawlers et l'opt-out IA
- **améliore** : Fiabilité, Découvrabilité
- **amplifie** : [[etre-citable]]
- **pourquoi** : robots.txt, Google-Extended, les bots d'OpenAI / Anthropic / Perplexity et les contrôles de snippet (nosnippet, data-nosnippet, max-snippet) décident si un contenu nourrit l'entraînement, est récupéré en direct, ou cité. Choisir, c'est arbitrer entre protéger son contenu et rester citable — un opt-out d'entraînement n'est pas un opt-out de recherche, et chaque contrôle a un coût distinct sur le trafic.
- **note** : topics/gerer-crawlers-opt-out-ia.md
- **ressource** : https://developers.google.com/search/docs/appearance/ai-features

### Principe : Mesurer présence et citation dans l'IA
- **améliore** : Fiabilité
- **amplifie** : [[etre-citable]]
- **pourquoi** : dans un moteur génératif, la visibilité n'est pas un rang linéaire mais une chaîne — être récupéré, puis cité, puis générer du trafic. On mesure la citation et la part de voix (share of voice) avec des métriques d'impression propres aux moteurs IA, pas seulement la position. Ce qui n'est pas mesuré ne s'améliore pas.
- **note** : topics/mesurer-presence-citation-ia.md
- **ressource** : https://arxiv.org/abs/2311.09735

## Tâches

### Tâche : Évaluer la citabilité d'une page par l'IA
- **applique** : [[être-citable-pas-seulement-classé]], [[la-clarté-extractible]]
- **requiert** : [[information-gain]]
- **utilise** : moteurs IA (AI Overviews, Perplexity), navigateur
- **produit** : diagnostic de ce qui rend la page citable ou non + correctifs
- **critère** : nomme l'apport distinctif de la page et juge si une réponse directe est extractible.
- **runbook** : 1) poser la question cible à un moteur IA ; 2) voir qui est cité et pourquoi ; 3) comparer à la page ; 4) proposer des correctifs.

### Tâche : Structurer une page pour l'extraction
- **applique** : [[la-clarté-extractible]]
- **requiert** : Tâche *Optimiser les éléments on-page*
- **prévient** : l'enfouissement de la réponse sous du remplissage
- **utilise** : éditeur du CMS, données structurées
- **produit** : page avec réponse directe en tête, sections autoporteuses, FAQ balisée
- **critère** : la réponse principale est extractible en 1-2 phrases sans contexte alentour.
- **runbook** : 1) répondre d'abord ; 2) découper en blocs autoporteurs ; 3) baliser ; 4) tester l'extraction.
