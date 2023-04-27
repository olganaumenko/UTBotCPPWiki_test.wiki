# Install and configure the UnitTestBot C/C++ plugin

TOC

## Install the plugin

To install the plugin from the ZIP file:

1. Download a ZIP archive with the release artifact. You can choose the release on [GitHub](https://github.com/UnitTestBot/UTBotCpp/releases). Unarchive this ZIP file.
2. In your CLion, go to **File** > **Settings**.
3. Select **Plugins**, click the gear icon and then **Install Plugin from Disk**.
4. In the folder with the unarchived files from the release artifact, select the `clion_plugin.zip` file an and click **OK**.
5. On **Plugins**, click **OK** to apply the changes and restart your IDE if prompted.

To check if the plugin is enabled, go to **File** > **Settings** > **Plugins** and choose **Installed**.

## Open the project

Go to **File** > **Open...** and select the project to generate tests for.

## Configure the plugin using _UTBot: Quickstart_ wizard

The UnitTestBot C/C++ server and the client can be installed on the same or on different machines. WSL and Docker
also behave differently: WSL automatically forwards the source paths to the server host,
while Docker requires establishing an SSH connection.

Choose one of two paths in the wizard to start using UnitTestBot C/C++:
* On the same machine or via WSL
* On different machines or via Docker

To launch the _UTBot Quickstart_ wizard, go to **Navigate** > **Search Everywhere** and enter _UTBot Quickstart_. 
Click on it.

You can also find the wizard in the **Status Bar** (lower right): select the **UTBot** widget and choose 
**Quickstart wizard**.

### On the same machine or via WSL

If the UnitTestBot C/C++ server and the client are installed _on the same machine_, or the server is installed
_via WSL_ (without using Docker), make sure the **Default server configuration on localhost (or WSL2)** checkbox in 
the wizard is selected.

The default settings are:
* **Host:** `localhost`
* **Port:** `2121`
* **Remote Path:** autofilled
* **Build Directory:** `build`
* **CMake options:** <br>`-DCMAKE_EXPORT_COMPILE_COMMANDS=ON`</br><br>`-DCMAKE_EXPORT_LINK_COMMANDS=ON`</br>

Follow the default procedure — press **Next** until configuration is complete and proceed to generating tests.

### On different machines or via Docker

If the UnitTestBot C/C++ server and the CLion plugin are installed on different machines, or the server is
installed via Docker, you have to use the [Deployment](https://www.jetbrains.com/help/clion/deploying-applications.html) feature.

#### Configure an SFTP connection

Go to **Settings** > **Build, Execution, Deployment** > **Deployment**.
* On the **Connection** tab, create an SFTP connection (`UTBot server`): 
   * For **Type**, choose **SFTP**.
   * For **SSH configuration**, select a browse button: in **SSH Configurations**, enter your 
      information:

      * **Host:** `127.0.0.1`
      * **Username:** `utbot`
      * **Port:** `5522`
      * **Authentication type:** **OpenSSH config and authentication agent**

   * For the **Root path**, select **Autodetect** (e.g., you get `/home/utbot`).
* On the **Mappings** tab, specify the path to your project on the remote machine:

	**Deployment path:** `/home/utbot/remote/c-example`

#### Upload the project to the remote server

In the **Project** tool window, right-click on your project root folder, select **Deployment** > **Upload to...** and 
choose the name of your SFTP configuration (e.g., `UTBot server`).

#### Configure the plugin via wizard

Launch the _UTBot Quickstart_ wizard: go to **Navigate** > **Search Everywhere** and enter _UTBot Quickstart_. Click on it.
Make sure the **Default server configuration on localhost (or WSL2)** checkbox is cleared.

The default settings are:
* **Host:** `127.0.0.1`
* **Port:** `5521`
* **Remote Path:** `/home/utbot/remote/c-example`
* **Build Directory:** `build`
* **CMake options:** <br>`-DCMAKE_EXPORT_COMPILE_COMMANDS=ON`</br><br>`-DCMAKE_EXPORT_LINK_COMMANDS=ON`</br>

Follow the default procedure — press **Next** until configuration is complete.





The UnitTestBot C/C++ plugin builds and configures the project under test automatically — see notifications.


3) #### `(remote only)` Configure CLion SFTP deployment
- Open `Settings -> Build, Execution, Deployment -> Deployment`
- Create SFTP configuration: click `+` and choose or create SSH config with server host and port, than
  specify the path to your project on the remote machine in mappings: for that click `auto-detect`
  button to determine `Root path` and then go to `Mappings` and fill in path **relative to
  Root path** to project on remote host.
- Go to `Options` and turn on upload on change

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



Using CLion plugin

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

In such case you need to check if UTBot is still running or/and your connection
settings. For specifying connection settings we recommend using `UTBot Quickstart Wizard`.

Clicking on the connection status icon, you see the list of useful actions that can be invoked:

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




