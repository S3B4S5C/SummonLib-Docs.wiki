# Getting Started

SummonLib is currently focused on **two summon types**, both defined through **SummonConfig** assets.

## Summon Types

### 1) MODEL Summon
A **MODEL** summon is a **non-NPC model** without its own AI. It does not navigate the world: it follows the owner tightly and **ignores blocks** (no collision-aware pathing).

**Best for:** “floating weapons / companions” that should feel visually locked to the player.  
**Example:** *Terraria’s Terraprisma* style swords.

---

### 2) NPC_ROLE Summon
An **NPC_ROLE** summon spawns an **NPC Role** and lets the summon move **more freely** within an area around the owner.  
At the moment, this is intended for **aerial summons**.

**Best for:** minions that should roam and reposition around the player.  
**Example:** *a bat staff* style summon (bat minions).

---

## Setting Up

### 1) Install SummonLib
- Install **SummonLib** as a mod in your project.

### 2) Create an Asset Pack
- Create a server asset pack for your mod (ideally using the **Hytale Asset Editor**).

### 3) Add SummonLib as a Dependency
In your mod’s manifest, add SummonLib as a dependency:

```json
"Dependencies": {
  "s3b4s5:SummonLib": "1.0.0"
}
```
### 4) Choose which summon type you want to add first, then follow the corresponding guide:

[MODEL Summons Guide](https://github.com/S3B4S5C/SummonLib-Docs/wiki/MODEL-Summons-Guide)

[NPC_ROLE Summons Guide](https://github.com/S3B4S5C/SummonLib-Docs/wiki/NPC%E2%80%90ROLE-Summons-Guide)