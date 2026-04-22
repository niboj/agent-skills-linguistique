---
name: linguistique-generer-glossaire
description: Utiliser ce skill quand il faut generer, structurer, enrichir ou maintenir un glossaire terminologique en francais a partir d un corpus, d une liste de termes ou d un glossaire existant, avec un terme principal unique par concept, des definitions riches et une tracabilite des sources.
---

# Skill: linguistique.generer-glossaire

## But

Generer, structurer, enrichir et maintenir un glossaire terminologique en francais, coherent, exploitable et aligne sur des regles de normalisation documentaire.

La skill aide l agent a stabiliser le vocabulaire du projet, a reduire les ambiguities, a harmoniser les termes employes dans les livrables et a assurer la tracabilite avec les sources de reference, notamment TOGAF et le GDT de l OQLF lorsque pertinent.

## Quand utiliser

- Quand il faut creer un glossaire initial a partir d un corpus documentaire.
- Quand il faut enrichir un glossaire existant sans recreer des entrees deja couvertes.
- Quand il faut harmoniser le vocabulaire d un projet methodologique, technique ou d architecture.
- Quand il faut reperer les termes nouveaux, ambigus, structurants ou utilises de maniere incoherente.
- Quand il faut produire une liste priorisee de fiches de glossaire a creer ou a completer.

## Quand ne pas utiliser

- Quand il faut seulement rediger une fiche terme isolee.
- Quand il faut seulement rechercher un terme dans le GDT.
- Quand il faut corriger un document complet sans produire ni enrichir un glossaire.
- Quand aucun corpus, aucune liste de termes ou aucun glossaire existant n est fourni.

## Intrants attendus

- Un corpus documentaire.
- Une liste de termes.
- Un glossaire existant.
- Un vocabulaire de reference.
- Une convention de nommage.
- Une regle redactionnelle.
- Un domaine.
- Un contexte d usage.
- Une cible de normalisation documentaire.

## Procedure

1. Identifier le perimetre du glossaire et les sources documentaires a analyser.
2. Extraire les termes metier, techniques, methodologiques et d architecture susceptibles de structurer le vocabulaire du projet.
3. Reperer les termes nouveaux, ambigus, structurants, redondants ou utilises de maniere incoherente.
4. Regrouper les formes qui renvoient au meme concept et detecter les doublons conceptuels.
5. Verifier pour chaque concept si une entree de glossaire existe deja.
6. Lorsqu un terme specialise reconnu par le GDT existe et correspond au sens vise, le retenir comme valeur principale.
7. Conserver le terme anglais dans un champ distinct lorsqu il est utile a la tracabilite ou a la comprehension.
8. Retenir un seul terme privilegie par concept.
9. Documenter les synonymes, variantes, traductions libres, termes concurrents et termes deconseilles sans les promouvoir comme valeurs principales.
10. Si aucun terme satisfaisant n est trouve dans le GDT, choisir un terme francais clair, coherent et stable, puis documenter le terme anglais de reference et, si pertinent, la justification du choix.
11. Rediger pour chaque entree une definition exhaustive, elaboree et contextualisee.
12. Harmoniser les listes fermees de valeurs et les designations recurrentes.
13. Identifier les entrees a ajouter en priorite, celles a fusionner et celles a valider.
14. Utiliser le gabarit de sortie integre ci dessous pour stabiliser la structure du glossaire.
15. Produire un glossaire directement exploitable ou une liste de fiches a creer selon la demande.

## Regles methodologiques

1. Les valeurs textuelles du glossaire doivent etre redigees en francais.
2. Lorsqu un terme specialise reconnu par le GDT existe et correspond au sens vise, ce terme doit etre retenu comme valeur principale.
3. Le terme anglais d origine peut etre conserve dans un attribut distinct, par exemple `Terme anglais`, pour la tracabilite.
4. Un seul terme privilegie doit etre retenu par concept.
5. Les synonymes, variantes, traductions libres, termes concurrents et anglicismes evitables ne doivent pas etre utilises comme valeur principale lorsqu un terme francais reconnu a ete retenu.
6. Si aucun terme satisfaisant n est trouve dans le GDT, utiliser un terme francais clair, coherent et stable, puis documenter le terme anglais de reference et, si pertinent, la justification du choix.
7. La coherence terminologique doit etre maintenue dans tous les livrables.

## Validations a effectuer

- Le glossaire couvre bien le perimetre documentaire vise.
- Chaque concept critique ne comporte qu un seul terme principal.
- Le terme anglais, s il existe, est place dans un champ distinct.
- Les definitions sont riches, contextualisees et coherentes avec le domaine.
- Les synonymes, variantes et termes deconseilles sont distingues du terme principal.
- Les doublons conceptuels sont signales ou fusionnes.
- Les termes a ajouter en priorite sont identifies.
- Les cas incertains ou insuffisamment fondes sont signales.
- Les sources sont indiquees.
- Les dates de mise a jour sont presentes.

## Format de sortie attendu

Produire le glossaire en Markdown en suivant cette structure :

```markdown
# Glossaire terminologique
```

Chaque entree doit contenir au minimum :

```markdown
## Terme

- Terme :
- Terme anglais :
- Categorie :
- Definition :
- Synonymes ou variantes :
- Termes deconseilles :
- Contexte d usage :
- Domaine ou domaines concernes :
- Source :
- Statut :
- Date de mise a jour :
```

Elements additionnels possibles si utiles :

- Phases ADM concernees
- Domaine de rattachement
- Justification terminologique
- Relations avec d autres termes
- Proprietaire
- Version

Regles de sortie :

- Eviter les doublons d entree.
- Signaler explicitement les entrees a confirmer ou a completer.
- Si le corpus est large, produire d abord les entrees prioritaires ou une liste de fiches a creer.
- Maintenir une structure stable d une entree a l autre.
- Rediger toutes les valeurs textuelles en francais.
- Retenir un seul terme principal par concept.
- Utiliser `A confirmer` quand une information necessaire ne peut pas etre etablie de facon fiable.
- Eviter les definitions trop courtes, circulaires ou purement tautologiques.

## Exemple bref d utilisation

```text
Genere un glossaire terminologique a partir de ce corpus de documents de gouvernance et d architecture. Repere les concepts structurants, elimine les doublons, propose un terme principal unique par concept et produis les entrees prioritaires selon le gabarit du depot.
```
