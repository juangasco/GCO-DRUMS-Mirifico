# GCO Drums - Mirifico v1.3.3

A multi-mic drum sampler (VST3, AU, CLAP and Standalone) recorded at Mirifico Estudio, La Plata, Argentina.

## New in 1.3.3
- **Sends**: a SEND button on each close mic sets how loud that drum plays on each overhead and room mic (-inf to +6 dB).
- **New channel strip layout**: name, EDIT, FX, SEND, pan, solo / mute / polarity, fader, and the output selector under the fader.

## Everything in this version

**Kit and playing**
- Kick, two snares (Brass and Supraphonic Low, each with the snares on and off, chosen with the Snare selector) and 3 toms, with velocity layers and random round robins (never the same take twice in a row). The level is shaded slightly within each layer, so the steps between layers are smooth.
- GM note map: 35/36 kick, 38/40 snare, 37 snare with the snares off, 50/48 tom 1, 47/45 tom 2, 43/41 tom 3. Any MIDI channel.
- Pads to play the kit with the mouse (click higher for a harder hit). Incoming MIDI and pad clicks are sent to the MIDI output.
- Two sample sets: Normalized (louder, same balance) and Original (the recorded levels).

**Mixer**
- 13 channels: Kick In, Kick Out, Kick Sub, Snare Top, Snare Bot, Tom 1-3, plus the shared OH Mono, OH, Room Mono, Room Far and Corridor.
- Each channel has volume, pan, solo, mute, polarity and an output selector.
- Kick Bus and Snare Bus, each with its own fader, pan, mute, solo, polarity, EQ / compressor and output.
- 34 outputs (17 stereo pairs): Main 1-2, then one pair per channel in mixer order (Kick In 3-4, Kick Out 5-6, ...) and the buses last.

**FX (on every channel, the buses and the master)**
- 4-band EQ (high pass, low shelf, bell, high shelf, low pass) with an interactive curve and a real-time analyzer.
- Compressor: Clean, 1176, LA-2A, dbx 160 and GCO Bus (a model of my Gyraf G-Comp), with a gain-reduction meter.
- Transient designer (attack / sustain) and Drive (Tape, Tube, Transistor, Hard Clip, Fuzz, Lo-Fi; 2x oversampling).
- Master limiter with input gain, ceiling and release (1.5 ms lookahead).

**EDIT (each mic channel)**
- Samples: replace any sample of the channel. A grid of velocity layers x RR1-RR3 per drum; click or drop a file on a slot, X or right-click empties it, Cmd/Ctrl-click or drag copies a slot to another. Clear all empties every slot, Reset all puts the plugin's samples back. Empty slots are skipped, so no hit goes silent. Saved with the session and in presets.
- Pitch: +/-12 semitones per channel. The overheads and rooms follow the tune of each drum's main close mic.
- Envelope (ADSR) per mic, with Link kick mics / Link snare mics and Link OH & rooms (so the room tails are cut too).

**SEND (each close mic)**
- One knob per overhead / room mic: how loud that drum plays on it. Kick mics share one set, snare mics share one set, each tom has its own.

**Trigger**
- 5 audio trigger inputs (kick, snare, tom 1, tom 2, floor tom) to play the kit from your drum tracks: drum choice, gate open / close, retrigger time, dynamics, and Thru to hear the input itself. Triggered hits are sent to the MIDI output.

**Other**
- Presets (save and load your whole mix), resizable window, version shown under the plugin name.

The samples are included in the installers.
With the normalized samples the plugin is loud: start with the master fader around -12 dB.
