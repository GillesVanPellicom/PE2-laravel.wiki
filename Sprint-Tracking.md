For this project we use GitHub projects to track the current sprint, backlog, ownership, story points, etc. On this page I will explain how to use this system to track your own progress and see how the entire project is coming along.

### ⚠️ NOTICE

> VERY IMPORTANT: Because there is no true manager role in our team, I was required to give everyone full read/write permissions to the project. This means you can not only edit your own items but also those from everyone else. Please be mindful of this. Also, please know that settings such as views, view configurations, layouts, renaming views, deleting views, project settings, fields, workflows, filtering, etc... are all GLOBAL. Meaning that while it might look like you are changing this for you alone, you are changing these settings for everyone. I can not stress enough how many problems it will cause if changes are made for the entire team. Do not touch anything not explicitly explained to you in the guide. If you still feel like you have the need to change something, contact r0997008 (@Gilles).

## Terminology

- **Sprint**: a development cycle. Ours is two weeks long.
- **Backlog**: the pile of features yet to be implemented.
- **Story points**: a way of measuring the difficulty of a task. Used to rate our individual performance.
- **Ownership**: the person currently handeling a task. E.g.: "Josh has ownership over task A".

## Story points

The difficulty of a task is measured by the number of story points assigned to it. By convention, story points range from 1 to 5, where 1 represents a relatively trivial task and 5 corresponds to 8+ hours of heavy work.

Each team member independently assigns story points to their tasks based on what they deem fair relative to the norm. These assignments are publicly visible and subject to random, unscheduled reviews by any member from the entire team. This approach eliminates the need for weekly story point meetings while maintaining oversight to prevent misuse of the system.

In case you disagree with a story point assessment, discuss it with the team before making alterations.

## Introduction

The project can be found [here](https://GitHub.com/users/GillesVanPellicom/projects/1/views/8). You could also navigate to the project by going to the [main repository](https://GitHub.com/GillesVanPellicom/PE2-laravel), and pressing the `projects` tab in the header.

Once there, you will see three distinct tabs:

<img width="" alt="ss1" src="https://github.com/GillesVanPellicom/PE2-laravel/wiki/resources/Sprint-Tracking/ss1.png" />

- **[Backlog](https://GitHub.com/users/GillesVanPellicom/projects/1/views/8)**: An overview of all tasks sorted by department. They are further sorted by priority. You can filter by specific sprints in the side-panel.
- **[My Sprint](https://GitHub.com/users/GillesVanPellicom/projects/1/views/13)**: An overview of all tasks you have ownership over, sorted by priority, for the current sprint. You can filter by completion state in the side-panel. If tasks are not yet completed and the next sprint starts, those task will not be removed, but they will become invisible on this page.
- **[Team](https://GitHub.com/users/GillesVanPellicom/projects/1/views/17)**: A table view of all tasks sorted by team member. You can filter for a specific member in the side-panel. This view is handy to check if you agree with the story points.

## Tasks

Because of the integration with GitHub, task are called "issues" in the context of this project.

> Issues can't be easily deleted in this case and GitHub will throw a temper tantrum. Don't just add an issue to see how the system works.

### Creating a New Issue

First, navigate to the `issues` tab in the header of the [main repository](https://GitHub.com/GillesVanPellicom/PE2-laravel). Next, create a new issue by pressing the button `new issue` in the top-right corner of this page. You will now see a modal with available templates:

<img width="" alt="ss2" src="https://github.com/GillesVanPellicom/PE2-laravel/wiki/resources/Sprint-Tracking/ss2.png" />

Press the "Create new uninitialized task" option. You'll now get a modal to create the task:

<img width="" alt="ss3" src="https://github.com/GillesVanPellicom/PE2-laravel/wiki/resources/Sprint-Tracking/ss3.png" />

Complete the initial creation by filling in the issue title and the description.

When creating issues, try not to overgeneralize. E.g.: don't just add one large issue "Customer Portal", but add multiple smaller issues like "Customer Portal - initial UI proof of concept".

Press the `create` button.

Now that your issue has been created, you will be redirected to the issue detail page. The issue will now automatically become visible in the project as an "Uninitialized" issue. This signals that the setup of this issue is not yet complete. To complete this, go to the sidebar to the right of the page issue detail page.

First, you should assign yourself to the issue. This is you taking ownership of the issue. You can also leave this option blank to make this an open task in the backlog. This way, when another team member doesn't know what to do, he can take ownership of one of said task. Do not forget this step, as without ownership, a task's story points won't be awarded to you.

<img width="" alt="ss4" src="https://github.com/GillesVanPellicom/PE2-laravel/wiki/resources/Sprint-Tracking/ss4.png" />

Next, unfold the project config found in the same sidebar. This will look like so:

<img width="" alt="ss5" src="https://github.com/GillesVanPellicom/PE2-laravel/wiki/resources/Sprint-Tracking/ss5.png" />

You now need to fill in all the relevant information to track the issue. Don't forget to change the "uninitialized" tag.

<img width="" alt="ss6" src="https://github.com/GillesVanPellicom/PE2-laravel/wiki/resources/Sprint-Tracking/ss6.png" />

You can find descriptions for each field option by clicking in order to help you choose.

That's it. You've just added your own task to the project. When looking in the [Backlog](https://GitHub.com/users/GillesVanPellicom/projects/1/views/8) tab, it should now look something like this:

<img width="" alt="ss7" src="https://github.com/GillesVanPellicom/PE2-laravel/wiki/resources/Sprint-Tracking/ss7.png" />
