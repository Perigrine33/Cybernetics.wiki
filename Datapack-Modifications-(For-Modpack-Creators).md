(WIP: Not yet released)

Cybernetics lets you add implants using JSON on Minecraft 1.21.1. The datapack defines the implant and how it behaves. A resource pack supplies its inventory icon and any overlay drawn on the player. Use the mod ID `createcybernetics` in the file paths and resource references shown below.

## 1. Set up the folders

Create an `example_project` folder under the world's `datapacks` directory. Create a second `example_project` folder under the client's `resourcepacks` directory for the visuals.

```text
<world>/datapacks/example_project/
├── pack.mcmeta
└── data/example_project/createcybernetics/
    └── cyberware/
        ├── glow_eyes.json
        ├── reserve_cell.json
        └── trickle_generator.json

resourcepacks/example_project/
├── pack.mcmeta
└── assets/
    ├── createcybernetics/models/item/custom_cyberware.json
    └── example_project/
        ├── models/item/glow_eyes.json
        ├── textures/item/glow_eyes.png
        └── textures/entity/overlay/glow_eyes.png
```

Use this `pack.mcmeta` in the datapack folder.

```json
{
  "pack": {
    "pack_format": 48,
    "description": "example_project cyberware"
  }
}
```
## 2. Define an implant

Save this as `data/example_project/createcybernetics/cyberware/glow_eyes.json`. The namespace and filename give it the ID `example_project:glow_eyes`.

```json
{
  "name": "Glow Eyes",
  "slot": "eyes",
  "humanity_cost": 4,
  "energy_per_tick": 2,
  "custom_model_data": 41001,
  "skin_overlay": {
    "texture": "example_project:textures/entity/overlay/glow_eyes.png"
  },
  "attribute_modifiers": [
    {
      "attribute": "minecraft:generic.movement_speed",
      "amount": 0.05,
      "operation": "add_multiplied_total"
    }
  ]
}
```

`name` is the in-game display name. Use `slot` for one eligible surgery slot or `slots` for a list such as `["rarm", "larm"]`. Valid slots are `brain`, `eyes`, `heart`, `lungs`, `organs`, `rarm`, `larm`, `rleg`, `lleg`, `muscle`, `bone`, and `skin`. The example installs as an eye upgrade. Add `"organ_replacements": ["eyes"]` if it should replace the eyes during surgery.

Glow Eyes draws 2 energy per tick while installed and grants a 5% movement speed bonus when powered. The overlay, item model, humanity cost, attribute modifiers, and energy fields are optional.

## 3. Draw the skin overlay

Draw a transparent 64×64 PNG using the Minecraft player skin layout. Paint the eyes where they appear on the face and leave the rest transparent. Save the PNG as `assets/example_project/textures/entity/overlay/glow_eyes.png` in the resource pack. The `skin_overlay.texture` path includes both `textures/` and `.png`.

For different art on slim player models, add a `slim_texture` key inside `skin_overlay` with the full path to a second PNG. Slim models use the main texture when that second texture is omitted or missing.

## 4. Set the inventory icon

Save a transparent PNG for the icon, usually 16×16 pixels, at `assets/example_project/textures/item/glow_eyes.png`. Create `assets/example_project/models/item/glow_eyes.json` with this content.

```json
{
  "parent": "minecraft:item/generated",
  "textures": {
    "layer0": "example_project:item/glow_eyes"
  }
}
```

Create `assets/createcybernetics/models/item/custom_cyberware.json` to map the definition's `custom_model_data` value to this model. Keep the mod's default texture in the model so implants without an override still have an icon.

```json
{
  "parent": "minecraft:item/generated",
  "textures": {
    "layer0": "createcybernetics:item/eyeupgradebase"
  },
  "overrides": [
    {
      "predicate": { "custom_model_data": 41001 },
      "model": "example_project:item/glow_eyes"
    }
  ]
}
```

For more icons, assign each item a unique positive model number and list the overrides in ascending order. If multiple resource packs supply this same base model, merge their entries into the higher-priority pack.

## 5. Pick an energy role

Use at most one positive energy field per implant. Each field accepts whole numbers up to 1,000,000. Omit all three fields for an implant with no energy role. A value of `0` also leaves that role inactive.

| Role | Field | What it does when installed |
| --- | --- | --- |
| Battery | `energy_capacity` | Adds storage to the player's shared cyberware energy pool. |
| Generator | `energy_generated_per_tick` | Supplies energy each tick. Surplus can charge installed batteries. |
| Consumer | `energy_per_tick` | Draws energy each tick. Its attribute modifiers require power. |

Save this battery as `reserve_cell.json` next to `glow_eyes.json`.

```json
{
  "name": "Reserve Cell",
  "slot": "bone",
  "energy_capacity": 10000
}
```

Save this generator as `trickle_generator.json` in the same folder.

```json
{
  "name": "Trickle Generator",
  "slot": "muscle",
  "energy_generated_per_tick": 5
}
```

With all three implants installed, the generator supplies 5 energy per tick and Glow Eyes draws 2. With room in the battery and no other drain, the remaining 3 goes into storage.

## 6. Load and try it

Enable the resource pack under **Options → Resource Packs**. Reopen the world or restart the dedicated server after adding or editing definitions. With cheats enabled or operator permissions, run these commands in-game, then install the implants through surgery.

```mcfunction
/cybernetics give_custom @s example_project:glow_eyes
/cybernetics give_custom @s example_project:reserve_cell
/cybernetics give_custom @s example_project:trickle_generator
```

Each stack stores a copy of its definition. Give yourself a fresh stack after changing the datapack, and replace an already installed copy to try the new behavior.

## Custom datashards

The same datapack can also define readable infolog shards. Save this example as `data/example_project/createcybernetics/datashard/install_notes.json`.

```json
{
  "title": "Installation Notes",
  "text": "Install the Reserve Cell before charging it.\nGlow Eyes draws 2 energy per tick.",
  "color": "#49D6C7"
}
```

`title` and `text` are required. `color` is optional and uses `#RRGGBB` format. Give yourself the shard with `/cybernetics give_datashard @s example_project:install_notes`.
