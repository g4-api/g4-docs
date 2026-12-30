# Swing Simulator

The simulator is a Java Swing application with fixed content and the G4 theme. Use it to try the driver without an
application of your own, and to test the driver. It needs Java 8 or later and nothing else.

## Start it

1. Build the Java parts. The JDK must be version 17 or newer.

    ```powershell
    .\scripts\Build-SwingAgent.ps1 -JdkPath 'C:\jdk-25'
    ```

2. Start the jar.

    ```powershell
    java -jar .\artifacts\simulator\swing-simulator.jar
    ```

3. Log on with any user and password. Nothing is stored.

| Option | Effect |
| --- | --- |
| `--screen <name>` | Opens a screen directly, without the logon |
| `--look <name>` | Uses `g4` (the default), `metal`, `nimbus`, `motif` or `system` |
| `--title <text>` | Sets the title of the window |
| `--offscreen` | Opens the window outside the visible screen, for tests |
| `--exit-after <seconds>` | Ends the simulator by itself |

A wrong option ends the simulator with exit code 2 and lists the valid ones.

## Screens

The line at the bottom has the name `status` and shows what the application noticed. A test reads it to check that an
action really arrived. Every screen is reset when you open it again.

| Screen | Content | Traps |
| --- | --- | --- |
| `logon` | User and password | Enter in the password field logs on |
| `start` | A short text | None |
| `form` | One control of every simple kind | A button whose listener fails, and read-only and disabled fields |
| `tables` | A table to sort, filter and edit, and one with 100,000 rows | Sorting moves rows, and a filter hides them |
| `trees` | A plain tree and a lazy one | A folder of the lazy tree loads its files after 600 ms |
| `tabs` | Tabs inside tabs | One tab is disabled, and the name `note` is on two tabs |
| `lists` | A list with a renderer and one with 5,000 entries | The text on the screen is not the value of the list |
| `menus` | A context menu with a submenu | Swing closes the menu when another window comes to the front |
| `frames` | Two internal frames | One lies in front of the other |
| `dialogs` | Modal and modeless dialogs and a file chooser | A modal dialog blocks the window behind it |
| `mouse` | An area that reports clicks, drags and the wheel | None |
| `challenge` | See the list below | Timing, names and interruptions |

The menu bar has a nested menu (**File > Export**), a disabled item (**File > Locked**) and a menu that is filled when
it opens (**Recent**).

The `challenge` screen has these traps:

1. **Delayed** appears after 2 seconds.
2. **Busy** freezes the application for 1.5 seconds.
3. **Post** asks a question on the second press and on every third press after it.
4. Two buttons have the text **Select**.
5. Three fields have neither a name nor a label.
6. **Bottom** lies at the end of a scroll area.

## Run the tests

The tests start the simulator on every Java version. They are opt-in, and `SWING_DRIVER_JDKS` names a folder with one
JDK each in `8-x64`, `8-x86`, `11-x64`, `17-x64`, `21-x64` and `25-x64`. A failure names its Java version.

```powershell
$env:SWING_DRIVER_JDKS = 'C:\jdks'
dotnet test .\tests\Swing.DriverServer.UnitTests --filter TestCategory=SwingLive
```

One test moves the real mouse. It runs only when `SWING_DRIVER_REAL_INPUT` is `true`.
