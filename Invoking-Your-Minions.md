
This page explains how to configure an **Item** that can **summon** and **remove** your minions using assets only.

---

## Overview

You will create:

1. Two (or three) **Interaction** assets  
2. One **RootInteraction** for each interaction  
3. An **Item** that triggers those RootInteractions via **Primary** and **Secondary** use

You **must** have:

- One `SummonCast` interaction (to summon)
- One removal interaction:
  - `SummonRemoveLast` **or**
  - `SummonClearSummons`

---

## Step 1 — Create the Interactions

Create new **Interaction** assets by copying the built-in templates.

You need at least:

### A) Summon interaction (required)
- **Type:** `SummonCast`
- Configure:
  - `SummonId`: the ID of the summon you want to spawn
  - `Amount`: how many to spawn per use
  - `Mode`: typically `ADD`

### B) Removal interaction (required: pick one)
Choose one:

- **Type:** `SummonRemoveLast`  
  Removes the most recently spawned summon (for the owner).

**or**

- **Type:** `SummonClearSummons`  
  Removes all summons owned by the player.

(Optional) If you want both removal behaviors, create **both** interactions.

---

## Step 2 — Create RootInteractions

Create **one RootInteraction per action**:

- One RootInteraction for **SummonCast**
- One RootInteraction for your chosen **removal** interaction

Inside each RootInteraction:

- Add an entry in `Interactions` (or the equivalent list/field in the editor)
- Reference the Interaction asset you created in Step 1

Result:

- `Root_Summon_<YourSummon>` → references your `SummonCast`
- `Root_Remove_<YourSummon>` → references your removal interaction

---

## Step 3 — Create (or edit) the Item

Create your custom **Item** (or edit an existing one).

In the Item’s **Interactions** section:

- Set **Primary** → your `RootInteraction` that casts (`SummonCast`)
- Set **Secondary** → your `RootInteraction` that removes (`SummonRemoveLast` or `SummonClearSummons`)

---

## Step 4 — Test in-game

Equip the item and use it:

- **Primary use:** spawns your summon(s)
- **Secondary use:** removes summons using the behavior you chose

If you notice you can only summon **one** (or **none**), that’s usually because of the player’s current **summon slot limit** and the summon’s **SlotCost**.

For a full explanation, see:

- [Max Minion Stat](https://github.com/S3B4S5C/SummonLib-Docs/wiki/Max-Minions-Stat)
