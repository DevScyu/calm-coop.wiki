The project is SDK-style and targets .NET Framework 4.7.2, so it builds with the plain .NET SDK. You don't need Visual Studio.

1. Clone the repo
   ```sh
   git clone https://github.com/DevScyu/calm-coop.git
   ```
2. Point the build at your game folder if it isn't the default Steam path
   ```sh
   dotnet build SRMP/SRMP.csproj -c Release -p:GameDir="D:\Games\Slime Rancher"
   ```
3. Compile against an **unmodified** `UnityEngine.CoreModule.dll`, because the Standalone install replaces that file in the game. Copy the `Managed` folder from a clean install and pass it with `-p:PristineManaged="<that folder>"`.

The output is `SRMP.dll`; put it in the game's `Mods` folder.

## Testing with two game instances

Debug builds include a test harness (`SRMP/Debug/AutoTest.cs`) that lets one PC run a host and a guest. Command-line options:

| Option | Effect |
|---|---|
| `-srmp-user NAME` | Username for this run (not saved) |
| `-srmp-uuid GUID` | Player ID for this run (not saved), to test several guests |
| `-srmp-host PORT\|auto` / `-srmp-save GAME` | Load a save from the main menu and host it (`auto` picks the first free port from 16500) |
| `-srmp-join IP[:PORT]` | Join from the main menu (without a port, find the host on 16500–16509) |
| `-srmp-cmdfile PATH` | Poll a file for test commands (`spawn`, `feed`, `upgrade`, `drones`, `count`, `vac`, `vacset`, `join`, `upnp`, `pause`, `ui`, `nav`, `submit`, `cancel`, `press`, `confirm`, `menu`, `quit` and more) |
| `-srmp-lag MS` / `-srmp-loss FRACTION` | Simulate an internet link |

Results are written to the game log with the prefix `[AUTOTEST]`.

## Built with

* C# on .NET Framework 4.7.2
* [Harmony](https://github.com/pardeike/Harmony) for runtime patching
* [Lidgren.Network](https://github.com/lidgren/lidgren-network-gen3) for UDP networking
