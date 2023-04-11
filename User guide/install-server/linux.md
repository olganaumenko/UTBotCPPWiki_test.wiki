# Install UnitTestBot C/C++ server: if you have Linux

## Native installation for Ubuntu 18.04–20.04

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

## Docker installation for various Linux distributions

***
Having installed the server, proceed to [installing the client](https://github.com/olganaumenko/UTBotCPPWiki_test/wiki/install_client).