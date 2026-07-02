[![cybernetics-logo.png](https://i.postimg.cc/wv2DxdLY/cybernetics-logo.png)](https://postimg.cc/Q9BFSwff)

***

# GETTING STARTED:
1. Craft an Engineering Table. This will be the basis for your revolution. With this you can craft and disassemble all cyberware. 
2. Find a Ripper Clinic. In this building you will find a Surgery Table and a Ripper who will install your cyberware for you. Be wary though, if his Trustworthiness is too low, he might steal an implant from you instead of installing it. To increase his Trustworthiness, show him how profitable you are by trading with him. 
3. Find a Netherite Quantum Processor. You can get this from Nether Fortresses, Bastions, and even Ominous Vaults. This will allow you to build the Robosurgeon, a thinking machine capable of installing cybernetic implants into your body. Open the GUI to configure your cybernetic build. 
4. Craft a Surgery Chamber. Put the Robosurgeon on top of it and you'll be able to install cyberware by walking in and closing the door behind you. 

***

# UNDERSTANDING THE BASICS: 
### ENERGY:
Almost all of the cyberware has an energy requirement. To power your cyberware, you need an energy generator (cyberware that GENERATES energy rather than consuming it). To store that energy for later use, you'll need to install some batteries. There are three kinds: Internal Battery (can hold 500 energy each), Dense Battery (can hold 5000 energy, but can only be charged by standing on the Charging Block), and Marrow Battery (can hold 250 energy each). 
Keep in mind that if you install cyberware without fulfilling the energy requirement, you could be stuck, unable to use your cyberware. 

***

### HUMANITY/DATA INTEGRITY: 
All cyberware has a Humanity consumption value. Your Humanity is the stat that defines how much cyberware your body can tolerate before rejecting. Cyberware Rejection appears as a few distinct symptoms: Nausea, dizziness, general fatigue and weakness, and body pains that increase in severity. There are two main ways to combat Cyberware Rejection. The first is to ease up on the cyberware. If that simply won't cut it for you, you can use Neuropozyne to temporarily mitigate the effects. 

(WIP: NOT UPDATED YET) However, to completely avoid the need for constant dosing and implant management, you can install a Cerebral Processing Unit. This allows you to completely abandon your Humanity, changing the value to Data Integrity. Being a digital consciousness has some minor issues though. It turns out that housing a human mind on an OS is pretty caustic for the OS. In the span of a week, your digital mind can chip away at it's own code, degrading it, abstracting it, and eventually driving you to Rejection. To fix this, users can enter a sleep mode, where Integrity Restoration Subroutines can be executed, repairing damaged code, and reverting users to a stable state. A fair price to be able to cram as many implants as you want. 

***

### CRAFTING BLOCKS: 
* ENGINEERING TABLE - Allows the user to craft Cyberware. 
* GRAFTING TABLE - Allows the user to graft together biological components to make Wetware Upgrades. 

***

### SURGERY: 
* SURGERY TABLE - A bed that allows a nearby Ripper or player to install your cybernetics. To open the UI, right click the table. To lay on the table, shift-right click the table. To let a Ripper perform surgery on you, pay him emeralds in his Payment UI. To perform surgery on another player while they are on the table, shift-right click them to begin the surgery minigame. To view/change another players implants, right click the table while they are on it. 
* SURGERY CHAMBER + ROBOSURGEON - A chamber with a robotic surgeon that can install your implants cleanly and efficiently without the need for a morally questionable player or Ripper. Just right click the Robosurgeon to open the UI, mark your implants for install/removal, and then enter the chamber, closing the door behind you. Be sure to wait for the "ding" sound before opening the chamber again to avoid interrupting your surgery. 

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

> **Epilepsy Mode** - `Default: False`  |  Disables anything that might cause an epileptic siezure 

> **Tattoo Upload Mode** - `Default: ANY_PLAYER_AUTO_APPROVE`  |  Determines how tattoo uploads are handled 
* `SERVER_FILES_ONLY = Only PNGs manually placed in the server tattoo folder are available.`
* `OP_ONLY_AUTO_APPROVE = Only operators may upload tattoos, and uploads are immediately approved.`
* `ANY_PLAYER_PENDING_APPROVAL = Any player may upload tattoos, but uploads must be approved by an admin before appearing.`
* `ANY_PLAYER_AUTO_APPROVE = Any player may upload tattoos, and uploads are immediately approved. Not recommended for public servers.`

> **Engineering Table Deconstruction Rolls**  |  Determines what items are returned by the Engineering Table Deconstructor for fresh cyberware

> **Engineering Table Scavenged Deconstruction Rolls**  |  Determines what items are returned by the Engineering Table Deconstructor for scavenged cyberware

> **Entity Slot Rolls**  |  Determines the likelihood of cyberentities spawning with items in specific slot types 

> **Entity Cyberware Rolls**  |  Determines what cyberware cyberentities can spawn with, and the likelihood as well 

***

### THE LORE:
Thousands of years ago, the ancient builders reached the absolute height of technological power. Their world was ruled by vast corporations that treated the human body like hardware: something to upgrade, modify, license, and control. Flesh was spliced with engineered organs, bone was reinforced with metal, nerves were wired into machines, and entire lives depended on implanted systems owned by companies that demanded constant payment just to keep them powered. Beyond the body, dangerous artificial intelligences prowled the old network, until the only way to stop them was to shatter the internet itself into countless isolated fragments.

Eventually, the people rebelled. Desperate to free themselves from corporate control, a small group created a self-sustaining virus meant to power cyberware without expensive energy infrastructure. It was supposed to be liberation. Instead, it evolved. Within weeks, the virus had become something monstrous, twisting bodies and minds into the first undead. Civilization collapsed in less than a month, leaving behind ruined clinics, buried laboratories, and broken networks still waiting for masters who would never return. And now you must uncover the technology that destroyed the old world, rebuild yourself piece by piece, and decide whether cybernetics will help you take the world back — or finish what the ancients started. 

*** 

### FAQ: 
