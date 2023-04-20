# Generate tests with default configuration



7) #### Open project
   For test project, we recommend
   use [c-example](https://github.com/UnitTestBot/UTBotCpp/tree/main/integration-tests/c-example)
	* `File` -> `Open Folder`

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