# create and run a Docker container

Having installed WSL on your computer, prepare for creating a Docker container:

1. Create a WSL container with Ubuntu 18.04:
```bash
wsl --install -d Ubuntu-18.04
```
2. In this container, install Docker and create a Docker user:
```bash
sudo apt update
sudo apt install docker.io -y
sudo usermod -aG docker $User
```
3. Start the Docker daemon:
```bash
dockerd

INFO[0000] +job init_networkdriver()
INFO[0000] +job serveapi(unix:///var/run/docker.sock)
INFO[0000] Listening for HTTP on unix (/var/run/docker.sock)
```

