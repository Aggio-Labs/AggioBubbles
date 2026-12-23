# Bandolo

*[English](README.md)*

**Bandolo - Organigramme à bulles** : le programme architectural d'un bâtiment dessiné en organigramme à bulles. Chaque pièce est une bulle (superficie, zone, exigences), chaque paire de pièces un lien (obligatoire, souhaité, indirect, à éviter). L'outil en tire un plan schématique de chaque étage sur son terrain, sans IA, et un rapport (PDF ou Markdown) à donner à une IA qui dessine le plan technique et le modèle 3D.

Le nom : le *bandolo*, en italien, est le bout du fil par où l'on commence à dérouler l'écheveau. Avec Ordito (la chaîne, la structure) et Trama (la trame), Bandolo est la porte d'entrée : l'idée qui fait naître le tissu. Il s'appelait AggioBubbles jusqu'au 2026-12-19.

Il est indépendant d'AggioAssistant : AggioAssistant n'a qu'un bouton qui ouvre l'accueil (`index.html`), qui mène à l'éditeur (`app.html`).

**État : prototype.** Il s'ouvre à <https://bandolo.aggiolabs.app>, publié par GitHub Pages depuis `main`. Sur un ordinateur, ouvrir `index.html` (l'accueil) ou `app.html` (l'éditeur) dans un navigateur : rien à compiler, aucune dépendance, aucun serveur.

| Fichier | Contenu |
|---|---|
| `index.html` | La page d'accueil, l'entrée du site : présente l'outil (français ou anglais) et y mène : un nouveau projet (`app.html#new`), l'exemple (`app.html#example`) ou les projets gardés dans le navigateur ; *Fichier > Accueil* y revient |
| `app.html` | L'éditeur : projets, diagramme, plan, matrice d'adjacence, superficies, fiches-locaux, rapport, import et export JSON |
| `app-menu.css` | L'apparence du menu de la barre qui mène aux autres applications, copiée de `assets/web` de `Aggio-Labs/.github`, comme son HTML dans les deux pages |
| `fonts/` | Space Grotesk, la police d'Aggio Labs, et sa licence |
| `favicon.svg`, `favicon.ico`, `icons/` | L'icône de Bandolo (onglets, favoris, écran d'accueil d'un téléphone) : son logo, aussi intégré aux deux pages ; les autres sont tirées de `favicon.svg` |
| `programme.schema.json` | Le format `aggioassistant.programme/1` (JSON Schema), unités SI |
| `exemple-maison.json` | Une maison exemple, aussi intégrée à l'éditeur |
| `CNAME` | Le domaine du site, lu par GitHub Pages ; son enregistrement DNS est un CNAME vers `aggio-labs.github.io` |
| `CLAUDE.md` | Les règles que suit le plan, fixées par le concepteur, mises à jour à chaque nouvelle règle |

Le détail de chaque fonction est dans le [README anglais](README.md).

En bref, deux réglages qui guident le plan :

- **Proportions visées** : chaque type de pièce a un rapport côté long / côté court à ne pas dépasser (chambre 1:1,5, séjour 1:1,6, cuisine et salle de bain 1:2, rangement 1:3, logement 1:2,5), modifiable dans *Plan > Configuration* (colonne *1:x max*) ou dans la fenêtre d'une pièce. Le plan évite les pièces en bande et liste celles qui dépassent nettement leur cible.
- **Catégorie du projet** (*Projet > Catégorie* : *Économique*, *Qualité/prix*, *Luxe*) : elle fixe la superficie habituelle de chaque type de pièce, signale celles du diagramme à plus de 30 % de cette valeur, ajuste les superficies en proportion quand elle change (annulable) et, en *Luxe*, relève les minimums du code de 15 %.

Historique : commencé dans `Aggio-Labs/AggioAssistant-Core` (`web/programme`, pull request #7), déplacé ici avec son historique le 2026-12-07.

## Crédits

| Quoi | Par | À quoi ça sert |
|---|---|---|
| [Space Grotesk](https://github.com/floriankarsten/space-grotesk) | Florian Karsten, SIL Open Font License 1.1 (`fonts/OFL.txt`) | La police des pages |
| [GitHub Pages](https://docs.github.com/fr/pages) | GitHub | Héberge le site |

Bandolo n'est pas affilié à ces projets ou entreprises ; leurs noms et marques appartiennent à leurs propriétaires.
