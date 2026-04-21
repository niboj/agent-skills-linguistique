---
name: linguistique-controler-style
description: Utiliser ce skill quand il faut controler le style d un texte selon des regles de redaction explicites, signaler les formulations floues et proposer des corrections concises sans changer le fond.
---

# Skill: linguistique.controler-style

## But

Verifier le style d un texte au regard de regles de redaction stables et formuler des corrections ciblees.

## Quand utiliser

- Quand un texte doit devenir plus clair et plus formel.
- Quand des formulations vagues doivent etre corrigees.
- Quand une relecture stylistique ciblee est requise.

## Quand ne pas utiliser

- Quand il faut reecrire activement le texte pour appliquer un guide complet de redaction.
- Quand aucune regle de redaction explicite ou aucun objectif de style n est disponible.
- Quand il faut verifier la conformite d une structure, d un gabarit ou d une convention de nommage.
- Quand il faut changer le fond du texte.

## Intrants attendus

- Texte a controler.
- Regles de redaction, public cible ou objectif stylistique.
- Conventions terminologiques si disponibles.

## Procedure

1. Lire les regles de redaction applicables et le texte a corriger.
2. Reperer les phrases trop longues, vagues, redondantes ou jargon non defini.
3. Proposer des reformulations plus claires sans changer l intention.
4. Signaler les points qui relevent d une decision de fond.
5. Produire une liste d ecarts ou une version corrigee selon la demande.

## Regles de decision

1. Toute l analyse et toutes les recommandations sont redigees en francais.
2. Les conventions terminologiques approuvees priment sur une preference stylistique generale.
3. Une reformulation ne doit pas changer le fond du texte.
4. Une preference de style ne doit pas etre appliquee si elle deteriore la precision.
5. Les zones qui relevent d une decision de fond doivent etre signalees, pas corrigees arbitrairement.

## Validations a effectuer

- Les corrections respectent le fond.
- Le style devient plus clair et stable.
- Les regles imposees sont visibles dans le resultat.
- La justification est explicite.
- Le niveau de confiance est indique.

## Format de sortie attendu

Produire une sortie en Markdown avec les champs suivants :

```markdown
# Controle de style

- Perimetre traite :
- Constat sur le texte initial :
- Ajustements recommandes :
- Version revisee ou exemples de correction :
- Justification :
- Source :
- Niveau de confiance :
```

## Exemple bref d utilisation
```text
Controle le style de ce texte selon les regles suivantes : une phrase une idee, ton formel, aucune formulation vague et aucun anglicisme inutile.
```
