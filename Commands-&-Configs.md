# COMMANDS

All Cybernetics commands begin with `/cybernetics` and require **operator permission level 2**.

Target arguments support normal Minecraft entity selectors:

* `@s` — Yourself
* `@p` — Nearest player
* `@a` — All players, where supported
* `@e[...]` — A selected entity
* A player's username

The implant management commands can be used on players and supported cybernetic entities. However, the FBC and Energy Debug commands must be executed by a player.

---

## KEEP CYBERWARE

> `/cybernetics keepCyberware <true|false>`

Temporarily enables or disables retaining installed cyberware after death.

* `true` — Installed cyberware is retained after death.
* `false` — Installed cyberware follows the normal death behavior.

This changes the currently loaded value, but does not rewrite the config file. The configured value will be restored when the config is reloaded or the server is restarted.

Example:

> `/cybernetics keepCyberware true`

---

## INSTALL AN IMPLANT

> `/cybernetics implants install <target> <item>`

Immediately installs one Cybernetics implant into the target without requiring a Surgery Table, Robosurgeon, or normal surgical procedure.

The command automatically attempts to place the implant into a compatible available slot. Default organs may be replaced when necessary.

Only items registered by Cybernetics as cyberware can be installed with this command.

Examples:

> `/cybernetics implants install @s createcybernetics:eyeupgrades_nightvision`

> `/cybernetics implants install PlayerName createcybernetics:heartupgrades_cyberheart`

The command can also target supported cybernetic entities:

> `/cybernetics implants install @e[type=createcybernetics:cyberzombie,limit=1,sort=nearest] createcybernetics:armupgrades_reinforcedknuckles`

Installation may fail when there is no compatible slot, the target cannot hold cyberware, or the selected item is not valid cyberware.

---

## REMOVE AN IMPLANT

> `/cybernetics implants remove <target> <item>`

Immediately removes one matching installed implant from the target without requiring surgery.

The implant's normal removal behavior is also executed, allowing attributes, inventories, toggles, and other implant-specific effects to be cleaned up correctly.

Examples:

> `/cybernetics implants remove @s createcybernetics:eyeupgrades_nightvision`

> `/cybernetics implants remove PlayerName createcybernetics:heartupgrades_cyberheart`

The command fails if the target does not have the specified implant installed.

---

## LIST INSTALLED CYBERWARE

> `/cybernetics implants list <target>`

Displays a list of the cyberware currently installed in the selected player or supported cybernetic entity.

Example:

> `/cybernetics implants list @s`

This is useful for diagnosing a player's installed loadout, verifying command installations, or inspecting the generated cyberware carried by cybernetic mobs.

---

## CLEAR ALL CYBERWARE

> `/cybernetics implants clear <target>`

Removes all installed cyberware from the target and restores its default organs.

The command also removes implant-specific effects and Full Body Conversion attribute modifiers.

Example:

> `/cybernetics implants clear @s`

This is a destructive administrative command. It should primarily be used for testing, repairing corrupted cyberware data, or completely resetting a target's body.

---

## INSTALL A FULL BODY CONVERSION

> `/cybernetics implants fbc <name>`

Installs all implants required for the selected Full Body Conversion onto the player executing the command.

This command can only be run by a player. It does not accept a separate target argument.

Supported FBC names:

* `gemini`
* `samson`
* `eclipse`
* `spyder`
* `wingman`
* `aquarius`
* `dymond`
* `dragoon`
* `copernicus`
* `genos`
* `kildare`

Example:

> `/cybernetics implants fbc dragoon`

The command preserves required implants that are already installed and only adds the missing parts of the selected set.

It may replace default organs when required. If an implant cannot be placed, the command stops and reports which requirements are still missing.

Some FBCs require compatible mods or optional content to be loaded. An unavailable FBC cannot be installed through this command.

---

## ENERGY DEBUG

> `/cybernetics energyDebug <true|false>`

Enables or disables cyberware energy debugging for the player executing the command.

* `true` — Enables energy debugging.
* `false` — Disables energy debugging.

Example:

> `/cybernetics energyDebug true`

This is intended for diagnosing energy generation, storage, transfer, and consumption. The setting is stored on the player rather than applied globally.

---

# CONFIGURATION

The Cybernetics server config controls Humanity, death behavior, surgery, machine power requirements, durability, tattoo uploads, cybernetic entity spawning, deconstruction results, and generated entity cyberware.

Config values are loaded when the server starts and can also be reapplied when the config is reloaded.

---

# GENERAL SETTINGS

## BASE HUMANITY

> **Config key:** `humanity`
> **Default:** `100`
> **Range:** `50–1000`

Controls the maximum base Humanity available to players.

Increasing this value allows players to install more Humanity-costing cyberware before reaching dangerous Humanity levels. Reducing it makes extensive augmentation more restrictive.

---

## KEEP CYBERWARE

> **Config key:** `keepCyberware`
> **Default:** `false`

Controls whether installed cyberware is retained after death.

* `true` — Cyberware remains installed after death.
* `false` — Cyberware follows the mod's normal death and recovery behavior.

The `/cybernetics keepCyberware` command can temporarily override the loaded value without changing the config file.

---

## MACHINE POWER MODE

> **Config key:** `useForgeEnergy`
> **Default:** `false`

Determines whether Cybernetics machines using the Conditional Block Power system operate using Forge Energy (FE) or redstone signals.

- `false` — Machines operate using redstone signals. This is the default behavior.
- `true` — Machines require Forge Energy (FE) instead of redstone signals.

This setting applies to all Cybernetics blocks using the Conditional Block Power system, regardless of which other mods are installed. The amount of FE required depends on the individual machine.

---

## SURGERY DAMAGE SCALING

> **Config key:** `scaleSurgeryDamage`
> **Default:** `false`

Controls how much damage is applied by Robosurgeon surgery.

* `false` — Surgery applies a fixed **10 damage**.
* `true` — Surgery damage scales according to the amount of cyberware being removed.

Scaled surgery damage can be fatal when a large procedure is performed without sufficient health or preparation.

---

## EPILEPSY MODE

> **Config key:** `epilepsyMode`
> **Default:** `false`

Disables the cyberware rejection overlay and other rejection visuals that may be unsafe for players with photosensitive epilepsy.

Enable this option when flashing or rapidly changing rejection effects may present a health risk.

---

# DURABILITY SETTINGS

## CYBERWARE DURABILITY MODE

> **Config key:** `cyberwareDurabilityMode`
> **Default:** `ENABLED`

Determines which installed body components use durability.

* `ENABLED` — Durability applies to default organs, wetware, and cybernetic implants.
* `ONLY_IMPLANTS` — Durability applies to wetware and cybernetic implants, but not default organs.
* `ONLY_CYBERNETICS` — Durability applies only to mechanical cybernetics. Wetware and default organs do not lose durability.
* `DISABLED` — Installed components do not lose durability and remain at maximum condition.

---

## CRITICAL DURABILITY DEBUFFS

> **Config key:** `criticalDurabilityDebuffs`
> **Default:** `true`

Controls the harmful effects caused by critically damaged organs and organ-replacement implants.

When enabled, critically damaged components may cause effects such as:

* Blindness
* Weakness
* Slowness
* Nausea
* Poison
* Reduced saturation
* Extended harmful status effects

When disabled, organs and implants can still lose durability, but critical-condition debuffs are not applied.

---

## DURABILITY DAMAGE SCALE

> **Config key:** `durabilityDamageScale`
> **Default:** `1.0`
> **Range:** `0.0–100.0`

Controls the base amount of installed-component durability damage applied for each point of health damage the entity receives.

A value of `0.0` disables durability loss from incoming health damage.

Higher values cause installed components to degrade faster when the user is injured.

---

# BIOLOGICAL REPAIR SETTINGS

## FOOD DURABILITY REPAIR PER NUTRITION

> **Config key:** `foodDurabilityRepairPerNutrition`
> **Default:** `4`
> **Range:** `0–1000`

Controls how much biological durability is restored for each point of nutrition provided by food, before Natural Repair Fatigue is applied.

A value of `0` disables biological durability repair from food.

---

## FOOD REPAIR FATIGUE PER NUTRITION

> **Config key:** `foodRepairFatiguePerNutrition`
> **Default:** `1`
> **Range:** `0–100`

Controls how much Natural Repair Fatigue is accumulated for each point of nutrition used to repair biological components.

Natural Repair Fatigue reduces the effectiveness of repeatedly healing damaged biological tissue through food.

A value of `0` prevents food-based repair from generating fatigue.

---

## MINIMUM FOOD REPAIR EFFICIENCY

> **Config key:** `minimumFoodRepairEfficiency`
> **Default:** `0.10`
> **Range:** `0.0–1.0`

Controls the lowest efficiency food-based biological repair can reach after Natural Repair Fatigue is accumulated.

The value is expressed as a decimal percentage:

* `1.0` — 100% minimum efficiency
* `0.5` — 50% minimum efficiency
* `0.10` — 10% minimum efficiency
* `0.0` — Repair can eventually become completely ineffective

At the default value, food will always provide at least 10% of its normal biological repair.

---

## REGENERATION DURABILITY REPAIR

> **Config key:** `regenerationDurabilityRepair`
> **Default:** `4`
> **Range:** `0–1000`

Controls how much biological durability is restored each second for every level of the Regeneration effect.

Higher Regeneration levels provide proportionally more repair.

A value of `0` disables biological durability repair from Regeneration.

---

## REGENERATION FATIGUE RECOVERY

> **Config key:** `regenerationFatigueRecovery`
> **Default:** `1`
> **Range:** `0–100`

Controls how much Natural Repair Fatigue is removed each second for every level of the Regeneration effect.

A value of `0` prevents Regeneration from reducing accumulated repair fatigue.

---

# BATTERY DURABILITY SETTINGS

## ENERGY RECEIVED PER DAMAGE

> **Config key:** `batteryEnergyReceivedPerDamage`
> **Default:** `5000`
> **Range:** `0–2,147,483,647`

Controls how much energy a battery can receive before losing one point of durability.

At the default value, a battery loses one durability for every 5,000 energy received.

Set this value to `0` to disable battery degradation from receiving energy.

---

## ENERGY EXTRACTED PER DAMAGE

> **Config key:** `batteryEnergyExtractedPerDamage`
> **Default:** `2500`
> **Range:** `0–2,147,483,647`

Controls how much energy a battery can provide before losing one point of durability.

At the default value, a battery loses one durability for every 2,500 energy extracted.

Set this value to `0` to disable battery degradation from supplying energy.

---

## PASSIVE BATTERY DAMAGE

> **Config key:** `batteryPassiveDamage`
> **Default:** `1`
> **Range:** `0–1000`

Controls how much durability batteries lose during each passive-aging interval.

Set this value to `0` to disable passive durability damage while retaining the interval setting.

---

## PASSIVE BATTERY DAMAGE INTERVAL

> **Config key:** `batteryPassiveDamageInterval`
> **Default:** `24000` ticks
> **Range:** `20–2,147,483,647` ticks

Controls the delay between passive battery-aging checks.

There are 20 ticks in one second under normal conditions. The default value of `24000` ticks is one Minecraft day.

---

## EMP BATTERY DAMAGE PER SECOND

> **Config key:** `batteryEmpDamagePerSecond`
> **Default:** `10`
> **Range:** `0–10000`

Controls how much battery durability is lost each second while the battery is affected by EMP.

Set this value to `0` to disable battery durability damage from EMP.

---

# REPAIR MATERIAL SETTINGS

## TITANIUM SHEET REPAIR

> **Config key:** `titaniumSheetRepair`
> **Default:** `100`
> **Range:** `0–100000`

Controls how much cyberlimb durability is restored by one Titanium Sheet.

---

## TITANIUM INGOT REPAIR

> **Config key:** `titaniumIngotRepair`
> **Default:** `250`
> **Range:** `0–100000`

Controls how much cyberlimb durability is restored by one Titanium Ingot.

---

## PLATING COMPONENT REPAIR

> **Config key:** `platingComponentRepair`
> **Default:** `500`
> **Range:** `0–100000`

Controls how much cyberlimb durability is restored by one Plating Component.

---

## BATTERY REPAIR AMOUNT

> **Config key:** `batteryRepairAmount`
> **Default:** `500`
> **Range:** `0–100000`

Controls how much battery durability is restored by one compatible battery repair material.

---

# TATTOO UPLOAD SETTINGS

## TATTOO UPLOAD MODE

> **Config key:** `tattooUploadMode`
> **Default:** `OP_ONLY_AUTO_APPROVE`

Determines who can upload custom tattoo PNGs and whether those uploads require administrator approval.

* `SERVER_FILES_ONLY` — Players cannot upload tattoos. Only PNG files manually placed in the server's tattoo folder are available.
* `OP_ONLY_AUTO_APPROVE` — Only server operators can upload tattoos. Operator uploads are approved immediately.
* `ANY_PLAYER_PENDING_APPROVAL` — Any player can upload tattoos, but each upload must be approved by an administrator before it becomes available.
* `ANY_PLAYER_AUTO_APPROVE` — Any player can upload tattoos and uploads become available immediately.

`ANY_PLAYER_AUTO_APPROVE` is not recommended for public servers because it permits unrestricted player-submitted images without administrative review.

---

# CYBERNETIC ENTITY SPAWNING

Spawn weight controls an entity's relative likelihood of being selected when the game attempts an eligible mob spawn. It is not a direct percentage.

Setting a spawn weight to `0` disables natural spawning for that entity.

Minimum and maximum group settings control how many entities may appear in one successful spawn group. If a configured maximum is lower than its minimum, the loaded maximum is automatically raised to match the minimum.

## CYBERZOMBIE

> **Spawn key:** `cyberzombieSpawn`
> **Default:** `10`
> **Range:** `0–1000`

> **Minimum group key:** `cyberzombieMin`
> **Default:** `1`
> **Range:** `1–100`

> **Maximum group key:** `cyberzombieMax`
> **Default:** `3`
> **Range:** `1–100`

---

## CYBERSKELETON

> **Spawn key:** `cyberskeletonSpawn`
> **Default:** `10`
> **Range:** `0–1000`

> **Minimum group key:** `cyberskeletonMin`
> **Default:** `1`
> **Range:** `1–100`

> **Maximum group key:** `cyberskeletonMax`
> **Default:** `3`
> **Range:** `1–100`

---

## HOGBOY

> **Spawn key:** `hogboySpawn`
> **Default:** `5`
> **Range:** `0–1000`

> **Minimum group key:** `hogboyMin`
> **Default:** `1`
> **Range:** `1–100`

> **Maximum group key:** `hogboyMax`
> **Default:** `4`
> **Range:** `1–100`

---

## PUNKLIN

> **Spawn key:** `punklinSpawn`
> **Default:** `10`
> **Range:** `0–1000`

> **Minimum group key:** `punklinMin`
> **Default:** `3`
> **Range:** `1–100`

> **Maximum group key:** `punklinMax`
> **Default:** `7`
> **Range:** `1–100`

---

## PIGSTROM

> **Spawn key:** `pigstromSpawn`
> **Default:** `14`
> **Range:** `0–1000`

> **Minimum group key:** `pigstromMin`
> **Default:** `4`
> **Range:** `1–100`

> **Maximum group key:** `pigstromMax`
> **Default:** `8`
> **Range:** `1–100`

---

# ENGINEERING TABLE DECONSTRUCTION

The Engineering Table Deconstructor uses weighted config entries to determine which materials can be recovered from cyberware.

Fresh and scavenged cyberware use separate roll tables.

## FRESH CYBERWARE ROLLS

> **Config key:** `engineeringDeconstructRolls`

Controls deconstruction results for normal, freshly manufactured cyberware.

Each entry uses the following format:

> `item_id,min,max,weight`

Example:

> `minecraft:iron_ingot,0,3,3`

Fields:

* `item_id` — Registry ID of the item that may be returned.
* `min` — Minimum quantity returned when selected.
* `max` — Maximum quantity returned when selected.
* `weight` — Relative selection weight compared with other entries.

The minimum cannot be negative, the maximum cannot be lower than the minimum, and the weight must be greater than `0`.

A minimum of `0` means the selected roll is allowed to return none of that item.

---

## SCAVENGED CYBERWARE ROLLS

> **Config key:** `engineeringScavengedDeconstructRolls`

Controls deconstruction results for scavenged cyberware.

It uses the same format:

> `item_id,min,max,weight`

Scavenged cyberware has its own default table and generally produces fewer components than fresh cyberware.

Invalid entries or unknown item IDs are ignored and reported in the server log.

---

# ENTITY CYBERWARE GENERATION

Cybernetic entities use two linked config tables when generating installed cyberware:

1. `entitySlotRolls` determines whether a slot category is selected and how many rolls it receives.
2. `entityCyberwareRolls` determines which implants can be selected for that slot.

Entries with the same `tableId` belong to the same entity generation table.

Default table IDs include:

* `cyberzombie`
* `cyberskeleton`
* `smasher`
* `hogboy`
* `punklin`
* `pigstrom`

## ENTITY SLOT ROLLS

> **Config key:** `entitySlotRolls`

Each entry uses the following format:

> `tableId,slot,rollChance,minRolls,maxRolls`

Example:

> `cyberzombie,BRAIN,0.25,1,3`

Fields:

* `tableId` — Identifies the entity generation table.
* `slot` — Cyberware slot category, such as `BRAIN`, `EYES`, `HEART`, `LUNGS`, `ORGANS`, `BONE`, `SKIN`, `MUSCLE`, `RARM`, `LARM`, `RLEG`, or `LLEG`.
* `rollChance` — Chance that this slot category receives rolls, from `0.0` to `1.0`.
* `minRolls` — Minimum number of selection attempts when the slot category succeeds.
* `maxRolls` — Maximum number of selection attempts.

For example, `0.25` represents a 25% chance and `1.0` represents a guaranteed roll.

The minimum number of rolls cannot be negative, and the maximum cannot be lower than the minimum.

---

## ENTITY CYBERWARE ROLLS

> **Config key:** `entityCyberwareRolls`

Each entry normally uses this format:

> `tableId,item_id,slot,weight`

Example:

> `cyberzombie,createcybernetics:brainupgrades_cyberdeck,BRAIN,2`

Fields:

* `tableId` — Entity generation table that uses the entry.
* `item_id` — Registry ID of the implant.
* `slot` — Slot category in which the implant can be generated.
* `weight` — Relative likelihood of selecting the implant compared with other entries for the same table and slot.

Weights are relative rather than percentages. An item with a weight of `8` is selected more frequently than an item with a weight of `2`, assuming both are eligible in the same roll pool.

The weight must be greater than `0`.

### Optional Mod Requirement

An optional fifth field can prevent an entry from loading unless another mod is installed:

> `tableId,item_id,slot,weight,required_modid`

Example:

> `cyberzombie,createcybernetics:brainupgrades_spelljammer,BRAIN,2,irons_spellbooks`

When the required mod is not loaded, the entry is skipped.

Unknown items, invalid slot names, malformed entries, and invalid values are ignored and reported in the server log.
