## Tray menu

Click the tray icon (left or right mouse button) to open the profile menu. It lists your Edge profiles in the groups you arranged on the [[Menu Board]]; on first start there is one group per Edge channel.

- Profiles with an open window are shown in **bold**.
- **Click** a profile: if it has a window, that window is brought to the front (switching virtual desktops if needed); otherwise the profile is started.
- **Click again** while a window of that profile is already active: switches to its next window.
- **Shift+click** always opens a new window.
- Hover over a profile to see its channel, folder, account and assigned desktop.
- Profiles that are not part of your menu appear under **Unassigned** (can be turned off in the menu board settings).

Below the profiles:

| Item | Purpose |
|---|---|
| **Manage profiles and menu…** | Opens the [[Menu Board]] |
| **Settings** | Configuration, autostart, pinning, diagnostics and updates (see below) |
| **Exit** | Closes the tool |

### Settings submenu

| Item | Purpose |
|---|---|
| Edit configuration | Opens `config.json` in your editor (see [[Configuration]]) |
| Open configuration folder | Opens `%APPDATA%\EdgeProfileManager` |
| Reload | Reloads `config.json` (normally not needed – changes are picked up automatically) |
| Start with Windows | Starts the tool in the tray when you sign in |
| Pin to Start… / Pin to taskbar… | Helps you pin the tool (see below) |
| Window diagnostics | Lists all Edge windows and their detected profile (see [[Troubleshooting]]) |
| Open log | Opens the log file |
| Virtual desktops | Shows whether desktop assignment is available (see [[Virtual Desktops]]) |
| Check for updates… / automatically / Version | See [[Installation and Updates]] |

## Taskbar and Start menu

Windows does not allow programs to pin themselves. **Pin to taskbar…** and **Pin to Start…** therefore open Explorer with the “Edge Profile Manager” shortcut selected and show which command to choose:

- **Start:** right-click › **Pin to Start**
- **Taskbar:** right-click › **Show more options** › **Pin to taskbar**

The pinned button then works like this:

- **Left-click:** shows the profile menu at the mouse pointer.
- **Right-click:** shows the **Jump List** with your profiles. Click an entry to open the profile.

## Jump List

The Jump List follows your menu: each group becomes a category, nested groups appear as “Group › Subgroup”. Windows limits Jump Lists:

- With the default style **categories**, Windows shows only about 10 entries per category, and only if **Settings › Personalization › Start › Show recently opened items in Start, Jump Lists, and File Explorer** is turned on.
- The style **tasks** shows all profiles ungrouped in the “Tasks” section and is not affected by these limits.

Change the style in the menu board settings (gear button) or with `jumpListStyle` in [[Configuration]]. Individual profiles can be hidden from the Jump List in their [[Menu Entries]].
