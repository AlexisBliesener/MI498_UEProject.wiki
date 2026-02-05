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
  - Highest single shot damage, should one-shot Average Guy enemy
  - Harpoon remains stuck into target until reloaded
  - Has pendulum physics from harpoon anchor point
  - When harpoon is already fired, hold button to swing the player around the object.
  - Visual indicator: have a cable going from barrel of harpoon gun to harpoon object anchor point
  - R key to reload, which de-spawns the old harpoon
- RMB: Hold to aim down sights
  - Decreases movement/turning speed, zooms in camera
- Swinging Features:
  - Momentum builds while swinging
  - Add rope pull-in effect before reaching max rope range
  - Movement control and readability prioritized
- Pros: High damage and range, best movement
- Cons: Hardest to hit moving target with, slow to fire, having harpoon out limits other movement

### Blunderbuss
Medium range with bullet spread, comfortable generalist weapon
- LMB: Shoot shotgun blast
  - Decent area damage, multiple projectiles with their own low damage that spread in a predictable pattern OR one blast with damage falloff
  - Has a visual recoil upwards when firing, player would have to pull aim down to shoot the same thing twice quickly
  - Recoil only moves player in midair
    - Player will have to jump to use it for movement, but firing has the recoil effect on the camera no matter what
  - Recoil pushes player directly opposite from where they’re looking, REALLY good for vertical height but awkward to use horizontally
  - Holds two shots with minimal firing delay, so player can chain shots or hold one
  - R to reload, automatically reloads when empty
- RMB: Shoots BOTH shots
  - Really big recoil, best for big jumps
  - Should be the same or higher damage as Harpoon Gun at point blank, probably same spread area but with more shots
- Pros: Highest burst DPS, can hit multiple enemies, vertical movement, two shots
- Cons: Recoil messes with vision, long reload time, short range of best damage, can miss some spread shots

### Sword
Short range fast attack, doesn’t have to reload and deals consistent DPS
- LMB: Hold to slash repeatedly with sword
  - Low damage but can swing really quickly
  - Short range but really easy to hit enemies within that range (sweeping hitbox?)
- Right Mouse Button: Dash
  - Burst movement, moves in the direction that the player is looking
  - Gives about a half-second of invincibility frames while dashing
  - Can be used for high jump/vertical movement but doesn’t get a ton of range
  - 3 charges that reset upon touching ground
- Pros: Simple to understand, consistent DPS, freedom of movement
- Cons: Short range, low single hit damage, can’t move super far

## GAME LOOPS
![ShortGameLoop](https://github.com/user-attachments/assets/3e01f99e-048f-49fd-992f-5f8a09df54d9)
![ExplorationGameLoop](https://github.com/user-attachments/assets/4604eea3-ba05-4e84-bdb1-cb4a0b61b279)
![HeistGameLoop](https://github.com/user-attachments/assets/603a0d7b-d4b3-457b-8944-4ba20f784e5b)
![HeadhuntGameLoop](https://github.com/user-attachments/assets/2e92b562-5556-40e4-ba3e-43a246ed94db)
![BombGameLoop](https://github.com/user-attachments/assets/554857b3-d344-45e2-9b28-338243b0991b)