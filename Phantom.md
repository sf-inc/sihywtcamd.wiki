![Phantom](https://static.wikia.nocookie.net/minecraft_fr_gamepedia/images/f/fc/FacePhantom.png/revision/latest?cb=20180503194656)

# 🧱 Through the Blocks

Phantoms can **phase** through blocks and **target** players without needing to see them directly.

## Description

* Phantoms can fly through blocks without suffocating.  
  They won't collide anything anymore.
* Phantoms can target a player without seeing it, through blocks.  
  Being in a confined area when phantoms spawn no longer guarantees player safety.

# 🕯️ Fear of Light

Phantoms are **repelled** by the light.

## Description

Phantoms cancel their attack and go back in the sky when passing through a block with a light level **greater** than **10**.  
Note that holding a light source might make light with a shader, but it doesn't place the light source. This **won't** repel Phantoms.

# 🏙️ Spawn in End Cities

Phantoms can spawn in **End Cities**.

## Description

Phantoms can spawn in End Cities.  
To limit their number, it checks if there is an End Rod nearby to successfully spawn.

# ✨ Cosmetics

Phantoms are **translucent**.

## Description

The phantom texture has an opacity of **50%**.

# Configuration

The configuration of the **Phantom** can be found in `.minecraft/config/sihywtcamd/overworld.json`.  
Every **Phantom** changes are ***server-side***. This means you don't need the mod on the client to enable these.

* `throughBlocks: [true|false]` to enable/disable phantoms phasing and targetting through blocks
* `lightFear: [true|false]` to enable/disable phantoms fear of light
* `spawnInEndCities: [true|false]` to enable/disable phantoms spawning in end cities

💭 Note that the configuration of the **Cosmetics** is not set with the configuration of the **Phantom**, see [Cosmetics](https://github.com/sf-inc/sihywtcamd/wiki/Cosmetics).  
**Cosmetics** changes are ***client-side***. This means people on a server can enable it according to their preference.