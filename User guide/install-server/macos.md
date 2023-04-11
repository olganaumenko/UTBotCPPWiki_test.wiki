# Install UnitTestBot C/C++ server: if you have macOS

## Docker installation

You can install the UnitTestBot C/C++ server on your macOS machine using Docker with Ubuntu 18.04–20.04.

<details>
    <summary>Install Docker Desktop on your Mac</summary>

Refer to the <a href="https://docs.docker.com/desktop/install/mac-install/">instructions</a> on how to set up the 
Docker Desktop on your macOS machine.
</details>

<details>
    <summary>Create a Docker container with Ubuntu 20.04</summary>

1. Create a container:
```bash
docker container create -i -t -p 5522:22 -p 5521:2121 --name utbot ubuntu:20.04
docker start utbot
```
2. Navigate to a container:
```bash
docker exec -it utbot /bin/bash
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
    <summary>Install the UnitTestBot C/C++ server in a Docker container</summary>

1. Download a ZIP archive with the release artifact (you can choose the release on [GitHub](https://github.com/UnitTestBot/UTBotCpp/releases)) to your working directory.
2. Copy the downloaded archive to the Docker container:
```bash
scp -P 5522 utbot-release-2022.12.0.zip utbot@127.0.0.1:/home/utbot/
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
unzip utbot-release-2022.12.0.zip
chmod +x unpack_and_run_utbot.sh
./unpack_and_run_utbot.sh
```
</details>

***
Having installed the server, proceed to [installing the client](https://github.com/olganaumenko/UTBotCPPWiki_test/wiki/install_client).