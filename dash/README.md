# Body Builder Dash

[Live demo](https://jishnu-portfolio-21.vercel.app/demos/dash/) · [Project page](https://jishnu-portfolio-21.vercel.app/work/dash.html)

Python · pygame · WebAssembly

Help the runner get fit across three levels. Collect dumbbells for points, jump over burgers and watch the character slim down as you level up.

## Controls

Press Space or an arrow key to start. Use the left and right arrow keys to move and Space to jump. Collect dumbbells for 10 points each and avoid the burgers. Click Next Level or Play Again on the end screens.

Best on desktop with a keyboard. The first load takes a few seconds.

## Architecture

I wrote the game loop in Python with pygame. Each frame applies gravity to the jump, moves the obstacles and checks collisions with trimmed hitboxes so near misses feel fair. Spawn timers are randomised and speeds rise each level, with score targets of 100, 200 and 300 points. For this demo, the game is compiled to WebAssembly with pygbag so it runs in the browser.

```mermaid
flowchart LR
  A["Keyboard: Move and jump"] --> B["Game loop: Gravity, spawns, collisions"] --> C["pygame: Sprites, score, levels"]
```

## Screenshots

![Collecting a dumbbell while a burger approaches](dash1.webp)

![Level 1 start screen](dash2.webp)
