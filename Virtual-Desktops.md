Each profile can have its own Windows virtual desktop – for example, all customer A work on desktop 2 and private browsing on a desktop called “Private”.

## Assigning a desktop

In the [[Menu Board]], select the card and choose a desktop in **Menu entry › Desktop**. The list shows your current desktops as `number · name`. You can also type:

- a **number** (starting at 1) – the desktop at that position
- a **name** – the desktop with that name, even if its position changes

## What happens when you open a profile

- **New window:** always moved to the assigned desktop, and Windows switches there.
- **Existing window:** depends on **If window is open**:

| Mode | Behavior |
|---|---|
| **Switch to desktop** | Switches to the desktop the window is on |
| **Bring here** | Moves the window to the current desktop |
| **Move to assigned desktop** | Moves the window to the assigned desktop and switches there |
| **Default** | Uses **Move to assigned desktop** if the profile has a desktop, otherwise the default from the menu board settings |

## Requirements and limits

Windows has no public interface to move other programs' windows between desktops. The tool therefore uses [VirtualDesktopAccessor](https://github.com/Ciantic/VirtualDesktopAccessor), which is included in the installation.

- The tray menu shows under **Settings** whether desktop support is available, for example “Virtual desktops: 4 (current 1)”.
- After a major Windows update, VirtualDesktopAccessor may stop working until a newer version of Edge Profile Manager includes an updated version. The tool then shows “Virtual desktops: not available”; everything else keeps working, only windows are no longer moved.
- Desktop numbers refer to the current order of your desktops. Use desktop names if you reorder desktops often.
