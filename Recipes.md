# Workbench recipes
To make your item craftable on the NTGL workbench you need to write a recipe file for it.

Here's an example of how it should look like:

    {
      "type": "ntgl:workbench",
      "materials": [
        {
          "count": 2,
          "tag": "minecraft:planks"
        },
        {
          "count": 6,
          "item": "minecraft:iron_ingot"
        },
      ],
      "result": {
        "item": "nukacraft:revolver"
      }
    }

# Minecraft recipes
How to make vanilla Minecraft recipe you can read [here](https://minecraft.wiki/w/Recipe)