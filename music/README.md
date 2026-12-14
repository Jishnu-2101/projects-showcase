# Music Visualizer

[Live demo](https://jishnu-portfolio-21.vercel.app/demos/music/) · [Project page](https://jishnu-portfolio-21.vercel.app/work/music.html)

JavaScript · p5.sound · Web Audio API

Switch between nine ways to see the same piece of music, from a waveform to a virtual drum kit. The public demo uses eight original synthesized loops instead of the tracks in my private project.

## Try it

Start playback with the centre control at the bottom. Use the selectors on the left to change the track or visual. Try 7 for the drum kit and 2 for the waveform. Select a thumbnail on the right to change the background.

Best on desktop with sound.

## Architecture

I used p5.sound to read the playing track and a fast Fourier transform (FFT) to separate its frequency bands. A shared playback controller lets each visual mode react to the same audio without restarting it.

```mermaid
flowchart LR
  A["Audio player: Track and position"] --> B["p5.FFT: Frequency bands"] --> C["p5.js: Live visual mode"]
```

## Screenshots

![Instrumental view with a virtual drum kit](music1.webp)

![Waveform over the same background](music2.webp)
