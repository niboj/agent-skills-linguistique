---
name: linguistique-reviser-terminologie
description: Utiliser ce skill quand il faut reviser la terminologie d un texte ou d un artefact documentaire, identifier les termes problematiques et recommander des corrections ou validations ciblees.
---

# Skill: linguistique.reviser-terminologie

## But

Reviser la terminologie d un artefact documentaire et produire un diagnostic cible.

## Quand utiliser

- Quand un texte doit etre nettoye sur le plan terminologique.
- Quand une revue plus large que la seule detection d anglicismes est requise.
- Quand un livrable doit etre prepare pour validation.

## Quand ne pas utiliser

- Quand il faut seulement detecter des anglicismes.
- Quand il faut normaliser activement tout le vocabulaire d un corpus.
- Quand il faut verifier la conformite a des conventions explicites plutot que revoir la terminologie.
- Quand le contenu fourni est trop partiel pour identifier les termes structurants.

## Intrants attendus

- Texte ou artefact a reviser.
- Glossaire, convention ou liste de termes de reference.
- Domaine ou contexte d usage.

## Procedure

1. Lire le texte et relever les termes structurants, ambiguities et variants.
2. Evaluer leur conformite avec les sources et conventions fournies.
3. Qualifier les observations : a corriger, a confirmer ou conforme.
4. Proposer des corrections ou questions de validation.
5. Restituer un bilan priorise.

## Regles de decision

1. Toute l analyse et toutes les recommandations sont redigees en francais.
2. Une convention ou un glossaire interne approuves priment sur une preference generale.
3. Un terme recommande doit etre distingue d un terme simplement atteste, tolere ou ambigu.
4. Une correction ne doit pas etre proposee sans justification minimale.
5. Les questions ouvertes doivent etre documentees au lieu d etre tranchees artificiellement.

## Validations a effectuer

- Les observations couvrent les termes structurants.
- Les recommandations sont tracees.
- Les questions ouvertes sont explicites.
- Le perimetre analyse est explicite.
- La source ou la convention de reference est explicite.
- Le niveau de confiance est indique.

## Format de sortie attendu

Produire une sortie en Markdown avec les champs suivants :

```markdown
# Revision de terminologie

- Perimetre analyse :
- Constat :
- Termes a corriger ou a confirmer :
- Recommandations :
- Justification :
- Source :
- Niveau de confiance :
```

## Exemple bref d utilisation
```text
Revise la terminologie de ce document de gouvernance et dresse une liste priorisee des termes a corriger, a confirmer ou a conserver.
```
