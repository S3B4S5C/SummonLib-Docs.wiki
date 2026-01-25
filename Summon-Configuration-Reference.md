_This page may be a little bit inaccurate, I'll be updating it._

---

This page describes every field supported by **SummonConfig** and explains which summon type it applies to:

- **MODEL**: A non-NPC model that follows the player using formation logic (no block collision).
- **NPC_ROLE**: A flying NPC-based summon that navigates around the player with **block collision**.

> Note: In JSON, the *asset* `Type` is **always** `"SummonConfig"`.  
> The summon kind is controlled by `SummonType`.

---

## Minimal examples

### MODEL
```json
{
  "Type": "SummonConfig",
  "SummonType": "Model",
  "SlotCost": 1,
  "Damage": 6.0,
  "DetectRadius": 8.0,
  "RequireOwnerLoS": true,
  "RequireSummonLoS": true,
  "ModelAssets": ["Example_A", "Example_B", "Example_C"],
  "ModelScale": 2.0
}
```

### NPC_ROLE
```json
{
  "Type": "SummonConfig",
  "SummonType": "NpcRole",
  "SlotCost": 1,
  "Damage": 5.0,
  "DetectRadius": 12.0,
  "RequireOwnerLoS": true,
  "RequireSummonLoS": true,
  "NpcRoleId": "Summoned_Bat_Ally",
  "ApplySeparation": true,
  "DespawnTimerSeconds": 300,
  "InitialModelScaleOverride": 1.0,
  "DebugSpawnFactory": false
}
```

---

## Field applicability summary

### Shared fields (MODEL + NPC_ROLE)
- `SlotCost`
- `Damage`
- `DetectRadius`
- `RequireOwnerLoS`
- `RequireSummonLoS`
- `Tuning` (some sub-fields affect MODEL only; see below)
- `FollowController`

### MODEL-only fields
- `ModelAssets`
- `ModelScale`

### NPC_ROLE-only fields
- `NpcRoleId`
- `ApplySeparation`
- `DespawnTimerSeconds`
- `InitialModelScaleOverride`
- `DebugSpawnFactory`

---

## Common fields (MODEL + NPC_ROLE)

### Type (asset type)
**Key:** `Type`  
**Applies to:** MODEL + NPC_ROLE  
**Meaning:** Identifies this JSON as a SummonConfig asset.  
**Value:** Must be `"SummonConfig"`.

### SummonType
**Key:** `SummonType`  
**Applies to:** MODEL + NPC_ROLE  
**Meaning:** Selects which summon implementation to use.  
**Values:**
- `"Model"` for MODEL summons
- `"NpcRole"` for NPC_ROLE summons

### SlotCost
**Key:** `SlotCost`  
**Applies to:** MODEL + NPC_ROLE  
**Meaning:** How many “minion slots” this summon consumes per instance.  
**Notes:** If the player’s **MaxMinions** is too low, extra summons will not spawn (or will be removed, depending on your setup).

### Damage
**Key:** `Damage`  
**Applies to:** MODEL + NPC_ROLE  
**Meaning:** Damage applied per successful hit.  
**Notes:** If set to `0`, summons will still move/target, but will not deal damage.

### DetectRadius
**Key:** `DetectRadius`  
**Applies to:** MODEL + NPC_ROLE  
**Meaning:** Radius used to search for valid targets around the summon/owner.  
**Notes:** If `0`, the summon will never acquire targets (pure follow/formation behavior).

### RequireOwnerLoS
**Key:** `RequireOwnerLoS`  
**Applies to:** MODEL + NPC_ROLE  
**Meaning:** If `true`, the **owner** must have line-of-sight to the target for the summon to keep/choose it.

### RequireSummonLoS
**Key:** `RequireSummonLoS`  
**Applies to:** MODEL + NPC_ROLE  
**Meaning:** If `true`, the **summon** must have line-of-sight to the target for the summon to keep/choose it.

---

## MODEL fields

### ModelAssets
**Key:** `ModelAssets`  
**Applies to:** MODEL only  
**Meaning:** A list of ModelAsset IDs used as **variants** for this summon.  
**Behavior:** Variants are selected left-to-right and loop when spawning more summons than the list length.

Example:
- `ModelAssets = [A, B, C]`
- You summon 5 → `A, B, C, A, B`

### ModelScale
**Key:** `ModelScale`  
**Applies to:** MODEL only  
**Meaning:** Scale multiplier applied to the spawned model summon.

---

## NPC_ROLE fields

### NpcRoleId
**Key:** `NpcRoleId`  
**Applies to:** NPC_ROLE only  
**Meaning:** The ID of the **NPC Role** asset the summon should spawn as.

### ApplySeparation
**Key:** `ApplySeparation`  
**Applies to:** NPC_ROLE only  
**Meaning:** Enables/disables separation behaviors for NPC movement to avoid stacking.  
**Notes:** Typically keep `true` unless you want NPCs to intentionally stack tightly.

### DespawnTimerSeconds
**Key:** `DespawnTimerSeconds`  
**Applies to:** NPC_ROLE only  
**Meaning:** A lifetime timer (in seconds) for the NPC summon.  
**Notes:** Depending on the NPC role template, this may be handled inside the role logic.

### InitialModelScaleOverride
**Key:** `InitialModelScaleOverride`  
**Applies to:** NPC_ROLE only  
**Meaning:** Optional scale override applied at spawn-time (set `0` to use the role’s default scale).

### DebugSpawnFactory
**Key:** `DebugSpawnFactory`  
**Applies to:** NPC_ROLE only  
**Meaning:** Enables extra debug logging when creating NPC summon entities.

---

## Tuning (SummonTuning)

**Key:** `Tuning`  
**Applies to:** MODEL + NPC_ROLE (some values matter more for MODEL; noted per field)  
**Meaning:** Optional tuning block that controls movement, attack cadence, leashes, and performance throttles.

```json
"Tuning": {
  "FollowSpeed": 16.0,
  "TravelToTargetSpeed": 10.0,
  "HitDistance": 1.2,
  "HitDamageDelaySec": 0.14,
  "AttackIntervalSec": 0.45,
  "LeashSummonToOwner": 10.0,
  "LeashTargetToOwner": 8.0,
  "HoverAboveOwner": 6.0,
  "MaxAboveOwner": 10.0,
  "OwnerMaintenanceCooldownSec": 0.35
}
```

### FollowSpeed
**Key:** `FollowSpeed`  
**Applies to:** Primarily MODEL  
**Meaning:** How quickly a summon moves back to its **home** position when it has no target.  
**NPC note:** NPC_ROLE movement speed is mainly controlled by its NPC Role (navigation).

### TravelToTargetSpeed
**Key:** `TravelToTargetSpeed`  
**Applies to:** MODEL + NPC_ROLE  
**Meaning:** How quickly the summon moves toward its **attack anchor** around a target.

### HitDistance
**Key:** `HitDistance`  
**Applies to:** MODEL + NPC_ROLE  
**Meaning:** Distance threshold (to the anchor) required to schedule a hit.

### HitDamageDelaySec
**Key:** `HitDamageDelaySec`  
**Applies to:** MODEL + NPC_ROLE  
**Meaning:** Delay between reaching hit range and applying damage.

### AttackIntervalSec
**Key:** `AttackIntervalSec`  
**Applies to:** MODEL + NPC_ROLE  
**Meaning:** Cooldown between consecutive attacks.

### LeashSummonToOwner
**Key:** `LeashSummonToOwner`  
**Applies to:** MODEL + NPC_ROLE  
**Meaning:** If the summon gets farther than this distance from the owner, it drops the target and returns to home.

### LeashTargetToOwner
**Key:** `LeashTargetToOwner`  
**Applies to:** MODEL + NPC_ROLE  
**Meaning:** If the target is farther than this distance from the owner, the summon drops it and returns to home.

### HoverAboveOwner
**Key:** `HoverAboveOwner`  
**Applies to:** MODEL + NPC_ROLE  
**Meaning:** Vertical offset added to the summon’s home position relative to the owner.

### MaxAboveOwner
**Key:** `MaxAboveOwner`  
**Applies to:** MODEL + NPC_ROLE  
**Meaning:** Upper clamp for the home vertical offset. Prevents the summon from going too high above the owner.

### OwnerMaintenanceCooldownSec
**Key:** `OwnerMaintenanceCooldownSec`  
**Applies to:** MODEL + NPC_ROLE  
**Meaning:** Throttle interval for owner-wide maintenance (slot enforcement + indexing rebuild).  
**Tip:** Increase slightly if you have many summons and want fewer periodic checks.

---

## FollowController (BackOrbitFollowController)

**Key:** `FollowController`  
**Applies to:** MODEL + NPC_ROLE  
**Meaning:** Controls the formation math for:
- **Home position** (where summons idle/follow relative to the owner)
- **Attack anchors** (where summons orbit around a target)

```json
"FollowController": {
  "BaseBack": 0.4,
  "Radius": 1.4,
  "SpreadDeg": 120.0,
  "BaseHeight": 0.8,
  "OrbitRadius": 0.9,
  "AttackHeight": 0.48,
  "MinPitchRad": -0.6,
  "MaxPitchRad": 0.55
}
```

### BaseBack
**Meaning:** Base distance behind the owner (formation center).

### Radius
**Meaning:** Side radius used to spread summons across the formation.

### SpreadDeg
**Meaning:** Angular spread for the “fan” formation behind the owner.

### BaseHeight
**Meaning:** Base vertical offset applied to home points (before tuning hover/clamps).

### OrbitRadius
**Meaning:** Radius of the orbit ring used for target attack anchors.

### AttackHeight
**Meaning:** Vertical offset for attack anchors around the target.

### MinPitchRad / MaxPitchRad
**Meaning:** Pitch clamp range used when aligning summons to the owner’s look direction.

---

## Troubleshooting notes

- If the server logs say it **cannot decode** `SummonType`, double-check the exact string values (`"Model"` / `"NpcRole"`).
- If nothing loads, verify the file path matches your asset store path (e.g. `Server/Entity/SummonLib/Summons/*.json`) and that your mod pack is being scanned.
