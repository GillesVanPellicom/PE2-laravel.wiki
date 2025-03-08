This guide will start by covering the basics of GitHub required for this project. If you are already familiar with git, you can skip this section and move on to the procedure section.

## Understanding Git: The Basics

### The most important thing

While git and GitHub are extremely handy tools for collaboration, you can also make a lot of mistakes. When you make a mistake in GitHub, you don't just shoot yourself in the foot, you shoot your entire leg off and give the entire team a concussion because of the blast wave. Never simply copy and paste commands from the internet not knowing what it does thinking "Well I sure do hope this fixes my issue.". Ask people if you're unsure.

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

- **The big "I want to become a GitHub master" video**: 1 hour long. For if you *really* want to be an asset to the team. [Long video](https://www.youtube.com/watch?v=8JJ101D3knE).

## 1) Git setup

> If you followed the [Local Setup Guide](https://GitHub.com/GillesVanPellicom/PE2-laravel/wiki/Local-Setup-Process), you can skip the setup and move on to procedure.


Git is the version control system we will be using for this project. If you don't have git installed on your machine, you can download it [here](https://git-scm.com/downloads).

The distinction between git and GitHub is important. Git is the actual VCS, while GitHub is a platform that hosts git repositories online, allowing for collaboration. You can use git locally without GitHub, but you can't use GitHub without git.

In order to be able to interact with our GitHub repository, you'll need to be logged in with your GitHub account on git. To get this started, input the following commands:

```sh
git config --global user.name "Your name here"
git config --global user.email "youremailhere@example.com"
```

Replace the name and email with your own.

Your name will be displayed on your commits, and your email is used to associate your commits with your GitHub account. Make sure to use your real first name here, as this will be displayed on your commits. Also make sure to use the email address associated with your GitHub account, this will not work otherwise.

Next time you use a git command which requires authentication, GitHub will prompt you to log in. Follow these instructions.

For security, GitHub has disabled password-based authentication. You'll have to generate a [Personal Access Token (PAT)](https://GitHub.com/settings/tokens) to authenticate. Don't do this now, do this when asked.

## 2) Cloning the repository

Now we will make a local copy of the repository on your machine. This is called cloning.

Navigate to the directory where you want to store the project and run the following command:

```sh
git clone https://GitHub.com/GillesVanPellicom/PE2-laravel/
```

If you are reading this step and didn't skip to step the procedure, you probably didn't follow the [Local Setup Guide](https://GitHub.com/GillesVanPellicom/PE2-laravel/wiki/Local-Setup-Process), and have chosen to use your own solution to run the project. Before continuing, make sure you get your instance of the project running, since otherwise there is a chance you'll lose work by having to do trial-and-error.

Git should recognise this as a local repository and initialize local version control. You can test this like so:

```sh
git status
```

If this command doesn't error and gives you the current repository status, you've successfully cloned the repository.

The `git status` command can be used to see the current status of the branch you are working on, and is the most basic tool to see what's going on in your repository. You might not understand everything you have just read, but it's worth remembering the command.

## How to work on a feature

When working on a new feature, you always create a branch from Development. This way, you can work on your feature without affecting the main branch. Once you are done, you can merge your branch back into Development to get your changes distributed.

First, make sure you are on the Development branch. There are a few ways of doing this:

```sh
git status # This will show you the current branch and other info such as staging status.
# or
git branch # Will show you all branches and will mark your current branch with a star.
```

If you are already on Development, you don't have to do anything. If you are not, you can switch to the Development branch like so:

```sh
git checkout Development
```

This command is case-sensitive. Make sure to pay attention to the capitalization.

If the checkout command aborts because you have stages which aren't commited, you can get around this with the following command:

```sh
git stash
```

This command will remove your staged changes and save them for if you'd like to use them later. You can get them back with `git stash pop`.

Once you are on this branch, make sure you have the latest changes from the GitHub repository:

```sh
git pull
```

This will either download the changes from the repository or tell you that you are already up to date.

Now you can create a new branch for your feature. It's important you always create this branch when you are currently situated on the latest commit of the Development branch, since branching is based on where you are currently located.

```sh
git checkout -b first_name/feature_name 
```

A branch will be named starting with the first name of the person the branch belongs to, followed by the name of the feature: E.g.: "Julien/initial_database_migrations"

You can now work on your feature. Once you are ready to make a commit, you can add your changes to the staging area like so:

```sh
git add . # This will add all changes to the staging area.
# or
git add ./file1.txt /database/migrations/file2.php # This will add only file1 and file2 to the staging area.
```

When adding all files, make sure you don't accidentally add files which were changed but aren't meant to be added to this commit. You can check what files are staged using:

```sh
git status
```

If there are changes staged which you don't want to commit, you can unstage them like so:

```sh
git restore --staged ./file1
```

Check if the operation was successful with `git status`.

Once you are happy with the changes you've staged, you can commit them like so:

```sh
git commit -m "Meaningful commit message"
```

Keep commits small, manageable and isolated. Don't just put 3 days of work which you spent on 6 separate features in one single commit and push it. Make sure to save your feature as commits on that feature branch, and develop separate features on separate branches. This approach requires a bit of discipline but has many advantages and is great for rectifying screw-ups.

Since commit messages are public and will be used to communicate, check and reference pieces of code, we should take care to keep a certain standard, as with all team communication:

### ✅ Do’s

Write clear, concise messages.

- E.g.: (#123) Fix login bug preventing user authentication.

Keep messages short but informative.

- Ideally under 50 characters for the summary.

Reference issue/pull request numbers when applicable. (Reminder: issue numbers is how we track story points and pull requests is how we make merges)

- E.g.: (#123) Fix bug in checkout process

Use English, no Dutch or any other language.

- E.g.: (#123) Fix bug in checkout process

### ❌ Don'ts

Use vague messages

- E.g.: Fixed stuff.

Describe only what changed without context in the form of descriptions or issue/PR numbers.

- E.g.: Updated that caching logic.

#

Next, in case you've made an error in your commit message, you can amend it like so:

```sh
git commit --amend -m "Fixed commit message"
```

This command will change the commit message of the last commit.

In case you forgot a file in the last commit, you can amend it like so:

```sh
git add ./forgotten_file1
git commit --amend --no-edit
```

This will add the forgotten file to the last commit without changing the message.

Amend commands only work if you haven't pushed your changes to GitHub yet.

Once you want to push to GitHub, there is a special command you need to use for the first push specifically. You need to set the upstream repository. At the moment this branch doesn't know it's related to the GitHub repository.

```sh
git push -u origin branch_name # Replace branch_name with your current branch
```

After running this command once, you can run push like normal

```sh
git push
```

When your feature is ready to be merged, there is a special procedure in place to make sure the merge isn't going to break the entire codebase.

First, we merge the latest version of the Development branch with your own branch. When this is done you need to test your entire feature and any applicable parts of the software such as migrations, db seeds, etc. This is because it could be that when you branched from Development, a conflict wasn't there, but now there is. E.g.: if someone created a table named "jobs" and pushed this to migrations. Let's say your feature also creates a table named "jobs". Now we have a conflict. This is why we check first. It could also be that in the time you've taken to build a fix, there have been new changes which again break your feature. So you keep merging development into your feature branch until there are no errors from the first time. Only then you merge your feature into Development.

After you've commited all your changes and pushed them to the GitHub, return to the Development branch and fetch the latest changes.

```sh
git checkout Development
git pull
```

You might need to commit or stash any outstanding changes to make sure the checkout command doesn't abort.

Now we need to merge Development into your feature branch. This is done like so:

```sh
git checkout your_feature_branch # Make sure you are in the correct branch. Important.
git merge Development
```

Git will either tell you the merge completed automatically, or it will tell you there are conflicts. If there are conflicts, you need to resolve them. If not, you can skip the conflict resolution step.

### Resolving conflicts

When you have a conflict, you need to resolve it. This is done by opening the conflicting file as given by git. 

Watch one of the two videos to understand how to resolve conflicts. Depending on your editor of choice. 
 - [Microsoft VS Code](https://www.youtube.com/watch?v=HosPml1qkrg) 
 - [JetBrains brand IDE's](https://www.youtube.com/watch?v=mSfq1SoMocg).

Or if you prefer a written guide:
 - [Microsoft VS Code](https://code.visualstudio.com/docs/sourcecontrol/overview#_merge-conflicts)
 - [JetBrains brand IDE's](https://www.jetbrains.com/help/idea/resolve-conflicts.html)

### After merging Development into your feature branch

Once you have successfully merged Development into your feature branch, you need to test your feature. Run all migrations, seeds, tests, etc. If your feature works first time, you can merge it into Development, but only if you do it immediately after. Don't wait an hour. 

If you waited or if your feature didn't work first time, re-run the entire "merge Development into feature" procedure. Keep doing this until your feature works first-time.

### Merging your feature into Development

Merging your feature into development is done as such:

Go to the GitHub repository > pull requests > "New pull request"-button in the top-right corner.

Now you need to choose which branch to merge into which branch. "base" is the branch which will be merged into. In our case, we want to merge into Development. "compare" is the branch which will be merged. In our case, this is your feature branch.

<img width="436" alt="ss1" src="https://github.com/GillesVanPellicom/PE2-laravel/wiki/resources/Github-Guide/ss1.png" />

> In the picture, the base branch is called "cookies" because I forgot to edit in a real feature branch name. In practice, it would look more like "base: Julien/initial_database_migrations". Also, the base will always be "Development", these pictures are from an older procedure where we didn't always merge into "Development". We don't do that anymore since it causes protection conflicts.

Once you've selected your base and reference, GitHub will check if it can automatically merge or not. In theory you should have solved all conflicts earlier on so you won't ever get this issue. If it knows how to merge it'll say "able to merge", and you can proceed by pressing the "create pull request"-button. If there are any merge conflicts, you should be able to fix them either now or further along the road. Below, a picture of how this should look when a merge is automatically possible:

<img width="1690" alt="ss2" src="https://github.com/GillesVanPellicom/PE2-laravel/wiki/resources/Github-Guide/ss2.png" />

You will now move over to a new page. Here you are asked to provide a description of the merge, assign yourself to the pull request and finally press the button "create pull request"

<img width="1675" alt="ss3" src="https://github.com/GillesVanPellicom/PE2-laravel/wiki/resources/Github-Guide/ss3.png" />

You'll once again be moved to another page, GitHub will once again check for conflicts and let you know if a merge is possible. If it is, it should look something like the following picture. Press the merge button.

<img width="1350" alt="ss4" src="https://github.com/GillesVanPellicom/PE2-laravel/wiki/resources/Github-Guide/ss4.png" />

If not, you can't merge until all merge conflicts are resolved. If your merge fails for another reason, e.g. because you tried to overwrite a protected file/branch, you will need to mark the pull request as "closed", resolve the issue and create a new PR.

Once you merged the branches, your PR will look like this:

<img width="1352" alt="ss7" src="https://github.com/GillesVanPellicom/PE2-laravel/wiki/resources/Github-Guide/ss7.png" />

You have now successfully merged your feature into Development.

Now, since we only use a feature branch for one single feature, then remove it and make a new branch at the head of Development, you need to remove your now merged feature branch.

Press the "Delete branch" button as seen above.

In theory, you shouldn't be able to do anything wrong with the delete button. If you accidentally press delete when targeting the main or Development branch, you should be denied. If you press delete on your feature branch, all changes should already be merged so if you'd ever need to work on them again you could just create a new branch.

## GitHub rules

### Branch rulesets:

- [main branch ruleset](https://GitHub.com/GillesVanPellicom/PE2-laravel/rules/3811725?ref=refs%2Fheads%2Fmain)

- [Development branch ruleset](https://GitHub.com/GillesVanPellicom/PE2-laravel/rules/3898822?ref=refs%2Fheads%2FDevelopment)

- [all branches (default) ruleset](https://GitHub.com/GillesVanPellicom/PE2-laravel/rules/3851280?ref=refs%2Fheads%2Fmain)

### Branch merge methods:

- **Merge:** preferred method.
- **Rebase:** enabled, use cautiously.
- **Squash:** disabled.
  