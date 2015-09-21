As of version 1.2.0, AbyssalCraft Integration now has support for MineTweaker, allowing you to add recipes to AbyssalCraft machines through MineTweaker scripts.<br>
The following information is meant for people who know how to use MineTweaker. If you are not one of them, [then click here](http://minetweaker3.powerofbytes.com/wiki/Main_Page#Tutorials_.281.7.X.29) for information on that.

The integration allows you to add Transmutator recipes, Crystallizer recipes, Creation Rituals and Infusion Rituals.
***

### Transmutator recipes are added this way:<br>
`mods.abyssalcraft.Transmutator.addTransmutation(<input>, <output>, <exp>);`<br>
Where: `input` and `output` are Objects, and `exp` is a float.
***

### Crystallizer recipes are added in two ways (to separate dual-output recipes with single-output recipes):<br>
**Single output**:<br>
`mods.abyssalcraft.Crystallizer.addSingleCrystallization(<input>, <output>, <exp>);`<br>
Where: `input` and `output` are Objects, and `exp` is a float.<br>
**Dual output**:<br>
`mods.abyssalcraft.Crystallizer.addCrystallization(<input>, <output1>, <output2>, <exp>);`<br>
Where: `input`, `output1` and `output2` are Objects, and `exp` is a float.<br>
***

### Creation Rituals are added this way:<br>
`mods.abyssalcraft.CreationRitual.addRitual(<unlocalizedName>, <bookType>, <dimension>, <requiredEnergy>, <remnantHelp>, <item>, [offerings])`<br>
Where: `unlocalizedName` is a String representing the ritual (later perfixed with "ac.ritual", and with a decription String which is "ac.ritual.<unlocalizedName>.desc").<br> `bookType` and `dimension` are integers, where bookType is the Necronomicon "level" required in order to perform the ritual (0 = Normal, 1 = Abyssal Wasteland, 2 = Dreadlands, 3 = Omothol and 4 = Abyssalnomicon) and dimension is the dimension where you can perform it (current ones are the Overworld, the Abyssal Wasteland, the Dreadlands, Omothol and the Dark Realm, unless a mod adds support for it's dimension). If you specify the dimension as -1, the ritual can be performed in any available dimension.<br> `requiredEnergy` is a float representing the amount of Potential Energy required in order to perform the ritual (currently has no use, unless the AbyssalCraft version used is later than 1.8.9, in which Potential Energy should be implemented into the mod).<br> `remnantHelp` is whether or not Remnants should aid in performing the ritual (currently has no effect).<br> `item` and `offerings` is a Object respective an array of Objects (with the maximum amount of 8), where `item` is the output, and `offerings` are the input (eg. items placed on the pedestals) The offerings should be specified as `[<modid:name>, <modid:name>, <modid:name> etc]` with the array size being 8 at most. The offerings can be OreDict entries as well as regular items.<br>
**They can also be removed**:<br>
`mods.abyssalcraft.CreationRitual.removeRitual(<output>)`<br>
Where: `output` is the Object output of the ritual(s) you want to remove.
***

### Infusion Rituals are added this way:<br>
`mods.abyssalcraft.InfusionRitual.addRitual(<unlocalizedName>, <bookType>, <dimension>, <requiredEnergy>, <remnantHelp>, <item>, <sacrifice>, [offerings])`<br>
Where: `unlocalizedName` is a String representing the ritual (later perfixed with "ac.ritual", and with a decription String which is "ac.ritual.<unlocalizedName>.desc").<br> `bookType` and `dimension` are integers, where bookType is the Necronomicon "level" required in order to perform the ritual (0 = Normal, 1 = Abyssal Wasteland, 2 = Dreadlands, 3 = Omothol and 4 = Abyssalnomicon) and dimension is the dimension where you can perform it (current ones are the Overworld, the Abyssal Wasteland, the Dreadlands, Omothol and the Dark Realm, unless a mod adds support for it's dimension). If you specify the dimension as -1, the ritual can be performed in any available dimension.<br> `requiredEnergy` is a float representing the amount of Potential Energy required in order to perform the ritual (currently has no use, unless the AbyssalCraft version used is later than 1.8.9, in which Potential Energy should be implemented into the mod).<br> `remnantHelp` is whether or not Remnants should aid in performing the ritual (currently has no effect).<br> `item` , `sacrifice` and `offerings` are Objects respective an array of Objects (with the maximum amount of 8), where `item` is the output, `sacrifice` is the item placed on the altar and `offerings` are the input (eg. items placed on the pedestals). The offerings should be specified as `[<modid:name>, <modid:name>, <modid:name> etc]` with the array size being 8 at most. The offerings and the sacrifice can be OreDict entries as well as regular items.<br>
**They can also be removed**:<br>
`mods.abyssalcraft.InfusionRitual.removeRitual(<output>)`<br>
Where: `output` is the Object output of the ritual(s) you want to remove.