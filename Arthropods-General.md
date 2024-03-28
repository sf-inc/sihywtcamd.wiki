![Spider](https://minecraft.wiki/images/SpiderFace.png?fcefb)
![Cave Spider](https://minecraft.wiki/images/CaveSpiderFace.png?e9f2d)
![Silverfish](https://minecraft.wiki/images/SilverfishFace.png?1f7e0)
![Endermite](https://minecraft.wiki/images/EndermiteFace.png?81aeb)
![Bee](https://minecraft.wiki/images/BeeFace.png?7220c)

General configuration applies to **every** Arthropod mob, unless explicitely specified.  
**Arthropods:** Spider, Cave Spider, Silverfish, Endermite, and Bee.

# 🪶 No Fall Damage

Arthropods don't get **fall** damages.

## Description

Every Arthopod mob is invulnerable to fall damages.  

# 👟 Fast Larvae

Larvae have a random **speed bonus**.

## Description

* Baby Silverfishes and baby Endermites spawn with a speed bonus of **0 to 50%** their initial speed, depending on local difficulty and randomness.
  * Local difficulty can add **0 to 25%**.
  * Randomness can add **0 to 25%**.

# Configuration

The **General** configuration can be found in `.minecraft/config/sihywtcamd/arthropods.json`.  
Every **General** changes are ***server-side***. This means you don't need the mod on the client to enable these.

* `noFallDamage: [true|false]` to enable/disable arthropods fall damage invulnerability
* `larvaeSpeedBonus: [true|false]` to enable/disable larvae random speed bonus