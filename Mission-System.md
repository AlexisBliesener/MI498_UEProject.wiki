# Overview
This component will control the mission system. Based on [[Mission Overview]]

## How to Edit
The player blueprint is located in the MissionSystem folder and is called BP_MissionController

## Variables
### Mission Controller
- Cloud Spawner
  - Should be found in level, handles after vault explosion, clouds explosions rotations
- Vault Treasure
  - Should be found in level, the treasure in the vault
- Outside Vault door
  - The door that leads into the vault battle room
- Bomb Pieces
  - Bomb piece actors required for Stage One completion
- Vault Door
  - Vault door actor used during Stage Two
- Vault Room
  - Vault room trigger actor used during Stage Three
- Exit Platform
  - Exit platform actor used to complete Stage Three
- Average Enemy
  - Enemy class to spawn for combat waves
- Enemy Spawn Points
  - World actors used as enemy spawn locations
- Exit Cannon
  - The cannon that the player will use to return to their own ship
- Planted Bomb
  - The bomb that will explode the vault
- Ships
  - The Ship blueprints holding all peices of the ships
- Ships to Rotate
  - Ships to rotate to any directions after vault explosion
- Ship Path Back
  - Ships that are needed to get back after vault explosion
- Vault Beacon
  - The beacon that shows where the vault room is
- Stage Three Additional Time
  - How much additional time the player will get to complete stage three, in seconds
- Time in Vault to Collect Single Loot
  - Time that must be spent in the vault to gather one loot
- Time in Between Spawning Enemy Waves
  - Time in between spawning waves of enemies in the vault room

