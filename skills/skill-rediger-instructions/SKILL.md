---
name: skill-rediger-instructions
description: Utiliser ce skill quand il faut ecrire ou reecrire un corps `SKILL.md` de haute qualite a partir d un concept de skill defini, avec procedures concretes, comportements par defaut, validation et contraintes decisives visibles directement dans la skill ou, seulement si indispensable, dans des scripts. Ne pas l utiliser pour decider du perimetre global de la skill ni pour optimiser uniquement le champ `description`. Keywords: write SKILL.md, procedural instructions, validation loop, self-contained skills.
---

# Skill: redaction des instructions de skill

## But

Ecrire un corps `SKILL.md` pret pour la production, procedural, reutilisable et calibre sur une tache reelle.

## Quand utiliser

- Quand le concept de skill existe deja et qu il faut un `SKILL.md` complet.
- Quand un `SKILL.md` existant est trop vague, trop large ou trop generique.
- Quand il faut ajouter des boucles de validation, des check-lists ou de la divulgation progressive.

## Ne pas utiliser

- Ne pas utiliser ce skill comme premiere etape si le perimetre reste flou.
- Ne pas l utiliser pour des reecritures limitees a la description.

## Entrees

- Un concept de skill cadre
- Les conventions existantes du depot
- Les contraintes specifiques qui doivent absolument influencer l execution

## Procedure

1. Confirmer l artefact cible, le chemin par defaut et les etapes sensibles a l echec.
2. Rediger un corps court autour de : But, Quand utiliser, Entrees, Procedure, Validation, Sortie.
3. Preferer les motifs suivants quand ils conviennent : gabarit pour une forme de sortie fixe, check-list pour un travail multi etapes dependant, boucle de validation pour une tache fragile, planifier puis executer pour les operations destructrices ou en lot.
4. Supprimer les anti motifs suivants : "best practices" sans comportement concret, longues sections de contexte que le modele connait deja, grands menus d options sans chemin par defaut, duplication d exemples ou de schemas entre plusieurs fichiers.
5. Ajouter une check-list seulement si le workflow contient plusieurs etapes dependantes.
6. Ajouter une boucle de validation si une sortie incorrecte serait couteuse ou facile a manquer.
7. Integrer dans `SKILL.md` toutes les contraintes decisives dont l agent a besoin presque a chaque execution.
8. Garder le corps assez leger pour etre charge confortablement comme contexte declenche.

## Validation

- Chaque etape change utilement le comportement de l agent.
- Le chemin par defaut est evident.
- Les branches optionnelles sont limitees et explicites.
- La skill reste autoportante sans lecture obligatoire d un fichier annexe.

## Sortie

- Un corps `SKILL.md` complet, pret pour le frontmatter et l empaquetage.
