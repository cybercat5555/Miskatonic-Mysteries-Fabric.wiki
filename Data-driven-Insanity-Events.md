Simple Insanity Events can be added via data-packs. Their type is `miskatonicmysteries:insanity_event`, and they should be defined in the `miskatonicmysteries` folder.
Additionally, Insanity Events need a function that will be executed. This function should be defined in the `functions` folder, just like any normal function. 

Have an example: (the file is called wyrd_event.json, the data-pack mm_test)
```
{
  "type": "miskatonicmysteries:insanity_event",
  "baseChance": 0.8,
  "insanityThreshold": 700,
  "function": "mm_test:wyrd_effect"
}
```

**`baseChance`** defines the chance (1 = 100%) for the event to occur once it's selected out of the list of possible events.

**`insanityThreshold`** defines the sanity level under which (<=) the Insanity Event can happen. 

**`function`** the function that will be called, must be defined in the `functions` folder.


This insanity event will trigger once the player has a sanity level below 700, there being an 80% chance of it occurring when it's selected.
When triggered, the player will gain 10 xp, as well as nausea: 
```
xp add @p 10
effect give @p minecraft:nausea
```