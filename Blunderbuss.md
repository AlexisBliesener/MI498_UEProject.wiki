# Overview
Blunderbuss is the one the weapons the player can use. Created based on [[Combat Design]].

## How to Edit
The blunderbuss blueprint is located in the Weapons folder and is called BP_Blunderbuss.

## Variables
### Blunderbuss
- Two Ammo Reload Time
  - How much time it will take to reload the blunderbuss if it is missing two ammo
- Primary Attack Knockback Force
  - This variable is how much for will be used to launch the player backwards when they fire the weapon off of the ground, primary attack version.
- Secondary Attack Knockback Force
  - This variable is how much for will be used to launch the player backwards when they fire the weapon off of the ground, secondary attack version.
- Camera Recoil
  - This variable is how much the camera will pitch upwards when firing. (adding negative pitch moves the camera upwards).
- Double Shot Damage Multiplier
  - This variable is a multipler to the base damage that will apply when the player uses the secondary attack.
- Primary Recoil Curve
  - Curve that controls the camera recoil of the primary shot
- Secondary Recoil Curve
  - Curve that controls the camera recoil of the secondary shot
- Enemy Knockback Force Primary
  - X value is the knockback applied away from the player onto the enemy, Y value is the knockback applied upwards. Applies only for the primary attack.
- Enemy Knockback Force Secondary
  - X value is the knockback applied away from the player onto the enemy, Y value is the knockback applied upwards. Applies only for the secondary attack.
- Hit VFX
  - The vfx that plays when the blunderbuss shot hits something
- Tracer VFX
  - The beam vfx that will be used to make the blunderbuss tracer lines

### Weapon Base
- Range
   - How far the blunderbuss will fire. No enemy will be detected if further than this range.
- Damage 
  - The max amount of damage that the primary attack will do 
- Max Ammo
  - The max amount of ammo that the blunderbuss can hold at once
- Primary Attack Needed Ammo
  - How much ammo that the primary attack will use
- Secondary Attack Needed Ammo
  - How much ammo that the secondary attack will use
- Reload Time
  - How load it takes the blunderbuss to reload a singular ammo