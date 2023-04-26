## CLion plugin

Вместо SFTP есть Deployment

* [Install or update plugin]()
* [Generate tests with default configuration]()
* [Fine-tune test generation]()
* [Get use of test results]()


If the UnitTestBot C/C++ server and the CLion plugin are installed on different machines, or the server is
  installed via Docker, you have to use the [Deployment](https://www.jetbrains.com/help/clion/deploying-applications.html) feature.



Step by step guide on how to get started with CLion plugin for UTBot.

This guide assumes you have already installed and ran server, and also you have installed CLion plugin.

1) #### Install CLion plugin
   [installation guide](install-clion-plugin.md)

2) #### Open project in CLion
   For test project, we recommend to
   use [c-example](https://github.com/UnitTestBot/UTBotCpp/tree/main/integration-tests/c-example)
3) #### `(remote only)` Configure CLion SFTP deployment
- Open `Settings -> Build, Execution, Deployment -> Deployment`
- Create SFTP configuration: click `+` and choose or create SSH config with server host and port, than
  specify the path to your project on the remote machine in mappings: for that click `auto-detect`
  button to determine `Root path` and then go to `Mappings` and fill in path **relative to
  Root path** to project on remote host.
- Go to `Options` and turn on upload on change

Here is demo of these three steps:
![sftpConfigDemo](https://github.com/UnitTestBot/unittestbot.github.io/blob/source/resources/gifs/clion_plugin/sftp/sftp-config.gif?raw=true)

- Go to `Project view` and right-click on your project root, then
  choose `Deployment`, click `Upload to ...` and choose the name of your
  SFTP configuration:

![sftpUploadDemo](https://github.com/UnitTestBot/unittestbot.github.io/blob/source/resources/gifs/clion_plugin/sftp/upload.gif?raw=true)

4) #### Configure CLion plugin
	- Press `Shift` twice and search for `UTBot: Quickstart Wizard` or click on a connection widget
	  and choose `Quickstart Wizard`
	- `Host` on `Connection` step
		- `(same machine)` set `localhost`
		- `(remote only)` set same with SFTP host ip
	- `Port` on `Connection` page by default `2121`, or `$PORT` that you use then run `./utbot_server_restart.sh $PORT`
	- `Remote Path` on `Connection` step
		- `(same machine)` set path to empty
		- `(remote only)` set same with SFTP mapping
	- use default `Build Directory` and `CMake Options`

![](https://github.com/UnitTestBot/unittestbot.github.io/blob/source/resources/gifs/clion_plugin/wizard/wizard-demo.gif?raw=true)

5) #### Check project configuration
	- Click on the connection widget and choose `Configure project`
	- Click on the `Generate build directory`
	- Click on the `Generate Missing Json Files`

   ![](https://github.com/UnitTestBot/unittestbot.github.io/blob/source/resources/gifs/clion_plugin/configure-project.gif?raw=true)

6) #### Generate tests
   [More generate tests](generating-tests-clion.md)
	- For project
		- in CLion invoke `UTBot: Generate Tests For Project` action from the search (opened by pressing `Shift` twice)
		- right click on any item in CLion project view and choose `UTBot: Generate Tests For Project`
	- For file
		- for opened c/cpp file in editor: right click in editor, choose `UTBot generate tests...` and then `For Current File`
		- or invoke `UTBot: Generate Tests For File` action from the search (opened by pressing `Shift` twice)
		- or right click on c/cpp file in project view and choose `UTBot: Generate Tests For File`
	- For function open file with function
		- place cursor in function body, right click `UTBot generate tests...`, choose invoke `UTBot: Generate Tests For Current Function`
		- place cursor in function body, invoke `UTBot: Generate Tests for Current Function` from search (opened by pressing `Shift` twice)

![generateDemo](https://github.com/UnitTestBot/unittestbot.github.io/blob/source/resources/gifs/clion_plugin/generate-tests-and-run-demo.gif?raw=true)


# CLion plugin for UTBot
<!---
name: Installing the CLion Plugin
route: /docs/cpp/installation/installing-the-clion-plugin
parent: Documentation
menu: Installation
description: A step-by-step instruction to install UnitTestBot plugin for CLion. 
--->

# Installing the CLion Plugin

## Steps to install

1. Open CLion. Go to `Settings -> plugins`
2. Uninstall the previous version of plugin. Skip this step if you install it for the first time
3. Click on `Settings` icon and then choose `Install from disk`
4. Choose plugin's zip file: `clion_plugin.zip`
5. Restart CLion

## Installation Demo

![clientInstallGif](https://github.com/UnitTestBot/unittestbot.github.io/blob/source/resources/gifs/clion_plugin/installation-demo.gif?raw=true)




# Plugin description

## UI overview

Main UI elements of the plugin are:
- Status bar icons, they show connection status and verbose mode option
- `UTBot consoles`, a window to show logs from server (GTest log, Server log) and plugin (Client log)
- `UTBot targets`, a window to show targets found by server in current project
- `UTBot Source Directories`, a view to show source directories marked green

![](https://github.com/UnitTestBot/unittestbot.github.io/blob/source/resources/images/clion_plugin/overview.png?raw=true)

## Tests generation

You can trigger tests generation in multiple ways:
- From editor context menu. For example, right click in editor and choose `UTBot Generate Tests... for File`

  <img src="https://github.com/UnitTestBot/unittestbot.github.io/blob/source/resources/images/clion_plugin/generate/from-editor.png?raw=true" alt="fromEditor" height="400" width="500">

- From project view context menu. For example, right click on file in project view and choose:
  `UTBot: Generate Tests For Folder`

  <img src="https://github.com/UnitTestBot/unittestbot.github.io/blob/source/resources/images/clion_plugin/generate/from-project-view.png?raw=true" alt="fromProjectView" height="600">
- From search window. Open search window by pressing `Shift` twice. Then search for a particular
  action, for instance `UTBot: Generate For project`

  ![fromProjectView](https://github.com/UnitTestBot/unittestbot.github.io/blob/source/resources/images/clion_plugin/generate/trigger-from-search.png?raw=true)

## Running tests with coverage

### Run a single test

**How-to steps**:

1. Open file with generated tests
2. Click on the icon located near the test

![runSingleTestGif](https://github.com/UnitTestBot/unittestbot.github.io/blob/source/resources/gifs/clion_plugin/run/run-single-test.gif?raw=true)

### Run all tests in a file

**How-to steps**:

1. Open file with generated tests
2. Click on the icon located near `UTBot` namespace

![runAllInFileGif](https://github.com/UnitTestBot/unittestbot.github.io/blob/source/resources/gifs/clion_plugin/run/run-all-in-file.gif?raw=true)

### Run all tests in project

**How-to steps**:

1. Open search window by pressing `Shift` twice
2. Search for `UTBot: Run All Tests and Show Coverage`

## Manage coverage

Consider the following scenario: you ran tests `A` with coverage, and then you run
some other tests `B` with coverage. Then a dialog with three options will be opened:

![dialog](https://github.com/UnitTestBot/unittestbot.github.io/blob/source/resources/images/clion_plugin/coverage/dialog.png?raw=true)

It is because there is already coverage displayed
from tests `A`, and you can choose:
- to merge coverage from `A` with `B` **(Add to active suites)**
- to replace coverage from `A` with coverage from `B` **(Replace active suites)**
- to show coverge only from `A` **(Do not apply collected coverage)**


## Plugin settings

You can view and edit avalaible settings in `Settings` -> `Tools` -> `UTBot Settings`

![](https://github.com/UnitTestBot/unittestbot.github.io/blob/source/resources/gifs/clion_plugin/settings-demo.gif?raw=true)

# Using CLion plugin

When you open your project in CLion with enabled plugin, UTBot Wizard will be shown.
It can be also opened from search window or by clicking on connection status widget and choosing
`Quickstart wizard`.

### Connection Step
On the connection step you should specify port, ip and remote path to project.
If you are running UTBot locally or in WSL and didn't change port, you can select checkbox
`Default server configuration on localhost (or WSL2)` to auto-fill all values for you.

**Port**

Port for sending grpc requests to UTBot server. Usually it is `2121`, if you didn't change it when running UTBot.

**Host**

Ip address for sending grpc requests to UTBot server.
If you run UTBot locally or in WSL, leave it as `localhost`.

**Remote path**

Path to your project on remote machine. Leave it empty, if you run UTBot locally.
If you use CLion's SFTP deployment for synchronization, make sure
that in SFTP config you specified the same path in mappings for synchronization.

### Build Directory and CMake Options

**Relative path to build directory**
Relative to project path to directory for UTBot artifacts. It must be different from
build directory that CLion uses.

**CMake options**
CMake options that UTBot uses for building the project. They must include: `-DCMAKE_EXPORT_COMPILE_COMMANDS=ON`, `-DCMAKE_EXPORT_LINK_COMMANDS=ON`

### Finishing wizard
After you have filled all parameters correctly, you should be connected to UTBot server and you can explore UTBot capabilities.

![clionWizardInstallGif](https://github.com/UnitTestBot/unittestbot.github.io/blob/source/resources/gifs/clion_plugin/wizard/wizard-demo.gif?raw=true)

<!---
route: /docs/cpp/usage/clion/generating
parent: Documentation
menu: Usage
description: This page describes various ways to generate tests from CLion. 
--->

# Generating Tests in CLion

This page describes various ways to generate tests from CLion.

## Generating Tests for Project

You can generate tests for the entire project.

**How-to steps**:

1. Press `Shift` twice to open search window
2. Search for `UTBot: Generate Tests for project`

![projectClionGif](https://github.com/UnitTestBot/unittestbot.github.io/blob/source/resources/gifs/clion_plugin/generate/for-project-demo.gif?raw=true)

> 📝**Note**
>
> It can take some time to analyze a big project. If you see a pop-up message at the right bottom corner of the IDE window, it means analysis is still in progress.
> Once code analysis is completed, a test folder will be created.

## Generating Tests for Folder

You can generate tests for the folder.

**How-to steps**:

1. Right mouse click on folder in Project View
2. Select `UTBot: Generate Tests for Folder`

![folderGif](https://github.com/UnitTestBot/unittestbot.github.io/blob/source/resources/gifs/clion_plugin/generate/for-folder-demo.gif?raw=true)

## Generating Tests for File

You can generate tests for a `'*.c'` file.

> 📝**Note**
>
> It's worth to note only public functions (declared in a corresponding header file) are considered as targets for tests.

**How-to steps**:

1. Right mouse click in editor for c/cpp file
2. Select `UTBot: Generate Tests... for Current File`.

![file.Gif](https://github.com/UnitTestBot/unittestbot.github.io/blob/source/resources/gifs/clion_plugin/generate/for-file-demo.gif?raw=true)

Once code analysis is completed, a test folder with test named according convention `test_%filename%.cpp` will be
created. Now you can sync local and remote environments, recompile the project and run tests.

## Generating Tests for Function

Generate tests for a particular function is also possible.

**How-to steps**:

1. Move the caret inside function body;
2. Right mouse click to a text editor;
3. Select `UTBot: Generate Tests... > for Current Function`.

![function.Gif](https://github.com/UnitTestBot/unittestbot.github.io/blob/source/resources/gifs/clion_plugin/generate/for-function-demo.gif?raw=true)

Once code analysis is completed, a test folder with test named according convention `test_%filename%.cpp` will be
created. Now you can sync local and remote environments, recompile the project and run tests.

## Generating Tests for Line

It's even possible to cover a particular branch instead of entire function.

**How-to steps**:

1. Move the caret to a line you're going to cover by a test;
2. Right mouse click to a text editor;
3. Select `UTBot: Generate Tests... > for Current Line`.

![lineGif](https://github.com/UnitTestBot/unittestbot.github.io/blob/source/resources/gifs/clion_plugin/generate/for-line-demo.gif?raw=true)

Once code analysis is completed, a test folder with a test file named according convention `test_%filename%.cpp` will be
created. Now you can sync local and remote environments, recompile the project and the run test.

## Generating Tests with Prompted Result

If you need to find parameters for which a function returns a specific output, you may find this UTBot feature extremely
useful.

> 📝**Note**
>
> In general, UTBot **is not able to solve NP-hard problems**, that's why it is meaningless to use this feature on, for example, hash functions.

**How-to steps**:

1. Move the caret inside a function body;
2. Right mouse click to a text editor;
3. Select `UTBot: Generate Tests... > with a Prompted Result`.

![lineGif](https://github.com/UnitTestBot/unittestbot.github.io/blob/source/resources/gifs/clion_plugin/generate/with-prompted-result-demo.gif?raw=true)

Set up a condition (as an inequation or as an equation) the target output satisfies:
an operator (in C syntax), a value (constants supported only).

## Generating Tests that Fail Assertion

If some code blocks in your project are guarded by asserts (means, classic C-language asserts provided by "assert.h")
you probably want to know which parameters break them. With UnitTestBot you can generate tests to find such parameters.

**How-to steps**:

1. Move the caret to a line with `assert(...)` statement you're going to break;
2. Right mouse click to a text editor;
3. Select `UTBot: Generate Tests... > that Fail an Assertion`.

![lineGif](https://github.com/UnitTestBot/unittestbot.github.io/blob/source/resources/gifs/clion_plugin/generate/for-assertion-demo.gif?raw=true)

Once code analysis is completed, a test folder with a test file named according convention `test_%filename%.cpp` will be
created.

> ⚠️**Be advised**
>
> It's not recommended to include assert-failures tests to a common test suite with regular checks as a failure triggers the engine to terminate tests execution.




# Status bar icons

Before you start working with UTBot, it is worth to pay attention to the status bar in IDE
and UTBot-specific controls there:

<img src="https://github.com/UnitTestBot/unittestbot.github.io/blob/source/resources/images/clion_plugin/statusbar/status-bar-icons.png?raw=true" alt="drawing" height="25"/>

## Connection status

Connection status indicates whether the client and the server have established a connection.
If the connection is lost, you'll see

<img src="https://github.com/UnitTestBot/unittestbot.github.io/blob/source/resources/images/clion_plugin/statusbar/not-connected.png?raw=true" alt="drawing" height="25"/>

In such case you need to check if UTBot is still running or/and your connection
settings. For specifying connection settings we recommend using `UTBot Quickstart Wizard`.

Clicking on the connection status icon, you see the list of useful actions that can be invoked:

<img src="https://github.com/UnitTestBot/unittestbot.github.io/blob/source/resources/images/clion_plugin/statusbar/status-bar-actions.png?raw=true" alt="drawing" height="100"/>

- `Quickstart Wizard` shows wizard for configuring plugin
- `Configure project` sends request to UTBot to check that project is configured for
  generating tests. UTBot will check that build directory for UTBot artifacts exists and
  that it contains `compile_commands.json` and `link_commands.json` (for purpose of these
  files see [Compile Database](https://github.com/UnitTestBot/UTBotCpp/wiki/compile-database)).
  In case build directory does not exist or mentioned json files are not present, plugin will
  show notifications with actions to create build directory/json files
- `Reset cache and configure project` maybe useful if UTBot doesn't generate tests.

## Verbose mode

You can change the verbose option from status bar.

If verbose mode is enabled or disabled, it is represented as follows:

<img src="https://github.com/UnitTestBot/unittestbot.github.io/blob/source/resources/images/clion_plugin/statusbar/verbose-on.png?raw=true" alt="drawing" height="23"/> 

<img src="https://github.com/UnitTestBot/unittestbot.github.io/blob/source/resources/images/clion_plugin/statusbar/verbose-off.png?raw=true" alt="drawing" height="23"/> 

