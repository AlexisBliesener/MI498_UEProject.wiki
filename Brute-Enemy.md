### [THIS WILL BE UPDATED SOON TO MOVE ALL VARIBLES INTO `BP_Brute`] 
# Overview
This component will control the Brute Enemy. Based on [High Concept Document](https://docs.google.com/document/d/1y7TXF8hWoRVUnCY0O7IiF8TwYakI8iQo/edit)

## How to Edit
The Brute Enemy blueprint is located in the Enemies/Brute folder and is called BP_Brute 

## Variables 
### Health
- Max Health
  - The max amount of health the brute will have
### Weapon
- Weapon Blueprint 
  - The weapon blueprint for the enemy 

## How to Change the damage amount for this enemy? 
To change the damage amount go to `Content\Weapons\BP_Punch.uasset` and then `weapon base` and `damage` 

## How to Change the knockback amount for this enemy? 
To change the damage knockback go to `Content\Weapons\BP_Punch.uasset` and then `combat` and `Knockback Strength`

## How to Change AI settings for this enemy? 
Go to `Content\AI\StateTrees\AverageEnemy\ST_Brute.uasset` 

<img width="484" height="192" alt="image" src="https://github.com/user-attachments/assets/b24979db-c04a-4cef-857a-4dce17e20b06" />

- **AttackRange**: This is when the enemy starts to attack the player (Chase the player)
- **bIsPlayerInRange**: IGNORE IT PLEASE 
- **DistanceToPlayer**: IGNORE IT PLEASE 2
- **MoveCloseToPlayer**: How close the enemy needs to be before it starts performing an attack [in this case, PUNCHING THE PLAYER]
- **AttackDelay**: The time between each attack [in this case, the delay between punches]
