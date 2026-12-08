# V2.10 — Annulation de congés = retour à P et périodes passées interdites

## Objectif

Cette version conserve le mécanisme d'annulation déjà présent et le précise fonctionnellement :

- une demande d'annulation validée a pour cible le motif de présence `P` ;
- le motif `P` est recherché parmi les motifs actifs configurés en `JOUR_TRAVAILLE` dans `PARAM_MOTIFS_PRESENCE` ;
- le code `P` est prioritaire lorsqu'il existe ;
- avant l'envoi d'une annulation, le planning est contrôlé : un jour déjà à `P` ne peut pas être annulé, et une journée de planning manquante bloque la demande ;
- les demandes manuelles ne peuvent pas commencer avant aujourd'hui ;
- les demandes créées par l'import congés ne peuvent pas commencer avant aujourd'hui ;
- l'annulation reste limitée à aujourd'hui ou au futur, comme dans la version précédente.

## Fichiers modifiés

- `app.js`
- `index.html`

## Tables

Aucune nouvelle table et aucune nouvelle colonne ne sont nécessaires.

## Pré-requis de paramétrage

Dans `PARAM_MOTIFS_PRESENCE`, un motif actif doit être configuré comme `JOUR_TRAVAILLE`.
Idéalement ce motif doit avoir le code `P`. Si plusieurs motifs sont `JOUR_TRAVAILLE`, le code `P` permet de désigner sans ambiguïté celui utilisé pour les annulations.

## Cartouches

Les changements métier sont repérés dans `app.js` par :

- `MODIF V2.10 - ANNULATION = RETOUR A P`
- `MODIF V2.10 - PERIODES PASSEES INTERDITES`
