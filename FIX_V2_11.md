# V2.11 — Annulation visible et utilisable

## Changements

- Ajout de **Annulation de congé** dans le type de **Nouvelle demande**.
- Pour ce type, le motif cible est automatiquement le motif actif configuré comme `JOUR_TRAVAILLE`, avec priorité au code `P`.
- La période doit être aujourd'hui ou future et les jours ouvrés sélectionnés doivent être présents dans `PLANNING_PRESENCE` avec une valeur différente de `P`.
- La demande créée porte `Type = ANNULATION` et `Type_Action = ANNULATION`.
- Dans **Autres demandes**, un **OWNER** voit désormais **Demander l’annulation** sur les demandes validées, de type absence, et dont une partie de la période n'est pas passée.
- L'OWNER n'obtient pas pour autant les actions directes **Modifier** ou **Annuler** sur les demandes des autres collaborateurs.
- La recherche de demandes d'annulation déjà en attente porte sur toutes les demandes visibles par l'OWNER, afin d'éviter les doublons.
- Le formulaire d'annulation d'une demande d'un autre collaborateur crée la demande pour ce collaborateur et conserve `Demande_Origine`.

## Pré-requis

Un motif actif doit être configuré comme `JOUR_TRAVAILLE` dans `PARAM_MOTIFS_PRESENCE`. Idéalement, son code est `P`.

## Fichiers modifiés

- `app.js`
- `index.html`

Aucune nouvelle table ni colonne n'est requise.
