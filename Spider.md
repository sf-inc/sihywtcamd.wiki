![Spider](https://static.wikia.nocookie.net/minecraft_fr_gamepedia/images/f/f7/FaceAraign%C3%A9e.png/revision/latest?cb=20180503200806)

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

# 🕸️ Web Projectiles

Spiders can **shoot webs**.

## Description

* Spiders *(so as Cave Spiders)* can shoot webs at targets, with a similar behavior to Skeletons.
* This goal has a range of **15 blocks**, and Spiders can switch to normal attacks if close.
* Web projectiles spawn a **Messy Cobweb** on target.
  * If it doesn't touch a mob, nothing is spawned.
  * If the projectile touches **water** or fire, it is discarded.
  * If the target is **touching water**, the projectile won't spawn cobweb.
  * Messy Cobweb don't drop Strings, and disappear in **5 to 10s**.

# Configuration

The configuration of the **Spider** can be found in `.minecraft/config/sihywtcamd/arthropods.json`.  
Every **Spider** changes are ***both side***. This means it works only if the server and the client have them enabled.

* `baby: [true|false]` to enable/disable spiders spawning babies on death.  
  NB: if enabled on the server and not on the client, it will works but baby spiders will have the same size as adults!
* `webProjectileGoal: [true|false]` to enable/disable spiders ability to shoot webs