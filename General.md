# 😨 Less Fear

Mobs that flee the player or any other mob won't flee if it is **low health**.

## Description

Mobs that flee the player, or other mobs, will not be afraid if the player or mob is **less than half** health.

# 😠 Hostility

More hostile mobs are hostile to **Villagers**.

## Description

* Skeletons and Witches can attack Villagers.
* Spiders can attack Villagers at night.

# 🧭​ Path Passenger Aware

Mobs **ridden** by other mobs don't path find through blocks.

## Description

Mobs ridden by other mobs path find with the accumulated dimension of and its rider.  
This avoids for example a Horsemen to take damage because its Horse didn't take it into account.

# Configuration

The **General** configuration can be found in `.minecraft/config/sihywtcamd/general.json`.  
Every **General** changes is ***server-side***. This means you don't need the mod on the client to enable these.

* `mobsLessFear: [true|false]` to enable/disable mobs being not afraid of hurt mobs
* `merchantHostility: [true|false]` to enable/disable more hostility toward villagers
* `pathPassengerAware: [true|false]` to enable/disable path find using accumulated dimension