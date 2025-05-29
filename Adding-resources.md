Now you need to place the previously created files in the appropriate directories.

# Assets
In the assets directory you place all your client-side files.

1. Weapon model file: **assets/[namespace]/geo/guns/[gun_name].geo.json**
2. Weapon animation file: **assets/[namespace]/animations/guns/[gun_name].animation.json**
3. Weapon texture file: **assets/[namespace]/textures/guns/[gun_name]/[gun_name].png**
4. Weapon display file: **assets/[namespace]/models/item/[gun_name].json**
5. Translation files: **assets/[namespace]/lang/item/[language_code].json**

![image](https://github.com/user-attachments/assets/4e5d551a-2abb-44a5-a495-bea0ed5ba036)

# Data
1. Weapon config: **data/[namespace]/guns/[gun_name].json**
2. Attachment congin: **data/[namespace]/attachments/[gun_name].json**

![image](https://github.com/user-attachments/assets/d76811ac-6d6e-4627-957a-335319ed1acb)

# Root
If you are making a gun pack you need to have two files in the root of your archive: **pack.mcmeta** and **registry.json**

![image](https://github.com/user-attachments/assets/719a47c1-f27b-4058-8367-e5587d5840f1)

## pack.mcmeta
In this file you write information about your pack.

    {
      "pack": {
        "description" - Brief information about your packю
        "pack_format" - Pack format version (15 for Minecraft 1.20.1)
      }
    }

More information here: https://minecraft.wiki/w/Pack.mcmeta

## registry.json
Here you write all the IDs of weapons and attachments you want to add as items. Weapons IDs in the **"guns"** block, attachments IDs in the **"attachments"** block. 

If you just want to modify an existing weapon or attachment, do not write its ID here. 

### Example:

    {
      "guns": [
        "mypack:pistol",
        "mypack:shotgun"
      ],
      "attachments": [
        "mypack:drum",
        "mypack:scope"
      ]
    }

![image](https://github.com/user-attachments/assets/3e752142-a90d-4b06-88b5-66a353c42da1)
