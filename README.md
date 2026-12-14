# GCO Drums - Mirifico

A multi-mic drum sampler (VST3, AU, CLAP and Standalone) by GCO Studios, recorded at **Mirifico Estudio, La Plata, Argentina**. Built with the same engine as [GCO Drums - Studio A](https://github.com/juangasco/StudioA-Drums).

## The kit and the mics

| Drum | In the plugin |
|---|---|
| Kick | Kick (GM 35/36) |
| Snare: Brass | Snare (GM 38/40, snares on) and Snare Off (GM 37, snares off), chosen with the **Snare** selector |
| Snare: Supraphonic Low | Snare (GM 38/40, snares on) and Snare Off (GM 37, snares off), chosen with the **Snare** selector |
| Tom 1 | Tom 1 (GM 48/50) |
| Tom 2 | Tom 2 (GM 45/47) |
| Tom 3 (floor) | Tom 3 (GM 41/43) |

**Channels**: Kick In, Kick Out, Kick Sub, Snare Top, Snare Bot, Tom 1-3 (close mics), plus the shared OH Mono, OH (stereo), Room Mono, Room Far (stereo) and Corridor (stereo).

## What it does

- **GM note map**: 35/36 kick, 38/40 snare (snares on), 37 snare with the snares off, 50/48 tom 1, 47/45 tom 2, 43/41 tom 3. Any MIDI channel is accepted.
- **Snare selector**: two snares were recorded (Brass and Supraphonic Low). Both were recorded with the snares on and off. Choose which snare plays (on 38/40 and on 37) with the **Snare** menu under the snare pad.
- **Velocity layers and round robins**: every hit is chosen at random from the takes of its layer, never repeating the previous one. Within a layer the level is shaded slightly so the steps between layers are smooth.
- **Mixer**: one channel per close mic (Kick In, Kick Out, Kick Sub, Snare Top, Snare Bot, Tom 1-3) plus five **shared** channels (OH Mono, OH, Room Mono, Room Far, Corridor) that every drum feeds. Each channel has volume, pan, mute, solo and polarity.
- **EQ and compressor on every channel**: press **FX** on a channel to open its panel over the kit photo. The EQ has 4 bands, each one switchable between high pass, low shelf, bell, high shelf and low pass, with a response curve. The compressor has threshold, ratio, attack, release, makeup and a gain-reduction meter. Both are inserts before the channel fader, so they also affect the separate outputs. The master has its own EQ / COMP too.
- **Interactive EQ curve with RTA**: drag a band's point to set frequency and gain, use the mouse wheel over it for Q, double-click to reset its gain. A real-time analyzer shows the channel's spectrum (after the EQ) behind the curve.
- **Resizable window**: drag the bottom-right corner; the UI keeps its proportions and remembers its size.
- **Kick and Snare buses**: Kick In/Out/Sub feed the Kick Bus and Snare Top/Bot feed the Snare Bus (output set to "Bus"). Each bus has its own fader, pan, mute, solo, polarity, EQ / compressor and output. Set a close mic to a direct output to take it out of its bus.
- **Envelope (ADSR) per mic**: in each mic channel's FX panel. Attack fades the hit in, decay falls to the sustain level, and the release starts at the MIDI note-off. Use it to shorten room tails or soften transients.
- **Separate outputs**: the main stereo out plus one stereo output per mixer channel. Set a channel's output selector to its "Out N" to take it out of the main mix and mix it in your DAW. Enable the extra outputs in the host (for example, the multi-output version in Logic, or the output buses in Reaper/Cubase/Ableton). If an output is not enabled, that channel falls back to Main.
- **MIDI in and out**: incoming MIDI passes through to the MIDI output, and clicks on the pads are sent out as MIDI on channel 10 (click higher on a pad for a harder hit).

All mics of a hit start on the same sample, so the phase between close mics, overheads and rooms is the same as in the recording.

## Samples

The samples are not in this repository: download **`GCO Drums-Mirifico-Samples.zip`** from the [Releases](../../releases) page (GitHub may show it as `GCO.Drums-Mirifico-Samples.zip`). They are 24-bit / 48 kHz WAV files. The zip contains two sample sets with the same files:

- **`normalized samples`**: one gain per microphone for the whole library, so the loudest hit of each mic is at -1 dBFS. Velocity layers and the balance of each drum in the overheads and rooms are kept. The plugin is louder with this set: start with the master fader around -12 dB.
- **`original samples`**: the levels as they were recorded.

Use **only one** of the two folders: choose it (not the folder that contains both) with **Samples folder...** in the plugin, or copy its contents to the default location:

- macOS: `~/Music/GCO Drums Mirifico/Samples`
- Windows: `C:\Users\<you>\Music\GCO Drums Mirifico\Samples`
- Linux: `~/Music/GCO Drums Mirifico/Samples`

The plugin scans the folder and its subfolders for files named `PREFIX_MIC_V<layer>_RR<n>.wav`:

| Prefix | Drum |
|---|---|
| `KIK` | Kick |
| `SNRB` / `SNRBO` | Snare, Brass (snares on / off) |
| `SNRS` / `SNRSO` | Snare, Supraphonic Low (snares on / off) |
| `TOM1`...`TOM3` | Toms, high to low |

Mic tokens: `KICK_IN`, `KICK_OUT`, `KICK_SUB`, `SN_TOP`, `SN_BOT`, `TOM_1`...`TOM_3`, `OH_MONO`, `OH`, `ROOM_MONO`, `ROOM_FAR`, `CORRIDOR`. New takes or layers are picked up automatically as long as they follow this naming.

## Samples license

The samples are free to use in your music and productions, including commercial ones. The only condition: whenever possible, mention that they were used, for example *"Drums: GCO Drums - Mirifico by GCO Studios"*. See [LICENSE-SAMPLES.md](LICENSE-SAMPLES.md).

## Building

Every push builds the plugin for macOS (VST3, AU, CLAP, Standalone; universal binary), Windows (VST3, CLAP, Standalone) and Linux (VST3, CLAP, Standalone; x86-64) with GitHub Actions. Download the builds from the run's **Artifacts**. Publishing a GitHub release also attaches `GCODrums-Mirifico-Mac.zip`, `GCODrums-Mirifico-Windows.zip` and `GCODrums-Mirifico-Linux.zip` to it.

To build locally you need CMake 3.22+ and Xcode (macOS), Visual Studio 2022 (Windows) or GCC/Clang (Linux). On Linux, install the development packages first (Debian/Ubuntu):

```
sudo apt-get install build-essential cmake git libasound2-dev libx11-dev libxrandr-dev libxinerama-dev libxcursor-dev libxcomposite-dev libxext-dev libfreetype6-dev libfontconfig1-dev
```

Then:

```
cmake -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build --config Release --parallel
```

JUCE 8.0.9 and clap-juce-extensions are downloaded automatically. This repository builds the Mirifico kit by default (`-DSAD_KIT=Mirifico`); the same source also builds Studio A with `-DSAD_KIT=StudioA`. Add `-DSAD_COPY_AFTER_BUILD=ON` to copy the plugins to the system plugin folders after building.

## Installing (macOS)

Download `GCODrums-Mirifico-Mac.zip` from the release, unzip it and copy the plugins to the system plugin folders:

```
sudo mkdir -p /Library/Audio/Plug-Ins/VST3 /Library/Audio/Plug-Ins/Components /Library/Audio/Plug-Ins/CLAP
sudo cp -R "VST3/GCO Drums - Mirifico.vst3" /Library/Audio/Plug-Ins/VST3/
sudo cp -R "AU/GCO Drums - Mirifico.component" /Library/Audio/Plug-Ins/Components/
sudo cp -R "CLAP/GCO Drums - Mirifico.clap" /Library/Audio/Plug-Ins/CLAP/
```

The builds are not signed or notarized, so macOS may block them the first time. To allow them:

```
sudo xattr -dr com.apple.quarantine "/Library/Audio/Plug-Ins/VST3/GCO Drums - Mirifico.vst3"
sudo xattr -dr com.apple.quarantine "/Library/Audio/Plug-Ins/Components/GCO Drums - Mirifico.component"
sudo xattr -dr com.apple.quarantine "/Library/Audio/Plug-Ins/CLAP/GCO Drums - Mirifico.clap"
```

Then restart your DAW and rescan plugins. On Windows, copy `GCO Drums - Mirifico.vst3` to `C:\Program Files\Common Files\VST3` and `GCO Drums - Mirifico.clap` to `C:\Program Files\Common Files\CLAP`.

## Installing (Linux)

Download `GCODrums-Mirifico-Linux.zip` from the release, unzip it and copy the plugins to your user plugin folders:

```
mkdir -p ~/.vst3 ~/.clap
cp -R "VST3/GCO Drums - Mirifico.vst3" ~/.vst3/
cp -R "CLAP/GCO Drums - Mirifico.clap" ~/.clap/
```

The standalone app is `Standalone/GCO Drums - Mirifico` (make it executable with `chmod +x` if needed). Then rescan plugins in your DAW (Reaper, Bitwig, Ardour...).

With the normalized samples the plugin is loud: start with the master fader around -12 dB.
