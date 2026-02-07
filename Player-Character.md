# Overview
This component will control the player. Based on [[Player Design]]

## How to Edit
The player blueprint is located in the Player folder and is called BP_PlayerCharacter

## Variables
### Health
- Max Health
  - The max amount of health the player will have
### Player Character
- Min Ledge Size
  - Distance of the upper trace to detect space above a ledge.
- Max Distance From Ledge
  - Distance of trace to detect walls in front of the player
- Min FOV
  - Camera FOV at no velocity
- Max FOV
  - Camera FOV at max velocity
- FOVCurve
  - Curve that maps velocity to FOV change
- Max Velocity
  - Cap on how fast the player can move
- Max Walk Speed
  - The speed the player will walk
- Pull Up to Ledge Force
  - Upward force applied when pulling up onto a ledge
- Step Forward to Ledge Force
  - Forward force applied to move the player onto the ledge