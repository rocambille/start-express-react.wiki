## Discover StartER

StartER is a web application framework for educational purposes. A web framework provides a structure and starting point for creating an application, allowing you to focus on completing a project. Based on [React](https://react.dev/) / [Express](https://expressjs.com/), StartER strives to provide a seamless and educational development experience while still enabling powerful features.

Whether you are a complete novice or a novice with experience, we will guide you through your first steps with StartER.

### Why StartER?

There are many tools and frameworks available for building a web application. However, we believe StartER is a good choice for **prototyping** modern, full-stack web applications while remaining a great **learning tool**.

If you're new to web development, this guide will help you get familiar with the ins and outs of the tool without feeling overwhelmed.

If you're at a more advanced stage, StartER will provide a solid foundation for deepening your knowledge and a playground for your own experiments.

StartER combines what we believe to be the best packages in the JS ecosystem to build **a robust and enjoyable environment**. However, we welcome discussions and suggestions. Who knows, maybe you'll join the StartER development team?

## Create a StartER application

### Requirements

Before creating your first StartER application, make sure you have [Git](https://git-scm.com/downloads), [Node.js](https://nodejs.org/en/download) and [Docker Engine](https://docs.docker.com/engine/install/) installed on your local machine. Additionally, you need a [GitHub](https://github.com/) account to use the StartER repository as a template.

### Creating an application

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

---

Now you can [clone your repository](https://docs.github.com/en/repositories/creating-and-managing-repositories/cloning-a-repository).

1. On GitHub, navigate to your repository's main page.

2. Above the file list, click <kbd><> Code</kbd>.

<img src="https://docs.github.com/assets/cb-13128/mw-1440/images/help/repository/code-button.webp" alt="" width="401">

3. Copy the repository URL under "HTTPS", "SSH", or "GitHub CLI", depending on your preference.

<img src="https://docs.github.com/assets/cb-60499/mw-1440/images/help/repository/https-url-clone-cli.webp" alt="" width="463">

4. Open the terminal on your machine.

5. Change the current working directory to the location where you want to clone your repository.

6. Type `git clone`, then paste the URL you copied earlier.

```
git clone git@github.com:YOUR-USERNAME/YOUR-REPOSITORY
```

7. Press <kbd>Enter</kbd> to create your local clone.

```
$ git clone git@github.com:YOUR-USERNAME/YOUR-REPOSITORY
> Cloning into `Spoon-Knife`...
> remote: Counting objects: 10, done.
> remote: Compressing objects: 100% (8/8), done.
> remove: Total 10 (delta 1), reused 10 (delta 1)
> Unpacking objects: 100% (10/10), done.
```

8. Change the current working directory to your local clone.

```
cd YOUR-REPOSITORY
```

Now you can install the dependencies into your project's local `node_modules` directory.

```
npm install
```

## Initial configuration

Depending on the application's runtime environment, you may find it useful to have different configuration values.

To achieve this, StartER uses a `.env` file to separate environment variables from the code. During a fresh installation of StartER, your application's root directory will contain a `.env.sample` file that defines the current environment variables. After installing StartER, copy this `.env.sample` file under the name `.env`.

```bash
cp .env.sample .env
```

Here are the required variables that you must fill in with your own values:

| Variable            | Description                                                            |
|---------------------|------------------------------------------------------------------------|
| APP_SECRET          | Secret key used to generate the signature for authentication           |
| MYSQL_ROOT_PASSWORD | Password for the MySQL root superuser account                          |
| MYSQL_DATABASE      | Name of your application's database                                    |

> [!TIP]
> The `APP_PORT` variable is **optional**: it allows you to change the server port (5173 by default). You don't need to modify it unless port 5173 is already in use.

For a detailed description of each variable and advanced options, see the [[Directory structure|directory-structure-en-US]] page.

---

**Keep in mind**

* You can include additional variables in your application's `.env.sample` file. By adding entries to the `.env.sample` file, other members of your team can clearly identify the environment variables required to run your application.

* Your `.env` file should never be added in a Git commit, as each workstation (local machine or server) running your application may require a different environment configuration. Furthermore, this would pose a security issue if intruders accessed your repository, as your sensitive credentials would be exposed.

---

## Start the application

Once the application is built and configured, you can start the development server and other StartER services with `docker compose`.

```
docker compose up --build
```

Once the development server is started, your application will be accessible in your web browser at http://localhost:5173.

Also, the database management tool [Adminer](https://www.adminer.org/) will be accessible in your web browser at http://localhost:8080. Log in with the following credentials:

- System: MySQL
- Server: database
- User: root
- Password: (value of `MYSQL_ROOT_PASSWORD` in your `.env` file)
- Database: (value of `MYSQL_DATABASE` in your `.env` file)

## Where to go next

Now that you've created your StartER application, you might be wondering what you need to learn next. We strongly recommend that you familiarize yourself with how StartER works by consulting the following documentation:

* [[Directory structure|directory-structure-en-US]] (for beginners who enjoy reading)
* [[First exercises|first-exercises-en-US]] (for beginners who enjoy doing)
* [[One server|one-server-en-US]] (for experienced beginners)

---

The StartER adventure can begin! Now, choose your learning path and dive into building modern applications.
