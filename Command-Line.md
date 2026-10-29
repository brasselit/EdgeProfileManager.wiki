`EdgeProfileManager.exe` accepts a few arguments, for example for your own shortcuts, hotkey tools or scripts. The installed exe is located at `%LOCALAPPDATA%\EdgeProfileManager\current\EdgeProfileManager.exe`.

| Call | Effect |
|---|---|
| *(no arguments)* | Shows the profile menu at the mouse pointer; starts the tool in the tray if needed |
| `--background` | Starts in the tray only (used for autostart) |
| `--manage` | Opens the [[Menu Board]] |
| `--open "Stable/Profile 1"` | Activates the profile's window or starts the profile (used by the Jump List) |
| `--open "Stable/Profile 1" --new-window` | Always opens a new window of the profile |
| `--dump-windows` | Lists all Edge windows with detected profile, desktop state and AUMID, plus all profile references |
| `--reload` | Reloads `config.json` |
| `--exit` | Closes the running tray instance |

Only one instance runs at a time. If the tool is already running, the command is passed to the running instance.

Profile references have the form `Channel/Folder`; see [[Configuration#finding-profile-references]].

## Examples

A desktop shortcut that opens customer A directly:

```
Target: "%LOCALAPPDATA%\EdgeProfileManager\current\EdgeProfileManager.exe" --open "Stable/Profile 3"
```

PowerShell:

```powershell
& "$env:LOCALAPPDATA\EdgeProfileManager\current\EdgeProfileManager.exe" --open "Dev/Default" --new-window
```
