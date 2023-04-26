If the UnitTestBot C/C++ server and the CLion plugin are installed on different machines, or the server is
installed via Docker, you have to use the [Deployment](https://www.jetbrains.com/help/clion/deploying-applications.html) feature.



## Install the plugin


1. Open CLion. Go to `Settings -> plugins`
2. Uninstall the previous version of plugin. Skip this step if you install it for the first time
3. Click on `Settings` icon and then choose `Install from disk`
4. Choose plugin's zip file: `clion_plugin.zip`
5. Restart CLion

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


- Go to `Project view` and right-click on your project root, then
  choose `Deployment`, click `Upload to ...` and choose the name of your
  SFTP configuration:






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


5) #### Check project configuration
	- Click on the connection widget and choose `Configure project`
	- Click on the `Generate build directory`
	- Click on the `Generate Missing Json Files`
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


## UI overview

Main UI elements of the plugin are:
- Status bar icons, they show connection status and verbose mode option
- `UTBot consoles`, a window to show logs from server (GTest log, Server log) and plugin (Client log)
- `UTBot targets`, a window to show targets found by server in current project
- `UTBot Source Directories`, a view to show source directories marked green




