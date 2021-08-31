This is a short guide on how to install pilang on your computer. To learn pilang, see the [[Crashcourse|Crashcourse]] and the [[Beginners Crashcourse|Beginners Crashcourse]]. 

There are two ways to install pilang: Either you use the custom-made installer, or you do the installer's job manually. If you want to install pilang on an operating system other than Windows, you *cannot use* the installer and latter is your way to go. 

# Using the Installer

Using the installer to install pilang should be as simple as possible. 

1. Download the installer from the dedicated pilang release's page (see [Releases](https://github.com/JupiterPi/pilang/releases)). You should find it as `pilang-setup-v0.0.exe` (depending on what version you choose) as the first item under Assets. 
2. Open the application. You can customize the installation path by clicking `(change)`. By default, it is `C:\Users\<yourName>\pilang`. 
3. Click `install` to run the installer. After a few seconds, it should read "Finished installing succesfully!". You can then close the window. 
4. For the installation to take effect, you have to open a new terminal window for running pilang. 

# Manual Installation

If you want to install pilang on an operating system other than Windows (or if you just want to), you have to install pilang manually. 

1. Download the pilang binary from the dedicated pilang release's page (see [Releases](https://github.com/JupiterPi/pilang/releases)). You should find it as `pilang-v0.0.jar` (depending on what version you choose) as the second item under Assets. 
2. Pick any folder and place `pilang.jar` there. 

You can now run pilang using the command `java -jar <yourPathTo>/pilang.jar <arguments>` (as described later below). But to make things more convenient, you can create a script file to run that command for you. On Windows, that will be `pilang.bat` with the following content: 

```console
@echo off
java -jar <yourPathTo>\pilang.jar %*
```

On Linux, create `pilang.`