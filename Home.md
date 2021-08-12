# Using the API:
## Latest API Version: `v0`
See [JavaDocs](https://foundationgames.github.io/Documentation/mealapi/index.html)

### To add a meal item:
Create a Meal API Initializer class implementing `MealAPIInitializer` ([Doc](https://foundationgames.github.io/Documentation/mealapi/io/github/foundationgames/mealapi/api/v0/MealAPIInitializer.html)), and add it to your `fabric.mod.json`'s `entrypoints` block under the id `mealapi`. <br/>
In your Meal API Initializer, Use this method in `MealItemRegistry` ([Doc](https://foundationgames.github.io/Documentation/mealapi/io/github/foundationgames/mealapi/api/v0/MealItemRegistry.html)) to register a meal item. <br/>
This example makes apples a meal item with a fullness value of 86.
```java
public class MyModMealAPI implements MealAPIInitializer {
    @Override
    public void onMealApiInit() {
        MealItemRegistry.instance().register(Items.APPLE, (player, stack) -> 86);
    }
}
```

### To manipulate fullness:
You can directly interface with player fullness through the use of `PlayerFullnessUtil` ([Doc](https://foundationgames.github.io/Documentation/mealapi/io/github/foundationgames/mealapi/api/v0/PlayerFullnessUtil.html)). <br/>
Keep in mind that methods in `PlayerFullnessUtil` can only be used on their respective sides (server specific methods can only be used on server, client specific methods can only be used on the client). <br/>
This example simply registers an event through Fabric API to restore 26 fullness to the player upon right clicking a gold block.
```java
public class MyModMealAPI implements MealAPIInitializer {
    @Override
    public void onMealApiInit() {
        UseBlockCallback.EVENT.register((player, world, hand, hitResult) -> {
            if (world.getBlockState(hitResult.getBlockPos()).isOf(Blocks.GOLD_BLOCK)) {
                if (player instanceof ServerPlayerEntity serverPlayer) {
                    PlayerFullnessUtil.instance().addFullness(serverPlayer, 26);
                    return ActionResult.CONSUME;
                }
                return ActionResult.SUCCESS;
            }
            return ActionResult.PASS;
        });
    }
}
```