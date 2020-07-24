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

**`ingredients`** are the items needed to create the `outputs`, all written in a json array. There may be 5 ingredients at max, and ingredients may be described as tags.

**`color`** the color of the smoke particles that will display after the recipe is completed, in a decimal color code (default 0 (black)).

**`output`** the output of the recipe, described as potential item objects in an array, where `in` is the item (ingredient) consumed to create `out` (item stack). There may be up to 3 output potential items.

