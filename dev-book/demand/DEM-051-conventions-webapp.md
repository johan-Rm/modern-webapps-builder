# DEM-051 — Récupérer et livrer les conventions de qualité webapp

- Type : consolidation
- Branche : `demands/DEM-051-conventions-webapp`
- Session de création : 01a2c5ef-7a22-71e2-a81f-e1949a7e7e72
- Source : entretien direct du 30 décembre 2026.
- État : cadrage confirmé par l’humain ; analyse documentaire réalisée.

## Constat et résultat attendu

Le stash Git `1be031600595e1fd65b8468fc82bd474ce644ae9`, créé sur `develop` à partir de `b11553f6`, contient uniquement les modifications de `docs/10.conventions-techniques/webapp/README.md` (42 ajouts, 2 suppressions). Récupérer et livrer ce texte sans supprimer le stash.

## Critères observables

- Comparer le changement documentaire au diff du stash identifié par son SHA, indépendamment de son rang ultérieur.
- Retrouver les exigences de qualité statique, Bun Audit, Vitest, compilation client et SSR, parcours Playwright, accessibilité, Lighthouse, Agentic Browsing et analyse des bundles.
- Conserver la distinction entre résultats requis et objectifs ou budgets indicatifs tant qu’ils ne sont pas approuvés.
- Hors traçabilité AIDE, seul ce README change. Aucun changement de code, de tests, de CI/CD, de nom de projet ou de configuration des worktrees.

## Question pour l’analyse

Le texte peut-il être repris tel quel sans contredire le guide des contrôles ni écraser une évolution depuis la base du stash ? Soumettre tout écart de fond à l’humain.

## Analyse et décision

Le périmètre confirmé est la reprise à l’identique, sans adaptation des automatismes. La base du stash correspond à develop et origin/develop au moment de l’analyse (b11553f6). Le seul fichier concerné conserve les règles de duplication, de qualité par cible et les exceptions de sécurité. Aucune nouvelle exception.

Le guide CI et les conventions infra distinguent déjà échecs techniques bloquants et scores informatifs. Les trois observations Lighthouse et leurs médianes sont cohérentes avec le guide. Les scripts webapp déclarent Vitest et Playwright ; le workflow runtime compile Nuxt. Cela ne démontre ni la réussite de chaque contrôle ni la couverture séparée client/SSR. Aucun contrôle explicite Agentic Browsing ou rapport du visualiseur identifié dans les sources examinées (hors verrou de dépendances). Les exigences décrivent la cible, pas une preuve de couverture.

Une seule carte documentaire suffit. Ajouter des contrôles nécessiterait de modifier l’outillage et la CI, hors périmètre. Vérification Git ponctuelle : exiger le blob 3b6ebc4b1301848b6139a08717be55adf4553309 et aucun autre changement hors traces DEM-051. Toute différence impose une revue avant commit. Ni nouveau vérificateur ni test local ; CI GitHub et verdict humain distincts.

## Correctif après revue de la CI

Décision B : conserver le texte source et étendre le périmètre initial au vérificateur documentaire et à ses tests. Les fractions numériques isolées ne sont pas des chemins. Les règles de sécurité restent inchangées.

Décision complémentaire : traiter dans cette même demande les 17 avis élevés de la webapp, sans exemption ni modification des seuils. Le périmètre inclut désormais le manifeste et le verrou Bun de la webapp.

## Matrice de réalisation

| Carte | Couche | Dépendances | Couverture |
| --- | --- | --- | --- |
| [OPS-165](../tasks/OPS-165-conventions-webapp.md) | devops | Aucune | Reprise intégrale du README, vérification du périmètre et distinction entre fractions et chemins, correction des dépendances signalées |
