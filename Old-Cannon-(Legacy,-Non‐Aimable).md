How-to video:

https://drive.google.com/file/d/1N95keLIs4Sxf1r13ELPaJjJ6x9EPraeX/view?usp=sharing 

Explanation:

The Cannon blueprint can be found in World/Interactable/Cannon

In the right-hand side, within the Details panel, you'll find a section near the top labed "Default." This section contains all the variables you'll need to modify.

**"Desired Aim Location" (Vector)**
* At the center of the blueprint actor you'll see a diamond, wire-frame widget that can be selected and moved around. This sets the variable. You can also manually set a location, relative to the blueprint. This location is the desired landing location for the player once they've been fired. _NOTE:_ Because this is a physics-based launch, there is no guarentee that the player will reach this location without testing in tandem with "Cannon Pitch Angle" (see below).

**"Cannon Pitch Angle" (Float)**
* Setting this variable will dynamically change the cannon's pitch angle in real time. The recommended range is 1 to 25, though any number would work.


**The cannon blueprint calculates the required velocity to reach "Desired Aim Location" based on distance and "Cannon Pitch Angle". Be sure that you test a cannon's trajectory, given the variables you set, to ensure the player will reach the landing location.**