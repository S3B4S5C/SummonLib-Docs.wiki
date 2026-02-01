
Welcome to the **SummonLib** wiki. This documentation is focused **only** on the **asset-driven workflow**: how to define summons using JSON assets, how to organize them, and how to validate common configuration patterns.

---

## What is a Summon Asset?

A **SummonConfig** asset is a JSON file that describes a summon definition.  
Each asset file becomes one summon entry identified by its **asset id** (usually derived from the filename).

You can define summon kinds:

- **MODEL** — a summon represented by model assets (variants) *(stable)*
- **NPC_ROLE** — a summon based on an NPC Role identifier *(currently unstable)*
- **WORM** — a WIP summon type with segmented/chain-like behavior *(currently unstable)*

All of them are defined with the same asset type: `SummonConfig`.

To start creating your first summon visit [Getting Started](https://github.com/S3B4S5C/SummonLib-Docs/wiki/Getting-Started)
