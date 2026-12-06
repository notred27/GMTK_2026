<div align="center">

<img src="README/cover.png" alt="Revolution" width="480" />

<b>You are responsible for all the light in the world. Recover it before your energy runs out.</b>

<br/>
<br/>

[![Itch.io](https://img.shields.io/badge/Play%20on%20itch.io-%23FF0B34.svg?style=for-the-badge&logo=Itch.io&logoColor=white)](https://notred27.itch.io/revolution)

</div>

## About

**Revolution** is a 3D puzzle game made in Godot for **GMTK Game Jam 2026**. You play a small robot in a world where the light is fading. Four giant gears each hold a mini-game that restores some of it, and your own energy drains the whole time you play.

The lighting follows your energy: the spotlight around the robot narrows and dims as it runs low, so you can see how much time you have left. One of the puzzles is harder than the rest.

**Download** for Windows and macOS on [itch.io](https://notred27.itch.io/revolution).

## Controls

| Key | Action |
| --- | --- |
| `W` `A` `S` `D` | Move |
| `E` | Interact (hold until the ring fills) |
| `Esc` | Pause |

## What's in this repository

The Godot project is in [`gmtk-2026/`](gmtk-2026/). It is built with Godot 4.7 and written in GDScript.

| Folder | Contents |
| --- | --- |
| `interaction/` | The hold-to-interact system, the actions an interaction can trigger (add energy, spend energy, power the gears), pressure plates, pushable cubes, and the gear puzzle |
| `player/` | Robot movement, animation, camera and the energy-driven lighting |
| `menus/` | Main, pause and credits menus |
| `assets/`, `audio/` | 3D models, textures and sound effects |

Interacting is separate from what an interaction does. Switches and pressure plates hand their work to action objects, so new puzzles can reuse the same hold-to-interact ring.

### Gear puzzle

Players push loose gears into place to connect a powered gear to an output. The game checks which gears are close enough to mesh, then works outward from the powered gear, setting each gear's direction and speed from its tooth ratio. The puzzle is solved when that chain reaches the output.

## Running from source

1. Install [Godot 4.7](https://godotengine.org/download/archive/).
2. Clone this repository.
3. In Godot, choose **Import** and select `gmtk-2026/project.godot`.
4. Press **F5** to play.

## Team

| Role | Person |
| --- | --- |
| Lead programmer | Michael (notRed27) |
| Programmer | Nennin |
| 3D artist | Caroline |
| 2D artist | Rae |
| Story and sound | Alex |

No generative AI was used in this game.
