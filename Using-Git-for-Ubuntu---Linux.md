# Installing AppyBuilder Personal using Git
### Written by:  
Peter: [https://community.appybuilder.com/u/peter/summary](https://community.appybuilder.com/u/peter/summary)

# Ubuntu/Linux instructions

You can install GUI software to manage your Gitfolders but it is very easy from inside a terminal.

Make sure you have git installed on your system. You have to enter the following commands in a terminal.

> $ sudo apt update  
> $ sudo apt install git

You can check which version of Git you installed with

> git --version

Go to a place on your hard drive where you want to download the AppyBuilder Personal edition.

Open the folder in a terminal and type the following command in your terminal.

> git clone  https://github.com/AppyBuilder/AppyBuilderPersonal.git  

A folder named  **AppyBuilderPersonal**  is created which contains all files and folders.

Enter that folder with

> cd AppyBuilderPersonal

and make the following files executable from inside the terminal.

> sudo chmod +x startBackend.sh  
> sudo chmod +x startFrontend.sh

Now you can open your browser and start AppyBuilder Personal using the following url

> localhost:8888

If you want the use the Scan QR code option of the companion you have to use your computers ip adress and then 8888. For example

> 192.168.xx.xxx:8888

When you want to update your AppyBuilderPersonal version to the latest version on Github you have to enter your AppyBuilderPersonal folder from inside a terminal and type

> git pull

Git will check if your version is up to date and if not will download the changed files.

All your projects should be save when pulling a new version but it is always good to keep backups of your most important projects.