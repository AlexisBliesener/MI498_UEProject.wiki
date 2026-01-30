## Current Development Status

### Weapons
Build basic functionality for the three player weapons:

#### Blunderbuss
- Air launch mechanic
- Light shot
- Recoil mechanics (currently very strong but fun)
- Players are repeatedly using it for movement

#### Sword
- Basic attack
- Dash ability
- Possible redesign:
  - Replace cooldown with charge system
  - Potentially increase dash speed

#### Harpoon
- Attaches to environment
- Allows player to swing via rope
- No reel-in mechanic yet
- Harpoon remains attached when switching weapons
- Emergent mechanic:
  - Functions as tether-based movement tool
  - Enables creative traversal and combat interactions

---

### Additional Gameplay Systems

#### Player Controller
- Supports all three weapons
- Placeholder weapon indicators
- Crosshair needed
- Movement-based combat focus

#### Interactables
- Cannons (ship-to-ship combat)

#### Enemy Behavior
- Enemies follow player
- Shoot when player is in range
- Future goal:
  - Make enemies fun to interact with using abilities rather than basic gunplay

---

## Design Philosophy & Gameplay Direction

### Core Game Feel Goals
- Thrilling
- Agile
- Movement-focused
- Ability-driven gameplay
- Encourage emergent and creative interactions

Movement shooters emphasize:
- Speed
- Momentum
- Player expression through mechanics

---

### Gameplay Loops
- 5-second loop (moment-to-moment combat/movement)
- 30-second loop (encounters/objective completion)

---

### Emergent Mechanics & Fun Discovery
- Grappling hook + shotgun combos are naturally fun
- Physics-driven weapon movement contributes to enjoyment
- Some "jankiness" may be refined into intentional mechanics
- Identify funny or unexpected mechanics and consider developing them into core gameplay experiences

---

## Weapon & Control Design Discussions

### Weapon Usage
Potentially map all weapons simultaneously instead of switching between them.

Benefits:
- Faster ability usage
- Reduces friction during combat
- Supports fast-paced movement gameplay

Concern:
- Harpoon still feels unstable and needs refinement

---

## Movement & Level Design Considerations

### Ship Scale
- Ships felt large when walking
- Ships felt narrow once movement abilities were mastered
- Consider:
  - Larger ships
  - More ships
  - Increased traversal space
  - Momentum-focused traversal routes

---

### Sprint Mechanic
- Currently no dedicated gameplay purpose
- Player effectively runs permanently
- Consider removing walk speed or redefining its purpose

---

## Combat & Enemy Interaction Design

### Primary Challenge
Make interacting with enemies fun through:
- Ability usage
- Movement-based tactics
- Creative problem solving

Avoid:
- Static corner-peeking gunplay

---

## Player Feedback Philosophy

### Feedback Rule
Every player action should ideally include *three forms of feedback:
1. Audio
2. Visual
3. Additional feedback (camera shake, FOV change, etc.)

Guidelines:
- Over-communicate feedback early
- Scale back later if needed
- Feedback should feel obvious and redundant to developers but clear to players

---

## UI / Quality of Life Systems (Short-Term Goals)

Implement:
- Pause menu
- Start menu
- Quit option
- Restart level option
- Mouse sensitivity slider
- Audio settings sliders

Goal:
Allow replayability without restarting the entire game.

---

## Game State Development (High Priority)

Define:
- Win conditions
- Fail conditions
- Clear success and failure feedback loops

---

## Testing & Iteration Strategy

### A/B Testing
Potential experimentation:
- Restricted vs unrestricted movement/abilities
- Ability variations through menu "chicken switch" options

Considerations:
- Broad system testing may be difficult early on
- More useful for tuning specific parameters later
- Playtesting different level designs may provide better insight early

---

## Art Development

- Use benchmark placeholder assets for now

---

## Team Design Influences
- Weapon inspiration: Teamfight Tactics
- Gameplay inspiration: Halo
- Movement inspiration: Movement shooters & traversal-focused games (e.g., Spider-Man-like swinging)

---

## Key Development Reminders

- Do not become overly attached to early ideas
- Embrace experimental and emergent gameplay
- Prioritize player joy and interaction depth
- Focus heavily on how mechanics interact together
