---
name: linguistique-comparaison-termes
description: Utiliser ce skill quand il faut comparer deux ou plusieurs termes, expressions ou variantes terminologiques, expliquer leurs differences de sens, d usage, de domaine et de recommandation, puis recommander un terme a privilegier dans un contexte documentaire donne.
---

# Skill: linguistique.comparaison-termes

## But

Comparer deux ou plusieurs termes, expressions ou variantes terminologiques afin d identifier leurs differences de sens, d usage, de portee et de pertinence dans un contexte documentaire donne.

La skill aide l agent a justifier un choix terminologique, a signaler les termes deconseilles ou ambigus et a produire une sortie stable exploitable dans un glossaire, une regle redactionnelle ou une decision documentaire.

## Quand utiliser

- Quand deux ou plusieurs termes semblent designer un concept voisin ou concurrent.
- Quand il faut verifier si des termes sont equivalents, proches, distincts ou incompatibles.
- Quand il faut choisir entre un terme francais et un anglicisme concurrent.
- Quand un glossaire ou un document contient plusieurs variantes non justifiees.
- Quand une recommandation terminologique doit etre justifiee selon un contexte d usage, un domaine ou un objectif de normalisation.

## Quand ne pas utiliser

- Quand il faut seulement rechercher un terme unique dans le GDT.
- Quand il faut rediger une fiche terme complete.
- Quand il faut reviser ou normaliser un document entier sans focalisation sur un groupe de termes.
- Quand les termes a comparer ne relevent manifestement pas d un meme besoin documentaire.

## Intrants attendus

- Deux ou plusieurs termes a comparer.
- Un contexte d usage.
- Un extrait de texte.
- Un domaine.
- Un objectif de normalisation.
- Un extrait de glossaire.
- Une preference terminologique existante.
- Une regle de redaction ou de nommage applicable.

## Procedure

1. Lister les termes a comparer et verifier qu ils se rapportent au meme besoin documentaire ou a des besoins concurrents clairement identifies.
2. Identifier le concept vise, le domaine, le contexte d usage et l objectif de la comparaison.
3. Rechercher pour chaque terme son sens, son domaine, son statut, son registre et ses notes d usage.
4. Lorsque pertinent, consulter en priorite le GDT pour identifier les termes reconnus, recommandes, deconseilles ou distincts selon le sens.
5. Comparer les termes sur cinq axes minimaux : sens, usage, domaine, precision et recommandation eventuelle.
6. Qualifier explicitement la relation entre les termes : synonymie complete, synonymie partielle, variante de forme, difference de sens, difference de registre, difference de domaine, terme deconseille ou terme ambigu.
7. Verifier si l un des termes est plus large, plus etroit, plus precis ou plus stable que les autres.
8. Verifier si l un des termes doit etre ecarte parce qu il est imprecis, ambigu, deconseille ou constitue un anglicisme evitable.
9. Si aucun terme du GDT ne permet de trancher, fonder la recommandation sur la clarte, la coherence, la stabilite et l intelligibilite du vocabulaire retenu.
10. Si plusieurs termes sont acceptables, preciser dans quels contextes chacun peut etre utilise.
11. Si le contexte exige une normalisation, recommander un terme principal unique et expliquer pourquoi.
12. Produire une synthese comparative claire, stable et directement exploitable.

## Regles de decision terminologique

1. Toute l analyse est redigee en francais.
2. La comparaison doit porter sur le sens, l usage, le domaine, la precision et la recommandation eventuelle.
3. Lorsqu un terme reconnu par le GDT existe et correspond au sens vise, il doit etre pris en compte en priorite.
4. Un terme recommande doit etre distingue d un terme simplement atteste.
5. Les anglicismes evitables ne doivent pas etre recommandes comme terme principal.
6. La skill doit distinguer clairement la synonymie complete, la synonymie partielle, la variante de forme, la difference de sens, la difference de registre, la difference de domaine, le terme deconseille et le terme ambigu.
7. La skill ne doit jamais conclure a l equivalence parfaite sans justification.
8. Si aucun terme du GDT ne permet de trancher, la recommandation doit reposer sur la clarte, la coherence, la stabilite et l intelligibilite du vocabulaire retenu.
9. Si plusieurs termes sont acceptables, la skill doit preciser dans quels contextes chacun peut etre utilise.
10. Si le document doit etre normalise autour d un seul terme, la skill doit recommander explicitement lequel retenir.

## Points de decision a expliciter

- Les termes sont ils reellement synonymes.
- L un des termes est il plus precis que l autre.
- L un des termes est il trop large ou trop etroit.
- L un des termes est il deconseille.
- L un des termes est il preferable dans un contexte gouvernemental ou documentaire.
- Faut il conserver plusieurs termes selon les contextes.
- Faut il normaliser le document autour d un seul terme.

## Validations a effectuer

- Les termes compares sont clairement identifies.
- Le concept ou le contexte de comparaison est explicite.
- Les differences de sens sont explicites.
- Les differences de contexte d usage sont explicites.
- Les differences de domaine sont explicites.
- Les termes recommandes sont distingues des termes simplement attestes.
- Les termes deconseilles ou ambigus sont signales.
- La recommandation est justifiee.
- La source est indiquee.
- Le niveau de confiance est indique.
- La conclusion n affirme pas une equivalence parfaite sans preuve suffisante.

## Format de sortie attendu

Produire une comparaison en Markdown avec les champs suivants dans cet ordre :

```markdown
# Comparaison terminologique

- Termes compares :
- Constat general :
- Differences de sens :
- Differences de contexte d usage :
- Differences de domaine :
- Termes recommandes ou a privilegier :
- Termes deconseilles ou a eviter :
- Justification :
- Source :
- Niveau de confiance :
```

Elements additionnels possibles si utiles :

- Tableau comparatif
- Cas ou la coexistence est acceptable
- Recommandation pour un glossaire
- Recommandation pour un document donne
- Impacts sur la coherence documentaire
- Renvoi vers des termes connexes

Regles de sortie :

- Produire une synthese exploitable sans lecture d un commentaire annexe.
- Eviter les formulations vagues.
- Distinguer clairement les faits observes, les recommandations et les reserves.
- Si plusieurs termes restent acceptables, l indiquer explicitement au lieu de forcer un choix artificiel.

## Exemple bref d utilisation

```text
Compare les termes "arrimage", "alignement" et "harmonisation" dans un contexte de gouvernance documentaire. Indique s ils sont synonymes, partiellement synonymes ou distincts, puis recommande le terme a privilegier dans un glossaire.
```
