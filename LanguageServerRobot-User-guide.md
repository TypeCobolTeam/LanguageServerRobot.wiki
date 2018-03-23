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

## Recoring mode
The LSR recording mode is specified using the following options:

| Options                   | Description                                          |
| :------------------------ | :----------------------------------------------------|
| -r, --robot               | A Client launching a LSR process can redirect LSR standard Input/Output Stream, that is, it can send Json RPC LSP Messages using its output Stream and receive Json RPC LSP messages from the server using its Input Stream. |
| -s, --server=PATH         | _PATH is the server path_, it is the full path name to the server location, the server must be an Operating System executable process. LSR will redirect the server's standard Input/Output Stream to itself.|
| -d, --dir=PATH            | _PATH is the Scripts repository directory_, it is the directory where all sessions files and scripts document files will be stored. The default value for this option is: _C:\Users\\**<user_name>**\\AppData\Roaming\LanguageServerRobot\Repository_. Here **<user_name>** is your user name on your machine|
| --so, --soptions=VALUE    | _Server options_, here Server specific options can be specified as argument.s |
| -m, --monitoring          | _Show the monitoring Window_, The Language Server Robot Monitoring (LSRM) application will be launched and shown.|


