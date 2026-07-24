# COMMANDS: 
> `/cybernetics keepCyberware <true/false>`
Allows the player to temporarily activate/deactivate the keepCyberware gamerule. It will stay active until the session ends. 

> `/cybernetics implants install @s <item>` 
Allows the player to install cybernetics without a Surgery Setup. 

> `/cybernetics implants remove @s <item>` 
Allows the player to uninstall cybernetics without a Surgery Setup. 

> `/cybernetics implants clear @s` 
Allows the player to clear all cybernetics and revert to default organs. 

> `/cybernetics implants list @s` 
Creates and displays a list of the player's cybernetics. 

***

### CONFIGS: 

> **BASE_HUMANITY** - `Default: 100`  |  Allows for custom max humanity values between 50-1000

> **KEEP_CYBERWARE** - `Default: False`  |  Allows players to retain cyberware on death when enabled 

> **SURGERY_DAMAGE_SCALING** - `Default: False`  |  Makes surgery damage scale with implant/removal count when enabled (this can kill you) 

> **EPILEPSY_MODE** - `Default: False`  |  Disables anything that might cause an epileptic seizure 

> **DURABILITY** - `Default: ENABLED`  |  Toggles Durability on implants (including wetware and default organs) 
* `ENABLED - This enables durability for all implants and default organs. (This should be the default)`
* `ONLY_IMPLANTS - This enables durability for all implants (including wetware), but not including default organs.`
* `ONLY_CYBERNETICS - This enables durability for all implants, but not wetware or default organs.`
* `DISABLED - Disables durability on any implants (everything is max durability at all times).`

> **TATTOO_UPLOAD_MODE** - `Default: ANY_PLAYER_AUTO_APPROVE`  |  Determines how tattoo uploads are handled 
* `SERVER_FILES_ONLY = Only PNGs manually placed in the server tattoo folder are available.`
* `OP_ONLY_AUTO_APPROVE = Only operators may upload tattoos, and uploads are immediately approved.`
* `ANY_PLAYER_PENDING_APPROVAL = Any player may upload tattoos, but uploads must be approved by an admin before appearing.`
* `ANY_PLAYER_AUTO_APPROVE = Any player may upload tattoos, and uploads are immediately approved. Not recommended for public servers.`

>     **CYBERZOMBIE_SPAWN_WEIGHT** = 10  |  Determines frequency of spawning

>     **CYBERZOMBIE_MIN_GROUP** = 1  |  Determines minimum possible amount to spawn

>     **CYBERZOMBIE_MAX_GROUP** = 3  |  Determines maximum possible amount to spawn

>     **CYBERSKELETON_SPAWN_WEIGHT** = 10  |  Determines frequency of spawning

>     **CYBERSKELETON_MIN_GROUP** = 1  |  Determines minimum possible amount to spawn

>     **CYBERSKELETON_MAX_GROUP** = 3  |  Determines maximum possible amount to spawn

>     **HOGBOY_SPAWN_WEIGHT** = 5  |  Determines frequency of spawning

>     **HOGBOY_MIN_GROUP** = 1  |  Determines minimum possible amount to spawn

>     **HOGBOY_MAX_GROUP** = 4  |  Determines maximum possible amount to spawn

>     **PUNKLIN_SPAWN_WEIGHT** = 10  |  Determines frequency of spawning

>     **PUNKLIN_MIN_GROUP** = 3  |  Determines minimum possible amount to spawn

>     **PUNKLIN_MAX_GROUP** = 7  |  Determines maximum possible amount to spawn

>     **PIGSTROM_SPAWN_WEIGHT** = 14  |  Determines frequency of spawning

>     **PIGSTROM_MIN_GROUP** = 4  |  Determines minimum possible amount to spawn

>     **PIGSTROM_MAX_GROUP** = 8  |  Determines maximum possible amount to spawn

> **ENGINEERING_DECONSTRUCT_ROLLS**  |  Determines what items are returned by the Engineering Table Deconstructor for fresh cyberware

> **ENGINEERING_SCAVENGED_DECONSTRUCT_ROLLS**  |  Determines what items are returned by the Engineering Table Deconstructor for scavenged cyberware

> **ENTITY_SLOT_ROLLS**  |  Determines the likelihood of cyberentities spawning with items in specific slot types 

> **ENTITY_CYBERWARE_ROLLS**  |  Determines what cyberware cyberentities can spawn with, and the likelihood as well 