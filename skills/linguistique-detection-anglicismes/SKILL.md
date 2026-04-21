---
name: linguistique-detection-anglicismes
description: Utiliser ce skill quand il faut reperer dans un texte francais les anglicismes, les formulations calquees sur l anglais et les usages terminologiques non souhaitables, puis proposer des remplacements ou des reformulations appropries.
---

# Skill: linguistique.detection-anglicismes

## But

Reperer dans un texte les anglicismes, les formulations calquees sur l anglais et les usages terminologiques non souhaitables en francais, puis proposer des remplacements ou des reformulations appropries.

La skill aide l agent a ameliorer la qualite du francais utilise dans les documents, glossaires, fiches, orientations et contenus techniques, tout en preservant le sens du texte d origine.

## Quand utiliser

- Quand un texte francais doit etre revise pour reduire les anglicismes evitables.
- Quand un document contient un melange de termes francais et anglais.
- Quand il faut assainir un glossaire, une liste de termes ou un extrait documentaire.
- Quand il faut harmoniser un contenu avec un vocabulaire francais stable.
- Quand une revision linguistique ciblee est preferee a une reecriture complete.

## Quand ne pas utiliser

- Quand il faut seulement trouver l equivalent d un terme isole.
- Quand il faut corriger la grammaire, la ponctuation ou le style de l ensemble d un document sans focus sur les influences de l anglais.
- Quand les termes anglais relevent manifestement de noms propres, de marques, de normes, de titres officiels ou de designations techniques non traduites.
- Quand il faut rediger une fiche terme complete.

## Intrants attendus

- Un texte complet.
- Un extrait de document.
- Une liste de termes.
- Un glossaire.
- Un titre ou un sous titre.
- Un domaine.
- Un niveau de langue attendu.
- Une convention terminologique existante.
- Une preference de style redactionnel.

## Procedure

1. Lire le texte ou la liste fournie et reperer les mots, expressions, tournures et structures potentiellement influences par l anglais.
2. Identifier pour chaque element s il releve d un anglicisme lexical, d un anglicisme semantique, d un calque syntaxique, d un calque phraseologique, d un terme specialise acceptable ou d un emprunt non problematique.
3. Verifier le sens vise avant de proposer une correction.
4. Determiner si le terme anglais est necessaire, officiel, impose par un nom propre, une marque, une norme ou une designation technique non traduite.
5. Lorsque pertinent, consulter les references terminologiques reconnues, notamment le GDT de l OQLF, pour identifier le terme francais recommande ou la formulation preferable.
6. Distinguer une correction terminologique d une reformulation redactionnelle.
7. Si plusieurs reformulations sont possibles, recommander la plus claire pour le contexte documentaire.
8. Verifier que la correction ou la reformulation preserve l intention initiale du texte.
9. Classer les ecarts par type, par priorite et par impact sur la comprehension ou la normalisation.
10. Produire une sortie claire, stable et exploitable dans une demarche de revision documentaire.

## Regles de decision linguistique

1. Toute l analyse et toutes les recommandations sont redigees en francais.
2. La detection doit viser les anglicismes evitables et les calques non souhaitables.
3. La skill doit distinguer clairement l anglicisme lexical, l anglicisme semantique, le calque syntaxique, le calque phraseologique, le terme specialise acceptable et l emprunt non problematique.
4. Un terme anglais ne doit pas etre signale comme fautif s il est necessaire, officiel, impose par un nom propre, une marque, une norme ou une designation technique non traduite.
5. Lorsqu un terme francais reconnu existe et convient au contexte, il doit etre propose en priorite.
6. La skill doit privilegier une correction comprehensible, naturelle et stable.
7. La skill ne doit pas corriger mecaniquement un terme sans verifier le sens vise.
8. La skill doit verifier que la reformulation proposee conserve l intention initiale.
9. Si plusieurs reformulations sont possibles, la skill doit recommander la plus claire pour le contexte documentaire.

## Points de decision a expliciter

- Le mot ou l expression est il reellement un anglicisme problematique.
- S agit il d un terme specialise acceptable ou d un emprunt a conserver.
- Existe t il un terme francais recommande et comprehensible.
- La correction doit elle etre terminologique ou redactionnelle.
- Une reformulation complete est elle preferable a un simple remplacement lexical.
- La correction ameliore t elle reellement la qualite du texte sans deformer le sens.

## Validations a effectuer

- L extrait analyse est clairement identifiable.
- L element repere est cite ou localisable.
- Le type d anglicisme ou de probleme linguistique est explicite.
- Le constat est justifie.
- La proposition de remplacement ou de reformulation conserve le sens.
- La priorite est indiquee.
- La source ou la reference est indiquee lorsque pertinente.
- Le niveau de confiance est indique.
- Les elements a conserver ne sont pas signales a tort comme fautifs.

## Format de sortie attendu

Produire une sortie en Markdown avec les champs suivants dans cet ordre :

```markdown
# Detection d anglicismes

- Extrait analyse :
- Element repere :
- Type d anglicisme ou de probleme linguistique :
- Constat :
- Proposition de remplacement ou de reformulation :
- Justification :
- Niveau de priorite :
- Source ou reference :
- Niveau de confiance :
```

Elements additionnels possibles si utiles :

- Version corrigee complete de l extrait
- Regroupement par gravite
- Regroupement par type d ecart
- Recommandation de normalisation
- Termes a surveiller dans le reste du document
- Remarques sur la coherence avec un glossaire existant

Regles de sortie :

- Distinguer clairement les elements a corriger, a surveiller et a conserver.
- Eviter les corrections mecaniques non justifiees.
- Produire des recommandations directement exploitables.
- Si une reformulation complete est preferable, l indiquer explicitement.

## Exemple bref d utilisation

```text
Detecte dans cet extrait les anglicismes, les calques et les formulations influencees par l anglais. Propose la correction la plus claire en francais pour un contexte documentaire gouvernemental.
```
