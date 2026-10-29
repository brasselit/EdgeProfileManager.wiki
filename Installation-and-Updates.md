## Requirements

- Windows 10 or 11 (64-bit)
- Microsoft Edge in at least one channel (Stable, Beta, Dev or Canary)
- .NET 10 Desktop Runtime – the setup installs it if it is missing

## Installing

1. Download `EdgeProfileManager-win-Setup.exe` from the [latest release](https://github.com/brasselit/EdgeProfileManager/releases/latest).
2. Run it. The tool is installed for the current user to `%LOCALAPPDATA%\EdgeProfileManager`; no administrator rights are needed.
3. After installation the tool starts in the tray and shows a short notification.

The setup is not code-signed yet. Windows SmartScreen may therefore show “Windows protected your PC”. Click **More info › Run anyway**.

### Recommended next steps

- **Pin it:** tray menu › **Settings › Pin to taskbar…** (or **Pin to Start…**). See [[Tray Menu and Taskbar]].
- **Start with Windows:** tray menu › **Settings › Start with Windows**.

### Portable use

The release also contains `EdgeProfileManager-win-Portable.zip`. Extract it anywhere and start `EdgeProfileManager.exe`. The .NET 10 Desktop Runtime must be installed for this. For everyday use the setup is recommended.

## Updates

The installed version checks the GitHub releases **at start and once a day**. When a new version is available, a notification appears; click it to install the update. The tool then restarts in the tray.

In the tray menu under **Settings**:

- **Check for updates…** checks right away.
- **Check for updates automatically** turns the automatic check on or off (`checkForUpdates` in [[Configuration]]).
- The version line shows the installed version.

What changed in each version is listed in the [changelog](https://github.com/brasselit/EdgeProfileManager/blob/main/CHANGELOG.md) and in the [release notes](https://github.com/brasselit/EdgeProfileManager/releases).

## Uninstalling

Uninstall **Edge Profile Manager** via Windows **Settings › Apps › Installed apps**. This also removes the Start menu shortcut and the autostart entry.

Your configuration stays in `%APPDATA%\EdgeProfileManager` and is used again if you reinstall. Delete this folder if you do not need it anymore. Your Edge profiles are never touched by uninstalling.
