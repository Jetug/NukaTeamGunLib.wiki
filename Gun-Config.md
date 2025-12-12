To setup your weapon you need to write a gun config. 
The config consists of several blocks: general{} projectiles{} textures{} sounds{} modules{}

Let's look at each block.

# General
The general block contains information about how the weapon should work. Let's look at all its fields.


    "general": {
        "action" - What action should the weapon do when used. NTGL has following weapon actions: "ntgl:shot", "ntgl:melee", "ntgl:throw",
        "rate" - An integer value for how fast in ticks should the weapon shoot.
        "damage" - A float value of damage caused by this weapon .
        "maxAmmo" - An integer value for the maximum capacity of the weapon.
        "fireMode" - String array value. Fire modes that this weapon has. Can take the following values: 
                     "ntgl:semi", "ntgl:auto", "ntgl:burst"(burst mode not is working yet)
        "ammo" - String array value. Ammo that this weapon can take.
        "category" - String value. Which tab to place the weapon in the workbench.
        "gripType" - String value. Responsible for the animation of holding weapons. Can take the following values: 
                 "ntgl:one_handed", "ntgl:two_handed", "ntgl:mini_gun", "ntgl:bazooka".

        "fireTimer": An integer value for how long (in ticks) the fire button must be pressed before the weapon will fire.
        "fullCharge": A boolean value indicating whether the fire button must be pressed for as 
                   long as specified by the "fireTimer" value to fire the weapon, or whether it can be released earlier.
                 Default value is false.
        "oneTimeCharge" - Boolean value. Whether the fire delay should be applyed before every shot, or only one time when fire button being pressed. Works only with auto fire mode. 

        "enchantable" - Boolean value. If this weapon can be enchanted.
        "equipTime" - Integer value. How fast in ticks this weapon can be equiped.

        "loadingType": String value. Specifies the method of reloading the weapon: one cartridge at a time or the entire magazine
                    Can take the following values: "ntgl:per_cartridge", "ntgl:magazine".
        "reloadAmount" Integer value. The amount of ammo to add to the weapon each reload cycle.
        "reloadTime" - Integer value. Duration of this weapon reload.
        "reloadStart" - Integer value. Duration of the initial reload phase.
        "reloadEnd" - Integer value. Duration of the final reload phase.
        "recoilAngle" - Float value. The amount of recoil this weapon produces upon firing in degrees.
        "recoilKick" - Float value. The amount of kick this weapon produces upon firing.
        "recoilAdsReduction" - Float value. The amount of reduction applied when aiming down this weapon's sight.
        "recoilDurationOffset" - Float value. The duration offset for recoil. This reduces the duration of recoil animation.
        "ammoPerShot" - Integer value. Amount of ammo consumed per shot.
        "projectileAmount": Integer value. The amount of projectiles this weapon fires.
        "spread" - Float value. The maximum amount of degrees applied to the initial pitch and yaw direction of the fired projectile.
        "alwaysSpread": Boolean value. If this weapon should always spread its projectiles according to "spread" value.

        "renderHud" - Boolean value. Whether to render the weapon hud when this weapon in the hands.
        "autoReload" - Boolean value. Whether this weapon should be automatically reloaded when it is empty.
    }
# Projectiles
This block contains information about how projectile for each ammo that weapon takes should work.

    "ammoData"{
         "ntgl:round10mm": {
              "ammo": {
                  "type" - String value. Ammo type, responsible for the ammo icon on the weapon hud. 
                       NTGL has following damage types "ntgl:standard", "ntgl:piercing",  "ntgl:slug",  "ntgl:buckshot", "ntgl:incendiary", "ntgl:laser", "ntgl:tesla", "ntgl:energetic", "ntgl:explosive", "ntgl:explosive_incendiary", "ntgl:fire". 
                       Default value is "ntgl:standard" 
                  "counter": Ammo counter type: "ntgl:number", "ntgl:percent" or "ntgl:bar"
              }
              "projectile"{
                  "damageType" - String value. The damage type that will be applied to the target.
                             NTGL has following damage types "ntgl:bullet", "ntgl:energy", "ntgl:explosive", "ntgl:fire". 
                             Default value is "ntgl:bullet".
                 "projectile" - String value. What projectile should be spawned when fired.
                             NTGL has following projectiles: "ntgl:bullet", "ntgl:grenade", "ntgl:missile", "ntgl:laser", "ntgl:tesla", "ntgl:fire", "ntgl:continuous_laser"
                             Default value is "ntgl:bullet" 
                 "damage" - Float value. Damage multiplier.
                 "visible" - Boolean value. Whether the projectile should be renered.
                 "size" - Float value. The size of the projectile's hitbox.
                 "speed" - Float value. Projectile's speed.
                 "damageReduceOverLife" - Boolean value. If the damage should reduce the further the projectile travels.
                 "gravity" - Boolean value. If gravity should be applied to the projectile.
                 "magazineMode" - Boolean value. Should this weapon consume the durability of the ammo item or should it consume the item itself? 
                              Default value is false.
                 "gravity" - Boolean value. If gravity should be applied to the projectile.
                 "life" - Boolean value. The amount of ticks before this projectile is removed.
                 "projectileAmount" - Integer value. The amount of projectiles this weapon fires.
                 "spread" - Float value. The maximum amount of degrees applied to the initial pitch and yaw direction of the fired projectile.
             }
         }
         "ntgl:round10mm_piercing": {
              ...
         }
    }

# Textures
A weapon can have multiple textures, which will change depending on the string value of the "variant" tag in the item stack's NBT tag.
You just need to write a list of IDs and assossiated with them texture locations, like this:

    "textures"{
         "default" : "nukacraft:pistol10mm_default",
         "blue"    : "nukacraft:pistol10mm_blue",
         "black"   : "nukacraft:pistol10mm_black"
    }


"nukacraft:pistol10mm_default" means that NTGL will look for the texture by the path attests/nukacraft/textures/guns/pistol10mm/pistol10mm_default.png

# Sounds

In this block you can write the sound name and the associated sound id, so this sound can be played when the sound event with this name that you added to the animation is called.

Example:

    "sounds": {
        "reload": "ntgl:item.pistol45mm.reload",
        "cock": "ntgl:item.pistol45mm.cock",
    },

There are also three default sounds that will play when firing a weapon: **fire** - the default fire sound, **enchantedFire** - played if the weapon is enchanted, and **silencedFire** - played if the weapon has a silencer equipped.


Example:

    "sounds": {
        "fire": "ntgl:item.pistol10mm.fire",
        "silencedFire": "ntgl:item.pistol10mm.silenced_fire",
        "enchantedFire": "ntgl:item.pistol10mm.enchanted_fire"
    },

# Modules
The module block consists of two sub-blocks: "zoom" and "attachments"

## Zoom
Contains aiming information

    "modules": {
        "zoom": {
             "xOffset" - position X of camera when aiming down sights
             "yOffset" - position Y of camera when aiming down sights
             "zOffset" - position Z of camera when aiming down sights
             "fovModifier" - How much should the FOV change when aiming
    },

## Attachments
It this blcok you can add attachments to your gun.

    "modules": {
        "attachments": {
             "[attachment id]": - Here you write the id of the slot where the attachment should be placed. Here all the slots that NTGL has by default: 
                                  "ntgl:scope", "ntgl:barrel", "ntgl:muzzle", "ntgl:stock", "ntgl:grip", "ntgl:under_barrel", "ntgl:magazine".
                                  More slots can be added with addons.
             [{
                 "name" - String value. Name of the bone of your attachment in your weapon model.
                 "item" - String value. Id of the attachment item.
                 "bones" - Optional string array value. Bones that should be hidden when this attachment is not equiped.
                 "hide" - Optional string array value. Bones that should be hidden when this attachment is equiped.
             }],
        }
    }

You can also set the aiming position for each of your scopes like this:

    "modules": {
        "attachments": {
          "ntgl:scope": [
            {
              "name": "scope1",
              "item": "ntgl:scope_1",
              "xOffset": 0,
              "yOffset": 1.1,
              "zOffset": 0
            },
            {
              "name": "scope2",
              "item": "ntgl:scope_2",
              "xOffset": 2.5,
              "yOffset": 1.5,
              "zOffset": -2
            },
          ],
    }

# Example

    {
      "general": {
        "rate": 10,
        "gripType": "ntgl:one_handed",
        "maxAmmo": 6,
        "fireTimer": 3,
        "fullCharge": true,
        "damage": 12.0,
        "equipTime": 10,
        "reloadTime": 60,
        "reloadAmount": 1,
        "recoilAngle": 7.0,
        "recoilKick": 0.4,
        "recoilAdsReduction": 0.15,
        "alwaysSpread": true,
        "spread": 1.0,
        "ammo": [
          "cgs:round_10mm"
        ]
      },
      "ammoData": {
        "cgs:round_revolver": {
          "projectile": {
            "visible": true,
            "damage": 8.0,
            "size": 0.2,
            "speed": 20.0,
            "life": 180
          }
        },
        "cgs:round_revolver_piercing": {
          "ammo": {
            "type": "ntgl:piercing"
          },
          "projectile":{
            "visible": true,
            "pierceLevel": 2,
            "damage": 12.0,
            "size": 0.2,
            "speed": 20.0,
            "life": 180
          }
        }
      },
      "modes": {
        "ntgl:secondary": {
          "general": {
            "action": "ntgl:scope"
          },
          "zoom": {
            "offset": [-0.05, 3.6, 0.0],
            "fovModifier": 0.7,
            "movementModifier": 0.5
          }
        }
      },
      "textures": {
        "default" : "cgs:revolver"
      },
      "sounds": {
        "fire"          : "cgs:gun.revolver.fire",
        "chamber_open"  : "cgs:gun.revolver.chamber_open",
        "chamber_close" : "cgs:gun.revolver.chamber_close",
        "rounds_in"     : "cgs:gun.revolver.rounds_in",
        "rounds_out"    : "cgs:gun.revolver.rounds_out"
      },
      "modules": {
        "zoom": {
          "xOffset": 0.0,
          "yOffset": 3.2,
          "zOffset": 0.0,
          "fovModifier": 0.7
        },
        "attachments": {
          "ntgl:scope": [
            {
              "name": "scope",
              "item": "cgs:scope",
              "xOffset": 0,
              "yOffset": 1.1,
              "zOffset": 0
            }
          ],
          "ntgl:stock": [
            {
              "name": "stock",
              "item": "cgs:stock"
            }
          ],
          "ntgl:barrel": [
            {
              "name": "long_barrel",
              "item": "cgs:long_barrel",
              "hide": ["muzzle_sight"]
            },
            {
              "name": "silencer",
              "item": "cgs:silencer"
            }
          ],
          "cgs:chamber": [
            {
              "name": "belt",
              "hide": ["chamber", "bullets"],
              "item": "cgs:round_belt"
            }
          ],
          "cgs:frame": [
            {
              "name": "auto",
              "bones": [
                "piston_head",
                "piston"
              ],
              "item": "cgs:auto_fire"
            }
          ]
        }
      }
    }