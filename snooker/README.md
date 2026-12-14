# Snooker Table

[Live demo](https://jishnu-portfolio-21.vercel.app/demos/snooker/) · [Project page](https://jishnu-portfolio-21.vercel.app/work/snooker.html)

JavaScript · p5.js · Matter.js

Line up a shot, set the power and watch how the balls scatter. I built four table layouts to make it easy to compare how the same shot plays out from different starting positions.

## Controls

Choose Play Game. Click inside the semicircle on the left to place the white ball. Move the mouse to aim, click to lock, then hold and release Space to shoot. Press 1–4 to switch layouts.

Best on desktop with a keyboard.

## Architecture

I used p5.js to draw the cue, pockets and aiming guide. Matter.js handles the ball and cushion collisions. The cue has separate states for aiming, locking and charging, so moving the mouse while charging does not change the shot.

```mermaid
flowchart LR
  A["Mouse + Space: Aim and power"] --> B["Matter.js: Collision physics"] --> C["p5.js: Table and cue"]
```

## Screenshots

![Classic triangle with the cue lined up](snooker1.webp)

![Cross formation on the same table](snooker2.webp)
