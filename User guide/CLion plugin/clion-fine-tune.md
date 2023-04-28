## Plugin settings

You can view and edit avalaible settings in `Settings` -> `Tools` -> `UTBot Settings`




2. Go to **Settings** > **Tools** > **UTBot Settings** and configure **Connection Settings**:

**Server port:** `5521`
**Server host name:** `127.0.0.1`
**Path to project on remote machine:** `/home/utbot/remote/c-example`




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