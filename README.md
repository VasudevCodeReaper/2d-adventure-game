# 2D Adventure Game

A small platformer made with Godot. Jump over the gaps, stay away from the slime, and bring as many of the 11 coins as you can up to the sign.

<picture>
  <source media="(prefers-reduced-motion: reduce)" srcset="https://raw.githubusercontent.com/VasudevCodeReaper/2d-adventure-game/main/docs/img/run.png">
  <img src="docs/img/run.webp" width="100%" alt="A knight in a pixel landscape runs over blocks and bridges, collects coins, rides a moving platform, jumps over a slime and climbs up to the sign: YOU MADE IT, YOUR SCORE IS : 11.">
</picture>

<sub>A real run, recorded from the game. A script presses the keys and takes all 11 coins in 13 seconds.</sub>

## Play

1. Get [Godot 4.5](https://github.com/godotengine/godot/releases/tag/4.5.1-stable). It is free.
2. Get the game:

   ```bash
   git clone https://github.com/VasudevCodeReaper/2d-adventure-game.git
   ```

3. In Godot, choose Import, pick the file `project.godot` and press F5.

| Key | |
| --- | --- |
| <kbd>A</kbd> <kbd>D</kbd> or <kbd>←</kbd> <kbd>→</kbd> | Run |
| <kbd>Space</kbd> | Jump |

If you touch the slime or fall, time slows down for a moment and you start again.

## The level

<img src="docs/img/level.png" width="100%" alt="The whole level from the start on the left to the sign at the top right. A dotted line shows the way through it, with every jump.">

<sub>The dotted line is the way that the knight takes in the film.</sub>

## How it is made

| Script | What it does |
| --- | --- |
| `player.gd` | Running, jumping and the right animation for each. |
| `slime.gd` | Two rays look for a wall. When one hits, the slime turns round. |
| `killzone.gd` | Slow motion, then the level starts again. |
| `coin.gd`, `game_manager.gd` | Pick up a coin and count it. |

The music is loaded only once, so it goes on when you start again.

Planned: more levels, health, smarter enemies, a boss and saving.

Art, sounds and music are from [Brackeys' Platformer Bundle](https://brackeysgames.itch.io/brackeys-platformer-bundle).
