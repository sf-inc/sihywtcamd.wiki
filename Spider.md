![Spider](https://minecraft.wiki/images/SpiderFace.png?fcefb)

# 👶 Babies

Spiders can spawn **baby** Spiders on death.

## Description

* Spiders have a **15%** chance to spawn baby Spiders when they die.
* It spawns **2 to 7** babies depending on local difficulty and randomness.
  * It always spawn a minimum of **2** babies.
  * Randomness can add **0 to 2** babies.
  * Local difficulty can add **0 to 3** babies.
  * So, 2-4 to 5-7 depending on local difficulty.
* Baby spiders have **2x less** health and deal **2x less** damages.
* They don't drop loot, but drop experience.

# Configuration

The configuration of the **Spider** can be found in `.minecraft/config/sihywtcamd/arthropods.json`.  
Every **Spider** change is ***both side***. This means it works only if the server and the client have them enabled.

* `baby: [true|false]` to enable/disable spiders spawning babies on death.  
  NB: if enabled on the server and not on the client, it will works but baby spiders will have the same size as adults!