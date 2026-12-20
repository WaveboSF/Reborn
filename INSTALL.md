# Installing Reborn 0.49.1

Download the setup (or the portable archive) for your system from the
[0.49.1 release](https://github.com/WaveboSF/Reborn/releases/tag/v0.49.1), together with its `.sha256`
file. The setup installs the app and the CLAP and VST3 plugin together. Reborn works offline
and needs no account.

## Requirements

This is a time-limited demo that works until 31 May 2027; see the [README](README.md#a-time-limited-demo).

| Requirement | Linux | Windows | macOS |
|---|---|---|---|
| System | x86-64 | Windows 11, x64 | macOS 14 or newer, a Mac with an ARM processor |
| Libraries | SDL2 and ALSA (on Debian and Ubuntu `libsdl2-2.0-0` and `libasound2t64`, on releases before Ubuntu 24.04 and Debian 13 `libasound2`; most desktops already have them) | none (the runtime is built in, no extra runtime library needed) | none |
| Graphics | OpenGL | OpenGL | OpenGL |
| MIDI input (app) | yes, through ALSA | **not yet** | yes, through CoreMIDI |
| Plugin window | X11, as Linux DAWs embed plugin windows | yes | yes |
| Plugin formats | CLAP, VST3 | CLAP, VST3 | CLAP, VST3 |

The plugin gets its notes and MIDI from the DAW, so it plays from a MIDI keyboard on every system,
Windows included.

## Checking a download

Each file has a `.sha256` file beside it (`SHA256SUMS` lists all of them). Check the download before you open it.

- **Linux:** `sha256sum -c Reborn-0.49.1-Setup-amd64.run.sha256`
- **Windows** (PowerShell): `Get-FileHash .\Reborn-0.49.1-Setup-x64.exe -Algorithm SHA256`, and compare with the number in the `.sha256` file.
- **macOS:** `shasum -a 256 -c Reborn-0.49.1-macOS-arm64.pkg.sha256`

## Linux

- **Setup (`Reborn-0.49.1-Setup-amd64.run`).** Double-click it. If downloading removed its executable permission, enable
  **Allow executing as a program** in the file's properties first, or run `chmod +x Reborn-0.49.1-Setup-amd64.run`.
  It asks for the installation folder (initially `~/.local/opt/Reborn`) and whether to put an icon on the desktop, in its
  own window (KDialog or Zenity) or, without a desktop, in the terminal. It installs for your account only, no root:
  the program, the command `~/.local/bin/reborn`, the menu entry (Audio and Music) and the plugins in `~/.clap/Reborn.clap`
  and `~/.vst3/Reborn.vst3`. Running a newer setup replaces the installed version in place.
  - `./Reborn-0.49.1-Setup-amd64.run --install-to FOLDER` installs without questions (add `--desktop-icon` for a desktop icon),
    `--status` shows what is installed.
  - **Remove it** with **Remove Reborn** in the menu entry's right-click list, or `~/.local/opt/Reborn/remove-reborn.sh`, or
    `./Reborn-0.49.1-Setup-amd64.run --remove`. Only the files the setup installed go; your settings, sounds, sessions and
    recordings stay.
- **Debian package (`Reborn-0.49.1-amd64.deb`).**

  ```sh
  sudo apt install ./Reborn-0.49.1-amd64.deb
  ```

  It installs into `/usr/lib/reborn` (command `/usr/bin/reborn`), the plugins into `/usr/lib/clap` and `/usr/lib/vst3`, and a
  menu entry. It pulls in SDL2, ALSA and the C library if they are missing. Remove it with `sudo apt remove reborn`.
- **Portable (`Reborn-0.49.1-linux-x64.tar.gz`).** Unpack it anywhere and run `./reborn`. The plugins are in its `plugins` folder;
  copy `Reborn.clap` to `~/.clap/` and `Reborn.vst3` to `~/.vst3/` to use them. Delete the folder to remove it.

The program needs a recent system: glibc 2.43 (Ubuntu 26.04 or newer), SDL2 and ALSA.

Reborn keeps your sounds and patterns in `~/.local/share/reborn/`, its settings in `~/.config/reborn/`
and your last session in `~/.local/state/reborn/` (or the folders your `XDG_*` variables name).

## Windows 11

- **Setup (`Reborn-0.49.1-Setup-x64.exe`).** The downloads are not signed, so Windows may show a SmartScreen warning; check the
  download, then choose **More info > Run anyway**. The wizard shows the licence and, on an administrator account, asks
  whether to install **for all users** (`C:\Program Files\Reborn`, plugins in `C:\Program Files\Common Files\CLAP` and
  `...\VST3`) or **only for you** (the default: `%LOCALAPPDATA%\Programs\Reborn`, plugins in
  `%LOCALAPPDATA%\Programs\Common\CLAP` and `...\VST3`). A standard account installs for itself and needs no administrator.
  You can change the folder with **Browse**, choose a desktop icon, and start Reborn at the end. It adds a start-menu entry.
  - Silent: `Reborn-0.49.1-Setup-x64.exe /S /CurrentUser` or `/S /AllUsers`, with `/DesktopIcon` and `/D=C:\Folder` (last) as options.
  - **Remove it** in **Settings > Apps > Installed apps > Reborn > Uninstall**. Only its own files go; your settings, sounds and
    sessions stay.
- **Portable (`Reborn-0.49.1-portable-windows-x64.zip`).** Extract it and run `reborn.exe`; nothing is installed. The `plugins`
  folder holds `Reborn.clap` and the `Reborn.vst3` folder; copy them to the plugin folders above. Delete the folder to remove it.

The app has no MIDI input on Windows yet: play it with the computer keyboard or the mouse.

## macOS

- **Installer (`Reborn-0.49.1-macOS-arm64.pkg`).** Reborn is signed ad hoc, not by an identified developer: Control-click the
  file and choose **Open**, then confirm (or use **Open Anyway** in **System Settings > Privacy & Security**, see Apple's
  [instructions for opening an app from an unidentified developer](https://support.apple.com/guide/mac-help/mh40616/mac)).
  The installer shows a welcome page and the licence, asks for your password, and installs Reborn.app into **Applications**
  and the plugins into `/Library/Audio/Plug-Ins/CLAP` and `/Library/Audio/Plug-Ins/VST3`. **Customize** leaves parts out.
- **Archive (`Reborn-0.49.1-macOS-arm64.zip`).** Drag Reborn.app into Applications and copy the plugins as the INSTALL.txt inside
  says. The first time, right-click the app and choose **Open**.
- **Remove it:** drag Reborn.app to the Bin and delete `Reborn.clap` and `Reborn.vst3` from the plugin folders.

## The CLAP and VST3 plugin

The setups install the plugin for you: **`Reborn.clap`** and **`Reborn.vst3`** are one plugin in the two formats. By hand
(portable archives), copy them into the folders your DAW scans, then let the DAW rescan its plugins.

| System | CLAP | VST3 |
|---|---|---|
| Linux | `~/.clap/` (setup, per user) or `/usr/lib/clap/` (.deb) | `~/.vst3/` (setup) or `/usr/lib/vst3/` (.deb) |
| macOS | `/Library/Audio/Plug-Ins/CLAP/` (installer) or `~/Library/Audio/Plug-Ins/CLAP/` | `/Library/Audio/Plug-Ins/VST3/` or `~/Library/Audio/Plug-Ins/VST3/` |
| Windows | `C:\Program Files\Common Files\CLAP\` (all users) or `%LOCALAPPDATA%\Programs\Common\CLAP\` (only you) | `...\Common Files\VST3\` or `%LOCALAPPDATA%\Programs\Common\VST3\` |

- **Linux and macOS:** copy the whole `Reborn.vst3` folder or bundle; create the plugin folders if they do not exist yet.
- **Windows:** the folders under `C:\Program Files\Common Files\` need administrator rights to write to. Copy the whole `Reborn.vst3` folder.
- **macOS:** the plugin bundles are signed ad hoc as well.

In the DAW, Reborn appears as an instrument. Its window can be resized freely. The **Sound** parameter loads a
factory sound, and the sound you edit is saved with the project.

## First start

The window opens with the whole front. Play the keys `A S D F G H J K L Ö Ä` and `W E T Z U O P Ü`; `Y` and `X`
change the octave and the arrow keys step through the sounds. `Space` starts and pauses the step sequencer,
`Shift+Space` stops it. See [Playing](README.md#playing) for the rest.

On a small screen the front scrolls; `Ctrl+F` switches full screen on and off, and `Esc` leaves it.
