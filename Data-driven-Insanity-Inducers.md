Miskatonic Mysteries allows datapack-creators to add insanity-inducing items to this mod! These items have to be "usable" (like a bow, food, or potions) and will modify the user's sanity after finishing using them (i.e. after eating the food item).

Sanity inducers use the type `miskatonicmysteries:insanity_inducer`.

Example:
```
{
  "type": "miskatonicmysteries:insanity_inducer",
  "sanityPenalty": 10,
  "decreasesSanityCap": false,
  "withShock": false,
  "inducer": {
      "item": "minecraft:apple"
  }
}
```