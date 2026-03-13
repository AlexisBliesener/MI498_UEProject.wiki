# Player Design and Controls
This is where we will make decisions on player stats such as movement, health, and other fun things

## Basic Controls
- W A S D keys: Basic walking
- ~~Left Shift (hold): Sprint~~
- Move Mouse: Turn
- Space: Jump (should be only slightly than less distance with than sword dash with no iframes)
- E key: Interact with thing
- 1 key: Switch to Harpoon Gun
- 2 key: Switch to Blunderbuss
- 3 key: Switch to Sword
- Scroll Wheel: Switch between weapons
- Jump when at a ledge: Player can vault when at head height or lower to get on top of obstacles. Can be performed on ground or in air.

### Harpoon Gun Controls
- Left Mouse Button: Fire harpoon or Begin to reel towards the point once again
- Right Mouse Button: Aim down sights
- R key: Reload harpoon
- While harpoon is out, can't move further from it without reloading
- Harpoon will start by swinging, can move with arrow keys to gain momentum
  - Players can hold the button 
- Press reload button to detach the harpoon point early.

### Blunderbuss Controls
- Left Mouse Button: Fire one slug
- Right Mouse Button: Fire both slugs
- R key: Reload slugs
- Firing slugs moves view upwards and then back down
- Blunderbuss shots move player while airborne, much more knockback on double shot

### Cutlass Controls
- Left Mouse Button: Sword slash
- Right Mouse Button: Quick dash, half second of iframes. 3 charges and deals damage.
  - Charges reset upon touching back down on the ground
  - On the ground, effectively have infinite charges. Currently, this is intentional.
- Can dash into the air for multiple jumps that cancel air momentum

## Player Health
- Player has 20 HP (same system as enemies for standardization, and because swinger bombs + explosive barrels can affect both player and enemies)
- Basic enemy does 2 damage
- Brawler does 4 damage
- Swinger bomb does 6 damage
- Swinger melee does 2 damage
- Explosive Barrels do 12 damage

## Additional Player related items
- Air Control: Player can strafe side to side while in the air, but can not change their forward momentum. 90% control? Experiment with this.
- Velocity Cap: There is a cap on player maximum velocity to prevent edge cases and bugs that send the player to the horizon basically. Start with a cap of 1,000. Experiment from there.
- FOV change with momentum: Regular FOV is set to 90, as the player gets faster it will scale upwards, with a cap at 110, changing dynamically with velocity.
- While aiming Cannon fire: Player POV will zoom out to 3rd person, to be able to see the arc of the shot.