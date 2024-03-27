![Stray](https://static.wikia.nocookie.net/minecraft_fr_gamepedia/images/0/0f/StrayFace.png/revision/latest?cb=20160523180827)

# 🐌 Better Slowness

Strays shoot **Slowness 2** arrows.

## Description

Arrows shot by Strays deal Slowness 2, instead of Slowness 1.  
The effect will last as long as before, **30s**.

# 🥶​ Frozen Arrows

Strays shoot **Frozen Arrows**.

## Description

* Frozen arrows update the freezing time of the target, to make it freeze like in Powder Snow.
* Each frozen arrow will add the minimum time needed for the target to freeze.  
  This means the first arrow will make the target fully frozen, without ticking in a frozen state (no damage).  
  Other arrow shot while the target is still freezing will add to the current freezing time, which will allow the target to tick in a frozen state.

# ❄️ Cold Biome Spawn

Strays can spawn naturally in every **cold** biomes.

## Description

* Natural spawn added in biome with a temperature **less than 0.15**, which corresponds to biomes in which it snows
* Natural spawn of regular Skeletons decreased in these biomes, in order to match the same chances as in vanilla biomes spawning Strays
* The weight and group size are the same than in vanilla biomes spawning Strays for the new ones

# Configuration

The configuration of the **Stray** can be found in `.minecraft/config/sihywtcamd/skeletons.json`.  
Every **Stray** changes are ***server-side***. This means you don't need the mod on the client to enable these.

* `betterSlowness: [true|false]` to enable/disable increased slowness effect of strays' arrows
* `frozenArrows: [true|false]` to enable/disable frozen arrows for strays
* `coldBiomeSpawn: [true|false]` to enable/disable spawn of stray in any cold biome