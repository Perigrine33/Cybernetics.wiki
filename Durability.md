# Cyberware Durability

Cyberware, wetware, and biological body parts can lose durability over time.

When a component reaches zero durability, it becomes broken. Broken components remain installed and continue taking up their slot, but they no longer provide their normal effects until repaired.

Durability is tracked separately for every installed component.

---

## Configuration Modes

The durability system has four modes.

### Enabled

Durability applies to:

* Default biological organs
* Wetware
* Cybernetic implants
* Cybernetic limbs
* Batteries

This is the default setting.

### Only Implants

Durability applies to:

* Wetware
* Cybernetic implants
* Cybernetic limbs
* Batteries

Default biological organs do not lose durability.

### Only Cybernetics

Durability applies only to mechanical and electronic cyberware.

Default organs and wetware do not lose durability.

### Disabled

Durability is completely disabled.

All components are treated as fully repaired. Existing damage is preserved and will return if durability is enabled again.

---

## How Damage Is Distributed

Installed components are divided into three groups.

### Limbs

This group includes:

* Right arm
* Left arm
* Right leg
* Left leg

For most damage types, one random component from this group takes the full durability damage.

### External and Structural Components

This group includes:

* Eyes
* Skin
* Muscles
* Bones

For most damage types, one random component from this group takes half durability damage.

### Internal Components

This group includes:

* Brain
* Heart
* Lungs
* Internal organs

For most damage types, one random component from this group takes one-quarter durability damage.

A single hit can therefore damage up to three components:

* One limb
* One external or structural component
* One internal component

---

## Damage Types

The following damage sources can damage installed components:

| Damage Source                   | Effect                                     |
| ------------------------------- | ------------------------------------------ |
| Melee attacks                   | Damages random components from each group  |
| Projectiles                     | Damages random components from each group  |
| Falling                         | Damages random components from each group  |
| Fire                            | Damages random components from each group  |
| Drowning                        | Damages random components from each group  |
| Magic or armor-bypassing damage | Damages random components from each group  |
| Other damage                    | Uses the normal random damage distribution |
| Explosions                      | Damages every installed component          |

Most damage types currently use the same distribution. Individual implants may have special weaknesses or resistances.

---

## Explosion Damage

Explosions are much more destructive than normal attacks.

Instead of selecting random components, explosions damage every installed component.

| Component Group                    | Explosion Damage |
| ---------------------------------- | ---------------: |
| Limbs                              |    Normal damage |
| Internal components                |       75% damage |
| External and structural components |      125% damage |

Biological internal components take additional explosion damage.

This makes explosions especially dangerous to organs, skin, muscles, bones, and exposed implants.

---

## Biological Components

Biological components include default organs, natural limbs, and wetware.

They are identified by the following item tag:

`createcybernetics:wetware_item`

Biological components are generally more resistant to ordinary damage than mechanical cyberware.

Internal organs such as the brain, heart, lungs, and liver take much less durability damage from normal attacks.

However, biological components are especially vulnerable to explosions.

---

## Wetware

Wetware is biological or partially biological cyberware.

Wetware generally takes less physical durability damage than mechanical cyberware.

Wetware is not damaged by:

* EMP effects
* Receiving energy
* Supplying energy

Wetware can be restored using biological healing methods.

---

## Batteries

Batteries can degrade even when the player is not taking physical damage.

Battery durability can be reduced by:

* Receiving energy
* Supplying energy
* Passive aging
* EMP effects
* Physical damage

By default:

| Cause                  | Durability Loss          |
| ---------------------- | ------------------------ |
| Receiving 5,000 energy | 1 durability             |
| Supplying 2,500 energy | 1 durability             |
| One Minecraft day      | 1 durability             |
| EMP exposure           | 10 durability per second |

Some batteries may have stronger EMP weaknesses.

---

## Biological Healing

Biological components can recover durability through:

* Eating food
* Regeneration effects
* Grafting Table repair

---

## Healing from Food

Eating food restores durability to damaged biological components.

The amount restored depends on the food’s nutrition value.

By default, each point of nutrition restores 4 durability.

For example, food with 6 nutrition can restore up to 24 durability.

Repeated food healing becomes less effective because of repair fatigue.

---

## Repair Fatigue

Biological components gain repair fatigue when food restores their durability.

As repair fatigue increases, future food healing becomes weaker.

| Repair Fatigue | Food Healing Effectiveness |
| -------------: | -------------------------: |
|              0 |                       100% |
|             25 |                        75% |
|             50 |                        50% |
|             75 |                        25% |
|         90–100 |                        10% |

Repair fatigue does not directly damage the component. It only reduces healing from food.

---

## Regeneration Effects

The Regeneration effect repairs biological components over time.

Regeneration also reduces repair fatigue.

Higher levels of Regeneration restore durability and remove fatigue more quickly.

---

## Grafting Table Repair

Damaged biological components can be fully repaired at a Grafting Table.

Place the following items into the table:

* One damaged biological component
* One Ghast Tear

The damaged component can be placed in any of the four biological input slots.

The mesh and string slots must be empty.

The result is a fully repaired version of the same component.

Grafting Table repair also completely removes repair fatigue.

Only one component can be repaired at a time.

---

## Mechanical Repairs

Mechanical cyberware is repaired using crafting materials.

Typical repair materials include:

* Titanium sheets
* Titanium ingots
* Plating components
* Battery repair materials

Default repair values are:

| Repair Material         | Durability Restored |
| ----------------------- | ------------------: |
| Titanium Sheet          |                 100 |
| Titanium Ingot          |                 250 |
| Plating Component       |                 500 |
| Battery Repair Material |                 500 |

Cybernetic limbs can be repaired with titanium and plating materials.

General cyberware usually uses plating components.

Batteries require battery-specific repair materials.

---

## Broken Components

A component becomes broken when its durability reaches zero.

Broken components:

* Remain installed
* Continue occupying their slot
* Can still be removed
* Can still be repaired
* Stop providing their normal effects
* Stop providing energy capacity
* Stop generating or consuming energy
* Stop providing active and passive abilities

Repairing a component above zero durability makes it functional again.

---

## Removed Components

Durability is preserved when a component is removed from the player.

A removed component keeps:

* Its current durability
* Its repair fatigue
* Its color and other item data
* Any other stored information

This allows damaged components to be removed, repaired, and reinstalled.

---

## Durability Bars

Damaged cyberware and biological components display a durability bar in inventories.

The bar changes color based on condition:

* Green at high durability
* Yellow at medium durability
* Red at low durability

The bar is hidden while the component is fully repaired.

---

## Default Durability Values

Unless an item defines its own durability, its maximum durability is based on its installation slot.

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

Individual implants may have higher or lower durability.