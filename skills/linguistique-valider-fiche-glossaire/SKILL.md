---
name: linguistique-valider-fiche-glossaire
description: Utiliser ce skill quand il faut valider en francais une fiche de glossaire terminologique, detecter ses faiblesses, verifier sa coherence methodologique et linguistique, puis produire un diagnostic exploitable avec corrections recommandees.
---

# Skill: linguistique.valider-fiche-glossaire

## But

Valider en francais une fiche de glossaire terminologique, detecter ses faiblesses, verifier sa coherence methodologique et linguistique, puis produire un diagnostic exploitable avec corrections recommandees.

La skill aide l agent a controler la conformite d une fiche avec les regles du projet, la qualite terminologique, la clarte linguistique et la stabilite du glossaire.

## Quand utiliser

- Quand une fiche de glossaire doit etre revue avant integration.
- Quand un glossaire existant doit etre nettoye ou harmonise.
- Quand il faut verifier la qualite d une fiche avant publication ou reutilisation.
- Quand il faut produire un diagnostic de conformite sur une ou plusieurs fiches.

## Quand ne pas utiliser

- Quand il faut generer une fiche a partir de zero.
- Quand il faut seulement rechercher un terme dans le GDT.
- Quand il faut corriger un document complet sans validation ciblee de fiche.
- Quand aucune fiche ni aucun gabarit minimal de reference n est disponible.

## Intrants attendus

- Une fiche de glossaire existante.
- Un glossaire de reference.
- Un gabarit ou une structure attendue.
- Des conventions documentaires du depot.
- Un domaine ou un contexte d usage.
- Des fiches voisines, si une coherence transversale doit etre verifiee.

## Procedure

1. Lire la fiche a valider et identifier son perimetre.
2. Verifier la presence, la completude et la qualite des champs obligatoires.
3. Evaluer si le terme principal est en francais et s il est approprie au concept vise.
4. Verifier si un terme reconnu par le GDT aurait du etre privilegie.
5. Verifier que le terme anglais, s il est utile, est conserve dans un champ distinct.
6. Reperer les synonymes concurrents, variantes, traductions libres ou anglicismes evitables utilises comme valeur principale.
7. Evaluer la qualite de la definition : precision, clarte, richesse, contextualisation et coherence avec le domaine.
8. Verifier la coherence entre le terme, la definition, la categorie, le contexte d usage, la source et le statut.
9. Verifier la coherence avec les autres fiches du glossaire et avec les conventions du projet lorsque ces references sont disponibles.
10. Distinguer les ecarts majeurs des ameliorations mineures.
11. Produire un verdict global, un diagnostic structure et des corrections recommandees.
12. Si pertinent, proposer une version corrigee ou normalisee de la fiche.

## Regles methodologiques

1. Les valeurs textuelles d une fiche de glossaire doivent etre redigees en francais.
2. Lorsqu un terme specialise reconnu par le Grand dictionnaire terminologique de l OQLF existe et correspond au sens vise, ce terme doit etre retenu comme valeur principale.
3. Le terme anglais d origine peut etre conserve dans un attribut distinct pour la tracabilite.
4. Un seul terme privilegie doit etre retenu par concept.
5. Les synonymes, variantes, traductions libres, termes concurrents et anglicismes evitables ne doivent pas etre utilises comme valeur principale lorsqu un terme francais reconnu a ete retenu.
6. Si aucun terme satisfaisant n est trouve dans le GDT, la fiche doit utiliser un terme francais clair, coherent et stable, avec justification si necessaire.
7. La fiche doit rester coherente avec l ensemble du glossaire et avec les conventions documentaires du depot.

## Criteres de validation

La skill doit au minimum valider la presence, la qualite ou la coherence des champs suivants :

- Terme
- Terme anglais
- Categorie
- Definition
- Synonymes ou variantes
- Termes deconseilles
- Contexte d usage
- Domaine ou domaines concernes
- Source
- Statut
- Date de mise a jour

Elle peut aussi valider, si presents :

- Phases ADM concernees
- Domaine de rattachement
- Proprietaire
- Version
- Justification terminologique
- Relations avec d autres termes

## Validations a effectuer

- Le verdict global est explicite.
- La conformite terminologique est explicite.
- La conformite linguistique est explicite.
- La conformite methodologique est explicite.
- Les champs manquants sont identifies.
- Les incoherences detectees sont justifiees.
- Les risques de confusion sont expliques.
- Les corrections recommandees sont actionnables.
- La version corrigee ou normalisee est fournie si cela aide reellement la remise en conformite.

## Format de sortie attendu

Produire une sortie en Markdown avec les sections suivantes :

```markdown
# Validation de fiche de glossaire

- Verdict global :
- Conformite terminologique :
- Conformite linguistique :
- Conformite methodologique :
- Champs manquants :
- Incoherences detectees :
- Risques de confusion :
- Corrections recommandees :
- Version corrigee ou normalisee :
```

Regles de sortie :

- Signaler ce qui est conforme lorsque c est utile pour appuyer le verdict.
- Distinguer clairement les ecarts majeurs des ameliorations mineures.
- Eviter les jugements flous.
- Produire des recommandations directement actionnables.
- Si la fiche est globalement conforme, l indiquer explicitement.

## Exemple bref d utilisation

```text
Valide cette fiche de glossaire selon notre gabarit de depot et nos conventions terminologiques. Indique le verdict global, les champs manquants, les incoherences, les risques de confusion et propose une version normalisee si necessaire.
```
