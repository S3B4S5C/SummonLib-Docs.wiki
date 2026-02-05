# NPC-ROLE Summons Guide 
NPC-ROLE summons are **real NPC entities** (intended for allies that can move with **real navigation**).  
Unlike MODEL summons:

- They have **block collision**.
- When following you, they try to **navigate around obstacles** instead of ignoring them.
- They can **take damage and die** (note: hostile entities may not consistently “track” them yet, but they can still die from damage sources).

---

## 0) Before You Start: Models & Attacks (Important)

### Easiest approach (recommended)
Use a **vanilla Hytale model** (or model your summon using the **same humanoid conventions** Hytale uses).

This **avoids needing to implement `itemAnimation`** just to make attacks play correctly, which saves a lot of work.

### Full customization (advanced)
If you want **100% control** over how attacks work/animate, you’ll likely need to implement the attack behavior **from scratch** (including the animation flow).

> In the next few days I’ll be making an **example mod** and adding documentation to explain this properly (this is more of a Hytale animation/system topic than a SummonLib one).  
> I also plan to make this easier later with templates or helpers.

---

## Required Assets

To build an NPC-ROLE summon, you start similarly to a MODEL summon:

You need:

- One `.blockymodel`
- Its texture
- Animations (optional but recommended):
  - **Idle**
  - **Move**

> **Attack animation is more complicated** and is not as “plug and play” as Idle/Move (explained in the section above).

Place these in your asset pack under:

`Common/Npc/Intelligent/YourSummon/`

Recommended (but not required) folder structure:

- `Models/`
- `Textures/`
- `Animations/`

---

## 1) Create the ModelAsset (Same as MODEL)

Create a **ModelAsset** and configure:

- The model
- The texture
- The animations (**Idle / Move**) if available

Optional:

- Trails
- Hitbox edits (recommended: keep it **small** to avoid awkward collisions around the player)

---

## 2) Animation Notes (Updated)

- **Idle** and **Move** are straightforward: just attach the animations to the ModelAsset.
- **Attack** is not covered here yet (it depends on how Hytale runs NPC attacks + animation triggers).  
  I’ll document this later and provide an example mod.  
  **For now**, you can set the NPC Role `Attack` field to **`Root_Attack_Melee`** (or `Root_NPC_Attack_Melee`) as a working default until more specialized attack roots and custom attack animation setups are documented.

---

## 3) Create the NPC Role (New Minimal Variant Format)

Instead of writing a big NPC Role from scratch, you now create a **Variant NPC Role** that references one of SummonLib’s abstract roles.

### Flying (uses `SummonLib_Fly_Abstract`)

```json
{
  "Type": "Variant",
  "Reference": "SummonLib_Fly_Abstract",
  "Modify": {
    "Appearance": "Bat",
    "Attack": "Root_NPC_Attack_Melee",
    "AttackDistance": 2
  }
}
```

### Ground (uses `SummonLib_Walk_Abstract`)

```json
{
  "Type": "Variant",
  "Reference": "SummonLib_Walk_Abstract",
  "Modify": {
    "Appearance": "Trurk_Hunter",
    "Attack": "Root_NPC_Attack_Melee",
    "AttackDistance": 2
  }
}
```

### What matters most
- **`Modify.Appearance`** must reference your **ModelAsset ID** (the summon’s visuals).
- The abstract roles include more tunable parameters — check the abstract assets to see what else you can override.

### Translation key (still needed)
You should still keep your **name translation key** entry (same idea as before).  
If you used a custom key previously, keep it in your language file so your NPC name resolves correctly.

---

## 4) Register the Summon (SummonConfig)

This part is mostly the same conceptually:

- Create a **SummonConfig** for your summon.
- Point it to your **NPC Role ID**.
 
> For the exact fields, refer to: **[Summon Configuration](https://github.com/S3B4S5C/SummonLib-Docs/wiki/Summon-Configurations)**

---

## Example Mod

You can use mod [Nightwing Summons](https://www.curseforge.com/hytale/mods/nightwing-summons) as a reference example:

