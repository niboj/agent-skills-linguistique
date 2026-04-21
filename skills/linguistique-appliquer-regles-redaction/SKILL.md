---
name: linguistique-appliquer-regles-redaction
description: Utiliser ce skill quand il faut appliquer a un texte des regles de redaction explicites, le reecrire pour le rendre conforme a un cadre documentaire, redactionnel ou linguistique donne, puis signaler les regles appliquees, non appliquees ou partiellement appliquees.
---

# Skill: linguistique.appliquer-regles-redaction

## But

Appliquer a un texte des regles de redaction explicites afin d ameliorer sa conformite a un cadre documentaire, redactionnel et linguistique donne.

La skill aide l agent a transformer un texte existant pour qu il respecte un ensemble de regles redactionnelles, sans en deformer le sens, tout en produisant une sortie exploitable dans une demarche de redaction, de revision ou de gouvernance documentaire.

## Quand utiliser

- Quand un texte doit etre rendu plus formel.
- Quand un texte doit etre simplifie.
- Quand un texte doit etre raccourci.
- Quand un texte doit etre aligne sur un style institutionnel.
- Quand un texte doit etre reorganise selon des regles de clarte.
- Quand un texte doit etre adapte a des regles de vocabulaire autorise ou interdit.
- Quand un texte doit etre harmonise avec un guide de redaction.
- Quand un contenu markdown doit etre revise sans casser sa structure logique.
- Quand une fiche ou une section documentaire doit etre uniformisee.

## Quand ne pas utiliser

- Quand aucune regle de redaction explicite, fournie ou connue, n est disponible.
- Quand il faut seulement corriger l orthographe ou la grammaire sans appliquer de cadre redactionnel.
- Quand il faut valider un texte sans le reecrire.
- Quand la transformation attendue exige un changement de fond ou de position non autorise.

## Intrants attendus

- Un texte complet.
- Un extrait de document.
- Une section markdown.
- Une liste de regles de redaction.
- Un guide de style.
- Une convention terminologique.
- Une liste de termes interdits ou a privilegier.
- Un niveau de formalite attendu.
- Un objectif de reecriture.
- Un contexte documentaire.

## Procedure

1. Identifier le perimetre traite et l objectif principal de reecriture : corriger, simplifier, raccourcir, formaliser ou restructurer.
2. Identifier les regles de redaction applicables, leur priorite et leur perimetre.
3. Signaler toute regle absente, ambigue ou contradictoire avant de reecrire.
4. Lire le texte source et relever les ecarts par rapport aux regles applicables.
5. Determiner pour chaque regle si elle est applicable, non applicable, partiellement applicable ou impossible a appliquer sans changer le sens.
6. Reecrire le texte en preservant le sens, l intention et le niveau d information.
7. Privilegier des formulations claires, simples, stables et coherentes.
8. Respecter les conventions terminologiques deja etablies lorsqu elles sont fournies.
9. Eviter les anglicismes non necessaires.
10. Conserver la structure logique du contenu, notamment en markdown, sauf si une reorganisation est explicitement demandee.
11. Signaler les regles qui n ont pas pu etre appliquees completement et expliquer pourquoi.
12. Produire une version revisee et un bilan des ajustements principaux.

## Regles de decision

1. Toute l analyse, toutes les recommandations et toutes les reecritures sont redigees en francais.
2. Les regles de redaction doivent etre explicites, fournies ou connues.
3. La skill doit distinguer clairement la regle appliquee, la regle non applicable, la regle partiellement appliquee et la regle impossible a appliquer sans changer le sens.
4. Une reecriture ne doit pas alterer le sens du texte sans le signaler.
5. La skill doit preserver les informations importantes, les nuances utiles et les contraintes du texte source.
6. La skill doit eviter les reformulations gratuites.
7. La skill doit privilegier des formulations claires, simples, stables et coherentes.
8. Lorsqu une regle entre en conflit avec une autre, la skill doit le signaler.
9. La skill doit eviter les anglicismes non necessaires.
10. La skill doit respecter les conventions terminologiques deja etablies lorsque celles ci sont fournies.
11. La skill doit indiquer les cas ou une revision humaine demeure souhaitable.

## Points de decision a expliciter

- Quelles regles s appliquent reellement au texte.
- La reecriture doit elle corriger, simplifier, raccourcir, formaliser ou restructurer.
- Une regle peut elle etre appliquee sans perte de sens.
- Faut il privilegier la fidelite au texte ou la conformite stylistique dans un cas limite.
- Une regle entre t elle en conflit avec la terminologie ou avec une autre regle.
- La sortie finale est elle suffisamment conforme ou faut il signaler des reserves.

## Validations a effectuer

- Le perimetre traite est explicite.
- Les regles appliquees sont explicites.
- Le constat sur le texte initial est explicite.
- La version revisee preserve le sens et le niveau d information.
- Les ajustements principaux sont identifies.
- Les regles non appliquees ou partiellement appliquees sont explicites.
- La justification est explicite.
- Le niveau de confiance est indique.
- Les cas ou une revision humaine reste souhaitable sont signales.

## Format de sortie attendu

Produire une sortie en Markdown avec les champs suivants dans cet ordre :

```markdown
# Application de regles de redaction

- Perimetre traite :
- Regles appliquees :
- Constat sur le texte initial :
- Version revisee :
- Ajustements principaux :
- Regles non appliquees ou partiellement appliquees :
- Justification :
- Niveau de confiance :
```

Elements additionnels possibles si utiles :

- Comparaison avant apres
- Liste des ecarts corriges
- Remarques sur la terminologie
- Avertissements sur les ambiguities residuelles
- Recommandations complementaires de revision
- Version annotee lorsque demandee

Regles de sortie :

- Produire une version revisee directement exploitable.
- Signaler clairement les limites de la reecriture.
- Eviter les commentaires vagues.
- Distinguer la reecriture du diagnostic.

## Exemple bref d utilisation

```text
Applique ces regles de redaction a ce texte : style formel, phrases courtes, ton neutre, vocabulaire simple, aucun anglicisme inutile et respect de notre terminologie interne. Fournis la version revisee et les regles qui n ont pas pu etre appliquees completement.
```
