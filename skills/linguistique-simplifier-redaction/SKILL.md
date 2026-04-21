---
name: linguistique-simplifier-redaction
description: Utiliser ce skill quand il faut simplifier la redaction d un texte francais sans perdre l information essentielle, reduire la complexite des phrases et produire une formulation plus directe pour un public administratif ou de gouvernance.
---

# Skill: linguistique.simplifier-redaction

## But

Simplifier un texte sans en reduire la valeur informative ni en alterer le fond.

## Quand utiliser

- Quand le texte est dense ou difficile a lire.
- Quand un public administratif large doit le comprendre rapidement.
- Quand une simplification ciblee est demandee.

## Quand ne pas utiliser

- Quand il faut seulement controler le style sans reecrire.
- Quand il faut appliquer un guide de redaction complet avec contraintes multiples.
- Quand il faut raccourcir fortement au point de transformer le texte en resume.
- Quand le texte est normatif et que toute simplification risque d alterer les obligations.

## Intrants attendus

- Texte a simplifier.
- Public cible ou niveau de simplification souhaite.
- Conventions terminologiques si disponibles.

## Procedure

1. Identifier les phrases longues, les enchainements complexes et le jargon peu utile.
2. Reformuler avec des phrases plus directes et des termes plus stables.
3. Preserver les obligations, nuances et informations critiques.
4. Signaler les passages qui ne peuvent pas etre simplifies sans perte de sens.
5. Produire une version simplifiee ou une liste de reformulations.

## Regles de decision

1. Toute l analyse et toutes les reformulations sont redigees en francais.
2. La simplification doit porter sur la forme avant de reduire le contenu.
3. Les termes critiques et les nuances utiles doivent etre preserves.
4. Une convention terminologique approuvee prime sur une simplification lexicale generale.
5. Tout passage non simplifiable sans perte de sens doit etre signale.

## Validations a effectuer

- Le sens original est conserve.
- La lisibilite est amelioree.
- Les termes critiques restent precis.
- Le perimetre traite est explicite.
- La justification est explicite.
- Le niveau de confiance est indique.

## Format de sortie attendu

Produire une sortie en Markdown avec les champs suivants :

```markdown
# Simplification de redaction

- Perimetre traite :
- Constat sur le texte initial :
- Version simplifiee :
- Ajustements principaux :
- Limites ou passages a revoir :
- Justification :
- Niveau de confiance :
```

## Exemple bref d utilisation
```text
Simplifie cette redaction pour un public administratif non specialiste sans perdre les obligations ni les nuances importantes.
```
