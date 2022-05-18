Miskatonic Mysteries allows players to add their own content via [data packs](https://minecraft.gamepedia.com/Tutorials/Creating_a_data_pack). 
To add MM-specific content, create a sub-folder called `miskatonicmysteries` in your data pack. You may deposit all `json` files adding content to the mod here. Do note that content that adds/modifies recipes is added in the `recipes` folder as usual.

As of now, data-driven contents includes:
* [Chemistry Recipes](https://github.com/cybercat5555/Miskatonic-Mysteries-Fabric/wiki/Data-driven-Chemistry-Recipes) (`recipes`)
* ~~[Insanity Inducers](https://github.com/cybercat5555/Miskatonic-Mysteries-Fabric/wiki/Data-driven-Insanity-Inducers) (`miskatonicmysteries`)~~
* ~~[Insanity Events](https://github.com/cybercat5555/Miskatonic-Mysteries-Fabric/wiki/Data-driven-Insanity-Events) (`miskatonicmysteries` and `functions`)~~
* ~~[Rites](https://github.com/cybercat5555/Miskatonic-Mysteries-Fabric/wiki/Data-driven-Rites) (`miskatonicmysteries` and `functions`)~~

Note that with the exception of Chemistry Recipes, most data-driven content is registered in standard registries, which freeze on runtime. This means /reload won't work on them (you can however manipulate the according function files) 


