The menu board is where you arrange your tray menu and manage your profiles. Open it with tray menu › **Manage profiles and menu…** or `EdgeProfileManager.exe --manage`.

Every change is saved to `config.json` immediately; tray menu and Jump List follow right away. There is no “Save” button.

## Columns and cards

- **Columns** are the groups of your tray menu, from left to right in menu order.
  - **Main menu** (first column): profiles shown directly in the tray menu, without a group.
  - **Unassigned** (last column): Edge profiles that are not part of your menu.
- **Cards** are profiles. A card shows the profile color, avatar, name, channel and tags:
  - the assigned virtual desktop
  - **● running** when the profile has an open window
  - **no Jump List** when the profile is hidden from the Jump List
- Subgroups appear inside their group's column under a “› Subgroup” header; separators appear as lines.

**Double-click** a card to open the profile. **Click** a card to show its details on the right (see below).

## Drag and drop

| Drag a card … | Result |
|---|---|
| into another column | moves the profile to that group |
| onto another card | places it before that card |
| onto **Unassigned** | removes it from the menu (the Edge profile stays) |
| from **Unassigned** into a column | adds it to the menu |

## Groups

- **+ Group** in the header creates a new group.
- The **⋯** button of a column offers:
  - **Rename …**
  - **Move left** / **Move right**
  - **Add separator** – a line at the end of the group
  - **Add subgroup …**
  - **Delete group …** – its profiles are removed from the menu, the Edge profiles are kept

## Header

| Button | Purpose |
|---|---|
| **+ Group** | New group |
| **+ New profile** | Creates a new Edge profile (see [[Edge Profile Actions]]) |
| **Restore** | Restores a backup |
| **Backup …** | Backs up all channels, the channel of the selected profile, or only the selected profile |
| ⚙ **Settings** | Default window behavior, unassigned profiles, Jump List style |
| ⟳ **Refresh** | Reads the Edge profiles again |

Below the header, the **channel filter** limits the board to one Edge channel.

### Settings (gear)

| Setting | Meaning |
|---|---|
| If a window is already open (default) | What happens when you open a profile that already has a window and its menu entry has no own setting (see [[Virtual Desktops]]) |
| Show unassigned profiles in tray menu | Shows the **Unassigned** group in the tray menu |
| … and in the Jump List | Also lists unassigned profiles in the Jump List |
| Jump List | **Categories per group** or **Tasks** (see [[Tray Menu and Taskbar]]) |

## Detail pane

Clicking a card shows two clearly separated sections on the right:

- **Edge profile** – changes Edge itself: name, avatar, color, channel transfer, open, backup, delete. See [[Edge Profile Actions]].
- **Menu entry** – changes only your menu: group, label, desktop, window behavior, Jump List. See [[Menu Entries]].

The status line at the bottom shows the result of the last action; **Log** opens the full log.
