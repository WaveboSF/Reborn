# Reborn 0.49.1

**Reborn is a free, playable and patchable synthesizer for Linux, macOS and Windows 11, as an app and as a CLAP and VST3 plugin.**
Two oscillators, a filter with two models, two envelopes, two LFOs, an arpeggiator, a drum section with a step sequencer,
delay and reverb, all on one wooden front with knobs, faders and patch cables. Play it with the computer keyboard,
the mouse or a MIDI keyboard, or load it into your DAW.

**New in 0.49** · An **About** window with the licence pages and your system's configuration (with a COPY button), and the **manual inside the program**:
29 chapters with pictures, an index and a search, opened from the Intro plate in the About window or with **F1** in the app.
**RECORD** records what you play to a 24-bit WAV file, 44.1 to 96 kHz, into a "Reborn Recordings" folder in your music folder, in the app and in the plugin.
Eight more classic drum grooves fill bank D (Waltz, Tango, Samba, Rumba, Swing, Shuffle, Slow Rock, Polka), and the status line tells you when a knob is held silent by another (for example MIX at 0).
Since the 0.44 demo, the plugin also runs on macOS and Windows, follows the DAW's tempo and transport, and lets the DAW automate all 110 controls of the rack.

## A time-limited demo

This 0.49.1 is the only version of Reborn published here as a binary. It is a demo: **everything works until 31 May 2027**.
After that day Reborn still starts and plays: the keyboard, the pitch and mod wheels, every knob and fader, and RECORD keep working, so you can still record your pieces.
Locked are the arpeggiator, the step sequencer (with the drum steps), choosing and storing sounds, and re-patching cables.
DAW projects keep loading and saving unchanged. The window title tells you which side of the date you are on.

## Not yet tested with real instruments and DAWs

MIDI input and the CLAP/VST3 plugin have been checked only with automated tests and the official plugin
validators. **They have never been tried with real MIDI instruments or in real DAWs.** Expect rough edges there,
and keep backups of your projects.

**[Download Reborn 0.49.1](https://github.com/WaveboSF/Reborn/releases/tag/v0.49.1)** · [Release notes](docs/RELEASE_NOTES_0.49.1.md) · [Installation and plugin folders](INSTALL.md)

![Reborn's whole front: the drum section at the top, the program, pattern and step sequencer row, the patch field, the sound modules and the keyboard with the pitch and mod wheels](docs/images/reborn-0.49-front.png)

*The front of 0.49, drawn by Reborn's own renderer. The screen at the top left shows the drum step page; the letters on the piano are the computer keys that play it.*

| Platform | Setup | Portable |
|---|---|---|
| Linux x86-64 | [Setup (.run)](https://github.com/WaveboSF/Reborn/releases/download/v0.49.1/Reborn-0.49.1-Setup-amd64.run), per user, no root | [Archive (.tar.gz)](https://github.com/WaveboSF/Reborn/releases/download/v0.49.1/Reborn-0.49.1-linux-x64.tar.gz) |
| Linux, Debian and Ubuntu | [Package (.deb)](https://github.com/WaveboSF/Reborn/releases/download/v0.49.1/Reborn-0.49.1-amd64.deb) | |
| Windows 11, x64 | [Setup (.exe)](https://github.com/WaveboSF/Reborn/releases/download/v0.49.1/Reborn-0.49.1-Setup-x64.exe), for all users or only you | [Archive (.zip)](https://github.com/WaveboSF/Reborn/releases/download/v0.49.1/Reborn-0.49.1-portable-windows-x64.zip) |
| macOS 14 or newer, a Mac with an ARM processor | [Installer (.pkg)](https://github.com/WaveboSF/Reborn/releases/download/v0.49.1/Reborn-0.49.1-macOS-arm64.pkg) | [Archive (.zip)](https://github.com/WaveboSF/Reborn/releases/download/v0.49.1/Reborn-0.49.1-macOS-arm64.zip), drag-install |

Every file has a `.sha256` file beside it; `SHA256SUMS` lists them all. Each setup installs the app **and** the CLAP and VST3 plugin;
the portable archives hold both too. [INSTALL.md](INSTALL.md) says where the plugins go and how to remove Reborn.

Read [installation and requirements](INSTALL.md) before downloading. Reborn works offline and needs no account.
The interface is in English.

> **Windows: the app has no MIDI input yet.** Play it with the computer keyboard or the mouse.
> The plugin is not affected: in a DAW it receives its notes from the DAW on every system.

## Playing

The computer keyboard follows the usual DAW layout (two rows of letters as a piano keyboard), on a German keyboard.
Every key that plays shows its letter on the piano.

| Keys | What they do |
|---|---|
| `A S D F G H J K L Ö Ä` | the white keys, C to F |
| `W E T Z U O P Ü` | the black keys, above them |
| `Y` / `X` | octave down / up |
| `Page Down` / `Page Up` | octave down / up as well |
| `Tab` | HOLD |
| `Space` / `Shift+Space` | PLAY or PAUSE / STOP |
| Arrow keys | step through the sounds |
| `Ctrl+F` | full screen on and off (`Esc` leaves it) |

- **The mouse** plays the on-screen piano and the PITCH and MOD wheels. Drag a knob, or turn it with the
  mouse wheel (Shift for fine steps); a double-click sets it back to its default.
- **The digital displays** take numbers: click SOUND, STEPS or the tempo and type the value.
- **MIDI keyboards** work on Linux and macOS, also when plugged in later: notes with velocity, pitch bend,
  the mod wheel (CC 1) and the sustain pedal (CC 64, the same as HOLD).

## Features

- **Two oscillators.** SAW, SQR, TRI and SIN, the wavetables SIN-SAW, SIN-SQR, FORMANT and PULSE, and **DRAW**
  for a wave of your own. Octave, frequency, fine tune, drift and sync; a sub oscillator and white or pink noise.
- **ENGINE, a fourth sound source** with three models: four-operator **FM**, a plucked **STRING** and **GRAINS**,
  a granular cloud.
- **Filter.** Cutoff, resonance, drive and keyboard tracking, with two models, CLASSIC and LADDER.
- **Envelopes and modulation.** A full ADSR for the filter and one for the amplifier; two LFOs with several shapes,
  free-running or restarted by each key.
- **Voices.** MONO, POLY with up to eight voices, or UNI(SON) with detune; glide.
- **Arpeggiator.** Rate from 1/4 to 1/32 with triplets; UP, DOWN, UP-DN, DN-UP, RANDOM, PLAYED and STEP orders;
  octaves, gate, accent and slide; LATCH and HOLD.
- **Drums and step sequencer.** Eight drum voices (kick, snare, two toms, rim, clap, hat and cymbal) with mute and
  solo; a 16-step sequencer with accent and slide, tempo and shuffle; 32 pattern slots, among them sixteen classic
  grooves from rock and house to bossa nova and reggae.
- **Effects.** Delay and reverb; the VCA adds a tremolo to each voice.
- **Patch cables.** The sockets of the patch field connect the modules in other ways; cables can be plugged and moved
  while you play.
- **Sounds.** 1,000 program places, every one with a factory sound: curated sets for the oscillators and the wavetables,
  FM, plucked strings and grains, and generated sounds for the rest. STORE keeps your own sound under any number from 001 to 999,
  UNDO takes the last change back, and Reborn remembers your session.

## The plugin

Reborn is also a **CLAP and VST3 instrument** for Linux, macOS and Windows 11.

- The plugin window shows **the same front** and can be **resized freely**; the front follows.
- **All 110 controls of the rack can be automated** by the DAW, and a knob you turn in the plugin window is recorded
  as automation.
- The plugin **follows the DAW's tempo, play/stop and song position**. The arpeggiator sits on the DAW's grid, from
  any start position, and a loop or a jump in the song **keeps a latched or held chord** (a real stop still clears it).
- The **Sound** parameter loads a factory sound; the edited sound is saved with the DAW project.
- Not in the plugin: your own stored sounds, STORE, UNDO, the step sequencer's patterns and the computer keyboard
  (the DAW owns the keyboard).

## About

![Reborn's name plate in gold letters on a black panel under a row of knobs, with the wooden frame below](docs/images/reborn-plate.png)

*The name plate, a design render.*

The About window shows the author and the licence in short, the acknowledgements, the third-party components with their
licences (a click on a row opens the full text) and your system's configuration, which you can copy. Its **Intro** plate opens the manual.

## Platform support

| Platform | Package | Notes |
|---|---|---|
| Linux x86-64 | Per-user setup (.run), Debian package, portable archive; app and plugin | Needs SDL2 and ALSA; MIDI through ALSA; the plugin window is an X11 window, as Linux DAWs expect |
| Windows 11 x64 | Setup (.exe), portable archive; app and plugin | No extra runtime library needed; no MIDI input in the app yet; the downloads are not signed |
| macOS 14 or newer, a Mac with an ARM processor | Installer (.pkg), drag-install archive; app and plugin | MIDI through CoreMIDI; signed ad hoc |

## Contributors

Reborn is written in Rust and drawn with egui.

Reborn is developed by [S.F. / WaveboSF](https://github.com/WaveboSF), working with the AI assistants
[**Claude**](https://www.anthropic.com/claude) (Anthropic), [**Codex**](https://openai.com/codex) (OpenAI)
and [**Gemini**](https://gemini.google.com) (Google).
These advanced coding tools are part of the daily toolbox—from turning ideas
into code to tracking down stubborn bugs, testing and writing the docs. The
maintainer sets the direction, decides what ships—and occasionally says,
“No, that’s not what I meant,” because the tools write and test a lot of
synthesizer code without ever hearing a single note of it. The last word on
every sound belongs to two human ears. 😉

Acknowledgement is not a claim of endorsement. Claude is a trademark of Anthropic; OpenAI, GPT and Codex are
trademarks of OpenAI; Gemini is a trademark of Google LLC.

## Licences and acknowledgements

Reborn is **freeware**: free of charge, for private and professional use. It is published as binaries only, may not be
sold without the author's written consent and may not be modified. **The music and sounds you make with Reborn are yours.**
The full terms are in the [licence](LICENSE).

Parts by others keep their own licences. The [credits](LICENSES/CREDITS.md) name them and the [third-party notices](LICENSES/)
hold their full texts; the About window lists them too. Reborn's first voice adapts the PolyBLEP oscillator and ladder
filter equations of [Pertylizer](https://github.com/pertyjons/pertylizer) (MIT). Warm thanks to the Rust Project, to
everyone behind egui and eframe, to the CLAP community and to Steinberg for the VST3 SDK, and to the authors of the
libraries Reborn is built on.

VST is a registered trademark of Steinberg Media Technologies GmbH.

This repository distributes binary packages, user documentation and notices. Application source code
is maintained privately. GitHub's automatically generated source archives contain this public
documentation repository, not the Reborn application source.
