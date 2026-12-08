# V2.13 — annulation : code P prioritaire et obligatoire

## Changement

Pour une demande de type **Annulation de congé**, le motif cible est désormais strictement le motif actif dont le `Code` vaut `P`.

- suppression du fallback vers un autre motif `JOUR_TRAVAILLE` ;
- si aucun motif actif de code `P` n’existe, l’annulation est bloquée avec un message explicite ;
- le champ Motif affiche automatiquement `P` et reste verrouillé ;
- aucune modification de table ou de colonne n’est nécessaire.

## Fichiers modifiés

- `app.js`
- `index.html`

Les changements sont repérés par le cartouche `MODIF V2.13 - P PRIORITE ABSOLUE POUR ANNULATION`.
