# OPS-165 — Reprendre les conventions de qualité webapp

- Demande : [DEM-051](../demand/DEM-051-conventions-webapp.md)
- Type : consolidation
- Session de création : `01a2c5ef-7a22-71e2-a81f-e1949a7e7e72`
- Couche : devops
- Branche : `demands/DEM-051-conventions-webapp`
- Worktree : `.worktrees/DEM-051-conventions-webapp` depuis le dépôt principal
- Dépendances : aucune
- État : revue humaine avant commit.

## Objectif et critères

Reprendre le [README webapp](../../docs/10.conventions-techniques/webapp/README.md) à l’identique depuis le stash référencé dans DEM-051, sans le supprimer. Ne modifier ni les automatismes ni les seuils du texte source. Seules la demande et cette carte accompagnent le README.

## Vérifications et limites

Comparer le contenu Git au blob source et contrôler la liste des fichiers. Toute différence non prévue suspend le commit. La CI GitHub reste à vérifier ; elle ne prouve pas à elle seule que toutes les exigences décrites sont automatisées. Aucun test local pour cette reprise documentaire.

Preuve Git : contenu identique au blob `3b6ebc4b1301848b6139a08717be55adf4553309` (42 ajouts, 2 suppressions par rapport à la base). Périmètre limité aux trois fichiers prévus.
