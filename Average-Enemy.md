# Overview
This component will control the Average Enemy. Based on [Combat Design](https://github.com/AlexisBliesener/MI498_UEProject/wiki/Combat-Design)

## How to Edit
The Average Enemy blueprint is located in the `Enemies/AverageEnemy` folder and is called `BP_AverageEnemy`

## Variables (All variables are inside the `Default` category)
### `Debug`:
- Check this if you want to see the distance of AttackStartDistance or AttackPerformDistance. 
### - **Health**
- `Max Health` _**(Editable/Shown only in the default blueprint)**_
  - The max amount of health the player will have
### - **Weapon**
- `Weapon Blueprint` _**(Editable/Shown only in the default blueprint)**_
  - The weapon blueprint for the enemy 
- `DamagePrimaryWeapon`: 
  - Damage amount for the pistol 
- `AttackCooldown`
  - The cooldown time between each shot
### - **Combat**
- `AttackStartDistance`:
     - This is the range when enemy start to start the attacking behavior. For example, if this player is in this distance, that means the enemy sees the player and it will move towards the player 
- `AttackPerformDistance`:
     - This is the range when the enemy starts to perform the attack (Shooting the pistol). Usually is less than the AttackStartDistance. So the enemy can get closer to the player and then ATTACK! 
- `PatrolRadius`:
     - The radius to generate a random patrol point around the spawn point of the enemy.
## Debugging 

<img width="1329" height="811" alt="image" src="https://github.com/user-attachments/assets/bac08f99-25d3-43c3-bbec-7c4911faa976" />


- **`AttackStartDistance`**: YELLOW Circle (If the player is within this range, the enemy will move toward the player until it reaches the AttackPerformDistance and then start shooting)
- **`AttackPerformDistance`**: RED Circle 
