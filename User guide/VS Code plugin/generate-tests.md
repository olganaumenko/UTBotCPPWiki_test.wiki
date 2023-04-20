4) 
5) 
6) 
7) #### Open project
   For test project, we recommend
   use [c-example](https://github.com/UnitTestBot/UTBotCpp/tree/main/integration-tests/c-example)
	* `File` -> `Open Folder`

5) #### `(remote only)` Add SFTP config
	* in VSCode invoke `SFTP: config` command from the Command Palette `Shift + Ctrl + P` or `F1`
	* fill with your data
	* in VSCode invoke `SFTP: Sync Local -> Remote` command from the Command Palette `Shift + Ctrl + P` or `F1`
	* check files on server

   ![sftpconfigGif](https://github.com/UnitTestBot/unittestbot.github.io/raw/source/resources/gifs/sftpconfig.gif)

```json 
{
    "name": "ServerName",
    "host": "192.168.1.50", // your server ip, or host name
    "protocol": "sftp",
    "port": 22, // ssh port to server usually 22
    "username": "utbot", // username on server
    "remotePath": "/home/utbot/remote/c-example", // path for project should same with path that you set in UTBotCpp plugin settings 
    "uploadOnSave": true
}
``` 

6) #### Configure VSCode plugin
   [More about UTBot wizard](wizard)
	* in VSCode invoke `Run UTBot: Quickstart Wizard` command from the Command Palette `Shift + Ctrl + P` or `F1`
	* `Host` on `Connection` page
		* `(same machine)` set `localhost`
		* `(remote only)` set same with SFTP host ip
	* `Port` on `Connection` page by default `2121`, or `$PORT` that you use then run `./utbot_server_restart.sh $PORT`
	* `Remote Path` page
		* `(same machine)` set path to project that you open
		* `(remote only)` set same with SFTP remotePath
	* use defaults `Build Directory` and `CMake Options`
	* press Finish
	* Open `UTBot explorer` from left corner or press F1 and type `View: Show UTBot explorer`

   ![wizardGif]( https://github.com/UnitTestBot/unittestbot.github.io/raw/source/resources/gifs/wizard.gif)

7) #### First tests generation
	* right click on some source file `Generate Tests` -> `for Current File`
	* in lower right corner press `Create build folder`
	* in lower right corner press `Configure`

   ![generateGif]( https://github.com/UnitTestBot/unittestbot.github.io/raw/source/resources/gifs/generate.gif )

8) #### Generate tests
   [More generate tests](generating-tests)
	- For project
		* in VSCode invoke `UTBot: Generate Tests For Project` command from the Command Palette `Shift + Ctrl + P`
		  or `F1`
		* right click in VSCode folder explorer and click `UTBot: Generate Tests For Project`
	- For file open file
		* in VSCode invoke `UTBot: Generate Tests For Current File` command from the Command palette `Shift + Ctrl + P`
		  or `F1`
		* right click on it `Generate Tests` -> `for Current File`
	- For function open file with function
		* place the carriage in function body, invoke `UTBot: Generate Tests For Current Function` command from the
		  Command Palette `Shift + Ctrl + P` or `F1`
		* right click on function body `Generate Tests` -> `for Current Function`