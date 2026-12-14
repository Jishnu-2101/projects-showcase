# 2D Game Project

[Live demo](https://jishnu-portfolio-21.vercel.app/demos/game/) · [Project page](https://jishnu-portfolio-21.vercel.app/work/game.html)

JavaScript · p5.js · p5.sound

Guide a character through a winter landscape, collecting presents and jumping over gaps. Reach the flag before you run out of lives.

## Controls

Use the left and right arrow keys to move and the up arrow to jump. Avoid the moving enemies, collect presents and reach the flag. Press Space to restart.

Best on desktop with a keyboard.

## Architecture

I separated the character animation from the level objects and game loop. The camera follows the player while collision checks track platforms, enemies and collectibles. The score and remaining lives stay in view as the world scrolls.

```mermaid
flowchart LR
  A["Arrow keys: Move and jump"] --> B["Game loop: Collisions and score"] --> C["p5.js + sound: Scene and feedback"]
```

## Screenshots

![Starting position and score display](game1.webp)

![A jump in the winter level](game2.webp)
