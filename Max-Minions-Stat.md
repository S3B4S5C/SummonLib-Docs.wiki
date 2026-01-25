
`MaxMinions` controls how many **summon slots** a player has available.

Every summon consumes slots based on its `SlotCost`:

- If `SlotCost = 1` and the player has `MaxMinions = 3`, the player can have **up to 3** active summons.
- If `SlotCost = 2` and the player has `MaxMinions = 3`, the player can only have **1** summon (2 slots used) and **1 slot remains unused**.

This is the main reason you might see “I can only summon one” (or “none”): the summon can’t fit within the player’s available slots.

---

## How to Increase MaxMinions

You can increase (or change) the player’s available summon slots by adding a **StatModifier** to `MaxMinions`.

This is primarily intended for **equipment**, but the same idea can also apply to:

- Holding an item/weapon in hand
- Temporary buffs or effects
- Any asset system that supports applying stat modifiers

---

## Adding a StatModifier (Concept)

On the asset that grants the bonus (usually an Equipment’s **Functionality**):

1. Add a **StatModifier**
2. Set the stat to: `MaxMinions`
3. Set **Target** to: `Max`
4. Choose a modifier type:
   - **Additive** (recommended): adds flat slots
   - **Multiplicative**: multiplies the current max slots
5. Set the value:
   - Additive: `+1`, `+2`, etc.
   - Multiplicative: `x1.25`, `x2.0`, etc.

---

## Recommended Approach

### Additive (Preferred)
Use additive bonuses when you want predictable progression:

- “This accessory gives +2 summon slots.”
- “This armor set gives +1 summon slot.”

This is usually easier to balance and more intuitive for players.

### Multiplicative (Optional)
Use multiplicative bonuses when you want scaling:

- “Increase summon slots by 50%.”

This can stack in more complex ways, so it’s best used carefully.

---

## Example Use Cases

- **Accessory:** +1 MaxMinions
- **Armor set bonus:** +2 MaxMinions
- **Staff in hand:** +1 MaxMinions while held
- **Rare relic:** x2 MaxMinions

---

## What Happens In-Game

When the player tries to summon:

- The system checks the player’s current `MaxMinions`
- It sums the slot cost of existing summons
- If there isn’t enough free capacity, the summon won’t spawn (or only a partial amount spawns)

This is the intended way to cap summoning and make “summon builds” possible through gear and loadouts.
