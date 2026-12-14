# Face Filters

[Live demo](https://jishnu-portfolio-21.vercel.app/demos/faces/) · [Project page](https://jishnu-portfolio-21.vercel.app/work/faces.html)

JavaScript · p5.js · ml5.js FaceMesh

A live webcam grid that turns one camera feed into 21 processed views, from colour channels to a neon face mask. Face tracking uses the ml5.js FaceMesh model, and everything runs in the browser.

## Try it

Select Start camera and allow webcam access. Press 0–3 to switch the face privacy filter: none, grayscale, mirrored or pixelated. Press S to take a snapshot and S again to resume. Drag the sliders to change the thresholds. In Puzzle Rush, turn or tilt your head to steer the cyan block to the yellow goal, and press R to restart.

Needs a webcam. The video stays in your browser and is never uploaded.

## Architecture

Each frame is copied into p5.js images and processed pixel by pixel: grayscale with 20% less brightness, separate red, green and blue channels, slider-controlled thresholds, CMY and YCbCr conversions, a thermal colour map and a 3×3 emboss kernel. FaceMesh returns 468 facial landmarks. I scale those points from the camera resolution to each grid cell so the face box, privacy filters and mask line up.

```mermaid
flowchart LR
  A["Webcam: Live video frame"] --> B["Pixel filters: Channels, colour spaces, kernels"] --> C["FaceMesh: Privacy filters, mask, game"]
```

## Screenshots

![Webcam, grayscale and RGB channel views (test camera feed)](faces1.webp)

![Pixelated face filter, thermal view and neon mask (test camera feed)](faces2.webp)
