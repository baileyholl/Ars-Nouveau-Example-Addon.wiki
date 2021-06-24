### Getting Started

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
