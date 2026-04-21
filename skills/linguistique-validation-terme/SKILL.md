---
name: linguistique-validation-terme
description: Utiliser ce skill quand il faut valider un terme ou une expression en francais, confirmer son admissibilite dans un contexte documentaire donne et justifier la decision avec des sources terminologiques autorisees.
---

# Skill: linguistique.validation-terme

## But

Valider si un terme peut etre retenu, tolere ou ecarte dans un contexte documentaire defini.

La skill aide l agent a rendre une decision terminologique traçable, en tenant compte d abord de la gouvernance interne approuvee, puis des sources reconnues comme l OQLF et le GDT.

## Quand utiliser

- Quand un terme doit etre accepte ou refuse.
- Quand une fiche, un glossaire ou un texte exige une decision terminologique.
- Quand une justification de source est requise.

## Quand ne pas utiliser

- Quand il faut seulement rechercher un terme dans le GDT sans rendre de verdict.
- Quand il faut comparer plusieurs termes concurrents de facon detaillee.
- Quand il faut normaliser tout un document ou tout un glossaire.
- Quand aucun contexte d emploi ni aucune source minimale n est disponible.

## Intrants attendus

- Terme ou expression a valider.
- Contexte d emploi, domaine ou extrait de phrase.
- Glossaire, convention ou regle interne si disponible.
- Source de reference attendue, si imposee.

## Procedure

1. Identifier le terme, le domaine, le contexte d emploi et la decision attendue.
2. Verifier d abord si une convention interne ou un glossaire approuve fixe deja la forme a retenir.
3. Si aucune regle interne suffisante n existe, consulter les sources reconnues comme l OQLF et le GDT.
4. Evaluer l admissibilite du terme, les variantes et les restrictions d usage.
5. Distinguer un terme recommande d un terme simplement atteste, tolere ou a eviter.
6. Refuser toute conclusion definitive si le contexte est insuffisant.
7. Formuler un verdict motive et traçable.

## Regles de decision terminologique

1. Toute l analyse et toutes les recommandations sont redigees en francais.
2. Une gouvernance interne approuvee prime sur l OQLF et le GDT, mais tout ecart doit etre signale explicitement.
3. Un terme recommande doit etre distingue d un terme simplement atteste.
4. Un verdict ne doit pas etre rendu sans source applicable ou sans absence de source explicitement signalee.
5. En cas d ambiguite, la skill doit documenter l incertitude au lieu de trancher artificiellement.

## Validations a effectuer

- Le perimetre analyse est explicite.
- Le terme valide est explicite.
- Le verdict est explicite.
- La justification est explicite.
- La source est explicite.
- Le niveau de confiance est explicite.
- Les cas ambigus ou non confirmes sont signales.

## Format de sortie attendu

Produire une sortie en Markdown avec les champs suivants :

```markdown
# Validation d un terme

- Perimetre analyse :
- Terme evalue :
- Verdict :
- Justification :
- Source :
- Niveau de confiance :
```

## Exemple bref d utilisation
```text
Valide le terme "arrimage applicatif" pour un document de gouvernance documentaire et indique s il est recommande, tolere ou a eviter.
```
