# Handoff — Unity Learn "2D Adventure Game: Robot Repair" via MCP

## Goal
Build the Unity Learn course in this project, tutorial by tutorial, using the Unity MCP tools.
Course (spec): https://learn.unity.com/course/2D-adventure-robot-repair?version=6.3
Tutorial URLs: `https://learn.unity.com/course/2D-adventure-robot-repair/unit/<unit>/tutorial/<slug>?language=en&version=6.3`
— fetch each tutorial page before implementing it (use the web-fetch agent).

## Outline (6 units, 26 tutorials)
| Unit (slug) | Tutorials (slug) |
|---|---|
| 1 player-character-and-movement | Welcome-to-2D-Adventure-Game, set-up-a-2d-player-character, create-a-basic-2d-gameplay-environment, NEW-create-input-actions-for-player-character-movement, make-your-game-frame-rate-independent |
| 2 game-environment-and-physics | design-and-paint-your-game-tilemap, create-decorative-objects-using-sprites, NEW-implement-object-collisions-for-your-2d-game, set-up-tilemap-collision |
| 3 health-system | set-up-a-basic-health-system, create-a-health-collectible-using-triggers, check-character-health-before-destroying, add-damage-zones-to-decrease-health-static-hazards |
| 4 characters-and-interaction-mechanics | add-an-enemy-character, create-2d-sprite-animations, play-animations-based-on-game-data, implement-projectiles-for-the-player, configure-projectiles-to-affect-the-enemy |
| 5 game-ui-and-game-loop | create-a-health-display-with-ui-toolkit, display-character-health-on-the-ui, display-character-dialogue-using-raycasting, close-the-core-game-loop |
| 6 enhance-your-game | implement-a-dynamic-camera, add-game-audio, create-2d-particle-effects, extra-things-to-add |

Final game: Input System movement, tilemap + collisions, health collectible / damage zones,
enemies with Animator/Blend Tree, projectiles that fix robots, UI Toolkit health bar, NPC dialogue
via raycast, GameManager win/lose loop, Cinemachine camera, audio, particles.
Controls: arrows move, C fire, X talk.

## Environment
- Unity 6.6 (`6000.6.10f1`) on Linux — course targets 6.3, any Unity 6 works.
- Project: `/home/mo3taz/learning/game_dev/AdventureGame` (Universal 2D template).
- Active Input Handling: new Input System only (course uses Input Actions — keep it).
- Previous lab project (done separately): `../TP_Unity`.
- Load the `unity-mcp-skill` skill before using MCP tools.

## Setup still to do by the user (check before building)
1. Open the project in Unity Hub (Projects > Add > Add project from disk).
2. Install MCP for Unity: Package Manager > + > Install package from git URL >
   `https://github.com/CoplayDev/unity-mcp.git?path=/MCPForUnity#main`.
   Window > MCP for Unity: Transport **Stdio**, select client **Claude Code** > Configure.
   (Registers `UnityMCP` for Claude sessions started in this folder only.)
3. Import the Asset Store package "2D Adventure Game: Robot Repair"
   (https://assetstore.unity.com/packages/essentials/tutorial-projects/unity-learn-2d-adventure-game-robot-repair-271239)
   via Package Manager > My Assets. Assets land in `Assets/_2DAdventureGame`.
   Course then says to delete the other template files under Assets (not Packages).
4. Start Claude in this folder; `/mcp` must show `UnityMCP` connected.

## Working rules
- Follow the tutorial order; after each tutorial: `read_console` for errors, save the scene.
- Use the Ruby's Adventure asset theme unless the user picks Sugar Land or Ducko.
- The user is learning: briefly explain each step.
