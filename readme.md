# Galerie Produits - HTML5 + Tailwind CSS

Ce projet contient une page web unique `index.html` qui affiche une galerie de 3 cartes produits, avec :

- HTML5 semantique
- Tailwind CSS via CDN
- Theme clair/sombre
- Persistance du theme avec `localStorage`
- Animation de fondu au chargement
- Effets de survol fluides sur les cartes

## Fichiers

- `index.html` : page principale complete (HTML, CSS, JS)
- `readme.me` : documentation du projet

## Lancer le projet

1. Ouvrir le dossier du projet.
2. Double-cliquer sur `index.html` (ou ouvrir avec un navigateur).

Aucune installation n'est necessaire.

## Fonctionnalites

### 1) Galerie de produits

- 3 cartes produits responsives
- Image, titre, description, prix, bouton "Ajouter au panier"

### 2) Theme clair/sombre

- Bouton de bascule en haut de page
- Changement dynamique via variables CSS
- Sauvegarde du choix utilisateur avec `localStorage`

### 3) Animations

- Apparition en fondu au chargement de la page
- Survol des cartes avec elevation et ombre douce

## Personnalisation rapide

- Modifier les produits dans la section `<main>` de `index.html`
- Modifier les couleurs dans `:root` (variables CSS)
- Ajuster les transitions dans les classes CSS personnalisees

## Notes

- Le style principal repose sur Tailwind (CDN), complete par quelques regles CSS custom.
- Le JavaScript est volontairement commente pour expliquer chaque etape.
