# Install the UnitTestBot C/C++ client

To connect to the UnitTestBot C/C++ server you have already [installed](https://github.com/olganaumenko/UTBotCPPWiki_test/wiki/install-server) on your machine,
choose one of the client interfaces and install it:

* [Visual Studio Code plugin](https://github.com/olganaumenko/UTBotCPPWiki_test/wiki/vs-code-plugin_draft)
* [CLion plugin](https://github.com/olganaumenko/UTBotCPPWiki_test/wiki/clion-plugin-draft)
* [Command-line interface](https://github.com/olganaumenko/UTBotCPPWiki_test/wiki/cli-draft)
* [GitHub Action](https://github.com/olganaumenko/UTBotCPPWiki_test/wiki/CodeAnalyzer)

UnitTestBot C/C++ server and client can be installed on the same or on different machines:
* If the UnitTestBot C/C++ server and the Visual Studio Code plugin are installed on different machines, or the 
server is installed via Docker, you have to install the [SFTP plugin](https://marketplace.visualstudio.com/items?itemName=liximomo.sftp).
* If the UnitTestBot C/C++ server and the CLion plugin are installed on different machines, or the server is
installed via Docker, you have to use the [Deployment](https://www.jetbrains.com/help/clion/deploying-applications.html) feature.