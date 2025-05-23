To setup your gun you need to write a gun config. 
The config consists of several blocks: general{} textures{} sounds{} modules{}

Let's look at each block.

# General
The general block contains information about how the gun should work. Let's look at all its fields.

    "rate" - An integer value for how fast in ticks should the gun shoot
    "damage" - A float value of damage caused by this gun.
    "gripType" - Responsible for the animation of holding weapons. Can take the following values: 
                 "ntgl:one_handed", "ntgl:two_handed", "ntgl:mini_gun", "ntgl:bazooka"
    "maxAmmo" - An integer value for the maximum capacity of the gun
    "fireTimer": An integer value for how long (in ticks) the fire button must be pressed before the gun will fire
    "fullCharge": A boolean value indicating whether the fire button must be pressed for as 
                   long as specified by the "fireTimer" value to fire the weapon, or whether it can be released earlier.
                 Default value is false.
    "enchantable" - A Boolean value indicating whether this weapon can be enchanted.
    "equipTime" - An integer value for how fast in ticks this gun should be equiped.
    "loadingType": Specifies the method of reloading the weapon: one cartridge at a time or the entire magazine
                    Can take the following values: "ntgl:per_cartridge", "ntgl:magazine",
    "reloadTime" - An integer value for this gun reload duration.
    "reloadStart" - Integer value. Duration of the initial reload phase.
    "reloadEnd" - Integer value. Duration of the final reload phase.
    "recoilAngle" - Float value. The amount of recoil this gun produces upon firing in degrees.
    "recoilKick" - Float value. The amount of kick this gun produces upon firing
    