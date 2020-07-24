Chemistry recipes are -just like normal crafting recipes- added in the recipes folder. 
Their type is `miskatonicmysteries:chemistry_recipe`.

Have an example:
```
{
  "type": "miskatonicmysteries:chemistry_recipe",
  "ingredients": [
    {"item": "minecraft:poppy"},
    {"item": "minecraft:poppy"},
    {"item": "minecraft:sugar"},
    {"item": "minecraft:sugar"},
    {"item": "minecraft:wheat"}
  ],
  "color": 16750336,
  "output": [
    {
      "in": {"item": "minecraft:glass_bottle"},
      "out": {"item": "miskatonicmysteries:laudanum"}
    },
    {
      "in": {"item": "minecraft:glass_bottle"},
      "out": {"item": "miskatonicmysteries:laudanum"}
    }
  ]
}
```

This is the standard recipe for Laudanum. It takes 2 Poppies, 2 Sugar and Wheat to create two potential Laudanum items.

