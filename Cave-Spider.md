![Cave Spider](https://static.wikia.nocookie.net/minecraft_fr_gamepedia/images/b/b9/FaceAraigneeBleue.png/revision/latest?cb=20180503200851)

# 👶 Babies

Cave Spiders can spawn **baby** Cave Spiders on death.

## Description

* Cave Spiders have a **10%** chance to spawn baby Cave Spiders when they die.
* It spawns **1 to 5** babies depending on local difficulty and randomness.
  * It always spawn a minimum of **1** baby.
  * Randomness can add **0 to 2** babies.
  * Local difficulty can add **0 to 2** babies.
  * So, 1-3 to 3-5 depending on local difficulty.
* Baby Cave Spiders have **2x less** health and deal **2x less** damages.  
  They also deal Poison for **5x less* time, falling from 7s/15s (normal/hard) to 1.4s/3s.
* They don't drop loot, but drop experience.

# 🏇 Jockey

Cave Spiders can be **ridden** by a Skeleton.

## Description

* Cave Spider Jockeys have a **2%** chance to spawn.
* It can't spawn from a **spawner**.  
  This means natural spawn needs to be enabled.

# ♾️ Natural Spawn

Cave Spiders can spawn naturally in **caves**.

## Description

* Natural spawn as a monster.
* Spawn in group of **1 to 3**.
* Spawn **1.25x less** frequently than Spiders at most, but the deeper the more common.  
  This means **1.25x less** frequently **at y=-64**, but **2.5x less** frequently **at y=0**.  
  They can't spawn above y=64.

# Configuration

The configuration of the **Cave Spider** can be found in `.minecraft/config/sihywtcamd/arthropods.json`.  
Every **Cave Spider** changes are ***server-side***. This means you don't need the mod on the client to enable these.

* `babyCaveSpider: [true|false]` to enable/disable cave spiders spawning babies on death.  
  NB: if enabled on the server and not on the client, it will works but baby cave spiders will have the same size as adults!
* `caveSpiderJockey: [true|false]` to enable/disable spawn of cave spider jockeys
* `caveSpiderNaturalSpawn: [true|false]` to enable/disable natural spawn of cave spiders