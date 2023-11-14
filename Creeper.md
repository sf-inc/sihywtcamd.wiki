![Creeper](https://static.wikia.nocookie.net/minecraft_fr_gamepedia/images/5/54/FaceCreeper.png/revision/latest?cb=20110320103112)

# 🎆 Explosion Effects

Creepers explosions deal **Mining Fatigue** and **Weakness** effects to close players.

## Description

* The radius of effects is **2 times** *(or 3 if charged creeper)* bigger than the explosion radius.  
This means 6 blocks for Creepers, and 9 blocks for Charged Creepers.
* The effects are always **level 1**.
* The duration of the effects depends on the distance of the target to the Creeper.  
The closer it is, the longer it lasts *(not linearly)*. The maximum duration is **7.5s** (150 ticks).

# 💥 Chain Explosions

Creepers explode when damaged by an explosion.

## Description

Creepers *(so as Charged Creepers)* don't get damages from explosions anymore, except from Charged Creeper explosions.  
When affected by an explosion, they ignite instead. This can chain creeper explosions, or at least explosions.

# Configuration

The configuration of the **Creeper** can be found in `.minecraft/config/sihywtcamd/overworld.json`.  
Every **Creeper** changes are ***server-side***. This means you don't need the mod on the client to enable these.

* `explosionFatigue: [true|false]` to enable/disable creeper explosions dealing Mining Fatigue
* `explosionWeakness: [true|false]` to enable/disable creeper explosions dealing Weakness
* `chainExplosions: [true|false]` to enable/disable creeper chain explosions