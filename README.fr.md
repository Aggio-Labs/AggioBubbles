# AggioBubbles

*[English](README.md)*

**Aggio Labs - Organigramme à bulles** : le programme architectural d'un bâtiment dessiné en organigramme à bulles. Chaque pièce est une bulle (superficie, zone, exigences), chaque paire de pièces un lien (obligatoire, souhaité, indirect, à éviter). L'outil en tire un plan schématique de chaque étage sur son terrain, sans IA, et un rapport (PDF ou Markdown) à donner à une IA qui dessine le plan technique et le modèle 3D.

Il est indépendant d'AggioAssistant : AggioAssistant n'a qu'un bouton qui ouvre l'éditeur (`app.html`) ; dans un hôte WebView2, l'accueil mène directement à l'éditeur.

**État : prototype.** Ouvrir `index.html` (l'accueil) ou `app.html` (l'éditeur) dans un navigateur : rien à compiler, aucune dépendance, aucun serveur.

| Fichier | Contenu |
|---|---|
| `index.html` | La page d'accueil, l'entrée du site : présente l'outil (français ou anglais) et y mène : un nouveau projet (`app.html#new`), l'exemple (`app.html#example`) ou les projets gardés dans le navigateur ; *Fichier > Accueil* y revient |
| `app.html` | L'éditeur : projets, diagramme, plan, matrice d'adjacence, superficies, fiches-locaux, rapport, import et export JSON |
| `programme.schema.json` | Le format `aggioassistant.programme/1` (JSON Schema), unités SI |
| `exemple-maison.json` | Une maison exemple, aussi intégrée à l'éditeur |
| `CLAUDE.md` | Les règles que suit le plan, fixées par le concepteur, mises à jour à chaque nouvelle règle |

Le détail de chaque fonction est dans le [README anglais](README.md).

Historique : commencé dans `Aggio-Labs/AggioAssistant-Core` (`web/programme`, pull request #7), déplacé ici avec son historique le 2026-12-07.
