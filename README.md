# InsaneFamilyPatcher

A simple utility to install and remove InsaneFamily patches for Steam.

## Requirements

Before using the application, make sure you have the following DLL files:

- `InsaneFamily.dll`
- `xinput1_4.dll`

Place both files in the same directory as `InsaneFamilyPatcher.exe`.

## Features

InsaneFamilyPatcher provides two main options:

### 1. Launch IFP

Installs the InsaneFamily patch and launches Steam.

The application will:

1. Close Steam if it is currently running.
2. Create a `Backup` folder inside the application's directory, if it doesn't already exist.
3. Check whether `Backup/xinput1_4.dll` already exists (from Luatools or something else?).
4. If no backup exists, copy the original `xinput1_4.dll` from the Steam installation folder into the `Backup` folder.
5. If a backup already exists, **keep it unchanged** to prevent overwriting the original DLL with a patched version.
6. Copy `InsaneFamily.dll` into the Steam installation folder.
7. Copy the provided `xinput1_4.dll` into the Steam installation folder, replacing the existing file if necessary.
8. Launch Steam.

### 2. Remove IFP

Removes the InsaneFamily patch and restores the original Luatools DLL if it exists.

The application will:

1. Close Steam if it is currently running.
2. Delete `InsaneFamily.dll` from the Steam installation folder.
3. Delete the patched `xinput1_4.dll`.
4. Restore the original `xinput1_4.dll` from the `Backup` folder, if a backup exists.

## Steam Installation Path

The default Steam installation directory is:

```text
C:\Program Files (x86)\Steam\
```

If Steam is installed elsewhere, you can manually change its installation path using the application.

The application also checks whether `steam.exe` exists in the selected directory to verify that it is a valid Steam installation.

## Important Notes

- Run the application with administrator privileges if required.
- Make sure both DLL files are present before selecting **Launch IFP**.
- Keep the `Backup` folder safe. It contains the original Luatools DLL needed to restore your installation.
- **Never overwrite an existing backup with a patched DLL.** The application preserves the first backup to ensure the original file can be restored.


This application aims to make installing and removing the InsaneFamily patch easier and more convenient.

- Do not delete the backup before removing IFP if you want to restore the luatools DLL.

## Credits & Special Thanks

First and foremost, a big thank you to **Insane** for the work, contributions, and inspiration behind this project.

