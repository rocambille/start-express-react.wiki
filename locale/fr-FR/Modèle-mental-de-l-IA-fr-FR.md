**Résumé** : Cette page explique la philosophie "AI-Native" de StartER et pourquoi son architecture est particulièrement adaptée à la co-création avec des agents IA.

**Ce que vous apprendrez :**
- Identifier les principes architecturaux clés qui rendent StartER lisible pour les agents IA
- Comprendre la philosophie « Zéro-Magie » et ses implications pratiques
- Utiliser les contrats comme spécifications lisibles par l'IA

## Pourquoi la "Zéro Magie" est cruciale pour l'IA

Les agents IA fonctionnent en prédisant les prochains tokens en fonction du contexte. Lorsqu'un framework utilise de la "Magie" (middleware caché, ORM complexe, injection de dépendances dynamique, etc.), cette logique est invisible pour la fenêtre de contexte actuelle de l'IA.

StartER privilégie la **transparence**. En gardant chaque couche de la stack explicite et lisible, nous fournissons à l'IA un modèle mental parfait.

### SQLite synchrone
La plupart des frameworks Node.js sont massivement asynchrones. Bien que puissantes, les chaînes `async`/`await` entraînent souvent une "dérive contextuelle" où l'IA perd le fil de l'exécution ou introduit des conditions de concurrence.
* **Choix de StartER** : utiliser l'API synchrone de SQLite.
* **Bénéfice IA** : le code est linéaire et plus facile à analyser et à générer pour un LLM sans erreurs structurelles.

### Validation de sortie vs Assertions de type
L'IA génère souvent des "bugs silencieux" en supposant des structures de données qui n'existent pas.
* **Choix de StartER** : valider les sorties de la base de données via un schéma Zod lié au type TypeScript (`z.ZodType<Item>`).
* **Bénéfice IA** : Zod `.parse()` agit comme un garde-fou à l'exécution. Si une IA génère un nouveau champ dans le type, elle est forcée de mettre à jour le schéma d'exécution, évitant ainsi les échecs silencieux. Cela réduit le boilerplate du casting manuel des primitives (`Number()`, `String()`) tout en conservant une sécurité de typage parfaite.
* **Séparation des responsabilités** : Notez que ce *Schéma de sortie* (pour la sécurité du typage) est strictement séparé du *Schéma d'entrée* dans les Validators (pour les règles métier).

### Structure de modules plate
L'héritage profondément imbriqué ou les couches de services complexes déroutent les agents IA, les obligeant à "sauter" entre trop de fichiers.
* **Choix de StartER** : co-location par module (Actions, Repository et Routes dans un seul dossier).
* **Bénéfice IA** : l'agent peut voir l'intégralité de la "logique métier" d'une ressource dans une seule fenêtre de contexte.

## La simplicité comme garde-fou

Dans StartER, la simplicité n'est pas seulement pour les débutants : c'est une **sécurité** pour le codage par IA.
* **Taux d'hallucination réduit** : l'IA n'a pas à "deviner" comment fonctionne un composant caché du framework.
* **Vérification plus rapide** : parce que le code est lisible, vous (et l'IA) pouvez vérifier la justesse en quelques secondes.
* **Empreinte contextuelle réduite** : vous pouvez faire tenir une plus grande partie de votre logique réelle dans la mémoire de l'IA car le "boilerplate" du framework est minimal.

## Voir aussi
* [[Workflow de prototypage IA|workflow-de-prototypage-ia-fr-FR]]
* [[Installation|installation-fr-FR]]
