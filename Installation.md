**Summary**: StartER is a pedagogical web application framework based on React / Express. Whether you are a beginner or an experienced developer, this guide will walk you through installing and configuring your first StartER application in a few minutes.

**What you'll learn:**
- Set up a StartER application from the GitHub template
- Configure environment variables for development
- Run the development server and verify the installation

## Overview

A web framework provides a structure and starting point for creating an application, allowing you to focus on completing a project.

### Why StartER?

There are many tools and frameworks available for building a web application. However, we believe StartER is a good choice for **prototyping** modern, full-stack web applications while remaining a great **learning tool**.

If you're new to web development, this guide will help you get familiar with the ins and outs of the tool without feeling overwhelmed.

If you're at a more advanced stage, StartER will provide a solid foundation for deepening your knowledge and a playground for your own experiments.

StartER combines common packages in the JS ecosystem to provide a predictable environment. However, we welcome discussions and suggestions. Who knows, maybe you'll join the StartER development team?

## Step-by-step installation

### Requirements

Before creating your first StartER application, make sure you have:
- **[Node.js](https://nodejs.org/en/download) version 22.22.2 or higher on 22.x, 24.15.0 or higher on 24.x, or 26 and above** (required by `node:sqlite` and the project's dependencies; check your version with `node -v`).
- **[Git](https://git-scm.com/downloads)** installed on your local machine.
- A **[GitHub](https://github.com/) account** to clone or use the repository template.

### Recommended background & mental models

StartER is deliberately designed with a "zero-magic" philosophy: there are no black-box ORMs, no hidden compilation steps, and no heavy client-side state managers. Because StartER keeps mechanisms transparent, you will get up to speed much faster if you are comfortable with:

* **Modern JavaScript & TypeScript**: native ECMAScript Modules (`import`/`export`), [Promises](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Using_promises), `async`/`await`, and [TypeScript interfaces/generics](https://www.typescriptlang.org/docs/handbook/2/everyday-types.html).
* **React fundamentals & the React 19 shift**: components, JSX, and props (see [React documentation](https://react.dev/learn)). If you are used to "traditional React" (pre-React 19) setups, note that StartER does not fetch data inside `useEffect`: it uses React 19's native [`use()`](https://react.dev/reference/react/use) and [`<Suspense>`](https://react.dev/reference/react/Suspense) boundaries.
* **HTTP & Web standards**: standard [HTTP methods](https://developer.mozilla.org/en-US/docs/Web/HTTP/Methods) (GET, POST, PUT, DELETE), common [status codes](https://developer.mozilla.org/en-US/docs/Web/HTTP/Status) (200, 201, 204, 206, 400, 401, 403, 404), headers, and cookies.
* **Basic SQL**: tables, primary keys, foreign keys, and basic CRUD statements (`SELECT`, `INSERT`, `UPDATE`, `DELETE`). StartER does not use an ORM, so you will write explicit prepared SQL statements (`database.prepare(...)`) — see the [SQLite tutorial](https://www.sqlitetutorial.net/) if you need a refresher.

> [!TIP]
> If any of these concepts are new to you, don't worry! StartER is designed as a learning tool. Each concept is explained in detail throughout this wiki (for example, see [[The Repository pattern]] for SQL data access and [[React components and hooks]] for data fetching).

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
    > Cloning into `YOUR-REPOSITORY`...
    > remote: Counting objects: 10, done.
    > remote: Compressing objects: 100% (8/8), done.
    > remote: Total 10 (delta 1), reused 10 (delta 1)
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

You can also open the folder with your preferred code editor. For instance, you can use VSCode:

```bash
code .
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
| APP_BASE_URL        | Base URL of the application (used for magic links).                    |
| APP_SECRET          | Secret key used to sign authentication tokens (JWT). Treat it like a password: anyone who knows it can forge login sessions. Choose a long, random string. |

> [!NOTE]
> StartER uses a "Zero-Config" architecture with [SQLite](https://www.sqlite.org/index.html), so there is no need to configure a database server.
>
> `APP_PORT` and `SMTP_URL` variables are available in the `.env.sample` file but are **optional**. They allow you to change the server port (5173 by default) and to configure an SMTP server (disabled by default).

> [!TIP]
> To generate a random `APP_SECRET`, you can use the following command in your terminal:
> ```bash
> openssl rand -hex 32
> ```

For a detailed description of each variable and advanced options, see the [[Directory structure]] page.

### Start the application

Once the application is built and configured, generate your local database (`database.sqlite` file) from the provided default schema:

```bash
npm run database:reset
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

<img width="927" height="279" alt="login page" src="https://github.com/user-attachments/assets/015e26a7-355a-4bb3-bdfd-e84e632877ea" />

> [!IMPORTANT]
>
> By default, the application requires **authentication from the first launch**. StartER uses **Magic Link** authentication instead of passwords. Here's how to log in during development:
>
> 1. In the login form displayed on the page, enter any email address (e.g., `jdoe@mail.com` from the seeder data).
>
> 2. Since no email server is configured yet, the login link will be **printed in your terminal** (the one running `npm run dev`). Look for a line like:
>    ```
>    Magic Link for jdoe@mail.com:
>    http://localhost:5173/verify?token=abc123...
>    ```
> 3. Copy and paste this URL into your browser to complete the login.
>
> You do not need Docker or any email setup for this to work.

<img width="927" height="291" alt="home page" src="https://github.com/user-attachments/assets/cf38772b-cb06-4fbb-92d1-b9a47efe93cd" />

> [!TIP]
> To test sending emails locally, you can use [Mailpit](https://mailpit.axllent.org/) with Docker (you must have [Docker Engine](https://docs.docker.com/engine/install/) installed on your machine). Configure the `SMTP_URL` variable in the `.env` file:
>
> ```
> SMTP_URL=smtp://mailpit:1025
> ```
> You can start your application with Mailpit using the command:
> ```bash
> docker compose up --build
> ```

## Best practices and use cases

* Include non-sensitive variables in `.env.sample` so team members know what configuration is expected.
* Never commit `.env` files to Git. Each machine requires its own values, and committing secrets directly to a repository exposes credentials.

## See also

Now that you've created your StartER application, you might be wondering what you need to learn next. We strongly recommend checking out the following documentation:

* [[First exercises]] (for beginners who enjoy doing)
* [[Directory structure]] (for beginners who enjoy reading)
* [[One server]] (for experienced beginners)
* [[Troubleshooting]]
* [[CLI scripts]]
