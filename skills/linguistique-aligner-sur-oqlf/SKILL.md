---
name: linguistique-aligner-sur-oqlf
description: Utiliser ce skill quand il faut aligner un texte, une liste de termes, un glossaire ou une nomenclature sur la terminologie et les formulations reconnues par l OQLF, en privilegiant les termes du GDT lorsque le sens vise correspond.
---

# Skill: linguistique.aligner-sur-oqlf

## But

Aligner un texte, une liste de termes, un glossaire ou une nomenclature sur la terminologie et les formulations reconnues par l Office quebecois de la langue francaise.

La skill aide l agent a harmoniser le vocabulaire avec les usages reconnus au Quebec, a reduire les anglicismes evitables et a produire une sortie claire, stable et exploitable dans un processus de revision ou de gouvernance terminologique.

## Quand utiliser

- Quand un texte contient des termes anglais ou des anglicismes evitables.
- Quand un document utilise des termes non harmonises.
- Quand une liste de termes doit etre alignee sur les usages de l OQLF.
- Quand un glossaire interne doit etre rapproche du GDT.
- Quand des formulations concurrentes en francais doivent etre arbitrees.
- Quand une documentation technique doit etre rendue plus conforme aux usages quebecois.
- Quand des noms de services, de capacites, de champs ou de rubriques doivent etre harmonises.

## Quand ne pas utiliser

- Quand il faut seulement rechercher un terme dans le GDT sans recommander d alignement.
- Quand aucune source OQLF ou aucun contexte d usage n est disponible.
- Quand une convention interne deja gouvernee doit s imposer sans comparaison externe.
- Quand il faut traduire un document complet ou effectuer une reecriture generale.

## Intrants attendus

- Un terme.
- Une expression.
- Une liste de termes.
- Un texte.
- Un extrait de document.
- Un glossaire.
- Un domaine.
- Un contexte d usage.
- Un vocabulaire de reference interne.
- Une convention terminologique existante.

## Procedure

1. Identifier le perimetre analyse : terme, expression, liste, glossaire ou texte.
2. Identifier le domaine, le sens vise et le contexte d usage.
3. Reperer les elements qui ne semblent pas alignes sur les usages reconnus par l OQLF.
4. Rechercher en priorite dans le GDT les termes recommandes ou reconnus lorsque le sens vise correspond.
5. Distinguer le terme recommande du terme simplement atteste, de la variante acceptable, du terme deconseille, du terme absent ou non confirme et du cas ambigu.
6. Evaluer l equivalence de sens plutot que la simple proximite lexicale.
7. Verifier si un remplacement est pertinent dans le contexte d usage reel.
8. Si plusieurs termes reconnus sont possibles, preciser dans quels contextes chacun peut etre employe.
9. Si une convention interne deja gouvernee entre en conflit avec l OQLF, le signaler explicitement avant de recommander un remplacement.
10. Si aucun terme OQLF satisfaisant n existe, proposer une formulation francaise claire, coherente et stable, puis documenter la justification.
11. Preserver le sens, la precision et la lisibilite du contenu initial.
12. Produire une sortie traçable et exploitable.

## Regles de decision terminologique

1. Toute l analyse et toutes les recommandations sont redigees en francais.
2. Lorsqu un terme reconnu par le GDT existe et correspond au sens vise, il doit etre pris en compte en priorite.
3. La skill doit privilegier l equivalence de sens plutot que la simple proximite lexicale.
4. Un terme recommande doit etre distingue d un terme simplement atteste.
5. Les anglicismes evitables ne doivent pas etre recommandes comme forme principale.
6. La skill doit distinguer clairement le terme recommande, le terme reconnu, la variante acceptable, le terme deconseille, le terme absent ou non confirme et le cas ambigu.
7. Un remplacement ne doit pas etre propose sans validation du contexte d usage.
8. Si plusieurs termes reconnus sont possibles, la skill doit preciser dans quels contextes chacun peut etre employe.
9. Si aucun terme OQLF satisfaisant n existe, la skill doit proposer une formulation francaise claire, coherente et stable, puis documenter la justification.
10. La skill doit preserver le sens, la precision et la lisibilite du contenu initial.
11. La skill ne doit pas remplacer une convention interne deja gouvernee sans le signaler explicitement.

## Points de decision a expliciter

- Le terme utilise est il aligne sur un usage reconnu par l OQLF.
- Le terme propose par l OQLF correspond il reellement au sens vise.
- Faut il remplacer le terme actuel ou seulement signaler une variante preferable.
- Un terme interne deja gouverne doit il etre conserve malgre une difference avec l OQLF.
- Plusieurs formes reconnues peuvent elles coexister selon le contexte.
- En l absence de terme reconnu, quelle formulation francaise faut il recommander.

## Validations a effectuer

- Le perimetre analyse est explicite.
- L element initial est clairement identifie.
- La forme recommandee est explicite.
- Le statut du terme recommande est explicite.
- Les elements a remplacer, eviter ou surveiller sont explicites.
- La justification est explicite.
- Le domaine ou le contexte d usage est indique.
- La source ou la reference est indiquee.
- Le niveau de confiance est indique.
- Les conflits avec un glossaire interne ou une convention existante sont signales.

## Format de sortie attendu

Produire une sortie en Markdown avec les champs suivants dans cet ordre :

```markdown
# Alignement sur l OQLF

- Perimetre analyse :
- Element initial :
- Forme recommandee :
- Statut du terme recommande :
- Elements a remplacer, eviter ou surveiller :
- Justification :
- Domaine ou contexte d usage :
- Source ou reference :
- Niveau de confiance :
```

Elements additionnels possibles si utiles :

- Tableau avant apres
- Regroupement des termes par statut
- Remarques sur les conflits avec un glossaire interne
- Recommandations de mise a jour du glossaire
- Cas ou plusieurs formes peuvent etre conservees
- Notes terminologiques complementaires

Regles de sortie :

- Ne pas proposer de remplacement mecanique sans justification.
- Distinguer clairement les formes recommandees, acceptables, deconseillees et non confirmees.
- Signaler les conflits avec les conventions internes au lieu de les masquer.
- Produire une recommandation directement exploitable.

## Exemple bref d utilisation

```text
Aligne cette liste de termes sur les usages reconnus par l OQLF. Indique pour chaque terme la forme recommandee, son statut, les elements a remplacer et les cas ou notre glossaire interne doit etre conserve tel quel.
```
