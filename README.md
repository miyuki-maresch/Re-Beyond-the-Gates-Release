# Re: Beyond the Gates
A 2D top-down horror mystery game built from scratch in **C#** and **SFML.NET**.

The original version (`v1.0`) was created and submitted for **MultimediaProjekt 1** at **FH Salzburg** (MultiMediaTechnology) and is archived on the official [FH Salzburg Portfolio](https://portfolio.fh-salzburg.ac.at/projects/2026-re-beyond-the-gates). This repository hosts the updated and polished **`v2.0`** release.

## Download & How to Play
1. Go to the [Latest Release](../../releases/latest) and download `Re_BeyondTheGates_v2.0_Windows.zip`.
2. Extract the `.zip` archive to a folder.
3. Keep the Assets folder and all .dll files in the same directory as `ReBeyondTheGatesI.exe`.
4. Double-click `ReBeyondTheGatesI.exe` to launch *(playing in **fullscreen** and with **sound** is recommended)*.

## Controls
* **Move / Sprint:** `WASD` + `Left Shift`
* **Interact** `E` 
* **Advance Dialogue:** `Space`
* **Inventory:** `I`
* **Pause Menu:** `Esc`

---


## Technical Architecture (Built from Scratch in C# / SFML.NET)
The core systems and OOP architecture were built from scratch, expanding on and rewriting basic university course starter templates (`AssetManager`, `Game`, and `Player`).

### Scenes & Scene Management
All rooms and areas in this game were created as their own scene implementing the `IScene` interface, managed and overviewed by a central `SceneManager`:

* **`SceneManager`:** Initializes all scenes and handles transitions between them, tracking the player's current scene and managing the connections between exit coordinates—the points in each scene that trigger a transition into a target scene.
  * `_exits` stores each exit's position together with the scene it belongs to, since both are always needed together. This also makes calling methods such as `AddExit` easier, as the owning scene is directly accessible via the key.
  * The `connections` array maps the link between each exit name and its target scene, so connections do not have to be set manually on every scene transition—reducing the risk of mistakes later on. Exit names themselves are defined as constants in the global `GameConfig` file.
* **`BaseScene`:** An abstract class serving as a blueprint for all scenes and handling logic within them:
  * **`RegisterInteractables`:** Automatically adds any drawable item implementing the `IInteractable` interface to the list of interactable items in the `InteractionManager`. (Items added dynamically later via events are registered manually.)
  * **`UnlockDoor`:** Removes a door from both the `drawables` and `collidables` lists so it is no longer rendered or collidable once unlocked.
  * **Check Exits:** When the player's position overlaps with an exit in a scene, a scene transition is triggered in `SceneManager`. This check is deliberately handled in `BaseScene` rather than the manager so `SceneManager` only handles transitions without needing to know exact player or exit coordinates, avoiding unnecessary data exposure.

### Core Structure & Systems
* **`Game.cs`:** The main class where everything comes together and screen switching (game, inventory, menu, etc.) is managed across distinct lifecycle steps:
  * **`FirstInitialize`:** Runs once at initial startup, setting up everything needed throughout the entire runtime.
  * **`Initialize`:** Called each time a new game is started to reset managers and rebuild each scene.
  * **`NewGame`:** Triggers a hard reset of all game states, including the timer, camera, and dialogues.
  * **`Update`:** Handles runtime screen changes triggered by user input (opening/closing menus, inventory, etc.) by referencing `InputManager`, `SceneManager`, and `CameraController`.
* **`GameConfig`:** Stores all global constants that do not change during runtime (colors, item names, tile size, exit names) so all classes can access them cleanly.
* **`QuestManager` & Progression:** Tracks quest-relevant flags (which hints have been read, whether a quest is started or cleared) and exposes events/actions that other classes subscribe to, acting as a central hub for progression-related outcomes such as which dialogue or ending is triggered.
* **`Interactables` (`BasePickUp`):** Items such as hints (`Books`), unlockable `Doors`, `Keys`, and `QuestItems` inherit from `BasePickUp`, which defines interaction and usage logic. `Door` checks whether the required key is in the player's inventory and fetches the matching dialogue from `DialogueText`.
* **`Spirits` (`BaseEntity`):** All three spirit NPCs inherit from `BaseEntity` (which defines sprites, textures, and interfaces for collision, drawing, and interaction) and subscribe independently to `QuestManager` events to trigger their corresponding dialogue reactions.
* **Camera Movement:** Calculates the distance between the player and screen edges using scene and view dimensions. The camera stays centered until the player moves within two tiles of the viewport edge, then follows the player smoothly until the scene border aligns with the screen border.


## Playtesting & `v2.0` Improvements
* **Dialogue & Timer Balance:** Paused the countdown timer while dialogue boxes are active so players aren't penalized for reading, while tightening total run time from 5 to 4 minutes to preserve tension.

* **State & Input Safeguards:** Fixed a bug where spirit dialogues could be re-triggered mid-conversation, disabled the `Continue` button before a run starts, and allowed closing the inventory with both `I` and `Esc`.

* **Resolution Scaling & Signposting:** Implemented automatic fullscreen scaling for high-resolution displays and added visual hazard tiles to clearly mark blocked paths.

## Source Code Availability
This repository hosts the playable release build and architectural documentation. Source code is kept private, but private access can be provided upon request.

---

## Credits & Third-Party Assets
Created by **Miyuki Vanessa Maresch** at **FH Salzburg**.

* **Art & Pixel Assets:** Created by Miyuki Vanessa Maresch using [Pixelorama](https://pixelorama.org/)
* **Kagura Suzu Samples:** [`fumikomidori`](https://github.com/fumikomidori) — [MIT License](THIRD-PARTY-LICENSES.txt)
* **Background Music (*Haunted Lullabies of Japan BGM Vol. 1*):** [`Atelier Magicae`](https://ateliermagicae.itch.io/) — [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) (see [THIRD-PARTY-LICENSES.txt](THIRD-PARTY-LICENSES.txt))
* **Additional Sound Effects & Music:** [Pixabay](https://pixabay.com)
* **Typography:** *Cutive Mono*, *Kaisei HarunoUmi*, *Lacquer* and *Nanum Brush Script* via [Google Fonts](https://fonts.google.com/) — [SIL Open Font License 1.1](THIRD-PARTY-LICENSES.txt)
