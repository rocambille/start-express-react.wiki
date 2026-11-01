**Résumé** : StartER est un framework d'applications web à but pédagogique sur une base React / Express. Que vous soyez novice ou développeur expérimenté, ce guide vous accompagnera pour installer et configurer votre première application StartER en quelques minutes.

**Ce que vous apprendrez :**
- Créer une application StartER à partir du template GitHub
- Configurer les variables d'environnement pour le développement
- Lancer le serveur de développement et vérifier l'installation

## Présentation

Un framework web fournit une structure et un point de départ pour la création d'une application, permettant de se concentrer sur la réalisation d'un projet.

### Pourquoi StartER ?

De nombreux outils et frameworks existent pour créer une application web. Cependant, nous pensons que StartER est un bon choix pour **prototyper** des applications web modernes et full-stack tout en restant un **outil pour apprendre**.

Si vous débutez dans le développement web, ce guide vous aidera à vous familiariser avec les ficelles de l'outil sans vous sentir dépassé.

Si vous êtes à un stade plus avancé, StartER vous offrira une base solide pour approfondir vos connaissances et un terrain de jeu pour faire vos propres expériences.

StartER combine des packages courants de l'écosystème JS pour fournir un environnement prévisible. Pour autant, nous accueillons avec bienveillance les discussions et les propositions. Qui sait, peut-être rejoindrez-vous l'équipe de développement de StartER ?

## Installation pas à pas

### Pré-requis système

Avant de créer votre première application StartER, assurez-vous de disposer de :
- **[Node.js](https://nodejs.org/fr/download) version 22.22.2 ou supérieure en 22.x, 24.15.0 ou supérieure en 24.x, ou 26 et au-delà** (requis par `node:sqlite` et les dépendances du projet ; vérifiez votre version avec `node -v`).
- **[Git](https://git-scm.com/downloads)** installé sur votre machine locale.
- Un **compte [GitHub](https://github.com/)** pour cloner ou utiliser le dépôt comme modèle (template).

### Pré-requis conceptuels et modèle mental

StartER adopte délibérément une philosophie « Zéro Magie » : aucun ORM boîte noire, aucune étape de compilation masquée, aucun gestionnaire d'état lourd côté client. Parce que StartER rend tous les mécanismes transparents, vous serez beaucoup plus à l'aise si vous avez des bases sur :

* **JavaScript moderne et TypeScript** : modules ECMAScript natifs (`import`/`export`), [Promesses](https://developer.mozilla.org/fr/docs/Web/JavaScript/Guide/Using_promises), `async`/`await`, et typage [TypeScript](https://www.typescriptlang.org/docs/handbook/2/everyday-types.html) (interfaces, génériques).
* **Bases de React et transition React 19** : composants, JSX et props (voir la [documentation React](https://fr.react.dev/learn)). Si vous venez de configurations React "traditionnelles" (antérieures à React 19), notez que StartER n'effectue pas ses appels réseau dans `useEffect` : il s'appuie sur la primitive native [`use()`](https://react.dev/reference/react/use) de React 19 et sur [`<Suspense>`](https://fr.react.dev/reference/react/Suspense).
* **Standards du Web et HTTP** : [méthodes HTTP](https://developer.mozilla.org/fr/docs/Web/HTTP/Methods) (GET, POST, PUT, DELETE), [codes de statut courants](https://developer.mozilla.org/fr/docs/Web/HTTP/Status) (200, 201, 204, 206, 400, 401, 403, 404), en-têtes et cookies.
* **Bases du langage SQL** : tables, clés primaires, clés étrangères et requêtes CRUD de base (`SELECT`, `INSERT`, `UPDATE`, `DELETE`). StartER n'utilise pas d'ORM : vous écrirez des requêtes SQL préparées explicites (`database.prepare(...)`) — voir par exemple ce [tutoriel SQLite](https://www.sqlitetutorial.net/) en cas de besoin.

> [!TIP]
> Si certains de ces concepts sont nouveaux pour vous, pas d'inquiétude ! StartER a été pensé comme un support pédagogique. Chaque notion est détaillée au fil de ce wiki (par exemple, consultez [[Le pattern Repository]] pour l'accès aux données en SQL et [[Composants et hooks React]] pour le chargement de données).

### Créer une application depuis le modèle

Le dépôt GitHub de StartER est un [dépôt template](https://docs.github.com/en/repositories/creating-and-managing-repositories/creating-a-repository-from-a-template). Pour l'utiliser :

1. Sur GitHub, accédez à la page principale de StartER (<https://github.com/rocambille/start-express-react>).

2. Au-dessus de la liste des fichiers, cliquez sur <kbd>Use this template</kbd> et sélectionnez <kbd>Create a new repository</kbd>.

    <img src="https://docs.github.com/assets/cb-76823/mw-1440/images/help/repository/use-this-template-button.webp" alt="" width="400">

3. Utilisez le menu déroulant <kbd>Owner</kbd> pour sélectionner le compte auquel vous souhaitez attribuer le dépôt.

    <img src="https://docs.github.com/assets/cb-26656/mw-1440/images/help/repository/create-repository-owner.webp" alt="" width="445">

4. Saisissez un nom pour votre dépôt et une description facultative.

    <img src="https://docs.github.com/assets/cb-61121/mw-1440/images/help/repository/create-repository-name.webp" alt="" width="677">

5. Choisissez la visibilité du dépôt. Pour plus d'informations, consultez [About repositories](https://docs.github.com/en/repositories/creating-and-managing-repositories/about-repositories#about-repository-visibility).

6. Cliquez sur <kbd>Create repository</kbd>.

### Cloner l'application localement

Maintenant, vous pouvez [cloner votre dépôt](https://docs.github.com/en/repositories/creating-and-managing-repositories/cloning-a-repository).

1. Sur GitHub, accédez à la page principale de votre dépôt.

2. Au-dessus de la liste des fichiers, cliquez sur <kbd><> Code</kbd>.

    <img src="https://docs.github.com/assets/cb-13128/mw-1440/images/help/repository/code-button.webp" alt="" width="401">

3. Copiez l'URL du dépôt sous "HTTPS", "SSH" ou "GitHub CLI" selon votre habitude.

    <img src="https://docs.github.com/assets/cb-60499/mw-1440/images/help/repository/https-url-clone-cli.webp" alt="" width="463">

4. Ouvrez le terminal sur votre machine.

5. Changez le répertoire de travail actuel vers l'emplacement où vous souhaitez cloner votre dépôt.

6. Tapez `git clone`, puis collez l'URL que vous avez copiée précédemment.

    ```bash
    git clone git@github.com:YOUR-USERNAME/YOUR-REPOSITORY
    ```

7. Appuyez sur <kbd>Entrée</kbd> pour créer votre clone local.

    ```bash
    $ git clone git@github.com:YOUR-USERNAME/YOUR-REPOSITORY
    > Cloning into `YOUR-REPOSITORY`...
    > remote: Counting objects: 10, done.
    > remote: Compressing objects: 100% (8/8), done.
    > remote: Total 10 (delta 1), reused 10 (delta 1)
    > Unpacking objects: 100% (10/10), done.
    ```

8. Changez le répertoire de travail actuel vers votre clone local.

    ```bash
    cd YOUR-REPOSITORY
    ```

Maintenant, vous pouvez installer les dépendances dans le répertoire local `node_modules` de votre projet.

```bash
npm install
```

Vous pouvez également ouvrir le dossier avec votre éditeur de code préféré. Par exemple, avec VSCode :

```bash
code .
```

### Configuration initiale

Selon l'environnement d'exécution de l'application, vous trouverez utile de disposer de valeurs de configuration différentes.

Pour cela, StartER utilise un fichier `.env` pour séparer les variables d'environnement du code. Lors d'une nouvelle installation de StartER, le répertoire racine de votre application contiendra un fichier `.env.sample` qui définit les variables d'environnement courantes. Après l'installation de StartER, copiez ce fichier `.env.sample` sous le nom `.env`.

```bash
cp .env.sample .env
```

Voici les variables obligatoires que vous devez renseigner avec vos propres valeurs :

| Variable            | Description                                                            |
|---------------------|------------------------------------------------------------------------|
| APP_BASE_URL        | URL de base de l'application (utilisée pour les liens magiques).       |
| APP_SECRET          | Clé secrète utilisée pour signer les jetons d'authentification (JWT). À traiter comme un mot de passe : quiconque la connaît peut créer de fausses sessions de connexion. Choisissez une chaîne aléatoire longue et complexe. |

> [!NOTE]
> StartER utilise une architecture "Zéro-Config" avec [SQLite](https://www.sqlite.org/index.html), il n'est donc pas nécessaire de configurer un serveur de base de données.
>
> Des variables `APP_PORT` et `SMTP_URL` sont disponibles dans le fichier `.env.sample` mais elles sont **optionnelles**. Elles permettent de modifier le port du serveur (5173 par défaut) et de configurer un serveur SMTP (désactivé par défaut).

> [!TIP]
> Pour générer un `APP_SECRET` aléatoire, vous pouvez utiliser la commande suivante dans votre terminal :
> ```bash
> openssl rand -hex 32
> ```

Pour une description détaillée de chaque variable et des options avancées, consultez la page [[Structure des répertoires|structure-des-répertoires-fr-FR]].

### Démarrer l'application

Une fois l'application créée et configurée, générez votre base de données locale (fichier `database.sqlite`) à partir du schéma fourni par défaut :

```bash
npm run database:reset
```

Nous vous recommandons de vérifier que l'installation et la configuration sont correctes avant de continuer :

```bash
npm run install:check
```

Ensuite, lancez le serveur de développement :

```bash
npm run dev
```

Une fois le serveur démarré, votre application sera accessible dans votre navigateur Web à l'adresse http://localhost:5173.

<img width="927" height="279" alt="login page" src="https://github.com/user-attachments/assets/015e26a7-355a-4bb3-bdfd-e84e632877ea" />

> [!IMPORTANT]
> Par défaut, l'application demande une **authentification au premier démarrage**. StartER utilise une authentification par **Lien Magique** (Magic Link) au lieu de mots de passe. Voici comment se connecter en développement :
>
> 1. Entrez une adresse email dans le formulaire de connexion (par exemple, `jdoe@mail.com`).
>
> 2. Comme aucun serveur email n'est encore configuré, le lien de connexion sera **affiché dans votre terminal** (celui qui exécute `npm run dev`). Cherchez une ligne comme :
>    ```
>    Magic Link for jdoe@mail.com:
>    http://localhost:5173/verify?token=abc123...
>    ```
> 3. Copiez et collez l'URL dans votre navigateur pour finaliser la connexion.
>
> Vous n'avez pas besoin de Docker ou d'une configuration email pour que cela fonctionne.

<img width="927" height="291" alt="home page" src="https://github.com/user-attachments/assets/cf38772b-cb06-4fbb-92d1-b9a47efe93cd" />

> [!TIP]
> Pour tester localement l'envoi d'emails, vous pouvez utiliser [Mailpit](https://mailpit.axllent.org/) avec Docker (vous devez avoir [Docker Engine](https://docs.docker.com/engine/install/) installé sur votre machine). Configurez la variable `SMTP_URL` dans le fichier `.env` :
>
> ```
> SMTP_URL=smtp://mailpit:1025
> ```
> Vous pouvez démarrer votre application avec Mailpit en utilisant la commande :
>
> ```bash
> docker compose up --build
> ```

## Bonnes pratiques et cas d'usage

* Incluez les variables non sensibles dans `.env.sample` pour indiquer l'environnement requis aux autres développeurs.
* Ne commitez jamais vos fichiers `.env` sur Git : chaque machine exige sa propre configuration et diffuser des clés secrètes présente un risque de sécurité.

## Voir aussi

Maintenant que vous avez créé votre application StartER, vous vous demandez peut-être ce que vous devez apprendre ensuite. Nous vous recommandons vivement de consulter la documentation suivante :

* [[Premiers exercices|premiers-exercices-fr-FR]] (pour les novices qui aiment faire)
* [[Structure des répertoires|structure-des-répertoires-fr-FR]] (pour les novices qui aiment lire)
* [[Un serveur unique|un-serveur-unique-fr-FR]] (pour les novices avec de l'expérience)
* [[Dépannage|dépannage-fr-FR]]
* [[Scripts CLI|scripts-cli-fr-FR]]
