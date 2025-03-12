The default method for running this project is within a Docker container. Docker simplifies the sharing of a fully pre-configured development environment across the team, effectively preventing the classic “but it works on my machine” issue. By maintaining a single, consistent environment using the main branch, any necessary configuration changes made by one team member will automatically propagate to everyone through GitHub, ensuring mostly seamless updates and consistency.

I'm aware that this may seem like a lot just to set up the project, but it's still easier than any of the alternatives.

### ⚠️ NOTICE

> There is currently a fatal bug in the newest version of docker desktop on windows only, preventing this procedure from working. Workaround steps are provided, but the instructions have now become much less clear. Pay close attention to which steps you are told to follow and which ones to skip.

With the preamble out of the way, here's a step-by-step guide on how to set up a local development environment for our project using Docker.

## (Windows only) Install WSL

> If you already have the **latest** version of WSL installed, skip to the "Install Ubuntu" step.

For this step, I'm assuming virtualization is enabled in your device BIOS.

Open a powershell terminal in administrator mode.

Enable WSL with this command:

```sh
dism.exe /online /enable-feature /featurename:Microsoft-Windows-Subsystem-Linux /all /norestart
```

Enable VM with this command (via terminal or command prompt with Admin privileges):

```sh
dism.exe /online /enable-feature /featurename:VirtualMachinePlatform /all /norestart
```

If the following wsl commands aren't recognized, fix by rebooting your device.

Update WSL:

```sh
wsl --update
```

Set WSL2 as your default version:

```sh
wsl --set-default-version 2
```

### Install Ubuntu

> If you already have Ubuntu WSL installed, skip this step.

Install Ubuntu from the Microsoft Store and follow install instructions

Run this command to verify your installation.

```sh
 wsl --list --verbose 
```

You should see "Ubuntu" listed as a distro.

Typing in the following command should get you into your Ubuntu shell:

```sh
 wsl
```

Follow the provided instructions to set up the Ubuntu VM.

## 1) Install Docker

Pay close attention to which steps you are supposed to follow and which ones aren't meant for you. Go either to the "Windows" or "macOS, Linux" sections, based on your OS.

### Windows:

- [Windows installer](https://desktop.docker.com/win/main/amd64/178610/Docker%20Desktop%20Installer.exe) (v4.37.1)

If you already had Docker installed, continue reading. Else, follow the instructions in the installer and then skip to step "Test Docker".

There currently exists a bug in the newest version of docker. You'll have to downgrade. Rename the installer you've just downloaded to `ddi.exe`. Now run the following command:

```sh
./ddi.exe install --disable-version-check
```

Follow the provided steps.

Your Docker version is now successfully downgraded, go to step "Test Docker"

### MacOS, Linux:

- [MacOS & Linux installers](https://www.docker.com/products/docker-desktop/) (latest version)

Choose the correct image for your device. Open the installer and follow the instructions.

### Test Docker

> (Windows Only) Once docker is installed, DO NOT UPDATE. When the app opens, immediately go to "Settings > Software updates" and turn off "Always download updates". The newest version at the time of writing has a fatal bug.

To test if you have successfully installed Docker, open a terminal and run the following command:

```sh
docker
```

If you see something along the lines of "this is how you use the command" and not "command not found", you've installed docker successfully.

As luck would have it, WSL also isn't particularly stable this version. If Docker ever gives you the following error, complete the given steps. You don't have to do anything otherwise.

```txt
terminating WSL distro "docker-desktop": running WSL command wsl.exe 
C:\WINDOWS\System32\wsl.exe --terminate docker-desktop: 
There is no distribution with the supplied name.
```

Shut down docker via task manager and run the following commands to remedy:

```sh
wsl --unregister docker-desktop
wsl --unregister docker-desktop-data
```

Start Docker up again.

## 2) Clone the repository

For this step, I'm assuming you already have [git](https://git-scm.com/downloads) installed and that you are already logged in to GitHub on git. If not, complete [step 1 and 2 from this guide](https://GitHub.com/GillesVanPellicom/PE2-laravel/wiki/GitHub-Guide) first.

### Windows

Since WSL to windows I/O operations are slow, we'll be placing the project internally in the wsl system.

Open a WSL terminal, create a project folder and navigate to it:

```sh
wsl
mkdir ~/project
cd ~/project
```

Now clone the repository:

```sh
git clone https://GitHub.com/GillesVanPellicom/PE2-laravel/
```

Git will now download the project and initialize local version control.


### macOS, Linux

Navigate to the directory where you want to store the project and run the following command:

```sh
git clone https://GitHub.com/GillesVanPellicom/PE2-laravel/
```

Git will now download the project and initialize local version control.

## 3) Initialize the docker container

Navigate to the project root directory and run the appropriate commands for your OS:

```sh
wsl # Only execute this command if your OS is windows.
# The WSL command opens up an ubuntu shell. 
# I've placed this "only execute when" command in front of every linux command which should be run in wsl. 
# Obviously, if you are still in a WSL terminal session, you don't need to repeat this command.

./vendor/bin/sail up -d
```

This will generate the docker container and start the webserver and database in the background. This process might take a while the first time. When the command has finished you should be able to see the container in the docker desktop dashboard.

In the Docker desktop dashboard, you can control the container. You can stop and start the containers from here. Here you can also send container specific commands, config inspection, etc.

Although there is a "delete" button associated with the container in the dashboard, I would advise against using it. If you ever want to delete the container, look [here](#considerations).

## 4) Initialize project

To finish the setup process, you'll have to run a few commands fetch/build the last dependencies.

### Changes in command environment

Since the project is running in a docker container, you cannot simply run the artisan command in your own terminal, since that terminal interacts with your machine and not the VM. To access the VM terminal run the following command:

```sh
wsl # Only execute this command if your OS is windows and if you are not currently in an Ubuntu shell.
./vendor/bin/sail shell
```

> As you can see, there is an extra command for Windows users. This is to open an Ubuntu shell, since the following command can only be run in a linux environment.

This will connect your terminal with the VM terminal. From here you can run artisan commands as you would normally.

```sh
php artisan <xyz>
```

If you tried running artisan commands outside of this shell, some of them might work, but all commands requiring the database will fail.

Remember, you will have to run this command every time you open a new terminal window.

### Finalize setup

With a terminal still in the root directory of the project:

Enter sail shell:

```sh
wsl # Only execute this command if your OS is windows and if you are not currently in an Ubuntu shell.
./vendor/bin/sail shell
```

Run the laravel composer:
```sh
composer install
```

Fetch node modules:

```sh
npm install
```

Generate the database and seed with test/production data:

```sh
php artisan migrate:fresh --seed
```


Finally, navigate to [localhost](http://localhost/) in your browser to verify that the app is running.

## Considerations

Like with XAMPP or any other managed webserver, docker has to be active with the development containers enabled in order to develop. These will shut down during every OS reboot and don't start automatically.

## Rebuild container

If the server configuration changes, you will have to rebuild the container. This can be done by running the following series of commands. There are some commands only for Windows users.

While these commands are in general preferred, I've seen some unpredictable behavior on windows clients. If this command doesn't work, use the "delete"-button in the Docker desktop GUI.

Take the containers down:

```sh
wsl # Only execute this command if your OS is windows and if you are not currently in an Ubuntu shell.
./vendor/bin/sail down -v
```

Always leave a couple of seconds between commands to let the containers shut down properly. Even when it has confirmed shutdown and cleanup, sometimes this being fast leads to issues. Rebuild the containers:

```sh
wsl # Only execute this command if your OS is windows and if you are not currently in an Ubuntu shell.
./vendor/bin/sail up -d
```

This only rebuilds/updates the development containers, not the project itself. No production code will be affected, and you won't have to do any of the setup commands again.



