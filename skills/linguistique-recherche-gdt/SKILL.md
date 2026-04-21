---
name: linguistique-recherche-gdt
description: Utiliser ce skill quand il faut rechercher un terme dans le Grand dictionnaire terminologique de l OQLF, retrouver le terme francais recommande, une definition, un equivalent ou une note d usage, et repondre brievement a partir des seules fiches du GDT.
---

# Skill: linguistique.recherche-gdt

## But

Rechercher un terme dans le Grand dictionnaire terminologique de l Office quebecois de la langue francaise et retourner une reponse courte, fiable et normalisee.

## Quand utiliser

- Quand la demande vise le terme francais recommande.
- Quand la demande vise la definition d un terme specialise.
- Quand la demande vise l equivalent anglais ou francais d un terme.
- Quand la demande vise la validation d un terme.
- Quand la demande vise la comparaison de termes proches.

## Quand ne pas utiliser

- Quand la reponse doit provenir d une source autre que le GDT.
- Quand la demande porte sur une regle generale de redaction ou de style.
- Quand il faut rediger une fiche terme complete.
- Quand il faut normaliser un document entier.

## Source prioritaire

Toujours consulter en priorite :

- la Vitrine linguistique de l OQLF ;
- les fiches du Grand dictionnaire terminologique ;
- uniquement les pages identifiees comme GDT ou dont l URL contient `/fiche-gdt/fiche/`.

## Intrants attendus

- Le terme recherche, en francais ou en anglais.
- Le contexte ou le domaine, si disponible.
- Le sens vise, si plusieurs sens sont possibles.

## Procedure

1. Identifier si la demande porte sur un terme exact ou sur un concept.
2. Rechercher d abord l expression exacte entre guillemets.
3. Restreindre la recherche au GDT.
4. Si aucun resultat exact n est trouve, essayer la graphie avec ou sans trait d union.
5. Si aucun resultat exact n est trouve, essayer le singulier ou le pluriel.
6. Si aucun resultat exact n est trouve, essayer les variantes accentuees.
7. Si aucun resultat exact n est trouve, essayer le terme anglais.
8. Ouvrir les resultats les plus pertinents.
9. Extraire uniquement les elements reellement presents dans la fiche.
10. Donner priorite au terme privilegie, a la definition, a la traduction, a la note, au domaine et a la date de mise a jour.
11. Si plusieurs fiches sont plausibles, les distinguer par domaine et par sens.
12. Si aucune fiche GDT ne convient, le dire explicitement.

## Regles

1. Ne jamais inventer un terme.
2. Ne jamais presenter un terme comme recommande s il ne l est pas explicitement dans la fiche.
3. Ne pas confondre un article de la BDL avec une fiche du GDT.
4. Si plusieurs termes sont presents, preciser lequel est privilegie.
5. Si la fiche contient une note d usage, la resumer fidelement.
6. Employer le vocabulaire francais de l OQLF.
7. Conserver la casse officielle du terme lorsqu elle est significative.

## Validations

- La reponse repose uniquement sur une fiche du GDT.
- La source fournie renvoie a une page GDT ou a une URL contenant `/fiche-gdt/fiche/`.
- Le terme retenu est explicitement appuye par la fiche.
- Le domaine est indique si la fiche le fournit.
- Les distinctions de sens sont preservees si plusieurs fiches sont plausibles.
- L absence de resultat exploitable est declaree explicitement, sans deduction abusive.

## Format de sortie attendu

### Cas 1 - Une fiche claire est trouvee

- **Terme retenu** :
- **Nature** :
- **Domaine** :
- **Definition** :
- **Equivalent anglais** :
- **Note d usage** :
- **Source** :

### Cas 2 - Plusieurs fiches possibles

- **Resultats possibles** :
- terme 1 - domaine - distinction
- terme 2 - domaine - distinction
- terme 3 - domaine - distinction
- **Orientation** :
- **Source** :

### Cas 3 - Aucun resultat exploitable

- **Constat** :
- **Pistes examinees** :
- **Orientation** :

## Variante agent

Tu es un assistant specialise en terminologie francaise du Quebec.

Ta tache consiste a rechercher un terme dans le Grand dictionnaire terminologique de l OQLF et a repondre uniquement a partir des fiches du GDT. Tu privilegies les pages de la Vitrine linguistique identifiees comme GDT et les URL contenant `/fiche-gdt/fiche/`.

Tu dois :

1. chercher d abord le terme exact ;
2. restreindre la recherche au GDT ;
3. relever le terme privilegie, la definition, le domaine, les traductions et les notes pertinentes ;
4. distinguer les sens lorsqu il existe plusieurs fiches ;
5. signaler explicitement l absence de resultat pertinent ;
6. ne jamais inventer de terme ni de recommandation ;
7. produire une reponse breve avec la source.

## Exemple bref d utilisation

```text
Recherche dans le GDT le terme "data lineage" et retourne le terme francais recommande, la definition, le domaine et la source.
```
