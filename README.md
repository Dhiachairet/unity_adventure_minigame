# Path of the Knight

A top-down 2D action RPG made with Unity (C#). Fight skeletons and goblins through three rooms, clear each room to light the altar that opens the next one, and defeat the Dark Knight boss.

## Authors

- **Saif Rbai** ([SaifRbai](https://github.com/SaifRbai))
- **Mohamed Dhia Chairet** ([Dhiachairet](https://github.com/Dhiachairet))

## Gameplay

- Movement and melee attacks (`PlayerMovement`, `PlayerCombat`, `PlayerStats`)
- Enemies that chase the player, with health bars (`EnemyAI`, `EnemyStats`, `SkeletonHealthBar`)
- Dark Knight boss with projectiles and a health bar (`BossAI`, `BossProjectile`, `BossHealthBar`)
- End-of-room altar that counts the enemies by itself and lights up once the room is cleared (`LevelAltar`)
- Camera that follows the player within the map bounds (`CameraFollow`, `MapBounds`)
- Menus: title screen, game over and victory

## Requirements

- [Unity Hub](https://unity.com/download)
- **Unity 2022.3.62f3** (install this exact version from Unity Hub → *Installs* → *Install Editor*, under the *Archive* tab if it isn't listed)
- Git

## Open the game in Unity

1. Clone the repository:
   ```bash
   git clone https://github.com/Dhiachairet/unity_adventure_minigame.git
   ```
2. Open **Unity Hub** → **Add** → **Add project from disk** → pick the `unity_adventure_minigame` folder.
3. Click the project to open it with Unity **2022.3.62f3**.
   The first launch takes a few minutes while Unity rebuilds the `Library/` folder.
4. In the **Project** window, open `Assets/Scenes/MainMenu.unity` (double-click).
5. Press **Play** ▶ at the top of the editor.

> If the game starts in another scene or the screen is empty, check that the open scene is `MainMenu`.

## Controls

| Key | Action |
|---|---|
| Arrow keys / WASD | Move |
| Space | Attack |

## Scenes

`MainMenu` → `Room1` → `Room2` → `Room3` → `Victory` (or `GameOver` if the player dies).

## Build an executable (optional)

**File → Build Settings** → pick the platform (Windows / Linux / Mac) → **Build**.

## Project report

`Rapport_Path_of_the_Knight.docx` is the project report (in French).
