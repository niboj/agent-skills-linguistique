---
name: linguistique-controle-coherence
description: Utiliser ce skill quand il faut verifier la coherence terminologique et documentaire d un texte, detecter les variations injustifiees et signaler les contradictions de vocabulaire ou de formulation.
---

# Skill: linguistique.controle-coherence

## But

Verifier la coherence d un texte ou d un ensemble d extraits sur le plan terminologique et redactionnel.

## Quand utiliser

- Quand un document combine plusieurs contributeurs.
- Quand des variantes de vocabulaire sont suspectees.
- Quand une revue de coherence est attendue avant diffusion.

## Quand ne pas utiliser

- Quand il faut normaliser activement le vocabulaire plutot que relever les incoherences.
- Quand il faut seulement verifier la conformite a une convention explicite.
- Quand il faut reecrire completement le document.
- Quand le perimetre documentaire est trop vague pour relier les ecarts a un contenu observable.

## Intrants attendus

- Texte, extraits ou corpus limite.
- Glossaire, convention ou liste de termes de reference si disponible.
- Contexte documentaire ou domaine.

## Procedure

1. Identifier les termes cles, les designations de roles, les sigles et les formulations recurrentes.
2. Reperer les variations, contradictions et glissements de sens.
3. Evaluer si ces ecarts sont legitimes ou problematiques.
4. Produire une liste d observations classees par impact.
5. Proposer une harmonisation ou une verification supplementaire.

## Regles de decision

1. Toute l analyse et toutes les recommandations sont redigees en francais.
2. Une convention interne approuvee prime sur l usage observe et sur une preference generale.
3. Une observation ne doit pas etre formulee sans passage localisable.
4. Une variation acceptable doit etre distinguee d une incoherence problematique.
5. En cas d ambiguite, la skill doit documenter l incertitude.

## Validations a effectuer

- Les ecarts sont relies a des passages observables.
- Le perimetre analyse est explicite.
- Le constat est justifie.
- La recommandation ou l action proposee est explicite.
- La source ou la convention de reference est explicite si applicable.
- Le niveau de confiance est indique.

## Format de sortie attendu

Produire une sortie en Markdown avec les champs suivants :

```markdown
# Controle de coherence

- Perimetre analyse :
- Element ou groupe vise :
- Constat :
- Ecart observe :
- Recommandation ou action :
- Justification :
- Source :
- Niveau de confiance :
```

## Exemple bref d utilisation
```text
Controle la coherence terminologique de ce document et signale les variations de vocabulaire qui devraient etre harmonisees.
```
