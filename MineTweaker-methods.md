As of version 1.2.0, AbyssalCraft Integration now has support for MineTweaker, allowing you to add recipes to AbyssalCraft machines through MineTweaker scripts.<br>
The following information is meant for people who know how to use MineTweaker. If you are not one of them, [then click here](http://minetweaker3.powerofbytes.com/wiki/Main_Page#Tutorials_.281.7.X.29) for information on that.

The integration allows you to add Transmutator recipes, Crystallizer recipes, Creation Rituals, Infusion Rituals, modify information displayed in the Necronomicon and also allows you to add things to the Lesser Shoggoth Block blacklist and Food list.
***

### Transmutator recipes are added this way:<br>
`mods.abyssalcraft.Transmutator.addTransmutation(<input>, <output>, <exp>);`<br>
Where: `input` and `output` are ItemStacks, and `exp` is a float.<br>
**They can also be removed**:<br>
`mods.abyssalcraft.Transmutator.removeTransmutation(<input>);`<br>
Where: `input` is the input ItemStack that you want to remove a recipe for.
***

### Crystallizer recipes are added in two ways (to separate dual-output recipes with single-output recipes):<br>
**Single output:**<br>
`mods.abyssalcraft.Crystallizer.addSingleCrystallization(<input>, <output>, <exp>);`<br>
Where: `input` and `output` are Objects, and `exp` is a float.<br>
**Dual output:**<br>
`mods.abyssalcraft.Crystallizer.addCrystallization(<input>, <output1>, <output2>, <exp>);`<br>
Where: `input`, `output1` and `output2` are ItemStacks, and `exp` is a float.<br>
**They can also be removed**:<br>
`mods.abyssalcraft.Crystallizer.removeCrystallization(<input>);`<br>
Where: `input` is the input ItemStack that you want to remove a recipe for.
***

### Creation Rituals are added this way:<br>
`mods.abyssalcraft.CreationRitual.addRitual(<unlocalizedName>, <bookType>, <dimension>, <requiredEnergy>, <remnantHelp>, <item>, [offerings], nbt*)`<br>
Where: `unlocalizedName` is a String representing the ritual (later perfixed with "ac.ritual", and with a decription String which is "ac.ritual.\<unlocalizedName\>.desc").<br> `bookType` and `dimension` are integers, where bookType is the Necronomicon "level" required in order to perform the ritual (0 = Normal, 1 = Abyssal Wasteland, 2 = Dreadlands, 3 = Omothol and 4 = Abyssalnomicon) and dimension is the dimension where you can perform it (current ones are the Overworld, the Abyssal Wasteland, the Dreadlands, Omothol and the Dark Realm, unless a mod adds support for it's dimension). If you specify the dimension as -1, the ritual can be performed in any available dimension.<br> `requiredEnergy` is a float representing the amount of Potential Energy required in order to perform the ritual (currently has no use, unless the AbyssalCraft version used is later than 1.8.9, in which Potential Energy should be implemented into the mod).<br> `remnantHelp` is whether or not Remnants should aid in performing the ritual (currently has no effect).<br> `item` and `offerings` is a Object respective an array of Objects (with the maximum amount of 8), where `item` is the output, and `offerings` are the input (eg. items placed on the pedestals) The offerings should be specified as `[<modid:name>, <modid:name>, <modid:name> etc]` with the array size being 8 at most. The offerings can be OreDict entries as well as regular items.<br> The following is not available in 1.7.10 (added as of ACI 1.4.7):<br> `nbt` is a flag that determines if the ritual offerings should be NBT sensitive (eg. you can have it require a specific tag to be present on the inputs, and the ritual won't go through unless that tag is present), this is currently used for the rituals involving Buckets with the various fluids added by the mod (in Minecraft 1.9 and above), as those Items store their specific data in their NBT.<br>
\*This is optional<br>
**They can also be removed**:<br>
`mods.abyssalcraft.CreationRitual.removeRitual(<output>)`<br>
Where: `output` is the Object output of the ritual(s) you want to remove.
***

### Infusion Rituals are added this way:<br>
`mods.abyssalcraft.InfusionRitual.addRitual(<unlocalizedName>, <bookType>, <dimension>, <requiredEnergy>, <remnantHelp>, <item>, <sacrifice>, [offerings], nbt*, [tags]*)`<br>
Where: `unlocalizedName` is a String representing the ritual (later perfixed with "ac.ritual", and with a decription String which is "ac.ritual.\<unlocalizedName\>.desc").<br> `bookType` and `dimension` are integers, where bookType is the Necronomicon "level" required in order to perform the ritual (0 = Normal, 1 = Abyssal Wasteland, 2 = Dreadlands, 3 = Omothol and 4 = Abyssalnomicon) and dimension is the dimension where you can perform it (current ones are the Overworld, the Abyssal Wasteland, the Dreadlands, Omothol and the Dark Realm, unless a mod adds support for it's dimension). If you specify the dimension as -1, the ritual can be performed in any available dimension.<br> `requiredEnergy` is a float representing the amount of Potential Energy required in order to perform the ritual (currently has no use, unless the AbyssalCraft version used is later than 1.8.9, in which Potential Energy should be implemented into the mod).<br> `remnantHelp` is whether or not Remnants should aid in performing the ritual (currently has no effect).<br> `item` , `sacrifice` and `offerings` are Objects respective an array of Objects (with the maximum amount of 8), where `item` is the output, `sacrifice` is the item placed on the altar and `offerings` are the input (eg. items placed on the pedestals). The offerings should be specified as `[<modid:name>, <modid:name>, <modid:name> etc]` with the array size being 8 at most. The offerings and the sacrifice can be OreDict entries as well as regular items.<br> The following are not available in 1.7.10 (added as of ACI 1.4.7):<br> `nbt` is a flag that determines if the ritual offerings should be NBT sensitive (eg. you can have it require a specific tag to be present on the inputs, and the ritual won't go through unless that tag is present), this is currently used for the rituals involving Buckets with the various fluids added by the mod (in Minecraft 1.9 and above), as those Items store their specific data in their NBT.<br> `tags` is an array of names of NBT tags you want to transfer from the sacrifice to the output item (can be enchantments, provided the sacrifice is enchantable, and has the potential to have enchantments added to it).<br>
\*This is optional<br>
**They can also be removed**:<br>
`mods.abyssalcraft.InfusionRitual.removeRitual(<output>)`<br>
Where: `output` is the Object output of the ritual(s) you want to remove.
***

### Potion/AoE Potion Rituals are added this way:<br>
`mods.abyssalcraft.PotionRitual.addRitual(<unlocalizedName>, <bookType>, <dimension>, <requiredEnergy>, <remnantHelp>, <potion>, [offerings], nbt*)`<br>
`mods.abyssalcraft.PotionAoERitual.addRitual(<unlocalizedName>, <bookType>, <dimension>, <requiredEnergy>, <remnantHelp>, <potion>, [offerings], nbt*)`<br>
Where: `unlocalizedName` is a String representing the ritual (later perfixed with "ac.ritual", and with a decription String which is "ac.ritual.\<unlocalizedName\>.desc").<br> `bookType` and `dimension` are integers, where bookType is the Necronomicon "level" required in order to perform the ritual (0 = Normal, 1 = Abyssal Wasteland, 2 = Dreadlands, 3 = Omothol and 4 = Abyssalnomicon) and dimension is the dimension where you can perform it (current ones are the Overworld, the Abyssal Wasteland, the Dreadlands, Omothol and the Dark Realm, unless a mod adds support for it's dimension). If you specify the dimension as -1, the ritual can be performed in any available dimension.<br> `requiredEnergy` is a float representing the amount of Potential Energy required in order to perform the ritual (currently has no use, unless the AbyssalCraft version used is later than 1.8.9, in which Potential Energy should be implemented into the mod).<br> `remnantHelp` is whether or not Remnants should aid in performing the ritual (currently has no effect).<br> `offerings` is an array of Objects (with the maximum amount of 8), where `offerings` are the input (eg. items placed on the pedestals). The offerings should be specified as `[<modid:name>, <modid:name>, <modid:name> etc]` with the array size being 8 at most. The offerings can be OreDict entries as well as regular items.<br> `potion` is the ID of the Potion to add/spread through the ritual (this is a numerical ID in 1.7.10, and a String `modid:name` ID in 1.8.9 and above).<br> The following is not available in 1.7.10:<br> `nbt` is a flag that determines if the ritual offerings should be NBT sensitive (eg. you can have it require a specific tag to be present on the inputs, and the ritual won't go through unless that tag is present), this is currently used for the rituals involving Buckets with the various fluids added by the mod (in Minecraft 1.9 and above), as those Items store their specific data in their NBT.<br>
\*This is optional<br>
**They can also be removed**:<br>
`mods.abyssalcraft.PotionRitual.removeRitual(<output>)`<br>
`mods.abyssalcraft.PotionAoERitual.removeRitual(<output>)`<br>
Where: `output` is the ID if the Potion output of the ritual(s) you want to remove ((this is a numerical ID in 1.7.10, and a String `modid:name` ID in 1.8.9 and above).
***

### Enchantment Rituals are added this way (1.8.9+):<br>
`mods.abyssalcraft.EnchantmentRitual.addRitual(<unlocalizedName>, <bookType>, <dimension>, <requiredEnergy>, <remnantHelp>, <enchantment>, [offerings], nbt*)`<br>
Where: `unlocalizedName` is a String representing the ritual (later perfixed with "ac.ritual", and with a decription String which is "ac.ritual.\<unlocalizedName\>.desc").<br> `bookType` and `dimension` are integers, where bookType is the Necronomicon "level" required in order to perform the ritual (0 = Normal, 1 = Abyssal Wasteland, 2 = Dreadlands, 3 = Omothol and 4 = Abyssalnomicon) and dimension is the dimension where you can perform it (current ones are the Overworld, the Abyssal Wasteland, the Dreadlands, Omothol and the Dark Realm, unless a mod adds support for it's dimension). If you specify the dimension as -1, the ritual can be performed in any available dimension.<br> `requiredEnergy` is a float representing the amount of Potential Energy required in order to perform the ritual (currently has no use, unless the AbyssalCraft version used is later than 1.8.9, in which Potential Energy should be implemented into the mod).<br> `remnantHelp` is whether or not Remnants should aid in performing the ritual (currently has no effect).<br> `offerings` is an array of Objects (with the maximum amount of 8), where `offerings` are the input (eg. items placed on the pedestals). The offerings should be specified as `[<modid:name>, <modid:name>, <modid:name> etc]` with the array size being 8 at most. The offerings can be OreDict entries as well as regular items.<br> `enchantment` is the ID of the Enchantment (`modid:name`), with the optional to also include a level (eg. `minecraft:sharpness:5` for Sharpness V). It defaults to level 1 if no level is specified.<br> `nbt` is a flag that determines if the ritual offerings should be NBT sensitive (eg. you can have it require a specific tag to be present on the inputs, and the ritual won't go through unless that tag is present), this is currently used for the rituals involving Buckets with the various fluids added by the mod (in Minecraft 1.9 and above), as those Items store their specific data in their NBT.<br>
\*This is optional<br>
**They can also be removed**:<br>
`mods.abyssalcraft.CreationRitual.removeRitual(<output>)`<br>
Where: `output` is the Object output of the ritual(s) you want to remove.
***

### Necronomicon Stuff:<br>
As of ACI 1.4.0, you can now edit the Necronomicon! The things you can do is add/edit/remove Chapters (collections of Pages), and add/edit/remove Pages (simply a Page, can be plain text, an ItemStack, a Crafting Recipe or an Image with text underneath). There's currently 232 editable Pages, so you have A LOT of things to mess around with.<br>

**Adding a Chapter:**<br>
`mods.abyssalcraft.necronomicon.internal.addChapter(<uniqueidentifier>, <chaptertitle>, <necroDataUniqueidentifier>)`<br>
Where:<br>
`uniqueidentifier` is a String representing the Category (should be unique for the NecroData, eg. only a single Category can have a specific identifier)<br>
`chaptertitle` is a String representing a title (either localized, if possible in the .zs file, or just a name)<br>
`necroDataUniqueidentifier` is a String representing the NecroData you want to add your category to.<br>
There will be a list at the bottom of the page naming all used NecroData and Category identifiers.<br>

**Removing a Chapter:**<br>
`mods.abyssalcraft.necronomicon.internal.removeChapter(<uniqueidentifier>, <necroDataUniqueidentifier>)`<br>
Where:<br>
`uniqueidentifier` is a String representing the Category (should be unique for the NecroData, eg. only a single Category can have a specific identifier) you want to remove<br>
`necroDataUniqueidentifier` is a String representing the NecroData you want to remove the category from.<br>

**Adding Pages:**<br>
`mods.abyssalcraft.necronomicon.internal.addNormalPage(<pageNum>, <pagetext>, <chapterIdentifier>, <necrodataIdentifier>)`<br>

`mods.abyssalcraft.necronomicon.internal.addItemPage(<pageNum>, <displayitem>, <pagetext>, <chapterIdentifier>, <necrodataIdentifier>)`<br>

`mods.abyssalcraft.necronomicon.internal.addImagePage(<pageNum>, <resourcepath>, <pagetext>, <chapterIdentifier>, <necrodataIdentifier>)`<br>

`mods.abyssalcraft.necronomicon.internal.addCraftingPage(<pageNum>, <output>, <pagetext>, <chapterIdentifier>, <necrodataIdentifier>)`<br>

`mods.abyssalcraft.necronomicon.internal.addCraftingPage(<pageNum>, <output>, [inputs], <pagetext>, <chapterIdentifier>, <necrodataIdentifier>)`<br>

**1.8.9 and above only**
`mods.abyssalcraft.necronomicon.internal.addURLPage(<pageNum>, <url>, <pagetext>, <chapterIdentifier>, <necrodataIdentifier>)`<br>

Where:
`pageNum` is a Integer representing the Page's number (setting that as the number of an already existing page will override it).<br>
`pagetext` is a String representing the text displayed on the page (localized string or plain text).<br>
`chapterIdentifier` is a String representing the identifier of the Chapter this Page should be added to.<br>
`necrodataIdentifier` is a String representing the identifier of the NecroData the aforementioned Chapter belongs to.<br>
`displayitem` is an ItemStack used to display on the Page. Only that type is allowed.<br>
`resourcepath` is a String representing a ResourceLocation to an image (like 'modid:path/to/texture.png", or "path/to/texture.png" which would default to Minecraft's texture resources).<br>
`output` is a Item/Block/ItemStack representing the output of a Crafting Recipe (if used without the array, any registered recipe will automatically be fetched).<br>
`inputs` is an array of Items/Blocks/ItemStacks used to display the recipe (in cases where you want to show a specific recipe for something with multiple recipes). In it's code form, it can accept null values, as it requires 9 Objects (so if there's a substitute for null Objects, use that for any blanks in the recipe).<br>
`url` is a website URL pointing to an image. The format of the image should be the same as that which you'd use for a ResourceLocation-based image.<br>

**Removing a Page:**<br>
`mods.abyssalcraft.necronomicon.internal.removePage(<pagenum>, <chapterIdentifier>, <necrodataIdentifier>)`<br>
Where:<br>
`pageNum` is a Integer representing the number of the Page to be removed.<br>
`chapterIdentifier` is a String representing the identifier of the Chapter this Page should be removed from.<br>
`necrodataIdentifier` is a String representing the identifier of the NecroData the aforementioned Chapter belongs to.<br>
***

###Used Identifiers:<br>
It should be noted that not all Chapter identifiers are used in every NecroData instance.<br>

**NecroData:**
* greatoldones
* overworld
* abyssalwasteland
* dreadlands
* omothol
* darkrealm
* rituals
* miscinfo

**Chapter:**
* outergods
* greatoldones
* materials
* progression
* entities
* specialmaterials
* armortools
* gettingstarted
* potentialenergy
* enchantments

***

### The Lesser Shoggoth Lists are used this way:<br>
As of ACI 1.4.2, you can now add Blocks to the Lesser Shoggoth Block blacklist (used to prevent the Lesser Shoggoths from converting certain blocks into Shoggoth Ooze) and add Entities to the Lesser Shoggoth Food list (used to specify what the Lesser Shoggoth should consider food) through MineTweaker! Due to these lists being separated from the internal ones, they should be empty by default (unless another mod present adds things to them), so there will only be methods for adding things to them.

**Listing an Entity as food**:<br>
`mods.abyssalcraft.shoggoth.addShoggothFood(<clazz>)`<br>
Where: `clazz` is a String representing the code path to a Entity class that extends `EntityLivingBase` (essentially any living Entity).<br>
*Example:* `"net.minecraft.entity.monster.EntitySpider"` would point to the Spider Entity.<br>

**Blacklisting a Block**:<br>
This method is not available for 1.7.10 (due to some required adjustments not being present at the time when that branch was discontinued).<br>
`mods.abyssalcraft.shoggoth.addShoggothBlacklist(<block>)`<br>
Where: `block` is an ItemStack containing a Block (`<minecraft:dirt>` for a Dirt Block etc.).<br>