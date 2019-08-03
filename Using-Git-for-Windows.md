
# Installing AppyBuilder Personal using Git

### Written by:

Peter:  [https://community.appybuilder.com/u/peter/summary](https://community.appybuilder.com/u/peter/summary) and

Dora Paz: [https://community.appybuilder.com/u/dora_paz/summary](https://community.appybuilder.com/u/dora_paz/summary)

# Windows instructions

**Git for Windows is required**  in order to install and run TortoiseGit . You can download the latest version here,  [https://git-scm.com/downloads ](https://git-scm.com/downloads)

In windows 10 you can download and install TortoiseGit ([https://tortoisegit.org/download/](https://tortoisegit.org/download/)) .  
Go to  [https://github.com/AppyBuilder/AppyBuilderPersonal](https://github.com/AppyBuilder/AppyBuilderPersonal)  - Press Clone or Download and copy the url address  
Open your file explorer and go to the folder in which you wish to download the offline version for example documents or desktop - right click and press Git clone

[![image](https://community.appybuilder.com/uploads/default/original/3X/b/8/b84fcf3f4340f010e5b44c0a0d2369b94edc3b36.png)](https://community.appybuilder.com/uploads/default/original/3X/b/8/b84fcf3f4340f010e5b44c0a0d2369b94edc3b36.png "image.png")


In the pop - up window press ok

[![image](https://community.appybuilder.com/uploads/default/original/3X/c/6/c6ce87064372c742bd935e05413b543e47b073c6.png)](https://community.appybuilder.com/uploads/default/original/3X/c/6/c6ce87064372c742bd935e05413b543e47b073c6.png "image.png")

image.png719×526 14.7 KB

Download will begin and when the process finishes you will have a folder named AppyBuilderPersonal which contains all files and folders. Run  **WinStartFrontend.bat**  to load frontend server ,  **WinStartBuildServer.cmd**  to load your build server, open your browser and start AppyBuilder Personal using the following url  **localhost:8888**  or  **computerip:8888**

Finally if you wish to  **PULL**  latest code updates right click in the directory - choose TortoiseGit and then Pull…

[![image](https://community.appybuilder.com/uploads/default/optimized/3X/0/5/055b03db6fc91296aa7a5b44c92e59d0191a0e94_2_311x500.png)](https://community.appybuilder.com/uploads/default/original/3X/0/5/055b03db6fc91296aa7a5b44c92e59d0191a0e94.png)


In the pop-up window press ok . Since I have the latest version I received the message that my files are up to date

![image](https://community.appybuilder.com/uploads/default/original/3X/7/e/7e629b7564b5ca334bcc7db44e7b4ddda50c15db.png)

# Ubuntu/Linux instructions

You can install GUI software to manage your Git folders but it is very easy from inside a terminal.

Make sure you have git installed on your system. You have to enter the following commands in a terminal.

> $ sudo apt update  
> $ sudo apt install git

You can check which version of Git you installed with

> git --version

Go to a place on your hard drive where you want to download the AppyBuilder Personal edition.

Open the folder in a terminal and type the following command in your terminal.

> git clone  [https://github.com/AppyBuilder/AppyBuilderPersonal.git](https://github.com/AppyBuilder/AppyBuilderPersonal.git)

A folder named  **AppyBuilderPersonal**  is created which contains all files and folders.

Enter that folder with

> cd AppyBuilderPersonal

and make the following files executable from inside the terminal.

> sudo chmod +x startBackend.sh  
> sudo chmod +x startFrontend.sh

Next execute each sh file in a separate terminal.

> ./startFrontend.sh  
> ./startBackend.sh

Wait until both servers are running.

Now you can open your browser and start AppyBuilder Personal using the following url

> localhost:8888

If you want the use the Scan QR code option of the companion you have to use your computers ip adress and then 8888. For example

> 192.168.xx.xxx:8888

When you want to update your AppyBuilderPersonal version to the latest version on Github you have to enter your AppyBuilderPersonal folder from inside a terminal and type

> git pull

Git will check if your version is up to date and if not will download the changed files.

All your projects should be save when pulling a new version but it is always good to keep backups of your most important projects.