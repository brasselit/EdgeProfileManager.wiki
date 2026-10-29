A menu entry defines how a profile appears in your tray menu and Jump List. It never changes Edge itself. Edit it in the **Menu entry** section of the [[Menu Board]] detail pane; changes are saved immediately.

| Field | Meaning |
|---|---|
| **Group** | The group (column) the profile belongs to; “Main menu” shows it without a group |
| **Label** | Name shown in the menu. Without an own label, the Edge profile name is shown in grey. Type a different name to set a label; clear the field to go back to the Edge name. |
| **Desktop** | Virtual desktop for this profile: pick a desktop from the list or type its number or name; **— no desktop** removes the assignment. See [[Virtual Desktops]]. |
| **If window is open** | What happens when the profile already has a window: **Default**, **Switch to desktop**, **Bring here**, **Move to assigned desktop**. The tooltip shows what “Default” currently means. |
| **In Jump List** | Uncheck to hide the profile from the Jump List (it stays in the tray menu) |
| **Remove from menu** | Removes the entry; the profile moves to **Unassigned** |

For a profile that is not in the menu, this section offers **Add to …** with a group selection instead.

## Labels and renamed profiles

Menu entries refer to a profile by its channel and folder, for example `Stable/Profile 3`, not by its name. Renaming a profile in Edge therefore keeps the entry; profiles without an own label simply show the new name.

## Same settings in `config.json`

All fields are stored in `config.json` and can also be edited there (see [[Configuration]]):

```jsonc
{ "profile": "Stable/Profile 3", "label": "Customer A", "desktop": 2, "desktopMode": "moveToAssigned", "jumpList": false }
```
