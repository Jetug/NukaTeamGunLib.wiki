First of all you need to create a model for your gun.

You can read how to make it here: https://wiki.azuredoom.com/readme-1/how-to-use-the-plugin 

Examples of guns for NTGL: https://drive.google.com/drive/folders/1rLPP5-h3PTB-kiXH0cmrYoAv2uk8_RIO?usp=sharing

Then you need to put:
 - model file in resources/assets/[your mod id]/geo/guns/;
 - animation file in resources/assets/[your mod id]/animations/guns/;
 - animation file in resources/assets/[your mod id]/textures/guns/[your gun name]/;

![image](https://github.com/user-attachments/assets/86378d63-bbe4-4cd8-ad55-c3689f7e3193)

Then you need to create the config file for you gun.
Create resources/data/[your mod id]/guns/[your gun name].json file
Config example:
`{
  "general": {
    "fireMode": ["ntgl:auto"],
    "rate": 1,
    "gripType": "ntgl:mini_gun",
    "category": "heavy",
    "maxAmmo": 100,
    "reloadTime": 80,
    "recoilAngle": 1.0,
    "damage": 5.0,
    "alwaysSpread": true,
    "spread": 6.0,
    "ammo": [
      "gunsmithing:round7mm"
    ]
  },
  "textures": {
    "default" : "gunsmithing:gatling"
  }
}`

And finally register you gun in your item registry class
`
public class ModGuns {
    public static final DeferredRegister<Item> ITEMS = DeferredRegister.create(ForgeRegistries.ITEMS, Gunsmithing.MOD_ID);

    public static final RegistryObject<GunItem> GATLING = registerGun("gatling");

    public static RegistryObject<GunItem> registerGun(String name) {
        return ITEMS.register(name, () -> new GunItem(new Item.Properties().stacksTo(1)));
    }
}
`