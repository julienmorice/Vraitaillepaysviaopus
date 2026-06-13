# La vraie taille des pays

Application web (HTML/CSS/JS, fichier unique) pour comparer la **surface réelle** des pays,
sans la déformation des cartes Mercator.

## Principe
Utilise une **projection à aires égales** (Lambert cylindrique) : les surfaces affichées
sont fidèles à la réalité, et les superficies en km² sont calculées directement sur la sphère.

## Deux modes
- **Carte (aires égales)** — mappemonde où chaque pays a sa vraie proportion.
- **Superposition** — les pays sélectionnés sont dessinés à la même échelle, semi-transparents,
  et se glissent à la souris pour comparer leur taille réelle d'un coup d'œil.

## Utilisation
Ouvrir `index.html` dans un navigateur. Une connexion internet est nécessaire au premier
chargement (frontières mondiales + librairie D3 chargées depuis un CDN).

## Stack
D3.js · d3-geo-projection · TopoJSON · world-atlas
