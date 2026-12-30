# Application web

## Rôle et responsabilités

- Héberger les **sites publics**, le Dashboard, le BFF, les services et le code partagé de l’application.
- Regrouper les **tests applicatifs** et les données de démonstration.
- Définir les exigences de **qualité du code**, de sécurité, de tests, de compilation et d’audit des pages et des bundles.

## Conventions techniques

### Qualité statique du code

Vérifier le code sans le modifier automatiquement. Exiger les trois résultats suivants :

- **ESLint** : aucune erreur ni aucun avertissement.
- **Prettier** : tous les fichiers contrôlés respectent le format attendu.
- **vue-tsc** : aucune erreur de typage dans le code TypeScript et les composants Vue de chaque cible.

### Qualité applicative par cible

Les contrôles de qualité examinent le code de la **cible**, le catalogue immobilier, le BFF, les services et le code partagé, y compris lorsque la cible ne les utilise pas. Les scripts d’outillage sont exclus.

- Signaler pour relecture une fonction de plus de **50 lignes** ou de complexité supérieure à **10**. Les fonctions imbriquées comptent dans la longueur, mais pas dans la complexité de leur parent.
- Bloquer les instructions `debugger` et signaler les journaux susceptibles de contenir des données de requête ou de réponse. Une exception à un blocage identifie un fichier, une ligne et une empreinte et indique sa justification, son approbation humaine et son expiration. Refuser les exceptions invalides ou expirées et les instructions sans exception valable.

### Duplication de code applicatif

Examiner séparément les **composables JavaScript et TypeScript**, la **logique applicative** (composables, services JavaScript et TypeScript et blocs `script setup` Vue, comparés entre eux) et les **blocs template Vue**. Le contrôle couvre les sources applicatives du socle, du BFF, des services, du code partagé, du Dashboard et des sites, sans séparer les cibles. Les tests, déclarations de types et sources générées ne font pas partie du corpus.

Signaler les fragments textuels identiques d’au moins **10 lignes non vides et 200 caractères** après normalisation des espaces. Indiquer les deux fichiers et leurs lignes d’origine. Un signalement demande une relecture, pas une mutualisation automatique. L’automatisation historique par cible conserve son périmètre et compare aussi avec les autres cibles.

### Audit des dépendances

Utiliser **Bun Audit** pour examiner les avis de sécurité connus pour les dépendances du **produit et de l’outillage**, y compris les dépendances de développement.

- Bloquer les avis **high et critical** non exemptés. Les niveaux inférieurs sont informatifs.
- Limiter toute exception à un paquet et un avis précis, avec une justification et une échéance valide. Refuser les exceptions expirées.
- Signaler les paquets non analysés et refuser un inventaire absent, une analyse incomplète ou une réponse inexploitable.
- Conserver les empreintes des inventaires et les résultats sans exposer de secrets. Ne pas corriger les dépendances automatiquement.

### Tests unitaires

Vérifier avec **Vitest** les comportements attendus, les cas limites et les erreurs. Exiger la réussite de tous les tests unitaires requis. Un test ignoré ne compte pas comme réussi.

### Compilation de production

Pour chaque cible, vérifier séparément que **Vite** compile sans erreur le code client exécuté dans le navigateur et le code serveur destiné au rendu côté serveur (SSR). La réussite d’une seule compilation ne suffit pas.

### Parcours de bout en bout et accessibilité

Exécuter les scénarios **Playwright** sur la version compilée pour la production, servie dans un environnement isolé. Exiger la réussite de tous les parcours requis.

Vérifier notamment la navigation au clavier, l’ordre et la visibilité du focus et les noms accessibles des commandes. Ces vérifications complètent l’audit Lighthouse sans se substituer à une évaluation humaine.

### Audits des pages

Mesurer avec **Lighthouse** les performances mobiles, l’accessibilité et les bonnes pratiques. Évaluer le référencement (SEO) sur les pages publiques indexables. Pour **Agentic Browsing**, présenter les résultats de chaque audit applicable sans calculer de score global.

Effectuer trois observations par route et par profil. Conserver les rapports et comparer les médianes des scores aux objectifs indicatifs suivants :

- Performance mobile : **90/100** au minimum.
- Accessibilité : **100/100**.
- Bonnes pratiques et SEO : **95/100** au minimum pour chaque catégorie.

Les résultats restent informatifs jusqu’à la mesure de l’existant et à la validation humaine des seuils. Seul le non-respect d’un seuil approuvé devient bloquant. Une erreur d’exécution ou l’absence d’un résultat requis bloque le contrôle indépendamment des scores.

### Analyse des bundles

Produire avec **rollup-plugin-visualizer** deux rapports par cible : un pour le bundle client et un pour le bundle serveur SSR. Identifier les modules qui contribuent le plus à la taille de chaque bundle.

Mesurer séparément les tailles de référence à conditions de compilation et de compression identiques. Définir un budget par bundle en précisant son périmètre, son unité et le mode de compression. Les tailles restent informatives jusqu’à la validation humaine du budget correspondant. Tout dépassement de ce budget devient alors bloquant.
