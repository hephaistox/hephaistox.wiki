# Automaton — document de conception

## Objet

Automaton est une bibliothèque Clojure/ClojureScript d'expérimentation en optimisation et en simulation. Elle enchaîne des briques typées depuis des scénarios jusqu'à des critères, de façon reproductible, parallélisable et rejouable. Le métalangage est le français : une skill et la bibliothèque génèrent, à partir d'une description en français, un petit projet de quelques centaines de lignes qui assemble les briques.

Usage visé : un vrai problème d'usine. Validation : reproduire d'abord les résultats publiés du job shop de la thèse.

## Existant

- Générateur aléatoire aux tirages identiques en Clojure et en ClojureScript, en version optimisée et en version simple.
- Moteur de simulation : sémaphores, réservation de ressources, ordonnanceur d'événements.
- Critères numériques, vectoriels hiérarchiques et pondérés.
- Générateur de scénarios : code perdu, conception connue.

## Chaîne de transformation

Générateur de scénarios → normalisation → optimiseur, qui enveloppe la suite → représentation → évaluation → solution → évaluation de critère → critère.

- **Évaluation** (vocabulaire de la thèse) : transformation d'une représentation en solution. Elle est abstraite : décodage direct (par exemple un vecteur avec répétition des jobs transformé en ordonnancement semi-actif daté), simulation, chaîne de Markov, graphe stochastique, programme linéaire en nombres entiers. Plusieurs évaluations peuvent s'enchaîner si leurs types se raccordent.
- **Évaluation de critère** : transformation d'une solution en critère. C'est là que se fait l'agrégation des réplications (moyenne, quantile à 90 %, pire cas).

## Familles de problèmes

Une famille (par exemple le job shop) se compose de deux niveaux.

1. **Normalisation** : étape séparée en amont, partagée par toutes les représentations de la famille. Elle transforme un scénario brut en **instance indexée** : opérations numérotées de 0 à n-1, table d'indice vers la description complète, identifiants métier convertis une seule fois. Elle gère la forme des instances (carrées, rectangulaires, arbitraires).
2. **Bibliothèque de représentations** : pour une même instance indexée, plusieurs représentations, chacune avec la génération d'une représentation aléatoire valide, ses voisinages et ses opérateurs applicables.

Règles :

- La représentation ne contient que des indices denses ; jamais la map complète d'une opération. Cela garde les opérateurs génériques, le hachage et le cache simples, et permet de reproduire directement la littérature.
- L'évaluation consulte la description des opérations dans l'instance indexée.
- L'optimiseur ne connaît que l'espace de représentation : il reste générique.
- Une même instance indexée permet de composer plusieurs solveurs (représentation, évaluation, optimiseur).

## Annuaire des variantes

Chaque brique déclare les types qu'elle consomme et produit, avec des schémas Malli nommés. La compatibilité se déduit des types. Un type de représentation précise la forme et le domaine, par exemple « permutation avec répétition sur 0 à n-1, relative à telle instance ».

## Scénarios

Types de générateurs : instance unique, mélange aléatoire, énumération (plan factoriel complet), tirage aléatoire, hypercube latin. En entrée : une graine maîtresse. Chaque scénario a un identifiant stable, obtenu par hachage de ses paramètres.

## Aléa et graines

Trois niveaux d'aléa :

1. Scénarios : énumération, sans aléa propre.
2. Optimisation : une graine d'optimisation, plusieurs runs.
3. Évaluation : des réplications.

Graines par adresse :

- L'adresse se construit pendant l'exécution : graine de l'enfant = hachage (graine du parent, numéro de l'enfant), à la manière de `fold_in` (JAX) ou de SplitMix64.
- Alternative : sauts xoshiro (un long jump entre niveaux, un jump simple entre réplications).
- Les numéros sont déterministes, jamais tirés de l'ordre des threads.
- Nombres aléatoires communs : même graine de réplication pour toutes les solutions comparées.
- Un sous-flux sans état par variable aléatoire instanciée : le k-ième tirage = hachage (graine, k).

## Parallélisme

**Local** : se méfier des limites de `pmap` ; utiliser un pool fixe (claypoole) et ne paralléliser qu'un seul niveau.

**Distribué** :

- Les workers viennent chercher les tâches.
- L'identifiant d'une tâche est son adresse : refaire une tâche est sans danger.
- La file est une table Postgres, avec `SKIP LOCKED` et un délai d'expiration.
- Tâches de quelques secondes à quelques minutes ; chaque résultat est enregistré dès qu'il est fini.
- Choix assumé : une instance de plus plutôt que de la robustesse.

## Artefact d'expérience

- Blob EDN immuable : `deps.edn`, namespace d'assemblage, paramètres. Son identifiant est le hachage de son contenu, et il sert de racine aux adresses.
- Résultats stockés dans une table à part.
- Les workers chargent le code avec `load-string` et `add-lib` (Clojure 1.12) ; briques préinstallées, versions figées par SHA Git.
- Java 17 : calculs flottants strictement déterministes d'une machine à l'autre.

## Programmation linéaire

- Pour un scénario donné, la représentation peut être unique.
- Type de solution spécifique : meilleure solution connue, borne inférieure, écart, statut. Le critère peut exploiter cet intervalle.
- Trois couches : **spécifique** (instance indexée vers modèle en données Clojure) ; **générique** (écriture LP ou MPS, appel du solveur, HiGHS plutôt que GLPK, lecture du résultat) ; **retour** vers la chaîne.
- API directe nécessaire plus tard pour le branch and cut (callbacks).
- Version du solveur enregistrée avec les résultats.

## Débogage et visualisation

- Briques instrumentées : événements de début et de fin avec leur adresse, comme des spans.
- Traces légères pendant le run ; rejeu d'une adresse isolée en trace complète, grâce au déterminisme.
- Affichage avec Portal (`tap>`), éventuellement intégré à l'application.

## Points à traiter

- Nombre adaptatif de réplications.
- Solutions infaisables : pénalité, réparation ou rejet.
- Cache des évaluations par hachage (solution, adresse).
- Calage des lois de probabilité sur les données de l'usine.

## Tests

- Tests générés à partir de la spec, pas du code.
- Tests par propriétés avec test.check.
- Test d'intégration : job shop de la thèse, en reproduisant d'abord les résultats publiés.

## Démarche sur le problème d'usine

1. Commencer par la programmation linéaire.
2. Relâcher les contraintes avec la simulation.
3. Comparer à la pratique actuelle de l'usine, avec le budget de calcul réel et quelques graines.

## Estimation

Avec l'existant : quelques semaines à temps partiel. La skill elle-même : quelques jours.
