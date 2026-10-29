All settings are stored in `%APPDATA%\EdgeProfileManager\config.json`. Most of them can be changed in the [[Menu Board]]; editing the file is optional. Open it via tray menu › **Settings › Edit configuration**.

- The file is created on first start with one group per Edge channel.
- Changes are applied immediately after saving. If the file contains an error, a notification shows it and the last valid configuration stays active.
- Comments (`//`) and trailing commas are allowed.

## Example

```jsonc
{
  "defaultDesktopMode": "switchTo",
  "showUnassigned": true,
  "jumpListUnassigned": false,
  "jumpListStyle": "categories",
  "checkForUpdates": true,
  "backupPath": "%USERPROFILE%\\EdgeProfileBackups",
  "menu": [
    { "group": "Customers", "children": [
      { "profile": "Stable/Profile 3", "label": "Customer A", "desktop": 2 },
      { "group": "Archive", "children": [ { "profile": "Beta/Profile 1", "jumpList": false } ] }
    ]},
    { "separator": true },
    { "profile": "Stable/Default", "desktop": "Private", "desktopMode": "switchTo" }
  ]
}
```

## General settings

| Key | Default | Meaning |
|---|---|---|
| `defaultDesktopMode` | `switchTo` | Behavior for an existing window when a profile has neither `desktop` nor `desktopMode`: `switchTo`, `bringHere` or `moveToAssigned` (see [[Virtual Desktops]]) |
| `showUnassigned` | `true` | Show profiles that are not in `menu` under “Unassigned” in the tray menu |
| `jumpListUnassigned` | `false` | Also list unassigned profiles in the Jump List |
| `jumpListStyle` | `categories` | `categories` (one category per group) or `tasks` (all profiles ungrouped); see [[Tray Menu and Taskbar]] |
| `checkForUpdates` | `true` | Check for new versions at start and once a day |
| `backupPath` | `%USERPROFILE%\EdgeProfileBackups` | Last used backup folder; environment variables are allowed |
| `editor` | *(empty)* | Program for **Edit configuration**; empty = file association, VS Code or Notepad |

## Menu

`menu` is a list of entries. Each entry is one of:

**Group**

| Key | Meaning |
|---|---|
| `group` | Group name |
| `children` | Entries of the group (profiles, subgroups, separators) |

**Profile**

| Key | Meaning |
|---|---|
| `profile` | `Channel/Folder`, e.g. `Stable/Default` or `Beta/Profile 4`. Required. The folder stays the same when a profile is renamed. |
| `label` | Name in the menu; default is the Edge profile name |
| `desktop` | Virtual desktop: number (starting at 1) or name |
| `desktopMode` | `switchTo`, `bringHere` or `moveToAssigned`; default is `moveToAssigned` if `desktop` is set, otherwise `defaultDesktopMode` |
| `jumpList` | `false` hides the profile in the Jump List |

**Separator**

```jsonc
{ "separator": true }
```

## Finding profile references

The menu board shows channel and folder of every profile in the detail pane. Tray menu › **Settings › Window diagnostics** and `EdgeProfileManager.exe --dump-windows` list all references, for example:

```
  Stable/Default       Personal <me@example.com>
  Stable/Profile 3     Customer A
```
