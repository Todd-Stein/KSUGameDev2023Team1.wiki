# Tony Scripts
The tony-specific scripts are divided into 2 separated script files as well as 1 documentation file. Tony.cs, Vision.cs, and AggressionDocumentation.md. These can be found in Assets/Scripts/Tony Scripts.

## Tony.cs
Contains:
* Tony's movement and his patrol routes.
* Tony's hunt mode and its changes to his speed and aggression when hunting.
* His idle and hunt timers when he is idle or hunting.
* A function that increases his aggression when it is called, and changes his speed and listening radius.
* A boolean that is set to true when Tony is hunting.

## Vision.cs
Contains:
* A collider that notifies Tony when the player is in his vision (goggles active).

## AggressionDocumentation.md
Contains a more detailed explanation of how Tony's aggression values work.

## DoorPatrolSwitch.cs
Contains:
* Game Object that references Tony to change his patrol points.
* Game Object that references the next checkpoint and sets it active when the player moves to the next room.
* Turns itself inactive when the player moves to the next room.