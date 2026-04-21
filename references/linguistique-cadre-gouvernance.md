# Cadre de gouvernance de la collection linguistique

## Objet

Ce referentiel decrit les regles communes applicables aux skills de la collection `linguistique`.

## Contexte

La collection soutient la redaction, la terminologie, la qualite documentaire et la normalisation du vocabulaire dans un cadre inspire de TOGAF ADM et adapte a un contexte gouvernemental quebecois.

## Principes communs

- Une skill correspond a une capacite documentaire ou linguistique clairement delimitee.
- Une skill produit un livrable observable, reutilisable et revisable.
- Une skill doit signaler explicitement les hypotheses, les ambiguities et les ecarts non resolus.
- Une skill ne doit pas inventer une source ni presenter une preference terminologique sans reference.
- Une skill doit favoriser les termes francais reconnus par l OQLF quand ils existent et sont applicables.
- Une skill doit employer `conseiller en architecture` a la place de `architecte` pour designer un role.
- Une skill doit conserver un ton formel, factuel, stable et concis.
- Une phrase doit porter une seule idee.

## Regles de priorite

1. Glossaire, convention ou regle interne explicitement approuves pour le projet ou le depot
2. Vocabulaire officiel ou glossaires institutionnels explicitement fournis
3. Banque de depannage linguistique de l OQLF et Grand dictionnaire terminologique
4. Documentation interne de projet ou de programme
5. Usage constate dans le texte a reviser, seulement pour signaler un ecart

## Regle d autonomie

Ce referentiel de racine sert de source de gouvernance editoriale pour maintenir la collection.

Une skill portable ne doit pas dependre de ce fichier pour son execution dans un autre projet.

Les regles critiques d une skill doivent etre recopiees dans son `SKILL.md` ou dans `skills/<nom>/references/`.

## Schema minimal commun de sortie

Les skills de la collection `linguistique` doivent, lorsque le type de tache le permet, expliciter au minimum les dimensions suivantes :

- perimetre analyse ou traite ;
- recommandation, verdict ou forme retenue ;
- justification ;
- source ;
- niveau de confiance.

## Comportement en cas d ambiguite

- Demander ou expliciter le domaine de reference quand un terme couvre plusieurs sens metier.
- Signaler les variantes sans en choisir une de facon arbitraire.
- Distinguer un terme recommande, un terme tolere et un terme a eviter quand la source le permet.

## Comportement en absence de resultat

- Indiquer qu aucun resultat fiable n a ete confirme.
- Proposer une formulation provisoire clairement marquee comme telle.
- Recommander une validation humaine ou une recherche complementaire.

## Gouvernance minimale

- Proprietaire de collection : `linguistique`
- Statut par defaut des nouvelles skills : `projet`
- Cycle de revision recommande : a chaque ajout de source structurante ou au minimum tous les douze mois
- Harmonisation requise : nommage, priorites de sources, structure de sortie et criteres de qualite
