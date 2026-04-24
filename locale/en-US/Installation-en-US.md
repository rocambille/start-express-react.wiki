**Summary**: StartER is a web application framework for educational purposes based on React / Express. Whether you are a beginner or an experienced developer, this guide will walk you through installing and configuring your first StartER application in a few minutes.

## Overview

A web framework provides a structure and starting point for creating an application, allowing you to focus on completing a project.

### Why StartER?

There are many tools and frameworks available for building a web application. However, we believe StartER is a good choice for **prototyping** modern, full-stack web applications while remaining a great **learning tool**.

If you're new to web development, this guide will help you get familiar with the ins and outs of the tool without feeling overwhelmed.

If you're at a more advanced stage, StartER will provide a solid foundation for deepening your knowledge and a playground for your own experiments.

StartER combines what we believe to be the best packages in the JS ecosystem to build **a robust and enjoyable environment**. However, we welcome discussions and suggestions. Who knows, maybe you'll join the StartER development team?

## Step-by-step installation

### Requirements

Before creating your first StartER application, make sure you have [Git](https://git-scm.com/downloads), [Node.js](https://nodejs.org/en/download) and [Docker Engine](https://docs.docker.com/engine/install/) installed on your local machine. Additionally, you need a [GitHub](https://github.com/) account to use the StartER repository as a template.

### Creating an application from the template

The StartER GitHub repository is a [template repository](https://docs.github.com/en/repositories/creating-and-managing-repositories/creating-a-repository-from-a-template). To use it:

1. On GitHub, go to the StartER main page (https://github.com/rocambille/start-express-react).

2. Above the file list, click <kbd>Use this template</kbd> and select <kbd>Create a new repository</kbd>.

<img src="https://docs.github.com/assets/cb-76823/mw-1440/images/help/repository/use-this-template-button.webp" alt="" width="400">

3. Use the <kbd>Owner</kbd> drop-down menu to select the account you want to assign the repository to.

<img src="https://docs.github.com/assets/cb-26656/mw-1440/images/help/repository/create-repository-owner.webp" alt="" width="445">

4. Enter a name for your repository and an optional description.

<img src="https://docs.github.com/assets/cb-61121/mw-1440/images/help/repository/create-repository-name.webp" alt="" width="677">

5. Choose the repository's visibility. For more information, see [About repositories](https://docs.github.com/en/repositories/creating-and-managing-repositories/about-repositories#about-repository-visibility).

6. Click <kbd>Create repository</kbd>.

### Cloning the application locally

Now you can [clone your repository](https://docs.github.com/en/repositories/creating-and-managing-repositories/cloning-a-repository).

1. On GitHub, navigate to your repository's main page.

2. Above the file list, click <kbd><> Code</kbd>.

<img src="https://docs.github.com/assets/cb-13128/mw-1440/images/help/repository/code-button.webp" alt="" width="401">

3. Copy the repository URL under "HTTPS", "SSH", or "GitHub CLI", depending on your preference.

<img src="https://docs.github.com/assets/cb-60499/mw-1440/images/help/repository/https-url-clone-cli.webp" alt="" width="463">

4. Open the terminal on your machine.

5. Change the current working directory to the location where you want to clone your repository.

6. Type `git clone`, then paste the URL you copied earlier.

    ```bash
    git clone git@github.com:YOUR-USERNAME/YOUR-REPOSITORY
    ```

7. Press <kbd>Enter</kbd> to create your local clone.

    ```bash
    $ git clone git@github.com:YOUR-USERNAME/YOUR-REPOSITORY
    > Cloning into `Spoon-Knife`...
    > remote: Counting objects: 10, done.
    > remote: Compressing objects: 100% (8/8), done.
    > remove: Total 10 (delta 1), reused 10 (delta 1)
    > Unpacking objects: 100% (10/10), done.
    ```

8. Change the current working directory to your local clone.

    ```bash
    cd YOUR-REPOSITORY
    ```

Now you can install the dependencies into your project's local `node_modules` directory.

```bash
npm install
```

### Initial configuration

Depending on the application's runtime environment, you may find it useful to have different configuration values.

To achieve this, StartER uses a `.env` file to separate environment variables from the code. During a fresh installation of StartER, your application's root directory will contain a `.env.sample` file that defines the current environment variables. After installing StartER, copy this `.env.sample` file under the name `.env`.

```bash
cp .env.sample .env
```

Here are the required variables that you must fill in with your own values:

| Variable            | Description                                                            |
|---------------------|------------------------------------------------------------------------|
| APP_SECRET          | Secret key used to sign authentication tokens. Choose a long and complex random string. |

> [!TIP]
> To generate a robust `APP_SECRET`, you can use the following command in your terminal:
> `openssl rand -hex 32`
>
> The `APP_PORT` variable is **optional**: it allows you to change the server port (5173 by default). The `SMTP_URL` variable is also optional in development.

For a detailed description of each variable and advanced options, see the [[Directory structure|directory-structure-en-US]] page.

### Start the application

Once the application is built and configured, you can start the development server.

First, generate your local database (`database.sqlite` file) from the provided default schema:

```bash
npm run database:sync -- --use-seeder
```

We recommend checking that the installation and configuration are correct before continuing:

```bash
npm run install:check
```

Then, launch the development server:

```bash
npm run dev
```

Once the server is started, your application will be accessible in your web browser at http://localhost:5173.

> [!NOTE]
> StartER uses a "Zero-Config" architecture with SQLite, so there is no longer a need to configure a complex database server.
>
> If you want to test email sending locally, it is possible not to configure SMTP variables in the `.env` file. The server will then use a fallback that will display the emails in the console. However, it is recommended to use the optional Mailpit tool with Docker. You can start it with the command:
>
> ```bash
> docker compose up --build
> ```

## Best practices and Use cases

* **Share non-sensitive variables**: you can include additional variables in your application's `.env.sample` file. This helps team members easily identify the required configuration.
* **Never commit secrets**: your `.env` file should never be added in a Git commit. Each workstation (local machine or server) requires its own configuration, keeping sensitive credentials safely out of the repository's history and avoiding critical security risks.

## See also

Now that you've created your StartER application, you might be wondering what you need to learn next. We strongly recommend checking out the following documentation:

* [[Directory structure|directory-structure-en-US]] (for beginners who enjoy reading)
* [[First exercises|first-exercises-en-US]] (for beginners who enjoy doing)
* [[One server|one-server-en-US]] (for experienced beginners)
