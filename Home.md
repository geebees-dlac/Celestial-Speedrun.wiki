# Introduction
Welcome to the Celestial Speedrun Wiki! Celestial Speedrun is a 2D platformer game developed in C++ using the SFML library for graphics, audio, and input, with CMake as the build system. The game challenges players with intricate levels, various platform types, and fast-paced gameplay

This wiki provides information on the game's structure, how to build and play it, understand its codebase for future users, and design levels so you can create your own design, and learn to understand how the Json file is structured along the way.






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
