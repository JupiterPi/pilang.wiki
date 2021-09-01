This is a short guide on how to install pilang on your computer. To learn pilang, see the [[Crashcourse|Crashcourse]] and the [[Beginners Crashcourse|Beginners Crashcourse]]. 

There are two ways to install pilang: Either you use the custom-made installer, or you do the installer's job manually. If you want to install pilang on an operating system other than Windows, you *cannot use* the installer and latter is your way to go. 

# Using the Installer

Using the installer to install pilang should be as simple as possible. 

1. Download the installer from the dedicated pilang release's page (see [Releases](https://github.com/JupiterPi/pilang/releases)). You should find it as `pilang-setup-v0.0.exe` (depending on what version you choose) as the first item under Assets. 
2. Open the application. You can customize the installation path by clicking `(change)`. By default, it is `C:\Users\<yourName>\pilang`. 
3. Click `install` to run the installer. After a few seconds, it should read "Finished installing succesfully!". You can then close the window. 
4. For the installation to take effect, you have to open a new terminal window for running pilang. 

See the last chapter [Running pilang](https://github.com/JupiterPi/pilang/wiki/Setup#running-pilang) to learn how to run the pilang runtime. 

# Manual Installation

If you want to install pilang on an operating system other than Windows (or if you just want to), you have to install pilang manually. 

1. Download the pilang binary from the dedicated pilang release's page (see [Releases](https://github.com/JupiterPi/pilang/releases)). You should find it as `pilang-v0.0.jar` (depending on what version you choose) as the second item under Assets. 
2. Pick any folder and place `pilang.jar` there. 

You can now run pilang using the command `java -jar <yourPathTo>/pilang.jar <arguments>` (as described later below). But to make things more convenient, you can create a script file to run that command for you. 

## Windows

On Windows, that will be a new file `pilang.bat` (it is recommended to place that right next to `pilang.jar`) with the following content: 

```bash
@echo off
java -jar <yourPathTo>\pilang.jar %*
```

Then, use the Windows home screen's search bar and open "Edit environment variables for this account". In the upper half "User variables", double-click the `Path` variable for a new popup to appear. In that popup, click "New" and enter as a new item in the `Path` variable the path to your `pilang.jar` (that would be `<yourPathTo>` from the above examples). 

## Linux

On Linux, create a new file `pilang` (it is recommended to place that right next to `pilang.jar`) with the following content: 

```shell
#!/bin/bash
java -jar <yourPathTo>/pilang.jar "$@"
```

Then, run `chmod +x pilang` to make the shell script file actually executable. Next, you want to be able to run the script from anywhere and not have to specify the absolute path. To do that, you can add `<yourPathTo>` to the `PATH` environment variable: `PATH=<yourPathTo>:$PATH` will do that for you. 

## Mac

I disrespect Apple devices. 

# Running pilang

For a quick example, create a new directory `scripts` anywhere and place two files there: 

Script `hello.pi`:
```pilang
notice debug;
debug.print("Hello World!");
```

Manifest file `hello.pm`:
```
debug
hello.pi
```

Navigate to that directory in a terminal and run the following command: 

```console
$ pilang hello.pm
Hello World!
```

You have now successfully installed pilang! If you had any problems, feel free to contact me through this repo's [Discussions](https://github.com/JupiterPi/pilang/discussions) page. 