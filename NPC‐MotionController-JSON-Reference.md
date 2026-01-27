> Under Construct, may be inaccurate

This page documents the JSON keys supported by MotionController

Use these objects inside a Role asset’s `MotionControllerList`.

> **Units**
> - Any key described as an *angle* is provided in **DEGREES** in JSON.
> - The engine converts many angles to **radians** internally.
> - Speeds/accelerations are in “world units per second” (engine units).

---

## Full examples (all available keys set)

### 1) Walk (ground locomotion) — all keys
```json
{
  "Type": "Walk",

  "EpsilonSpeed": 0.0001,
  "EpsilonAngle": 2.5,
  "MaxHeadRotationSpeed": 270.0,
  "ForceVelocityDamping": 0.65,
  "RunThreshold": 0.75,
  "RunThresholdRange": 0.20,

  "MaxWalkSpeed": 4.8,
  "MinWalkSpeed": 1.2,
  "MaxFallSpeed": 9.5,
  "MaxSinkSpeedFluid": 5.5,
  "Gravity": 12.0,
  "Acceleration": 6.5,

  "MaxRotationSpeed": 540.0,
  "MaxWalkTurnAngle": 110.0,
  "BlendRestTurnAngle": 45.0,
  "BlendRestRelativeSpeed": 0.35,

  "MaxClimbHeight": 1.8,

  "JumpHeight": 0.9,
  "MinJumpHeight": 0.7,
  "MinJumpDistance": 0.35,
  "JumpForce": 2.2,
  "JumpBlending": 0.6,
  "JumpDescentBlending": 1.3,
  "JumpDescentSteepness": 1.6,

  "AscentAnimationType": "Climb",

  "ClimbSpeedMult": 0.8,
  "ClimbSpeedPow": 1.15,
  "ClimbSpeedConst": 4.0,

  "MinDescentAnimationHeight": 1.4,
  "DescendFlatness": 0.55,
  "DescendSpeedCompensation": 0.8,

  "DescentAnimationType": "Fall",
  "DescentSteepness": 1.7,
  "DescentBlending": 2.2,

  "MaxDropHeight": 4.5,
  "FenceBlockSet": "Fence",

  "JumpRange": [0.2, 1.4],

  "MinHover": 0.6,
  "MaxHover": 1.4,
  "MinHoverClimb": 0.2,
  "MinHoverDrop": 0.1,
  "FloatsDown": false,
  "HoverFreq": 0.8,

  "MinHitSlowdown": 0.25
}
```

---

### 2) Fly (air locomotion) — all keys
```json
{
  "Type": "Fly",

  "EpsilonSpeed": 0.0001,
  "EpsilonAngle": 2.5,
  "MaxHeadRotationSpeed": 300.0,
  "ForceVelocityDamping": 0.55,
  "RunThreshold": 0.70,
  "RunThresholdRange": 0.15,

  "MinAirSpeed": 2.0,
  "MaxHorizontalSpeed": 14.0,
  "MaxClimbSpeed": 9.0,
  "MaxSinkSpeed": 16.0,
  "MaxFallSpeed": 60.0,
  "MaxSinkSpeedFluid": 6.0,

  "MaxClimbAngle": 55.0,
  "MaxSinkAngle": 80.0,

  "Acceleration": 8.0,
  "Deceleration": 7.0,
  "Gravity": 50.0,

  "MaxTurnSpeed": 420.0,
  "MaxRollAngle": 60.0,
  "MaxRollSpeed": 360.0,
  "RollDamping": 0.75,

  "MinHeightOverGround": 1.5,
  "MaxHeightOverGround": 12.0,

  "FastFlyThreshold": 0.7,
  "AutoLevel": false,
  "DesiredAltitudeWeight": 0.85
}
```

> **Note about Fly Type string:** in your decompiled `BuilderMotionControllerFly`, `getType()` returns `"fly"` (lowercase), while the runtime controller class reports `"Fly"`.  
> Many asset systems map builders by a registry key and may be case-insensitive, but **to be safe**: use the same `Type` string you see in the vanilla assets you’re copying from (often `"Fly"`). If your build only recognizes `"fly"`, change it accordingly.

---

### 3) Dive (swimming / underwater locomotion) — all keys
```json
{
  "Type": "Dive",

  "EpsilonSpeed": 0.0001,
  "EpsilonAngle": 2.5,
  "MaxHeadRotationSpeed": 240.0,
  "ForceVelocityDamping": 0.60,
  "RunThreshold": 0.70,
  "RunThresholdRange": 0.20,

  "MaxSwimSpeed": 5.5,
  "MaxDiveSpeed": 6.0,
  "MaxFallSpeed": 12.0,
  "MaxSinkSpeed": 5.0,

  "Gravity": 9.0,
  "Acceleration": 4.5,

  "MaxRotationSpeed": 480.0,
  "MaxSwimTurnAngle": 100.0,

  "FastSwimThreshold": 0.75,

  "SwimDepth": 0.2,
  "SinkRatio": 0.7,

  "MinDiveDepth": 0.3,
  "MaxDiveDepth": 18.0,

  "MinDepthAboveGround": 1.2,
  "MinDepthBelowSurface": 1.5,

  "MinWaterDepth": 2.0,
  "MaxWaterDepth": 25.0,

  "DesiredDepthWeight": 0.90
}
```

---

# Common keys (all motion controllers)

These are parsed by `BuilderMotionControllerBase.readCommonConfig()`.

| Key | Type | Default | Constraints | Meaning |
|---|---|---:|---|---|
| `Type` | string | *(required)* | non-empty | Motion controller type identifier (e.g., `Walk`, `Fly`, `Dive`). |
| `EpsilonSpeed` | number | `1e-5` | `> 0` | Minimum speed treated as non-zero (reduces micro-jitter). |
| `EpsilonAngle` | number (deg) | `3.0` | `> 0` | Minimum angle delta treated as non-zero (degrees). Converted to radians internally. |
| `MaxHeadRotationSpeed` | number (deg/s) | `360.0` | `0..360` | Max head rotation speed. Converted to radians/sec internally. |
| `ForceVelocityDamping` | number | `0.5` | `> 0` | Damping applied to external force/velocity over time (knockback/push). |
| `RunThreshold` | number | `0.7` | `0..1` | Relative speed threshold for “fast movement” (often run animation). |
| `RunThresholdRange` | number | `0.15` | `0..1` | Hysteresis range for switching between walking/running. |

---

# Walk controller keys

Parsed by `BuilderMotionControllerWalk.readConfig()`.

| Key | Type | Default | Constraints | Meaning |
|---|---|---:|---|---|
| `MaxWalkSpeed` | number | `3.0` | `> 0` | Maximum horizontal speed on ground. |
| `MinWalkSpeed` | number | `0.1` | `>= 0` | Minimum horizontal speed while moving. Must be `<= MaxWalkSpeed`. |
| `MaxFallSpeed` | number | `8.0` | `> 0` | Maximum fall speed (vertical). |
| `MaxSinkSpeedFluid` | number | `4.0` | `> 0` | Maximum sink speed while in fluids. |
| `Gravity` | number | `10.0` | `> 0` | Gravity used by this controller. |
| `Acceleration` | number | `3.0` | `> 0` | Acceleration toward desired ground speed. |
| `MaxRotationSpeed` | number (deg/s) | `360.0` | `> 0` | Max body rotation speed. Converted to radians/sec internally. |
| `MaxWalkTurnAngle` | number (deg) | `90.0` | `0..180` | Max angle NPC can keep moving without doing a “turn in place”. |
| `BlendRestTurnAngle` | number (deg) | `60.0` | `0..180` | If heading blending needs more turn than this, movement speed is reduced. |
| `BlendRestRelativeSpeed` | number | `0.2` | `0..1` | Relative speed used when `BlendRestTurnAngle` triggers slowdown. |
| `MaxClimbHeight` | number | `1.3` | `> 0` | Maximum step/climb height. |
| `JumpHeight` | number | `0.5` | `>= 0` | Extra height above climb height during a jump. |
| `MinJumpHeight` | number | `0.6` | `>= 0` | Minimum height above which a jump is attempted. |
| `MinJumpDistance` | number | `0.2` | `> 0` | Minimum distance required to actually execute a jump. |
| `JumpForce` | number | `1.5` | `> 0` | Upward force multiplier during jump. |
| `JumpBlending` | number | `1.0` | `0..1` | Upward jump curve blending (`0` = more curved, `1` = more linear). |
| `JumpDescentBlending` | number | `1.0` | `>= 0` | Descent curve blending (`0` = linear, higher = more curved). |
| `JumpDescentSteepness` | number | `1.0` | `> 0` | Steepness of the descent portion of a jump. |
| `AscentAnimationType` | enum | `Walk` | `Walk`, `Jump`, `Climb`, `Fly`, `Idle` | Movement state/animation used while ascending a block. |
| `ClimbSpeedMult` | number | `0.0` | *(no explicit validator)* | Climb speed formula multiplier: `const + mult * walkSpeed ** pow`. |
| `ClimbSpeedPow` | number | `1.0` | *(no explicit validator)* | Climb speed exponent. |
| `ClimbSpeedConst` | number | `5.0` | `> 0` | Climb speed constant term. |
| `MinDescentAnimationHeight` | number | `1.0` | `>= 0` | Min drop distance before switching to descent animation type. |
| `DescendFlatness` | number | `0.7` | `0..1` | How much forward motion is preserved while descending. |
| `DescendSpeedCompensation` | number | `0.9` | `0..1` | Compensation factor to reduce forward-speed loss while descending. |
| `DescentAnimationType` | enum | `Fall` | `Walk`, `Fall`, `Idle` | Movement state/animation used while descending. |
| `DescentSteepness` | number | `1.4` | `> 0` | Steepness of the descent curve. |
| `DescentBlending` | number | `1.8` | `>= 0` | Descent curve blending (`0` = linear, higher = more curved). |
| `MaxDropHeight` | number | `3.0` | `> 0` | Maximum drop height considered “safe”. |
| `FenceBlockSet` | string (asset key) | `Fence` | must exist (can be empty) | BlockSet treated as unclimbable (fence-like). |
| `JumpRange` | array[2] | `[0.0, 0.0]` | `0..10`, weakly monotonic | Jump distance range. |
| `MinHover` | number | `0.0` | `>= 0` | Minimum hover height over ground. |
| `MaxHover` | number | `0.0` | `>= 0` | Maximum hover height over ground. Must be `>= MinHover`. |
| `MinHoverClimb` | number | `0.0` | `>= 0` | Minimum hover height while climbing. Must be `<= MinHover`. |
| `MinHoverDrop` | number | `0.0` | `>= 0` | Minimum hover height while dropping. Must be `<= MinHover`. |
| `FloatsDown` | boolean | `true` | — | If true, the NPC floats down when hover is enabled; otherwise gravity decides. |
| `HoverFreq` | number | `0.0` | `>= 0` | Hover oscillation frequency (`0` disables oscillation). |
| `MinHitSlowdown` | number | `0.1` | `0..1` | Minimum percentage to slow down by when hit from behind. Internally stored as `maxWalkSpeedAfterHitMultiplier = 1 - MinHitSlowdown`. |

**Walk validation constraints (must hold):**
- `MinHover <= MaxHover`
- `MinHoverClimb <= MinHover`
- `MinHoverDrop <= MinHover`
- `MinWalkSpeed <= MaxWalkSpeed`

---

# Fly controller keys

Parsed by `BuilderMotionControllerFly.readConfig()`.

| Key | Type | Default | Constraints | Meaning |
|---|---|---:|---|---|
| `MinAirSpeed` | number | `0.1` | `>= 0` | Minimum air speed to avoid stalling. |
| `MaxHorizontalSpeed` | number | `8.0` | `> 0` | Maximum horizontal flight speed. |
| `MaxClimbSpeed` | number | `6.0` | `> 0` | Maximum upward flight speed. |
| `MaxSinkSpeed` | number | `10.0` | `> 0` | Maximum controlled sink/drop speed. |
| `MaxFallSpeed` | number | `40.0` | `> 0` | Maximum fall speed (terminal velocity limit). |
| `MaxSinkSpeedFluid` | number | `4.0` | `>= 0` | Max sink/fall speed while in fluids. |
| `MaxClimbAngle` | number (deg) | `45.0` | `> 0` | Max climb pitch angle (degrees). Converted to radians internally. |
| `MaxSinkAngle` | number (deg) | `85.0` | `> 0` | Max sink pitch angle (degrees). Converted to radians internally. |
| `Acceleration` | number | `4.0` | `> 0` | Speed increase rate toward desired steering speed. |
| `Deceleration` | number | `4.0` | `> 0` | Speed decrease rate when steering slows/stops. |
| `Gravity` | number | `40.0` | `> 0` | Gravity used by flight controller. |
| `MaxTurnSpeed` | number (deg/s) | `180.0` | `> 0` | Maximum turn speed. Converted to radians/sec internally. |
| `MaxRollAngle` | number (deg) | `45.0` | `> 0` | Maximum bank roll angle. Converted to radians internally. |
| `MaxRollSpeed` | number (deg/s) | `180.0` | `> 0` | Maximum roll rate. Converted to radians/sec internally. |
| `RollDamping` | number | `0.9` | `0..1` | Roll smoothing (higher = more damping/lag). |
| `MinHeightOverGround` | number | `1.0` | `>= 0` | Preferred minimum height over ground. |
| `MaxHeightOverGround` | number | `20.0` | `> 0` | Preferred maximum height over ground. |
| `FastFlyThreshold` | number | `0.6` | `0..1` | Relative threshold for “fast fly” animation/state. |
| `AutoLevel` | boolean | `true` | — | If true, pitch returns to 0 when steering is not applying pitch. |
| `DesiredAltitudeWeight` | number | `0.0` | `0..1` | Preference strength for staying within the desired height range. (`0` doesn’t care, `1` strongly tries.) |

---

# Dive controller keys

Parsed by `BuilderMotionControllerDive.readConfig()`.

| Key | Type | Default | Constraints | Meaning |
|---|---|---:|---|---|
| `MaxSwimSpeed` | number | `3.0` | `> 0` | Maximum horizontal swim speed. |
| `MaxDiveSpeed` | number | `8.0` | `> 0` | Maximum vertical swim speed (up/down). |
| `MaxFallSpeed` | number | `10.0` | `> 0` | Terminal fall speed while in air. |
| `MaxSinkSpeed` | number | `4.0` | `> 0` | Terminal sink speed while underwater. |
| `Gravity` | number | `10.0` | `> 0` | Gravity used by dive controller. |
| `Acceleration` | number | `3.0` | `> 0` | Acceleration toward desired swim speed. |
| `MaxRotationSpeed` | number (deg/s) | `360.0` | `> 0` | Max rotation speed (degrees/sec). Converted to radians/sec internally. |
| `MaxSwimTurnAngle` | number (deg) | `90.0` | `0..180` | Max heading change allowed while still moving forward (turn constraint). |
| `FastSwimThreshold` | number | `0.6` | `0..1` | Relative threshold for “fast swim” animation/state. |
| `SwimDepth` | number | `0.4` | `-1..1` | How submerged the NPC must be to “count as swimming”. `0` = eye height, `-1` = bottom of bbox, `+1` = top of bbox. |
| `SinkRatio` | number | `1.0` | `>= 0` | Relative sink/climb speed ratio while wandering. |
| `MinDiveDepth` | number | `0.0` | `>= 0` | Minimum desired dive depth below surface. |
| `MaxDiveDepth` | number | `Double.MAX_VALUE` | `> 0` | Maximum desired dive depth below surface. |
| `MinDepthAboveGround` | number | `1.0` | `>= 0` | Desired minimum clearance above underwater ground. |
| `MinDepthBelowSurface` | number | `1.0` | `>= 0` | Desired minimum clearance below water surface. |
| `MinWaterDepth` | number | `1.0` | `>= 0` | Minimum water depth required (parsed; builder labels it “Unknown”). |
| `MaxWaterDepth` | number | `0.0` | `>= 0` | Maximum water depth considered (parsed; builder labels it “Unknown”). |
| `DesiredDepthWeight` | number | `0.0` | `0..1` | Preference strength for staying within desired depth constraints. |

---

## Practical tuning notes (quick)
- **Walk feels “snappy”**: increase `Acceleration`, `MaxRotationSpeed`, reduce `EpsilonSpeed`.
- **Walk feels “slidy”**: increase `EpsilonSpeed` slightly, reduce `Acceleration`.
- **Fly overreacts / wobbles**: reduce `MaxTurnSpeed`, increase `RollDamping`, reduce `MaxRollSpeed`.
- **Fly sticks too low / too high**: tune `MinHeightOverGround`, `MaxHeightOverGround`, and `DesiredAltitudeWeight`.
- **Dive NPC keeps surfacing**: increase `MinDepthBelowSurface` and increase `DesiredDepthWeight`.

