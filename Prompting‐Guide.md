# Prompting Guide

Because `game_builder.py` generates single-file games without external image or audio files, prompts that lean into **geometric visuals, clear controls, and arcade loops** produce the most playable results.

## What Makes a Good Prompt
* **Specify visual primitives:** Mention triangles, circles, laser bars, grids, or glowing shapes rather than photorealistic textures.
* **Define core mechanics:** Include movement style, abilities (dash, shield, shoot), and how difficulty scales over time.
* **Keep scope arcade-sized:** Single-screen survival, wave defense, paddle/brick games, and top-down shooters work best.

## Example Prompts

### Neon Dodge (Arcade Survival)
> *A fast-paced survival game where the player is a glowing triangle dodging incoming geometric laser walls that speed up over time, with dash cooldowns and collectible shield orbs.*

### Brick Breaker Roguelike
> *A classic brick-breaker paddle game where destroying special golden bricks drops power-ups like multi-ball, wide paddle, and laser shots across 5 increasingly hard waves.*

### Twin-Stick Arena Shooter
> *A top-down arena shooter using WASD to move and the mouse to aim and shoot, fighting off waves of swarming square enemies and charger triangles.*