# Objective

Well as soon as you spawn assuming we ported all the sprites well when i made this wiki, your goal is to reach the end which should look like a portal or a door, depending on the level, or depending on our lead artist and only artist jan on how she ports it.

# Controls

"w" for jump or "space" or arrow key up same as "a" and "d" with their respective bindings, E is to interact with the goal , escape to leave, shift buttons for dash

# Game Elements and Mechanics

This is where the codey part lingers in so if you are just interested in the game you can go ahead and start playing

## Player (phys::DynamicBody);

its self explanatory at this point, i had rules set for this boi, movement speed, jump vel and gravity, with states that could be position, velocity and this player bools m_onGround (if they are on the ground touching) and current ground platform

the purpose of this is to allow its jumps so you dont get to double jump, and falling platforms get to fall and traps that get to kill you

## Platforms (phys::PlatformBody, Tile visual):
Levels are composed of various types of platforms defined in PhysicsTypes.hpp (phys::bodyType enum):

### solid: 
Standard impassable block.

### platform: 
One-way platform; can be jumped through from below and landed on top. Player can press 'Down' to drop through. (weirdly enough in testing i have tried down yet, this may be edited later when i have tested for this case, because this got left alone)

### conveyorBelt: 
Moves the player horizontally when standing on it.

### moving: 
Platforms that oscillate along a defined axis, distance, and duration.

### falling: 
Starts falling after a delay when the player touches it.

### vanishing: 
Periodically fades in and out, becoming solid or non-solid. Phasing is based on ID (even/odd) and a global timer. the timing on this is weird, but i made it so that it only becomes none solid when the pink really goes gone, not when it goes to vanish

### spring: 
Launches the player much higher than a normal jump. specifically 2x the player jump, i never made this editable on the level manager, despite my design lead (zeann and geebees(gian)) wanting to, sorry guys lol

### trap: 
Kills the player on contact, resulting in a game over or retry.

### goal: 
Objective tile. Interacting with it (pressing 'E') advances to the next level or wins the game.

### interactible: 
Special platforms that can change their state or affect other platforms (identified by linkedID) when interacted with. 
Examples:
Change self to none (disappear).
Change linked platform to none or restore it from none.
Can be oneTime or have a cooldown.

### portal: 
Teleports the player to another portal with the same portalID. teleportOffset in the JSON defines the exit position relative to the target portal.

### none: 
Empty space, often a state for platforms that have been removed or deactivated.

# Levels (LevelData, LevelManager);

the json loaders, the separate json has their id, it doesn't load on the file but the id we give them at the very start

LevelManager as a whole handels the files, parsing the platform datas, where the player spawns, the generic background and man more related to the level, so aside from maincpp and collisions system this was also a pain to code

# User Interface (UI)

this is on the gamestate enum found on various files, level manager and maincpp

we have main menu, settings, screen states (winning, falling out, dying and many more) for debug sake i do have it displayed as always on the top, but ill make sure to remove it when the final build happens, i will also leave the branch to when the debugger was active or you can fork this and make your own, you decide