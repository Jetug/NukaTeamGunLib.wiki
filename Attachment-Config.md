An attachment's config consists of a **"type"** value, where you specify which slot the attachment should be placed in, and **"modifiers"** block, where you change the weapon's attributes.

# Type
NTGL has these default attachment types: "ntgl:scope", "ntgl:barrel", "ntgl:muzzle", "ntgl:stock", "ntgl:grip", "ntgl:under_barrel", "ntgl:magazine".
More slots can be added with addons.

# Modifiers
In the "modifiers" block you can change the properties of the weapon on which this attachment will be put on.

Most of the values here are string. You can completely override the base value ​​or perform some arithmetic operation on it.
If you'll just vrite the value like this "2.5" you will revrite the bese value of the weapon property.
But if you add an arethmetic operator before a number (like this: "*2.5"), this operation will be performed on the base value.
NTGL supports 4 operators
* "+" Addition
* "-" Subtraction
* "*" Multiplication
* "/" Division

    
      {
        "type": "ntgl:stock",
        "modifiers": {
          "fireSoundVolume" - String value.
          "fireSound" - String value.
          "silencedFire": false,
          "additionalDamage": 0.0,
          "damage" - String value.
          "projectileSpeed" - String value.
          "spread" - String value.
          "additionalProjectileGravity": 0.0,
          "projectileGravity" - String value.
          "projectileLife" - String value.
          "recoilModifier": 1.0,
          "kickModifier": 1.0,
          "muzzleFlashSize" - String value.
          "muzzleFlashScale" - String value.
          "aimDownSightSpeed" - String value.
          "fireRate" - String value.
          "criticalChance": 0.0,
          "maxAmmo" - String value.
          "projectileAmount" - String value.
          "fireDelay" - String value.
          "reloadStart" - String value.
          "reloadTime" - String value.
          "reloadEnd" - String value.
          "equipTime" - String value.
          "ammoPerShot" - String value.
          "maxFuel": {},
          "fireModes": [],
          "gripType": null,
          "modifyNeedsFullCharge": false,
          "modifyIsOneTimeCharge": false,
          "ammoItems": [],
          "autoReloading": false,
          "modifyShouldRenderHud": false,
          "loadingType": null,
          "fuel": []
        }
      }