# Install the UnitTestBot C/C++ server

To meet the [system requirements](https://github.com/olganaumenko/UTBotCPPWiki_test/wiki/system-requirements), choose one of the UnitTestBot C/C++ installation options and prepare the
corresponding environment. For all options, you can install the server locally or remotely (on the other machine).

<!-- TOC -->
  * [If you have Linux](#if-you-have-linux)
    * [Native installation for Ubuntu 18.04–20.04](#native-installation-for-ubuntu-18042004)
    * [Docker installation for various Linux distributions](#docker-installation--for-various-linux-distributions-)
  * [If you have Windows](#if-you-have-windows)
    * [Windows Subsystem for Linux (WSL2) installation](#windows-subsystem-for-linux--wsl2--installation)
    * [Docker installation](#docker-installation)
  * [If you have macOS](#if-you-have-macos)
    * [Docker installation](#docker-installation-1)
<!-- TOC -->

## If you have Linux

### Native installation for Ubuntu 18.04–20.04

To install and run the UnitTestBot C/C++ server on a Linux host:

1. Download a ZIP archive with the release artifact (you can choose the release on [GitHub](https://github.com/UnitTestBot/UTBotCpp/releases)) to your working directory. 
2. Unarchive the downloaded ZIP file.
3. To unpack the necessary dependencies and to run the server executable, run the script:
```sh
$ chmod +x unpack_and_run_utbot.sh && ./unpack_and_run_utbot.sh
```
You will get information about the server process ID, the logging path, the path to temporary artifacts and the port 
(the default option is `2121`). To kill the server, use `kill $pid`.

To run the UnitTestBot C/C++ server on the other port, navigate to the `utbot_distr` directory and run the script:
```sh
$ ./utbot_server_restart.sh $PORT
```

<details>
  <summary><ins>Watch demo</ins></summary>
![serverInstallGif](https://github.com/UnitTestBot/unittestbot.github.io/raw/source/resources/gifs/serverInstall.gif)
</details>

### Docker installation for various Linux distributions



## If you have Windows

### Windows Subsystem for Linux (WSL2) installation

Before installing WSL1 or WSL2 on you Windows 10 or Windows 11 machine, make sure virtualization is enabled:

1. Open **Task manager** (press **Ctrl+Alt+Del**), choose **Performance** and check if virtualization is enabled. If 
   not, perform the following two steps.
3. Find **Turn Windows Features on or off** in Windows settings and turn on 
   **Hyper-V** features.
5. Enable virtualization via BIOS.

<details>
  <summary>Install WSL2 on you Windows 10 or Windows 11 machine</summary>

1. Create an empty WSL2 container with Ubuntu 18.04 (you may need to run commands as administrator):

```PowerShell
wsl --install -d Ubuntu-18.04
```

2. Perform the initial setup for WSL2 user (in this example, we use "utbot"):

  ```bash
  Installing, this may take a few minutes...
  Please create a default UNIX user account. The username does not need to match your Windows username.
  For more information visit: https://aka.ms/wslusers
  Enter new UNIX username: utbot
  Enter new UNIX password:
  Retype new UNIX password:
  passwd: password updated successfully
  Installation successful!
  To run a command as administrator (user "root"), use "sudo <command>".
  See "man sudo_root" for details.
  ```

3. Check if installation is finished: the new WSL2 container is called _Ubuntu-18.04_ by default:

```PowerShell
PS C:\Users\user> wsl --list --verbose
  NAME                   STATE           VERSION
  Ubuntu-18.04           Running         2      <---------- Newly installed WSL2 container   
```

4. Install the build-related packages and GCC 9:

```bash
sudo apt-get update -y
sudo apt-get upgrade -y
sudo apt-get dist-upgrade -y
sudo apt-get install build-essential software-properties-common -y
sudo add-apt-repository ppa:ubuntu-toolchain-r/test -y
sudo apt-get update -y
sudo apt-get install gcc-9 g++-9 -y
sudo update-alternatives --install /usr/bin/gcc gcc /usr/bin/gcc-9 60 --slave /usr/bin/g++ g++ /usr/bin/g++-9
sudo update-alternatives --config gcc
```
</details>

<details>
  <summary>Install the UnitTestBot C/C++ server in WSL2</summary>

1. Create the directory:
  ```bash
  mkdir utbotcpp 
  ```
2. Navigate to the created `utbotcpp` directory:
  ```bash
  cd utbotcpp 
  ```
3. Download a ZIP archive with the release artifact (you can choose the release on [GitHub](https://github.com/UnitTestBot/UTBotCpp/releases)):
  ```bash
  wget https://github.com/UnitTestBot/UTBotCpp/releases/download/2022.12.0/utbot-release-2022.12.0.zip
  ```
4. Unarchive the downloaded ZIP file (make sure you have the `unzip` utility installed: `sudo apt-get install unzip`):
  ```bash
  unzip utbot-release-2022.12.0.zip
  ```
5. Unpack the _tar_ archive:
  ```bash
   tar -xvzf utbot_distr.tar.gz
  ```
6. Install and run the server with the _root_ privileges:
  ```bash
  sudo chmod +x unpack_and_run_utbot.sh && ./unpack_and_run_utbot.sh
  ```
_Note:_ the UnitTestBot C/C++ server must be run with the _root_ privileges to get access to the Windows File System 
with the necessary permissions.
</details>

<details>
  <summary>Start (restart) the UnitTestBot server</summary>

* You can restart the UnitTestBot C/C++ server only. From the "utbot" user home directory in 
  your WSL2 container (check your directory path), run:
  ```bash
  sudo ~/utbotcpp/utbot_distr/utbot_server_restart.sh
  ```
* You can restart WSL2 from the PowerShell command line:
  ```PowerShell
  wsl --terminate Ubuntu-18.04
  ```
  Run the WSL2 _Ubuntu-18.04_ container again and start the server using the internal script (check your directory 
  path):
  ```bash
  sudo ~/utbotcpp/utbot_distr/utbot_server_restart.sh
  ```
  </details>

### Docker installation

Set up the [Docker Desktop WSL 2 backend](https://docs.docker.com/desktop/windows/wsl/) on Windows.

<details>
    <summary>Create a Docker container with Ubuntu 20.04</summary>

1. Create a container:
```bash
docker container create -i -t -p 5522:22 -p 5521:2121 --name utbot-test ubuntu:20.04 #5522 ssh port, 5521 utbot port
docker start utbot-test
```
2. Navigate to a container:
```bash
docker exec -it utbot-test /bin/bash
```
3. Install the dependency:
```bash
apt update && apt install sudo vim openssh-server unzip gcc-9 g++-9 make -y
```
4. Create a user:
```bash
useradd -m utbot
usermod -aG sudo utbot
```
5. Set the user password:
```bash
passwd utbot
```
6. Set up SSH connection:
```bash
service ssh start
```
7. Exit Docker:
```bash
exit
```
</details>

<details>
    <summary>Install the UnitTestBot C/C++ server in a Docker container</summary>summary>

1. Download a ZIP archive with the release artifact (you can choose the release on [GitHub](https://github.com/UnitTestBot/UTBotCpp/releases)) to your working directory.
2. Copy the downloaded archive to the Docker container:
```bash
scp -P 5522 utbot-dev-2022.7.198.zip utbot@127.0.0.1:/home/utbot/
```
3. Establish SSH connection to a Docker container:
```bash
ssh utbot@127.0.0.1 -p 5522
```
4. Set up the UnitTestBot C/C++ server:
```bash
chsh -s /bin/bash  #change sh to bash
sudo update-alternatives --install /usr/bin/gcc gcc /usr/bin/gcc-9 60 --slave /usr/bin/g++ g++ /usr/bin/g++-9
sudo update-alternatives --config gcc
unzip utbot-dev-2022.7.198.zip
chmod +x unpack_and_run_utbot.sh
./unpack_and_run_utbot.sh
```
</details>

## If you have macOS

### Docker installation
