# Virtual DJ Studio

[Project page](https://jishnu-portfolio-21.vercel.app/work/dj.html)

C++ · JUCE

A two-deck DJ mixer for the desktop. Load tracks from a shared library, shape the sound on each deck and jump between cue points while mixing.

## How to use

Select Add Tracks to import audio into the library, then load a track onto Deck A or Deck B. Press Play, adjust volume, pitch and position with the knobs, and shape the sound with the Low, Mid and High sliders. Mark up to eight cue points and use the Jump buttons to return to them. Tap BPM estimates the tempo, and Reset EQ or Clear Cues starts over.

Desktop app built with C++ and JUCE.

## Architecture

Each deck is a JUCE component with its own audio player, rotary knobs for volume, pitch and position, and a three-band EQ for low, mid and high frequencies. A waveform display shows playback progress and cue markers, and Tap BPM estimates the tempo from your taps. The track library lists imported tracks with their lengths so either deck can load them.

```mermaid
flowchart LR
  A["Track library: Import and load"] --> B["Deck controls: Volume, pitch, EQ, cues"] --> C["JUCE audio: Mix and waveform"]
```

## Screenshots

![Both decks with cue markers and the track library](dj1.webp)

![Deck A controls, EQ and waveform](dj2.webp)
