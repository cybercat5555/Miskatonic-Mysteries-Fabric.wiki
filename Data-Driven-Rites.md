Simple Rites can be added under the type `miskatonicmysteries:rite`. Do note that this does not allow changing existing rites (which are hardcoded).

Generally speaking, a Rite is cast as follows:
1. Up to 8 Ingredients are put into the Octagram (technically optional code wise, but mandatory for data-driven Rites).
2. The Octagram ticks until the Rite counts as finished, which is usually after a **tick count** has been passed.
3. Results, here a function being executed. All Ingredients are consumed.
4. Aftermath: based on a specified percentage, Investigators may spawn.

The following example-Rite will apply Hunger to all entities while ticking, until it finally applies Blindness.
Since this is incredibly suspicious, the chance for Investigators to possibly spawn is 100% (note that this is usually only reserved for high-tier rites).
```
{
  "type": "miskatonicmysteries:rite",
  "ingredients": [
    {"item": "miskatonicmysteries:infested_wheat"},
    {"item": "minecraft:ghast_tear"},
    {"item": "minecraft:coal"}
  ],
  "tick": "miskatonicmysteries:misery_tick",
  "investigatorChance": 1,
  "result": "miskatonicmysteries:misery_business"
}
```
**`ingredients`** Self explanatory, expects up to 8.

**`tick`** mandatory function, executed every tick of a Rite. 
In this example: 
`effect give @a minecraft:hunger 5 1`

**`duration`** how long the Rite will take, in ticks (default 100 ticks).

**`result`** another mandatory function, executed once at the end.
In this example: 
`effect give @a minecraft:blindness 1000`

**`investigatorChance`** the chance for an "Investigator-check" to happen after the Rite has been successfully executed (default 25%).

**`affiliation`** Optional; can be set to a string i.e. `"miskatonicmysteries:hastur"` to require a certain Octagram type.