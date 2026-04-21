---
name: linguistique-verifier-conventions
description: Utiliser ce skill quand il faut verifier la conformite d un contenu a des conventions documentaires, terminologiques, redactionnelles ou de nommage explicites, qualifier les ecarts et produire un rapport stable de conformite exploitable dans un depot documentaire.
---

# Skill: linguistique.verifier-conventions

## But

Verifier la conformite d un contenu aux conventions documentaires, terminologiques, redactionnelles ou de nommage applicables dans un depot de documentation.

La skill aide l agent a relever les ecarts, les absences, les incoherences et les non conformites, puis a produire une sortie stable et exploitable dans une demarche de gouvernance documentaire.

## Quand utiliser

- Quand un document doit etre verifie contre un gabarit ou un modele documentaire.
- Quand une fiche de glossaire doit etre verifiee contre un modele de fiche.
- Quand une liste de termes doit etre verifiee contre une convention terminologique.
- Quand des noms de services, de champs, de sections ou de fichiers doivent etre verifies contre une convention de nommage.
- Quand un texte doit etre verifie contre des regles de redaction.
- Quand un contenu markdown doit etre verifie contre une structure attendue.
- Quand un ensemble de fiches ou une nomenclature doit etre controle selon des regles explicites.

## Quand ne pas utiliser

- Quand aucune convention explicite, fournie ou connue, n est disponible.
- Quand il faut corriger directement un contenu sans produire de verification de conformite.
- Quand l objectif principal est la revision stylistique libre ou la normalisation terminologique sans grille de conformite.
- Quand l evaluation attendue releve d un jugement metier sans convention documentee.

## Intrants attendus

- Un document.
- Un extrait de texte.
- Une fiche.
- Une liste de termes.
- Une convention de nommage.
- Un gabarit.
- Une grille de validation.
- Une regle de redaction.
- Une structure attendue.
- Une liste de champs obligatoires.
- Une liste de valeurs autorisees.
- Un glossaire de reference.

## Procedure

1. Identifier le contenu a verifier et son perimetre.
2. Identifier les conventions applicables, leur ordre de priorite et leur perimetre d application.
3. Si plusieurs conventions se contredisent, le signaler explicitement avant de conclure.
4. Lire le contenu en relevant les elements verifiables : structure, champs, valeurs, vocabulaire, nommage, casse, categorie, redaction.
5. Associer chaque controle a une convention explicite, fournie ou connue.
6. Evaluer chaque element comme conforme, partiellement conforme, non conforme ou non verifiable faute d information.
7. Qualifier l ecart observe comme ecart de forme, de structure, de vocabulaire, de valeur ou de redaction.
8. Distinguer les ecarts majeurs des ecarts mineurs selon leur impact sur la comprehension, la gouvernance ou l exploitabilite.
9. Signaler les elements conformes lorsque cela aide a comprendre la portee de la verification.
10. Proposer une correction, une normalisation ou une action de remise en conformite en preservant le sens du contenu.
11. En cas d ambiguite, documenter l incertitude au lieu de trancher artificiellement.
12. Produire un rapport de conformite clair, justifie et directement exploitable.

## Regles de decision

1. Toute l analyse et toutes les recommandations sont redigees en francais.
2. La verification doit se faire par rapport a des conventions explicites, fournies ou connues.
3. La skill doit distinguer clairement conforme, partiellement conforme, non conforme et non verifiable faute d information.
4. Un ecart ne doit pas etre signale sans reference a une convention applicable.
5. La skill doit eviter les jugements subjectifs non fondes.
6. Si plusieurs conventions se contredisent, la skill doit le signaler explicitement.
7. Lorsqu une convention interne existe, elle doit etre priorisee sur une preference generale non formalisee.
8. La skill doit preserver le sens du contenu lorsqu elle propose une correction.
9. En cas d ambiguite, la skill doit documenter l incertitude au lieu de trancher artificiellement.
10. Les recommandations doivent etre concretes, justifiees et applicables.

## Points de decision a expliciter

- Quelle convention s applique reellement au contenu verifie.
- L element est il conforme, partiellement conforme ou non conforme.
- L ecart est il de forme, de structure, de vocabulaire, de valeur ou de redaction.
- L ecart est il mineur ou majeur.
- Une correction immediate est elle possible.
- L absence de conformite provient elle d une regle absente, ambigue ou contradictoire.
- La non conformite doit elle mener a une correction, a une clarification de convention ou a une decision de gouvernance.

## Validations a effectuer

- Le perimetre verifie est explicite.
- La convention ou la regle appliquee est explicite.
- L element verifie est clairement identifie.
- Le constat est justifie par une convention applicable.
- Le niveau de conformite est explicite.
- L ecart observe est localisable ou identifiable.
- La correction ou l action recommandee est concrete.
- La source ou la reference est indiquee.
- Le niveau de confiance est indique.
- Les elements non verifiables sont signales separement.

## Format de sortie attendu

Produire une sortie en Markdown avec les champs suivants dans cet ordre :

```markdown
# Verification de conventions

- Perimetre verifie :
- Convention ou regle appliquee :
- Element verifie :
- Constat :
- Niveau de conformite :
- Ecart observe :
- Correction ou action recommandee :
- Justification :
- Source ou reference :
- Niveau de confiance :
```

Elements additionnels possibles si utiles :

- Regroupement des ecarts par gravite
- Synthese globale de conformite
- Tableau de conformite
- Liste des elements non verifiables
- Recommandations prioritaires
- Taux de conformite estime
- Impacts documentaires ou terminologiques

Regles de sortie :

- Distinguer clairement les ecarts majeurs, les ecarts mineurs et les elements non verifiables.
- Ne pas conclure a une non conformite sans convention de reference.
- Favoriser des recommandations directement applicables.
- Signaler toute contradiction entre conventions.

## Exemple bref d utilisation

```text
Verifie cette fiche de glossaire contre notre modele de fiche, notre convention de nommage et nos champs obligatoires. Distingue les ecarts majeurs, mineurs et les points non verifiables.
```
