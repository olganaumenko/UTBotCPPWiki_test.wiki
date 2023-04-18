# Set up Docker for your OS and run a container with Ubuntu 18.04–20.04

To set up Docker, follow the instructions for your OS:

* [Install Docker Desktop on Linux](https://docs.docker.com/desktop/install/linux-install/)
* [Install Docker Desktop on Windows](https://docs.docker.com/desktop/install/windows-install/)
* [Install Docker Desktop on Mac](https://docs.docker.com/desktop/install/mac-install/)

To run a Docker container with Ubuntu 20.04:

1. Create a container:
```bash
docker container create -i -t -p 5522:22 -p 5521:2121 --name utbot ubuntu:20.04
docker start utbot
```
2. Navigate to a container:
```bash
docker exec -it utbot /bin/bash
```
3. Create a user:
```bash
useradd -m utbot
usermod -aG sudo utbot
```
4. Set the user password:
```bash
passwd utbot
```
5. Set up SSH connection:
```bash
service ssh start
```
6. Exit Docker:
```bash
exit
```
