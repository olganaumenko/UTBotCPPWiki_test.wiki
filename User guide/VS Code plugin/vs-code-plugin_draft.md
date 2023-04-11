## Visual Studio Code plugin

* [Install or update plugin]()
  SFTP - Не нужно, если на той же машине или WSL
  Нужно, если на разных физ машинах или в докере
* [Generate tests with default configuration]()
* [Fine-tune test generation]()
* [Get use of test results]()



Due to single FS project organization you don't need synchronize the project source on Windows with WSL2 UTBot server. As a result you don't need SFTP plugin. While mandatory setup of UTBot plugin (Run UTBot: Quickstart wizard) you need

Connection step:
Type localhost in Host field (NB! not 127.0.0.1, not a temporary IP address that will change each time the WSL2 container is started)
Type 2121 in Port field
Remote Path step: Type /mnt/d/dev/c-example-my-vc for windows project from d:\dev\c-example-my-vc in Remote Path field
That is all! Good luck!



# Installing the VS Code Plugin

## Steps to Install

1. Place [release](https://github.com/UnitTestBot/UTBotCpp/releases) zip archive in your working directory.
2. Unzip archive
3. Inovke `Extensions: Install from VSIX` command from the Command pallette (`Shift + Ctrl + P`).
4. Then, choose the `utbot_plugin.vsix` file, that contains in release zip archive.

## Installation Demo

![clientInstallGif](https://github.com/UnitTestBot/unittestbot.github.io/raw/source/resources/gifs/clientInstall.gif)


## Using VS Code extension

Let's suppose you opened your sources folder with VS Code with UTBot extension. It does not matter if that happened on
the same host with UTBot Server or on another one. In any case, you will see [UTBot Wizard](wizard) which will help you
to set up your project for UTBot.

Firstly, it will ask for an IP and port to look for the UTBot Server. You can specify `localhost` if it is the same
machine or an IP of the machine that runs UTBot Server.

Then, UTBot Wizard will ask for a path to look for sources, and you should specify a path on the host that runs UTBot
Server. If you are on the same machine, then use your path, else use the path of the folder which you sync to.

After that, you should specify build folder of your project which contains build artifacts that UTBot uses to generate
and build test files. If the project is not build yet, you can try to configure it automatically by clicking
notifications that UTBot will send.

After you complete the UTBot Wizard, you should be ready to experience UTBot capabilities!

![vscodeWizardInstallGif](https://github.com/UnitTestBot/unittestbot.github.io/raw/source/resources/gifs/wizardInstall.gif)