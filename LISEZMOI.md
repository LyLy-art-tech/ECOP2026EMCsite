# ECO.P — site de l'exposé EMC

Site statique (HTML, CSS, JavaScript), sans installation. Contenu fictif.

## Structure
- `index.html` : toutes les pages (Accueil, Sorties, L'asso, Bénévoles, Nous soutenir, Contact)
- `css/style.css` : la mise en forme
- `js/data.js` : les textes faciles à modifier (sorties, activités, chiffres, budget)
- `js/map-data.js` : la carte (fichier généré, ne pas modifier)
- `js/app.js` : le fonctionnement (calendrier, formulaires, carte)
- `images/`, `fonts/` : images et polices

## Modifier un texte
- Sorties, activités, chiffres d'impact, budget : `js/data.js` (utiliser « » plutôt que " dans les textes).
- Tout le reste : `index.html`, chercher la phrase avec Ctrl + F.

## Mettre en ligne sur GitHub Pages
1. Sur le dépôt : Add file → Upload files.
2. Glisser-déposer le CONTENU de ce dossier (index.html, LISEZMOI.md et les dossiers css, js, images, fonts), pas le dossier lui-même.
3. Commit changes.
4. Settings → Pages : Deploy from a branch, branche main, dossier / (root).
5. Attendre la coche verte dans Actions, puis recharger avec Ctrl + Shift + R.

Les inscriptions sont gardées 20 minutes dans le navigateur, puis effacées.

## Crédits
- Carte : IGN Admin Express (Licence Ouverte 2.0), Natural Earth (domaine public), relief NASA Blue Marble.
- Photos : Canva (canva.com). Logo : ECO.P.
- Polices : SIL Open Font License 1.1 (voir fonts/OFL-licence.txt).
