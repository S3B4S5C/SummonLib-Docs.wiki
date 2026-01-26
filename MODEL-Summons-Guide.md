# MODEL Summons Guide

MODEL summons are designed to **follow behind the player** with an **adjustable formation/offset**. They are **non-NPC** entities: they don’t use navigation, they don’t do collision-aware movement, and they effectively “stick” to the owner’s follow logic (ignoring blocks).

This type is ideal for “floating companions” such as swords, drones, halos, or orbiting visual helpers.

---

## What You Need

To create a MODEL summon you need:

- **At least one** `.blockymodel` file  
  - You can create **multiple variants** (recommended).
- The required **textures**
- *(Optional but strongly recommended)* **Animations**:
  - `Idle`
  - `Move`
  - `Attack`

> Currently, only these three animation slots are supported for MODEL summons.

---

## 1) Add Your Model Files to the Asset Pack

In your asset pack, place the summon resources under:

`Common/Npc/Intelligent/YourSummon/`

Recommended (but not required) folder layout:

- `Common/Npc/Intelligent/YourSummon/Models/`
- `Common/Npc/Intelligent/YourSummon/Textures/`
- `Common/Npc/Intelligent/YourSummon/Animations/`

Put your `.blockymodel`, textures, and animation assets there.

---

## 2) Create a ModelAsset for Each Variant

For each visual variant you want, create a new **ModelAsset** and configure it with:

- The `.blockymodel`
- Its texture(s)
- Its animations (`Idle`, `Move`, `Attack`) if available

Optional configuration you can also add per ModelAsset:

- **Trails**
- **Hitbox overrides**

### Hitbox Recommendation
For MODEL summons, it’s recommended to use a **very small hitbox**, so the summon doesn’t get in the way or collide visually with the player.

### Naming Recommendation (Important for Variants)
Name your ModelAssets consistently. Example:

- `Your_Summon_A`
- `Your_Summon_B`
- `Your_Summon_C`

This makes it much easier to understand how variants are assigned later.

---

## 3) Register the Summon via SummonConfig

Now create a **SummonConfig** asset.

Recommended approach:
- Copy the template **`Template_Summon_Model`** to simplify setup.

Then configure:

- **SummonType** → `MODEL`  
  - (This is usually the default if you started from the template.)
- **ModelAssets** → list the IDs of the ModelAssets you created
  - Add them **in the exact order** you want them to appear.

Example idea:

```json
"ModelAssets": [
  "Your_Summon_A",
  "Your_Summon_B",
  "Your_Summon_C"
]
```

> For a full explanation of what each **SummonConfig** setting does, see:  
> **[Summon Configuration](https://github.com/S3B4S5C/SummonLib-Docs/wiki/Summon-Configurations)**

---

## Variants: How ModelAssets Are Chosen

Variants are assigned **left-to-right** based on the `ModelAssets` list order.

If more summons are spawned than the number of variants available, the pattern **loops**.

### Example

- `ModelAssets = [A, B, C]`
- You summon **5**
- Result: **A, B, C, A, B**

This is intentionally designed to support effects like **Terraria’s Terraprisma**, where each sword can have a slightly different look/color while still belonging to the same summon type.

---

## Current Formation Limitations

At the moment, MODEL summons can only be positioned using built-in formations such as:

- **Orbit** around the player  

More formation styles will be added in the future (different layouts, custom patterns, etc.).

For a complete example implementation visit my [Terraprisma Mod Source](https://github.com/S3B4S5C/Terraprism-Mod/tree/main)