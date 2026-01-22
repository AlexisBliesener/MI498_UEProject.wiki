# Design Questions

## Level Design & Environment
- Bomb-planting level:
  - The overall size of the ships
  - How much of the ship is interior (if any)
  - What exists on the deck in terms of structures or obstacles beyond enemies

## Cannon System & Player Traversal
- How dynamic is the cannon system?
  - Can cannons be aimed, or are they fixed to point directly at other ships?
- When the player is fired from a cannon, is it:
  - Purely traversal (point A → point B), or
  - Integrated into gameplay (physics-based trajectory, momentum carryover, mid-air actions like pulling out the harpoon gun and swinging with retained velocity)?

## Weapons & Ammo
- Should the harpoon gun and blunderbuss have infinite ammo, or should ammo pickups be part of exploration?
- Will players have access to all three weapons at the same time?
  - Can they switch between them freely?

## Combat Incentives
- What motivation should players have for killing enemies scattered around the ship?
  - Score
  - Health refills
  - Ammo refills
  - No direct reward

## Movement Balance & Combat Feel
- How exaggerated should the blunderbuss recoil and sword dash be to balance the utility of the harpoon?
  - From a balance perspective, the sword dash may need to be highly spammable
  - The blunderbuss recoil may need to be very powerful to provide comparable movement options

## Player Health & Damage
- Should the player have:
  - A traditional health bar, or
  - A limited number of hits?
- Will the player have multiple lives?
- Should fall damage be included?


# Decisions

couple different sizes of ships
outer ships should be smaller than the main one


some objects in captians
 - in the back of the ship
 - wheel on top of this
 - start at the front of the ship 
 - used in heist and escape mision
perhaps just a desk and chair

deck stuctures/obstacles:
 - only door is for the interactable areas
 - going down into the ship is covered
 - exploding barrels
 - cannons
 - moving platforms
 - levers 
   - doors
   - moving platforms
 - crows nest/mast/sails
 - crates
 - railings
 - ladder/stairs
 - gears
 - steering wheel
 - flags
 - torches/lamps

Time of day:
 - dusk

Cannon System:
 - Fixed point A to point B
 - Can use weapons in flight, physics based

Harpoon gun:
 - hold to pull in
 - dont hold to swing
 - let go to fall

Weapons and Ammon:
 - Infinite mags
 - limited ammo
 - auto reload and manual reload - blunderbuss
 - manual reload - harpoon gun
 - reload all at once
 - all weapons can have

combat incentives:
 - missions
 - or score

Movement balance:
 - 2-3 seconds reload for blunderbuss
 - 2 shots for the blunderbuss
 - one button one shot
 - second button both at once
 - harpoon gun one button to fire one to aim
 - Sword dash 1 sec reload
 - sword one button attack one button dash

Player health:
 - One life
 - drops from enemies
 - health bar
 - no fall damage

