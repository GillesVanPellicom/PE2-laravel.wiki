I was made aware of the fact that docker, specifically when instantiated on windows, takes up to a minute to complete simple web requests. This is obviously not acceptable.

The reason I didn't notice this during testing, is that I was using a Windows VM to test the windows install procedure. I simply attributed the slow response to VM overhead.

The problem is that docker uses linux on windows via WSL2, but the project is located in the windows file system. This means that linux has to go trough an entire I/O operation to interact with every file. Following is the fix:

## Docker Performance Fix (WINDOWS ONLY)

Make sure you've committed all your changes and remove the docker container

```sh
# Commit all changes first
./vendor/bin/sail down -v
```

You are now free to delete the folder where you've currently been working on the project.

We will now re-clone the project but inside the WSL system. Git should already be installed on wsl for this step. Usually this program comes with linux by default, if not, look up how to install git on ubuntu.

```sh
wsl
mkdir ~/project
cd ~/project
git clone https://GitHub.com/GillesVanPellicom/PE2-laravel/
```

Your project folder will now be located in the WSL file system. 

Since you are now on WSL, git will also run in WSL. This means that you will probably not be logged in on GitHub on that git instance. When pushing you will probably get an error telling you that you that you don't have permission and need to log in. There should be material about login in the GitHub wiki page. If that doesn't work, I trust you are all able to figure out for yourself how to log in.

Rebuild the containers:

```sh
./vendor/bin/sail up -d
# Don't forget to re run npm install, migrations, seeders, etc...
```

Navigate to [localhost](http://localhost/) to check if the migration was successful. There should be about a 96.67% to 99.98% decrease in load times, depending on your hardware.

Lastly, you'll need to connect your editor of choice to the WSL file system, as to be able to edit the project. As always, skip to the section about either VS Code or JetBrains IDE's:

### VS Code

Install the [WSL](https://marketplace.visualstudio.com/items?itemName=ms-vscode-remote.remote-wsl) extension. This will allow you to open the WSL file system in VS Code.

Once installed, you should see a blue square in the bottom left corner of the VS Code window. Click on it.

<img alt="ss1" src="https://github.com/GillesVanPellicom/PE2-laravel/wiki/resources/Docker-Performance-Fix/ss1.webp" />


You should now be prompted with a list of options. Click on "Connect to WSL".

<img alt="ss2" src="https://github.com/GillesVanPellicom/PE2-laravel/wiki/resources/Docker-Performance-Fix/ss2.webp" />


A connection is now going to be established. If this is your first time using WSL remote, some additional features might be installed first. This will cause wsl to reboot. Docker will also start acting up since WSL has stopped. Quit docker for the time being and restart it after the WSL reboot. This entire process will take some time.

Once a connection has been established, it should look like this:

<img alt="ss3" src="https://github.com/GillesVanPellicom/PE2-laravel/wiki/resources/Docker-Performance-Fix/ss3.webp" />

Navigate to file > open folder and select the project folder. "~/project/PE2-laravel" in this case. Press "OK".

<img alt="ss4" src="https://github.com/GillesVanPellicom/PE2-laravel/wiki/resources/Docker-Performance-Fix/ss4.webp" />

You should now be able to edit the project in VS Code.

### JetBrains IDE's

For JetBrains IDE's, follow [this](https://www.jetbrains.com/help/idea/how-to-use-wsl-development-environment-in-product.html#open-a-project-in-wsl) guide.

Honestly, they write such good documentation, Microsoft could learn something from them.
