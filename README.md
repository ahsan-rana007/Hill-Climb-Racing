# Hill Climb Racing

**[▶ Play demo](https://ahsan-rana007.github.io/Hill-Climb-Racing/)**

A 2D physics driving game built in Unity. Drive over rolling hills, balance the car in the air with throttle and brake, and see how far you can get without flipping.

## Gameplay / Features

- 2D car controller with speed and torque-based rotation for hill climbs and air control
- Horizontal input for accelerating, braking and tilting the car
- Sprite-shape terrain and 2D art for the hilly track
- Cinemachine camera following the action

## Tech Stack

- Unity 2021.3.12f1
- C#
- Unity 2D packages (Animation, Pixel Perfect, PSD Importer, Sprite, Sprite Shape, Tilemap)
- Cinemachine, TextMesh Pro, Unity UI (uGUI)

## Project Structure

- `Assets/Scripts/` — the `CarController` driving script
- `Assets/Scenes/GameScene.unity` — the playable scene
- `Assets/Art/` — sprites and track art
- `Packages/` and `ProjectSettings/` — Unity package and project configuration

## Getting Started

1. Open the project in Unity 2021.3.12f1 (or a compatible 2021.3 LTS version).
2. Open `Assets/Scenes/GameScene.unity`.
3. Press Play and drive with the horizontal input axis (arrow keys / A and D).

## Notes

- A compact project built around a single car controller — a good base for adding fuel, coins, upgrades or more stages.
