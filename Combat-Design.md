# Start of Combat design decisions.

This includes Weapons, enemies, certain interactables, moment to moment gameplay.

## WEAPONS
- Can switch between weapons at will (mouse scroll wheel) + Numbers (1,2,3)
- All have infinite ammunition, but Harpoon Gun and Blunderbuss need to reload (uses R button)
- Each weapon has a specific action with each mouse button (abbreviated as LMB and RMB)

### Harpoon Gun
Best at long range and large movements
- LMB: Shoot harpoon, after shooting the player will zip-line to the point it attached to.
  - Single shot, long reload that de-spawns previous harpoon
  - Deals 8 damage regardless of range.
  - Harpoon remains stuck into target until reloaded
  - Has pendulum physics from harpoon anchor point
  - When harpoon is already fired, hold button to swing the player around the object.
  - Visual indicator: have a cable going from barrel of harpoon gun to harpoon object anchor point
  - R key or Jump to reload, which de-spawns the old harpoon. Reload should take 2-3 seconds.
- RMB: Hold to aim down sights
  - Decreases movement/turning speed, zooms in camera
- Swinging Features:
  - Momentum builds while swinging
  - Add rope pull-in effect before reaching max rope range
  - Movement control and readability prioritized
  - Jumping from harpoon while swinging/reeling in detaches player from line and increases their momentum
- Pros: High damage and range, best movement
- Cons: Hardest to hit moving target with, slow to fire, having harpoon out limits other movement

### Blunderbuss
Medium range with bullet spread, comfortable generalist weapon
- LMB: Shoot shotgun blast
  - Decent area damage, one blast with damage falloff. Each shot deals 8 damage up close down to 2 damage at max distance.
  - Has a visual recoil upwards when firing, player would have to pull aim down to shoot the same thing twice quickly
  - Recoil only moves player in midair
    - Player will have to jump to use it for movement, but firing has the recoil effect on the camera no matter what
  - Recoil pushes player directly opposite from where they’re looking, REALLY good for vertical height but awkward to use horizontally
  - Holds two shots with minimal firing delay, so player can chain shots or hold one
  - R to reload, automatically reloads when empty. 5 second reload time.
- RMB: Shoots BOTH shots
  - Really big recoil, best for big jumps
  - Deals 16 total damage up close down to 4 at max distance, probably same spread area as single shot.
- Pros: Highest burst DPS, can hit multiple enemies, vertical movement, two shots
- Cons: Recoil messes with vision, long reload time, short range of best damage, can miss some spread shots

### Sword
Short range fast attack, doesn’t have to reload and deals consistent DPS
- LMB: Hold to slash repeatedly with sword
  - Low damage but can swing really quickly. 6 damage per hit, swing once every half second when holding button.
  - Short range but really easy to hit enemies within that range (wide hitbox)
- Right Mouse Button: Dash
  - Burst movement, moves in the direction that the player is looking and cancels other momentum
  - Gives about a half-second of invincibility frames while dashing
  - Can be used for high jump/vertical movement but has limited range due to charges
  - 3 charges that reset upon touching ground, 6 damage per dash
- Pros: Simple to understand, consistent DPS, freedom of movement
- Cons: Short range, low single hit damage, can’t move super far

## ENEMIES

### Average Enemy (change name to Crewmate?)
- Speed: Should be the same speed to around 20% faster than the player on the ground
- Attack: Pistol shot. 2 damage, should be able to hit players walking in a straight line but not strafing or in the air. Attack once every 2.5 seconds, about half the range of the blunderbuss.
- Health: 10 HP (dies in 2 hits from most weapons).
- Behavior: Sight range is about the same as harpoon shot range. Moves towards player and then stays in place near the edge of their pistol's range, only moves again to get back within range if player runs away.

### Brute
- Speed: Should be about 60% player speed
- Attack: Big punch attack. Should deal 4 damage and be very accurate. Has about a second of windup before the hit but should attack fast, since avoiding him won't be difficult. Same range as sword.
- Health: 20 HP.
- Behavior: Sight range is about the same as the blunderbuss range. Chases player down once he has line of sight, then doesn't stop until they're outside that range again.

### Bombardier Enemy
- Speed: Set speed and distance while swinging, after throwing bomb should be about 80% player speed
- Attack: Throws bomb, which is a slow projectile and should have about half the explosion radius of the explosive barrel. Should be easy to avoid with movement abilities but hard to outrun and deal 6 damage (can also hit enemies and destroy breakable walls). Can throw a bomb once every 3 seconds.
   - If the player is too close, he uses a knife to deal 2 damage in half the range of the sword.
- Health: 10 HP.
- Behavior: Swings along path until he sees player within blunderbuss range. Could go to nearest solid ground near his path to throw bomb, or just drop it at the closest point of his swing once they're within half of blunderbuss range.
   - If the player gets within about 3x sword range, he rushes in for melee attacks.

### Other Info
- Player should have 20 HP, and Explosive Barrels should do 12 damage. The player and Brute should be the only things able to survive it.
- Player health is inflated to 200 in current build, enemy damage is currently multiplied by 10 to compensate.

- Occasionally enemies will drop health pickups.
  - Random chance, starting at 10%.
  - Just needs to be collided with to be picked up
  - Immediate health gain.
  - 5 health per pickup
  - All enemies will have same drop chance (if possible though, would be a good idea to build in case they could be individually changed, we may want to play with the drop rates at some point.)