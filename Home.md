### Getting Started
Developing an addon for Ars Nouveau requires knowledge of Java, and a basic understanding of forge and Minecraft Modding. Either fork this repository or follow along below!

To begin, add Ars Nouveau to your **build.gradle**. Using Cursemaven is recommended and documentation is found here: https://www.cursemaven.com/. For an example, use this mod's gradle file: https://github.com/baileyholl/Ars-Nouveau-Example-Addon/blob/1.16.x/build.gradle

   A cursemaven sample for Ars Nouveau version 1.18.11:

    runtimeOnly fg.deobf("curse.maven:exp-401955:3363836") 
    compileOnly fg.deobf("curse.maven:exp-401955:3363836")

**TOML Configuration**

To ensure your mod loads AFTER Ars Nouveau, add Ars Nouveau to your dependencies in your mods.toml:
```toml
[[dependencies.examplemod]]
    modId="ars_nouveau"
    mandatory=true
    versionRange="[1.18.11,)"
    ordering="AFTER"
    side="BOTH"
```

**Mixin Errors**

Add the Sponge repo to your repositories: https://github.com/baileyholl/Ars-Nouveau-Example-Addon/blob/834f5d8b5d07dd86c92f4435fc9a935d3964783f/build.gradle#L7

You must add additional gradle commands to resolve any errors related to mixin during runtime See these samples in the build.gradle.

Annotation Processor: https://github.com/baileyholl/Ars-Nouveau-Example-Addon/blob/834f5d8b5d07dd86c92f4435fc9a935d3964783f/build.gradle#L167

Idea annotations: https://github.com/baileyholl/Ars-Nouveau-Example-Addon/blob/834f5d8b5d07dd86c92f4435fc9a935d3964783f/build.gradle#L213

Runs for client, server, and data (both remapRefMap and refMapRemappingFile): https://github.com/baileyholl/Ars-Nouveau-Example-Addon/blob/834f5d8b5d07dd86c92f4435fc9a935d3964783f/build.gradle#L56

Once you have successfully booted up the game and see Ars Nouveau in your creative menu, you are ready to develop!

### Ars Nouveau API

Ars Nouveau comes with an extensive API for registering glyphs and rituals, as well as most custom tile and item behaviors such as caster tools or scribe-able items. Ars Nouveau also provides additional event hooks for mana calculations, spell casting, summoning, lighting, and more.