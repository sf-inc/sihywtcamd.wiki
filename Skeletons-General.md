![Skeleton](https://minecraft.wiki/images/SkeletonFace.png?652cd)
![Stray](https://minecraft.wiki/images/StrayFace.png?8705e)
![Wither Skeleton](https://minecraft.wiki/images/WitherSkeletonFace.png?7d89f)

General configuration applies to **every** Skeleton mob, unless explicitely specified.  
**Skeletons:** Skeleton, Stray, and Wither Skeleton.

# 💨 Flee Goal

Skeletons can flee players.  

## Description

* Every Skeleton mob have a flee players goal.
* The goal is to flee the player to **4 blocks**.
* The goal is active only if the Skeleton mob is holding a **Bow**.

# 🏊 Swim Goal

Skeletons can **swim** to their target.

## Description

* Every Skeleton mob have a custom swim goal.
* When their target is swimming above them, they try to swim up **(slowly)**.  
  If a skeleton has no target, it keeps sinking.

# Configuration

The **General** configuration can be found in `.minecraft/config/sihywtcamd/skeletons.json`.  
Every **General** changes are ***server-side***. This means you don't need the mod on the client to enable these.

* `fleeGoal: [true|false]` to enable/disable skeletons flee goal
* `swimGoal: [true|false]` to enable/disable skeletons swim goal