How-to video:

https://drive.google.com/file/d/1Ta47BAfSQJ2rHLoLZmGk8aofC5vWrWji/view?usp=sharing


Explanation:

The Moving Platform blueprint can be found in World/Mechanics/MovingPlatform

In the right-hand side, within the Details panel, you'll find a section near the top labed "Default." This section contains all the variables you'll need to modify.

**"Move to Location." (Vector)**
* At the center of the blueprint actor you'll see a diamond, wire-frame widget that can be selected and moved around. This sets the variable. You can also manually set a location, relative to the blueprint. This location is where the moving platform will travel to.

**"Auto Move" (Boolean)**
* If checked, the platform will automatically move independently based on the variables "Move Duration" and "Pause Time" (see below). Leave un-checked if you are connecting a lever to the moving platform.

**"Connected Lever" (Actor Reference)**
* Click on the eye-dropper icon, then, within the level, click on the lever you wish to connect to the moving platform. _NOTE:_ On the lever actor, you'll also find a "Connected Moving Platform" variable within its Default section. You must set that variable to the moving platform you wish to connect, in the same manner just described.

**"Move Duration" (Float)**
* The amount of time it takes for the platform to travel from it's base location to the "Move to Location" in seconds.

**"Pause Time" (Float)**
* The amount of time that the platform will pause for before moving, in seconds.

**"Launch Player" (Boolean)**
* If this is checked, the velocity of the platform will transfer to the player when the platform stops moving. This can be used to launch the player into the air. _CAUTION:_ This feature is very sensitive. A really fast moving platform will launch the player very, very far!

**"Move Away Curve" (Curve)**
* A curve that describes the vector interpolation of the platform's location, towards the "Move to Location". See the video for a more detailed explanation, including use cases. _NOTE: Setting this variable is optional. If let unset, the platform's curve will be ease-in-out. Curves can be found in Technical/Curves._

**"Move Back Curve" (Curve)**
* A curve that describes the vector interpolation of the platform's location, towards the original location. See the video for a more detailed explanation, including use cases. _NOTE: Setting this variable is optional. If let unset, the platform's curve will be ease-in-out. Curves can be found in Technical/Curves._