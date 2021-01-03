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

## Some Information on Insanity Event Selection
Insanity Events are selected from a List (or, technically, a Map) of all existing Insanity Events. These are filtered by their insanityThreshold value, so only those that have a value greater than or equal to the player's sanity can occur. 
Out of these possible events, one is randomly selected. If it does occur, based on the baseChance, it will be executed. Otherwise, the process is repeated n times, until it is successful. Here, n is the amount of tries defined in the Config (default: 3).

Also, the cap for sanity is 1000.