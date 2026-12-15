# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project

2D metroidvania platformer in Godot 4.8 (GDScript). Goal from the README: a few simple maps with some enemies and a boss, plus a player with varied movement, roll mechanics and wall actions such as wall climb.

## Commands

The Godot binary is not on `PATH`; it sits next to the repo. From the repo root:

```bash
GODOT=../Godot_v4.8-stable_linux.x86_64

$GODOT --path . -e                        # open the editor
$GODOT --path .                           # run the game (main scene: scenes/world.tscn)
$GODOT --path . res://scenes/player.tscn  # run a single scene
$GODOT --headless --path . --import       # reimport assets after adding or changing them

# Checks without a window
$GODOT --headless --path . --check-only --script res://scripts/character_body_2d.gd  # parse one script
$GODOT --headless --path . --quit-after 120                                          # smoke test; read the output for errors
```

There is no test suite, linter or export preset.

## Architecture

`scenes/world.tscn` instances the player, the tile map and the enemies. `scripts/character_body_2d.gd` is the **player** script despite its generic name; `scripts/enemy_skeleton.gd` is the skeleton.

### Player

There is no state machine. State is a set of booleans (`attack_mode`, `is_rolling`, `is_turning`, `is_crouching`, ...) that `_physics_process` checks in order, before and after `move_and_slide()`. A new move needs its own flag, an early return in `update_animations()` so that run/idle does not replace its animation, and a check against the other flags.

- **Animations end states.** Attack and roll finish when `ap.is_playing()` becomes false, so their animations must not loop. Turning ends when the current animation is no longer `turn_around`.
- **Crouching swaps shapes.** `crouch()` and `stand()` replace the body and attack hitbox shapes with the `resources/player_*.tres` files and set hard-coded offsets. They also set `speed` to a literal 50 or 100, which overrides the exported value.
- **Hitbox facing is manual.** `attack_hitbox` is a child of `Sprite2D`, but `flip_h` does not mirror children, so `switch_direction()`, `crouch()` and `stand()` each set its x position. Change those offsets together.
- **Jump feel** comes from three one-shot Timer nodes in `player.tscn`: coyote time (gravity is off while it runs), jump buffer and variable jump height.
- Gravity is added per physics tick, not scaled by `delta`, so tuning assumes the default 60 ticks per second.

### Animations control collision

AnimationPlayer tracks set `collision_layer`, `collision_mask` and the hitbox `disabled` flag, as well as the sprite sheet, `hframes` and `frame`. Values set in the inspector are overwritten as soon as an animation plays, so change collision in the animation tracks, and give new animations the same tracks.

The enemy AnimationPlayer has its `root_node` set to `Sprite2D`, so its track paths start there (`..:collision_layer`). The player's paths start at the scene root.

### Collision layers

Layers are unnamed in the project settings.

| Layer (bit value) | Used by |
|---|---|
| 1 (1) | Tile map, enemy body and enemy `attack_hitbox`, player body in most animations |
| 2 (2) | Player `attack_hitbox` (layer and mask) |
| 4 (8) | Player body during the first part of `roll` |

### Tile map

`scenes/tile_map.tscn` defines a single `TileMap` node (the deprecated class, not `TileMapLayer`) with 9 named layers ordered by `z_index`, from `background-sky-back` (-6) to `structure` (3). The painted tiles are stored in `world.tscn`, and the TileSet with its terrains is `resources/default_tilemap.tres`. Edit tiles in the editor, not as text.

### Scene overrides

`world.tscn` sets the player's `jump_force` to 400, so changing the script default of 300 has no effect in the game.

### Assets

Textures used in the game are in `assets/texture/{player,enemy,world} texture/`. `assets/Colour2`, `assets/Skeleton` and the other folders are the original asset packs to copy from. The exception is the player's `combo_attack` animation, which references `assets/Colour2` directly. Player frames are 120x80. The viewport is 320x180 with nearest-neighbour filtering.

## Unfinished parts

- **Combat:** `_on_attack_hitbox_area_entered` is empty, and no enemy area is on layer 2, so player attacks hit nothing. There is no health or damage system.
- **Skeleton:** it only falls and plays `idle`. The `walk`, `attack`, `hit` and `death` animations exist but are unused.
- **Player moves:** the `dashing` input action has no code, and `combo_attack` is never played. Roll only plays an animation and does not change speed. Wall moves are not started, though the asset pack has sprites for them.
