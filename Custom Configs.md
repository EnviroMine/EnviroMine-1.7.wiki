###Overview

Custom configuration files can change how any item or block is treated within the EnviroMine mod. If you are a mod pack developer and require customization of the effects of blocks and items or how physics handles them then this is the way to do it.

Custom configuration files can be created within "config/enviromine/CustomProperties" and are formatted like most general configs read by forge. The 'Defaults.cfg' will always be found there and can be uses as a brief reference on how to format your own files.

We've made it easy to create your own custom configs and test them in Minecraft without ever having to close and re-open the game. EnviroMine has two keyboard shortcuts for this purpose, by default these are:

* Shift+J - Add the currently held item/armor to MyCustom.cfg or the entity/block you are looking at if your hand is empty.
* Shift+K - Reload and apply all configs.

We will eventually allowing the editing of these configs from within the game but for now you will have to edit them manually and use the in game reload key to apply the changes.

If you require the configs to be more organized and manageable then you may move the generated configs into their own file and EnviroMine will read them all the same. This is especially handy if you have a large amount of mods and need to find items from each one quickly instead of sorting through hundreds of entries packed into a single file. Keep in mind however that the files are read in alphabetical order and the last entry processed will replace any duplicates read before hand (including hard coded defaults).

There is one scenario where this does not apply and that is when one entry uses a metadata wild card and another does not. In this case the entry with a specified metadata is used for that specific subtype and the wild card is used for all others. This can be used in mods where a whole set of sub-blocks require a custom config except for one or more in particular.

***

###Block Config

* Name (String)- Block's Name ID
* MetaID (Integer)- Blocks Meta ID (use -1 for all subtypes)
* DropName (String)- ID of block you want to Drop when physics is called
* DropMetaID (Integer)- Meta ID of block you want to Drop when physics is called (-1 drops original meta)
* DropNumber (Integer)- Drops x number of "DropName" ID or 0 sets physics to drop block. 
* Enable Temperature (Boolean)- Does block affect Ambient Temperature around block
* Temperature (Double)- Temperature of Block in Celsius
* Air Quality (Double)- Add/Subtract Air Quality around block to nearby entities
* Sanity (Double)- Add/Subtract Sanity around block to nearby entities
* Stability (String)- Select Stability Type of this block (Default: loose) (See Stability Types)
* Slides (Boolean)- Acts like EnviroMine Sand/Gravel and will Slide any direction if it can
* Slides When Wet (Boolean)- Sets if Block will cause landslides while Raining 

***

###Item Config

* Name (String)- Item's Name ID
* Damage (Integer)- Item's damage (use -1 for all subtypes)
* Enable Ambient Temperature (Boolean)- Enables the ambient temperature effects
* Ambient {stat name} (Double)- What influence the item has while in the player's hotbar
* Effect {stat name} (Double)- What effect the item will have when consumed (consumables only)

***

###Armor Config
* ID (String) - Armor's ID
* Temp Add - Night (Double) - This will Add/Subtract while wearing at night.
* Temp Add - Shade (Double) - This will Add/Subtract while wearing in shaded areas.
* Temp Add - Sun (Double) - This will Add/Subtract while wearing it in the sun.
* Temp Multiplier - Night (Double) - This will multiply EnviroMine's Rise/Drop Temps at Night.
* Temp Multiplier - Shade (Double) -This will multiply EnviroMine's Rise/Drop Temps in Shaded areas.
* Temp Multiplier - Sun (Double) - This will multiply EnviroMine's Rise/Drop Temps while in the sun.
* Sanity (Double) - Will Rise/Lower Sanity each EnviroMine game tick .
* Air (Double) - Will Rise/Lower Sanity each EnviroMine game tick .
* Allow Camel Pack (Boolean) - True/False if this armor can have a camel pack attached. (Only available on chestplates)

***


###Biome's Config
* Biome ID (Integer)-Biome's  Game ID
* Allow Config Override (Boolean)- True/False to use these custom settings
* Water Quality (String)- Sets what type of water is found in this biome (clean, dirty, salt, or cold)
* Ambient Temperature (Double)- Set Base Temperature of Biome in Celsius 
* Temp Rate (Double)- Increase/Decrease how fast your Temperature changes in biome Triggered each EnviroMine game tick
* Sanity Rate (Double)- Increase/Decrease how fast your Sanity changes in biome Triggered each EnviroMine game tick
* Dehydrate Rate(Double)- Increase how fast your Dehydration changes in biome Triggered each EnviroMine game tick

***

###Dimension Config
* Dimension ID (Integer)- Dimension ID
* Allow Config Override (Boolean)- True/False to use these custom settings
* Track Sanity(Boolean)- Turns off Sanity Tracking for this dimension
* Dark Affects Sanity(Boolean)- Dark doesn't effects sanity in this dimension
* Sanity Multiplier (Double)- Multiply speed at which sanity affects player
* Track Air Quality (Boolean)- Turns off Air Quality Tracking for this dimension
* Air Quality Multiplier (Double)- Multiply Air Quality rate that affects player
* Track Hydration (Boolean)- Turns off Hydration Tracking for this dimension
* Hydration Multiplier (Double)- Multiply Hydration speed rate that affects player
* Track Temperature (Boolean)- Turns off Temperature Tracking for this dimension
* Temperature Multiplier (Double)- Multiply Temperature speed rate that affects player
* Day/Night Affects Temp (Boolean)- True/False Does Day/Night have effect on Ambient Temperature
* Weather Affects Temp (Boolean)- True/False Does Weather have effect on Ambient Temperature
* Generate Mineshafts (Boolean)- True/False Does this dimension generate EnviroMine's mineshafts
* Where is Sea Level (Integer)- Used to set level that mineshafts generate (Default:64)

<nowiki>*</nowiki>Upcoming feature; not available in current versions