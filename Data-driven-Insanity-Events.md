Simple Insanity Events can be added via datapacks. Their type is `miskatonicmysteries:insanity_event`, and they should be defined in the `miskatonicmysteries` folder.
Additionally, Insanity Events need a function that will be executed. This function should be defined in the `functions` folder, just like any normal function. 

Have an example:(the file is called wyrd_event.json)
```
{
  "type": "miskatonicmysteries:insanity_event",
  "baseChance": 0.8,
  "insanityThreshold": 700,
  "function": "mm_test:wyrd_effect"
}
```