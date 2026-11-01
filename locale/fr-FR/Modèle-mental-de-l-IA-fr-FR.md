**Résumé** : Cette page explique la philosophie "AI-Native" de StartER et pourquoi son architecture est particulièrement adaptée à la co-création avec des agents IA.

**Ce que vous apprendrez :**
- Identifier les principes architecturaux clés qui rendent StartER lisible pour les agents IA
- Comprendre la philosophie "Zéro-Magie" et ses implications pratiques
- Utiliser les contrats comme spécifications lisibles par l'IA

## Pourquoi la "Zéro Magie" est cruciale pour l'IA

Les agents IA fonctionnent en prédisant les prochains tokens en fonction du contexte. Lorsqu'un framework utilise de la "Magie" (middleware caché, ORM complexe, injection de dépendances dynamique, etc.), cette logique est invisible pour la fenêtre de contexte actuelle de l'IA.

StartER privilégie la **transparence**. En gardant chaque couche de la stack explicite et lisible, nous fournissons à l'IA un modèle mental clair.

### SQLite synchrone
La plupart des frameworks Node.js s'appuient massivement sur des opérations asynchrones. De longues chaînes `async`/`await` entraînent souvent une dérive contextuelle où l'IA perd le fil de l'exécution ou introduit des conditions de concurrence. StartER s'appuie plutôt sur l'API synchrone de SQLite, ce qui garde le code linéaire et plus simple à analyser ou générer sans erreurs structurelles.

### Validation de sortie vs Assertions de type
Les LLM introduisent parfois des échecs silencieux en supposant des structures de données qui ne correspondent pas à ce que la base retourne réellement.

Pour éviter cela, StartER valide les sorties de la base de données via un schéma Zod dont le type TypeScript est inféré (`z.infer<typeof ItemSchema>`). L'appel à `.parse()` agit comme un garde-fou à l'exécution : le schéma et le type ne peuvent pas diverger, et une donnée inattendue lève une erreur. Ce même schéma est la source unique de vérité pour les entrées : les schémas DTO utilisés par les Validators en dérivent avec `.omit()`.

### Structure de modules plate
L'héritage profondément imbriqué ou les couches de services séparées obligent les agents IA à naviguer entre plusieurs fichiers éloignés. StartER regroupe les Actions, le Repository et les Routes dans un seul dossier par fonctionnalité (comme `src/express/modules/item/`), permettant au modèle d'analyser l'ensemble du cycle de vie d'une ressource dans une seule fenêtre de contexte.

## La simplicité comme garde-fou

Dans StartER, garder une structure simple sert également de garde-fou pour le codage assisté par IA :

* Les chemins d'exécution restent explicites, ce qui limite les hallucinations sur des comportements cachés du framework.
* Des fonctions directes facilitent les vérifications manuelles et automatisées.
* Un boilerplate réduit laisse davantage d'espace dans la fenêtre de contexte pour le code applicatif.

## Voir aussi
* [[Workflow de prototypage IA|workflow-de-prototypage-ia-fr-FR]]
* [[Installation|installation-fr-FR]]
