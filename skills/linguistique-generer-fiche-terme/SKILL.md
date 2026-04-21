---
name: linguistique-generer-fiche-terme
description: Utiliser ce skill quand il faut rediger une fiche terme terminologique complete en francais, stable d une execution a l autre, avec terme principal, definition, variantes, contexte d usage, domaine, source, statut et justification terminologique si le GDT ne fournit pas de terme adequat.
---

# Skill: linguistique.generer-fiche-terme

## But

Produire une fiche terme terminologique complete, coherente et homogene en francais.

La skill aide l agent a retenir un terme principal unique par concept, a documenter les variantes utiles et a rendre explicite la source du choix terminologique.

## Quand utiliser

- Quand un terme doit etre formalise dans une fiche stable et reutilisable.
- Quand un glossaire, un referentiel ou une documentation exige une entree terminologique complete.
- Quand il faut justifier le choix d un terme principal en fonction du GDT, du contexte d usage et du domaine.
- Quand l agent dispose d un terme, d un concept, d un contexte ou d un ensemble de sources a structurer dans une fiche.

## Quand ne pas utiliser

- Quand il faut seulement rechercher un terme dans le GDT sans rediger de fiche.
- Quand il faut comparer plusieurs termes sans produire de fiche finale.
- Quand il faut reviser un document complet ou normaliser tout un glossaire.
- Quand les informations minimales sur le concept, le contexte ou la source sont absentes et qu aucune fiche prudente ne peut etre produite.

## Intrants attendus

- Le concept a documenter ou le terme a traiter.
- Le sens vise.
- Le domaine ou les domaines concernes.
- Le contexte d usage ou un extrait representatif.
- Les sources disponibles.
- Le terme anglais, si pertinent.
- Les synonymes, variantes ou termes en concurrence, si connus.

## Procedure

1. Identifier le concept vise et verifier qu il correspond a une seule notion stable.
2. Determiner le domaine, le contexte d usage et le niveau de precision attendu.
3. Rechercher si un terme francais reconnu par le GDT correspond exactement au sens vise.
4. Si un terme GDT adequat existe, le retenir comme terme principal.
5. Si plusieurs termes sont trouves, evaluer leur adequation selon le sens, le domaine et le contexte d usage.
6. Si aucun terme GDT adequat n existe, choisir un terme francais clair, coherent et stable.
7. Dans ce cas, documenter explicitement la justification du choix.
8. Conserver le terme anglais dans un champ distinct seulement s il est utile a la comprehension, a la traçabilite ou a l alignement documentaire.
9. Rediger tous les champs de la fiche en francais, y compris les notes et les justifications.
10. Renseigner les synonymes, variantes et termes deconseilles sans multiplier les termes principaux.
11. Rediger une definition exhaustive, elaboree et contextualisee qui explique clairement le concept, ses limites utiles et son emploi dans le domaine vise.
12. Utiliser le gabarit de reference [references/gabarit-fiche-terme.md](/mnt/c/users/jobph02/git/agent-skills-linguistique/skills/linguistique-generer-fiche-terme/references/gabarit-fiche-terme.md) pour stabiliser la structure de sortie.
13. Verifier la coherence entre le terme principal, la definition, le domaine, le contexte d usage et le statut.
14. Produire la fiche selon le format de sortie attendu.

## Regles de decision terminologique

1. Toutes les valeurs textuelles de la fiche sont redigees en francais.
2. Lorsqu un terme reconnu par le GDT existe et correspond au sens vise, il doit etre retenu comme terme principal.
3. Le terme anglais est conserve en appui, jamais comme terme principal.
4. Un seul terme privilegie est autorise par concept.
5. Les anglicismes evitables ne doivent pas etre retenus comme terme principal.
6. Si aucun terme GDT adequat n existe, utiliser un terme francais clair, coherent et stable.
7. Dans ce cas, documenter explicitement la justification du choix.
8. Les synonymes, variantes et termes deconseilles doivent etre distingues du terme principal.
9. La source du terme retenu ou de la justification doit etre explicite.
10. En cas d ambiguite sur le sens, le domaine ou le contexte, signaler l incertitude dans la fiche.

## Validations a effectuer

- Le concept documente est unique et clairement delimite.
- Le terme principal est unique.
- Le terme principal est en francais.
- Le terme principal n est pas un anglicisme evitable.
- Le terme principal correspond au sens vise.
- Le terme anglais, s il existe, se trouve dans un champ distinct.
- La definition est riche, claire, contextualisee et coherente avec le terme, le domaine et le contexte d usage.
- Les synonymes ou variantes ne contredisent pas le terme principal.
- Les termes deconseilles sont justifies ou au moins identifies clairement.
- La source est indiquee.
- Le statut est indique.
- La date de mise a jour est presente.
- Si aucun terme GDT adequat n existe, la justification du choix est presente.

## Format de sortie attendu

Produire une fiche en Markdown en suivant le gabarit [references/gabarit-fiche-terme.md](/mnt/c/users/jobph02/git/agent-skills-linguistique/skills/linguistique-generer-fiche-terme/references/gabarit-fiche-terme.md).

Le format minimal attendu contient les champs suivants dans cet ordre :

```markdown
# Fiche terme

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

- Notes terminologiques :
- Justification du choix :
- Relations avec d autres termes :
- Terme generique :
- Terme specifique :
- Equivalents connexes :
```

Regles de sortie :

- Conserver tous les champs obligatoires.
- Conserver les champs optionnels seulement s ils apportent une information utile.
- Utiliser `A confirmer` quand une information necessaire ne peut pas etre etablie de facon fiable.
- Ne jamais mettre plus d un terme principal.
- Ne pas transformer le terme anglais en equivalent principal.

## Exemple bref d utilisation

```text
Genere une fiche terme pour "cadre de capacites" dans un contexte de gouvernance documentaire. Verifie d abord si un terme du GDT correspond au sens vise. Si aucun terme adequat n existe, propose un terme francais stable et justifie le choix.
```
