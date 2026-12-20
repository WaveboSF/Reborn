# Reborn 0.49.1 release notes

What is new since the 0.44 demo. The demo held the app only; this release also carries the CLAP and VST3 plugin
for Linux, macOS and Windows 11.

## A time-limited demo

This 0.49.1 is the only version of Reborn published here as a binary. It is a demo: **everything works until 31 May 2027**.
After that day Reborn still starts and plays: the keyboard, the pitch and mod wheels, every knob and fader, and RECORD keep working, so you can still record your pieces.
Locked are the arpeggiator, the step sequencer (with the drum steps), choosing and storing sounds, and re-patching cables.
DAW projects keep loading and saving unchanged. The window title says "Demo until 31.05.2027", and "Demo ended" after the date.

## Requirements

- **Linux:** x86-64, glibc 2.43 (Ubuntu 26.04 or newer), SDL2 and ALSA.
- **Windows:** Windows 11, x64. The app has no MIDI input yet.
- **macOS:** macOS 14 or newer, a Mac with an ARM processor.
- **The downloads are not signed.** On Windows, SmartScreen may warn: choose **More info > Run anyway** after checking the download.
  On macOS, Control-click the installer or the app and choose **Open**, or use **Open Anyway** in System Settings > Privacy & Security.
  [INSTALL.md](../INSTALL.md) has the steps and the checksums.

## 0.49: About, manual, RECORD

- **An About window** with the author and the licence in short, the acknowledgements, the third-party components with
  their licences (a click on a row opens the full text) and your system's configuration, with a COPY button.
- **The manual inside the program.** 29 chapters with pictures, an index and a search. Open it with the **Intro** plate
  in the About window, or with **F1** in the app.
- **RECORD**, in the app and in the plugin: records what you play to a 24-bit WAV file at 44.1, 48, 88.2 or 96 kHz,
  into a "Reborn Recordings" folder in your music folder.
- **Eight more classic drum grooves** in bank D: Waltz, Tango, Samba, Rumba, Swing, Shuffle, Slow Rock and Polka.
- **A hint on the status line** when a knob is held silent by another (for example the delay or reverb MIX at 0).
- A new name plate on the front.
- Setups for all three systems: a .run and a .deb for Linux, a setup and a portable archive for Windows, a .pkg and an archive for macOS.

## 0.48: the chord survives a loop

- A jump in the song or a loop wrap in the DAW **keeps the arpeggiator's latched or held chord**. Before, the first
  loop wrap cleared it. A real stop of the DAW still clears it.

## 0.47: the DAW is the clock

- The plugin **follows the DAW's tempo, play/stop and song position**. The arpeggiator sits on the DAW's grid,
  from any start position, also inside a loop; its free rate follows the DAW's tempo.
- 0.47.1: a value the DAW sends while the sound is being changed can no longer land on the wrong sound.

## 0.46: automation

- **The DAW can automate all 110 controls of the rack**: knobs, faders and switches, the drum voices included.
  Each control keeps a permanent id, so automation stays attached to it in later versions.
- A knob you turn in the plugin window is **recorded as automation**, and automated values move the knobs in the window.
- Values read in the DAW as they do on the front (for example a time in ms, a frequency in Hz).

## 0.45: the plugin on macOS and Windows

- The plugin, with its window, now also runs on **macOS (a Mac with an ARM processor, macOS 14 or newer)** and **Windows 11**.
- **The plugin window can be resized freely**, from half to four times the front's design size; the front follows,
  and scrolls when it gets very small.

## Unchanged

The app plays as in 0.44, with the additions above: the DAW keyboard layout with the letters on the piano, MIDI input on Linux and macOS
(not yet on Windows), and the same sounds and patterns.

## Known limits

- **Not yet tested with real instruments and DAWs:** MIDI input and the CLAP/VST3 plugin have been checked only with
  automated tests and the official plugin validators, never with real MIDI instruments or in real DAWs. Keep backups
  of your projects.
- In the plugin: no stored sounds of your own, no STORE or UNDO, no step-sequencer patterns, and no computer-keyboard
  notes (the DAW owns the keyboard).
- On Linux the plugin window is an X11 window.
- The app has no MIDI input on Windows yet.
