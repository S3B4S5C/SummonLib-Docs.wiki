# NPC-ROLE Summons

NPC-ROLE summons are **real NPC entities** (currently intended for **flying allies**) that can move **freely** within an area around the owner.

Unlike MODEL summons:

- They have **block collision**.
- When following you, they will attempt to navigate **around obstacles** instead of ignoring them.
- They can **take damage and die** (note: at the moment, hostile entities **do not actively track** these summons, but they *can* still be killed by other damage sources).

---

## Required Assets (Same as MODEL)

To build an NPC-ROLE summon, you start the same way as a MODEL summon:

You need:

- At least one `.blockymodel` (you may have multiple variants)
- Its textures
- Animations (optional but **highly recommended**): **Idle**, **Move**, **Attack**  
  *(Only these 3 are supported right now.)*

Place these in your asset pack under:

`Common/Npc/Intelligent/YourSummon/`

Recommended (but not required) folder structure:

- `Models/`
- `Textures/`
- `Animations/`

---

## Create the ModelAsset (Same as MODEL)

Create a **ModelAsset** and configure:

- The model
- The texture
- The animations (Idle / Move / Attack)

Optional:

- Trails
- Hitbox edits (recommended: keep it **small** to avoid awkward collisions around the player)

If you plan to have variants, create one ModelAsset per variant and name them clearly, for example:

- `Your_Summon_A`
- `Your_Summon_B`
- `Your_Summon_C`

---

## Animation Notes (Important for NPC-ROLE)

**Idle** is the animation the NPC plays when it has **no target** and is **not actively chasing** (or returning because it got too far).

However, NPC-ROLE summons will often still **drift / reposition** around the player even when “idle”, so they are not perfectly still.

Because of that, it is usually best to:

- Use the **same animation** for **Idle** and **Move**,  
  unless you have a special case that truly benefits from a separate idle.

---

## Create the NPC Role

Next, create an **NPC Role** asset using this structure:

```json
{
  "Type": "Variant",
  "Reference": "Template_Summoned_Flying_Ally_Custom",
  "Modify": {
    "Appearance": "YourModelAsset",
    "MaxHealth": 15,
    "NameTranslationKey": "server.npcRoles.YourSummon.name",
    "AttackDistance": 5,
    "DesiredAttackDistanceRange": [
      1.0,
      9.0
    ]
  }
}
```

## What each field means

### `Type` and `Reference` (constants)

- `Type`: `"Variant"`
- `Reference`: `"Template_Summoned_Flying_Ally_Custom"`

### `Appearance`

`Appearance` must reference the **ModelAsset ID** you created earlier (example: `Your_Summon_A`).

### `NameTranslationKey`

`NameTranslationKey` is the translation key used for the NPC name.

- This usually **should not be visible**, so you can leave it as-is.
- If you want a generic existing one, you can use something like:
  - `server.npcRoles.Bat.name`

### Other settings

The rest (`MaxHealth`, `AttackDistance`, `DesiredAttackDistanceRange`) are recommended to **keep as shown** unless you specifically want different combat behavior.

---

## Register the Summon (SummonConfig)

Now create a **SummonConfig** asset.

Recommended: copy the built-in template:

- `Template_Summon_NPC`

Then:

- Set **Npc Role Id** to the **ID of your NPC Role** you created above.

Once this is done, your **NPC-ROLE** summon is registered and ready to be used.

---

## Configuration Reference

For a full explanation of what each SummonConfig setting does, see: