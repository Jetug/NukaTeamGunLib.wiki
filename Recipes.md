# Workbench recipes
To make your item craftable on the NTGL workbench you need to write a recipe file for it.
Here example of how it should lok like:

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