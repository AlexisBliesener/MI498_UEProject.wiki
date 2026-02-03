### [THIS WILL BE UPDATED SOON TO MOVE ALL VARIBLES INTO `BP_AverageEnemy`] 
# Overview
This component will control the Average Enemy. Based on [High Concept Document](https://docs.google.com/document/d/1y7TXF8hWoRVUnCY0O7IiF8TwYakI8iQo/edit)

## How to Edit
The Average Enemy blueprint is located in the `Enemies/AverageEnemy` folder and is called `BP_AverageEnemy`

## Variables 
### Health
- Max Health
  - The max amount of health the player will have
### Weapon
- Weapon Blueprint 
  - The weapon blueprint for the enemy 

## How to Change the damage amount for this enemy? 
To change the damage amount go to `Content\Weapons\BP_Pistol.uasset` and then `weapon base` and `damage`

## How to Change AI settings for this enemy? 
Go to `Content\AI\StateTrees\AverageEnemy\ST_AverageEnemy.uasset` 

<img width="484" height="192" alt="image" src="https://github.com/user-attachments/assets/b24979db-c04a-4cef-857a-4dce17e20b06" />

- **AttackRange**: This is when the enemy starts to attack the player (Chase the player)
- **bIsPlayerInRange**: IGNORE IT PLEASE 
- **DistanceToPlayer**: IGNORE IT PLEASE 2
- **MoveCloseToPlayer**: How close the enemy needs to be before it starts performing an attack [in this case, shooting the pistol]
- **AttackDelay**: The time between each attack [in this case, the delay between pistol shots]
