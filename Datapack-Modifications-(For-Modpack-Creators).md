(WIP: Not yet released)

# Adding Custom Cyberware:

## Create the datapack

In your world's `datapacks` folder, create a folder named `example_cyberware`. For a
singleplayer world, find it at `saves/<world>/datapacks/` in your Minecraft instance.
On a dedicated server, use the active world's `datapacks` folder.

Save this as `example_cyberware/pack.mcmeta`.

```json
{
  "pack": {
    "pack_format": 48,
    "description": "Example implants"
  }
}
```

## Define an implant

Inside `example_cyberware`, save the following as
`data/example/createcybernetics/cyberware/sprint_assist.json`.
The namespace `example` and filename `sprint_assist.json` give the implant the ID
`example:sprint_assist`.

```json
{
  "name": "Sprint Assist",
  "slot": "rleg",
  "humanity_cost": 4,
  "attribute_modifiers": [
    {
      "attribute": "minecraft:generic.movement_speed",
      "amount": 0.1,
      "operation": "add_multiplied_total"
    }
  ],
  "skin_overlay": {
    "texture": "example:textures/entity/cyberware/sprint_assist.png",
    "slim_texture": "example:textures/entity/cyberware/sprint_assist_slim.png"
  }
}
```

## Definition fields

- **Name and slot.** `name` is required. Use `slot` for one slot or `slots` for a list
  of slots. Each copy installs into one of the listed slot groups.
  Supported slots are `brain`, `eyes`, `heart`,
  `lungs`, `organs`, `rarm`, `larm`, `rleg`, `lleg`, `muscle`, `bone`, and `skin`.
  Each ID can be installed once per slot group.
- **Humanity cost.** `humanity_cost` defaults to zero and accepts integers from 0 to 1,000.
- **Attribute modifiers.** Each entry in the optional `attribute_modifiers` list takes an
  attribute ID, an amount, and an operation. Use `add_value` for a flat change,
  `add_multiplied_base` for a fraction of the base value, or `add_multiplied_total` to
  multiply the resulting value by one plus the amount. Attributes the wearer lacks are skipped.
- **Energy use.** Set `energy_per_tick` to the amount the implant draws from the
  player's cyberware power system each tick. The default is zero. Attribute bonuses
  pause when there isn't enough power and resume when it returns.
- **Organ replacements.** List the organs this implant can replace in
  `organ_replacements`. Each listed organ must belong to a supported slot, with at
  most one replacement per slot group. Use the same names as the slot groups, with
  `liver` or `intestines` for the shared `organs` group. In surgery, place it over
  the matching organ or its original position if the organ is missing. The implant
  replaces only the organ in the slot group where that copy is installed. Its organ
  function continues during a power outage while the implant is intact.

For example, this prosthesis fits either leg, replaces the leg where it is installed,
and uses 2 energy per tick for its speed bonus.

```json
{
  "name": "Powered Prosthetic Leg",
  "slots": ["rleg", "lleg"],
  "organ_replacements": ["rleg", "lleg"],
  "energy_per_tick": 2,
  "humanity_cost": 6,
  "attribute_modifiers": [
    {
      "attribute": "minecraft:generic.movement_speed",
      "amount": 0.05,
      "operation": "add_multiplied_total"
    }
  ]
}
```

## Add a skin overlay

Create a companion resource pack in your Minecraft instance's `resourcepacks` folder.
Save this as `pack.mcmeta` at the root of that pack and enable it in Minecraft.

```json
{
  "pack": {
    "pack_format": 34,
    "description": "Example overlays"
  }
}
```

Put transparent 64 × 64 PNGs on the standard Minecraft player skin layout in a
resource pack. For this example, place `sprint_assist.png` and optionally
`sprint_assist_slim.png` under `assets/example/textures/entity/cyberware/`.
The `texture` field supplies the wide model texture and doubles as the fallback
for slim models when `slim_texture` is omitted. You can omit the entire
`skin_overlay` field for implants without an overlay.

Anyone who should see the overlay needs the resource pack enabled. A server can
distribute it as its server resource pack.

## Distribute implants through recipes or loot

To distribute implants through ordinary recipes, use `createcybernetics:custom_cyberware`
as the result item and set its `createcybernetics:custom_cyberware` component to an object
with `id` and `definition` fields. The latter contains the same JSON object shown above.
Loot tables can set the same component using Minecraft's `set_components` loot function.


***


# Adding Custom Data Shards/Infologs: 

Create a lore datashard with a datapack in Cybernetics for Minecraft 1.21.1. The shard opens in the Infolog reader and its text is read-only.

## Create the datapack

In your world's `datapacks` folder, create a folder named `example_datashards`. In singleplayer, the folder is at `saves/<world>/datapacks/` in your Minecraft instance. On a server, use the active world's `datapacks` folder.

Save this as `example_datashards/pack.mcmeta`.

```json
{
  "pack": {
    "pack_format": 48,
    "description": "Example datashards"
  }
}
```

## Define a shard

Inside `example_datashards`, save this as `data/example/createcybernetics/datashard/field_notes.json`.

```json
{
  "title": "Field Notes",
  "text": "The clinic closed at midnight.\nThe lights stayed on.",
  "color": "#FF8800"
}
```

- `title` is the name shown on the item. Use a nonblank title up to 32 characters long.
- `text` is the body of the Infolog. Use `\n` for a line break. The limit is 20,000 characters.
- `color` is optional and uses hexadecimal `#RRGGBB` format. Omit it to use the standard lore-shard black (`#303030`). Recommended to leave it default for lore shards for consistency. 