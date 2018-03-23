# LanguageServerRobot Application (LSR)

The LanguageServerRobot is a Windows console application, which can be launched using the following options.

**USAGE**
* TypeCobol.LanguageServerRobot [OPTIONS]

**OPTIONS DESCRIPTION:**

| Options                   | Description                                          |
| :------------------------ | :----------------------------------------------------|
| -l, --loglevel=VALUE      | _Logging level (1=Lifecycle, 2=Message, 3=Protocol)._|
| -v, --version             | _Show version_ |
| -h, --help                | _Show help_ |
| --lf, --logfile=PATH      | _PATH the target log file_ |
| -p, --prompt              | _Prompt to start a replay_ |
| -r, --robot               | _Robot Client/Server mode._ |
| -c, --client              | _Robot Client/Replay mode._ |
| --ioc                     | _Inversion of control._ |
| --script=PATH             | _PATH is the script file to be replayed._ |
| --suite=PATH              | _PATH is the session file to be replayed._ |
| -s, --server=PATH         | _PATH is the server path_ |
| --so, --soptions=VALUE    | _Server options_ |
| -d, --dir=PATH            | _PATH is the Scripts repository directory_ |
| -m, --monitoring          | _Show the monitoring Window_ |
| -e, --stoperror           | _Stop a replay at the first error_ |
| --init=PATH               | _PATH is the json file for a LSP "initialize" request_ |
| --config=PATH             | _PATH the json file for a LSP "workspace/didChangeConfiguration" notification._ |

## Recording mode
In the LSR recording mode, it is assumed that it's a client process that launched the LSR process.
The LSR recording mode is specified using the following options:

| Options                   | Description                                          |
| :------------------------ | :----------------------------------------------------|
| -r, --robot               | A Client launching a LSR process can redirect LSR standard Input/Output Stream, that is, it can send Json RPC LSP Messages using its output Stream and receive Json RPC LSP messages from the server using its Input Stream. |
| -s, --server=PATH         | _PATH is the server path_, it is the full path name to the server location, the server must be an Operating System executable process. LSR will redirect the server's standard Input/Output Stream to itself.|
| -d, --dir=PATH            | _PATH is the Scripts repository directory_, it is the directory where all sessions files and scripts document files will be stored. The default value for this option is: _C:\Users\\**<user_name>**\\AppData\Roaming\LanguageServerRobot\Repository_. Here **<user_name>** is your user name on your machine|
| --so, --soptions=VALUE    | _Server options_, here Server specific options can be specified as argument.s |
| -m, --monitoring          | _Show the monitoring Window_, The Language Server Robot Monitoring (LSRM) application will be launched and shown.|

## Replay mode
In the LSR replay mode it is assumed that a user launches the LSR application as a standalone process, by specifying a script or a session file to replayed.
The LSR replay mode is specified using the following options:

| Options                   | Description                                          |
| :------------------------ | :----------------------------------------------------|
| -c, --client              | _Robot Client/Replay mode._, the LSR application is launched by the user as a standalone application. |
| --script=PATH             | _PATH is the script file to be replayed._, a script file has a **.tlsp** extension. |
| --suite=PATH              | _PATH is the session file to be replayed. a session as an * .slsp extension_ |
| --so, --soptions=VALUE    | _Server options_, here Server specific options can be specified as argument.s |
| -e, --stoperror           | _Stop a replay at the first error_, this option tells LSR to stop replaying at the first difference encountered. |
| --init=PATH               | _PATH is the json file for a LSP "initialize" request_, with this option one can specify a file containg the LSP JSon "initialize" request to be sent to the server, before replaying. This will override any other "initialize" request present in the script or session file.|
| --config=PATH             | _PATH the json file for a LSP "workspace/didChangeConfiguration" notification._, with this option one can specify a file containing the Json representation of a LSP "workspace/didChangeConfiguration" notification to be sent to thge server, before replaying. This will override any other "workspace/didChangeConfiguration" notification present in the script or session file. |


## Inversion of Control Replay mode
In the LSR Inversion of Control replay mode it is assumed that it is not a user that has launched the LSR application as a standalone process, but it is a server process which as decided to run LSR. Thus in replay mode if the server has redirected LSR standard Input/Output Stream to itself, LSR send LSP message on its standard output Stream, then the server will receive these messages on  its standard Input Stream, and the server responds to LSR using its standard Output Stream.

We use Inversion of Control Replay Mode to create Server Unit tests that are replayed as Visual Studio Unit tests.

The LSR Inversion of Control Replay mode options are the same than those used for the Replay mode, with in addtion the
-ioc option.

| Options                   | Description                                          |
| :------------------------ | :----------------------------------------------------|
| --ioc                     | _Inversion of control._ |

See the following projects for an exemple of usage:
* [TYPECOBOL.LanguageServer](https://github.com/TypeCobolTeam/TypeCobol/tree/master/TypeCobol.LanguageServer)
* [TYPECOBOL.LanguageServer.Test](https://github.com/TypeCobolTeam/TypeCobol/tree/master/TypeCobol.LanguageServer.Test)
