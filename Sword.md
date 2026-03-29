# Overview
The sword is the one the weapons the player can use. Created based on [[Combat Design]].

## How to Edit
The sword blueprint is located in the Weapons folder and is called BP_Sword.

## Variables
### Sword
- Dash Force
  - This variable controls how much for is added to the player when they use the dash.
- Secondary Reload Time
  - The amount of time it takes to reload sword charges when landing
- Secondary Cooldown
  - The wait time inbetween using each dash charge
- Dash Charges
  - The max amount of dash charges 
- Dash Invincibility Seconds
  - How many seconds of invincibility the player will get after dashing
- Dash Damage
  - Amount of damage applied to actors hit during the dash
- Dash Gravity Off Time
  - The time gravity is turned off during a sword dash
- Enemy Knockback Foce 
  - X value is the knockback applied away from the player onto the enemy, Y value is the knockback applied upwards
- Slash VFX
  - The vfx that plays on sword primary attack

### Weapon Base
- Range
   - How far the sword will attack. No enemy will be detected if further than this range.
- Damage
  - How much damage each sword attack will do
- Max ammo
  - Ignore for now
- Primary Attack Needed Ammo
  - How much ammo is needed for the sword hit (should be kept at 1)
- Secondary Attack Needed Ammo
  - Ignore this
- Reload Time
  - How long inbetween sword swings when holding attack