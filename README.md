<h1 align="center">U He Diva - Vocal Formant Speech Synthesis Plugin on Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Working-3fb950?style=flat" alt="Status Working">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-2563eb?style=flat&logo=windows&logoColor=white" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-7c3aed?style=flat" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-1668b0?style=flat" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Release-v1.0-0969da?style=flat" alt="Release v1.0"></p>

<p align="center"><i>U He Diva - speech synthesis plugin, vocal formant control, vibrato shaping, multilingual phonemes</i></p>

<p align="center"><img src="./assets/cover.png" alt="U He Diva on Windows, reference page banner" width="100%"></p>

<h2 align="center">Download and Install</h2>

<p align="center">
  <a href="https://bluequietrain.github.io/u-he-diva/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## About U He Diva

U He Diva is a speech synthesis voice plugin for the Windows desktop from U He, aimed at singers and voice designers who need direct control over vocal formants, pitch, and vibrato across multiple phoneme sets. It runs as a plugin inside a host audio environment rather than as a standalone application.

## Requirements

| Spec | Minimum | Recommended |
|---|---|---|
| OS | Windows 10 (64-bit) | Windows 11 (64-bit) |
| CPU | Dual-core 2.0 GHz | Quad-core 3.0 GHz or higher |
| RAM | 4 GB | 8 GB or higher |
| GPU | DirectX 11 capable | DirectX 12 capable |
| Storage | 500 MB free | 2 GB free for voice libraries |
| Host | VST3 or AAX compatible host | 64-bit VST3 host with MIDI routing |
​
## Recipes

### Recipe 1: Load U He Diva into a vocal track

Get the plugin running on an existing track before you touch any parameters.

1. Open your host and select the vocal or MIDI track you want to drive.
2. Open the insert or instrument slot and choose U He Diva from the VST3 or AAX list.
3. Confirm the plugin window appears and the voice selector shows a default phoneme set.
4. Play a short MIDI phrase to verify audio output reaches the track meter.

**Gotcha:** A 32-bit host will not list the plugin, so confirm your DAW is running the 64-bit build before rescanning.

### Recipe 2: Shape the vocal formants

Adjust formant frequencies to shift the perceived vocal tract without changing pitch.

1. Open the Formant panel and enable the formant edit toggle.
2. Drag the F1 and F2 handles on the response curve to reposition vowel color.
3. Watch the formant readout and hold values between takes for consistency.
4. A/B the phrase against the bypassed signal using the host's A/B compare.

**Gotcha:** Large F2 moves past the preset's designed range can produce nasal or metallic artifacts that no amount of EQ will fix.

### Recipe 3: Draw a vibrato shape on a sustained note

Build a controlled vibrato that starts late and deepens toward the note tail.

1. Select the sustained note in the pitch or automation lane.
2. Open the Vibrato panel and set rate first, then depth.
3. Enable the vibrato envelope and draw a curve that ramps in after the attack.
4. Loop the note and adjust the envelope start point until the onset stays clean.
​
**Gotcha:** Setting rate before depth avoids the pitch jump that happens when depth is applied over a still-default LFO rate.

### Recipe 4: Switch phoneme sets for a second language

Retarget a phrase to a different language without re-recording the MIDI.

1. Open the Phoneme panel and note the currently active set.
2. Choose the target language from the phoneme set dropdown.
3. Open the phoneme editor and correct any notes whose mapped symbols no longer match.
4. Play the phrase and fix stragglers syllable by syllable.

**Gotcha:** Notes written for one set may map to silent or unexpected symbols after the switch, so always re-audit the whole phrase.

### Recipe 5: Export a rendered vocal stem

Bounce the processed vocal to a WAV stem for mixing elsewhere.

1. Set the host loop or selection to cover the full phrase.
2. In the host export dialog, choose offline render and select WAV.
3. Set sample rate and bit depth to match your project, then point output to your stems folder.
4. Confirm the host has rendered the plugin track and not the dry MIDI.

**Gotcha:** Real-time export can drop vibrato envelope points on slow machines, so prefer offline render for anything with drawn curves.

### Recipe 6: Save and recall a custom voice preset

Store a tuned voice so it loads identically in another project.
​
1. Dial in formants, pitch curve, and vibrato until the phrase sounds right.
2. Open the preset menu and choose Save As, then name the preset after the voice character.
3. Locate the saved preset file in the plugin's preset folder.
4. Load a new instance and confirm the preset recalls every panel state.

**Gotcha:** Presets store formant and vibrato settings but not host automation, so re-import your automation lanes separately.
​
## FAQ

### Can U He Diva run without a DAW?

No. It is a plugin and needs a VST3 or AAX host to load and route MIDI and audio.

### Does the vibrato panel sync to project tempo?

The vibrato rate is set in the plugin itself and does not follow host tempo, so match it by ear or by math against your BPM.

### Why does my phrase go silent after switching phoneme sets?

Some notes map to symbols the new set does not define. Open the phoneme editor and reassign those notes to valid symbols.

### Can I share a custom voice preset with another user?

Yes, the preset file can be copied to their preset folder, provided they have the same voice libraries installed.

## Notes

U He Diva is a product of U He. Windows, VST3, and AAX are names of their respective owners, referenced here only to describe host and platform compatibility. Voice library availability and plugin behavior follow the vendor's documentation for the installed version.

<!-- m:781384ddac -->

