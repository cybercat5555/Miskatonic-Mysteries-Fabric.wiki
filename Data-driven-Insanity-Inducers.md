Miskatonic Mysteries allows datapack-creators to add insanity-inducing items to this mod! These items have to be "usable" (like food, or potions) and will modify the user's sanity after finishing using them (i.e. after eating the food item). Do note that items that are "used" when technically stopping their using process (like bows, for example) are not supported.

Sanity inducers use the type `miskatonicmysteries:insanity_inducer`.

Example, this will cause apples to decrease the eater's sanity by 10 each time they're eaten, because they're so insanely good:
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

**`sanityPenalty`** determines the amount of sanity removed after consuming the item (can be negative to add sanity instead).

**`decreasesSanityCap`** if `true` will decrease the user's sanity cap **once** (default false).

**`withShock`** if true, will apply "shock", preventing some insanity inducers until it fades (default false).

**`ignoreFactors`** if true, will ignore shock or other effects that normally prevent sanity decrease (default false).

**`inducer`** the item ingredient inducing the sanity decrease, can be a tag.
