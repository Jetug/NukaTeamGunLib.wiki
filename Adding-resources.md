Now you need to place the previously created files in the appropriate directories.

# Assets
In the assets directory you place all your client-side files.

* **Weapon models**:         assets/[namespace]/geo/guns/[gun_name].geo.json
* **Weapon animations**: assets/[namespace]/animations/guns/[gun_name].animation.json
* **Weapon textures**: assets/[namespace]/textures/guns/[gun_name]/[gun_name].png
* **Attachment textures**: assets/[namespace]/textures/attachments/[attachment_name].png
* **Ammo textures**: assets/[namespace]/textures/ammo/[ammo name].png
* **Item models and weapon display files**: **assets/[namespace]/models/item/[gun_name].json
* **Translation files**: assets/[namespace]/lang/item/[language_code].json
* **Sounds**: assets/[namespace]/sounds/[sound_name].ogg


### sounds.json
You also need to register your sounds in the **sounds.json** file. 

      "[sound id]": { 
         "subtitle": - Subtitle id for this sound event. You can create your own subtitles or use one that already exists in NTGL: 
                       subtitle.ntgl.fire.silenced, subtitle.ntgl.fire.enchanted, subtitle.ntgl.reload and subtitle.ntgl.cock
         "sounds": Array of the sound files
      },
      You can read more about sound registration [here](https://minecraft.wiki/w/Sounds.json#References)

Example:

      {
         "item.pistol.fire": { 
             "subtitle": "subtitle.ntgl.fire",
             "sounds": [
                { "name": "mymod:item/pistol/fire_1" },
                { "name": "mymod:item/pistol/fire_2" },
                { "name": "mymod:item/pistol/fire_3" }
             ]
          },
         "item.pistol.silenced_fire":  { "subtitle": "subtitle.ntgl.fire.silenced",  "sounds": [{ "name": "mymod:item/pistol/silenced_fire" }]},
         "item.pistol.enchanted_fire": { "subtitle": "subtitle.ntgl.fire.enchanted", "sounds": [{ "name": "mymod:item/pistol/enchanted_fire" }]},
         "item.pistol.reload_start":   { "subtitle": "subtitle.ntgl.reload",         "sounds": [{ "name": "mymod:item/pistol/reload_start" }]},
         "item.pistol.reload_end":     { "subtitle": "subtitle.ntgl.reload",         "sounds": [{ "name": "mymod:item/pistol/reload_end" }]},
         "item.pistol.cock":           { "subtitle": "subtitle.ntgl.cock",           "sounds": [{ "name": "mymod:item/pistol/cock" }]}
      }

![image](https://github.com/user-attachments/assets/4e5d551a-2abb-44a5-a495-bea0ed5ba036)

# Data
The data directory is where you place your configs.

1. Weapon config: **data/[namespace]/guns/[gun_name].json**
2. Attachment congin: **data/[namespace]/attachments/[gun_name].json**

![image](https://github.com/user-attachments/assets/d76811ac-6d6e-4627-957a-335319ed1acb)
