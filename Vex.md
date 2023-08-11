![Vex](https://static.wikia.nocookie.net/minecraft_fr_gamepedia/images/9/9e/VexFace.png/revision/latest?cb=20161117002948)

# 🔗 Death Link 

Vexes **summoned** by an Evoker die when the evoker does.

## Description

Every Vex that an Evoker has summoned will instantly die when the Evoker that summoned them dies.  
If a Vex spawned in any other way, it must be killed directly.

# ♾️ Natural Spawn

Vexes can spawn naturally in **Dark Forests**.

## Description

* **Natural** spawn as a monster.
* Spawn in group of **2** to **3**.
* Spawn **4x less** frequently than Spiders or Creepers, but **2.5x more** frequently than Endermen.

# ✨ Cosmetic

Vexes are **translucent**.

## Description

The Vex texture has an opacity of **80%**.  
Wings were already a bit translucent, so they now have an opacity of 50%.  
Some details like eyes and eyebrows have a more opaque texture to look better.

# Configuration

The configuration of the **Vex** can be found in `.minecraft/config/sihywtcamd/overworld.json`.  
Every **Vex** changes are ***server-side***. This means you don't need the mod on the client to enable these.

* `dieWithEvoker: [true|false]` to enable/disable phantoms phasing and targetting through blocks
* `naturalSpawnDarkForest: [true|false]` to enable/disable phantoms fear of light

💭 Note that the configuration of the **Cosmetic** is not set with the configuration of the **Vex**, see [Cosmetic](https://github.com/sf-inc/sihywtcamd/wiki/Cosmetic).  
**Cosmetic** changes are ***client-side***. This means people on a server can enable it according to their preference.