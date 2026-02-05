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
- Harpoon will start by zipping to the point, like a zip-line
  - Players can reactivate the button to then swing on the rope instead of zipping to the point.
- Press reload button to detach the harpoon point early.

### Blunderbuss Controls
- Left Mouse Button: Fire one slug
- Right Mouse Button: Fire both slugs
- R key: Reload harpoon
- Firing slugs moves view upwards
- Blunderbuss shots move player while airborne

### Cutlass Controls
- Left Mouse Button: Sword slash
- Right Mouse Button: Quick dash, half second of iframes. 3 charges.
  - Charges reset upon touching back down on the ground
  - On the ground, effectively have infinite charges. Currently, this is intentional.
- Can dash into the air for basically a double jump!

## Player Health
- With only 3 enemies, should be designed around their damage
- Basic enemy should do 10-15% HP
- Brawler should do 30% HP
- Swinger bomb does 40% HP
- Explosive Barrels should do 60% HP
- If swinger has a different attack after bombs, should do like 10% HP