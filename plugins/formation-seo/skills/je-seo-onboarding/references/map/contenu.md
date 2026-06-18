# Domaine 3 — Contenu

Répondre à la demande mieux que quiconque. Contient le nœud **information gain & consensus**.

## Principes

### Principe : Information gain — apporter ce que personne d'autre n'apporte
- **améliore** : Utilité, Fiabilité
- **amplifie** : [[eeat-prouver-qu-on-sait]]
- **pourquoi** : une page qui ne fait que répéter le consensus n'ajoute rien au Web ; elle est absorbée par la synthèse IA sans attribution et démotée par les systèmes de qualité. Apporter du neuf (donnée originale, expérience vécue, cadre inédit, source primaire) est *littéralement* améliorer le Web — et la raison d'être d'une citation.
- **note** : topics/information-gain.md
- **ressource** : https://developers.google.com/search/docs/fundamentals/creating-helpful-content

### Principe : Le piège du consensus
- **améliore** : Utilité
- **amplifie** : [[information-gain]]
- **pourquoi** : reformuler ce que tout le monde dit (« cosmétique ») a une distance d'embedding nulle vs les concurrents — zéro citation. Test : si un concurrent avec le même accès documentaire, ou un LLM, peut produire le même paragraphe, c'est du consensus. Le reconnaître évite de polluer le Web de redites.
- **note** : topics/piege-du-consensus.md
- **ressource** : https://learningseo.io/

### Principe : EEAT — prouver qu'on sait
- **améliore** : Fiabilité
- **amplifie** : [[information-gain]]
- **pourquoi** : Experience, Expertise, Authoritativeness, Trust. Le contenu qui dit les bonnes choses mais ne plante aucun marqueur d'expérience, de méthode ou de source nommée lit comme anonyme et se fait downgrader. Prouver l'auteur rend l'info fiable.
- **note** : topics/eeat.md
- **ressource** : https://developers.google.com/search/docs/fundamentals/creating-helpful-content

### Principe : On-page — structurer pour l'humain et la machine
- **améliore** : Accessibilité, Découvrabilité
- **pourquoi** : title, meta description, hiérarchie Hn, URL, texte alt servent à la fois la compréhension humaine et l'extraction machine. Une bonne structure rend la page lisible par tous, y compris les agents IA.
- **note** : topics/on-page.md
- **ressource** : https://developers.google.com/search/docs/appearance

## Tâches

### Tâche : Rédiger un brief de contenu
- **applique** : [[information-gain]], [[le-piège-du-consensus]], [[eeat-prouver-qu-on-sait]]
- **requiert** : Tâche *Identifier l'intention d'une requête* (D2)
- **prévient** : la production de contenu cosmétique sans apport
- **utilise** : gabarit doc, feuille de calcul
- **produit** : un brief (intention, angle, plan Hn, engagements d'information gain, plan de sourçage, auteur)
- **critère** : le brief nomme explicitement *ce que la page apporte que rien d'autre n'apporte*.
- **runbook** : 1) résumer le consensus à couvrir ; 2) choisir l'apport genuine ; 3) packager pour citation ; 4) planifier les marqueurs EEAT.

### Tâche : Optimiser les éléments on-page
- **applique** : [[on-page-structurer-pour-l-humain-et-la-machine]]
- **requiert** : [[crawl-index-classement]]
- **utilise** : éditeur du CMS, navigateur
- **produit** : title/meta/Hn/URL/alt optimisés
- **critère** : chaque élément reflète l'intention de la page et reste lisible par un humain.
- **runbook** : 1) un H1 unique ; 2) title orienté intention ; 3) hiérarchie Hn logique ; 4) alt descriptifs.

### Tâche : Auditer une page pour l'information gain
- **applique** : [[information-gain]], [[le-piège-du-consensus]]
- **requiert** : Tâche *Rédiger un brief de contenu*
- **prévient** : la publication de redites
- **utilise** : navigateur, comparaison du top SERP
- **produit** : liste des passages cosmétiques + propositions d'apport genuine
- **critère** : chaque section est jugée genuine vs cosmétique avec justification.
- **runbook** : 1) lire la page ; 2) test « un concurrent/LLM produirait-il ça ? » ; 3) marquer cosmétique ; 4) proposer du neuf.
