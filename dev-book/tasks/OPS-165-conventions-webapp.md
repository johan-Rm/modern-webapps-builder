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

## Correctif documentaire — en revue avant commit

La reprise initiale a été validée. La CI a échoué sur la documentation ; la reproduction humaine signale trois scores Lighthouse comme chemins interdits. Décision B : corriger le détecteur, sans modifier le README.

Accepter les fractions numériques isolées, y compris en gras ou suivies d’un point. Refuser les chemins avec extension, suffixe, préfixe ou segment supplémentaire, même après un score valide sur la même ligne. Une paire numérique sans autre indice est interprétée comme une fraction.

Contrôles GitHub attendus : internal-tests-verifiers et conventions-tests-docs. Aucun test local lancé par l’agent. L’échec de l’audit de sécurité reste distinct.

## Correctif de sécurité — en revue avant commit

L’humain a reproduit les 17 avis élevés de la CI et retenu leur traitement dans cette demande. Versions verrouillées hors des plages signalées par le registre npm : node-forge 1.6.0 (13 avis), domutils 4.1.2 (2) et tar 8.2.3 (2). Aucun changement de seuil ni d’exemption.

Le chargeur SVG utilise SVGO puis css-select, qui déclare domutils 3. La résolution forcée en version 4 impose de vérifier la compatibilité lors de la compilation. Attendre sur GitHub l’installation avec verrou figé, l’audit sans avis élevé ou critique non exempté et les contrôles de compilation et d’exécution. Le rapport initial ne valide pas les nouvelles versions.
