Trance MIDI Studio

A zero-dependency, single-file browser application for generating algorithmic Trance and electronic music patterns, auditioning them with a built-in Web Audio synthesizer, streaming live notes over Web MIDI, and exporting multi-track Standard MIDI Files (.mid).

Features

Subgenre Presets: One-click presets for Uplifting Trance, Psytrance, Progressive Trance, Classic Euro Trance, Acid Trance, and Melodic Synthwave, each configuring tempo, scale/mode, bassline groove, and harmonic progression.

Scale & Theory Controls: Choose from 12 root keys, multiple scales/modes (Natural Minor, Harmonic Minor, Phrygian Dominant, Dorian, Euphoric Major), loop lengths (4, 8, or 16 bars), and four bassline styles (Rolling 16th, Classic Offbeat, Psy Gallop / Octave, and Acid 303 Syncopated).

Phrase Mutation & Step Editing: Tap Mutate / Regenerate to generate new melodic contours and arpeggio variations, or toggle steps directly in the 16-step bass/kick groove strip.

Built-in Web Audio Synth: Real-time preview engine featuring a detuned 3-oscillator supersaw lead with dotted-8th delay, rolling synth bass, warm chord pads, and a 4/4 kick/hi-hat rhythm guide.

Live Web MIDI Output: Detects available MIDI output ports (including connected USB/CoreMIDI interfaces in supported browsers) and sends live note messages across Channels 1–3 along with optional 24 PPQN MIDI clock and Start/Stop transport messages.

Standard MIDI File (SMF Format 1) Export: Exports a .mid file at 480 TPQN containing three tracks (Trance Supersaw Lead on Ch 1, Rolling Trance Bass on Ch 2, and Euphoric Trance Pad on Ch 3) with tempo and time signature meta events.

Live Piano Roll Visualizer: Real-time canvas view of the active pattern and playback position.

Getting Started

Because the entire app lives in a single HTML file (trance_midi_studio.html), no build step or package installation is required.

Download or clone trance_midi_studio.html.

Open trance_midi_studio.html in a modern web browser (such as Chrome, Edge, or Safari).

Click Play Preview to start the sequencer, tweak parameters or presets, and click Export .MID File to download the generated MIDI file.

Note on Web MIDI & iPadOS: Standard MIDI file export (.mid) and Web Audio playback work across modern browsers, including on iPadOS. Live hardware Web MIDI output requires a browser and environment that expose the Web MIDI API (navigator.requestMIDIAccess).

Usage Workflow

For DAWs (GarageBand, AUM, Cubasis, Ableton Live, FL Studio): Generate and refine your progression and bassline in the browser, export the .mid file, and import it into your DAW to assign your own synths and effects.

For Hardware Synths & MIDI Interfaces: Connect your MIDI interface, click Scan Ports in the Hardware Web MIDI & Synth Mixer section, select your output port, and press Play Preview to send live notes and clock.

Project Structure

.
├── README.md
└── trance_midi_studio.html   # Complete UI, sequencer, Web Audio synth, Web MIDI & SMF exporter

License

This project is open source and available under the MIT License.
