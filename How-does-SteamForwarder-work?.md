## How does SteamForwarder force Steam to download the windows game?

The interaction with the steam store can be performed in one of two available methods: via steamcmd or via native steam client. There is no hacking or tricking the system so user can not download the game that they does not own.

### SteamCMD mode

The steamcmd is well documented on [the Valve developers wiki](https://developer.valvesoftware.com/wiki/SteamCMD#Cross-Platform_Installation). The SteamForwarder install script runs an instance of steamcmd with script containing the `app_update` command and setting `@sSteamCmdForcePlatformType` variable to `windows`.

There are two problems exist with steamcmd:

* It unlogins native steam when started
* It does not download some paid games even when login and password supplied to it and the game was bought.

### Steam native mode

The steam native mode can be enabled via `--steamnative` flag passed to SteamForwarder installation script. The commands are being passed to the running steam using the pipe which steam lefts open for interaction with another instances of steam. For example, if you start steam when it is already running, it will tell to existing steam process to show the window through this pipe and then exit.

The feedback from steam is being received from its stdout in more tricky way. The steam process sends its stdout to the `tee` command which writes a log, so we can intercept the pipe by sending `SIGSTOP` to the `tee` process and reading this pipe via procfs. The `tee` process can be found in `/proc` as well. The complete algorithm is looks as follows:

* Find the steam process PID via `pidof` command
* Read link from the `/proc/<steam PID>/fd/1` (stdout pipe) to get name of pipe to the `tee` process
* Read link from the `/proc/<steam PID>/fd/5` to get steam input pipe. (usually it points to steam.pipe file)
* Iterate over processes in `/proc` to find a link to the same pipe.
* Suspend the `tee` process to avoid race condition when reading steam output using `SIGSTOP`
* Send commands to `/proc/<steam PID>/fd/5`
* Read an answer from `/proc/<steam PID>/fd/1`
* Continue the `tee` process by sending `SIGCONT` to it

When the `app_install` command is used to install the game, steam just starts downloading in the Downloads page and does not send any notifications to stdout when the game is downloaded. So user must restart the SteamForwarder installation script with `--no-download` option to finish the installation after downloading is complete.

### Downloading from Steam Depot

There is another way to download the game by downloading directly from steam depot. This way does not allow the steam to manage the game updates and does not allow it to break the installation due to platform incompatibility as well. To perform depot installation user may pass the `--depot` option to the SteamForwarder installation script and then the following steps will be proceeded:

* Game info request by `print_app_info` command (this step is being performed for classic mode as well)
* Searching depot IDs for windows depots in the game info
* (Only for steamcmd) making the steamclient.so link to the target download directory
* Sending `download_depot` commands for each depot and waiting for the download completion
* Moving downloaded files to target game directory

## How does SteamForwarder interact with windows game?

The short answer: like WINE does. SteamForwarder doing one simple thing - implements wine builtin library. You may notice that all dll libraries in wine can be used in one of two modes: builtin and native. Native means that wine will try to find actual windows dll file and load it. In builtin mode the library will be loaded from wine internal library representation: `<library>.dll.so` and all calls to that library will be handled by wine and transformed to the linux library calls. All WinAPI core libraries like `kernel32.dll` are used in builtin mode. So we can select builtin mode for `steam_api.dll` and wine will route all calls to `steam_api.dll.so` and the game will not notice any difference. The `steam_api.dll.so` implemented via SteamForwarder in its turn calls `libsteam_api.so` library in the same way that the game calls `steam_api.dll`, but using the linux call conventions. The call convention conversion process deserves its own article and won't be described here.