These are the basic settings that determine how EnviroMine's core features will function in game and interact with the environment. If you wish to add specific settings and effects to custom blocks, entities or items from other mods then please refer to the custom object configurations page on how to add and configure them.

###General
* Allow Air Quality (Boolean) - Toggle Air Quality feature
* Allow Body Temperature (Boolean) - Toggle Body Temperature feature
* Allow Hydration (Boolean) - Toggle Hydration feature
* Allow Sanity (Boolean) - Toggle Sanity feature
* Check for updates (Boolean) - Toggle update notification in game
* Enable Physics (Boolean) - Toggle physics feature (disables landslides)
* Enable Physics Landslides (Boolean) - Toggle block sliding downhill
* Enable Villager Assistance (Boolean) - Toggle whether villagers can assist with your food/hydration/sanity
* Entity Physics Block ID (Integer) - Set the ID of the falling entity blocks used in physics
* Track NonPlayer entities (Boolean) - Enable stat tracking for animals/mobs

***

###Physics###
* Chunk Physics Delay (Long) - How long until an individual chunk's physics starts after loading
* World Start Delay (Long) - How long after world start until the physics system starts
* Consecutive Physics Update Cap (Integer) - Max updates per update pass
* Physics Interval (Integer) - How many ticks between update passes
* Physics Entity Fail-safe (Integer) - 0 = Disable, 1 = 512 physics limit per 8x8 area, 2 = delete excess entities
* Stone Cracks Before Falling (Boolean) - Toggle stone turning to cobblestone before falling
* Large Ice Cracking (Boolean) - Toggle distance limit on breaking ice lakes

***

###Speed Multipliers  
These adjust the speed at which each environmental effect affects players.

***

###World Generation
* Enable Village Mineshafts (Boolean) - Toggle Mineshafts in villages

***

###GUI Settings
* Show Gui Debugging Info (Boolean) - Toggle extra text info about the surrounding environment's effects
* Show Gui Icons (Boolean) - Toggle the small icons next to bars (Forced on for minimal mode)
* Show Gui Status Text (Boolean) - Toggle status percentage text (Forced on for minimal mode)
* Minimalistic Bars (Boolean) - Show only text and icons for status bars
* Position <status type> Bar (String) - Edit position of each status bar (Bottom_Left, Bottom_Right, Bottom_Center_Left, Bottom_Center_Right, Top_Left, Top_Right, Top_Center, Middle_Left, Middle_Right, 'Custom_#,#' (Custom_X(0-100),Y(0-100)))

...[WIP]...