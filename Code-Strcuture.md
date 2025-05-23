

So this is mostly for my slaves of labor to help them debug since a certain someones really wants to port to 3.0.1 :'), goodluck to you two

so before i start none of these make sense since i jumble around my code, i tend to add things alot to main cpp where i shouldve added a seperate header for it but i digress

# main.cpp


Manages game states (enum class GameState: MENU, PLAYING, etc.).
Handles the main game loop (event polling, updates, rendering).
Processes SFML window events for input.
Initializes and manages global objects like LevelManager, playerBody, bodies (platform list), tiles (visuals).
Contains player input logic, movement updates (applying gravity, horizontal speed, jump).
Updates platform states (moving, falling, vanishing, interactibles).
Calls CollisionSystem::resolveCollisions.
Manages SFML views (mainView for game world, uiView for UI elements).
Handles audio (music and sound effects) playback.
Renders all game objects and UI.

# Player.hpp (phys::DynamicBody class):


Defines the player's physical properties: position, velocity, last position, width, height.
Tracks player state: m_onGround, m_groundPlatform, m_isTryingToDrop, m_tempIgnoredPlatform.
Managed mostly by main.cpp and updated by CollisionSystem.


# PlatformBody.hpp (phys::PlatformBody class):


Represents all physical entities in the level that the player can interact with (platforms, traps, goals, etc.).
Properties: id, position, size, type (phys::bodyType), falling state, surfaceVelocity (for conveyors), portalID, teleportOffset.
Provides an AABB (getAABB()) for collision detection.


# Tile.hpp (Tile class):


SFML Drawable and Transformable class used for the visual representation of PlatformBody objects.
Handles its own falling animation logic (startFalling, update related to visual falling and m_hasFallen state).
Its color is typically set based on the PlatformBody's bodyType.


# CollisionSystem.hpp/.cpp (phys::CollisionSystem class):


Contains static methods for physics calculations.
resolveCollisions(): Iteratively resolves collisions between a DynamicBody (player) and a list of PlatformBody objects within a given deltaTime. It updates player position and velocity based on collisions.
sweptAABB(): Performs a Swept Axis-Aligned Bounding Box check to find the time of impact (TOI) and axis of collision between a moving body and a static platform.
Handles logic for one-way platforms and basic collision response (stopping velocity along the collision normal).


# LevelManager.hpp/.cpp (LevelManager class):

Responsible for loading level data from JSON files using RapidJSON.
parseLevelData(): Interprets the JSON structure to populate LevelData.
Manages level transitions (fading out, loading screen display, fading in).
Keeps track of the current level number and max levels.
Provides utility stringToBodyType() to convert JSON type strings to phys::bodyType enums.


# PhysicsTypes.hpp:


Defines the crucial phys::bodyType enum, which dictates the behavior and interaction logic for all platforms in the game.


# Optimizer.hpp (math::easing and math::lerp):


A collection of Robert Penner's easing functions (linear, exponential, cubic, quadratic, sine) for smooth interpolations. (i added the link to him where i based the skeleton for this project, well whats left with todays update is a fragment of the past)
Used for animations like moving platform movement (sineEaseInOut) and vanishing platform alpha changes.
Comments in the file itself indicate "this has gone kaput and i will not be using this until further notice". However, main.cpp does use these functions for moving platforms and vanishing platform alpha.
