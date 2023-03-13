# Environment Scripts
The environment scripts are contained in the Assets/Scripts/System_Scripts and Assets/Scripts/Interactable_Scripts. These contain the scripts for the goggles system, the interactable objects, sounds and items.

## System Scripts

### Goggles.cs
Contains:
- A list of game objects that are seen with goggles on.
- A list of game objects that are seen without goggles on.
- On Start(), finds all of these various game objects.
- When the specific button is pressed, switches the mesh rendering of the necessary objects.

### Checkpoint.cs
Contains:
- An initialization that finds Tony in the scene.
- A trigger function that calls SavePlayerState and SaveTonyState when player passes through.
- SavePlayerState saves player position and health.
- SaveTonyState saves tony's position and aggression.
- LoadPlayerState loads the player position and health.
- LoadTonyState loads tony position and aggression.