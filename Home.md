# Celestial Speedrun Wiki

## 1. Introduction
Welcome to the Celestial Speedrun Wiki! Im Jecer, or call me jess in short, i tend to confuse the word "sir" as me being called so i tend to lock into jess, anyways... Celestial Speedrun is a 2D platformer game developed in C++ using the SFML library for graphics, audio, and input, with CMake as the build system. The game challenges players with intricate levels, various platform types, and fast-paced gameplay

This wiki provides information on the game's structure, how to build and play it, understand its codebase for future users, and design levels so you can create your own design, and learn to understand how the Json file is structured along the way.

## 2. Getting Started

### 2.1. Prerequisites

You need Cmake, Sfml Version 2.6.1 is what I mainly code in but geebee-dlac(gian) has his own plans for 3.0.1 so this wiki might be edited later, a compiler mingw, clang, g++ whatever rocks your boat. 

### 2. Building the Game (General CMake Steps)

Now if your a terminal git enjoyer like me you can always clone the repo the cool way, by running to your terminal and type these lines 

Step 1:
> git clone https://github.com/geebees-dlac/Celestial-Speedrun.git
> cd Celestial-Speedrun
> "Create the Build Directory"
> mkdir build
> cd build

Step 1 (alternative)
> download the release (god knows if it happens, but you can copy the src and assets one by one if i dont release one)

Step 2:
Configure with Cmake
> once the repo loads in your vscode with your proper requirements set, a popup will automatically load asking you for the handler for your cmake files or compiler idk but you click what you need

Step 3: Compile

Step 4: Run

theres always an issue on font loading for mac that i never got around on so what you do is go to your terminal and run this
"cd /Users/"your_user_name"/Desktop/Celestial-Speedrun/build/bin"
and then this "./main"

this assumes you made it on main else you have to find it manually using the vscode, go build, bin, main, open in finder, hold options, you will see a file path, right click, copy filepath, cd then ctrl paste and then the second command

im assuming you are reading these important steps else it wont work, or you are using windows which is superior :'') so this part is not needed for you 

## 3. Gameplay Overview

### 3.1. Objective

Well as soon as you spawn assuming we ported all the sprites well when i made this wiki, your goal is to reach the end which should look like a portal or a door, depending on the level, or depending on our lead artist and only artist jan on how she ports it.

### 3.2. Controls

"w" for jump or "space" or arrow key up same as "a" and "d" with their respective bindings, E is to interact with the goal , escape to leave, shift buttons for dash

### 3.3. Game Elements and Mechanics

This is where the codey part lingers in so if you are just interested in the game you can go ahead and start playing

### Player (phys::DynamicBody);

its self explanatory at this point, i had rules set for this boi, movement speed, jump vel and gravity, with states that could be position, velocity and this player bools m_onGround (if they are on the ground touching) and current ground platform

the purpose of this is to allow its jumps so you dont get to double jump, and falling platforms get to fall and traps that get to kill you

### Platforms (phys::PlatformBody, Tile visual):
Levels are composed of various types of platforms defined in PhysicsTypes.hpp (phys::bodyType enum):

solid: Standard impassable block.

platform: One-way platform; can be jumped through from below and landed on top. Player can press 'Down' to drop through. (weirdly enough in testing i have tried down yet, this may be edited later when i have tested for this case, because this got left alone)

conveyorBelt: Moves the player horizontally when standing on it.

moving: Platforms that oscillate along a defined axis, distance, and duration.

falling: Starts falling after a delay when the player touches it.

vanishing: Periodically fades in and out, becoming solid or non-solid. Phasing is based on ID (even/odd) and a global timer. the timing on this is weird, but i made it so that it only becomes none solid when the pink really goes gone, not when it goes to vanish

spring: Launches the player much higher than a normal jump. specifically 2x the player jump, i never made this editable on the level manager, despite my design lead (zeann and geebees(gian)) wanting to, sorry guys lol

trap: Kills the player on contact, resulting in a game over or retry.

goal: Objective tile. Interacting with it (pressing 'E') advances to the next level or wins the game.

interactible: Special platforms that can change their state or affect other platforms (identified by linkedID) when interacted with. Examples:
Change self to none (disappear).
Change linked platform to none or restore it from none.
Can be oneTime or have a cooldown.

portal: Teleports the player to another portal with the same portalID. teleportOffset in the JSON defines the exit position relative to the target portal.

none: Empty space, often a state for platforms that have been removed or deactivated.

### Levels (LevelData, LevelManager);

the json loaders, the separate json has their id, it doesn't load on the file but the id we give them at the very start

LevelManager as a whole handels the files, parsing the platform datas, where the player spawns, the generic background and man more related to the level, so aside from maincpp and collisions system this was also a pain to code

### User Interface (UI)

this is on the gamestate enum found on various files, level manager and maincpp

we have main menu, settings, screen states (winning, falling out, dying and many more) for debug sake i do have it displayed as always on the top, but ill make sure to remove it when the final build happens, i will also leave the branch to when the debugger was active or you can fork this and make your own, you decide

## 4. Code Structure

So this is mostly for my slaves of labor to help them debug since a certain someones really wants to port to 3.0.1 :'), goodluck to you two

so before i start none of these make sense since i jumble around my code, i tend to add things alot to main cpp where i shouldve added a seperate header for it but i digress

### main.cpp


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

### Player.hpp (phys::DynamicBody class):


Defines the player's physical properties: position, velocity, last position, width, height.
Tracks player state: m_onGround, m_groundPlatform, m_isTryingToDrop, m_tempIgnoredPlatform.
Managed mostly by main.cpp and updated by CollisionSystem.


### PlatformBody.hpp (phys::PlatformBody class):


Represents all physical entities in the level that the player can interact with (platforms, traps, goals, etc.).
Properties: id, position, size, type (phys::bodyType), falling state, surfaceVelocity (for conveyors), portalID, teleportOffset.
Provides an AABB (getAABB()) for collision detection.


### Tile.hpp (Tile class):


SFML Drawable and Transformable class used for the visual representation of PlatformBody objects.
Handles its own falling animation logic (startFalling, update related to visual falling and m_hasFallen state).
Its color is typically set based on the PlatformBody's bodyType.


### CollisionSystem.hpp/.cpp (phys::CollisionSystem class):


Contains static methods for physics calculations.
resolveCollisions(): Iteratively resolves collisions between a DynamicBody (player) and a list of PlatformBody objects within a given deltaTime. It updates player position and velocity based on collisions.
sweptAABB(): Performs a Swept Axis-Aligned Bounding Box check to find the time of impact (TOI) and axis of collision between a moving body and a static platform.
Handles logic for one-way platforms and basic collision response (stopping velocity along the collision normal).


### LevelManager.hpp/.cpp (LevelManager class):

Responsible for loading level data from JSON files using RapidJSON.
parseLevelData(): Interprets the JSON structure to populate LevelData.
Manages level transitions (fading out, loading screen display, fading in).
Keeps track of the current level number and max levels.
Provides utility stringToBodyType() to convert JSON type strings to phys::bodyType enums.


### PhysicsTypes.hpp:


Defines the crucial phys::bodyType enum, which dictates the behavior and interaction logic for all platforms in the game.


### Optimizer.hpp (math::easing and math::lerp):


A collection of Robert Penner's easing functions (linear, exponential, cubic, quadratic, sine) for smooth interpolations. (i added the link to him where i based the skeleton for this project, well whats left with todays update is a fragment of the past)
Used for animations like moving platform movement (sineEaseInOut) and vanishing platform alpha changes.
Comments in the file itself indicate "this has gone kaput and i will not be using this until further notice". However, main.cpp does use these functions for moving platforms and vanishing platform alpha.


## 5. Level Design

if your looking where the json files are located the Levels are defined in JSON files located in assets/levels/ (e.g., level1.json). and etc etc ( i might add another feature since i add the title names in the level, to phase out the name when the game starts, so this might get edited out but if it isnt this will stay here forever lol)

### 5.1 sample json file structure

{
  "levelName": "Descriptive Name",
  "levelNumber": 1, // Integer ID
  "playerStart": { "x": 100, "y": 100 },
  "backgroundColor": { "r": 20, "g": 20, "b": 40, "a": 255 }, // Optional 'a'
  "platforms": [ /* Array of platform objects */ ],
  "movingPlatformDetails": [ /* Optional: Array of details for 'moving' platforms */ ],
  "interactiblePlatformDetails": [ /* Optional: Array of details for 'interactible' platforms */ ],
  "portalPlatformDetails": [ /* Optional: Array of details for 'portal' platforms */ ]
}

also take note this block placement works the same as a the coordinate system except the y values are inverted, more or less geometry dash, dont ask me why its inverted, i know theres a proper explanation for that and i already know what, but i dont know how to explain it lol

### 5.2 common platform Properties

so each object in the platform array has

id (unsigned int): Unique identifier for the platform. (can also used these to link states on different blocks)

type (string): Type of platform (e.g., "solid", "platform", "moving", "goal"). See phys::bodyType for all types.

position (object): { "x": float, "y": float } for the top-left corner.

size (object): { "width": float, "height": float }.

surfaceVelocity (object, optional): { "x": float, "y": float } for conveyorBelt type.

initiallyFalling (boolean, optional): true if a falling platform should start in its falling state (though current logic uses player contact). the reason this even exist is i want falling tiles but it seems i cant add more since im on time crunch and my migrator might go mad for the nth time that i keep having massive overhauls lol

### 5.3 Special Specific Platforms

since some of these need more properties i have list all of them below for my future level creators :)

### movingPlatformDetails (for type: "moving"):
id: Matches a platform ID in the main platforms array.
startPosition: { "x": float, "y": float } - The anchor point for movement.
axis (char): 'x' or 'y' for movement direction.
distance (float): Max distance to move from the anchor in one direction.
cycleDuration (float): Time in seconds for a full back-and-forth cycle.
initialDirection (int): 1 or -1, defining the starting movement direction along the path.


### interactiblePlatformDetails (for type: "interactible"):
id: Matches a platform ID.
interactionType (string): e.g., "changeSelf".
targetBodyTypeStr (string): The bodyType the platform changes to (e.g., "none", "solid").
targetTileColor (object, optional): { "r":int, "g":int, "b":int, "a":int } - Color after interaction.
hasTargetTileColor (boolean): Auto-detected if targetTileColor is present.
oneTime (boolean): If true, interaction works only once.
cooldown (float): Cooldown in seconds before it can be interacted with again (if not oneTime).
linkedID (unsigned int, optional): ID of another platform to affect.


### portalPlatformDetails (for type: "portal"):
id: Matches a platform ID.
portalID (unsigned int): Links this portal to another with the same portalID. This is distinct from the platform's main id.
offset (object): { "x": float, "y": float } - Player's position offset relative to the target portal upon teleporting.

## 6. InDepth Guide on CollisionSystem

i dread this section, 2 weeks of painstaking learning for this

lets set some ground information before i go to the depths of logic that i hope one day i understand myself

### Swept AABB: 

Detects if a moving rectangle (player) will collide with a static rectangle (platform) over a time interval. It calculates the "Time of Impact" (TOI).

### Iterative Resolution: 
resolveCollisions attempts to resolve collisions multiple times within a single physics step (TIME_PER_FIXED_UPDATE). In each iteration:
> It finds the earliest collision using sweptAABB against all relevant platforms.

> Moves the player to the point of impact.

> Applies a response (e.g., zeroing velocity on the collision axis).

> Reduces the remaining time for the physics step and continues if time is left.

### One-Way Platforms: 
Special logic in resolveCollisions for platforms of type phys::bodyType::platform. Allows passing through from below but landing on top. Checks player's vertical velocity and relative positions. The JUMP_THROUGH_TOLERANCE allows for slight overlaps.

### Depenetration: 
If a collision occurs with a very small TOI (or if objects are already overlapping), a small "nudge" (DEPENETRATION_BIAS) is applied to separate the objects.

###Dropping Through Platforms: 
If playerBody.isTryingToDropFromPlatform() is true and the player is on a platform type, that specific platform is temporarily ignored for collision.

### 6.2 Level Transitions and The Loading Screens

as the file name suggest if you have devled deep onto this project its handled by LevelManager

so my thought process here is whe a level load is requested (requestLoadLevel, requestLoadNextLevel, etc.):

it goes through these 7 states

> Sets state to FADING_OUT. m_fadeOverlay alpha increases.

> Once fully faded, state becomes LOADING.

> Appropriate loading screen image is loaded (m_generalLoadingScreenPath, etc.).

> performActualLoad reads and parses the JSON level file.

> setupLevelAssets (in main.cpp) is called to create game objects from LevelData.

> State becomes FADING_IN. m_fadeOverlay alpha decreases.

> Once fully faded in, state is NONE (transition complete) and gameplay resumes.

### 6.3 Game state Management

just an explanation of the enum class in the maincpp, self explanatory but i have to be concise and inclusive for everything or else i get a earful from my leader :(

MENU: Main menu interaction.
SETTINGS: Settings screen.
CREDITS: Credits screen.
PLAYING: Core gameplay loop.
TRANSITIONING: LevelManager is handling a level load/transition.
GAME_OVER_WIN: Player has completed all levels.
GAME_OVER_LOSE_FALL: Player fell off the map.
GAME_OVER_LOSE_DEATH: Player hit a trap.

Note that: The main game loop in main.cpp switches behavior based on currentState.

### 6.4 Audio System

sf::Music for background music (menuMusic, gameMusic) - streamed.
std::map<std::string, sf::SoundBuffer> to store sound effect buffers.
sf::Sound (sfxPlayer) to play sound effects from the buffers.
Volume is controlled by gameSettings.musicVolume and gameSettings.sfxVolume.
Paths to audio files are defined as constants.

### 6.5 Rendering 

SFML's RenderWindow is used. (and im afraid this will change on 3.0.1, i have never touched the documentation and never will, mind you 3.0.1 released december, 5 months before the announcement of the project, and no proper guide in youtube was made, nor a proper book, so i never studied 3.0.1 :)

### Two main views:

### uiView: 
For static UI elements (menus, debug text), mapped to LOGICAL_SIZE.

### mainView: 
For the game world, centered on the player (with an offset) and also using LOGICAL_SIZE. Viewport is adjusted to maintain aspect ratio on different screen resolutions.

### In PLAYING state:

Background is cleared with currentLevelData.backgroundColor.
Tiles are drawn (if their alpha > 0 and not m_hasFallen).
playerShape (a sf::RectangleShape) is drawn at the player's position.
Debug text is drawn using uiView.

### Tile::draw() 
handles drawing the individual sf::RectangleShape for each tile.
