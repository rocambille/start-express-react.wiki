## Introduction

La structure par défaut d'une application StartER est un point de départ. Vous êtes libre d'organiser votre application comme bon vous semble. StartER n'impose aucune contrainte quant à l'emplacement d'un élément, tant que vous adaptez le code à votre organisation : vous avez la main !

## Le répertoire racine

### Les fichiers `.env`

StartER utilise un fichier `.env` pour séparer les variables d'environnement du code. Lors d'une nouvelle installation de StartER, le répertoire racine de votre application contiendra un fichier `.env.sample` qui définit les variables d'environnement courantes. Après l'installation de StartER, copiez ce fichier `.env.sample` sous le nom `.env`.

```
cp .env.sample .env
```

Voici les variables obligatoires que vous devez renseigner avec vos propres valeurs :

| Variable            | Description                                                            |
|---------------------|------------------------------------------------------------------------|
| APP_SECRET          | Clé secrète utilisée pour générer la signature pour l'authentification |
| MYSQL_ROOT_PASSWORD | Mot de passe du compte superutilisateur root MySQL                     |
| MYSQL_DATABASE      | Nom de la base de données de votre application                         |

L'image Docker mysql permet des variables supplémentaires comme `MYSQL_USER`, `MYSQL_PASSWORD`
ou `MYSQL_RANDOM_ROOT_PASSWORD`. Référez-vous à la [documentation de l'image mysql](https://hub.docker.com/_/mysql) pour plus de détails.

Également dans votre fichier `.env`, vous pouvez ajouter :

* des variables supplémentaires pour des outils tiers que vous avez installés,
* vos propres variables.

---

**À retenir**

* Vous pouvez inclure des variables supplémentaires dans le fichier `.env.sample` de votre application. En ajoutant des entrées dans le fichier `.env.sample`, les autres développeurs de votre équipe peuvent clairement identifier les variables d'environnement nécessaires à l'exécution de votre application.

* Votre fichier `.env` ne doit jamais être ajouté dans un commit avec Git, car chaque développeur/serveur utilisant votre application pourrait avoir besoin d'une configuration d'environnement différente. De plus, cela constituerait un risque de sécurité si un intrus accédait à votre dépôt, car vos identifiants sensibles seraient exposés.

---

Pour démarrer votre application, StartER utilise [`tsx`](https://tsx.is) (qui utilise la commande `node` sous le capot) avec l'option `--env-file` pour charger votre fichier `.env`. Vos variables sont alors disponibles sur `process.env`.

```javascript
// Get variables from .env file for database connection
const { MYSQL_ROOT_PASSWORD, MYSQL_DATABASE } = process.env;
```

Vous pouvez éditer les options de la commande `tsx` dans les scripts du fichier `package.json` à la racine du projet.

```json
{
  "scripts": {
    "dev": "tsx --env-file=.env server",
    "start": "tsx --env-file=.env server",
    ...
  },
  ...
}
```

Par exemple, vous pouvez passer plusieurs arguments `--env-file` pour construire une configuration plus complexe avec des fichiers `.env` multiples (`.env.local`, `.env.prod`...). Référez-vous à la [documentation de `--env-file`](https://nodejs.org/api/cli.html#--env-fileconfig) pour plus de détails.

### Les fichiers Docker

D'après la [documentation de Docker](https://docs.docker.com/get-started/docker-overview/) :

> Docker permet de packager et d'exécuter une application dans un environnement faiblement isolé appelé conteneur. L'isolation et la sécurité permettent d'exécuter plusieurs conteneurs simultanément sur un hôte donné.
>
> Les conteneurs sont légers et contiennent tout le nécessaire à l'exécution de l'application ; vous n'avez donc pas besoin de dépendre de ce qui est installé sur l'hôte. Vous pouvez partager des conteneurs pendant que vous travaillez et vous assurer que toutes les personnes avec qui vous les partagez disposent du même conteneur, fonctionnant de la même manière.

Dockerfile

compose.prod.yaml	

compose.yaml

### Le fichier `server.ts`

### Le fichier `index.html`

## Le répertoire `src`

La majeure partie de votre application est hébergée dans le répertoire `src`. Par défaut, le répertoire `src` contient les répertoires :

* `database`,
* `express`,
* `react`,
* `types`.

Les répertoires `express` et `react` sont expliqués plus en détail dans leurs sections respectives, mais considérez-les comme le cœur de votre application. Le répertoire `express` contient toutes vos routes backend, tandis que le répertoire `react` contient toutes vos routes frontend.

Le répertoire `database` contient votre schéma de base de données ainsi qu'un code client pour se connecter au service "database" dans le réseau Docker de votre application.

Le répertoire `types` contient les définitions de types TypeScript partagées par l'ensemble de votre application.

## Le répertoire `tests`