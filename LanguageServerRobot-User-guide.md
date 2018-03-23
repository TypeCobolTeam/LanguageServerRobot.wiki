# LanguageServerRobot Application

The LanguageServerRobot is a Windows console application, which can be launched using the following options.

**USAGE**
* TypeCobol.LanguageServerRobot [OPTIONS]

**OPTIONS DESCRIPTION:**

| Options                   | Description                                          | Détails |
| ------------------------- | :----------------------------------------------------| :------ |
| -l, --loglevel=VALUE      | _Logging level (1=Lifecycle, 2=Message, 3=Protocol)._| |
| -v, --version             | _Show version_ | |
| -h, --help                | _Show help_ | |
| --lf, --logfile=PATH      | _PATH the target log file_ | |
| -p, --prompt              | _Prompt to start a replay_ | |
| -r, --robot               | _Robot Client/Server mode._ | This is the option for the recording mode, the client which lauches an LSR process, can redirect LSR standard Input/Ouput streams. |
| -c, --client              | _Robot Client/Replay mode._ | |
| --ioc                     | _Inversion of control._ | |
| --script=PATH             | _PATH is the script file to be replayed._ | |
| --suite=PATH              | _PATH is the session file to be replayed._ | |
| -s, --server=PATH         | _PATH is the server path_ | |
| --so, --soptions=VALUE    | _Server options_ | |
| -d, --dir=PATH            | _PATH is the Scripts repository directory_ | |
| -m, --monitoring          | _Show the monitoring Window_ | |
| -e, --stoperror           | _Stop a replay at the first error_ | |
| --init=PATH               | _PATH is the json file for a LSP "initialize" request | |
| --config=PATH             | _PATH the json file for a LSP "workspace/didChangeConfiguration" notification._ | |
