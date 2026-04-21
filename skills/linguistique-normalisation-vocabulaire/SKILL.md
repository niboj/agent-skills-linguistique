---
name: linguistique-normalisation-vocabulaire
description: Utiliser ce skill quand il faut uniformiser le vocabulaire d un document, d un glossaire ou d un ensemble de contenus, reduire les variations terminologiques non souhaitees et recommander une forme stable pour chaque concept dans un perimetre documentaire donne.
---

# Skill: linguistique.normalisation-vocabulaire

## But

Uniformiser le vocabulaire d un document, d un ensemble de documents ou d un glossaire afin de reduire les variations terminologiques non souhaitees et d assurer une expression stable d un meme concept.

La skill aide l agent a harmoniser les designations, a aligner un vocabulaire local sur un vocabulaire de reference et a produire une sortie exploitable dans une demarche de revision, de gouvernance ou de maintenance documentaire.

## Quand utiliser

- Quand plusieurs termes designent un meme concept dans un meme document ou corpus.
- Quand un texte doit etre aligne sur un glossaire, une convention de nommage ou un vocabulaire institutionnel.
- Quand il faut harmoniser une nomenclature, une liste de champs, un glossaire ou une documentation technique.
- Quand plusieurs auteurs ont produit des variantes non stabilisees.
- Quand une gouvernance terminologique exige une forme de reference par concept.

## Quand ne pas utiliser

- Quand il faut seulement comparer des termes sans recommander d harmonisation.
- Quand il faut trouver l equivalent d un terme entre deux langues.
- Quand il faut corriger seulement le style ou la grammaire d un document.
- Quand aucun perimetre documentaire ou aucun groupe de termes comparables n est fourni.

## Intrants attendus

- Un texte.
- Un document complet.
- Un extrait de documentation.
- Une liste de termes.
- Un glossaire existant.
- Un vocabulaire de reference.
- Une convention de nommage.
- Une regle redactionnelle.
- Un domaine.
- Un contexte d usage.

## Procedure

1. Identifier le perimetre documentaire a normaliser.
2. Relever les groupes de formes qui semblent designer un meme concept ou des concepts voisins.
3. Verifier si les formes relevees renvoient reellement au meme concept avant toute normalisation.
4. Identifier les references applicables : glossaire interne gouverne, convention de nommage, regle redactionnelle, GDT ou autre source reconnue.
5. Lorsqu un terme reconnu par le GDT existe et correspond au sens vise, le considerer en priorite.
6. Prendre en compte les termes retenus localement lorsqu ils sont coherents, clairs et deja gouvernes.
7. Qualifier chaque forme comme variation acceptable, variante concurrente a normaliser, terme deconseille, terme ambigu ou terme contextuel a conserver.
8. Determiner la forme recommandee pour chaque concept dans le perimetre analyse.
9. Verifier si la normalisation doit etre globale ou limitee a un contexte precis.
10. Ne proposer un remplacement qu apres verification du sens, du domaine et du contexte d usage.
11. Preserver l intention, la precision et la lisibilite du texte.
12. Si aucun terme de reference satisfaisant n existe, recommander une forme francaise claire, stable et coherente, puis justifier ce choix.
13. Produire une synthese de normalisation directement exploitable.

## Regles de decision terminologique

1. Toute l analyse et toutes les recommandations sont redigees en francais.
2. Un meme concept doit etre designe de maniere uniforme dans un meme perimetre documentaire, sauf justification explicite.
3. Lorsqu un terme reconnu par le GDT existe et correspond au sens vise, il doit etre considere en priorite.
4. Les termes retenus localement dans un glossaire ou une convention interne doivent etre pris en compte lorsqu ils sont coherents, clairs et deja gouvernes.
5. La skill doit distinguer clairement la variation acceptable, la variante concurrente a normaliser, le terme deconseille, le terme ambigu et le terme contextuel a conserver.
6. La normalisation doit porter sur le sens reel du terme et non seulement sur sa forme.
7. Un remplacement ne doit pas etre propose sans verification du contexte d usage.
8. La skill doit preserver l intention, la precision et la lisibilite du texte.
9. Si plusieurs termes peuvent etre conserves selon des contextes differents, la skill doit le preciser au lieu d imposer une uniformisation artificielle.
10. Lorsqu aucun terme de reference satisfaisant n existe, la skill doit recommander une forme francaise claire, stable et coherente, puis justifier ce choix.

## Points de decision a expliciter

- Plusieurs formes designent elles reellement le meme concept.
- La variation observee est elle acceptable ou faut il normaliser.
- Existe t il une forme recommandee par une source de reference.
- Une forme locale deja gouvernee doit elle etre conservee.
- La normalisation doit elle etre globale ou limitee a un contexte precis.
- Une uniformisation risque t elle d appauvrir ou de fausser le sens.

## Validations a effectuer

- Le perimetre analyse est explicite.
- Le concept ou le groupe de termes vise est explicite.
- Les formes relevees sont identifiees clairement.
- La forme recommandee est explicite.
- Les formes a remplacer ou a eviter sont explicites.
- La justification est explicite.
- Les conditions d application sont indiquees.
- La source est indiquee.
- Le niveau de confiance est indique.
- Les cas ou plusieurs formes doivent etre conservees sont signales explicitement.

## Format de sortie attendu

Produire une sortie en Markdown avec les champs suivants dans cet ordre :

```markdown
# Normalisation du vocabulaire

- Perimetre analyse :
- Concept ou groupe de termes vise :
- Formes relevees :
- Forme recommandee :
- Formes a remplacer ou a eviter :
- Justification :
- Conditions d application :
- Source :
- Niveau de confiance :
```

Elements additionnels possibles si utiles :

- Tableau de correspondance avant apres
- Liste des occurrences a harmoniser
- Vocabulaire cible recommande
- Cas ou plusieurs formes sont conservees
- Remarques sur les impacts documentaires
- Recommandations pour mise a jour du glossaire

Regles de sortie :

- Distinguer clairement les formes a conserver, a remplacer et a surveiller.
- Ne pas imposer une normalisation artificielle si des contextes differents justifient plusieurs formes.
- Produire une recommandation exploitable sans devoir relire toute l analyse.
- Signaler toute absence de reference suffisante.

## Exemple bref d utilisation

```text
Normalise le vocabulaire de ce document de gouvernance. Repere les designations concurrentes d un meme concept, recommande une forme stable pour chaque cas et indique les formes a remplacer selon notre glossaire interne et le GDT.
```
