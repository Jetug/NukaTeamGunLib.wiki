To setup your gun you need to write a gun config. 
The config consists of several blocks: general{} textures{} sounds{} modules{}

Let's look at each block.

# General
The general block contains information about how the gun should work. Let's look at all its fields.

    "rate" - An integer value for how fast in tick should the gun shoot
    "gripType" - Responsible for the animation of holding weapons. Can take the following values: 
                 "ntgl:one_handed", "ntgl:two_handed", "ntgl:mini_gun", "ntgl:bazooka"
    "maxAmmo" - An integer value for the maximum capacity of the gun
    "fireTimer": An integer value for how long (in ticks) the fire button must be pressed before the gun will fire
    "fullCharge": A boolean value indicating whether the fire button must be pressed for as 
                   long as specified by the "fireTimer" value to fire the weapon, or whether it can be released earlier.