# V2.15 — Correction du décalage d'un jour des AP

## Symptôme
Une absence prévisionnelle (AP) pouvait apparaître un jour avant la période de la demande, notamment en heure d'hiver (Europe/Paris).

## Cause
`planningIsoDate()` convertissait un timestamp avec `toISOString()`, donc en UTC. Une date locale à 00:00 devient 23:00 UTC la veille en hiver, ce qui décalait la date affichée pour les AP.

## Correctif
`planningIsoDate()` construit désormais la date `YYYY-MM-DD` à partir des composantes locales (`getFullYear`, `getMonth`, `getDate`) sans conversion UTC.

## Impact
- AP alignées sur les dates de la demande.
- Aucun changement de structure Grist.
- Aucun changement de logique métier ou de synchronisation.
- Les demandes existantes sont corrigées à l'affichage du planning sans migration de données.
