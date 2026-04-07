[![cybernetics-logo.png](https://i.postimg.cc/wv2DxdLY/cybernetics-logo.png)](https://postimg.cc/Q9BFSwff)

***

# GETTING STARTED:
1. Craft an Engineering Table. This will be the basis for your revolution. With this you can craft and disassemble all cyberware. 
2. Find a Netherite Quantum Processor. You can get this from Nether Fortresses, Bastions, and even Ominous Vaults. This will allow you to build the Robosurgeon, a thinking machine capable of installing cybernetic implants into your body. Open the GUI to configure your cybernetic build. 
3. Craft a Surgery Chamber. Put the Robosurgeon on top of it and you'll be able to install cyberware by walking in and closing the door behind you. 

***

# UNDERSTANDING THE BASICS: 
### ENERGY:
Almost all of the cyberware has an energy requirement. To power your cyberware, you need an energy generator (cyberware that GENERATES energy rather than consuming it). To store that energy for later use, you'll need to install some batteries. There are three kinds: Internal Battery (can hold 500 energy each), Dense Battery (can hold 5000 energy, but can only be charged by standing on the Charging Block), and Marrow Battery (can hold 250 energy each). 
Keep in mind that if you install cyberware without fulfilling the energy requirement, you could be stuck, unable to use your cyberware. 

***

### HUMANITY: 
All cyberware has a humanity consumption value. Your humanity is the stat that defines how much cyberware your body can tolerate before rejecting. Cyberware Rejection appears as a few distinct symptoms: Nausea, dizziness, general fatigue and weakness, and body pains that increase in severity. There are two main ways to combat Cyberware Rejection. The first is to ease up on the cyberware. If that simply won't cut it for you, you can use Neuropozyne to temporarily mitigate the effects. 

***

### CRAFTING BLOCKS: 
* ENGINEERING TABLE - Allows the user to craft Cyberware. 
* GRAFTING TABLE - Allows the user to graft together biological components to make Wetware Upgrades. 

***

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

> **Base Humanity Value** - `Default: 100`  |  Allows for custom max humanity values between 50-1000

> **Keep Cyberware On Death** - `Default: False`  |  Allows players to retain cyberware on death when enabled 

> **Scale Surgery Damage** - `Default: False`  |  Makes surgery damage scale with implant/removal count when enabled (this can kill you) 

> **Epilepsy Mode** - `Default False`  |  Disables anything that might cause an epileptic siezure 

> **Engineering Table Deconstruction Rolls**  |  Determines what items are returned by the Engineering Table Deconstructor for fresh cyberware

> **Engineering Table Scavenged Deconstruction Rolls**  |  Determines what items are returned by the Engineering Table Deconstructor for scavenged cyberware

> **Entity Slot Rolls**  |  Determines the likelihood of cyberentities spawning with items in specific slot types 

> **Entity Cyberware Rolls**  |  Determines what cyberware cyberentities can spawn with, and the likelihood as well 