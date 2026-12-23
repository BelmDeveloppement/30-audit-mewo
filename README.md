# 30 - Audit de sécurité et amélioration continue, PowerPoint MEWO

Jeu couplé aux trois PowerPoint « Audit de sécurité et amélioration continue » (cours FM03, RNCP39611 BC03, 3 jours : 03/02, 10/02 et 17/02/2027).

Le moteur commun est relié par sous-module Git (dossier `moteur/`). Ce dépôt ne contient que le contenu propre du jeu : questions, banque, numéro, titre et configuration.

- `index.html` : accueil des étudiants. `livrables-30.html` (avec `app-30.js` et `style-30.css`) : écrans JOUEUR et TDC. `projection.html` : écran PROJECTION (pseudos seulement). `enseignant.html` : entrée de la tour, avec le lien du document enseignant confidentiel.
- `questions-30.js` : énoncés, propositions et étiquettes de page des trois supports (Jour 1, Jour 2, Jour 3), sans aucune clé. À régénérer si les PowerPoint changent.
- `corriges-30.js` : clés et corrections détaillées, chiffrées avec le code de la tour. `cles-tour.js` : clé publique de la tour et clé privée chiffrée. Le code n'est jamais dans ce dépôt.

© 2026 SAS BELM DEVELOPPEMENT. Tous droits réservés.
