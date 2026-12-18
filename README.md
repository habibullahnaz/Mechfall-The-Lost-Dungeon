Mechfall: The Lost Dungeon
Unity Language Art

⚔️ About The Game
Mechfall: The Lost Dungeon is a 3D Action RPG developed in Unity.

Players explore a stylized, "techno-dungeon" open world, battling mechanical enemies and uncovering secrets. The game combines hack-and-slash combat with exploration elements, featuring high-fidelity lighting and custom assets created in Blender.

The game has two gameplay levels with distinct environments. This semester-project adaptation adds a separate result scene, progress HUD, session checkpoints and improved restart handling. Local Unity play testing is required.

✨ Key Features
Action-RPG Combat: Engage in strategic battles against various enemy types.
Melee Bots: Close-range mechanical spiders and warriors.
Ranged Turrets: Long-distance energy shooters that require dodging.
Exploration Loop: Navigate the open world to find paths, collect Health Packs for survival, and gather Coins to track your score.
Live Animated Menu: A fully animated 3D main menu scene with dynamic camera movements and lighting.
High-Quality Visuals:
Custom 3D models modeled in Blender.
Atmospheric lighting and post-processing effects.
Immersive sound effects for combat and ambience.
📸 Gallery
The Main Menu
Screenshot 2025-04-20 170520

*Features a live 3D background with animated characters.*
Dungeon Combat
Screenshot 2025-09-14 142652

*Facing off against heavy mech enemies in the dungeon depths.*
Exploration & Loot
Screenshot 2025-09-14 142635

*Fighting through waves of enemies to collect coins and health.*
Environment Design
Mythical_Dungeons

*Isometric view of the level design, showcasing stairs and lighting.*
🕹️ Controls
Key	Action
W, A, S, D	Movement
Left Click	Attack / Slash
Space	Dash / Dodge
Left Shift	Sprint
Walk over pickups	Automatically collect coins or healing items
Esc	Pause Menu
🛠️ Tech Stack
Engine: Unity 6 (6000.0.28f1)
Code: C#
Modeling: Blender (for custom assets)
🚀 Installation
Extract this project (or clone the actual repository).
Open Unity Hub and add the folder containing Assets, Packages and ProjectSettings.
Use Unity 6000.0.28f1, the original project version. Install Windows Build Support if needed.
Let Unity import the project and resolve packages. Open Assets/Game/MainMenu.unity, then press Play.
File > Build Profiles > Windows: verify MainMenu, GameLevel01, GameLevel02 and GameResult are enabled in that order. Build to a separate folder, then test the executable outside Unity.
Semester adaptation
GameResult.unity: dedicated victory/defeat scene with the original animated menu background, result sprites, restart/menu buttons and final run statistics.
GameSession.cs: session statistics and checkpoint restoration across scenes.
GameManager.cs: guarded end-of-run and level-transition flow; pause-safe restart.
GameUI_Manager.cs: HUD with level, timer, defeated enemies, active enemies and objective.
Spawner.cs: counts defeated spawned enemies once, preserving encounter UnityEvents.
Teleport.cs: guards against duplicate transitions.
Health.cs and PickUp.cs: clamped health and duplicate pickup protection.
MainMenuManager.cs: controls guide and explicit button wiring.
Original project, Nanobot’s Enigma: The Techno Dungeon, by Priyank Solanki (MIT license; see LICENSE). This repository is an adaptation of that work, not an original from-scratch game. The original Project Little Adventurer artwork and other bundled assets retain their own notices and applicable licenses; verify their redistribution terms before publishing. The semester-project modifications were prepared with AI assistance and should be reviewed, tested and understood by the submitting student.
