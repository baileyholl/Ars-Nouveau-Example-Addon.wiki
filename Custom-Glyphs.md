### Creating the Spell Part

To begin registering a custom glyph, create a new class called TestEffect that extends AbstractEffect.
```java
public class TestEffect extends AbstractEffect {

    public static TestEffect INSTANCE = new TestEffect("test", "Test");

    public TestEffect(String tag, String description) {
        super(tag, description);
    }

    @Override
    public void onResolve(RayTraceResult rayTraceResult, World world, @Nullable LivingEntity shooter, List<AbstractAugment> augments, SpellContext spellContext) {
        super.onResolve(rayTraceResult, world, shooter, augments, spellContext);
        System.out.println("Hello from my resolve!");
    }

    @Override
    public int getManaCost() {
        return 100;
    }

    @Nonnull
    @Override
    public Set<AbstractAugment> getCompatibleAugments() {
        return augmentSetOf(AugmentAmplify.INSTANCE);
    }
}
```

Effects are **singletons** and should be managed as such. We will use this `INSTANCE` variable to add to our new effect to the API.

### Registration
To register your new glyph, you will add need to add it to the Ars Nouveau API spell part map.

Create an additional class to register all of your glyphs or rituals in one place:
```java
public class ArsNouveauRegistry {
    public static List<AbstractSpellPart> registeredSpells = new ArrayList<>();
    
    public static void registerGlyphs(){
        register(TestEffect.INSTANCE);
    }

    public static void register(AbstractSpellPart spellPart){
        ArsNouveauAPI.getInstance().registerSpell(spellPart.tag,spellPart);
        registeredSpells.add(spellPart);
    }
}
```
Finally, call the registerGlyphs method from your mod's constructor, an example here: https://github.com/baileyholl/Ars-Nouveau-Example-Addon/blob/834f5d8b5d07dd86c92f4435fc9a935d3964783f/src/main/java/com/example/examplemod/ExampleMod.java#L31


### Glyph Configs
It is highly recommended that you follow the Ars Nouveau config system for your glyphs. This will allow players to easily customize the spells to fit their specific pack needs. Internally, the mod uses these configs to determine if a glyph is enabled and the mana cost. Ars Nouveau provides a helper method to generate these configs for you.

Create a new Config class:
```java
@Mod.EventBusSubscriber
public class ExampleConfig {
    
    public static void registerGlyphConfigs(){
        RegistryHelper.generateConfig(ExampleMod.MODID, ArsNouveauRegistry.registeredSpells);
    }
    
    @SubscribeEvent
    public static void onLoad(final ModConfig.Loading configEvent) { }

    @SubscribeEvent
    public static void onReload(final ModConfig.Reloading configEvent) { }
}
```
And call this registerGlyphConfigs from your mod constructor as you did above.
To add additional config values to your glyph, override AbstractSpellPart#buildConfig and add your new values. For examples, see the EffectHarm class in Ars Nouveau.


### Finishing Up

Boot up your world and spawn in a new Creative Spell Book. Your new test glyph should appear! You will notice that the assets such as the icon and name are all missing, so lets fix that.

For the localization, add the following entries to your lang:
```json
{
	"ars_nouveau.glyph_desc.test": "This is my test!",
	"ars_nouveau.glyph_name.test": "Test",
	"item.ars_nouveau.glyph_test": "Glyph of Testing"
}
```

For the icon, create a new folder in your assets folder and name it ars_nouveau. Because Ars Nouveau generates your glyph item for you, you will need to add assets under the Ars Nouveau mod ID. In ars_nouveau/models/item, add a new glyph_test.json and create your item model:

```json
{
  "parent": "minecraft:item/generated",
  "textures": {
    "layer0": "ars_nouveau:items/test"
  }
}
```

In ars_nouveau/textures/items, add a new item texture and name it test.png. This example project has blank glyphs for you to customize! https://github.com/baileyholl/Ars-Nouveau-Example-Addon/tree/1.16.x/src/main/resources/assets

Once you have given your glyph an icon and localizations, you are done!
