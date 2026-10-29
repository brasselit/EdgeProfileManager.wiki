These actions change the Edge profile itself. You find them in the **Edge profile** section of the [[Menu Board]] detail pane and in its header.

> **Edge must be closed.** Most actions edit Edge's files (`Preferences`, `Local State`). If the affected channel is running, the tool asks whether it may close it. It first closes the windows normally and then ends any remaining Edge processes. Unsaved input in Edge may be lost.

## Overview

| Action | Where | What it does |
|---|---|---|
| Rename | ✎ next to the name | Changes the profile name in Edge |
| Avatar | ✎ on the avatar | Sets a PNG image as profile picture |
| Color | ✎ next to the color | Sets the profile's color theme |
| Transfer | ⇄ next to the channel | Copies or moves the profile to another channel |
| Open / New window | buttons | Starts the profile or switches to its window |
| Profile folder | 📂 next to the folder | Opens the profile folder in Explorer |
| Backup | button | Backs up this profile as ZIP |
| Delete | button | Deletes the profile from Edge |
| New profile | header | Creates a new Edge profile |
| Restore | header | Restores a backup |

## Color

Sets the color of the profile like **Settings › Appearance › Color** in Edge: the browser's color theme, the avatar color and the profile highlight color. Choose one of the palette colors or **Custom color…**.

**No color** removes the color theme and returns to Edge's default theme. A theme installed from the Edge add-ons store is kept.

## New profile

Asks for channel, profile name, email and an optional PNG avatar. The email is stored as account hint in the profile; sign in to Edge with that account afterwards to turn on sync.

## Transfer to another channel

Copies or moves a profile to another Edge channel, for example from Beta to Stable. Choose the target channel and the action:

- **Copy:** the source stays. You choose whether to create a new profile in the target channel or to replace an existing one.
- **Verified move:** copies the whole profile, checks every file with SHA256 and deletes the source only if everything matches. Menu entries are switched to the new profile automatically. A move always transfers the complete, closed profile.

Options in the dialog:

- **Local data only:** transfers only website data (Local Storage, IndexedDB etc.) instead of the whole profile – useful to merge data into an existing profile.
- **Include caches:** also copies cache folders (larger, usually not needed).
- **Allow running source:** copies while Edge is open; the copy may be inconsistent.

After a transfer you may need to sign in to Edge again in the new profile; saved passwords and cookies are encrypted per channel and come back via sync.

## Backup and restore

**Backup** saves profiles as ZIP files named `Edge_<channel>_<name>_<date>.zip`, including a `meta.json` with the profile information. The header button can back up all channels, the channel of the selected profile or only the selected profile; the profile button backs up only this profile. The backup folder is remembered (`backupPath` in [[Configuration]]).

**Restore** asks for the ZIP file and the target channel, then whether to create a new profile or replace an existing one.

The options **Local data only**, **Include caches** and **Allow running source** work as described for the transfer.

> Saved passwords and cookies are encrypted by Windows (DPAPI) and can only be read by the same Windows user on the same PC. Use Edge sync to bring them to another PC.

## Delete

Deletes the profile folder and removes the profile from Edge after a confirmation. This cannot be undone – make a backup first if in doubt. Menu entries pointing to the profile show “(not found)” until you remove them.
