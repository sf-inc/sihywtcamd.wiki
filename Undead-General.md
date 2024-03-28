![Phantom](https://minecraft.wiki/images/PhantomFace.png?08372)
![Skeleton](https://minecraft.wiki/images/SkeletonFace.png?652cd)
![Stray](https://minecraft.wiki/images/StrayFace.png?8705e)
![Wither Skeleton](https://minecraft.wiki/images/WitherSkeletonFace.png?7d89f)
![Skeleton Horse](https://minecraft.wiki/images/SkeletonHorseFace.png?94e63)
![Zombie Horse](https://minecraft.wiki/images/ZombieHorseFace.png?728b9)
![Zombie](https://minecraft.wiki/images/ZombieFace.png?d1bba)
![Zombie Villager](https://minecraft.wiki/images/ZombieVillagerFace.png?054af)
![Drowned](https://minecraft.wiki/images/DrownedFace.png?44966)
![Husk](https://minecraft.wiki/images/HuskFace.png?8a09c)
![Zombified Piglin](https://minecraft.wiki/images/thumb/ZombifiedPiglinFace.png/79px-ZombifiedPiglinFace.png?f3bd0)
![Zoglin](https://minecraft.wiki/images/ZoglinFace.png?41f14)
![Wither](https://minecraft.wiki/images/WitherFace.png?3a0a0)

General configuration applies to **every** Undead mob, unless explicitely specified.  
**Undead:** Phantom, Skeleton, Stray, Wither Skeleton, Skeleton Horse, Zombie Horse, Zombie, Zombie Villager, Drowned, Husk, Zombified Piglin, Zoglin, Wither.

# ❤️‍🩹​ Steal Health

Undead **steal health** of their target on attack.

## Description

* Every Undead mob, except The Wither, **heal** as much as they damage.  
  This doesn't apply to the **Wither**, that already has such a feature in vanilla.
* They can't heal more than their maximum health.

# 💑​​ Undead Friendly Fire

Undead **ignore** other Undead attacks.

## Description

Every Undead mob don't take **revenge** on other Undead mobs.  
This is useful only for Skeletons, or other Undead ranged mobs.

# Configuration

The **General** configuration can be found in `.minecraft/config/sihywtcamd/undead.json`.  
Every **General** changes are ***server-side***. This means you don't need the mod on the client to enable these.

* `attackHeal: [true|false]` to enable/disable undead stealing health
* `ignoreUndeadAttacks: [true|false]` to enable/disable undead ignoring undead attacks