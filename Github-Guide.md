This guide will start by covering the basics of github required for this project. If you are already familiar with git, you can skip this section and move on to the procedure section.

## Understanding Git: The Basics

### The most important thing

While git and github are extremely handy tools for collaboration, you can also make a lot of mistakes. When you make a mistake in github, you don't just shoot yourself in the foot, you shoot your entire leg off and give the entire team a concussion because of the blast wave. Never simply copy paste commands from the internet not knowing what it does thinking "Well I sure do hope this fixes my issue.". Ask people if you're unsure.

### What is git?

Git is a version control system (VCS), which means it helps manage changes to files over time. It allows multiple people to work on the same project simultaneously without overwriting each other’s work. Also, in case of an error, you can revert to a previous version of your project. Never again do you need to figure out what you changed to break your code in order to reverse it, there's a command for that.

### Key Concepts in Git

1. **Repository**: A repo is a collection of files and the history of changes made to those files. A repo can be either local (on your computer) or remote (on GitHub, GitLab, etc.).
2. **Commit**: A commit is like a snapshot of your project at a particular point in time. It captures the changes made to the files in your repository.
3. **Staging** Area: Before committing, files are in the staging area. Here you choose which changes you want to commit.
4. **Remote Repository**: A version of your repository hosted on a platform like GitHub. Changes can be pulled from or pushed to this remote repository.
5. **Delta**: The difference between two commits. Commit_2 - Commit_1 = delta. This is what git uses to track changes.
6. **Branch**: A branch is a parallel version of your repository. You split off another branch, so your new branch will have code stuck in time at that point. You can create a branch to work on a new feature without affecting the development branches. Once you are done, you can merge the branch back into the development branch.

### Video

To illustrate further, here are two video options. If you're not well versed in the theory of version control systems, you should really watch at least one set.

- **The short videos**: Two videos when combined are about 11 minutes long. Don't pay attention to commands, our workflow is different. Focus on the concepts explained. [Video 1](https://www.youtube.com/watch?v=hwP7WQkmECE), [Video 2](https://www.youtube.com/watch?v=RzYJvSnzlMk). The commands are explained later in this guide.

- **The big "I want to become a github master" video**: 1 hour long. For if you *really* want to be an asset to the team. [Long video](https://www.youtube.com/watch?v=8JJ101D3knE).

## 1) Git setup

> If you followed the [Local Setup Guide](https://github.com/GillesVanPellicom/PE2-laravel/wiki/Local-Setup-Process), you can skip the setup and move on to procedure.


Git is the version control system we will be using for this project. If you don't have git installed on your machine, you can download it [here](https://git-scm.com/downloads).

The distinction between git and Github is important. Git is the actual VCS, while github is a platform that hosts git repositories online, allowing for collaboration. You can use git locally without Github, but you can't use Github without git.

In order to be able to interact with our Github repository, you'll need to be logged in with your Github account on git. To get this started, input the following commands:

```sh
git config --global user.name "Your name here"
git config --global user.email "youremailhere@example.com"
```

Replace the name and email with your own.

Your name will be displayed on your commits, and your email is used to associate your commits with your Github account. Make sure to use your real first name here, as this will be displayed on your commits. Also make sure to use the email address associated with your Github account, this will not work otherwise.

Next time you use a git command which requires authentication, Github will prompt you to log in. Follow these instructions.

For security, Github has disabled password-based authentication. You'll have to generate a [Personal Access Token (PAT)](https://github.com/settings/tokens) to authenticate. Don't do this now, do this when asked.

## 2) Cloning the repository

Now we will make a local copy of the repository on your machine. This is called cloning.

Navigate to the directory where you want to store the project and run the following command:

```sh
git clone https://github.com/GillesVanPellicom/PE2-laravel/
```

If you are reading this step and didn't skip to step the procedure, you probably didn't follow the [Local Setup Guide](https://github.com/GillesVanPellicom/PE2-laravel/wiki/Local-Setup-Process), and have chosen to use your own solution to run the project. Before continuing, make sure you get your instance of the project running, since otherwise there is a chance you'll lose work by having to do trial-and-error.

Git should recognise this as a local repository and initialize local version control. You can test this like so:

```sh
git status
```

If this command doesn't error and gives you the current repository status, you've successfully cloned the repository.

The `git status` command can be used to see the current status of the branch you are working on, and is the most basic tool to see what's going on in your repository. You might not understand everything you have just read, but it's worth remembering the command.

## Procedure

### 1) Overview

In this guide, we'll cover how to use Git in a team environment where everyone works off the `development` branch and creates feature branches for individual tasks. The key commands we'll focus on are:

- `commit`
- `push`
- `pull`
- `checkout`
- `branch`

### 2) Ensure You Have the Latest Code

By default, git will place you in the `main` branch, but since you are not allowed to push to this branch for integrity reasons, you'll have to switch. Ensure you are on the `development` branch and up to date:

```sh
git checkout development  # Switch to the development branch
git pull origin development  # Fetch and merge the latest changes from the remote repository
```

You need to be in this branch because this is where you will create your own branch with the feature you're working on.

### 3) Create a Feature Branch

Always create a new branch from `development` for any feature or bug fix:

```sh
git checkout -b <first name>-<feature name>  # Create and switch to a new feature branch
```

This isolates your changes from the main development branch, making it easier to manage code updates and avoid conflicts.

> Never, under any circumstance, work directly in the development branch. This leads to a lot of problems. Any time you work on a new feature, make a feature branch.

Make sure to replace `<name>_<feature name>`:

- **<name>**: your first name.
- **<feature name>**: the name of the feature you're using this branch for.

E.g.: `gilles_manager-UI`

### 4) Work on Your Changes

Make modifications to the code and stage them:

```sh
git add <file1> <file2> ...  # Stage specific files for commit
```

Once changes are staged, commit them with a descriptive message:

```sh
git commit -m "Descriptive commit message"  # Save changes locally with a meaningful message, no emoji's >:(
```

This saves your changes locally, allowing you to track progress before pushing to the remote repository.

Be sure to keep your commits to only one thing at a time, so that other people are able to check your work if required. Don't work on 9 features for one day, complete only two of them, put them all in one commit at the end of the day and push them to the branch. Every substantial isolated change gets its own commit.

### 5) Push Your Changes

Push your feature branch to the remote repository:

```sh
git push origin feature-branch-name  # Upload your changes to the remote repository
```

This makes your branch available to other team members and allows for collaboration.

### 6) Open a Pull Request (PR) (If Necessary)

Only required in certain cases. You can skip this section until required.

- Go to GitHub.
- Navigate to the repository.
- Open a pull request from `feature-branch-name` into `development`.
- Request a review from your team.

A pull request allows your team to review your code, suggest improvements, and approve changes before merging into the main branch.

### 7) Sync Your Branch with Development (If Necessary)

If new commits are added to `development` while you are working, you must sync your branch:

```sh
git checkout development  # Switch to the development branch
git pull origin development  # Fetch and merge the latest changes
git checkout feature-branch-name  # Switch back to your feature branch
git merge development  # Merge the latest development changes into your feature branch
```

Alternatively, you can use rebase to keep a cleaner commit history:

```sh
git rebase development  # Reapply your changes on top of the latest development branch
```

If conflicts arise, resolve them manually, commit the resolution, and continue with development.

### 8. Merge and Delete Feature Branch

Once you have merged into `development`:

- Delete the branch locally:
  ```sh
  git branch -d feature-branch-name  # Remove the branch from your local system
  ```
- Delete the branch remotely:
  ```sh
  git push origin --delete feature-branch-name  # Remove the branch from the remote repository
  ```

This keeps the repository clean and prevents unnecessary branches from accumulating.

### 9) Keep Your Local Development Branch Updated

Regularly pull the latest changes from `development` to stay up to date:

```sh
git checkout development  # Switch to the development branch
git pull origin development  # Fetch and merge the latest updates
```

Keeping your local development branch updated ensures that you are working with the latest version of the codebase, reducing conflicts when merging changes.

## Additional Notes

- Always ensure `development` is up to date before creating a new branch.
- Use meaningful commit messages to help track changes.
- Sync your feature branch with `development` if the base branch has changed significantly.
- Delete old branches to keep the repository clean.

Following this workflow ensures smooth collaboration and minimizes merge conflicts.



