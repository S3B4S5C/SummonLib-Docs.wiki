
NPC-ROLE summons are **real NPC entities** (currently intended for **flying allies**) that can move **freely** within an area around the owner.

Unlike MODEL summons:

- They have **block collision**.
- When following you, they will attempt to navigate **around obstacles** instead of ignoring them.
- They can **take damage and die** (note: at the moment, hostile entities **do not actively track** these summons, but they *can* still be killed by other damage sources).

---

## Required Assets

To build an NPC-ROLE summon, you start the same way as a MODEL summon:

You need:

- One `.blockymodel`
- Its texture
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
  "Type": "Generic",
  "StartState": "Idle",
  "Parameters": {
    "Appearance": { "Value": "Bat" },
    "MaxHealth": { "Value": 15 },
    "NameTranslationKey": { "Value": "server.npcRoles.Bat.name" },
    "FlockArray": { "Value": ["Summoned_Bat_Ally"], "TypeHint": "String" },
    "AttackDistance": { "Value": 5 },
    "DesiredAttackDistanceRange": { "Value": [1.0, 1.2] },
    "MinHeightOverGround": { "Value": 0 },
    "MaxHeightOverGround": { "Value": 5 },
    "WanderRadius": { "Value": 10 }
  },
  "Appearance": { "Compute": "Appearance" },
  "MaxHealth": { "Compute": "MaxHealth" },
  "NameTranslationKey": { "Compute": "NameTranslationKey" },
  "BusyStates": ["Idle"],
  "MotionControllerList": [
    {
      "Type": "Fly",
      "MaxHorizontalSpeed": 20,
      "MaxSinkSpeed": 20,
      "MaxClimbSpeed": 10,
      "MinAirSpeed": 4,
      "Acceleration": 5,
      "MinHeightOverGround": { "Compute": "MinHeightOverGround" },
      "MaxHeightOverGround": { "Compute": "MaxHeightOverGround" },
      "MaxRollAngle": 180,
      "MaxTurnSpeed": 360
    }
  ],
  "Instructions": [
    {
      "Instructions": [
        {
          "Sensor": { "Type": "State", "State": "Idle" },
          "Instructions": [
            {
              "Sensor": { "Type": "State", "State": ".Default" },
              "Actions": [
                { "Type": "PlayAnimation", "Slot": "Status" },
                { "Type": "State", "State": ".Fly" }
              ]
            },
            {
              "Sensor": { "Type": "State", "State": ".Fly" },
              "Instructions": [
                {
                  "$Comment": "Move ONLY when there is a leash (so Seek has a valid destination).",
                  "Sensor": {
                    "Type": "Leash",
                    "Range": { "Compute": "WanderRadius" }
                  },
                  "BodyMotion": {
                    "Type": "Seek",
                    "SlowDownDistance": 1.5,
                    "StopDistance": 1,
                    "RelativeSpeed": 0.6
                  }
                }
              ]
            }
          ]
        }
      ]
    }
  ]
}
```
> You can copy and paste this

## What each field means

### Type and StartState (constants)

- `Type`: `"Generic"`
- `StartState`: `"Idle"`

### Editable Parameters (ONLY these can be changed)

All customization happens inside `Parameters`:

- `Appearance.Value` *(ModelAsset ID)*
- `MaxHealth.Value`
- `NameTranslationKey.Value`


`Appearance` must reference the **ModelAsset ID** you created earlier (example: `Your_Summon_A`).

`NameTranslationKey` is the translation key used for the NPC name.

- This usually **should not be visible**, so you can leave it as-is.
- If you want a generic existing one, you can use something like:
  - `server.npcRoles.Bat.name`

### Other settings

The rest (`AttackDistance`, `DesiredAttackDistanceRange`) are recommended to **keep as shown** unless you specifically want different combat behavior.

---

## Register the Summon (SummonConfig)

Now create a **SummonConfig** asset.

Recommended: copy the built-in template:

- `Template_Summon_NPC`

Then:

- Set **Npc Role Id** to the **ID of your NPC Role** you created above.

Once this is done, your **NPC-ROLE** summon is registered and ready to be used.
> For a full explanation of what each **SummonConfig** setting does, see:  
> **[Summon Configuration](https://github.com/S3B4S5C/SummonLib-Docs/wiki/Summon-Configurations)**
