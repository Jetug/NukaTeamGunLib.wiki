# About gun packs

The NTGL gun pack is a **.zip** archive that contains assets and data for weapons and other items. 
It works similarly to vanilla Minecraft resource and data packs.
With a gun pack you can override the assets and configs of existing weapons, attachments and ammo. Or you can create your own.

# How to make a gun pack

To create a gun pack you need:
* [Create your weapon model](https://github.com/Jetug/NukaTeamGunLib/wiki/Gun-model)
* [Animate it](https://github.com/Jetug/NukaTeamGunLib/wiki/Animation)
* Create [Gun Config](https://github.com/Jetug/NukaTeamGunLib/wiki/Gun-Config) and [Attachmnet Config](https://github.com/Jetug/NukaTeamGunLib/wiki/Attachment-Config)
* [Create recipes](https://github.com/Jetug/NukaTeamGunLib/wiki/Recipes)
* [Create translation files](https://minecraft.wiki/w/Resource_pack#Language)

Now that all the resources are ready, let's make the gun pack:

* Create a root folder where you gonna put all your resources
* In your root folder create two subfolder **assets** and **data**
* Add resources to your gun pack as described on this page [this page](https://github.com/Jetug/NukaTeamGunLib/wiki/Adding-resources)
* Create two text files in the root folder **pack.mcmeta** and **registry.json**
* Fill out these files using the example below.


## pack.mcmeta
In this file you write information about your pack.

    {
      "pack": {
        "description": - Brief information about your pack.
        "pack_format": - Pack format version (15 for Minecraft 1.20.1).
      }
    }

More information [here](https://minecraft.wiki/w/Pack.mcmeta).

## registry.json
Here you write all the weapon, attachment and ammo IDs you want to add as items. Weapons IDs in the **"guns"** block, attachments IDs in the **"attachments"** block, ammo IDs in the **"ammo"** block. 

If you just want to modify an existing weapon or attachment, do not write its ID here. 

**Example:**

    {
      "guns": [
        "mypack:pistol",
        "mypack:shotgun"
      ],
      "attachments": [
        "mypack:drum",
        "mypack:scope"
      ]
      "ammo":[
        "mypack:pistol_round",
        "mypack:shotgun_round",
      ]
    }

Now archive the contents of your folder. The resulting archive should look like this.

![image](https://github.com/user-attachments/assets/4daa18f7-712e-4ad5-857d-3a3f91fdb227)
