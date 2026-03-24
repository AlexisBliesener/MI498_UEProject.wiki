
# Overview
This component will control the Swinging Enemy. Based on [Combat Design](https://github.com/AlexisBliesener/MI498_UEProject/wiki/Combat-Design)

## Behaviour: 
- He will swing until he sees a player wihtin `AttackStartDistance`. He will jump to the highest ground and the furthest point from the player ([Example](#example)) and then he will throw a bomb every `AttackCooldown` seconds. If the player tries to get closer to the enemy `Chase Range` then it will start following the player until it reaches `Melee Range` and then it will attack her (knife) 😓. If the enemy was chasing the player and the player was able to get out of the chase range then the enemy will stop following the player and wait `Wait Before Return to Swing` seconds and then the enemy will go back to swinging again! ([Example2](#example-2)) 

## How to Edit
The Swinging Enemy blueprint is located in the `Enemies/SwingingEnemy` folder and is called `BP_SwingingEnemy`

## Variables (All variables are inside the `Default` category)
### `Debug`:
- Check this if you want to see the distance of AttackStartDistance or Chase Range or Melee Range.
### - **Swinging**
- `Swing Thrust Force`: 
	- This is how much force to make the swinging enemy SWING
- `Draw Debug Swinging`: 
	- Check this if you want to see the distance of Cable Length and Max Swing Angle Degrees
- `Cable Length`: 
	- How long the cable is from the swing center
- `Max Swing Angle Degrees`: 
	- maximum angle the enemy can swing
- `Rope Shoot Speed`: 
	- Speed of shooting the rope when the enemy goes back to swinging 
- `Rope Reel Speed`: 
	- fpeed of pulling the enemy up after the rope hits
- `Start at Max Angle`: 
	- if we want the enemy starts at the top of the swing curve (Called on begin play once)
- `Start on Right Side`: 
	- If `Start at Max Angle` then do we want them start from the right side or left?
### - **Weapon**
- `Weapon Blueprint` _**(Editable/Shown only in the default blueprint)**_
  - The weapon blueprint for the enemy 
- `Launch Speed Bomb`: 
	- How fast the bomb is thrown
- `Knife Attack Damage`: 
	- Knife damage
- `Knife Attack Radius`: 
	- How big the knife radius is
- `Explosion Radius`: 
	- How big the explosion radius is for the bomb 
- `AttackCooldown`
  - The cooldown time between each throw
- `DamagePrimaryWeapon`: 
  - Damage amount for the Bomb
### - **Drops**
- `PercentChanceOfHealthDrop` 
  - The percent chance of health drop
### - **Health**
- `Max Health` _**(Editable/Shown only in the default blueprint)**_
  - The max amount of health the enemy will have
### - **Combat**
- `Melee Range`: 
	- if the player is inside this range the enemy will stab the player (it should be less than the chase range)
- `Melee ZTolerance`: 
	- vertical tolerance for melee checks
- `Wait Before Return to Swing`: 
	- How long does the enemy wait before go back to swinging? (when the player gets out of `AttackStartDistance` then the enemy will wait this time before going back to swinging)
- `Chase Range`: 
   - if the player is not in melee range, the enemy will chase the player inside this range. 
   - if player leaves Chase Range but is still inside `AttackStartDistance` then the enemy will throw bombs.
- `AttackStartDistance`:
	- This is the range when enemy starts the attacking behavior. When the player reaches this distance, the swinging enemy will jump to the highest point and start throwing bombs.
- ~~AttackPerformDistance~~ [**IGNORE**]
- ~~PatrolRadius~~ [**IGNORE**]
- `EyeHeightOffset`:
     - How high the eyes are from the center of the enemy (it is used to detect the player) 
- `WaitAtLastKnownLocationTime`:
     - How many seconds does the enemy wait at the last known player location after losing sight and before returning to swinging 
- `LoseSightRadius`:
     - Maximum sight distance to not see the target that has been already seen

## Debugging 

### if `Debug` is enabled: 

<img width="665" height="657" alt="image" src="https://github.com/user-attachments/assets/568ff3b6-8cae-45e7-b325-400356e3d975" />



- **AttackStartDistance**: RED Sphere (If the player is within this range, the enemy will jump off the swing and throw bombs)
- **Chase Range**: Blue Sphere 
- **Melee Range**: YELLOW Sphere

### if `Draw Debug Swinging` is enabled: 

<img width="1184" height="594" alt="image" src="https://github.com/user-attachments/assets/1975ec12-2714-44c2-aadb-61b9694a4ebe" />


- **Cable Length**: RED Lines
- **Max Swing Angle Degrees**: Blue Line


#### Example
<img width="953" height="671" alt="image" src="https://github.com/user-attachments/assets/9aeb80e0-015e-4449-84f2-d0c2403ddc86" />
 
- Here we can see the selected point [High score] is the **highest** and **furthest** from the player.



#### Example 2 

![aa](https://github.com/user-attachments/assets/1fa0d6d4-e340-487b-95b1-2b0999046fb1)
