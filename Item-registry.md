Let's take a look at how to register items.

    public static final DeferredRegister<Item> ITEMS = DeferredRegister.create(ForgeRegistries.ITEMS, Gunsmithing.MOD_ID);
    
    //Weapon items
    public static final RegistryObject<GunItem> REVOLVER = ITEMS.register("revolver", () -> new GunItem(new Item.Properties().stacksTo(1)));
 
    //Attachment items
    public static final RegistryObject<Item> STOCK = ITEMS.register("stock", () -> 
                     new AttachmentItem<>(AttachmentType.SCOPE, GenericAttachment.create(), new Item.Properties().stacksTo(1)));

    //Ammo items
    public static final RegistryObject<Item> ROUND_10MM = ITEMS.register("round_10mm", () -> new AmmoItem(new Item.Properties()));