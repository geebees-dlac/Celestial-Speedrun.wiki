if your looking where the json files are located the Levels are defined in JSON files located in assets/levels/ (e.g., level1.json). and etc etc ( i might add another feature since i add the title names in the level, to phase out the name when the game starts, so this might get edited out but if it isnt this will stay here forever lol)

# sample json file structure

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

# common platform Properties

so each object in the platform array has

id (unsigned int): Unique identifier for the platform. (can also used these to link states on different blocks)

type (string): Type of platform (e.g., "solid", "platform", "moving", "goal"). See phys::bodyType for all types.

position (object): { "x": float, "y": float } for the top-left corner.

size (object): { "width": float, "height": float }.

surfaceVelocity (object, optional): { "x": float, "y": float } for conveyorBelt type.

initiallyFalling (boolean, optional): true if a falling platform should start in its falling state (though current logic uses player contact). the reason this even exist is i want falling tiles but it seems i cant add more since im on time crunch and my migrator might go mad for the nth time that i keep having massive overhauls lol

# Special Specific Platforms

since some of these need more properties i have list all of them below for my future level creators :)

# movingPlatformDetails (for type: "moving"):
id: Matches a platform ID in the main platforms array.
startPosition: { "x": float, "y": float } - The anchor point for movement.
axis (char): 'x' or 'y' for movement direction.
distance (float): Max distance to move from the anchor in one direction.
cycleDuration (float): Time in seconds for a full back-and-forth cycle.
initialDirection (int): 1 or -1, defining the starting movement direction along the path.


# interactiblePlatformDetails (for type: "interactible"):
id: Matches a platform ID.
interactionType (string): e.g., "changeSelf".
targetBodyTypeStr (string): The bodyType the platform changes to (e.g., "none", "solid").
targetTileColor (object, optional): { "r":int, "g":int, "b":int, "a":int } - Color after interaction.
hasTargetTileColor (boolean): Auto-detected if targetTileColor is present.
oneTime (boolean): If true, interaction works only once.
cooldown (float): Cooldown in seconds before it can be interacted with again (if not oneTime).
linkedID (unsigned int, optional): ID of another platform to affect.


# portalPlatformDetails (for type: "portal"):
id: Matches a platform ID.
portalID (unsigned int): Links this portal to another with the same portalID. This is distinct from the platform's main id.
offset (object): { "x": float, "y": float } - Player's position offset relative to the target portal upon teleporting.
