## Where to look first

- **Log:** tray menu › **Settings › Open log**, or **Log** in the [[Menu Board]]. File: `%LOCALAPPDATA%\EdgeProfileManager\log.txt`.
- **Window diagnostics:** tray menu › **Settings › Window diagnostics** lists all Edge windows with the profile the tool detected for them.

When reporting a bug, please include the version (tray menu › **Settings**) and the relevant log lines – remove private data such as profile names or email addresses.

## Frequent questions

### “Edge … is still running” – why must Edge be closed?

Renaming, colors, avatars, transfers, restores and deleting change Edge's own files. Edge overwrites them while it is running, so the tool offers to close the affected channel first. Backup and copy can run with an open Edge if you check **Allow running source**, but the copy may be inconsistent.

### A click opens a new window instead of switching to the existing one

The tool recognizes windows by Edge's taskbar identity (AppUserModelID) and, as fallback, by the window title. Check **Window diagnostics**: if the window shows `?` instead of a profile folder, the profile could not be detected. Please report this with the diagnostics output.

### Windows are not moved to their desktop

Check tray menu › **Settings**: if it says “Virtual desktops: not available”, VirtualDesktopAccessor does not work with your Windows version; see [[Virtual Desktops]]. Also check that the desktop number or name in the menu entry exists.

### The Jump List shows only some profiles or none

Windows limits Jump Lists with the style **categories**; see [[Tray Menu and Taskbar#jump-list]]. Switch to **tasks** or turn on “Show recently opened items in Start, Jump Lists, and File Explorer” in Windows settings.

### The pinned taskbar button opens a second button or has no Jump List

Unpin the button and pin it again via tray menu › **Settings › Pin to taskbar…**. This can happen after updating from an old development build.

### A menu entry shows “(not found)”

The profile was deleted, moved or its channel is not installed anymore. Remove the entry in the [[Menu Board]] or correct the reference in `config.json`.

### My changes in config.json are ignored

The file probably contains an error; a notification shows the problem and the last valid configuration stays active. Fix the file and save it again.

### Windows SmartScreen blocks the setup

The setup is not code-signed yet. Click **More info › Run anyway**.

## Still stuck?

Open an [issue](https://github.com/brasselit/EdgeProfileManager/issues/new/choose) or ask in [Discussions](https://github.com/brasselit/EdgeProfileManager/discussions).
