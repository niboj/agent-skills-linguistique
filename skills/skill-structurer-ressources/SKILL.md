---
name: skill-structurer-ressources
description: Utiliser ce skill quand il faut decider si une skill doit ajouter des scripts, assets ou fichiers d evaluation, et structurer ces repertoires pour que `SKILL.md` reste concis tout en gardant les contraintes decisives visibles dans la skill elle-meme. Ne pas l utiliser pour ecrire les instructions centrales elles-memes. Keywords: scripts, assets, evals, folder layout, self-contained skills.
---

# Skill: structure des ressources de skill

## But

Concevoir la structure des dossiers de support d une skill sans alourdir `SKILL.md` et sans rendre son execution dependante d un dossier `references/`.

## Quand utiliser

- Quand une nouvelle skill a besoin de `references/`, `scripts/`, `assets/` ou `evals/`.
- Quand une skill existante est devenue trop volumineuse ou trop difficile a parcourir.
- Quand il faut sortir du detail hors de `SKILL.md`.

## Ne pas utiliser

- Ne pas utiliser ce skill pour cadrer la capacite elle-meme.
- Ne pas l utiliser pour revoir uniquement la qualite de formulation.

## Entrees

- Le concept de skill cible ou un brouillon de `SKILL.md`
- La nature des contenus a extraire ou a conserver dans le corps principal

## Procedure

1. Classer chaque bloc de contenu comme instructions centrales, logique executable, ressource de sortie ou donnees d evaluation.
2. Garder dans `SKILL.md` toutes les instructions et contraintes dont l agent a besoin presque a chaque execution.
3. Deplacer dans `scripts/` uniquement la logique deterministe et repetable qui serait fragile ou inutilement verbale dans le skill.
4. Placer dans `assets/` les gabarits de sortie ou les ressources binaires qui sont copies, transformes ou integres aux sorties.
5. Ajouter `evals/` quand la skill doit etre testee en regression dans le temps.
6. Eviter `references/` pour du contenu dont l absence casserait l execution normale du skill.

## Validation

- `SKILL.md` reste lisible et compact.
- Chaque fichier supplementaire existe pour une raison claire.
- Les contraintes decisives sont visibles dans `SKILL.md`.
- Les scripts sont justifies par la repetabilite ou la fiabilite.

## Sortie

- Une structure de dossiers recommandee pour la skill avec la justification de chaque sous-repertoire.
