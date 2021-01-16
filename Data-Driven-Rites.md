Simple Rites can be added under the type `miskatonicmysteries:rite`. Do note that this does not allow changing existing rites (which are hardcoded).

Generally speaking, a Rite is cast as follows:
1. Up to 8 Ingredients are put into the Octagram (technically optional code wise, but mandatory for data-driven Rites)
2. The Octagram ticks until the Rite counts as finished, which is usually after a **tick count** has been passed
3. Results, here a function being executed. All Ingredients are consumed
4. Aftermath: based on a specified percentage, Investigators may spawn

The following example-Rite will apply Hunger to entities in a 15 block radius:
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