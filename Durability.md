# Cyberware Durability

Cyberware, wetware, and biological body parts can lose durability from damage, use, aging, and other sources.

Durability is tracked separately for every installed component.

When a component reaches zero durability, it becomes broken. Broken components remain installed and continue occupying their slot, but they stop functioning until repaired.

Broken default organs and broken implants that replace default organs are treated as missing body parts.

---

## Configuration

The durability system has several configurable options.

### Cyberware Durability Mode

The durability mode determines which installed components use durability.

#### Enabled

Durability applies to:

* Default biological organs
* Natural limbs
* Wetware
* Cybernetic implants
* Cybernetic limbs
* Batteries

This is the default mode.

#### Only Implants

Durability applies to:

* Wetware
* Cybernetic implants
* Cybernetic limbs
* Batteries

Default biological organs and natural limbs do not lose durability.

#### Only Cybernetics

Durability applies only to mechanical and electronic cyberware.

Default organs, natural limbs, and wetware do not lose durability.

#### Disabled

Durability is completely disabled.

All installed components are treated as fully functional and fully repaired.

Existing durability values are preserved. If durability is enabled again, the previous damage returns.

---

### Critical Durability Debuffs

Critical durability debuffs are enabled by default.

When enabled, heavily damaged organs and organ-replacement implants can cause additional negative effects before they completely break.

When disabled:

* Durability still decreases normally
* Components can still break
* Broken organs are still treated as missing
* Critical durability effects are not applied

---

## How Incoming Damage Is Distributed

Installed components are divided into three damage groups.

### Limbs

This group includes:

* Right arm
* Left arm
* Right leg
* Left leg

For most damage types, one random component from this group is selected to take the full durability damage.

### External and Structural Components

This group includes:

* Eyes
* Skin
* Muscles
* Bones

For most damage types, one random component from this group is selected to take half durability damage.

### Internal Components

This group includes:

* Brain
* Heart
* Lungs
* Internal organs

For most damage types, one random component from this group is selected to take one-quarter durability damage.

A single hit can therefore select up to three installed components:

* One limb
* One external or structural component
* One internal component

If one of these groups contains no eligible components, no durability damage is applied to that group.

---

## Damage Avoidance

Default biological organs always take durability damage when selected.

Implants, wetware, batteries, and cybernetic limbs have a one-in-three chance to avoid durability damage from most non-explosion damage sources.

The avoidance chance is rolled separately for each selected component.

For example, one attack may select:

* One cybernetic arm
* One skin implant
* One biological heart

The cybernetic arm and skin implant each receive their own one-in-three avoidance roll.

The biological heart does not receive an avoidance roll and always takes durability damage when selected.

This does not mean that every default organ is damaged on every hit. Only one component from each applicable damage group is selected.

Explosion damage does not use this normal avoidance rule.

---

## Damage Types

The following sources can damage installed components:

| Damage Source                   | Durability Behavior                                               |
| ------------------------------- | ----------------------------------------------------------------- |
| Melee attacks                   | Selects random components from each damage group                  |
| Projectiles                     | Selects random components from each damage group                  |
| Falling                         | Selects random components from each damage group                  |
| Fire and lava                   | Selects random components from each damage group                  |
| Drowning                        | Selects random components from each damage group                  |
| Magic or armor-bypassing damage | Selects random components from each damage group                  |
| Environmental damage            | Uses the normal random damage distribution                        |
| Explosions                      | Damages every installed component unless blocked by Ballistic Gel |
| EMP                             | Damages compatible batteries                                      |
| Energy transfer                 | Gradually degrades batteries                                      |
| Passive aging                   | Gradually degrades batteries                                      |

Most non-explosion health-damage sources currently use the same basic distribution.

Individual implants may have unique resistances, weaknesses, or protective effects.

---

## Explosion Damage

Explosions are more destructive than ordinary attacks.

Instead of selecting random components, explosions damage every eligible installed component.

| Component Group                    | Explosion Durability Damage |
| ---------------------------------- | --------------------------: |
| Limbs                              |                        100% |
| Internal components                |                         75% |
| External and structural components |                        125% |

The normal one-in-three implant avoidance chance does not apply to explosions.

Unless Ballistic Gel successfully blocks the durability damage, every eligible installed component is affected.

Biological non-limb components may receive additional explosion damage.

Explosions are therefore especially dangerous to:

* Brain tissue
* Eyes
* Heart
* Lungs
* Internal organs
* Skin
* Muscles
* Bones
* Exposed implants

---

## Ballistic Gel

Ballistic Gel is a muscle-slot implant designed to insulate tissues and implants against explosions.

While functional, Ballistic Gel provides:

* +5 Armor Toughness
* A one-in-three chance to prevent all installed-component durability damage from an explosion

When Ballistic Gel successfully blocks an explosion:

* Default organs do not lose durability
* Wetware does not lose durability
* Cybernetic implants do not lose durability
* Cybernetic limbs do not lose durability
* Batteries do not lose durability
* Ballistic Gel does not lose durability from that explosion

The player can still take normal health damage from the explosion.

Ballistic Gel does not partially reduce explosion durability damage. It either blocks the durability damage completely or allows the explosion to affect installed components normally.

Ballistic Gel does not protect against durability damage caused by:

* Melee attacks
* Projectiles
* Falling
* Fire
* Drowning
* Magic
* EMP
* Battery charging
* Battery discharge
* Passive battery aging

Broken Ballistic Gel provides no protection.

Ballistic Gel does not replace the player’s muscles. A functional natural muscle or muscle-replacement implant is still required.

---

## Biological Components

Biological components include:

* Default organs
* Natural limbs
* Biological structural tissue
* Wetware implants

Biological items are identified by the following item tag:

`createcybernetics:wetware_item`

Biological components are generally more resistant to ordinary physical damage than mechanical cyberware.

Internal biological organs such as the brain, heart, lungs, liver, and intestines take reduced durability damage from most ordinary attacks.

Default biological organs do not receive the normal implant avoidance roll.

Biological components may be especially vulnerable to explosions.

---

## Wetware

Wetware is biological or partially biological cyberware.

Wetware usually takes less physical durability damage than mechanical implants.

Wetware is still considered an implant, so it receives the normal one-in-three chance to avoid non-explosion durability damage.

Wetware is not damaged by:

* EMP effects
* Receiving energy
* Supplying energy

Wetware can be repaired using biological healing methods.

---

## Cybernetic Implants

Mechanical and electronic cyberware receives a one-in-three chance to avoid durability damage whenever it is selected by a non-explosion hit.

This includes:

* Cybernetic limbs
* Brain implants
* Eye implants
* Heart implants
* Lung implants
* Internal-organ implants
* Muscle implants
* Bone implants
* Skin implants
* Batteries

The avoidance chance is independent for each selected component.

Explosions ignore this avoidance chance unless Ballistic Gel blocks the explosion entirely.

---

# Critical Organ Damage

Critically damaged organs can cause additional negative effects before they fully break.

These effects apply to:

* Default organs
* Natural body parts
* Implants that replace the affected organ

Ordinary upgrades that do not replace an organ do not count as the organ itself.

For example, Ballistic Gel does not count as a muscle replacement.

Critical effects stop when the affected component is repaired above its critical threshold.

Broken organs are handled separately and are treated as missing entirely.

---

## Brain Damage

Every time the current brain or brain-replacement implant loses durability, there is a 25% chance to apply:

* Nausea for 20 seconds

This chance can occur at any durability level.

Repeated brain damage can trigger the effect multiple times.

When the brain reaches zero durability, it is treated as missing and the player dies.

---

## Eye Damage

When the current eye item is brought below 50% durability, there is a 10% chance to develop blindness.

If triggered:

* Blindness remains active while the eye component stays below 50% durability
* Repairing the component to at least 50% removes the condition
* The blindness can trigger again if the component later falls below 50% again

The chance is rolled when the component crosses the 50% threshold.

If the roll fails, blindness is not continuously rerolled while the component remains below 50%.

When the eye component reaches zero durability, it is treated as missing.

---

## Heart Damage

When the current heart or heart-replacement implant is brought below 25% durability, there is a 25% chance to develop Weakness.

If triggered:

* Weakness remains active while the heart stays below 25% durability
* Repairing the heart to at least 25% removes the condition
* The condition can trigger again if the heart later falls below 25% again

The chance is rolled when the component crosses the 25% threshold.

When the heart reaches zero durability, it is treated as missing and the player begins taking heart-failure damage.

---

## Lung Damage

When the current lungs or lung-replacement implant falls below 25% durability, the player receives Slowness.

This effect is guaranteed.

Slowness remains active until the lungs are repaired to at least 25% durability.

When the lungs reach zero durability, they are treated as missing.

A player without functional lungs begins suffocating unless another functional breathing organ, such as gills, can support the current environment.

---

## Liver Damage

When the current liver or liver-replacement implant falls below 25% durability, harmful status effects stop clearing normally.

While the liver remains critically damaged:

* Harmful effects are retained
* Expired harmful effects are reapplied
* Milk cannot permanently clear retained harmful effects
* Modded harmful effects can also be retained

A harmful effect must affect the player while the liver is critically damaged before it can be preserved.

Repairing the liver to at least 25% durability allows harmful effects to expire normally again.

When the liver reaches zero durability, it is treated as missing and causes severe illness and liver-failure damage.

---

## Intestine Damage

The durability of the current intestines or intestine-replacement implant affects how much saturation the player receives from food.

Hunger restoration remains unchanged.

Saturation is multiplied by the remaining intestine durability.

| Intestine Durability | Saturation Received |
| -------------------: | ------------------: |
|                 100% |                100% |
|                  75% |                 75% |
|                  50% |                 50% |
|                  25% |                 25% |
|                  10% |                 10% |

Repairing the intestines increases food saturation effectiveness again.

When the intestines reach zero durability, they are treated as missing and the player can no longer eat.

---

## Bone Damage

When the current bones or bone-replacement implant falls below 25% durability, the player receives:

* Slowness
* Weakness

These effects remain active until the bones are repaired to at least 25% durability.

When the bone component reaches zero durability, it is treated as missing and causes severe movement, mining, and combat penalties.

---

## Muscle Damage

When the current muscles or muscle-replacement implant falls below 25% durability, the player receives:

* Slowness
* Weakness

These effects remain active until the muscles are repaired to at least 25% durability.

When the muscle component reaches zero durability, it is treated as missing.

Missing muscles prevent normal movement, mining, attacking, and interaction.

Muscle-slot upgrades that do not replace the muscle organ do not prevent missing-muscle effects.

---

## Skin Damage

When the current skin or skin-replacement implant falls below 10% durability, the game performs a check once every minute.

Each check has a 25% chance to apply:

* Poison for 10 seconds

The check continues while the skin remains below 10% durability.

Repairing the skin to at least 10% stops the poison checks.

When the skin reaches zero durability, it is treated as missing and can cause periodic damage from exposure and physical contact.

---

## Arm and Leg Damage

Arms and legs do not receive additional critical-durability debuffs.

They remain usable until their durability reaches zero.

Once broken:

* A broken arm is treated as missing
* The corresponding hand becomes unusable
* Held items may be dropped
* A broken leg is treated as missing
* Movement penalties are applied
* Losing both functional legs prevents normal movement and sprinting

Repairing the limb above zero durability restores its functionality.

---

# Broken Organs and Replacement Implants

Broken default organs and broken organ-replacement implants are treated as missing.

A component counts as a functional organ only if:

* It is installed in the correct slot
* It is the appropriate default organ or body part, or
* It explicitly replaces that organ
* It has more than zero effective durability

Ordinary upgrades in the same slot do not automatically count as replacement organs.

Examples:

* A brain upgrade does not replace the brain unless it explicitly says it does
* Ballistic Gel does not replace muscles
* An oxygen-tank upgrade does not necessarily replace the lungs
* A battery in the organ slot does not replace the liver or intestines

---

## Missing Brain

A missing or broken brain causes immediate death.

---

## Missing Eyes

A missing or broken eye component is treated as having no functional eyes.

Additional blindness or vision behavior may depend on installed upgrades and other systems.

---

## Missing Heart

A missing or broken heart causes repeated heart-failure damage.

---

## Missing Lungs

A missing or broken lung component prevents normal breathing.

The player will suffocate unless another functional breathing organ supports the current environment.

Functional gills can allow underwater breathing but may not allow breathing on land.

---

## Missing Liver

A missing or broken liver causes:

* Hunger
* Poison
* Nausea
* Liver-failure damage

---

## Missing Intestines

A missing or broken intestine component prevents the player from eating food.

---

## Missing Bones

A missing or broken bone component causes:

* Severe movement reduction
* Reduced jumping
* Mining Fatigue
* Weakness
* Repeated damage
* Forced prone movement

---

## Missing Muscles

A missing or broken muscle component causes:

* Loss of normal movement
* Loss of normal attack speed
* Loss of normal jumping
* Mining Fatigue
* Weakness
* Repeated damage
* Forced prone movement
* Inability to mine blocks
* Inability to attack
* Inability to use many items and blocks

---

## Missing Skin

A missing or broken skin component causes periodic damage from exposure and collision.

---

## Missing Arms

A missing or broken arm makes the corresponding hand unusable.

If the player loses their current main arm but still has the other arm, their main hand is automatically moved to the remaining functional arm.

If the player attempts to hold an item with a missing arm, the item may be dropped.

---

## Missing Legs

A missing or broken leg reduces movement.

Missing both legs causes stronger movement penalties and prevents sprinting.

---

# Battery Degradation

Batteries can degrade even when the player is not taking health damage.

Battery durability can be reduced by:

* Receiving energy
* Supplying energy
* Passive aging
* EMP exposure
* Incoming physical damage
* Explosion damage

By default:

| Cause                  | Durability Loss          |
| ---------------------- | ------------------------ |
| Receiving 5,000 energy | 1 durability             |
| Supplying 2,500 energy | 1 durability             |
| One Minecraft day      | 1 durability             |
| EMP exposure           | 10 durability per second |

Some batteries may have stronger EMP weaknesses.

The one-in-three physical-damage avoidance chance does not apply to:

* Energy-receiving degradation
* Energy-extraction degradation
* Passive aging
* EMP degradation

It only applies when a battery is selected by ordinary incoming health damage.

Ballistic Gel can prevent battery durability damage caused by explosions.

---

# Biological Healing

Biological components can recover durability through:

* Eating food
* Regeneration effects
* Grafting Table repair

These methods apply to default organs, natural limbs, and wetware.

---

## Healing from Food

Eating food restores durability to damaged biological components.

The amount restored depends on the food’s nutrition value.

By default, each point of nutrition restores 4 durability.

For example, food with 6 nutrition can restore up to 24 durability.

Repeated food healing becomes less effective because of natural repair fatigue.

Food-based durability healing is separate from the reduced food saturation caused by damaged intestines.

---

## Natural Repair Fatigue

Biological components gain natural repair fatigue when food restores their durability.

As fatigue increases, future food-based repair becomes weaker.

| Repair Fatigue | Food Repair Effectiveness |
| -------------: | ------------------------: |
|              0 |                      100% |
|             25 |                       75% |
|             50 |                       50% |
|             75 |                       25% |
|         90–100 |                       10% |

The minimum food-repair efficiency is configurable.

Repair fatigue does not directly damage the component. It only reduces the effectiveness of future food healing.

---

## Regeneration

The Regeneration effect repairs biological components over time.

Regeneration also reduces natural repair fatigue.

Higher levels of Regeneration:

* Restore more durability each second
* Remove repair fatigue more quickly

Repairing an organ above its critical threshold removes or stops its critical-durability effects.

---

# Grafting Table Repair

Damaged biological components can be fully restored at a Grafting Table.

Place the following items into the table:

* One damaged biological component
* One Ghast Tear

The damaged component can be placed in any of the four biological input slots.

The mesh and string slots must remain empty.

The output is a fully repaired version of the same item.

Grafting Table repair also completely removes natural repair fatigue.

Only one biological component can be repaired at a time.

Undamaged components cannot be used for this operation.

---

# Mechanical Repairs

Mechanical cyberware is repaired using compatible repair materials.

Typical repair materials include:

* Titanium sheets
* Titanium ingots
* Plating components
* Battery repair materials

Default repair amounts are:

| Repair Material         | Durability Restored |
| ----------------------- | ------------------: |
| Titanium Sheet          |                 100 |
| Titanium Ingot          |                 250 |
| Plating Component       |                 500 |
| Battery Repair Material |                 500 |

Cybernetic limbs can be repaired with titanium and plating materials.

General cyberware usually uses plating components.

Batteries require their designated battery repair material.

Repairing a component above zero restores its functionality.

Repairing an organ above its critical threshold also removes or stops the associated critical-durability condition.

---

# Removed Components

Durability is preserved when a component is removed from the player.

A removed component keeps:

* Current durability
* Maximum durability
* Natural repair fatigue
* Dye colors
* Stored inventory data
* Other custom item information

This allows damaged components to be removed, repaired, traded, stored, and reinstalled.

---

# Durability Bars

Damaged organs and cyberware display durability bars in inventories.

The bar changes color based on the component’s condition:

* Green at high durability
* Yellow at medium durability
* Red at low durability

The bar is hidden while the component is at full durability.

The durability system does not use normal tool damage. Component condition is stored separately by the cyberware system.

---

# Default Maximum Durability

Unless an individual item defines its own maximum durability, durability is based on the installation slot.

| Component       | Maximum Durability |
| --------------- | -----------------: |
| Brain           |              1,000 |
| Eyes            |                700 |
| Heart           |                900 |
| Lungs           |                800 |
| Internal organs |                800 |
| Right arm       |              1,600 |
| Left arm        |              1,600 |
| Right leg       |              1,800 |
| Left leg        |              1,800 |
| Muscles         |              1,200 |
| Bones           |              1,800 |
| Skin            |              1,000 |

Individual implants may define higher or lower durability values.