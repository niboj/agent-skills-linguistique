---
name: linguistique-trouver-equivalent
description: Utiliser ce skill quand il faut identifier l equivalent terminologique le plus approprie d un terme ou d une expression dans une autre langue, distinguer un veritable equivalent d une traduction litterale, puis recommander une forme claire, justifiee et exploitable dans un contexte documentaire.
---

# Skill: linguistique.trouver-equivalent

## But

Identifier l equivalent terminologique le plus approprie d un terme, d une expression ou d une designation dans une autre langue ou dans une autre forme d expression.

La skill aide l agent a privilegier un resultat clair, juste, tracable et exploitable dans un contexte documentaire, en donnant la priorite a l equivalence de sens plutot qu a la ressemblance de forme.

## Quand utiliser

- Quand il faut trouver l equivalent francais d un terme anglais.
- Quand il faut trouver l equivalent anglais d un terme francais.
- Quand il faut choisir entre plusieurs equivalents possibles.
- Quand il faut distinguer un veritable equivalent d une simple traduction litterale.
- Quand il faut recommander l equivalent le plus juste selon le sens vise et le contexte.

## Quand ne pas utiliser

- Quand il faut seulement rechercher un terme dans le GDT sans rendre un equivalent.
- Quand il faut comparer plusieurs termes proches dans une meme langue sans enjeu d equivalence.
- Quand il faut traduire un texte complet.
- Quand il faut rediger une fiche terme complete.

## Intrants attendus

- Un terme source.
- Une expression source.
- Une langue source.
- Une langue cible.
- Un domaine.
- Un contexte d usage.
- Un extrait de texte.
- Une preference terminologique existante.
- Une contrainte de redaction ou de normalisation.

## Procedure

1. Identifier le terme source, la langue source, la langue cible et le concept vise.
2. Determiner le domaine, le contexte d usage et le niveau de precision attendu.
3. Rechercher en priorite dans le GDT un equivalent reconnu qui correspond au sens vise.
4. Distinguer l equivalent terminologique d une traduction mot a mot ou d une reformulation libre.
5. Relever les equivalents recommandes, les equivalents plausibles, les variantes et les formes a eviter.
6. Evaluer chaque equivalent selon le sens, le domaine, le registre, le contexte d usage et la clarte documentaire.
7. Signaler les faux equivalents, les faux amis, les anglicismes evitables ou les formulations imprécises.
8. Si plusieurs equivalents sont possibles, expliciter leurs differences de portee, de registre, de domaine ou de contexte.
9. Si aucun equivalent reconnu n existe, proposer un terme clair, coherent et intelligible, puis justifier ce choix.
10. Verifier la coherence entre le terme source, l equivalent propose, le domaine et le contexte d usage.
11. Recommander un equivalent principal et signaler les autres formes possibles ou a eviter.
12. Produire une sortie breve, stable et directement exploitable.

## Regles de decision terminologique

1. Toute l analyse et toutes les explications sont redigees en francais.
2. Lorsqu un equivalent reconnu par le GDT existe et correspond au sens vise, il doit etre retenu en priorite.
3. Un equivalent recommande doit etre distingue d une traduction simplement possible.
4. La skill doit privilegier l equivalence de sens plutot que la ressemblance de forme.
5. La skill ne doit pas confondre traduction mot a mot et equivalent terminologique.
6. Les anglicismes evitables ne doivent pas etre recommandes comme forme principale en francais.
7. Lorsqu il existe plusieurs equivalents possibles, la skill doit preciser leurs differences de portee, de registre, de domaine ou de contexte.
8. Si aucun equivalent reconnu n existe, la skill doit proposer un terme clair, coherent et intelligible, puis justifier ce choix.
9. La skill doit verifier la coherence entre le terme source, l equivalent propose, le domaine et le contexte d usage.
10. La skill ne doit jamais affirmer une equivalence parfaite sans justification.

## Points de decision a expliciter

- Le terme trouve est il un veritable equivalent ou seulement une traduction litterale.
- L equivalent est il reconnu, recommande ou seulement plausible.
- Le domaine modifie t il le choix de l equivalent.
- Plusieurs equivalents doivent ils etre conserves selon les contextes.
- Un equivalent francais clair doit il etre formule faute de terme reconnu.
- L equivalent propose est il comprehensible, stable et coherent avec le reste du vocabulaire documentaire.

## Validations a effectuer

- Le terme source est clairement identifie.
- La langue source et la langue cible sont explicites.
- Le concept vise est explicite.
- L equivalent recommande est distingue des autres equivalents possibles.
- Les equivalents a eviter ou non retenus sont signales.
- La justification est explicite.
- Le domaine et le contexte d usage sont indiques.
- La source est indiquee.
- Le niveau de confiance est indique.
- La conclusion n affirme pas une equivalence parfaite sans preuve suffisante.

## Format de sortie attendu

Produire une sortie en Markdown avec les champs suivants dans cet ordre :

```markdown
# Equivalent terminologique

- Terme source :
- Langue source :
- Langue cible :
- Concept vise :
- Equivalent recommande :
- Autres equivalents possibles :
- Equivalents a eviter ou non retenus :
- Justification :
- Domaine :
- Contexte d usage :
- Source :
- Niveau de confiance :
```

Elements additionnels possibles si utiles :

- Notes terminologiques
- Distinction entre equivalent exact et equivalent approche
- Cas ou plusieurs equivalents sont acceptables
- Recommandation pour un glossaire
- Recommandation pour un document donne
- Liens avec des termes connexes

Regles de sortie :

- Distinguer clairement l equivalent recommande, les variantes acceptables et les formes a eviter.
- Signaler l absence d equivalent reconnu sans la masquer par une traduction artificielle.
- Produire une justification concise mais suffisante pour soutenir une decision documentaire.
- Si plusieurs equivalents restent recevables, preciser les contextes d emploi de chacun.

## Exemple bref d utilisation

```text
Trouve l equivalent francais de "target operating model" pour un contexte de gouvernance documentaire. Distingue l equivalent recommande d une simple traduction litterale et justifie le choix retenu.
```
