# V2.14 — Types de demandes et motifs paramétrables

## Objectif
Le formulaire **Nouvelle demande** n'est plus limité à une liste codée en dur pour les types et les motifs associés.

## Nouvelles tables locales Grist
- `PARAM_TYPES_DEMANDE`
  - `Code`
  - `Libelle`
  - `Action` (`DEMANDE` ou `ANNULATION`)
  - `Actif`
  - `Ordre`
- `PARAM_TYPE_MOTIFS`
  - `Type_Code`
  - `Motif` (Ref -> `Motifs_RH`)
  - `Actif`
  - `Ordre`

## Administration
Nouvelle rubrique : **Administration > Types de demandes / Motifs**.
Elle permet :
- de choisir les types affichés dans la liste de gauche ;
- de changer leur libellé et leur ordre ;
- de les activer/désactiver ;
- d'associer les motifs proposés à chaque type.

## Initialisation
Le bouton **Initialiser / compléter** crée les tables si nécessaire.
Pour préserver le comportement historique, les motifs actifs existants sont initialement associés à `CONGE`, `TELETRAVAIL` et `ABSENCE`.
Le motif de code `P` est associé à `ANNULATION`.

## Sécurité annulation
Toute ligne dont l'action est `ANNULATION` reste strictement limitée au motif de code `P` côté code, indépendamment du paramétrage de l'écran.

## Compatibilité
Si les deux tables n'existent pas encore, le portail conserve le comportement V2.13 en fallback.
Aucune table métier existante n'est modifiée.
