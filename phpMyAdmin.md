The [Local Setup Process](https://GitHub.com/GillesVanPellicom/PE2-laravel/wiki/Local-Setup-Process) doesn't come with a phpMyAdmin installation. This is because that specific piece of software isn't used by everyone, causes quite a bit of overhead when unused and doesn't support ARM devices such as Qualcomm Snapdragon and Apple M-series. Aside from all of this, phpMyAdmin is an outdated and superseded piece of software.

In this guide I'll explain two distinct replacements. If you don't want to use these replacements you can add a phpMyAdmin container to the docker image manually. No support is provided for this operation and the docker compose file is protected meaning any pushes changing that file will open a pull request and ask for my permission to change.

Having said that, here is the guide:

## Options:

Below you can find a pro/con analysis of both options, accompanied by a TL;DR for those who don't like reading. Choose one and skip to the corresponding guide section.

### JetBrains solution

**TL;DR:** Very powerful DB tool, but free only as a student, heavier on system resources and steeper learning curve.

JetBrains makes a great set of database tools, available either as a stand-alone piece of software in [DataGrip](https://www.jetbrains.com/datagrip/), or integrated in an IDE in [IntelliJ IDEA](https://www.jetbrains.com/idea/). Both pieces of software are free for students by using [GitHub Education](https://github.com/education).

The JetBrains guide will contain some more advanced features which VS Code doesn't have. E.g.: automatic ERD generation.

| Pros                                         | Cons                                     |
|----------------------------------------------|------------------------------------------|
| Advanced database introspection and analysis | Paid software (unless using GitHub Edu.) |
| Smart SQL completion and refactoring         | Slightly heavier on system resources     |
| Powerful query execution and profiling       | More complex learning curve              |
| Built-in support for multiple database types |                                          |
| Integrated schema navigation and editing     |                                          |
| Data visualization tools (charts, graphs)    |                                          |
| Code IntelliSense (IntelliJ IDEA only)       |                                          |

### Microsoft solution

**TL;DR:** Very basic DB tool, but free for life, integrates with VS Code, lightweight and easy to use.

Database support can be added to Visual Studio Code using the [SQL Tools extension](https://marketplace.visualstudio.com/items?itemName=mtxr.sqltools) and installing [MySQL/MariaDB Drivers](https://marketplace.visualstudio.com/items?itemName=mtxr.sqltools-driver-mysql).

| Pros                                      | Cons                                             |
|-------------------------------------------|--------------------------------------------------|
| Free and lightweight                      | Lacks deep database introspection features       |
| Integrates with VS Code workflow          | SQL IntelliSense is not as advanced              |
| Works well for simple queries and editing | Limited built-in query profiling                 |
| Code IntelliSense                         | Requires multiple extensions for full DB support |
|                                           | No built-in schema navigation like DataGrip      |
|                                           | Less intuitive UI for complex DB tasks           |

## JetBrains guide

First, choose if you want an entire new IDE, in the form of [IntelliJ IDEA](https://www.jetbrains.com/idea/) or if you want a standalone database tool, download [DataGrip](https://www.jetbrains.com/datagrip/).

The setup process is mostly similar for both. There is only a slight difference at the beginning.

Once your software is installed, and you have opened the GitHub repository as a project, add a new data source:

- **IntelliJ:** press the "Database" tab on the right side of the window. Click the "+" icon > "Data Source" > "MySQL".
- **Datagrip:** Click the "+" icon in "Database Explorer", top-left corner > "Data Source" > "MySQL".

The process is from here on out the same for both pieces of software.

If this is your first MySQL database connection, press the "download missing drivers"-button in the bottom-right of the dialog. Wait for this to complete.

Fill in the connection details as follows:

- Name: up to personal preference
- Host: `localhost`
- Port: `3306`
- Authentication: `User & Password`
- User: `root`
- Password: `password`
- Database: `laravel`

These values assume you've used the [Local Setup Process](https://GitHub.com/GillesVanPellicom/PE2-laravel/wiki/Local-Setup-Process) to install your DB.

Press "Test Connection" to verify the connection. If successful, press "OK" to save the connection.

You have now successfully added the database. It should look something like this:

<img width="308" alt="ss1" src="https://github.com/GillesVanPellicom/PE2-laravel/wiki/resources/phpMyAdmin/ss1.png" />

Please know that the "refresh"-button is contextual. This means you need to have the laravel db selected for the button to refresh this database.

You can interact with the DB trough SQL by right-clicking the laravel database and selecting "Query Console":

<img width="564" alt="ss2" src="https://github.com/GillesVanPellicom/PE2-laravel/wiki/resources/phpMyAdmin/ss2.png" />

If you want to generate an ERD, right-click the laravel database and select "Diagrams" > "Show Diagram":

<img width="564" alt="ss3" src="https://github.com/GillesVanPellicom/PE2-laravel/wiki/resources/phpMyAdmin/ss3.png" />

This is a basic overview of the most important features. For more advanced features, please consult the [official JetBrains documentation](https://www.jetbrains.com/datagrip/documentation/).

## Microsoft guide

I'm assuming you already have VS Code installed and the repository opened as a project. If not, please do so.

Install the following extensions:

- [SQL Tools extension](https://marketplace.visualstudio.com/items?itemName=mtxr.sqltoolsl)
- [MySQL/MariaDB Drivers](https://marketplace.visualstudio.com/items?itemName=mtxr.sqltools-driver-mysql)

Once installed, press the "SQLTools" tab in the left sidebar. Press "Add New Connection" > "MySQL".

Fill in the connection details as follows:

- Connection Name: up to personal preference
- Connection Using: `Socket and Port`
- Server Address: `localhost`
- Port: `3306`
- Database: `laravel`
- Username: `root`
- Password mode: `Save as plaintext in settings`
- Password: `password`

These values assume you've used the [Local Setup Process](https://GitHub.com/GillesVanPellicom/PE2-laravel/wiki/Local-Setup-Process) to install your DB.

Press "Test Connection" to verify the connection. If successful, press "OK" to save the connection.

You now have access to the database in the "SQLTools" tab. Code completions will now also take database context into account.



